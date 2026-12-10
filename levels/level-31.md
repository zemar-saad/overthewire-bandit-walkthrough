# Niveau 31 → 32 : Pousser un fichier avec git push

**Difficulté :** 2/3 · **Compétence :** git add, commit, push

## Objectif

Pousser un fichier key.txt contenant « May I come in? » sur la branche master.

## Concept

Un push envoie nos commits au dépôt distant. Un hook côté serveur vérifie le fichier et renvoie le mot de passe s'il est correct.

## Commandes

```bash
$ git clone ssh://bandit31-git@bandit.labs.overthewire.org:2220/home/bandit31-git/repo
$ cd repo
$ echo 'May I come in?' > key.txt
$ git add -f key.txt
$ git commit -m "ajout de key.txt"
$ git push origin master
```

## Raisonnement

Le dépôt contient un .gitignore qui bloque les fichiers .txt. git add -f force l'ajout malgré cette règle.

## Piège

git add key.txt sans -f : Git ignore le fichier et le commit est vide.

## Mot de passe du niveau 32

`pWuj5jBQ6IgV0NXwiH6g1pXRF8S1YvbT`

## Lien avec la sécurité

Les hooks serveur sont utilisés pour appliquer des politiques de sécurité à chaque push (secrets, signatures).

---

[← Niveau précédent](level-30.md) · [Sommaire](../README.md) · [Niveau suivant →](level-32.md)
