---
title: "deflate"
weight: 60
---

Implémentation en Go pur (`CGO=0`) du format de données compressées **DEFLATE**
([RFC 1951](https://www.rfc-editor.org/rfc/rfc1951)) — à la fois l'encodeur
(*deflate*) et le décodeur (*inflate*). Le flux de bits DEFLATE est la charge
utile transportée dans zlib (RFC 1950) et gzip (RFC 1952), et exactement ce que
`compress/flate` de la bibliothèque standard lit et écrit.
[Dépôt →](https://github.com/go-compressions/deflate)

`deflate` est **compatible dans les deux sens avec `compress/flate`**, ce que
vérifie un fuzzing différentiel : `flate.NewReader` décode tous les flux produits
par notre `Writer`, et notre `NewReader` décode tous les flux produits par
`flate.NewWriter` — dans les deux cas jusqu'aux octets d'origine.

## API {#api}

```go
import "github.com/go-compressions/deflate"

// Streaming.
var buf bytes.Buffer
w, _ := deflate.NewWriter(&buf, deflate.DefaultCompression)
w.Write(data)
w.Close()

r := deflate.NewReader(&buf)
out, _ := io.ReadAll(r)

// One-shot convenience helpers.
comp := deflate.Deflate(nil, src)          // src -> DEFLATE
orig, _ := deflate.Inflate(nil, comp)      // DEFLATE -> src

// A stream followed by more bytes (zlib's Adler-32): n = input bytes it occupied.
orig, n, err := deflate.InflatePrefix(nil, zlibBody, 64<<20)
```

`NewWriter` accepte `DefaultCompression`, `NoCompression` et la plage
`BestSpeed`..`BestCompression` (`-1`, `0`, `1`..`9`), à l'image de
`compress/flate`.

### zlib (v0.4.0) {#zlib}

Le sous-paquet `github.com/go-compressions/deflate/zlib` lit le format zlib
([RFC 1950](https://www.rfc-editor.org/rfc/rfc1950)) avec la moitié lecture de
l'API de `compress/zlib` : `NewReader`, `NewReaderDict`, `Resetter`,
`ErrChecksum`, `ErrDictionary`, `ErrHeader`. Un lecteur réutilisé avec `Reset`
**n'alloue rien par flux**, quelle que soit la source ; le `deflate.NewReader`
brut implémente `deflate.Resetter` de la même façon.

```go
zr, err := zlib.NewReader(src)
// ... read it, then for each next stream:
err = zr.(zlib.Resetter).Reset(next, nil)
```

Un flux deflate corrompu échoue avec les erreurs sentinelles de ce module
(`deflate.ErrHuffman`, `ErrDistance`, `ErrCodeLength`, `ErrStored`, `ErrHeader`),
et non avec une `flate.CorruptInputError` : testez-les avec `errors.Is`. Une
différence délibérée avec `compress/flate` et le zlib en C : un code de Huffman
réduit à un unique mot de code de longueur 1 est accepté par les trois, mais
lorsque le bloc le lit ensuite avec la valeur de bit 1, ceux-ci s'arrêtent sur
une erreur de corruption alors que ce paquet décode le symbole isolé, comme le
fait libdeflate.

« N'alloue rien » est vérifié par `testing.AllocsPerRun` avec le ramasse-miettes
suspendu ; après qu'une collecte a vidé le `sync.Pool` interne, le flux suivant
peut allouer une fois pour le remplir de nouveau.

Depuis la v0.5.0, toute erreur de flux mal formé correspond aussi à
`deflate.ErrCorrupt` avec `errors.Is`, erreurs d'en-tête et de somme de contrôle
zlib comprises. Un flux tronqué (`io.ErrUnexpectedEOF`), une erreur de la
source, `ErrTooLarge` et `zlib.ErrDictionary` n'y correspondent pas.

### Un lecteur plus petit (v0.5.0) {#smaller-reader}

`NewReader` décode à travers des tampons mis en commun d'environ 370 Kio. Un
programme qui compte sa mémoire peut choisir la taille du bloc de sortie :

```go
r := deflate.NewReaderSize(src, 32<<10)
zr, err := zlib.NewReaderSize(src, 32<<10) // la forme zlib retourne aussi une erreur
need := deflate.ReaderFootprint(32 << 10)  // octets de tas retenus par le lecteur
```

La taille est bornée entre `MinOutChunk` (4 Kio) et `DefaultOutChunk`
(256 Kio). Les tampons appartiennent au lecteur : `Reset` les garde et n'alloue
rien.

| outChunk | `ReaderFootprint` | `zlib.ReaderFootprint` |
| --- | ---: | ---: |
| 4 Kio | 57344 | 57424 |
| 32 Kio | 98304 | 98384 |
| 256 Kio | 327680 | 327760 |

Ces chiffres valent pour les plateformes 64 bits et sont vérifiés par les tests
contre le tas mesuré. Ils excluent la source, et deux cas retiennent davantage :
un `io.ByteReader` nu (ni positionnable ni prêteur de tampon avec `Peek`) est
décodé par le décodeur bit à bit, et le lecteur zlib enveloppe une source sans
`ReadByte` dans un `bufio.Reader` de 4 Kio, qui peut lire au-delà du flux.

Un petit bloc coûte de la vitesse sur les flux plus longs que lui. Temps de
décodage de `NewReaderSize(r, 32<<10)` face à `NewReader`, en réutilisant un
lecteur (linux/amd64, Ryzen 9 7950X, un cœur, ABBA entrelacé, n=12, au
2026-12-24) :

| entrée | 256 Kio (défaut) | 32 Kio | écart |
| --- | ---: | ---: | ---: |
| 4000 objets de type git (zlib) | 15,15 ms | 15,04 ms | pas d'écart significatif |
| texte 512 Kio | 304,5 µs | 314,7 µs | +3,4 % |
| json 512 Kio | 138,5 µs | 151,1 µs | +9,1 % |
| binaire 512 Kio | 319,9 µs | 329,0 µs | +2,8 % |
| répétitif 512 Kio | 49,87 µs | 57,29 µs | +14,9 % |

## Fonctionnement {#how-it-works}

**Décodeur sur tampon entier (v0.2.0).** `Inflate`, `InflateLimit` et
`InflatePrefix` suivent la conception de libdeflate (tables de 11 bits pour
littéral/longueur et de 8 bits pour le décalage, recharge 64 bits sans branchement,
copies de correspondances par mots). **Décodeur en flux (v0.3.0).** `NewReader`
exécute le même décodeur à tables sur une fenêtre d'entrée de 64 KiB, un
historique de 32 KiB et 256 KiB de sortie, et reprend un bloc dès qu'il manque
d'entrée ou que la sortie est pleine. Une source `io.ByteReader` nue ne peut pas
être lue à l'avance ; elle conserve donc le décodeur de Huffman canonique bit à
bit par comptes/symboles (la méthode *puff* de zlib). Il gère les trois types de
blocs — stocké, Huffman fixe et Huffman dynamique (y compris l'alphabet des
longueurs de code codé par plages) — ainsi que les copies de références arrière
LZ77 sur une fenêtre glissante de 32 KiB, chaque chemin d'entrée malformée (type
de bloc réservé, longueur de bloc stocké incorrecte, codes sur-souscrits ou
tronqués, distances hors limites) renvoyant une erreur typée.

**Encodeur.** Un chercheur de correspondances à chaînes de hachage (hachage de
4 octets, profondeur de chaîne par niveau) produit des jetons LZ77 ; l'*extension*
des correspondances passe par le noyau SIMD de préfixe commun
[`matchlen`](https://github.com/go-simd/matchlen). Chaque bloc est émis sous la
forme la plus petite parmi **stocké / fixe / dynamique**, avec des codes de
Huffman à longueur limitée (≤ 15 bits, ≤ 7 bits pour l'alphabet des longueurs de
code) générés de sorte qu'ils soient toujours *complets* — acceptés par tout
décodeur RFC 1951 sans cas particulier pour les codes uniques.

`deflate` épingle [`go-simd/matchlen`](https://github.com/go-simd/matchlen)
v0.5.0, dont le noyau utilise le SIMD là où la cible le permet et un repli
scalaire portable ailleurs. Comme pour son cousin [`lz4`]({{< relref "lz4.md" >}}), le noyau
est dans le chemin critique de l'encodeur, mais les gains de bout en bout sont
bornés car le temps d'encodage est dominé par la *recherche* de correspondances
(chaînes de hachage), non par leur *extension*.

## Performances {#performance}

Les benchmarks sont reproductibles à partir de corpus versionnés, générés de
façon déterministe — aucune donnée externe :

```sh
go test -run=^$ -bench=. -benchmem
```

Les chiffres d'encodage ci-dessous proviennent d'un **Apple M4 Max**
(`darwin/arm64`), Go 1.26.4, sur quatre corpus de 512 KiB (2026-07-03). Le débit
est en MB/s (plus haut est mieux) ; le *ratio* est compressé ÷ original (plus bas
est mieux).

### Encodage (ce paquet contre `compress/flate`) {#encode-this-package-vs-compressflate}

| corpus | niveau | MB/s ici | MB/s `flate` | ici vs `flate` | taux ici | taux `flate` |
|---|---|--:|--:|--:|--:|--:|
| text       | default | 18.2 | 16.9 | **1.08×** | 0.203  | 0.205  |
| text       | best    | 17.2 | 11.5 | **1.49×** | 0.203  | 0.202  |
| json       | default | 103  | 131  | 0.79×     | 0.105  | 0.100  |
| json       | best    | 97.7 | 45.6 | **2.14×** | 0.105  | 0.091  |
| binary     | default | 71.5 | 99.7 | 0.72×     | 0.834  | 0.835  |
| repetitive | default | 690  | 790  | 0.87×     | 0.0034 | 0.0030 |

### Décodage (`Inflate` sur tampon entier, v0.2.0, 2026-11-22) {#decode}

Apple M4 Max, un seul cœur, blocs de 128 KiB, MB/s de sortie, en décodant les
mêmes flux (`l3` et `l9` sont les niveaux qui les ont compressés) :

| corpus | ce paquet | klauspost | libdeflate | zlib |
|---|--:|--:|--:|--:|
| synth-l3  | 1435 | 522 | 1714 | 1604 |
| synth-l9  | 1596 | 543 | 1414 | 1735 |
| gosrc-l3  | 1579 | 629 | 1692 | 1798 |
| gosrc-l9  | 2076 | 737 | 2120 | 2135 |
| binary-l3 | 665  | 251 | 704  | 700  |
| binary-l9 | 654  | 244 | 679  | 663  |

Le `NewReader` en flux exécute le même décodeur depuis la v0.3.0 ; son débit
figure dans le tableau suivant (mesuré pour la v0.4.0). Allocation exacte par
lecture complète d'un flux de 512 KiB (4 MiB pour `gosrc`), v0.2.0 contre v0.3.0 :
`text` 390 KB / 39 allocs contre 138 KB / 3, `json` 384 KB / 31 contre 12 KB / 3,
`binary` 373 KB / 19 contre 12 KB / 3, `repetitive` 373 KB / 19 contre 138 KB / 3,
`gosrc` 569 KB / 251 contre 138 KB / 3.

### Décodage, nombreux petits flux (`zlib` et `NewReader` avec `Reset`, v0.4.0, 2026-12-22) {#decode-small-streams}

La charge d'un lecteur de pack git : 4000 objets git synthétiques (de quelques
dizaines d'octets à quelques KiB, les arbres dominant), chacun décodé par un
lecteur réinitialisé à chaque flux. AMD Ryzen 9 7950X, un cœur (`-cpu 1`), six
tours entrelacés :

| décodeur | MiB/s | ms pour 4000 flux | allocs pour 4000 flux |
|---|--:|--:|--:|
| `zlib` (ours) | ~228 | 15.3 | 0 |
| C zlib 1.3.1 | ~213 | 16.4 | — |
| `compress/zlib` | ~116 | 30.1 | 31311 |
| `NewReader` (ours, raw deflate) | ~243 | 14.4 | 0 |
| `compress/flate` | ~120 | 29.1 | 27311 |

Sur de grands flux (512 KiB, même machine, `NewReader` contre `compress/flate`) :
`text` 1,62 contre 0,35 GiB/s, `json` 3,6 contre 0,80–0,94, `binary` 1,53 contre
0,62, `repetitive` **10,3 contre 8,3–9,2 GiB/s (~1,15×)**. Nos chiffres ont été
mesurés pour la v0.4.2
([deflate#28](https://github.com/go-compressions/deflate/pull/28)), ceux de
`compress/flate` lors d'exécutions antérieures. La v0.4.1 copie les longues
correspondances par appels à `copy()` à doublement : +53 % sur `repetitive`, qui
valait 0,72× `compress/flate` en v0.4.0. La v0.4.2 retire la plupart des
vérifications de bornes de la boucle de décodage rapide (sa condition prouve déjà
les marges ; la boucle indexe désormais des vues de tableau de taille fixe) :
par rapport à la v0.4.1, `text` −11 % de temps, `json` −8 %, `binary` −2,5 %,
`repetitive` inchangé, deux tours entrelacés contre un clone propre de l'étiquette.

Pour reproduire : `go test -run=^$ -bench=SmallStreams -cpu 1 . ./zlib`
(`BenchmarkSmallStreams` dans `reset_test.go` et `zlib/zlib_test.go`) ; ajoutez
`-tags zlibref` (cgo et le zlib en C) pour la colonne du zlib en C. Les chiffres
de 512 KiB proviennent de `BenchmarkDecode` dans `bench_test.go`.

## Verdict honnête {#honest-verdict}

- **L'encodage donne un tableau contrasté, pas une victoire générale.** Plus
  rapide sur `text` (1,08× par défaut, **1,49× au meilleur niveau**) et sur `json`
  au meilleur niveau (**2,14×**, car le `BestCompression` de `flate` paie une
  recherche paresseuse exhaustive), à ratio pratiquement égal sur `text`. **Plus
  lent sur `binary` (0,72×), `repetitive` (0,87×) et `json` au niveau par défaut
  (0,79×)** — en gros, de la parité à un léger retard sur un corpus mixte. Il
  **alloue aussi beaucoup plus par opération (~390–400 contre ~27)** — tampons de
  fréquences/codes/jetons par bloc, le point le plus clair restant à optimiser.
- **Le décodage sur tampon entier est rapide.** Depuis la v0.2.0, `Inflate`,
  `InflateLimit` et `InflatePrefix` utilisent un décodeur de style libdeflate qui
  tourne de 2,5 à 3 fois plus vite que klauspost/compress et proche de libdeflate
  et de zlib (tableau ci-dessus). Le `NewReader` en flux et le lecteur `zlib`
  vont environ deux fois plus vite que la bibliothèque standard sur de petits
  flux, légèrement devant le zlib en C, sans allocation par flux ; depuis la
  v0.4.1 ils sont aussi devant sur les données très répétitives (~1.15×).

En résumé : **correction d'abord et compatibilité sur le fil ; encodage
compétitif sur du texte, décodage sur tampon entier de classe libdeflate,
décodage en flux environ deux fois plus rapide que la bibliothèque standard.**
L'encodeur sur `binary` et `json` au niveau par défaut reste plus lent que
`compress/flate` ;
l'intérêt ici est un DEFLATE propre, entièrement testé, à `matchlen` SIMD, qui
interopère exactement avec lui.

## Entrée non fiable {#untrusted-input}

Depuis la v0.1.0, `NewReader` met en tampon une quantité bornée quoi que dise le
flux (un bloc cède la main à `Read` tous les 64 KiB de sortie non livrée), et
`Inflate` s'arrête à `DefaultMaxOutput` (1 GiB) avec `ErrTooLarge` ;
`InflateLimit` fixe un autre plafond. Un appelant qui collecte un lecteur avec
`io.ReadAll` doit tout de même le borner avec `io.LimitReader` : DEFLATE se
dilate jusqu'à 1032:1.

## Licence {#license}

BSD-3-Clause.
