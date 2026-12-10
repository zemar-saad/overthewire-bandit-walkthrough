# Niveau 28 → 29 : Le secret est dans l'historique

**Difficulté :** 2/3 · **Compétence :** git log, git show

## Objectif

Le README affiche un mot de passe masqué (xxxxxxxxxx).

## Concept

Git garde tout l'historique : un secret supprimé dans un commit récent existe encore dans un commit plus ancien.

## Commandes

```bash
$ git clone ssh://bandit28-git@bandit.labs.overthewire.org:2220/home/bandit28-git/repo
$ cd repo
$ git log
$ git show <hash du commit>
```

## Raisonnement

git log liste les commits, git show affiche le détail d'un commit : les lignes en - sont retirées, celles en + sont ajoutées. Le mot de passe est dans la ligne retirée.

## Piège

Lire seulement le README actuel : il ne reflète que le dernier état.

## Mot de passe du niveau 29

`Em7eGtqaMySwNFjCpwzzHhLhospOcdt0`

## Lien avec la sécurité

Un secret commité puis « supprimé » reste récupérable : il faut le révoquer et nettoyer l'historique.

---

[← Niveau précédent](level-27.md) · [Sommaire](../README.md) · [Niveau suivant →](level-29.md)
