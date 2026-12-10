# Niveau 17 → 18 : Comparer deux fichiers

**Difficulté :** 1/3 · **Compétence :** diff

## Objectif

Deux fichiers sont presque identiques : le mot de passe est la seule ligne qui a changé.

## Concept

diff compare deux fichiers ligne par ligne et affiche les différences.

## Commandes

```bash
$ diff passwords.old passwords.new
```

## Raisonnement

Dans la sortie, < désigne le premier fichier et > le second. Le mot de passe est la ligne modifiée du fichier .new.

## Piège

Prendre la mauvaise ligne : lire à quel fichier correspond chaque symbole.

## Mot de passe du niveau 18

`1WJHmb0k7TH4piWp9Pd0lsruErLQZrR9`

## Lien avec la sécurité

diff sert à comparer des configurations avant/après un incident ou à repérer une modification suspecte.

---

[← Niveau précédent](level-16.md) · [Sommaire](../README.md) · [Niveau suivant →](level-18.md)
