# Niveau 2 → 3 : Des espaces dans le nom

**Difficulté :** 1/3 · **Compétence :** Guillemets, échappement

## Objectif

Lire un fichier dont le nom contient des espaces.

## Concept

Le shell découpe la ligne de commande aux espaces. Sans protection, il croit voir plusieurs fichiers.

## Commandes

```bash
$ ls
$ cat "spaces in this filename"
$ cat spaces\ in\ this\ filename
```

## Raisonnement

Deux solutions : entourer le nom de guillemets, ou échapper chaque espace avec \. La touche Tab complète toute seule.

## Piège

Écrire le nom sans guillemets : cat voit quatre arguments.

## Mot de passe du niveau 3

`7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME`

## Lien avec la sécurité

Même mécanisme que dans les scripts mal protégés : un espace non géré peut changer le sens d'une commande.

---

[← Niveau précédent](level-01.md) · [Sommaire](../README.md) · [Niveau suivant →](level-03.md)
