# Suivi des tickets

Les tickets du projet sont des fichiers Markdown rangés dans le dossier `.task/`, à la racine du dépôt.

## Organisation

- Chaque ticket a son propre dossier `.task/<KEY>/`, y compris un sous-ticket. `<KEY>` reprend la clé du ticket
  d'origine, par exemple `PROJ-123` pour un ticket Jira. Un ticket créé dans le projet reçoit un nom court en
  minuscules, avec des tirets.
- `.task/<KEY>/ticket.md` contient le titre `# <KEY> — <titre>`, le lien vers le ticket d'origine s'il existe, la
  description, puis une section `## D<n> — <titre>` par demande.
- Chaque demande `D<n>` a son dossier `.task/<KEY>/<nn>-<titre-court>/`, créé avec sa spécification. `<nn>` est le
  numéro de la demande sur deux chiffres. Le titre décrit ce que la demande permettra de faire, avec des mots séparés
  par des tirets, par exemple `.task/<KEY>/01-exporter-les-factures-en-csv/`.
- La spécification de `D<n>` se trouve dans `spec.md`, dans le dossier de la demande.
- Le plan technique de `D<n>` se trouve dans `plan.md`, dans le dossier de la demande. Il liste les tâches avec leur
  statut et leurs dépendances. Jusqu'à trois tâches, il contient aussi la section de chaque tâche. Au-delà, pour
  garder le plan court, chaque tâche a sa fiche `<mm>-<titre-court>.md` dans le dossier de la demande, par exemple
  `01-ajouter-le-bouton-d-export.md`. La section ou la fiche donne le changement prévu, les fichiers concernés et la
  vérification.
- Une demande créée avant cette organisation garde ses fichiers en place : sa spécification `demande-<n>*.md` ou
  `demande-<n>-<titre-court>/spec.md`, et son plan ou ses anciennes fiches `tache-<m>*.md` dans son dossier
  `demande-<n>*/`. En reprise, consulter le plan ou, à défaut, ces anciennes fiches.
- `.task/<KEY>/assets/` contient les pièces jointes.

## Tâches

Dans le plan, chaque tâche indique les deux champs suivants :

- `**Statut**` : `ready-for-agent` pour une tâche prête à développer, `in-progress` pour une tâche dont le
  développement a commencé, `done` pour une tâche terminée dont toutes les cases sont vérifiées.
- `**Bloqué par**` : les numéros des tâches à terminer avant celle-ci, ou « Aucune ».

## Lire un ticket

Lire `.task/<KEY>/ticket.md`, puis les spécifications des demandes. Pour retrouver `D<n>`, chercher
`<nn>-*/spec.md`, puis les anciens fichiers `demande-<n>*.md` ou `demande-<n>-*/spec.md`.
Pour une mise à jour, reprendre le fichier à son chemin actuel.
Si la clé n'est pas fournie, la chercher dans le nom de la branche courante, puis parmi les dossiers de `.task/`.
Si plusieurs tickets restent possibles, demander à l'utilisateur lequel utiliser.

## Créer un ticket

Créer `.task/<KEY>/ticket.md` selon l'organisation ci-dessus. Numéroter les demandes à partir de `D1` et garder leurs
numéros lors des mises à jour, car chaque dossier de demande reprend ce numéro.
