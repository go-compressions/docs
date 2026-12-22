---
title: "bzip2"
weight: 47
---

L'**encodeur** qui manque à la bibliothèque standard de Go : `compress/bzip2` ne
sait que lire. Go pur, `CGO_ENABLED=0`, compilable pour toutes les cibles que Go
prend en charge. Il n'y a volontairement pas de décodeur ici ; utilisez celui de
la bibliothèque standard.
**v0.2.1** compresse environ 2 fois plus vite que la v0.2.0 sur un binaire Go et
jusqu'à 6 fois sur des données répétitives. L'API et le format sont inchangés.
[Dépôt →](https://github.com/go-compressions/bzip2)

## Écrire {#write}

```go
z, err := bzip2.NewWriterLevel(w, 9) // or bzip2.NewWriter(w) for the default level
io.Copy(z, src)
z.Close()                            // the stream is complete only after this returns
```

`NewWriterLevel(w, 1..9)` fixe la **taille de bloc**, de 100 KiB à 900 KiB. Ce
n'est pas un réglage d'effort : bzip2 fait le même travail dans tous les cas, et
un bloc plus grand donne à la transformée plus de matière pour trouver de la
redondance.

## Un exemple {#example}

Compilé et exécuté avec la v0.2.1 (`compress/bzip2` relit le flux et vérifie les
deux sommes de contrôle) :

```go
package main

import (
	"bytes"
	"compress/bzip2"
	"fmt"
	"io"
	"log"

	zip "github.com/go-compressions/bzip2"
)

func main() {
	src := bytes.Repeat([]byte("the quick brown fox jumps over the lazy dog\n"), 5000)

	var out bytes.Buffer
	z, err := zip.NewWriterLevel(&out, 9) // level 9 = 900 KiB blocks
	if err != nil {
		log.Fatal(err)
	}
	if _, err := io.Copy(z, bytes.NewReader(src)); err != nil {
		log.Fatal(err)
	}
	if err := z.Close(); err != nil { // the stream is complete only after this returns
		log.Fatal(err)
	}
	n := out.Len()

	// compress/bzip2 only reads; it checks both checksums.
	got, err := io.ReadAll(bzip2.NewReader(&out))
	if err != nil || !bytes.Equal(got, src) {
		log.Fatal("round trip failed: ", err)
	}
	fmt.Println("bzip2:", len(src), "->", n, "bytes, read back by compress/bzip2")
}
```

Sortie :

```text
bzip2: 220000 -> 183 bytes, read back by compress/bzip2
```

## Ce que la v0.2.1 a changé {#speed}

Le tri des blocs est désormais en **temps linéaire** : SA-IS appliqué à la
rotation minimale du bloc, adapté de `index/suffixarray` de Go (BSD, voir
`LICENSE.go-sais`). Il remplace le tri par doublement de préfixe, qui
représentait 76 % du profil de compression. Plus aucune entrée n'est lente :
huit MiB d'un même octet, de période 2, 7 ou 255, ou d'un mot de Fibonacci, se
compressent en 23 à 185 ms.

Temps de compression comparé à la v0.2.0 et à la référence `bzip2 -9` 1.0.8,
médianes de 7 tours entrelacés sur un cœur (CPU 0 et 16, deux threads matériels)
d'un AMD Ryzen 9 7950X, Go 1.27.5, charge à 1 minute d'environ 7. Une seconde
copie du nouveau code, exécutée comme témoin, est restée à moins de 7 %. Temps en
ms :

| input | v0.2.0 | v0.2.1 | `bzip2 -9` | v0.2.0 / v0.2.1 | `bzip2 -9` / v0.2.1 |
|---|---|---|---|---|---|
| text, 100 KiB | 8.91 | 4.57 | 5.40 | 1.95 | 1.18 |
| Go binary, 23.6 MB | 2433 | 1195 | 1152 | 2.04 | 0.964 |
| text tar, 17.0 MB | 1566 | 514 | 1077 | 3.05 | 2.10 |
| random, 8 MiB | 696 | 520 | 557 | 1.34 | 1.07 |
| equal bytes, 8 MiB | 44.3 | 23.3 | 49.1 | 1.90 | 2.11 |
| period 2, 8 MiB | 742 | 141 | 891 | 5.24 | 6.30 |
| Fibonacci word, 8 MiB | 1089 | 183 | 1306 | 5.95 | 7.13 |

Elle est plus rapide que `bzip2 -9` sur toutes les entrées ci-dessus, sauf le
binaire Go, où elle atteint 0.964 de sa vitesse : encore légèrement plus lente, et
signalée comme telle. Les notes de version de la v0.2.1 donnent 1.98 et 0.975
pour le binaire Go, d'après une exécution antérieure qui n'avait pas consigné son
processeur ; le tableau ci-dessus provient d'une nouvelle exécution qui l'a fait.

## Ce qu'elle ne fait pas {#limits}

**Un encodeur plus rapide n'est pas un encodeur plus compact.** L'écart de taille
avec `bzip2 -9` n'est pas modifié par la v0.2.1 :

| input | size against `bzip2 -9` |
|---|---|
| Go binary, 23.6 MB | +2.8 % |
| text tar, 17.0 MB | +5.6 % |
| text, 100 KiB | +2.7 % |
| English-like text, 106 KB | **+13.9 %** (13 123 bytes where `bzip2 -9` writes 11 526) |
| random bytes | -0.14 % |

La raison est nommée plutôt que cachée : bzip2 peut utiliser jusqu'à **six**
tables de Huffman par bloc et consacre plusieurs passes à choisir laquelle code le
mieux chaque groupe de cinquante symboles. Cet écrivain émet les **deux** tables
que le format exige au minimum, identiques, chaque sélecteur choisissant la
première. La sélection de table est la prochaine étape évidente ; elle coûte du
temps.

- **Mémoire.** Les octets alloués pendant la compression passent de 545 à 61 MiB
  sur le binaire Go et de 391 à 39 MiB sur le tar. Les tampons du trieur
  appartiennent au `Writer` et sont réutilisés d'un bloc à l'autre ; ils restent
  donc alloués tant que le `Writer` est accessible. Le tampon de bloc fait
  `level * 100 KiB`, fixé par le niveau et jamais agrandi.
- **Octets de sortie.** Le format est le même, et la sortie est identique octet
  pour octet à celle de la v0.2.0 sur toutes les entrées ci-dessus. Sur certains
  blocs périodiques, le pointeur d'origine de 24 bits peut désigner une autre
  rotation égale : les octets compressés diffèrent alors de ceux de la v0.2.0,
  avec la même longueur et les mêmes données décodées. Cela n'importe que si vous
  comparez ou hachez des fichiers compressés d'une version à l'autre.
- **La lecture** relève de `compress/bzip2` de la bibliothèque standard, hors du
  périmètre de ce paquet.

## Tests {#tests}

Chaque archive produite par les tests est relue par deux décodeurs que ce projet
n'a pas écrits : `compress/bzip2`, et le binaire `bzip2` de référence sous
`bzip2 -t`, qui vérifie au lieu de simplement analyser. L'ancien tri par
doublement de préfixe reste dans les tests comme oracle, et une cible de fuzzing
compare les deux. Couverture des instructions de 100 %.

## Licence {#license}

BSD-3-Clause. Les sources SA-IS adaptées de la bibliothèque standard de Go sont
elles aussi sous licence BSD (`LICENSE.go-sais`).
