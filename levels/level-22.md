# Niveau 22 → 23 : Cron et hash MD5

**Difficulté :** 2/3 · **Compétence :** cron, md5sum, variables

## Objectif

Même principe, mais le nom du fichier de sortie est calculé avec un hash.

## Concept

Le script calcule : mytarget = md5( "I am user " + nom de l'utilisateur courant ). Il tourne en tant que bandit23, donc le hash dépend de bandit23.

## Commandes

```bash
$ cat /usr/bin/cronjob_bandit23.sh
$ echo I am user bandit23 | md5sum | cut -d ' ' -f 1
$ cat /tmp/<hash obtenu>
```

## Raisonnement

En lisant le script, on comprend comment le nom est fabriqué. On refait exactement le même calcul avec bandit23 à la place de bandit22 pour retrouver le fichier.

## Piège

Utiliser whoami nous-mêmes : on calculerait le hash de bandit22, pas de bandit23.

## Mot de passe du niveau 23

`gKXDTAXnIz3OBxiPjRZ2uqutUlPZrBsw`

## Lien avec la sécurité

Comprendre comment un script construit ses noms de fichiers permet de prédire ses emplacements.

---

[← Niveau précédent](level-21.md) · [Sommaire](../README.md) · [Niveau suivant →](level-23.md)
