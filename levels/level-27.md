# Niveau 27 → 28 : Cloner un dépôt Git

**Difficulté :** 1/3 · **Compétence :** git clone

## Objectif

Récupérer un dépôt Git distant via le port 2220 et lire le README.

## Concept

Git est un système de gestion de versions. git clone télécharge un dépôt complet avec son historique.

## Commandes

```bash
$ git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
$ cd repo
$ cat README
```

## Raisonnement

Le mot de passe demandé est celui de bandit27. Il faut préciser le port dans l'URL, après le nom d'hôte.

## Piège

Oublier le port 2220 : l'URL ne fonctionne pas.

## Mot de passe du niveau 28

`y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ`

## Lien avec la sécurité

Des secrets laissés dans des dépôts Git sont une cause majeure de fuite de données.

---

[← Niveau précédent](level-26.md) · [Sommaire](../README.md) · [Niveau suivant →](level-28.md)
