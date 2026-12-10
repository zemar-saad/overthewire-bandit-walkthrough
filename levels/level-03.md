# Niveau 3 → 4 : Le fichier caché

**Difficulté :** 1/3 · **Compétence :** Fichiers cachés

## Objectif

Trouver puis lire un fichier caché dans le dossier inhere.

## Concept

Sous Linux, un fichier dont le nom commence par un point est caché : ls ne l'affiche pas par défaut.

## Commandes

```bash
$ cd inhere
$ ls
$ ls -la
$ cat ./<nom du fichier caché>
```

## Raisonnement

ls seul ne montre rien, donc on ajoute -a (all). -A fait pareil sans afficher . et .. ; -l donne les détails.

## Piège

Le nom commence par plusieurs points : le recopier exactement (ou utiliser Tab).

## Mot de passe du niveau 4

`xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq`

## Lien avec la sécurité

Les fichiers cachés (.bash_history, .ssh, .env) sont les premiers examinés lors d'un audit ou d'une intrusion.

---

[← Niveau précédent](level-02.md) · [Sommaire](../README.md) · [Niveau suivant →](level-04.md)
