# OverTheWire Bandit : walkthrough complet (niveaux 0 → 33)

Guide d'apprentissage en français : comprendre, pas copier.

Chaque niveau suit la même grille : **objectif, concept, commandes, raisonnement, piège, lien avec la sécurité réelle**.

> **Attention spoilers.** Ce dépôt contient les mots de passe de chaque niveau. Essaie d'abord seul : lis le *Concept* et le *Raisonnement* si tu bloques, et garde les commandes et le mot de passe pour la fin. OverTheWire demande de ne pas publier de solutions : ce dépôt est un support d'apprentissage personnel.

## Démarrer

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

Le mot de passe trouvé au niveau N sert à se connecter en banditN+1. Les challenges officiels sont sur [overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit/).

## Les niveaux

| Niveau | Compétence | Commande clé | Difficulté |
|---|---|---|---|
| [0 → 1](levels/level-00.md) | SSH, lecture de fichier | `ssh -p 2220` | 1/3 |
| [1 → 2](levels/level-01.md) | Chemins relatifs | `cat ./-` | 1/3 |
| [2 → 3](levels/level-02.md) | Guillemets, échappement | `cat "nom avec espaces"` | 1/3 |
| [3 → 4](levels/level-03.md) | Fichiers cachés | `ls -la` | 1/3 |
| [4 → 5](levels/level-04.md) | file, filtrage | `file ./* \| grep ASCII` | 1/3 |
| [5 → 6](levels/level-05.md) | find, taille, permissions | `find . -size 1033c` | 2/3 |
| [6 → 7](levels/level-06.md) | find /, redirection d'erreurs | `find / ... 2>/dev/null` | 2/3 |
| [7 → 8](levels/level-07.md) | grep | `grep -w millionth` | 1/3 |
| [8 → 9](levels/level-08.md) | sort, uniq, pipes | `sort data.txt \| uniq -u` | 2/3 |
| [9 → 10](levels/level-09.md) | strings, grep | `strings data.txt \| grep "=="` | 1/3 |
| [10 → 11](levels/level-10.md) | Base64 | `base64 -d data.txt` | 1/3 |
| [11 → 12](levels/level-11.md) | tr, chiffrement par décalage | `tr 'A-Za-z' 'N-ZA-Mn-za-m'` | 2/3 |
| [12 → 13](levels/level-12.md) | xxd, gzip, bzip2, tar | `xxd -r, file, gzip -d` | 3/3 |
| [13 → 14](levels/level-13.md) | Clés SSH, scp | `ssh -i sshkey.private` | 2/3 |
| [14 → 15](levels/level-14.md) | nmap, netcat | `nc localhost 30000` | 2/3 |
| [15 → 16](levels/level-15.md) | openssl s_client, TLS | `openssl s_client -connect` | 2/3 |
| [16 → 17](levels/level-16.md) | nmap -sV, TLS, clé SSH | `nmap -sV -p31000-32000` | 3/3 |
| [17 → 18](levels/level-17.md) | diff | `diff passwords.old passwords.new` | 1/3 |
| [18 → 19](levels/level-18.md) | SSH avec commande distante | `ssh ... cat readme` | 2/3 |
| [19 → 20](levels/level-19.md) | SUID, élévation de privilèges | `./bandit20-do` | 2/3 |
| [20 → 21](levels/level-20.md) | nc -l, jobs en arrière-plan | `nc -l -p & ./suconnect` | 3/3 |
| [21 → 22](levels/level-21.md) | cron, lecture de scripts | `cat /etc/cron.d/*` | 2/3 |
| [22 → 23](levels/level-22.md) | cron, md5sum, variables | `echo I am user bandit23 \| md5sum` | 2/3 |
| [23 → 24](levels/level-23.md) | cron, scripts, permissions | `cp script /var/spool/bandit24/foo/` | 3/3 |
| [24 → 25](levels/level-24.md) | boucle bash, nc, grep -v | `for i in {0000..9999}` | 3/3 |
| [25 → 26](levels/level-25.md) | shell de connexion, more, vim | `more → v → :set shell` | 3/3 |
| [26 → 27](levels/level-26.md) | SUID | `./bandit27-do` | 1/3 |
| [27 → 28](levels/level-27.md) | git clone | `git clone ssh://...:2220/...` | 1/3 |
| [28 → 29](levels/level-28.md) | git log, git show | `git log / git show` | 2/3 |
| [29 → 30](levels/level-29.md) | git branch, git checkout | `git branch -a` | 2/3 |
| [30 → 31](levels/level-30.md) | git tag | `git tag ; git show secret` | 2/3 |
| [31 → 32](levels/level-31.md) | git add, commit, push | `git add -f ; git push` | 2/3 |
| [32 → 33](levels/level-32.md) | Variables shell, $0 | `$0` | 3/3 |

Difficulté : 1 rapide, 2 demande de la réflexion, 3 plusieurs étapes à enchaîner.

## Par thèmes

| Thème | Niveaux | Outils |
|---|---|---|
| Navigation et fichiers | 0 à 5 | ls -la, cat ./-, file, find |
| find, grep et tri | 6 à 9 | find / 2>/dev/null, grep -w, sort \| uniq -u, strings |
| Encodage et compression | 10 à 12 | base64 -d, tr, xxd -r, gzip/bzip2/tar |
| SSH et clés | 13, 16, 18 | ssh -i, scp -P, ssh ... commande |
| Réseau | 14 à 16, 20, 24 | nc, nmap, openssl s_client, boucle + pipe |
| Permissions et SUID | 19, 26 | ls -l (bit s), find / -perm -4000 |
| Cron | 21 à 23 | /etc/cron.d, lecture de scripts, /var/spool |
| Git | 27 à 31 | clone, log, show, branch, tag, add -f, push |
| Évasion de shell | 18, 25, 32 | ssh commande, more + vim, $0 |

## Ressources

- [Aide-mémoire : 30 commandes](cheatsheet.md)
- [Version PDF complète](pdf/Bandit_Walkthrough_ZEMAR.pdf)

## Auteur

ZEMAR Mohammed Saad, MSc Management de la Cybersécurité, ECE Paris.
