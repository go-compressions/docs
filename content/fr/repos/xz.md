---
title: "xz"
weight: 70
---

[![CI](https://github.com/go-compressions/xz/actions/workflows/ci.yml/badge.svg)](https://github.com/go-compressions/xz/actions/workflows/ci.yml)
![coverage](https://img.shields.io/badge/coverage-100%25-brightgreen)

**Décodeur** en Go pur (`CGO=0`) pour `.xz`, LZMA2 brut (7z, méthode 14 de zip) et
`.lzma` (« LZMA alone »), dont la mémoire suit les données décodées et non les tailles
qu'un en-tête déclare. Il remplace le côté décodage de `github.com/ulikunitz/xz` :
l'API a la même forme, si bien qu'un consommateur change simplement le chemin d'import. Depuis la
**v0.4.0**, il possède aussi un **encodeur** pour `.lzma` (voir
[L'encodeur `.lzma`](#lzma-encoder)) ; il n'existe pas encore d'écrivain LZMA2 ou `.xz`.
[Dépôt →](https://github.com/go-compressions/xz)

## Pourquoi {#why}

`ulikunitz/xz` v0.5.17 alloue chaque dictionnaire LZMA2 en entier, d'après l'en-tête de bloc :
`lzmafilter.go:75-77` prend `max(ReaderConfig.DictCap, header)` et
`lzma/buffer.go:23` fait `make([]byte, size+1)` — jusqu'à 4 GiB par bloc à partir d'une
centaine d'octets, sans qu'aucune option ne le borne. Ici, un bloc qui déclare
un dictionnaire de 1 GiB, 1,5 GiB ou 4 GiB - 1 sur 44 octets de données alloue
22 672 octets (`ulikunitz/xz` : 1 073 793 080 et 1 610 658 656 octets pour les
deux premiers).

## API {#api}

```go
import (
    "github.com/go-compressions/xz"
    "github.com/go-compressions/xz/lzma"
)

r, err := xz.NewReader(file)                       // .xz, concatenated streams and padding
r, err := xz.ReaderConfig{MaxDictionary: 64 << 20, // ceiling, default 256 MiB
    SingleStream: true}.NewReader(file)

l, err := lzma.NewReader(file)                     // .lzma
l2, err := lzma.Reader2Config{DictCap: 8 << 20}.NewReader2(raw) // raw LZMA2, dictionary from the container
```

Tous les lecteurs fonctionnent en flux ; la sortie n'est jamais mise en tampon en entier. Les erreurs sont typées et fonctionnent
avec `errors.Is` : `ErrCorrupt` (toute entrée malformée ; `ErrChecksum` et
`ErrTruncated` sont aussi des `ErrCorrupt`), `ErrTooLarge`, `ErrUnsupported`. Rien
ne panique sur l'entrée.

## La fenêtre paresseuse {#lazy-window}

Le décodeur LZMA de référence (LZMA SDK `LzmaSpec.cpp`, domaine public) alloue le
dictionnaire d'emblée. Ce portage démarre la fenêtre à 16 KiB et la double à mesure que la
position d'écriture avance, ne bouclant qu'une fois la taille du dictionnaire atteinte.
Le contrôle de distance de la référence est `dist <= Pos || IsFull` : tant que la fenêtre
n'est pas pleine, toute distance valide pointe vers des octets déjà écrits, donc la sortie est
exactement celle de la référence. La croissance n'est vérifiée que lorsque la position d'écriture atteint
la fin du tampon, jamais octet par octet, et une croissance qui dépasserait
`MaxDictionary` renvoie `ErrTooLarge` avant toute allocation. Le plafond est
exact : les données qui tiennent se décodent quel que soit le dictionnaire déclaré par l'en-tête, un octet
de plus est refusé.

Les tailles de bloc et les comptes de l'Index sont validés par rapport à ce qui arrive et ne servent jamais à
dimensionner un tampon ; l'Index est vérifié avec un SHA-256 courant en mémoire constante.

## L'encodeur `.lzma` {#lzma-encoder}

Depuis la v0.4.0, `lzma.NewWriter` écrit l'ancien format `.lzma` (« LZMA alone »),
que lit U-Boot pour uImage `-C lzma`. C'est un portage des sources de liblzma 5.8.4
(0BSD), fonction par fonction : codeur par intervalles, chercheurs de correspondances `hc3`, `hc4` et `bt4`,
analyseurs rapide et normal, et préréglages.

```go
w, err := lzma.NewWriter(out)                        // preset 6: lc=3 lp=0 pb=2, 8 MiB dictionary

cfg, err := lzma.PresetWriterConfig(9, true)         // preset 9e; the full config of a preset
cfg.DictSize = 1 << 20                               // override the preset's dictionary
cfg.LC, cfg.LP, cfg.PB = 0, 2, 0                     // lc/lp/pb as in xz --lzma1
w, err = lzma.NewWriterConfig(out, cfg)              // a writer with the adjusted config

_, err = w.Write(data)                               // may be called many times
err = w.Close()                                      // writes the end marker; does not close out
```

- **Préréglages 0 à 9, chacun avec `Extreme`.** Les préréglages 0 à 3 utilisent l'analyseur rapide
  avec une chaîne de hachage (`hc3`, `hc4`) ; 4 à 9 l'analyseur normal avec l'arbre
  binaire `bt4`. Les variantes extrêmes de 0 à 3 (0e à 3e) passent elles aussi à l'analyseur
  normal avec `bt4`. Un `DictSize` non nul remplace le dictionnaire du
  préréglage.
- **Un `WriterConfig{Preset: 9}` littéral est refusé** (`ErrWriterConfig`) : il
  signifierait silencieusement lc=lp=pb=0. Construisez la configuration avec `PresetWriterConfig` ou
  `DefaultWriterConfig` puis ajustez-la. Toute valeur hors plage est également refusée,
  la plage étant vérifiée avant toute conversion en 32 bits.
- **Identique octet pour octet à `xz --format=lzma -T1`.** Pour les entrées testées, la
  sortie est constituée des mêmes octets que ceux qu'écrit xz 5.8.4 : préréglages 0 à 9 et préréglages extrêmes
  0e, 3e, 6e et 9e, un ensemble de lc/lp/pb non par défaut, et une entrée de 1,3 MiB
  passée dans un dictionnaire de 4 KiB afin que la fenêtre se déplace. Les autres préréglages
  extrêmes (1e, 2e, 4e, 5e, 7e, 8e) ne sont pas comparés à xz. La vérification est
  `TestWriterGolden` (sommes SHA-256 de la sortie de xz, versionnées) et
  `TestWriterMatchesXZ` (exécute `xz`, lorsqu'il est installé).
- **Borné.** `DictSize` va de 4 KiB à 1,5 GiB. L'encodeur alloue une fenêtre d'environ
  1,5 fois le dictionnaire plus 512 KiB et les tables du chercheur de correspondances, soit
  au total environ 7,75 à 11,63 fois la taille du dictionnaire (97,5 MB au préréglage 6,
  705,7 MB au préréglage 9) : un programme qui tire la taille du dictionnaire d'une entrée
  non fiable doit la réduire lui-même. Une taille dont les tables ne tiennent pas est
  refusée, non enroulée. `Write` transmet à l'écrivain sous-jacent des morceaux d'environ une
  fenêtre, et signale `io.ErrShortWrite` si l'écrivain perd des octets.
- **Vérification.** `FuzzWriterRoundTrip` (corpus versionné) à travers
  l'encodeur et le décodeur ; l'encodeur est inclus dans la barrière de couverture à 100 % ; les
  gardes de l'encodeur ont été balayées par des tests de mutation.

**Ce qu'il ne fait pas encore.** Pas d'encodeur LZMA2 ni d'écrivain de conteneur `.xz` : ce sont
les prochaines étapes de
[l'issue #11](https://github.com/go-compressions/xz/issues/11) et ils réutiliseront le
même encodeur. Seuls les chercheurs de correspondances que nomment les préréglages sont implémentés (hc3,
hc4, bt4). La vitesse de l'encodeur face à `xz` n'a **pas été mesurée** : aucun chiffre
n'est avancé.

## Conteneur et filtres {#filters}

En-tête et pied de flux, en-têtes de bloc, Index, remplissage de flux, flux
concaténés, contrôles None / CRC32 / CRC64 / SHA-256 (vérifiés). Filtres : LZMA2,
Delta, et les filtres BCJ x86, PowerPC, IA-64, ARM, ARM Thumb, SPARC, ARM64 et
RISC-V — tous les filtres que peuvent utiliser les images XZ de squashfs. Les filtres inconnus et les types de
contrôle réservés donnent `ErrUnsupported`.

## Vérification {#verification}

- Des fixtures écrites par l'outil en ligne de commande `xz` (tous les contrôles, préréglages, fenêtre
  qui boucle, lc/lp/pb, multi-blocs, tous les filtres, `.lzma`), les 80 fichiers de test de XZ
  Utils (chaque bon fichier se décode, chaque mauvais fichier est refusé), et la sortie de
  l'écrivain propre à `ulikunitz/xz`.
- Un encodeur LZMA au niveau des symboles dans les tests atteint tous les chemins du décodeur, valides ou
  non ; troncature de chaque préfixe ; inversions de bits ; tests de bombes sous `ulimit -v`.
- `FuzzXZ`, `FuzzLZMA`, `FuzzLZMA2`, différentiel contre `ulikunitz/xz` lorsque les deux
  décodent : 6,83 M, 3,76 M et 5,96 M exécutions en 100 s chacun, aucun plantage.
- **100 % de couverture des instructions**, contrôlée sur amd64, arm64, windows, 386 et — via
  des binaires de test sous QEMU — riscv64, ppc64le, s390x et loong64.

## Performances {#performance}

Le débit de décodage face à `ulikunitz/xz` et au `xz -dc` en C, sur un cœur, est
mesuré par `go run ./internal/benchxz` sur un corpus de 64 MiB, en tours
entrelacés, et l'outil refuse de s'exécuter au-delà d'une charge à 1 minute de 8. Le
[README](https://github.com/go-compressions/xz/blob/v0.4.0/README.md#performance) de la v0.4.0
publie les chiffres avec leurs conditions (mesurés sur la v0.3.1, un Apple M4
Max, charge à 1 minute de 5,6 à 5,8, 5 tours) : il indique que le décodeur est encore
plus lent que la référence en C, un défaut de performance ouvert. Lisez-y les rapports
plutôt que des MB/s d'une exécution à l'autre ; cette page ne répète aucun chiffre. Le décodeur n'a pas été
re-mesuré pour la v0.4.0, et l'encodeur `.lzma` face à `xz --format=lzma -T1`
n'est pas mesuré : aucun chiffre.

## Licence {#license}

BSD-3-Clause. Porté à partir de sources du domaine public (LZMA SDK) et 0BSD (XZ Utils),
créditées dans le code.
