# Niveau 32 → 33 : L'uppershell

**Difficulté :** 3/3 · **Compétence :** Variables shell, $0

## Objectif

Un shell personnalisé met tout ce qu'on tape en majuscules : ls devient LS, qui n'existe pas.

## Concept

$0 est une variable shell qui contient le nom du programme en cours : ici sh. Elle ne contient aucune lettre, donc la mise en majuscules ne la change pas.

## Commandes

```bash
$ $0
$ whoami
$ cat /etc/bandit_pass/bandit33
```

## Raisonnement

On tape $0 : le shell le remplace par sh, qui lance un vrai shell, sensible à la casse, avec les droits de bandit33.

## Piège

Chercher à écrire des commandes en majuscules : sous Linux, LS et ls sont deux choses différentes.

## Mot de passe du niveau 33

`u4P2CyPOwPGLe94RdD9Uo2FxFwvnFswM`

## Lien avec la sécurité

Contourner un filtre en s'appuyant sur le fonctionnement du shell est la base de nombreuses évasions.

---

[← Niveau précédent](level-31.md) · [Sommaire](../README.md)
