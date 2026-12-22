---
title: "lzo"
weight: 45
---

Un codec **LZO1X** en Go pur et un lecteur et écrivain de **conteneur lzop (`.lzo`)**,
écrits à partir d'une description en prose publiée du flux d'octets : liblzo2 est
sous GPL-2.0 et ce module sous BSD-3-Clause, donc aucun code de liblzo2 n'a été lu, porté ni
adapté. Depuis la **v0.5.0**, il compresse aussi bien qu'il décompresse.
La **v0.5.1** lit les fichiers lzop jusqu'à 2,5× plus vite (2,5× sur un exécutable, 2,3× sur
des sources Go, aucun changement sur les blocs stockés) ; le format et l'API sont
inchangés.
[Dépôt →](https://github.com/go-compressions/lzo)

## Compresser {#compress}

```go
block := lzo.Compress(nil, src)                  // one raw LZO1X-1 block, appended to dst
back, err := lzo.Decompress(block, len(src))     // the decoder needs the uncompressed length
```

`Compress(dst, src []byte) []byte` est un compresseur de type LZO1X-1 : une seule sonde de hachage,
des correspondances M2/M3/M4 et des suites de littéraux. Ses blocs se décodent avec `Decompress`,
`DecodeBlock` et `lzop -d`.

- **La sortie est valide, mais pas identique octet pour octet à celle de liblzo2.** Les deux encodeurs
  choisissent des correspondances différentes : comparez en décodant, jamais par les octets.
- **`dst` et `src` ne doivent pas se chevaucher.** `Compress(buf[:0], buf)` corrompt
  l'entrée pendant qu'il la lit.
- **`MaxCompressedLen(n)`** est la taille de bloc dans le pire cas, `n + n/16 + 67`, ou
  `-1` lorsqu'elle ne tient pas dans un `int`. Dimensionnez un tampon avec elle une fois et
  `Compress` ne réalloue jamais.

**Ce que la v0.5.1 a changé.** `Compress` hache dans une table de 12 bits (16 KiB, qui
tient dans le cache L1) au lieu d'une de 14 bits, et traverse plus vite les données
incompressibles. Mesuré via le `Writer` lzop, dans la bibliothèque, sur un cœur d'un
Ryzen 9 7950X :

| entrée | v0.5.0 | v0.5.1 | vitesse | taux |
|---|---|---|---|---|
| exécutable x86-64, 17.3 MB | 52.7 ms | 43.8 ms | 1.20× | 1.834 → 1.838 |
| tar de sources Go | 63.9 ms | 62.5 ms | 1.02× | 3.879 → 3.809 (taux inférieur de 1.8 % : la sortie est plus grande) |

La sortie de `Compress` **diffère donc de celle de la v0.5.0**, octet pour octet. Elle est
toujours du LZO1X valide et tous les décodeurs la lisent, mais ne comparez ni ne hachez
les blocs compressés d'une version à l'autre. Sur des sources Go, l'écrivain est à peine plus rapide et
sa sortie légèrement plus grande : le coût y est par correspondance, non par octet.

## Le conteneur lzop {#writer}

```go
var out bytes.Buffer
w := lzo.NewWriter(&out)             // 256 KiB blocks
w.Write(data)
w.Close()                            // writes the end marker; a second Close returns the first one's error

w, err := lzo.NewWriterSize(&out, 64<<10) // another block size
```

`NewWriter` et `NewWriterSize` écrivent le conteneur que lit `lzop(1)`, et celui que
lit U-Boot pour un uImage avec `IH_COMP=lzo`. Chaque bloc porte un Adler-32 de ses données, et un bloc qui
ne rétrécit pas est stocké.

**`DefaultBlockSize` vaut 256 KiB car `lzop -d` refuse les blocs plus grands** (il
échoue avec « block size too small » à 262145 octets). `NewWriterSize` accepte
des tailles jusqu'à la plage de 64 MiB du lecteur, et renvoie `ErrBlockSize` en dehors ;
n'utilisez un bloc supérieur à 256 KiB que pour des lecteurs autres que lzop. Écrire après
`Close` renvoie `ErrClosed`.

## Un exemple {#example}

Compilé et exécuté sur la v0.5.1 :

```go
package main

import (
	"bytes"
	"fmt"
	"io"
	"log"

	"github.com/go-compressions/lzo"
)

func main() {
	src := bytes.Repeat([]byte("hello, lzo "), 1000)

	// One raw LZO1X block. dst and src must not overlap.
	block := lzo.Compress(nil, src)
	back, err := lzo.Decompress(block, len(src))
	if err != nil || !bytes.Equal(back, src) {
		log.Fatal("block round trip failed: ", err)
	}
	fmt.Println("block:", len(src), "->", len(block), "bytes; bound", lzo.MaxCompressedLen(len(src)))

	// An lzop (.lzo) container, 256 KiB blocks by default.
	var out bytes.Buffer
	w := lzo.NewWriter(&out)
	if _, err := w.Write(src); err != nil {
		log.Fatal(err)
	}
	if err := w.Close(); err != nil {
		log.Fatal(err)
	}
	r, err := lzo.NewReader(&out)
	if err != nil {
		log.Fatal(err)
	}
	got, err := io.ReadAll(r)
	if err != nil || !bytes.Equal(got, src) {
		log.Fatal("container round trip failed: ", err)
	}
	fmt.Println("lzop container round trip ok:", len(got), "bytes")
}
```

Sortie :

```text
block: 11000 -> 61 bytes; bound 11754
lzop container round trip ok: 11000 bytes
```

## Décodage {#decoding}

`DecodeBlock` (v0.4.0) décode dans votre propre tampon, à environ 1,7× `liblzo2`
sur un cœur **sur du texte** ; c'est le décodeur LZO
derrière btrfs et squashfs.

**Le `Reader` lzop l'utilise depuis la v0.5.1.** Auparavant, `NewReader` décodait chaque
bloc avec le décodeur de référence instrumenté, désormais conservé uniquement comme oracle
de test. Tous les refus sont inchangés : les mêmes erreurs de données corrompues, tronquées, surdimensionnées
et de somme de contrôle. Lecture des flux que produit le `Writer`
(`BenchmarkReader`, dans la bibliothèque, un cœur d'un Ryzen 9 7950X, médiane de 5
tours entrelacés) :

| entrée | v0.5.0 | v0.5.1 | vitesse |
|---|---|---|---|
| exécutable x86-64, 17.3 MB | 30.3 ms (571 MB/s) | 12.2 ms (1415 MB/s) | 2.5× |
| sources Go | 42.6 ms (788 MB/s) | 18.4 ms (1824 MB/s) | 2.3× |
| données aléatoires (blocs stockés) | 0.86 ms | 0.87 ms | aucun changement |

Ce sont des temps dans la bibliothèque, non des temps de processus. Le décodage sur arm64 n'a pas été
mesuré pour le `Reader`.

Les allocations pilotées par l'entrée sont bornées, et chaque limite appartient à une seule API :

- `Decompress(src, n)` : un `n` supérieur à `DefaultMaxOutput` (1 GiB) donne `ErrTooLarge`,
  et un `n` supérieur à 255 × `len(src)` (la limite d'expansion de LZO1X) donne `ErrCorrupt`,
  les deux avant toute allocation.
- `NewReader` n'a **aucun plafond total** sur un flux. Il est borné par bloc : un
  bloc supérieur à 64 MiB donne `ErrHeader`, de même qu'un bloc dont la longueur décompressée
  dépasse 255 × sa longueur compressée, et le tampon de charge utile croît avec les
  octets qui arrivent réellement.

## Tests {#tests}

Chaque bloc est jugé par le décodeur de ce module et par `lzop -d` utilisé comme boîte
noire, et les limites de distance et de longueur de chaque instruction M2/M3/M4 sont testées
directement. Une cible de fuzzing fait un aller-retour sur des entrées aléatoires.

## Licence {#license}

BSD-3-Clause.
