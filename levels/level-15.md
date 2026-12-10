# Niveau 15 → 16 : Parler en TLS

**Difficulté :** 2/3 · **Compétence :** openssl s_client, TLS

## Objectif

Envoyer le mot de passe au port 30001 de localhost, cette fois en SSL/TLS.

## Concept

TLS chiffre la connexion en 4 étapes : 1) poignée de main TCP, 2) échange des hello et vérification du certificat, 3) échange de clés (Diffie-Hellman en TLS 1.3) pour obtenir une clé de session commune, 4) données chiffrées avec cette clé.

## Commandes

```bash
$ cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -quiet
```

## Raisonnement

openssl s_client joue le rôle du « nc chiffré » : il négocie TLS puis ouvre un tunnel dans lequel on écrit.

## Piège

Utiliser nc sur un port TLS : le serveur ne comprend rien.

## Mot de passe du niveau 16

`kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V`

## Lien avec la sécurité

Comprendre la négociation TLS est la base pour auditer des certificats et des configurations HTTPS.

---

[← Niveau précédent](level-14.md) · [Sommaire](../README.md) · [Niveau suivant →](level-16.md)
