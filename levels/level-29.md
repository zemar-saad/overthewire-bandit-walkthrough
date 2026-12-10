# Niveau 29 → 30 : Les branches cachées

**Difficulté :** 2/3 · **Compétence :** git branch, git checkout

## Objectif

Le README de la branche principale dit qu'il n'y a pas de mot de passe en production.

## Concept

Un dépôt peut avoir plusieurs branches. Les informations utiles se trouvent souvent sur une branche de développement.

## Commandes

```bash
$ git branch -a
$ git checkout dev
$ git branch
$ cat README.md
```

## Raisonnement

-a affiche toutes les branches, y compris distantes (remotes/origin/dev). checkout bascule dessus et crée une copie locale.

## Piège

Rester sur master : le mot de passe n'est que sur dev.

## Mot de passe du niveau 30

`jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX`

## Lien avec la sécurité

Les branches oubliées contiennent souvent des identifiants, des tests ou du code non revu.

---

[← Niveau précédent](level-28.md) · [Sommaire](../README.md) · [Niveau suivant →](level-30.md)
