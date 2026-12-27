---
title: "lz4"
weight: 40
---

Une implémentation Go pure et propre du **format de bloc LZ4** —
`CompressBlock` / `DecompressBlock` — compatible au niveau du flux avec la référence et
recoupée avec `pierrec/lz4`, plus (v0.7.0) la **trame `.lz4`** standard
(`CompressFrame` / `DecompressFrame`). Les blocs sont mutuellement décodables avec
`pierrec` dans **les deux** sens, vérifié sur arm64 et amd64.
[Dépôt →](https://github.com/go-compressions/lz4)

## API {#api}

```go
c := lz4.CompressBlock(src)
out, _ := lz4.DecompressBlock(c, len(src))
```

### État de compresseur réutilisable {#compressor-state}

Avant la v0.6.0, `CompressBlock` allouait et mettait à zéro une table de correspondances de 256 KiB à chaque appel : 264 470 B
et 2 allocations pour un bloc de 4 KiB. Il emprunte désormais un état réutilisable à un pool
(1 allocation, le résultat). Pour posséder l'état, ou pour compresser dans votre propre
tampon :

```go
c := lz4.NewCompressor()                 // one per goroutine
dst = c.AppendCompress(dst[:0], blk)     // 0 allocations when dst is big enough
out := c.Compress(blk)                   // or a fresh slice
```

Comme dans `LZ4_resetStream_fast` de liblz4, la table n'est jamais effacée entre les blocs
(les emplacements portent un décalage de génération) et, pour les entrées de moins de 64 KiB, elle n'est que
aussi large que l'entrée l'exige. La sortie pour de petites entrées peut différer de celle des versions
précédentes et se décode avec tous les décodeurs LZ4 ; elle est vérifiée contre liblz4 1.11
(`go test -tags liblz4`, cgo) et soumise au fuzzing.

`DecodeBlock` (v0.5.1) est le décodeur sans allocation : vous fournissez le tampon
de destination, un chemin rapide en assembleur s'exécute sur amd64 et arm64, et sur arm64 il devance
`liblz4`. C'est l'unique décodeur LZ4 utilisé par
[go-filesystems/zfs](https://github.com/go-filesystems/zfs) et squashfs.

Le compresseur délègue la boucle interne critique de LZ4, « compter les octets identiques »
(`LZ4_count`), à [`go-simd/matchlen`](https://github.com/go-simd/matchlen)
(épinglé à la **v0.3.1**), dont le noyau SIMD de préfixe commun rend l'extension des correspondances
rapide. Depuis `go-simd/matchlen` **v0.3**, ce noyau fournit du SIMD sur **les six** cibles SIMD 64 bits de Go —
amd64 (SSE2), arm64 (NEON), riscv64 (RVV), loong64 (LSX), ppc64le (VSX) et
s390x (vector facility). lz4 n'a **besoin d'aucune modification de code** pour en profiter : `MatchLen`
s'aiguille selon l'architecture, de sorte que la correspondance en masse s'exécute aussi vectorisée sur ppc64le et s390x.
**ppc64le est désormais mesuré nativement sur du vrai silicium POWER10**
([GCC Compile Farm](https://portal.cfarm.net/), VSX, Go 1.26.4) : l'encodage lz4 atteint
**1,8× le scalaire** (1174 contre 644 MB/s) et **devance `pierrec/lz4`** (1174 contre 1012 MB/s).
**riscv64 est lui aussi mesuré nativement** sur un SpacemiT X60 (RVV 1.0, un cœur
basse consommation dans l'ordre — le seul silicium RVV largement disponible ; GCC Compile Farm, Go
1.26.4) : l'encodage atteint **1,45× le scalaire** (110 contre 76 MB/s) et **devance `pierrec/lz4`**
(110 contre 83 MB/s, ~1,32×) ; un cœur RVV à exécution dans le désordre ferait vraisemblablement mieux.
Le chemin s390x reste validé sous qemu — correct et identique au bit près au scalaire — le
débit natif restant en attente d'un exécuteur IBM Z.

Au-delà des six cibles SIMD, `lz4` **compile et passe ses tests à l'identique au bit près
sur une septième architecture, ppc64 (big-endian)**, sur du vrai silicium POWER9 via le
chemin de repli portable — six cibles SIMD, validées sur sept architectures.

## Le compresseur {#the-compressor}

L'analyse repose sur une table de hachage à cellule unique indexée par une **séquence de 6 octets**
(le hachage du mode rapide de LZ4 de référence / `pierrec`, bien mieux dispersé qu'une
clé de 4 octets). Chaque étape sonde trois positions adjacentes (`ip`, `ip+1`, `ip+2`) à partir d'un
seul chargement de 8 octets, en insérant chaque position afin que les correspondances ultérieures voient davantage de candidates, et
augmente progressivement sa distance de saut sur les plages incompressibles. Sur une correspondance, il applique une **correspondance
paresseuse** — il regarde un octet plus loin et, si `ip+1` donne une correspondance strictement plus longue,
reporte la courante — limitée aux correspondances courtes afin que le coût de l'anticipation ne
soit payé que là où il peut aider. L'extension de la longueur de correspondance est déléguée au
noyau SIMD de `matchlen`.

LZ4 est le consommateur idéal de `matchlen` car il n'a **aucune étape de codage entropique** —
le temps d'encodage est dominé par la recherche et l'extension des correspondances, si bien qu'un `MatchLen` plus rapide
se voit de bout en bout (contrairement aux codecs dont le temps passe en FSE/Huffman).

## Performances {#performance}

Encodé en blocs LZ4 uniques, sur trois corpus représentatifs — deux textes (Project
Gutenberg `pg1661` Mark Twain, et le corpus Twain) et un binaire (un noyau
`bzImage`) — médianes `-count=8`, **arm64 natif (Apple Silicon)** :

| corpus | ce paquet | `pierrec/lz4` | vitesse vs `pierrec` | notre taille | taille `pierrec` | taille vs `pierrec` |
|---|---:|---:|---:|---:|---:|---:|
| texte `pg1661` | 208 MB/s | 301 MB/s | 0.69× | **0.528** | 0.553 | **−4.6%** |
| texte Twain | 205 MB/s | 285 MB/s | 0.72× | **0.548** | 0.575 | **−4.6%** |
| binaire `bzImage` | 249 MB/s | 370 MB/s | 0.67× | **0.638** | 0.653 | **−2.2%** |

Sur la VM lima QEMU x86_64 (TCG, donc valeurs absolues basses et bruitées), l'encodeur
atteint ≈0,5–0,7× le débit de `pierrec` avec le **même** avantage de taille — l'analyse
est déterministe, donc les tailles coïncident exactement avec arm64, et la sortie compressée
est identique octet pour octet et se décode dans les deux sens avec `pierrec`.

### Décodage — à parité avec la référence en assembleur {#decode-at-parity-with-the-asm-reference}

Après que la boucle critique de décodage a été remodelée selon la structure en Go pur de `pierrec`
(tampon préalloué écrit par index + deux raccourcis de copie fixe ≤16 octets,
2026-06-24), le décodage de fichiers réels est désormais **1,9–5,0× plus rapide** que le décodeur précédent,
et l'écart avec le décodeur *écrit à la main en assembleur arm64* de `pierrec` est passé de
**3–6×** à **~1,0–1,4×** — une parité effective. Nous le *battons* sur ooffice
(0,95×) et sao (0,83×) et restons à ~25 % près sur les autres fichiers texte de Silesia ;
face au décodeur Go pur de `pierrec` (`-tags noasm`), nous sommes environ **2× plus rapides**,
de sorte que le résidu tient uniquement à l'assembleur par architecture de `pierrec`, et non à un écart algorithmique.

## Verdict honnête {#honest-verdict}

Cette passe **bat `pierrec` sur le taux de compression** sur chaque corpus (texte ≈4,6 %
plus petit, binaire ≈2,2 % plus petit) — le hachage sur 6 octets, la sonde de 3 positions et la correspondance
paresseuse sont de vrais gains, et ils ont corrigé l'analyse précédente, qui était en fait 7–8 %
*moins bonne* que `pierrec` sur le texte. En **décodage**, elle atteint désormais la **parité** avec
le décodeur en assembleur arm64 de `pierrec` (~1,0–1,4×, en le battant sur ooffice et sao). Elle ne
**bat pas** `pierrec` en **vitesse d'encodage** : `pierrec` reste devant à ≈1,4× (nous
sommes à ~0,67–0,72× en arm64 natif). Cet écart d'encodage tient
à l'analyse et à la table, pas au noyau — `pierrec` utilise une table de positions 16 bits deux fois plus petite
(meilleure empreinte en cache) et ignore la correspondance paresseuse en mode rapide, sacrifiant un
peu de taux pour la vitesse ; nous faisons le compromis inverse. L'extension SIMD de `matchlen`
est correcte et utilisée, mais l'extension des correspondances ne représente ici qu'environ 10 % du temps d'encodage
— le goulot d'étranglement est la *recherche* des correspondances.

## Trame LZ4 standard {#standard-frame}

Depuis la v0.7.0, le paquet lit et écrit la trame LZ4 standard (`.lz4`, nombre magique
`0x184D2204`), le conteneur que lisent `lz4(1)`, U-Boot (`uImage -C lz4`) et toutes les bibliothèques
LZ4
([spécification](https://github.com/lz4/lz4/blob/dev/doc/lz4_Frame_format.md)) :

```go
f := lz4.CompressFrame(data)
f = lz4.CompressFrameOptions(data, lz4.FrameOptions{ContentChecksum: true})
out, err := lz4.DecompressFrame(f)             // up to 1 GiB
out, err = lz4.DecompressFrameLimit(f, 64<<20) // ErrTooLarge past 64 MiB

out, rest, err := lz4.DecompressOneFrame(f, 64<<20) // v0.8.0: the first frame only
```

`DecompressFrame` met bout à bout le contenu de toutes les trames qu'il trouve.
Certains lecteurs s'arrêtent après la première, dont U-Boot. Pour un format qui
contient une seule trame, utilisez `DecompressOneFrame` (v0.8.0) : il rend le
contenu de la première trame et les octets qui la suivent, ni lus ni comptés dans
la limite. Refusez un `rest` non vide pour n'accepter qu'une trame et rien
d'autre. Une trame ignorable en première position donne `ErrFrame`.

`CompressFrame` est déterministe et écrit des blocs **indépendants** de jusqu'à
4 MiB, la taille du contenu dans l'en-tête, **aucune somme de contrôle de bloc ni de contenu**, une
somme de contrôle d'en-tête et une marque de fin ; un bloc qui ne rétrécit pas est stocké. C'est
exactement ce qu'accepte `ulz4fn` d'U-Boot (qui refuse les blocs liés et les bits
réservés). `FrameOptions{ContentChecksum, BlockChecksum}` active les sommes de contrôle.
Le consommateur est `go-binfmt/fwimg`, qui construit des charges utiles uImage compressées en lz4
pour U-Boot.

`DecompressFrame` lit aussi les blocs liés, les deux sommes de contrôle, les trames concaténées
et les trames ignorables. Il renvoie `ErrFrame` pour un nombre magique, une somme de contrôle d'en-tête ou des bits
réservés invalides, une trame de dictionnaire, un bloc dépassant le maximum déclaré, une taille de contenu
en désaccord avec le contenu, et une troncature. Une taille de contenu déclarée
ne déclenche jamais une allocation à elle seule : un en-tête `1<<62` sur une trame de 20 octets
n'alloue rien. Le format est vérifié contre `lz4(1)` dans les deux sens
(tous les niveaux, blocs liés et indépendants, toutes les tailles de bloc, toutes les sommes de contrôle),
contre le code de trame de `pierrec/lz4` et contre des vecteurs XXH32, et soumis au fuzzing.

## Entrée non fiable {#untrusted-input}

Depuis la v0.4.0, toute taille tirée de l'entrée est bornée avant que quoi que ce soit n'en soit
alloué. Un bloc peut se dilater de 255:1, donc `DecompressBlock` s'arrête à
`DefaultMaxOutput` (1 GiB) avec `ErrTooLarge` ; `DecompressBlockLimit` fixe
un autre plafond ; `DecompressFrameLimit` et `DecompressOneFrame` font de même pour les trames standard. Les trames Apple sont bornées par `DefaultMaxBlock` (16 MiB), avec
`DecompressAppleLimit` et `DecompressAppleStreamLimit` pour d'autres plafonds.

## Licence {#license}

BSD-3-Clause.
