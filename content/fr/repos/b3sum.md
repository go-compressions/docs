---
title: "b3sum"
weight: 110
---

[![CI](https://github.com/go-compressions/b3sum/actions/workflows/ci.yml/badge.svg)](https://github.com/go-compressions/b3sum/actions/workflows/ci.yml)
![coverage](https://img.shields.io/badge/coverage-100%25-brightgreen)

`b3sum` en Go pur, **sans cgo** — affiche et vérifie les sommes de contrôle **BLAKE3** de fichiers
et de stdin. La sortie est compatible avec celle de l'outil de référence
[`b3sum`](https://github.com/BLAKE3-team/BLAKE3) : `<hex>  <name>`. Un seul
binaire statique, sans chaîne d'outils C. Construit sur
[go-compressions/blake3](https://github.com/go-compressions/blake3).
[Dépôt →](https://github.com/go-compressions/b3sum)

## Utilisation {#usage}

```console
$ b3sum file.iso
e3b0c442...  file.iso

$ b3sum *.tar.gz > SUMS
$ b3sum --check SUMS
archive-1.tar.gz: OK
archive-2.tar.gz: OK

$ printf abc | b3sum --no-names
6437b3ac38465133ffb63b75273a8db548c558465d79db03fd359c6cd5bd9d85
```

```
b3sum [--length N] [--no-names] [FILE...]   # hash files (or stdin with - / none)
b3sum --check [FILE...]                      # verify checksums read from FILE(s)
```

- `--length N`, `-l N` — produit N octets (32 par défaut).
- `--check`, `-c` — vérifie les lignes `<hex>  <name>` ; affiche `<name>: OK` / `FAILED`,
  se termine avec un code non nul en cas de divergence.
- `--no-names` — n'affiche que le condensat.

## Performance {#performance}

`b3sum` hache chaque fichier en une seule passe, et profite donc des noyaux SIMD
multicœurs de la bibliothèque sous-jacente. Depuis blake3 **v0.5.0**, la **version par défaut est
accélérée en SIMD sur les six cibles 64 bits** — sans cgo, sans `GOEXPERIMENT` —
grâce à de l'assembleur généré par [go-asmgen](https://github.com/go-asmgen/asmgen) pour la
fonction de ronde `mix4` : NEON (arm64), SSE2 (amd64), LSX (loong64), RVV (riscv64),
VSX (ppc64le) et la vector facility (s390x, gros-boutiste). Il est identique bit à bit au
chemin scalaire (vérifié face aux vecteurs BLAKE3 officiels) et retombe sur le
scalaire pour les petites entrées. b3sum hérite des six architectures sans changement de code.
**ppc64le est désormais mesuré nativement sur du vrai silicium POWER10**
([GCC Compile Farm](https://portal.cfarm.net/), VSX, Go 1.26.4) : `mix4` atteint
**4,5× le scalaire**. **riscv64 est désormais mesuré nativement lui aussi** sur un SpacemiT X60 (RVV
1.0, un cœur faible consommation dans l'ordre — le seul silicium RVV largement disponible ; GCC
Compile Farm, Go 1.26.4) : `mix4` atteint **2,9× le scalaire** ; un cœur RVV à exécution dans le désordre
ferait probablement mieux. Le chemin s390x reste validé sous qemu (correct + identique bit à bit),
avec un débit natif en attente d'un exécuteur IBM Z.

Au-delà des six cibles SIMD, la bibliothèque `b3sum` **compile aussi et passe ses
tests à l'identique bit à bit sur une septième architecture, ppc64 (gros-boutiste)**, sur du vrai silicium
POWER9 via le chemin de repli portable — six cibles SIMD, validées sur sept
architectures.

Hachage d'un fichier de 1 GiB (Apple Silicon, cache de pages chaud) :

| build | durée | débit | accélération |
|---|---|---|---|
| scalaire (blake3 ≤ v0.3.0) | ~0.51 s | ~2.0 GB/s | 1.0× |
| **SIMD (blake3 ≥ v0.4.0, par défaut)** | **~0.34 s** | **~3.0 GB/s** | **~1.5×** |

Le noyau sous-jacent par segment (*chunk*) est ~3–4× plus rapide que le scalaire ; b3sum de bout en bout
gagne moins à cause des E/S fichier et du hachage de l'arbre/des nœuds parents. Aucun drapeau nécessaire.

### Alternative : build archsimd {#alternative-archsimd-build}

La bibliothèque dispose aussi d'une seconde implémentation SIMD utilisant les intrinsèques
expérimentaux `simd/archsimd` de Go (AVX2 amd64 sur Go 1.26+, arm64 sur Go 1.27+). Un
binaire amd64 `…-simd-experimental` est publié à côté de ceux par défaut à des fins de
comparaison :

```sh
GOEXPERIMENT=simd go build ./cmd/b3sum
```

## Licence {#license}

BSD-3-Clause.
