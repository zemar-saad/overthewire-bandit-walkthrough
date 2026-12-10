# Niveau 9 → 10 : Texte lisible dans du binaire

**Difficulté :** 1/3 · **Compétence :** strings, grep

## Objectif

Retrouver un mot de passe caché dans un fichier presque entièrement illisible.

## Concept

strings extrait uniquement les suites de caractères imprimables d'un fichier binaire.

## Commandes

```bash
$ strings data.txt | grep "=="
```

## Raisonnement

L'énoncé indique que le mot de passe est précédé de plusieurs signes =. On extrait le texte lisible, puis on filtre sur ce repère.

## Piège

Un grep sur un seul = renvoie beaucoup de lignes parasites. Utiliser plusieurs signes.

## Mot de passe du niveau 10

`B0s2khmbT9u0geKuOoVGW3JZKhndE3BG`

## Lien avec la sécurité

strings est un classique de l'analyse de malware : URL, clés ou messages en clair dans un exécutable.

---

[← Niveau précédent](level-08.md) · [Sommaire](../README.md) · [Niveau suivant →](level-10.md)
