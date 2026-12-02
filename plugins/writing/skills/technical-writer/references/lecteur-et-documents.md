# Lecteur et documents

Règles reformulées à partir des unités « Audience » et « Documents » du cours
[Google Technical Writing One](https://developers.google.com/tech-writing/one).

## Définir le lecteur

- Identifie le lecteur par son métier (développeur, chef de projet, comptable), puis par ce qu’il sait déjà du
  sujet. Deux développeurs ne connaissent pas forcément le même module, et un savoir inutilisé depuis longtemps
  s’oublie.
- Liste ce que le lecteur doit savoir ou savoir faire après lecture, dans l’ordre où il en a besoin.
- Plus le lectorat est large, plus il faut expliquer.

## Se méfier de ce qu’on sait

Après plusieurs heures sur un sujet, on oublie ce qu’un nouveau lecteur ignore : noms de fonctions, décisions prises
en route, abréviations inventées pendant le travail.

- Relis le texte comme un collègue qui arrive sur le sujet. Repère chaque mot qu’il n’a pas pu apprendre ailleurs
  que dans ta session de travail.
- Préfère le mot courant au mot rare.
- Remplace une expression imagée ou une métaphore par une formulation littérale. Certains lecteurs passent le texte
  dans un traducteur automatique, qui traduit mal les expressions.
  - Avant : « Cette migration, c’est un gros morceau. »
  - Après : « Cette migration modifie 14 tables et demande un arrêt du service. »

## Ouvrir un document

- Commence par une phrase de périmètre : ce que le document décrit.
  - « Ce document décrit l’envoi automatique des relances de paiement. »
- Ajoute ce que le document ne couvre pas, seulement pour les sujets que le lecteur pourrait y chercher.
  - « Il ne décrit pas le calcul des pénalités de retard, documenté dans `docs/penalites.md`. »
- Indique le lecteur visé et ce qu’il doit connaître avant de lire.
- Place l’essentiel au début : un lecteur pressé ne lit parfois que le premier paragraphe.

## Organiser un document

- Construis le plan à partir des besoins du lecteur : ce qu’il sait avant, ce qu’il doit savoir après.
- Présente une nouveauté en la comparant à quelque chose que le lecteur connaît déjà.
  - « Le nouvel import fonctionne comme l’import bancaire, mais accepte aussi les fichiers OFX. »
- À la relecture, supprime les sections qui ne servent pas le périmètre annoncé.
