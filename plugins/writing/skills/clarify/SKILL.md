---
name: clarify
description: >-
  Reprend une explication technique quand le lecteur dit « je ne comprends pas », demande « quel est le problème ? »
  ou cite un passage dont le sens ou les conséquences lui échappent.
---

# Reprendre une explication

Repars du passage cité ou, si le lecteur n’en cite aucun, de la dernière explication. Retrouve dans l’échange
ce qu’il cherchait à faire ou à comprendre. Réponds d’abord à la question qui lui reste.

- S’il demande « quel est le problème ? », dis ce qui l’empêche concrètement d’atteindre son objectif. Si rien ne
  le bloque dans la situation décrite, dis-le. Vérifie ce que ta formulation suppose déjà arrivé. Si tu as
  introduit toi-même cet événement, dis que c’était ton hypothèse. Si elle ne change rien à la réponse,
  écarte-la et reviens à la question du lecteur.
- S’il demande ce qu’une phrase veut dire, suis un exemple de son projet. Nomme ce qui agit, sur quoi et à quel
  moment. Si quelque chose échoue, indique le résultat attendu, ce que le lecteur observe et la cause si elle est
  connue.
- Si le lecteur redemande une explication, cherche le lien que ta réponse précédente lui laissait à déduire.
  Montre ce lien sur son exemple. Si le passage peut encore se comprendre de plusieurs façons, pose une question
  ciblée.

Une demande d’explication appelle une réponse dans la conversation. Propose un choix seulement si sa réponse
change une décision que le lecteur cherche à prendre. Attends une demande de modification pour éditer le code,
le ticket ou la mémoire.

## Exemple

Le lecteur demande si le chemin du dossier d’état peut devenir une option du module. Tu parles de « recréer le
dossier » alors qu’il n’a évoqué aucune suppression. Il répond « En fait, je ne comprends pas le problème ».

> En disant « recréer », j’ai supposé que quelqu’un avait supprimé le dossier. C’est moi qui ai introduit cette
> idée. Tu demandais si le déploiement pouvait choisir le chemin du dossier. Oui, le module peut exposer
> `stateDir` comme option et créer le dossier au chemin choisi s’il manque.
