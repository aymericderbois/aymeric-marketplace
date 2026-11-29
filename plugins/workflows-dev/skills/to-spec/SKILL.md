---
name: to-spec
description: Rédige la spécification des demandes à partir de la conversation, sans nouvelle question sur le besoin. À lancer après brainstorm ou après une discussion qui a précisé le comportement attendu.
argument-hint: "[demande]"
---

# Rédiger la spécification

Ce skill rédige la spécification à partir des décisions prises dans la conversation. Il ne pose pas de question sur le
besoin : `brainstorm` s'en charge.
Une conversation qui contient déjà les décisions nécessaires suffit.

## 1. Vérifier que la conversation suffit

- Pars du résumé validé à la fin de `brainstorm` ou, à défaut, d'une discussion qui a précisé le comportement
  attendu.
- Si l'utilisateur passe une demande en paramètre, limite la spécification à cette demande.
- La conversation suffit si tu peux rédiger chaque case avec la valeur retenue (rôle, libellé, seuil, message) sans
  l'inventer. Sinon, liste les points manquants, propose à l'utilisateur de lancer `brainstorm` sur ces points
  et arrête-toi.
- Pour cocher ce qui est déjà vrai dans le produit, appuie-toi sur l'exploration faite dans la conversation. Si elle
  manque, vérifie dans le code.

## 2. Trouver où écrire

- La section « Documentation pour les agents » de `AGENTS.md` ou de `CLAUDE.md`, à la racine du dépôt, indique le
  fichier qui décrit le suivi des tickets. Si aucun de ces fichiers ne contient cette section, propose à l'utilisateur
  de lancer le skill `setup` et arrête-toi.
- Lis ce fichier et suis ses consignes pour savoir où ranger la spécification de chaque demande. Si le sujet n'a pas
  encore de ticket, crée-le comme ce fichier l'indique.
- Si une spécification existe déjà, relis-la, mets-la à jour et garde les sections `## Tâches techniques` et
  `## Décisions techniques`.

## 3. Rédiger

- Rédige une spécification par demande, au format suivant, sans sous-section vide.
- `## Problème` décrit en deux ou trois phrases ce qui gêne l'utilisateur aujourd'hui, de son point de vue.
  `## Solution` décrit ce qu'il pourra faire, sans détail technique. Ces deux sections permettent à un lecteur qui
  n'a pas suivi la conversation de comprendre la demande.
- Remplace chaque terme flou par un terme unique pris dans l'interface.
- Le titre de l'étape nomme le moment ou le sujet (`## Étape 1 — Saisie de l'adresse`). L'ordre des étapes est le parcours.
- Un groupe est une étiquette suivie de deux-points (`Droits :`, `Messages :`), puis ses cases. Pas de titre intermédiaire.
- Une case est une action ou une règle vérifiable, et elle contient déjà la valeur retenue : rôle, libellé, seuil, message.
- Un cas limite, un libellé et un message sont des cases. Les cases sont les critères d'acceptation.
- Le lien vers le document qui détaille une case se place sur cette case.
- Écris `## Décisions` seulement si la raison d'un choix mérite d'être conservée et ne tient pas dans la case.
- `## Hors périmètre` seulement s'il y a une exclusion.
- `[x]` pour ce qui est déjà vrai dans le produit, `[ ]` pour ce qui reste à faire.

<markdown-output>
# Demande <n> — <titre>

## Problème

<ce qui gêne l'utilisateur aujourd'hui, de son point de vue>

## Solution

<ce que l'utilisateur pourra faire, en deux ou trois phrases>

## Étape 1 — <moment du parcours>

- [ ] <action, avec le mot de l'interface> (<valeur retenue>)
- [ ] <cas> → <comportement>

<Groupe> :

- [ ] <emplacement> → « <texte exact> »
- [ ] <règle> : <comportement retenu> ([<doc>](chemin))

## Étape 2 — <moment suivant>

- [ ] <action>

## Décisions
- <choix> — <raison qui ne tient pas dans la case>

## Hors périmètre
- <ce que la demande ne fait pas>

</markdown-output>

## 4. Conclusion

- Termine par la liste des spécifications créées ou mises à jour, avec leur chemin, puis propose `dev`.
