# Niveau 16 → 17 : Quel port parle TLS ?

**Difficulté :** 3/3 · **Compétence :** nmap -sV, TLS, clé SSH

## Objectif

Parmi les ports 31000 à 32000, trouver le seul serveur TLS qui donne les identifiants suivants (les autres renvoient simplement ce qu'on leur envoie).

## Concept

On enchaîne scan, identification du service, puis connexion TLS. Le résultat est une clé privée à réutiliser comme au niveau 13.

## Commandes

```bash
$ nmap -sV -p31000-32000 localhost
$ openssl s_client -connect localhost:<port> -nocommands
# coller le mot de passe, récupérer la clé privée
$ chmod 600 bandit17.key
$ ssh -i bandit17.key bandit17@localhost -p 2220
```

## Raisonnement

-sV détecte la version et le type de service : un seul port ressort comme ssl/echo. Si le mot de passe commence par k, openssl croit à une commande KEYUPDATE : l'option qui désactive les commandes règle le problème.

## Piège

Recevoir DONE, RENEGOTIATING ou KEYUPDATE : lire la section CONNECTED COMMANDS du man.

## Mot de passe du niveau 17

Pas de mot de passe : le serveur renvoie une clé privée RSA, utilisée pour se connecter en bandit17.

## Lien avec la sécurité

Scanner une plage de ports puis identifier les services est la reconnaissance standard avant une attaque.

---

[← Niveau précédent](level-15.md) · [Sommaire](../README.md) · [Niveau suivant →](level-17.md)
