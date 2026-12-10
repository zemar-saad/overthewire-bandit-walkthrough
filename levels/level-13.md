# Niveau 13 → 14 : Connexion par clé privée

**Difficulté :** 2/3 · **Compétence :** Clés SSH, scp

## Objectif

Pas de mot de passe cette fois : une clé privée SSH est fournie pour se connecter en bandit14.

## Concept

L'authentification par clé : le serveur garde ta clé publique (authorized_keys) et vérifie par un défi cryptographique que tu possèdes la clé privée, sans que celle-ci ne circule jamais.

## Commandes

```bash
# Méthode 1 (depuis ton PC) : récupérer la clé
$ scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private .
$ chmod 600 sshkey.private
$ ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
# Méthode 2 (depuis le serveur bandit13)
$ ssh -i sshkey.private bandit14@localhost -p 2220
$ cat /etc/bandit_pass/bandit14
```

## Raisonnement

scp copie un fichier à travers SSH. Attention à la casse : -P (majuscule) pour le port avec scp, -p (minuscule) avec ssh.

## Piège

Droits trop larges sur la clé : SSH la refuse. chmod 600 est obligatoire sous Linux et macOS.

## Mot de passe du niveau 14

`aaWecNkG4FhxJQxz07uiwzVP6bJiYS65`

Se lit dans /etc/bandit_pass/bandit14 une fois connecté en bandit14 avec la clé.

## Lien avec la sécurité

Les clés SSH volées ou mal protégées sont une cause majeure de compromission de serveurs.

---

[← Niveau précédent](level-12.md) · [Sommaire](../README.md) · [Niveau suivant →](level-14.md)
