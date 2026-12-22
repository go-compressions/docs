---
title: "Documentation de go-compressions"
linkTitle: "Accueil"
weight: 10
---

**Primitives de transformation de flux d'octets en Go pur** — codecs de compression sans perte
et fonctions de hachage adressables par le contenu, situés à la même couche de la pile :
des transformations attentives aux allocations, compatibles avec la copie nulle, qui convertissent un flux d'octets en
un autre flux d'octets, plus petit ou réduit à une empreinte. **Six codecs de compression
(LZ4, LZFSE/LZVN, DEFLATE, bzip2, xz, LZO), trois fonctions de hachage (BLAKE3, EdonR, Skein) et
leurs CLI de référence.**

Tout ici est en **Go pur, `CGO_ENABLED=0`, multi-architecture**. Les codecs sont
testés par fuzzing face aux implémentations de référence amont avec lesquelles ils sont
compatibles au niveau du format ; les hachages sont recoupés avec les vecteurs de test
officiels de la spécification. **100 % de couverture des instructions** est l'exigence sur chaque module.

## Deux préoccupations, une seule couche {#two-concerns-one-layer}

Malgré son nom, cette organisation héberge la famille plus large des primitives de
transformation de flux d'octets — à la fois les codecs de compression sans perte **et**
les fonctions de hachage adressables par le contenu. Elles cohabitent parce qu'elles se situent au
même endroit de la pile : une couche de stockage adressable par le contenu hache ses blobs
et compresse leur contenu côte à côte ; il est donc naturel de livrer ces
primitives côte à côte également. Mathématiques différentes, même exigence d'ingénierie.

## La politique d'honnêteté {#the-honesty-policy}

Les chiffres de ces pages sont mesurés, pas approximatifs. Chaque page indique
le **titre honnête** — les gains **et** les cas où ce code est en retrait par rapport à
l'état de l'art. [`lz4`]({{< relref "repos/lz4.md" >}}) **bat `pierrec/lz4` sur le taux de compression**
sur chaque corpus et **décode désormais à parité** avec le décodeur asm arm64 de `pierrec`, mais il est
**plus lent** en vitesse d'encodage, et cela est indiqué comme tel. [`blake3`]({{< relref "repos/blake3.md" >}}) est plusieurs fois plus lent qu'une implémentation AVX2 écrite à la main sur un seul cœur dans sa version par défaut en Go pur, et le dit ouvertement.
La crédibilité tient à l'honnêteté.

## Codecs de compression {#compression-codecs}

| Paquet | Format | Titre honnête |
| --- | --- | --- |
| [`lz4`]({{< relref "repos/lz4.md" >}}) | format de bloc LZ4 | **bat `pierrec/lz4` sur le taux** (texte ≈4.6 % plus petit, binaire ≈2.2 %) ; **décode à parité** avec le décodeur asm arm64 de `pierrec` (~1.0–1.4×, le battant sur ooffice/sao) ; `DecodeBlock` de la v0.5.1 ne fait aucune allocation et dispose d'un chemin rapide asm amd64/arm64, devant `liblz4` sur arm64 ; **en retrait sur la vitesse d'encodage** (~0.67–0.72× du natif arm64) — l'écart à l'encodage vient de la *recherche* de correspondances, pas du noyau SIMD d'extension de correspondance |
| [`bzip2`]({{< relref "repos/bzip2.md" >}}) | **encodeur** bzip2 (la bibliothèque standard ne fait que lire) | la v0.2.1 compresse **2.04× plus vite que la v0.2.0 sur un binaire Go et 3.05× sur une archive tar de texte** (tri de blocs SA-IS en temps linéaire ; un cœur d'un Ryzen 9 7950X, Go 1.27.5), plus vite que `bzip2 -9` sur chaque entrée mesurée sauf un binaire Go (0.964 de sa vitesse) ; **la sortie n'est pas plus petite** : +2.8 % sur le binaire, +5.6 % sur l'archive tar, +2.7 % sur 100 KiB de texte et **+13.9 % sur 106 KB de texte de type anglais**, face à `bzip2 -9` (deux tables de Huffman par bloc, là où bzip2 peut en utiliser six) |
| [`lzo`]({{< relref "repos/lzo.md" >}}) | compresseur et décodeur de blocs LZO1X + lecteur et écrivain du conteneur lzop (`.lzo`) | la v0.5.1 lit les fichiers lzop **2.5× plus vite sur un exécutable et 2.3× sur des sources Go** (30.3 à 12.2 ms et 42.6 à 18.4 ms, en bibliothèque, Ryzen 9 7950X) et écrit un exécutable 1.20× plus vite, avec une sortie environ 1.8 % plus grande sur des sources Go ; la v0.5.0 ajoute `Compress` (LZO1X-1, valide mais non identique octet pour octet à `liblzo2`) et le `Writer` du conteneur lzop ; `DecodeBlock` de la v0.4.0 est **environ 1.7× `liblzo2` sur un seul cœur sur du texte**, le décodeur LZO partagé derrière btrfs et squashfs |
| [`lzfse`]({{< relref "repos/lzfse.md" >}}) | Apple LZFSE + LZVN | compatible octet pour octet avec `liblzfse` d'Apple (aller-retour dans les deux sens) ; taux à ~1–3 % d'Apple, **décodage désormais à ~1.6–2.1×** de la référence C `-O3` d'Apple (contre ~2–3× auparavant) ; choisit automatiquement LZVN jusqu'à 4 KiB, LZFSE au-delà ; 100 % de couverture avec fuzzing sans panique sur entrée adverse |
| [`deflate`]({{< relref "repos/deflate.md" >}}) | DEFLATE (RFC 1951) | **compatible dans les deux sens au niveau du format avec `compress/flate`** (chacun décode les flux de l'autre, fuzzing différentiel) ; priorité à la justesse — **encodage compétitif sur du texte** (1.08× par défaut, **1.49× au mieux**) et json au mieux (**2.14×**), **`Inflate` sur tampon entier à 2.5 à 3 fois klauspost/compress** (classe libdeflate), `NewReader` en flux et lecteur `zlib` (v0.4.0) **environ deux fois `compress/flate` / `compress/zlib` sur les petits flux, 0 allocation par `Reset`**, et depuis la v0.4.1 en avance aussi sur les données très répétitives (~1.15×) ; extension de correspondance via SIMD `matchlen` |
| [`xz`]({{< relref "repos/xz.md" >}}) | `.xz`, LZMA2 brut, `.lzma` (décodeur) ; encodeur `.lzma` depuis la v0.4.0 | **la mémoire suit les données décodées**, pas les tailles qu'un en-tête déclare : un bloc déclarant un dictionnaire de 1–4 GiB sur 44 octets alloue 22 672 octets (`ulikunitz/xz` : ≈1 GiB et ≈1.6 GiB pour les deux premières tailles) ; plafond exact `MaxDictionary` (`ErrTooLarge`) ; les huit filtres BCJ + Delta ; les 80 fichiers de test d'XZ Utils passent ; vitesse de décodage mesurée à la v0.3.1 et publiée avec ses conditions dans le [README](https://github.com/go-compressions/xz/blob/v0.4.0/README.md#performance) (toujours plus lent que `xz -dc`, un défaut de performance ouvert) ; la v0.4.0 ajoute l'encodeur `.lzma` (portage de liblzma 5.8.4, préréglages 0–9 et extreme, **identique octet pour octet à `xz --format=lzma`** sur les entrées testées ; pas encore d'écrivain LZMA2 ni `.xz` ; vitesse d'encodage **non mesurée**) |
| [`lzfsec`]({{< relref "repos/lzfsec.md" >}}) | CLI LZFSE/LZVN | CLI cobra au-dessus de `lzfse` — `compress`/`decompress`, stdin/stdout par défaut, résumé optionnel durée+taux ; compatible avec les tubes |

## Hachages adressables par le contenu {#content-addressable-hashes}

| Paquet | Algorithme | Titre honnête |
| --- | --- | --- |
| [`blake3`]({{< relref "repos/blake3.md" >}}) | BLAKE3 (sans clé) | Go pur, vérifié face aux vecteurs officiels ; **one-shot multicœur** + ordonnancement de message précalculé ; **la version par défaut est SIMD sur les 6 architectures** (`mix4` via [go-asmgen](https://github.com/go-asmgen/asmgen)) ; chemin `archsimd` optionnel. Honnêtement : l'AVX2 écrit à la main (`lukechampine`) reste plus rapide sur un seul cœur |
| [`b3sum`]({{< relref "repos/b3sum.md" >}}) | CLI de somme de contrôle BLAKE3 | `b3sum` compatible avec la référence (`<hex>  <name>`) ; `--check`, `--length`, `--no-names` ; profite du SIMD six architectures de blake3 ; ~1.5× de bout en bout sur un fichier de 1 GiB face à la version scalaire |
| [`edonr`]({{< relref "repos/edonr.md" >}}) | Edon-R′ 512 (sans clé et ZFS avec clé) | Go pur, implémentation BSD-3 **en salle blanche** à partir de la spécification publiée, vérifiée face à l'oracle OpenZFS ; hachage SIMD multi-tampon et multicœur en cours d'ajout ; chiffres mesurés dans le README |
| [`skein`]({{< relref "repos/skein.md" >}}) | Skein-512 (Skein 1.3), avec clé | portage en Go pur de l'implémentation OpenZFS, toute longueur de sortie, prétraitement de la clé MAC ; 1092 vecteurs générés à partir des sources C d'OpenZFS ; chiffres mesurés dans le README |

La primitive SIMD de préfixe commun `matchlen`, qui alimente l'extension de correspondance de [`lz4`]({{< relref "repos/lz4.md" >}}),
vit dans la famille [go-simd](https://github.com/go-simd)
([go-simd/matchlen](https://github.com/go-simd/matchlen), la dépendance que `lz4`
épingle) — son noyau fournit un vrai SIMD sur les six cibles SIMD 64 bits de Go (amd64, arm64,
riscv64, loong64, ppc64le, s390x). **ppc64le est désormais mesuré nativement sur du vrai
silicium POWER10** ([GCC Compile Farm](https://portal.cfarm.net/), VSX, Go 1.26.4) :
l'encodage `lz4` atteint **1,8× le scalaire** (1174 contre 644 MB/s) et **bat `pierrec/lz4`**
(1174 contre 1012 MB/s), avec `mix4` de `blake3` à **4,5× le scalaire**. **riscv64 est désormais
mesuré nativement lui aussi** sur un SpacemiT X60 (RVV 1.0, un cœur faible consommation dans l'ordre —
le seul silicium RVV largement disponible ; GCC Compile Farm, Go 1.26.4) : l'encodage `lz4`
atteint **1,45× le scalaire** (110 contre 76 MB/s) et **bat `pierrec/lz4`** (110 contre 83 MB/s,
~1,32×), avec `mix4` de `blake3` à **2,9× le scalaire** ; un cœur RVV à exécution dans le désordre
ferait probablement mieux. Le chemin s390x reste
**validé sous qemu pour la justesse** (identique bit à bit au scalaire) ; son débit natif
est **en attente d'un exécuteur IBM Z** et n'est jamais cité comme titre.

Au-delà des six cibles SIMD, chaque bibliothèque (`lz4`, `lzfse`, `blake3` / `b3sum`)
**compile aussi et passe ses tests à l'identique bit à bit sur une septième architecture, ppc64
(gros-boutiste)**, sur du vrai silicium POWER9 via le chemin de repli portable — ce qui prouve la
justesse en gros-boutiste, distincte du noyau vectoriel s390x. **Six cibles SIMD,
validées sur sept architectures.**

Lisez la [méthodologie]({{< relref "methodology.md" >}}) pour la chaîne compatibilité de format → fuzzing →
matériel réel → couverture à 100 % que suit chaque dépôt.

Le code source se trouve sous
[github.com/go-compressions](https://github.com/go-compressions).
