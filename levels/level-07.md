# Niveau 7 → 8 : grep : trouver un mot

**Difficulté :** 1/3 · **Compétence :** grep

## Objectif

Dans un énorme fichier data.txt, trouver la ligne contenant le mot « millionth ».

## Concept

grep affiche uniquement les lignes qui contiennent un motif donné.

## Commandes

```bash
$ ls
$ grep millionth data.txt
$ grep -w millionth data.txt
```

## Raisonnement

L'option -w impose un mot entier : stxmillionthcar serait ignoré, millionth seul est retenu.

## Piège

Lire tout le fichier avec cat : il fait des milliers de lignes.

## Mot de passe du niveau 8

`VR1ljMayciFxbnUokuQmJFw6QC9VKtub`

## Lien avec la sécurité

grep est le couteau suisse de l'analyse de logs : chercher une IP, un utilisateur, une erreur.

---

[← Niveau précédent](level-06.md) · [Sommaire](../README.md) · [Niveau suivant →](level-08.md)
