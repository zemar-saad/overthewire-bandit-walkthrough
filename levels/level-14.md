# Niveau 14 → 15 : Parler à un port réseau

**Difficulté :** 2/3 · **Compétence :** nmap, netcat

## Objectif

Envoyer le mot de passe du niveau courant au port 30000 de localhost.

## Concept

Un service réseau écoute sur un port. netcat (nc) ouvre une connexion TCP brute : tu tapes, le service répond. Ici le service est en clair, sans chiffrement.

## Commandes

```bash
$ nmap localhost
$ cat /etc/bandit_pass/bandit14 | nc localhost 30000
```

## Raisonnement

nmap liste les ports ouverts. Un test avec openssl s_client échoue sur 30000 : preuve que ce service n'utilise pas TLS.

## Piège

Tenter une connexion TLS sur un service en clair (ou l'inverse).

## Mot de passe du niveau 15

`pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7`

## Lien avec la sécurité

Reconnaissance réseau de base : repérer les ports ouverts, savoir si un service est chiffré ou non.

---

[← Niveau précédent](level-13.md) · [Sommaire](../README.md) · [Niveau suivant →](level-15.md)
