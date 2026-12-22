---
title: "edonr"
weight: 120
---

Implémentation en Go pur de la fonction de hachage **Edon-R′ 512**, la fonction
derrière la propriété OpenZFS `checksum=edonr`, avec la forme à clé (salée) que ZFS
calcule pour un pool disposant d'un sel de somme de contrôle. BSD-3-Clause, une implémentation
**en salle blanche** écrite à partir de la spécification publiée.
[Dépôt →](https://github.com/go-compressions/edonr)

## API {#api}

```go
sum := edonr.Sum(data)              // [64]byte, Edon-R 512

d := edonr.New()                    // streaming, implements hash.Hash
d.Write(block)
digest := d.Sum(nil)

k := edonr.NewKeyed(poolSalt[:])    // ZFS salted checksum
k.Write(block)
blkCksum := k.Sum(nil)[:32]         // ZFS stores the first 32 bytes
```

`Size` vaut 64, `BlockSize` vaut 128.

## De quelle fonction il s'agit {#which-function}

La soumission au NIST de 2008 (Edon-R) et l'ajustement de 2009 Edon-R′ diffèrent par
un terme de rétroaction. La sortie d'OpenZFS est Edon-R′, et la forme avec rétroaction correspond
à l'oracle OpenZFS sur chaque vecteur. La forme à clé ne fait pas partie de la
spécification ; elle a été découverte et vérifiée uniquement par des requêtes en boîte noire à l'oracle.

## Provenance {#provenance}

Écrit uniquement à partir des documents publiés Edon-R et Edon-R′. OpenZFS a servi
d'oracle en boîte noire (un binaire qui affiche un condensat) ; aucun code source d'OpenZFS n'a été
lu pendant l'écriture du code. Le README indique les deux endroits où le dossier
n'est pas parfaitement net.

## Performance {#performance}

Go simple, sans allocation. Les chiffres mesurés face au code C d'OpenZFS figurent dans
le [README](https://github.com/go-compressions/edonr#performance), et le
README signale l'écart scalaire comme un défaut ouvert. Un noyau SIMD multi-tampon et
le hachage multicœur de nombreux blocs sont en cours d'ajout.
