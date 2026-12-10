# Aide-mémoire : 30 commandes à retenir

| Commande | Utilité |
|---|---|
| `ls -la` | Lister tous les fichiers, cachés compris, avec détails |
| `cat -- -f  /  cat ./-f` | Lire un fichier dont le nom commence par un tiret |
| `file ./*` | Identifier le type réel de chaque fichier |
| `find . -size 33c` | Chercher par taille (c = octets) |
| `find / -user U -group G` | Chercher par propriétaire et groupe |
| `find / -perm -4000` | Lister les binaires SUID |
| `2>/dev/null` | Jeter les messages d'erreur |
| `grep -w mot f` | Chercher un mot entier |
| `grep -v motif` | Exclure les lignes qui contiennent le motif |
| `sort f \| uniq -u` | Garder les lignes uniques (trier d'abord) |
| `strings f` | Extraire le texte lisible d'un binaire |
| `base64 -d f` | Décoder du Base64 |
| `tr 'A-Za-z' 'N-ZA-Mn-za-m'` | Appliquer ROT13 |
| `xxd -r f` | Convertir un dump hexadécimal en binaire |
| `gzip -d / bzip2 -d / tar xf` | Décompresser (avec la bonne extension) |
| `mktemp -d` | Créer un dossier temporaire aléatoire |
| `chmod 600 clé` | Rendre une clé privée acceptable pour SSH |
| `ssh -i clé user@host -p P` | Connexion par clé privée |
| `ssh user@host commande` | Exécuter une commande sans shell |
| `scp -P P user@host:fichier .` | Copier un fichier via SSH |
| `nmap -sV -pA-B host` | Scanner des ports et identifier les services |
| `nc host port` | Connexion TCP brute |
| `nc -l -p port` | Écouter sur un port |
| `openssl s_client -connect h:p` | Connexion TLS en ligne de commande |
| `diff a b` | Comparer deux fichiers |
| `cut -d ' ' -f 1` | Extraire une colonne |
| `md5sum` | Calculer un hash MD5 |
| `git log / git show` | Parcourir l'historique d'un dépôt |
| `git branch -a / git tag` | Voir branches et tags |
| `git add -f / commit / push` | Envoyer un fichier même s'il est ignoré |

[← Retour au sommaire](README.md)
