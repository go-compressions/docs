---
title: "lzfse"
weight: 50
---

[![CI](https://github.com/go-compressions/lzfse/actions/workflows/ci.yml/badge.svg)](https://github.com/go-compressions/lzfse/actions/workflows/ci.yml)
![coverage](https://img.shields.io/badge/coverage-100%25-brightgreen)

Implémentation en Go pur des formats de compression **LZFSE** et **LZVN** d'Apple.
Compatible octet pour octet avec l'implémentation C de référence `liblzfse` : les
données compressées par `liblzfse` passent un aller-retour par `Decompress`, et
les données produites par `Compress` sont décodées par `liblzfse` sans
modification.
[Dépôt →](https://github.com/go-compressions/lzfse)

## API {#api}

```go
import "github.com/go-compressions/lzfse"

compressed, err := lzfse.Compress(payload)
if err != nil { /* ... */ }

decoded, err := lzfse.Decompress(compressed)
if err != nil { /* ... */ }
```

```go
func Compress(src []byte) ([]byte, error)
func Decompress(src []byte) ([]byte, error)
```

`Compress` choisit le format automatiquement : les entrées ≤ 4 KiB sont émises
sous forme d'un bloc LZVN (un bloc `bvxn` suivi d'un `bvx$` de fin de flux) ; les
entrées plus grandes sont émises sous forme de blocs LZFSE (en-têtes V1/V2 +
flux codés en FSE). `Decompress` gère tous les nombres magiques de bloc que la
référence d'Apple émet :

| Magique | Octets | Signification                     |
| ------ | ----- | ---------------------------------- |
| `bvx-` | `2D…` | Données non compressées (passage direct) |
| `bvx1` | `31…` | LZFSE V1 (table de fréquences non compressée) |
| `bvx2` | `32…` | LZFSE V2 (codes de longueur variable)   |
| `bvxn` | `6E…` | Bloc LZVN                         |
| `bvx$` | `24…` | Marqueur de fin de flux               |

LZFSE est LZVN suivi d'une étape d'entropie (FSE/Huffman) ; c'est dans cette
étape que passe le temps du codec, elle reste donc en Go pur scalaire — il n'y a
pas de boucle critique vectorisable à accélérer comme pour un chercheur de
correspondances LZ.

## Utilisateurs {#consumers}

- [`go-compressions/lzfsec`]({{< relref "lzfsec.md" >}}) — enveloppe CLI
  (`lzfsec compress|decompress`).
- `github.com/go-filesystems/apfs` — décompression transparente `decmpfs` d'APFS
  pour les types 7 / 8 / 11 / 12 (LZVN / LZFSE, variantes en ligne et en fork de
  ressources).
- `github.com/go-diskimages/tart-oci` — décompression des couches Tart.

## Performances {#performance}

Mesuré sur un seul cœur d'Apple M4 Max face à la référence C `liblzfse` d'Apple
compilée en `-O3` (sa version la plus rapide), chronométré en mémoire sur le
corpus Silesia.

- **Ratio — à parité.** La taille compressée suit celle d'Apple à ~1–3 % près sur
  des données réelles (p. ex. dickens 0,391 contre 0,379, samba 0,240 contre
  0,241, nci 0,099 contre 0,096) ; au même niveau sur les entrées synthétiques.
- **Décodage — désormais proche.** Deux passes de travail sur le chemin de
  décodage (copie en bloc tenant compte du chevauchement + recharge FSE par mots,
  puis une boucle LMD à écriture indexée avec copies courtes fixes de 16 octets
  et tampon de travail réutilisé par bloc, 2026-06-24) ont rendu le décodage
  **1,1–1,6× plus rapide** que le décodeur précédent et ont réduit l'écart avec la
  référence C `-O3` d'Apple de **~2–3×** à **~1,6–2,1×** — les fichiers réels se
  décodent désormais à ~½–0,6× de la référence (dickens 611 contre 1281 MB/s).
- **Vitesse de compression — toujours en retard.** L'encodage tourne à environ
  ¼–⅓ de la référence (dickens 33 contre 124 MB/s) ; le chercheur de
  correspondances est la prochaine cible.

{{< callout type="info" >}}
**Compatibilité croisée (limite connue)**

La disposition de notre flux de bits FSE V2 n'est **pas encore identique octet
pour octet** à celle d'Apple : un flux que nous produisons ne se décode pas avec
le CLI `lzfse` d'Apple, et inversement, bien que les deux utilisent le nombre
magique `bvx2`. L'aller-retour au sein de notre propre codec est correct, et les
flux produits par Apple passent un aller-retour par notre `Decompress`.
L'interopérabilité exacte au bit près dans le sens *encodage* est suivie comme
action ouverte.
{{< /callout >}}

## Couverture et sûreté {#coverage-and-safety}

`task test` rapporte **100% de couverture des instructions** (`cover.out`). Les
suites de fuzzing de corruption et de données aléatoires vérifient l'**absence de
panique**, de sorte que le décodeur peut être appelé sans risque sur une entrée
hostile : de mauvaises données renvoient une erreur au lieu de planter. Le paquet
fournit un [Taskfile](https://taskfile.dev) (`task lint|build|test|ci`) utilisé à
la fois en développement local et en CI ; Renovate fusionne automatiquement les
mises à jour `gomod` de niveau correctif ou mineur.

## Entrée non fiable {#untrusted-input}

Depuis la v0.6.0, toute taille déclarée par un flux est vérifiée avant que
quoi que ce soit soit alloué à partir d'elle. `Decompress` est plafonné à
`DefaultMaxOutput` (1 GiB), `DecompressLimit` fixe un autre plafond, et un
dépassement renvoie `ErrTooLarge`.

## Licence {#license}

BSD-3-Clause.
