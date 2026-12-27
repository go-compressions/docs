---
title: "bzip2"
weight: 47
---

Un **encodeur et un décodeur** bzip2 en Go pur : `CGO_ENABLED=0`, pour toutes les
cibles que Go prend en charge. Le `compress/bzip2` de la bibliothèque standard ne
fait que lire, sur un seul cœur. Ce paquet écrit aussi, lit 1,6 à 1,9 fois plus
vite que lui sur un cœur, et utilise plusieurs cœurs dans les deux sens.
[Dépôt →](https://github.com/go-compressions/bzip2)

## Écrire {#write}

```go
z, err := bzip2.NewWriterLevel(w, 9) // or bzip2.NewWriter(w) for the default level
io.Copy(z, src)
z.Close()                            // the stream is complete only after this returns
```

`NewWriterLevel(w, 1..9)` fixe la **taille de bloc**, de 100 Ko à 900 Ko. Ce n'est
pas un réglage d'effort : bzip2 fait le même travail dans tous les cas, et un bloc
plus grand donne à la transformée plus de redondance à trouver.

## Lire {#read}

```go
r := bzip2.NewReader(src)
defer r.Close()
io.Copy(dst, r)
```

Le lecteur vérifie la somme de contrôle de chaque bloc et celle du flux. Des flux
écrits l'un après l'autre sont lus comme un seul, comme le fait `bzip2 -d`. Avec
`WithConcurrency(1)`, un `Reader` réutilisé par `Reset` n'alloue rien par flux.

Des données invalides sont signalées par une `StructuralError`, et un flux tronqué
par `io.ErrUnexpectedEOF`. Le type `StructuralError` appartient à **ce** paquet :
`errors.As` avec le type de `compress/bzip2` ne le reconnaît pas.

### Un seul flux, exactement {#single-stream}

Depuis la v0.5.0, `WithSingleStream()` accepte un flux et rien après lui :

```go
r := bzip2.NewReaderOptions(src, bzip2.WithSingleStream())
```

Tout ce qui suit donne une `StructuralError`, « data after the end of the
stream », une fois rendus les octets du premier flux. Cette option sert aux
formats qui contiennent un seul flux et dont les autres lecteurs s'arrêtent là.
Sans elle, votre programme et ces lecteurs voient des contenus différents dans le
même fichier.

## Plusieurs cœurs {#cores}

```go
z, err := bzip2.NewWriterOptions(w, bzip2.WithLevel(9), bzip2.WithConcurrency(4))
r := bzip2.NewReaderOptions(src, bzip2.WithConcurrency(4))
```

La valeur par défaut est `runtime.GOMAXPROCS(0)`, plafonnée à `MaxConcurrency`
(64) ; `WithConcurrency(1)` est le chemin série. Les octets compressés sont les
mêmes quel que soit ce nombre. Appelez `Close` sur un `Reader` dont vous
interrompez la lecture : cela arrête ses goroutines.

Plus de cœurs demandent plus de mémoire. Pour 24 Mo de texte au niveau 9, octets
alloués :

| cœurs | compression | décompression |
|---|---|---|
| 1 | 15,7 Mo | 3,7 Mo |
| 2 | 26,0 Mo | 30,3 Mo |
| 4 | 43,5 Mo | 41,8 Mo |
| 8 | 78,2 Mo | 64,7 Mo |

## Un exemple {#example}

Compilé et exécuté avec la v0.5.0 :

```go
package main

import (
	"bytes"
	stdbzip2 "compress/bzip2"
	"fmt"
	"io"
	"log"

	"github.com/go-compressions/bzip2"
)

func main() {
	src := bytes.Repeat([]byte("the quick brown fox jumps over the lazy dog\n"), 5000)

	var out bytes.Buffer
	z, err := bzip2.NewWriterLevel(&out, 9) // level 9 = 900 KB blocks
	if err != nil {
		log.Fatal(err)
	}
	if _, err := z.Write(src); err != nil {
		log.Fatal(err)
	}
	if err := z.Close(); err != nil { // the stream is complete only after this returns
		log.Fatal(err)
	}
	one := out.Bytes()

	// The standard library reads it back, and so does this package.
	std, err := io.ReadAll(stdbzip2.NewReader(bytes.NewReader(one)))
	if err != nil || !bytes.Equal(std, src) {
		log.Fatal("compress/bzip2: ", err)
	}
	r := bzip2.NewReader(bytes.NewReader(one))
	defer r.Close()
	got, err := io.ReadAll(r)
	if err != nil || !bytes.Equal(got, src) {
		log.Fatal("bzip2: ", err)
	}
	fmt.Println(len(src), "->", len(one), "bytes, read back by both decoders")

	// Two streams, one after the other: appended by default, refused on request.
	two := append(bytes.Clone(one), one...)
	all := bzip2.NewReader(bytes.NewReader(two))
	defer all.Close()
	n, err := io.Copy(io.Discard, all)
	fmt.Println("default:", n, err)

	single := bzip2.NewReaderOptions(bytes.NewReader(two), bzip2.WithSingleStream())
	defer single.Close()
	n, err = io.Copy(io.Discard, single)
	fmt.Println("single stream:", n, err)
}
```

Sortie :

```text
220000 -> 209 bytes, read back by both decoders
default: 440000 <nil>
single stream: 220000 bzip2 data invalid: data after the end of the stream
```

## Vitesse {#speed}

Tous les chiffres ci-dessous viennent de tours entrelacés avec Go 1.27.5. Ceux de
la décompression sont des médianes.

**Décompression, un cœur** d'un AMD Ryzen 9 7950X, en ms :

| entrée | `compress/bzip2` | ce paquet | rapport |
|---|---|---|---|
| binaire Go, 17,3 Mo | 544 | 283 | 1,92 |
| tar de texte | 563 | 355 | 1,58 |

**Décompression, six cœurs** du même processeur, face au `bzip2` de la
distribution, à `lbzip2` 2.5 et à `pbzip2` 1.1.13, en ms :

| entrée | ce paquet | `bzip2` | `lbzip2` | `pbzip2` |
|---|---|---|---|---|
| binaire Go | 57 | 448 | 75 | 439 |
| tar de texte | 73 | 492 | 89 | 472 |

**Compression, un cœur** d'un AMD EPYC 7702, face à `bzip2` 1.0.8, en ms :

| entrée | ce paquet | `bzip2 -9` | `bzip2 -9` / ce paquet |
|---|---|---|---|
| binaire Go, 17,3 Mo | 1410 | 1225 | **0,87** |
| tar de texte, 33,6 Mo | 2072 | 3108 | 1,50 |
| aléatoire, 8 Mio | 895 | 982 | 1,10 |
| octets égaux | 71,5 | 159,5 | 2,23 |
| période 2 | 264 | 1605 | 6,07 |
| mot de Fibonacci | 332 | 2142 | 6,45 |

Sur le binaire Go, cet encodeur est plus lent que `bzip2 -9` : c'est un défaut
ouvert. `lbzip2` compresse les deux fichiers plus vite que ce paquet : le tar de
texte environ 1,2 fois sur un cœur et 1,3 fois sur quatre, le binaire Go environ
1,2 et 1,55 fois. Ces rapports ont été mesurés sur le Ryzen avant la v0.3.1, et
pas depuis. Le tri de blocs prend un temps linéaire sur toute entrée : c'est
SA-IS, adapté du `index/suffixarray` de Go.

## Taille {#size}

Depuis la v0.3.1, chaque bloc utilise deux à six tables de Huffman, comme la
référence :

| entrée | ce paquet | `bzip2 -9` | différence |
|---|---|---|---|
| binaire Go, 17,3 Mo | 6 423 718 | 6 422 514 | +0,02 % |
| tar de texte, 33,6 Mo | 4 269 278 | 4 230 132 | +0,93 % |
| octets aléatoires | | | -0,05 % |

## Différences avec les autres décodeurs {#limits}

- **Des octets après le dernier flux** qui ne sont pas un flux sont une erreur
  ici. `bzip2 -dc` les ignore et sort avec le code 0.
- **Un code de Huffman incomplet** est décodé ici. `bzip2` le refuse.
- **Après un compte de répétition**, l'octet précédent est oublié, comme dans la
  référence. `compress/bzip2` le garde : les deux décodent donc différemment
  `AAAA`, un compte de 0, puis `AAAA`.
- **Mémoire.** Un `Reader` série occupe `niveau * 400 Ko`, le niveau étant celui
  que le flux déclare.

## Tests {#tests}

Ce que l'encodeur écrit est relu par deux décodeurs que ce projet n'a pas écrits :
`compress/bzip2`, et le binaire de référence `bzip2` avec `bzip2 -t`. Des cibles
de fuzz couvrent l'aller-retour, l'option de flux unique, le décodeur parallèle
contre le décodeur série, et le décodeur contre `compress/bzip2`, un second
décodeur, simple, tranchant quand les deux divergent. Couverture des
instructions : 100 %.

## Licence {#license}

BSD-3-Clause. Les sources SA-IS adaptées de la bibliothèque standard de Go sont
elles aussi sous licence BSD (`LICENSE.go-sais`).
