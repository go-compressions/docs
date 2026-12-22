---
title: "skein"
weight: 130
---

**Skein-512** (Skein 1.3) en Go pur, avec prétraitement de la clé (MAC) et toute longueur
de sortie. C'est un portage de l'implémentation OpenZFS (Doug Whiting, domaine
public), qui existe pour que les sommes de contrôle de pools ZFS (`checksum=skein`, Skein-512-256
avec clé issue du sel de somme de contrôle du pool) puissent être vérifiées en Go.
[Dépôt →](https://github.com/go-compressions/skein)

## API {#api}

```go
d := skein.New(256, salt) // salt: the 32-byte org.illumos:checksum_salt
d.Write(block)
sum := d.Sum(nil)
```

`New(256, nil)` est le Skein-512-256 simple. `Clone` copie un état à clé, l'analogue
du modèle de contexte ZFS.

## Vérification {#verification}

`testdata/openzfs-2.3.0-vectors.txt` contient 1092 vecteurs (256 sans clé, 256 salé,
512 avec clé de 17 octets, sortie de 1000 bits) produits en compilant les sources C
d'OpenZFS telles quelles derrière une petite couche d'adaptation ; chaque ligne est vérifiée par `go test`.

## Performance {#performance}

Un seul cœur, mesuré face au code C d'OpenZFS compilé avec `clang -O2` ; le
tableau se trouve dans le [README](https://github.com/go-compressions/skein#performance).
