# Niveau 8 → 9 : La seule ligne unique

**Difficulté :** 2/3 · **Compétence :** sort, uniq, pipes

## Objectif

Trouver la seule ligne qui n'apparaît qu'une fois dans le fichier.

## Concept

uniq ne compare que les lignes voisines. Il faut donc trier d'abord pour regrouper les doublons.

## Commandes

```bash
$ sort data.txt | uniq -c
$ sort data.txt | uniq -u
```

## Raisonnement

Le pipe | envoie la sortie de la première commande à la seconde. uniq -c compte les répétitions (la plupart sont à 10), uniq -u n'affiche que les lignes uniques.

## Piège

Utiliser uniq sans sort : il ne détecte alors presque aucun doublon.

## Mot de passe du niveau 9

`EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl`

## Lien avec la sécurité

Compter et dédupliquer des lignes sert à repérer des anomalies dans des logs (une IP qui apparaît une seule fois).

---

[← Niveau précédent](level-07.md) · [Sommaire](../README.md) · [Niveau suivant →](level-09.md)
