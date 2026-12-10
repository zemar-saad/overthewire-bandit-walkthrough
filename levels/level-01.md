# Niveau 1 → 2 : Un fichier nommé « - »

**Difficulté :** 1/3 · **Compétence :** Chemins relatifs

## Objectif

Lire un fichier dont le nom est un simple tiret.

## Concept

Beaucoup de commandes lisent un tiret seul comme « entrée standard ». Il faut donc écrire un chemin pour que ce soit un fichier.

## Commandes

```bash
$ ls
$ cat ./-
```

## Raisonnement

Le préfixe ./ signifie « dans le dossier courant » : le tiret devient un chemin et plus une option.

## Piège

cat - attend du clavier sans fin. Quitter avec Ctrl+C.

## Mot de passe du niveau 2

`PK8fYLZg2hnHSz83plBL1iEPKdD3QToB`

## Lien avec la sécurité

Les noms de fichiers piégeux servent dans les attaques par injection d'arguments (ex. un fichier nommé -rf).

---

[← Niveau précédent](level-00.md) · [Sommaire](../README.md) · [Niveau suivant →](level-02.md)
