# Niveau 26 → 27 : Encore un SUID

**Difficulté :** 1/3 · **Compétence :** SUID

## Objectif

Une fois dans le shell de bandit26, utiliser le binaire bandit27-do.

## Concept

Même principe qu'au niveau 19 : un binaire SUID s'exécute avec les droits de son propriétaire, ici bandit27.

## Commandes

```bash
$ ls -l
$ ./bandit27-do cat /etc/bandit_pass/bandit27
```

## Raisonnement

On repère le s dans les permissions, puis on lance cat à travers ce binaire.

## Piège

Chercher le mot de passe dans le home : il est protégé, seul le SUID permet de le lire.

## Mot de passe du niveau 27

`STJLJBRRphMxKB392CT4iOr5CbzPU9ER`

## Lien avec la sécurité

Comprendre un mécanisme (SUID) permet de le reconnaître immédiatement dans un autre contexte.

---

[← Niveau précédent](level-25.md) · [Sommaire](../README.md) · [Niveau suivant →](level-27.md)
