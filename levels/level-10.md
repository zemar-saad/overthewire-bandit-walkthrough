# Niveau 10 → 11 : Décoder du Base64

**Difficulté :** 1/3 · **Compétence :** Base64

## Objectif

Le mot de passe est dans data.txt, encodé en Base64.

## Concept

Base64 transforme des octets en texte lisible pour les transporter. Ce n'est pas du chiffrement : n'importe qui peut le décoder.

## Commandes

```bash
$ base64 -d data.txt
```

## Raisonnement

L'option -d signifie decode. CyberChef (en ligne) fait la même chose.

## Piège

Confondre encodage et chiffrement. Base64 ne protège rien.

## Mot de passe du niveau 11

`pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro`

## Lien avec la sécurité

On rencontre du Base64 partout : en-têtes HTTP, jetons JWT, charges utiles de scripts malveillants.

---

[← Niveau précédent](level-09.md) · [Sommaire](../README.md) · [Niveau suivant →](level-11.md)
