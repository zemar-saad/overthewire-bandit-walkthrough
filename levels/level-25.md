# Niveau 25 → 26 : S'échapper d'un faux shell

**Difficulté :** 3/3 · **Compétence :** shell de connexion, more, vim

## Objectif

Se connecter en bandit26 avec la clé fournie : la connexion se ferme aussitôt.

## Concept

bandit26 n'a pas /bin/bash comme shell mais /usr/bin/showtext, qui lance more sur un fichier puis quitte. Si le texte ne tient pas à l'écran, more se met en pause.

## Commandes

```bash
$ cat /etc/passwd | grep bandit26
# réduire la hauteur de la fenêtre du terminal
$ ssh -i bandit26.sshkey bandit26@localhost -p 2220
# dans more : touche v (ouvre vim), puis :
:set shell=/bin/bash
:shell
$ cat /etc/bandit_pass/bandit26
```

## Raisonnement

On force more à s'arrêter (fenêtre minuscule) pour garder la main, puis v ouvre vim, depuis lequel on peut relancer un vrai shell.

## Piège

Fenêtre trop grande : more affiche tout et quitte avant qu'on puisse intervenir.

## Mot de passe du niveau 26

Non noté. Le niveau donne une clé (bandit26.sshkey) ; le mot de passe se lit dans /etc/bandit_pass/bandit26 une fois dans le shell.

## Lien avec la sécurité

S'échapper depuis un éditeur ou un pager vers un shell est un grand classique des restrictions mal conçues.

---

[← Niveau précédent](level-24.md) · [Sommaire](../README.md) · [Niveau suivant →](level-26.md)
