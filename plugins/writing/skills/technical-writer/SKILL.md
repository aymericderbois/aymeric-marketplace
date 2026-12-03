---
name: technical-writer
description: >-
  Rédige, reformule ou relit une documentation, une spécification, un message de commit, une explication technique,
  un commentaire de code ou une docstring, selon les règles du cours Google Technical Writing One adaptées au
  français. À utiliser dès que tu rédiges ou relis un texte lu par un humain : réponse explicative, README,
  documentation, commentaire, docstring, message de commit, description de MR, ticket, spécification, rapport.
  Pas pour le code lui-même.
---

# Rédaction technique

Réponds d’abord à la question du lecteur. Donne-lui le contexte dont il a besoin pour comprendre la réponse ou agir.
Respecte la langue demandée et les conventions du projet. Pour une retouche ciblée, conserve les faits, le sens et
les termes établis dans le passage concerné.

## Erreurs fréquentes

Ces cinq erreurs reviennent le plus souvent dans les corrections des lecteurs. Vérifie-les dans chaque texte.

1. **Terme interne non expliqué.** Un mot appris pendant le travail n’est pas connu du lecteur.
   - Avant : « Le pivot échoue sur les factures partielles. »
   - Après : « La fonction `build_pivot`, qui regroupe les lignes de facture par client, échoue sur les factures
     partielles. »
2. **Objet non nommé.** « La pièce », « le fichier », « ce cas » obligent le lecteur à deviner.
   - Avant : « Il faut corriger la pièce avant l’envoi. »
   - Après : « Il faut corriger la pièce jointe `facture-2026-11.pdf` du ticket avant l’envoi. »
3. **Phrase passive ou abstraite.** Le lecteur ne sait pas qui agit ni ce qui se passe concrètement.
   - Avant : « L’obligation est vérifiée dans le formulaire. »
   - Après : « Le formulaire refuse l’enregistrement si le champ `siret` est vide. »
4. **Traduction littérale de l’anglais.** Le mot français existe mais ne désigne pas la même chose.
   - Avant : « La carte affiche le total » (pour *card*) ; « adresser un problème » (pour *address*).
   - Après : « Le bloc « Total » affiche le montant » ; « corriger un problème ».
5. **Contexte absent en tête.** Le texte commence par l’action sans dire quel problème elle résout.
   - Avant : « J’ai remplacé le cache par une requête groupée. »
   - Après : « La liste des factures mettait 8 s à s’afficher, car chaque ligne lançait une requête. J’ai remplacé
     ces requêtes par une seule requête groupée. »

## Organiser une explication ou une procédure

- Commence par le résultat, la décision ou l’action recherchée. Définis les termes et les sigles que le lecteur
  risque de découvrir, même s’ils sont familiers aux personnes qui ont suivi la discussion.
- Place un prérequis ou une condition d’arrêt avant l’action concernée. Rapproche une observation de la décision
  qu’elle permet de prendre. Si le lecteur doit vérifier le résultat d’une étape, précise ce qu’il doit observer.
- Ajoute un exemple quand une règle ou une consigne reste abstraite. Garde ceux qui éclairent un choix ou rendent une
  conséquence concrète.
- Nomme l’acteur et choisis un verbe précis. Garde une idée principale par phrase et un sujet par paragraphe.
  Emploie le même terme pour le même concept. Reprends les libellés exacts de l’interface et écris les noms de
  fichiers, commandes, options et identifiants en code.
- Donne aux sections des titres qui permettent de retrouver une réponse. Numérote les étapes dont l’ordre compte.
  Utilise des puces pour les éléments indépendants.

Vérifie les affirmations techniques dans le code, les résultats observés ou la documentation. Distingue les faits
vérifiés, les hypothèses et les informations manquantes. Si une hypothèse guide la suite du travail, indique ce qui
permettrait de la vérifier.

## Écrire un commentaire de code ou une docstring

Lis l’implémentation et les fonctions qu’elle appelle. Repère ce que le code renvoie, ce qu’il modifie et à quel
moment ces effets se produisent.

- Place le commentaire près de la décision qu’il explique. Précise la contrainte qui justifie un choix ou le rôle
  d’une étape difficile à déduire du code. Si la raison reste inconnue après vérification, signale-le à la relecture.
- Dans une docstring, donne à l’appelant les informations qui influencent son usage de la fonction. Selon le cas,
  précise les préconditions, la valeur renvoyée, les effets de bord ou les erreurs. Suis le format du projet.
- Lors d’une révision, retire les commentaires qui répètent une instruction évidente. Si simplifier le code
  dépasse le périmètre demandé, propose cette modification séparément.
- Quand un commentaire cite un code ou un identifiant (règle de lint, option, constante), dis ce qu’il désigne avant
  d’expliquer le choix.
  - Avant : « `dependencies` et `operations` sont des listes déclarées comme attributs de classe. »
  - Après : « `RUF012` exige une annotation `ClassVar` sur un attribut de classe modifiable. Django déclare
    `dependencies` et `operations` comme des listes, sans annotation. »
- Avant de livrer, relis chaque commentaire ajouté ou modifié avec la section « Relire du point de vue du lecteur ».
  Dans ton compte rendu, indique les commentaires relus et ce que la relecture a changé, ou qu’elle n’a rien changé.

## Limites

- **Ne rien perdre ni inventer.** Après une réécriture, vérifie que les faits, les noms, les chiffres et les nuances
  (« peut », « semble », « dans la plupart des cas ») sont intacts.
- **Être bref sans style télégraphique.** Garde les verbes, les articles et les phrases complètes. Ne remplace pas
  une phrase par une flèche ou une suite de mots-clés.
- **La clarté passe avant les règles.** Si une règle rend une phrase moins claire, ne l’applique pas à cette phrase.

## Règles détaillées

Les fichiers de `references/` reformulent le cours Google Technical Writing One avec des exemples en français.
Lis celui qui correspond au texte en cours :

- `references/mots-et-phrases.md` : quand une phrase est longue, passive ou vague, ou quand tu introduis des termes,
  des sigles ou des pronoms dont le référent peut être ambigu.
- `references/listes-et-paragraphes.md` : quand le texte contient une énumération, un tableau ou des paragraphes de
  plus de cinq phrases.
- `references/lecteur-et-documents.md` : avant d’écrire un README, une spécification, un ticket ou tout document de
  plusieurs sections, et quand le lecteur n’a pas le même métier que toi.

## Relire du point de vue du lecteur

Relis chaque phrase avec ces questions, pas seulement le texte dans son ensemble.

- Le lecteur trouve-t-il la réponse dès le début ? Supprime les phrases qui annoncent ce que la suivante dit déjà.
- Si tu présentes un obstacle, quels faits le rendent pertinent pour le lecteur ? Si ta formulation suppose un
  événement que tu as toi-même imaginé, mentionne-le uniquement si la réponse à sa question en dépend.
  Dans ce cas, présente cet événement comme une hypothèse.
- Chaque terme, sigle et objet est-il connu du lecteur ou nommé précisément ?
- Le sujet de chaque verbe est-il ce qui fait réellement l’action ?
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
