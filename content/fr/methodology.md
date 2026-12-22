---
title: "Méthodologie — la boîte à outils de validation"
linkTitle: "Méthodologie"
weight: 20
---

Un codec ou un hachage n'est pas « terminé » parce qu'il fait l'aller-retour sur une entrée et est rapide
sur une machine. Dans go-compressions, il est terminé lorsqu'il est **prouvé compatible** avec
la référence avec laquelle il interopère, **prouvé sûr** sur des entrées adverses, et
**mesuré honnêtement** sur du matériel représentatif. Chaque dépôt suit la même
chaîne.

## 1. Compatibilité de format avec la référence {#1-wire-compatibility-with-the-reference}

Ce ne sont pas de nouveaux formats — ce sont des implémentations en salle blanche, en Go pur, de formats
**existants** ; l'exigence est donc l'interopérabilité au niveau de l'octet avec la
référence canonique :

| dépôt | référence | compatibilité prouvée |
| --- | --- | --- |
| [lz4]({{< relref "repos/lz4.md" >}}) | le format de bloc LZ4 / `pierrec/lz4` | les blocs sont mutuellement décodables avec `pierrec` **dans les deux sens**, vérifié sur arm64 et amd64 |
| [deflate]({{< relref "repos/deflate.md" >}}) | DEFLATE (RFC 1951) / `compress/flate` de la bibliothèque standard | les flux de `flate.NewWriter` se décodent via notre `NewReader` et les flux de notre `Writer` se décodent via `flate.NewReader`, tous deux jusqu'aux octets d'origine — **bidirectionnel**, fuzzing différentiel |
| [lzfse]({{< relref "repos/lzfse.md" >}}) | la bibliothèque C `liblzfse` d'Apple | les données de `liblzfse` font l'aller-retour via `Decompress` ; la sortie de `Compress` se décode avec `liblzfse` sans modification ; chaque nombre magique de bloc qu'Apple émet (`bvx-`/`bvx1`/`bvx2`/`bvxn`/`bvx$`) est géré |
| [blake3]({{< relref "repos/blake3.md" >}}) | les vecteurs de test officiels de BLAKE3 | chaque condensat (scalaire, multicœur et chaque chemin SIMD) est vérifié **identique bit à bit** aux vecteurs publiés |
| [b3sum]({{< relref "repos/b3sum.md" >}}) | la CLI `b3sum` de référence | le format de sortie `<hex>  <name>` correspond ; `--check` analyse les fichiers `SUMS` de référence |

Les enveloppes cgo des références C (plus rapides encore, mais nécessitant une chaîne d'outils C) sont
explicitement **hors périmètre** — ceci est le niveau en Go pur.

## 2. Du SIMD là où il se justifie (et seulement là) {#2-simd-where-it-earns-its-place-and-only-there}

L'accélération est superposée derrière des build tags, jamais au détriment de la portabilité ni de
la justesse :

- [`matchlen`](https://github.com/go-simd/matchlen) — le noyau de préfixe commun LZ
  auquel [`lz4`]({{< relref "repos/lz4.md" >}}) délègue `LZ4_count`
  (via `go-simd/matchlen`) — fournit un **vrai SIMD sur les six** cibles 64 bits de Go (amd64 SSE2, arm64 NEON,
  riscv64 RVV, loong64 LSX, ppc64le VSX, s390x vector facility), généré par
  [go-asmgen](https://github.com/go-asmgen/asmgen). `lz4` n'a besoin d'aucun changement de code pour
  en profiter.
- [`blake3`]({{< relref "repos/blake3.md" >}}) — la **version par défaut** est accélérée en SIMD sur les
  six architectures via une fonction de ronde `mix4` générée par go-asmgen, identique bit à bit au
  scalaire et retombant sur le scalaire pour les petites entrées. Un second chemin
  expérimental utilise les intrinsèques `simd/archsimd` de Go (amd64 sur Go 1.26+, arm64 sur Go
  1.27+) et s'active à la demande derrière `GOEXPERIMENT=simd`.
- Les optimisations en Go pur qui ne demandent **aucun** assembleur sont appliquées en premier :
  `blake3` intègre la permutation de message de chaque ronde dans une table de correspondance et hache
  des segments (*chunks*) indépendants sur tous les cœurs ; `lz4` utilise un hachage de 6 octets, une sonde à 3 positions
  et une correspondance paresseuse.

Là où le SIMD ne se justifie **pas** — p. ex. l'étape de codage entropique d'un
codec, où le temps passe dans FSE/Huffman plutôt que dans une boucle interne vectorisable —
il est laissé de côté, et la page explique pourquoi.

## 3. Fuzzing face à la référence et face aux données aberrantes {#3-fuzz-against-the-reference-and-against-garbage}

Deux types de fuzzing s'exécutent sur chaque codec :

- **Fuzzing différentiel / aller-retour** face à la référence : une entrée arbitraire est
  compressée puis décompressée (et décodée en croisé avec la référence lorsque c'est
  applicable), en vérifiant une restitution identique octet pour octet.
- **Fuzzing de corruption / données aléatoires aberrantes** vérifiant l'**absence de panique** : un décodeur alimenté
  d'octets adverses ou tronqués doit renvoyer une erreur, jamais planter. Le décodeur de `lzfse`
  est ainsi prouvé sûr à appeler sur une entrée arbitraire.

Les hachages sont soumis au fuzzing pour l'équivalence flux/one-shot (les `Sum256`/`Sum512`
multicœurs doivent être égaux au `Hasher` mono-thread) et vérifiés
identiques bit à bit aux vecteurs officiels sur chaque chemin de code, y compris chaque noyau
SIMD.

## 4. Valider et mesurer sur du matériel réel {#4-validate-and-benchmark-on-real-hardware}

La justesse est prouvée face à la référence ; les mesures phares proviennent
d'exécutions **natives**, pas de l'émulation :

- **arm64 natif** (la machine de développement Apple silicon) pour les noyaux NEON et les
  chiffres de débit publiés.
- **amd64 natif / QEMU** pour les recoupements — sous QEMU x86_64 (TCG), les MB/s absolus
  sont faibles et bruités et ne sont **jamais cités comme titre** ; il ne sert qu'à
  prouver que la sortie compressée est identique octet pour octet à l'exécution arm64 et se décode
  dans les deux sens avec la référence.
- **ppc64le natif** sur du vrai silicium POWER10
  ([GCC Compile Farm](https://portal.cfarm.net/), VSX, Go 1.26.4, juin 2026).
  La réserve « performance POWER native en attente » est désormais levée pour ppc64le : l'encodage
  `lz4` (accéléré par matchlen) atteint **1,8× le scalaire** (1174 contre 644 MB/s) et
  **bat `pierrec/lz4`** (1174 contre 1012 MB/s), et `mix4` de `blake3` atteint **4,5×
  le scalaire**.
- **riscv64 natif** sur un vrai SpacemiT X60
  ([GCC Compile Farm](https://portal.cfarm.net/), RVV 1.0, Go 1.26.4, juin 2026).
  Le X60 est un cœur faible consommation dans l'ordre et le seul silicium RVV
  largement disponible ; un cœur RVV à exécution dans le désordre ferait probablement mieux. La réserve « performance RVV native
  en attente » est désormais levée pour riscv64 : l'encodage `lz4` (accéléré par matchlen)
  atteint **1,45× le scalaire** (110 contre 76 MB/s) et **bat `pierrec/lz4`** (110 contre 83
  MB/s, ~1,32×), `mix4` de `blake3` atteint **2,9× le scalaire** (3024 contre 8782 ns) avec
  `FillChunk` ~2,0× (275 contre 137 MB/s), et `matchlen` atteint **~5,8× le scalaire** (1236
  contre 214 MB/s).
- **s390x reste validé sous qemu pour la justesse, performance native en attente.** Les
  noyaux `matchlen` et `blake3` exécutent les vecteurs officiels et les suites différentielles
  identiques octet pour octet sous QEMU, et sur **s390x gros-boutiste** la sortie vectorielle est
  prouvée exacte bit à bit — mais il n'existe **aucun exécuteur IBM Z hébergé par GitHub**, de sorte que le
  débit natif n'est pas mesuré et n'est volontairement pas inventé à partir d'exécutions émulées.
- **Septième architecture : ppc64 (gros-boutiste), validée en compilation + tests.** Sur du vrai
  silicium POWER9, chaque bibliothèque (`lz4`, `lzfse`, `blake3` / `b3sum`) compile et
  passe ses tests **à l'identique bit à bit via le chemin de repli portable** — distinct du
  noyau vectoriel s390x. Le SIMD reste à six cibles ; la justesse est **validée sur
  sept architectures**.

## 5. 100 % de couverture des instructions, imposée par une barrière de CI {#5-100-statement-coverage-enforced-as-a-ci-gate}

Chaque dépôt impose **100 % de couverture des instructions Go** en CI — le job de CI échoue en dessous de
100 %. Des tests forcés exercent **chaque branche de répartition** (chaque chemin SIMD et le repli
scalaire) directement sur l'exécuteur natif, quel que soit le choix que le processeur à l'exécution
ferait autrement, de sorte qu'aucune branche n'échappe à la mesure.

{{< callout type="info" >}}
**Ce que mesure la couverture**

Le chiffre ne concerne que le **code Go**. Les noyaux SIMD `.s` générés ne sont
pas mesurés par `go test -cover` ; ils sont validés par les tests différentiels
face à la référence ainsi que par les cibles de fuzzing. « 100 % de couverture » signifie donc
*chaque instruction Go, y compris chaque branche de repli* — et
l'assembleur est couvert par la suite de justesse, pas par le compteur de couverture.
{{< /callout >}}

## Pourquoi c'est important {#why-this-matters}

La combinaison — interopérabilité au niveau de l'octet avec la référence canonique, fuzzing
qui prouve à la fois la fidélité de l'aller-retour et l'absence de panique, validation sur
matériel réel qui refuse de se fier à l'émulation pour les chiffres phares (et
validation de justesse sous qemu là où aucun exécuteur natif n'existe), et une barrière de couverture
qui refuse de livrer une branche non exercée — est ce qui permet à go-compressions de publier des chiffres
**honnêtes** : `lz4` dit clairement qu'il bat `pierrec` sur le taux et
décode à parité avec son décodeur asm arm64, tout en étant en retrait sur la vitesse d'encodage, et
le Go pur par défaut de `blake3` est ouvertement en retrait par rapport à l'AVX2 écrit à la main
sur un seul cœur, tandis que les deux font de la portabilité et de la justesse bit à bit
des exigences non négociables.
