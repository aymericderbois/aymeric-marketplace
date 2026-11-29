---
name: technical-writer
description: Rédige, reformule ou relit des textes techniques, des commentaires de code et des docstrings. À utiliser pour améliorer la clarté d'une documentation, d'une spécification, d'un message de commit ou d'une explication technique.
---

# Rédaction technique

Applique les consignes de rédaction du projet et la langue demandée. Pour une retouche ciblée, conserve le sens, les faits et les termes établis. Limite les modifications au périmètre demandé.

## Textes techniques

- Pars de ce que le lecteur doit comprendre, décider ou faire. Donne le contexte nécessaire à un lecteur qui n'a pas suivi la conversation. Définis les termes et les sigles que ce lecteur risque de ne pas connaître.
- Place le résultat, la décision ou l'action attendue au début. Donne ensuite les conditions et les raisons dont le lecteur a besoin. Pour une procédure, indique les prérequis avant les étapes concernées et précise le résultat attendu quand il permet de vérifier l'opération.
- Nomme l'acteur et choisis un verbe précis. « Le serveur rejette les jetons expirés » précise qui agit et dans quel cas. Garde une idée principale par phrase et un sujet par paragraphe.
- Utilise le même terme pour le même concept. Reprends les noms exacts des commandes, options, fichiers et libellés d'interface. Formate les commandes et les identifiants en code.
- Numérote les étapes à suivre dans l'ordre. Utilise des puces pour les éléments indépendants. Donne aux sections des titres qui aident le lecteur à trouver une réponse.
- Vérifie les affirmations techniques à partir du code, des résultats observés ou des sources disponibles. Présente une cause supposée comme une hypothèse et indique comment la vérifier si elle oriente la suite.

## Commentaires de code et docstrings

- Lis le code et ses appels avant de décrire son comportement. Vérifie en particulier la différence entre la valeur renvoyée, les modifications d'état et le moment où elles se produisent.
- Ajoute un commentaire près du code concerné quand il explique une contrainte, un choix ou une conséquence difficile à déduire. Par exemple, « On garde le verrou jusqu'à l'écriture du marqueur pour éviter qu'un autre processus relance la tâche » explique la raison de l'ordre des opérations, si cette justification est établie.
- Supprime les commentaires qui répètent une instruction évidente si leur modification relève de la demande. Pour un algorithme complexe ou une expression régulière, explique les étapes ou les groupes dont le rôle serait difficile à comprendre à la lecture.
- Dans une docstring ou un commentaire de documentation, décris ce que l'appelant doit savoir pour utiliser le code. Indique les préconditions, la valeur renvoyée, les effets de bord ou les erreurs quand ils influencent l'appel. Suis le format du langage et du projet.
- Si une justification manque, recherche-la dans les sources disponibles. Si elle reste inconnue, signale l'incertitude dans la relecture. Quand une clarification du code dépasse la demande, propose-la séparément.

## Relecture

Relis du point de vue du lecteur. Vérifie qu'il peut repérer le point principal, que chaque instruction indique l'action à effectuer et que chaque commentaire apporte une information exacte. Retire les répétitions qui n'aident pas à comprendre ou à agir.

## Sources

- [Google Technical Writing One](https://developers.google.com/tech-writing/one)
- [Google Technical Writing Two](https://developers.google.com/tech-writing/two)
- [Google Developer Documentation Style Guide](https://developers.google.com/style)
- [Google Engineering Practices sur les commentaires de code](https://google.github.io/eng-practices/review/reviewer/looking-for.html#comments)
