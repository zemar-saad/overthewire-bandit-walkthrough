# Niveau 19 → 20 : Le bit SUID

**Difficulté :** 2/3 · **Compétence :** SUID, élévation de privilèges

## Objectif

Utiliser un binaire SUID pour lire le mot de passe de bandit20.

## Concept

Avec ls -l, un s à la place du x (-rwsr-x---) indique le bit SUID : le programme s'exécute avec les droits de son propriétaire, ici bandit20.

## Commandes

```bash
$ ls -l
$ ./bandit20-do cat /etc/bandit_pass/bandit20
# recherche de tous les binaires SUID
$ find / -perm -4000 2>/dev/null
```

## Raisonnement

On passe notre commande à bandit20-do, qui la lance avec les droits de bandit20. Le mot de passe devient lisible.

## Piège

Croire que SUID veut toujours dire root : c'est le propriétaire du fichier qui compte.

## Mot de passe du niveau 20

`4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA`

## Lien avec la sécurité

Les binaires SUID mal configurés sont une voie classique d'élévation de privilèges en pentest.

---

[← Niveau précédent](level-18.md) · [Sommaire](../README.md) · [Niveau suivant →](level-20.md)
