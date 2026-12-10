# Niveau 18 → 19 : Un .bashrc piégé

**Difficulté :** 2/3 · **Compétence :** SSH avec commande distante

## Objectif

Un .bashrc modifié te déconnecte dès l'ouverture du shell. Le mot de passe est dans le fichier readme.

## Concept

SSH accepte une commande après l'adresse du serveur : il l'exécute, affiche le résultat et se ferme, sans ouvrir de shell interactif.

## Commandes

```bash
$ ssh -p 2220 bandit18@bandit.labs.overthewire.org cat readme
```

## Raisonnement

On ne gagne pas le shell, on contourne : on demande directement à SSH de lancer cat à notre place. sshpass -p permet de fournir le mot de passe automatiquement.

## Piège

Lire le man de ssh : la possibilité de commande distante y est écrite noir sur blanc.

## Mot de passe du niveau 19

`KpsOfPkcP7i1FlIExk2QEjyt6dw8dxZI`

## Lien avec la sécurité

Une commande distante permet d'automatiser l'administration, mais aussi de contourner des restrictions de shell.

---

[← Niveau précédent](level-17.md) · [Sommaire](../README.md) · [Niveau suivant →](level-19.md)
