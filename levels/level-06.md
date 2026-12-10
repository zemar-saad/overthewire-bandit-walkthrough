# Niveau 6 → 7 : Chercher sur tout le serveur

**Difficulté :** 2/3 · **Compétence :** find /, redirection d'erreurs

## Objectif

Trouver un fichier de 33 octets appartenant à l'utilisateur bandit7 et au groupe bandit6, quelque part sur le serveur.

## Concept

Le fichier n'est pas dans le dossier courant. Il faut chercher depuis la racine /, ce qui génère des milliers d'erreurs « Permission denied ».

## Commandes

```bash
$ find / -size 33c -user bandit7 -group bandit6 2>/dev/null
$ cat /var/lib/dpkg/info/bandit7.password
```

## Raisonnement

Flux Linux : 0 = entrée, 1 = sortie, 2 = erreurs. 2>/dev/null envoie les erreurs dans /dev/null, le « trou noir » qui avale tout.

## Piège

Lancer find . sans voir de résultat : le fichier n'est tout simplement pas là. Élargir la recherche.

## Mot de passe du niveau 7

`Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3`

## Lien avec la sécurité

Chercher par propriétaire, groupe et taille aide à repérer des fichiers de mots de passe ou de configuration oubliés.

---

[← Niveau précédent](level-05.md) · [Sommaire](../README.md) · [Niveau suivant →](level-07.md)
