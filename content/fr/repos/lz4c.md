---
title: "lz4c"
weight: 70
---

[![CI](https://github.com/go-compressions/lz4c/actions/workflows/ci.yml/badge.svg)](https://github.com/go-compressions/lz4c/actions/workflows/ci.yml)
![coverage](https://img.shields.io/badge/coverage-100%25-brightgreen)

Un CLI en Go pur pour [`go-compressions/lz4`]({{< relref "lz4.md" >}}) — le **format de bloc LZ4** en
ligne de commande, sous la forme d'un unique binaire statique sans CGO.
[Dépôt →](https://github.com/go-compressions/lz4c)

## Utilisation {#usage}

```sh
lz4c [-d] [-i input] [-o output] [-v]
```

- Compresse par défaut ; `-d` / `--decompress` décompresse.
- `-i` / `--input` vaut stdin par défaut.
- `-o` / `--output` vaut stdout par défaut.
- `-v` / `--verbose` écrit sur stderr une ligne de synthèse avec le nombre
  d'octets, le taux de compression (compression seulement) et le temps écoulé :

  ```text
  compressed 65536 → 12345 bytes (18.8%) in 4.231ms
  decompressed 12345 → 65536 bytes in 1.872ms
  ```

  Sans `-v`, lz4c reste silencieux, de sorte que la sortie binaire sur stdout
  peut être redirigée sans risque dans un tube.

## Exemples {#examples}

```sh
# Compress a file to disk.
lz4c -i big.bin -o big.bin.lz4

# Round-trip through a pipe.
cat big.bin | lz4c | lz4c -d > restored.bin

# Show timing + ratio.
lz4c -v -i big.bin -o big.bin.lz4
```

## Format de conteneur {#container-format}

lz4c utilise le codec de *bloc* LZ4 de la bibliothèque `lz4`, et un bloc
n'enregistre pas sa longueur décompressée. lz4c place un en-tête fixe de 12 octets
avant chaque bloc afin qu'un flux soit autodescriptif. Ce n'est pas la trame
`.lz4` standard, que la bibliothèque sait aussi lire et écrire
([trame standard]({{< relref "lz4.md#standard-frame" >}})) :

```text
magic   [4]byte  // "LZ4C"
rawLen  uint64   // little-endian length of the original data
...block...      // a standard LZ4 block, byte-for-byte
```

La charge utile qui suit l'en-tête est un bloc LZ4 standard non modifié et reste
compatible sur le fil avec [`pierrec/lz4`](https://github.com/pierrec/lz4) :
retirez l'en-tête de 12 octets et tout décodeur de bloc LZ4 consomme le reste.

## Compilation {#build}

```sh
go build ./cmd/lz4c        # or: task build
```

## Couverture {#coverage}

`task test` rapporte **100% de couverture des instructions** sur les trois
paquets :

| Paquet                     | Rôle                                  |
| -------------------------- | ------------------------------------- |
| `cmd/lz4c`                 | `main` et la commande racine cobra    |
| `cmd/lz4c/lz4io`           | encadrement du conteneur sur les blocs LZ4 |
| `cmd/lz4c/internal/cmdio`  | utilitaires d'E/S partagés stdin/stdout/fichier |

Le paquet fournit un [Taskfile](https://taskfile.dev) (`task lint|build|test|ci`)
utilisé à la fois en développement local et en CI ; Renovate fusionne
automatiquement les mises à jour `gomod` de niveau correctif ou mineur.

## Licence {#license}

BSD-3-Clause.
