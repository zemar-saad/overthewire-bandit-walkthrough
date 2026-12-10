# Niveau 30 → 31 : Les tags Git

**Difficulté :** 2/3 · **Compétence :** git tag

## Objectif

Le dépôt a l'air vide : aucun mot de passe dans les fichiers ni dans les branches.

## Concept

Un tag est une étiquette posée sur un commit précis (version, point de sauvegarde). Il peut pointer vers un contenu absent des branches.

## Commandes

```bash
$ git log
$ git branch -a
$ git tag
$ git show secret
```

## Raisonnement

Après avoir testé le log et les branches sans succès, on liste les tags : un nommé secret apparaît. git show affiche son contenu.

## Piège

S'arrêter après log et branch : les tags sont une autre pièce de l'historique.

## Mot de passe du niveau 31

`82NkymblpGBYmIXG6ZQ8YldBYstHpfUf`

## Lien avec la sécurité

Les tags et références Git sont un angle mort fréquent lors des audits de dépôts.

---

[← Niveau précédent](level-29.md) · [Sommaire](../README.md) · [Niveau suivant →](level-31.md)
