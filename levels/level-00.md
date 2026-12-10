# Niveau 0 → 1 : Première connexion SSH

**Difficulté :** 1/3 · **Compétence :** SSH, lecture de fichier

## Objectif

Se connecter au serveur en SSH et lire le fichier readme du dossier personnel.

## Concept

SSH ouvre un terminal chiffré sur une machine distante. Le serveur Bandit n'écoute pas sur le port 22 habituel mais sur le 2220.

## Commandes

```bash
$ ssh bandit0@bandit.labs.overthewire.org -p 2220
$ ls
$ cat readme
```

## Raisonnement

Premier réflexe sur n'importe quelle machine : ls pour voir ce qu'il y a, puis cat pour lire.

## Piège

Oublier -p 2220 : la connexion échoue ou expire.

## Mot de passe du niveau 1

`6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR`

## Lien avec la sécurité

SSH est l'outil d'administration à distance n°1. Son port et son mode d'authentification sont des cibles classiques.

---

[Sommaire](../README.md) · [Niveau suivant →](level-01.md)
