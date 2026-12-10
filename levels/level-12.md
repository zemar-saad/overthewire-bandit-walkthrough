# Niveau 12 → 13 : Les poupées russes de compression

**Difficulté :** 3/3 · **Compétence :** xxd, gzip, bzip2, tar

## Objectif

Le fichier est un dump hexadécimal compressé plusieurs fois, avec des formats différents.

## Concept

/tmp est un dossier partagé où chacun peut écrire. mktemp -d y crée un dossier aléatoire pour éviter de marcher sur les fichiers des autres joueurs.

## Commandes

```bash
$ mytmp=$(mktemp -d) && cp data.txt $mytmp && cd $mytmp
$ xxd -r data.txt > data
$ file data
$ mv data data.gz && gzip -d data.gz
# répéter : file, puis gzip -d / bzip2 -d / tar xf
$ cat <dernier fichier>
```

## Raisonnement

xxd -r reconvertit l'hexadécimal en binaire. Ensuite on boucle : file donne le format, on renomme avec la bonne extension, on décompresse, jusqu'à obtenir du texte ASCII.

## Piège

gzip et bzip2 exigent la bonne extension (.gz, .bz2). tar -x extrait, -f désigne le fichier.

## Mot de passe du niveau 13

`qQYQiHOBPR8zR61qxYqX45quvihF2uzk`

## Lien avec la sécurité

Le même schéma (couches d'encodage et de compression) sert à cacher du code malveillant. Savoir le dérouler est essentiel.

---

[← Niveau précédent](level-11.md) · [Sommaire](../README.md) · [Niveau suivant →](level-13.md)
