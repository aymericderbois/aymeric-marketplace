---
name: brainstorm
description: Explore un sujet et pose les questions produit qui précisent le comportement attendu, sans rédiger la spécification. Sans paramètre, cherche le prochain sujet dans les tickets et les journaux du projet.
argument-hint: "[sujet, lien ou référence de ticket]"
---

# Préciser un sujet

Ce skill précise avec l'utilisateur le comportement attendu, sans écrire de fichier. Le
skill `to-spec` rédige ensuite la spécification à partir de cette conversation, dans la
même session.

## 1. Trouver le sujet

- Pour lire ou chercher un ticket, lis le fichier qui décrit le suivi des tickets et suis
  ses consignes. La section « Documentation pour les agents » de `AGENTS.md` ou de
  `CLAUDE.md`, à la racine du dépôt, indique ce fichier. Si aucun de ces fichiers ne
  contient cette section, propose à l'utilisateur de lancer le skill `setup`.
- Si l'utilisateur passe un sujet en paramètre, limite le brainstorm à ce sujet :
  - Une demande écrite en texte est le sujet.
  - Pour un lien, lis la page ou le ticket qu'il désigne. Si tu ne peux pas le lire,
    demande son contenu à l'utilisateur.
  - Pour une référence de ticket ou de demande, cherche-la dans le suivi des tickets.
- Sans paramètre, cherche les sujets à préciser dans tous les tickets du projet, et pas
  seulement dans celui que désigne la branche : ce sont les demandes qui n'ont pas encore
  de spécification. Lis aussi le travail restant noté dans les journaux que tient le skill
  `journal`, là où le fichier de suivi des tickets les place. Par défaut, ce sont les
  cases non cochées de la section « Reste à faire » des journaux
  `.task/<ticket>.journal.md`. Ce travail restant peut annoncer le prochain sujet.
  - Si un seul sujet correspond, annonce-le et commence.
  - Si plusieurs sujets correspondent, propose-les, recommande-en un et attends le choix
    de l'utilisateur.
  - Si aucun sujet ne correspond, arrête-toi et demande à l'utilisateur sur quel sujet
    travailler.

## 2. Exploration

- Cherche dans le code les écrans, parcours, libellés et règles en place.
- Pour une recherche large dans Claude Code, utilise un sous-agent `Explore` avec le
  modèle `sonnet` si disponible. Sinon, cherche directement dans les écrans, parcours et
  règles concernés.
- Prépare les questions sans proposer de solution technique.
- Pour chaque demande, examine qui agit, ses droits et son type de compte, le parcours
  avec les mots de l'interface, les règles, les cas limites, les messages, le sort des
  données existantes et ce qui reste hors de la demande.

## 3. Questions

- Si le ticket ou le comportement actuel du produit donne la réponse, ne pose pas la
  question. Retiens cette réponse et reprends-la dans le résumé.
- Sinon, pose la question en texte, sans formulaire de choix. Groupe les questions
  indépendantes par lots. Donne le contexte et les réponses possibles avec leurs effets
  pour l'utilisateur final. Recommande une réponse.
- Si un choix technique change ce que voit l'utilisateur, pose la question avec les mots
  du produit. Exemple : « Un tiers peut-il avoir plusieurs adresses ? ».
- Ne pose pas trop de questions d'un coup. Rappelle le contexte et la demande initiale
  pour que l'utilisateur ait toutes les informations nécessaires pour répondre.
- Remplace chaque terme flou par un terme unique pris dans l'interface.
- Quand toutes les questions ont une réponse, résume chaque demande avec ses décisions et
  demande « OK ou à ajuster ? ».

## 4. Conclusion

- Après l'accord de l'utilisateur, propose-lui de lancer `to-spec` dans la même session
  pour rédiger la spécification.
