# Niveau 5 → 6 : find avec plusieurs critères

**Difficulté :** 2/3 · **Compétence :** find, taille, permissions

## Objectif

Trouver un fichier lisible, de 1033 octets, non exécutable, dans une arborescence de dossiers.

## Concept

find parcourt les dossiers et filtre selon des critères combinables : taille, permissions, propriétaire, type.

## Commandes

```bash
$ cd inhere
$ find . -size 1033c ! -perm /111 -exec file {} + | grep "ASCII text"
```

## Raisonnement

-size 1033c : 1033 octets (sans le c, l'unité serait des blocs de 512). ! -perm /111 : aucune permission d'exécution (le ! inverse le test). -exec file {} + lance file sur tous les résultats, puis grep garde le texte.

## Piège

Oublier le c après 1033 : l'unité par défaut n'est pas l'octet.

## Mot de passe du niveau 6

`pXa26xhMWaC2SvDotA4r9EgZkulOeSBW`

## Lien avec la sécurité

find est l'outil de base pour la recherche de fichiers sensibles ou mal configurés sur un système.

---

[← Niveau précédent](level-04.md) · [Sommaire](../README.md) · [Niveau suivant →](level-06.md)
