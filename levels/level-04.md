# Niveau 4 → 5 : Trouver le fichier lisible

**Difficulté :** 1/3 · **Compétence :** file, filtrage

## Objectif

Parmi 10 fichiers (-file00 à -file09), trouver le seul lisible par un humain.

## Concept

Un fichier peut contenir du binaire illisible. La commande file devine le type de chaque fichier à partir de son contenu.

## Commandes

```bash
$ cd inhere
$ file ./*
$ file ./* | grep "ASCII text"
$ cat ./-file07
```

## Raisonnement

On liste le type de tous les fichiers d'un coup (./*), puis on filtre avec grep pour ne garder que le texte.

## Piège

Les noms commencent par un tiret : cat ./-fileXX ou cat -- -fileXX (-- marque la fin des options).

## Mot de passe du niveau 5

`6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG`

## Lien avec la sécurité

file identifie un binaire, un script ou une archive sans l'exécuter : réflexe sûr en analyse de fichiers suspects.

---

[← Niveau précédent](level-03.md) · [Sommaire](../README.md) · [Niveau suivant →](level-05.md)
