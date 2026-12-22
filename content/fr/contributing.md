---
title: "Contribuer"
weight: 120
---

go-compressions suit les mêmes conventions que les autres organisations Go
de l'auteur.

## Règles impératives {#hard-rules}

- **Go pur, `CGO_ENABLED=0`, dans toute l'organisation.** Pas de liaisons cgo, pas de
  couches natives. Les enveloppes cgo des références C sont plus rapides encore mais hors périmètre —
  ceci est le niveau en Go pur.
- **Compatible au niveau du format, ou rien.** Un codec doit interopérer **octet pour octet**
  avec la référence canonique qu'il implémente : les données issues de la référence doivent
  se décoder ici, et les données produites ici doivent se décoder avec la référence. Un hachage
  doit être **identique bit à bit** aux vecteurs de test officiels sur chaque chemin de code.
- **SIMD derrière des build tags, jamais au détriment de la justesse.** Les noyaux
  accélérés (p. ex. la boucle de préfixe commun de `matchlen`, `mix4` de `blake3`)
  sont générés par [go-asmgen](https://github.com/go-asmgen/asmgen) et sont
  identiques bit à bit au repli scalaire, qui existe toujours afin que le paquet
  compile et soit correct sur chaque `GOARCH`.
- **100 % de couverture des instructions** du code Go, imposée par une barrière de CI. Chaque
  branche de répartition (chaque chemin SIMD et le repli scalaire) est exercée par un test
  forcé sur l'exécuteur natif.
- **Des chiffres honnêtes.** Indiquer de la même façon les gains, les parités et les cas où ce code
  est en retrait par rapport à l'état de l'art. Les mesures phares proviennent d'exécutions natives,
  jamais de l'émulation ; ppc64le est désormais mesuré nativement sur du vrai silicium POWER10
  et riscv64 sur un vrai SpacemiT X60 (RVV 1.0, un cœur faible consommation dans l'ordre — le
  seul silicium RVV largement disponible ; GCC Compile Farm), tandis que s390x reste validé pour la justesse, avec la performance native
  en attente d'un exécuteur IBM Z. Six cibles SIMD, validées sur sept architectures
  (la septième, ppc64 gros-boutiste, est validée en compilation + tests sur du vrai POWER9).
- **Anglais uniquement** pour tout le contenu des dépôts (tickets, PR, commits, commentaires).

## Ajouter ou modifier un codec / un hachage {#adding-or-changing-a-codec-hash}

1. **Épingler la référence** (voir la [méthodologie]({{< relref "methodology.md" >}})) et décider du
   contrat de compatibilité — quels nombres magiques/en-têtes, quels modes.
2. **Implémenter d'abord le chemin en Go pur.** Il doit être correct et portable avant
   tout ajout de SIMD.
3. **Prouver la compatibilité et la sûreté** avec une cible de fuzzing aller-retour / différentiel
   face à la référence **et** une cible de fuzzing de corruption vérifiant l'absence
   de panique sur des données aberrantes.
4. **N'ajouter du SIMD que là où il se justifie** — faire générer le
   noyau par go-asmgen, committer le `.s` généré, et ajouter un test forcé pour chaque branche
   de répartition. Vérifier l'identité bit à bit avec le scalaire.
5. **Valider sur du matériel réel** — arm64 natif pour le débit phare, recoupement amd64
   pour une sortie identique octet pour octet, **ppc64le natif (POWER10) pour le débit
   VSX mesuré**, **riscv64 natif (SpacemiT X60, RVV 1.0) pour le débit
   RVV mesuré**, s390x sous QEMU pour la justesse, et **ppc64 gros-boutiste
   (POWER9) pour la validation en compilation + tests** du chemin de repli portable.
6. **Confirmer 100 % de couverture :**
   ```bash
   go test -coverprofile=cover.out ./...
   go tool cover -func=cover.out   # must read 100.0%
   ```

## Documentation {#documentation}

Ce site est construit avec Hugo et notre
[fork de Hextra](https://github.com/tannevaled/hextra), et publié par version avec
`pagespublish` ; voir le
[README du dépôt docs](https://github.com/go-compressions/docs) pour l'aperçu local
et les commandes de publication. La page d'accueil de l'organisation se trouve dans
[go-compressions.github.io](https://github.com/go-compressions/go-compressions.github.io)
(Hugo).
