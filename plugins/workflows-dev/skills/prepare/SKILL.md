---
name: prepare
description: Importe un ticket Jira et ses pièces jointes dans le suivi local du projet.
---

# Préparer le ticket

Lis d'abord le document de suivi des tickets indiqué dans `AGENTS.md` ou `CLAUDE.md`. La procédure ci-dessous
utilise la structure `.task/` par défaut. Si le projet indique d'autres emplacements, utilise-les.

Ce skill nécessite le serveur MCP `jira-mcp`. Si le serveur est indisponible ou que le ticket ne peut pas être lu,
signale la cause et arrête-toi avant de créer `ticket.md`.

1. Utilise la clé Jira donnée en paramètre, par exemple `PROJ-123`. À défaut, cherche-la dans le nom de la branche
   courante. Si tu ne trouves aucune clé, demande-la à l’utilisateur.
2. Récupère le ticket avec `mcp__jira-mcp__get_issue`. Range les pièces jointes utiles dans `.task/<KEY>/assets/`
   avec `mcp__jira-mcp__get_attachment`. Signale celles que tu ne peux pas lire.
3. Écris `.task/<KEY>/ticket.md` avec ces éléments.
   - `# <KEY> — <titre>`, puis le lien Jira.
   - La description du ticket telle quelle, avec son ordre, ses listes et ses liens.
   - Pour chaque demande, ajoute un titre `## D<n> — <titre>` devant son texte dans la description importée.
     Conserve le texte une seule fois et garde le contexte et les notes à leur place.
4. Si `ticket.md` existe, complète-le en gardant les numéros `D<n>`.

Termine par la liste des demandes et propose le skill `brainstorm`.
