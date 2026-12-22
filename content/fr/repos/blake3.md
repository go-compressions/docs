---
title: "blake3"
weight: 100
---

[![CI](https://github.com/go-compressions/blake3/actions/workflows/ci.yml/badge.svg)](https://github.com/go-compressions/blake3/actions/workflows/ci.yml)
![coverage](https://img.shields.io/badge/coverage-100%25-brightgreen)

Implémentation en Go pur, sans cgo, de la fonction de hachage cryptographique **BLAKE3** (mode par défaut,
sans clé), vérifiée face aux vecteurs de test officiels de BLAKE3. Un unique paquet
sans dépendance, avec 100 % de couverture de test.
[Dépôt →](https://github.com/go-compressions/blake3)

## API {#api}

```go
import "github.com/go-compressions/blake3"

sum := blake3.Sum256(data)            // [32]byte
sum512 := blake3.Sum512(data)         // [64]byte

h := blake3.New()                     // streaming (hash.Hash-style)
h.Write(part1); h.Write(part2)
digest := h.Sum(nil)                  // 32-byte digest

var xof [131]byte                     // extendable output (XOF)
h.Digest(xof[:])
```

- `Sum256(data) [32]byte`, `Sum512(data) [64]byte`
- `New() *Hasher` avec `Write`, `Sum(b) []byte`, `Reset`, `Size`, `BlockSize`,
  et `Digest(out []byte)` pour une sortie extensible de longueur arbitraire.

Mode de hachage par défaut (sans clé) uniquement ; les modes à clé et de dérivation de clé ne sont pas implémentés.

## Optimisations en Go pur (sans assembleur) {#pure-go-optimisations-no-assembly}

Deux optimisations s'appliquent sans aucun assembleur, sur chaque `GOARCH` :

- **Ordonnancement de message précalculé** — la permutation des mots de message à chaque ronde est
  intégrée dans une table de correspondance `[7][16]` à l'initialisation, de sorte que la fonction de compression
  indexe directement le message d'origine au lieu de permuter physiquement un tableau de
  16 mots six fois par bloc.
- **Hachage one-shot multicœur** — l'arbre de segments (*chunk tree*) de BLAKE3 rend les valeurs de chaînage
  de chaque segment indépendantes ; `Sum256`/`Sum512` les calculent donc sur tous les cœurs du processeur
  (`runtime.NumCPU()`) ; la fusion peu coûteuse de l'arbre en `O(segments)` reste séquentielle.
  Les entrées de moins de 16 segments (16 KiB) sont hachées en ligne pour éviter le surcoût des goroutines.
  Le résultat est identique octet pour octet à celui du `Hasher` en flux.

Débit représentatif sur une machine à 16 cœurs (`Sum256`) :

| Entrée | Ce paquet | Notes |
| --- | --- | --- |
| 2 KiB | ~0.35 GB/s | un seul segment — chemin scalaire uniquement |
| 64 KiB | ~0.9 GB/s | le parallélisme entre en jeu |
| 1 MiB | ~1.8 GB/s | |
| 16 MiB | ~2.1 GB/s | évolue avec les cœurs |

Le `Hasher` en flux (`Write`/`Sum`/`Digest`) est mono-thread par conception ;
utilisez `Sum256`/`Sum512` pour le hachage one-shot de grands tampons afin d'obtenir l'accélération
parallèle.

## Chemin SIMD par défaut (six architectures, sans GOEXPERIMENT) {#default-simd-path-all-six-arches-no-goexperiment}

Depuis la **v0.5.0**, la **version par défaut est accélérée en SIMD sur les six** cibles
64 bits — sans cgo, sans `GOEXPERIMENT` — grâce à de l'assembleur généré par
[go-asmgen](https://github.com/go-asmgen/asmgen) pour la fonction de ronde
`mix4` : NEON (arm64), SSE2 (amd64), LSX (loong64), RVV (riscv64),
VSX (ppc64le) et la vector facility (s390x, **gros-boutiste**). Il est
identique bit à bit au chemin scalaire (vérifié face aux vecteurs BLAKE3 officiels)
et retombe sur le scalaire pour les petites entrées. **ppc64le est désormais mesuré nativement sur du
vrai silicium POWER10** ([GCC Compile Farm](https://portal.cfarm.net/), VSX,
Go 1.26.4) : `mix4` atteint **4,5× le scalaire**. **riscv64 est désormais mesuré nativement lui aussi**
sur un SpacemiT X60 (RVV 1.0, un cœur faible consommation dans l'ordre — le seul silicium
RVV largement disponible ; GCC Compile Farm, Go 1.26.4) : `mix4` atteint **2,9× le scalaire** (3024 contre
8782 ns) avec `FillChunk` ~2,0× (275 contre 137 MB/s) ; un cœur RVV à exécution dans le désordre ferait
probablement mieux. Le chemin s390x reste validé sous qemu
(correct + identique bit à bit), avec un débit natif en attente d'un exécuteur IBM Z.

Au-delà des six cibles SIMD, `blake3` **compile aussi et passe ses tests
à l'identique bit à bit sur une septième architecture, ppc64 (gros-boutiste)**, sur du vrai silicium POWER9
via le chemin de repli portable — six cibles SIMD, validées sur sept
architectures.

## Chemin archsimd expérimental (`GOEXPERIMENT=simd`) {#experimental-archsimd-path-goexperimentsimd}

Un second chemin SIMD, activable à la demande, utilise les intrinsèques expérimentaux
[`simd/archsimd`](https://pkg.go.dev/simd/archsimd) de Go (toujours du Go pur —
pas de `.s`). Il ne compile que sous `GOEXPERIMENT=simd` :

- **AVX2 amd64** (`blake3_simd_amd64.go`, Go 1.26+) hache **8 segments complets à
  la fois**, un segment par voie de 256 bits.
- **NEON arm64** (`blake3_simd_arm64.go`, Go 1.27+) hache **4 segments par voie**
  (`Uint32x4`).

```sh
GOEXPERIMENT=simd go test ./...      # requires Go 1.26+ (amd64) / 1.27+ (arm64)
```

Les deux sont identiques bit à bit au scalaire face aux vecteurs officiels. Mesuré nativement
sur un Apple M4 Max (NEON) :

| entrée | scalaire | archsimd NEON | Δ |
| --- | --- | --- | --- |
| 2 KiB | 337 MB/s | 335 MB/s | égalité (un seul segment — pas de SIMD) |
| 64 KiB | 841 MB/s | 841 MB/s | égalité (repli scalaire) |
| 1 MiB | 1791 MB/s | 2452 MB/s | **+37%** |
| 16 MiB | 2350 MB/s | 3297 MB/s | **+40%** |

Le noyau ne bascule en SIMD qu'à partir d'au moins `NumCPU` lots de segments
(point de croisement mesuré : le scalaire gagne à 64 KiB, NEON gagne à partir de 80 KiB — juste à
lots ≈ NumCPU), de sorte que la version SIMD n'est jamais plus lente que le scalaire, quelle que soit la taille.

## Verdict honnête {#honest-verdict}

Une implémentation AVX2 écrite à la main comme
[`lukechampine.com/blake3`](https://github.com/lukechampine/blake3) reste
plusieurs fois plus rapide sur un seul cœur. La version par défaut sacrifie délibérément cet avantage
au profit de la portabilité vers chaque `GOARCH` et d'une auditabilité triviale, tandis que les
chemins go-asmgen et archsimd comblent une bonne partie de l'écart sans quitter le Go pur.

## Licence {#license}

BSD-3-Clause.
