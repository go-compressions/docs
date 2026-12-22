---
title: "lzfsec"
weight: 80
---

[![CI](https://github.com/go-compressions/lzfsec/actions/workflows/ci.yml/badge.svg)](https://github.com/go-compressions/lzfsec/actions/workflows/ci.yml)
![coverage](https://img.shields.io/badge/coverage-100%25-brightgreen)

Une enveloppe CLI en Go pur autour de [`go-compressions/lzfse`]({{< relref "lzfse.md" >}}) — les formats de compression
**LZFSE / LZVN** d'Apple en ligne de commande.
[Dépôt →](https://github.com/go-compressions/lzfsec)

## Commandes {#commands}

```sh
lzfsec [-v] compress   [-i input] [-o output]
lzfsec [-v] decompress [-i input] [-o output]
```

- `-i` / `--input` vaut stdin par défaut.
- `-o` / `--output` vaut stdout par défaut.
- `-v` / `--verbose` (persistant) affiche sur stderr une ligne de résumé avec le nombre
  d'octets, le taux de compression (pour `compress`) et la durée écoulée :

  ```text
  compressed 65536 → 12345 bytes (18.8%) in 4.231ms
  decompressed 12345 → 65536 bytes in 1.872ms
  ```

  Sans `-v`, les deux sous-commandes restent silencieuses, de sorte que la sortie binaire sur stdout
  peut être transmise sans risque dans un tube.

## Exemples {#examples}

```sh
# Compress a file to disk.
lzfsec compress -i big.bin -o big.bin.lzfse

# Round-trip through a pipe.
cat big.bin | lzfsec compress | lzfsec decompress > restored.bin

# Show timing + ratio.
lzfsec -v compress -i big.bin -o big.bin.lzfse
```

## Compilation {#build}

```sh
go build ./cmd/lzfsec        # or: task build
```

## Couverture {#coverage}

`task test` rapporte **100 % de couverture des instructions** (`cover.out`) sur les quatre
sous-paquets :

| Package                     | Rôle                                |
| --------------------------- | ----------------------------------- |
| `cmd/lzfsec`                | `main` et commande racine cobra     |
| `cmd/lzfsec/compress`       | sous-commande `compress`            |
| `cmd/lzfsec/decompress`     | sous-commande `decompress`          |
| `cmd/lzfsec/internal/cmdio` | utilitaires d'E/S stdin/stdout/fichier partagés |

Le paquet fournit un [Taskfile](https://taskfile.dev) (`task lint|build|test|ci`)
utilisé à la fois par le développement local et la CI ; Renovate fusionne automatiquement les mises à jour
`gomod` de niveau patch/mineur.

## Licence {#license}

BSD-3-Clause.
