# Niveau 11 → 12 : ROT13

**Difficulté :** 2/3 · **Compétence :** tr, chiffrement par décalage

## Objectif

Le texte a subi une rotation de 13 positions pour chaque lettre.

## Concept

ROT13 décale chaque lettre de 13 rangs. Comme l'alphabet compte 26 lettres, l'appliquer deux fois redonne le texte d'origine.

## Commandes

```bash
$ cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

## Raisonnement

tr remplace caractère par caractère : A-Z est associé à N-ZA-M (décalage de 13), et pareil pour les minuscules.

## Piège

Ne traiter que les majuscules ou que les minuscules : il faut les deux plages.

## Mot de passe du niveau 12

`GROozWPO8QyN0mGrjUkID0WCYkZiQxrN`

## Lien avec la sécurité

ROT13 est de l'obfuscation, pas du chiffrement. À ne jamais utiliser pour protéger une donnée.

---

[← Niveau précédent](level-10.md) · [Sommaire](../README.md) · [Niveau suivant →](level-12.md)
