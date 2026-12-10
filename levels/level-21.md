# Niveau 21 → 22 : Cron : tâches planifiées

**Difficulté :** 2/3 · **Compétence :** cron, lecture de scripts

## Objectif

Un programme planifié écrit le mot de passe de bandit22 dans un fichier de /tmp.

## Concept

cron est le service qui exécute des tâches à heure fixe ou à chaque minute. Les tâches sont déclarées dans /etc/cron.d/ et le crontab.

## Commandes

```bash
$ ls /etc/cron.d/
$ cat /etc/cron.d/cronjob_bandit22
$ cat /usr/bin/cronjob_bandit22.sh
$ cat /tmp/<fichier cité dans le script>
```

## Raisonnement

La ligne * * * * * signifie « chaque minute ». On remonte du fichier cron vers le script, et le script nous dit où est copié le mot de passe.

## Piège

Le nom du fichier dans /tmp est aléatoire : le recopier depuis le script.

## Mot de passe du niveau 22

`RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz`

## Lien avec la sécurité

Les tâches cron mal protégées sont une source classique de persistance et d'élévation de privilèges.

---

[← Niveau précédent](level-20.md) · [Sommaire](../README.md) · [Niveau suivant →](level-22.md)
