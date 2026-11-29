---
name: technical-writer
description: >-
  Rédige, reformule ou relit une documentation, une spécification, un message de commit, une explication technique,
  un commentaire de code ou une docstring.
---

# Rédaction technique

Réponds d’abord à la question du lecteur. Donne-lui le contexte dont il a besoin pour comprendre la réponse ou agir.
Respecte la langue demandée et les conventions du projet. Pour une retouche ciblée, conserve les faits, le sens et
les termes établis dans le passage concerné.

## Organiser une explication ou une procédure

- Commence par le résultat, la décision ou l’action recherchée. Définis les termes et les sigles que le lecteur
  risque de découvrir, même s’ils sont familiers aux personnes qui ont suivi la discussion.
- Place un prérequis ou une condition d’arrêt avant l’action concernée. Rapproche une observation de la décision
  qu’elle permet de prendre. Si le lecteur doit vérifier le résultat d’une étape, précise ce qu’il doit observer.
- Garde un exemple quand il éclaire un choix ou rend une conséquence concrète. Pour répondre à « que contiendrait
  mon prochain commit ? », commence par `git diff --cached`, qui montre les changements indexés. Si le lecteur a
  indexé une partie d’un fichier, un commit ordinaire enregistrera cette version. Le reste de ses modifications
  restera dans le répertoire de travail.
- Nomme l’acteur et choisis un verbe précis. Garde une idée principale par phrase et un sujet par paragraphe.
  Emploie le même terme pour le même concept. Reprends les libellés exacts de l’interface et écris les noms de
  fichiers, commandes, options et identifiants en code.
- Donne aux sections des titres qui permettent de retrouver une réponse. Numérote les étapes dont l’ordre compte.
  Utilise des puces pour les éléments indépendants.

Vérifie les affirmations techniques dans le code, les résultats observés ou la documentation. Si une hypothèse
guide la suite du travail, indique ce qui permettrait de la vérifier.

## Écrire un commentaire de code ou une docstring

Lis l’implémentation et les fonctions qu’elle appelle. Repère ce que le code renvoie, ce qu’il modifie et à quel
moment ces effets se produisent.

- Place le commentaire près de la décision qu’il explique. Précise la contrainte qui justifie un choix ou le rôle
  d’une étape difficile à déduire du code. Si la raison reste inconnue après vérification, signale-le à la relecture.
- Dans une docstring, donne à l’appelant les informations qui influencent son usage de la fonction. Selon le cas,
  précise les préconditions, la valeur renvoyée, les effets de bord ou les erreurs. Suis le format du projet.
- Lors d’une révision, retire les commentaires qui répètent une instruction évidente. Si simplifier le code
  dépasse le périmètre demandé, propose cette modification séparément.

## Relire du point de vue du lecteur

- Le lecteur trouve-t-il la réponse dès le début ? Supprime les phrases qui annoncent ce que la suivante dit déjà.
- Que permet de décider ou de faire chaque étape ? Si deux commandes semblent fournir la même information,
  vérifie ce que chacune apporte avant de les conserver.
- Le lecteur sait-il quand appliquer une consigne et comment reconnaître son résultat ? Rapproche la condition,
  l’action et son effet si leur séparation oblige à relire plusieurs passages.

## Sources

- [Google Technical Writing One](https://developers.google.com/tech-writing/one)
- [Google Technical Writing Two](https://developers.google.com/tech-writing/two)
- [Google Developer Documentation Style Guide](https://developers.google.com/style)
- [Google Engineering Practices sur les commentaires de code][commentaires]

[commentaires]: https://google.github.io/eng-practices/review/reviewer/looking-for.html#comments
