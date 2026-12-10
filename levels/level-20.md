# Niveau 20 → 21 : Un serveur éphémère avec netcat

**Difficulté :** 3/3 · **Compétence :** nc -l, jobs en arrière-plan

## Objectif

Le programme ./suconnect se connecte à un port local, lit un mot de passe et le compare. S'il est bon, il renvoie celui du niveau suivant.

## Concept

Il faut deux actions simultanées : un serveur qui écoute et envoie notre mot de passe, et suconnect qui se connecte dessus. On les fait tourner ensemble avec & (arrière-plan) ou avec tmux (terminal divisé).

## Commandes

```bash
$ cat /etc/bandit_pass/bandit20 | nc -l -p 48912 &
$ ./suconnect 48912
```

## Raisonnement

-l signifie listen (écouter). suconnect étant SUID, il tourne avec les droits de bandit21 : c'est lui qui vérifie notre mot de passe et répond.

## Piège

Choisir un port déjà occupé : en prendre un autre au-dessus de 1024.

## Mot de passe du niveau 21

`bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY`

## Lien avec la sécurité

Ouvrir un faux serveur pour qu'un programme privilégié s'y connecte est une technique d'attaque réelle.

---

[← Niveau précédent](level-19.md) · [Sommaire](../README.md) · [Niveau suivant →](level-21.md)
