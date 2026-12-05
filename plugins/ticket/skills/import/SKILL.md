---
name: import
description: Importe un ticket d'un système de suivi externe, par exemple Jira, et ses pièces jointes dans le suivi des tickets du projet, qui peut être un autre système. À utiliser pour travailler un ticket qui vient d'ailleurs que du suivi du projet.
argument-hint: "[clé du ticket]"
---

# Importer un ticket

Lis d'abord le document de suivi des tickets indiqué dans `AGENTS.md` ou `CLAUDE.md`. Il
dit où et dans quel format le projet suit ses tickets, et parfois quel serveur MCP
utiliser. La procédure ci-dessous utilise la structure `.task/` par défaut. Si le projet
indique d'autres emplacements ou un autre format, utilise-les.

## 1. Vérifier qu'il y a quelque chose à importer

1. Utilise la clé donnée en paramètre, par exemple `PROJ-123`. À défaut, cherche-la dans
   le nom de la branche courante. Si tu ne trouves aucune clé, demande-la à l'utilisateur.
2. Si le ticket source est déjà dans le système de suivi du projet, il n'y a rien à
   importer. C'est le cas, par exemple, d'une clé du projet Jira que désigne le document
   de suivi. Dis-le, propose le skill `brainstorm` sur ce ticket et arrête-toi.

## 2. Choisir le serveur MCP

- Si le document de suivi désigne un serveur MCP et que ce serveur est disponible dans la
  session, utilise-le.
- Sinon, si le serveur MCP Atlassian est installé (outils `mcp__atlassian__*`),
  utilise-le : `getJiraIssue` pour lire le ticket, et l'opération
  `downloadJiraIssueAttachment` pour les pièces jointes, que tu trouves avec `discover`
  puis que tu lances avec `executeRead`.
- Sinon, signale qu'aucun serveur MCP ne permet de lire le ticket et arrête-toi avant
  d'écrire quoi que ce soit.

Si le ticket ne peut pas être lu, signale la cause et arrête-toi aussi avant d'écrire.

## 3. Écrire le ticket importé

Écris le ticket à l'emplacement et dans le format que décrit le document de suivi. Par
défaut :

1. Range les pièces jointes utiles dans `.task/<KEY>/assets/`. Signale celles que tu ne
   peux pas lire.
2. Écris `.task/<KEY>/ticket.md` avec ces éléments.
   - `# <KEY> — <titre>`, puis le lien vers le ticket source.
   - La description du ticket telle quelle, avec son ordre, ses listes et ses liens.
   - Pour chaque demande, ajoute un titre `## D<n> — <titre>` devant son texte dans la
     description importée. Conserve le texte une seule fois et garde le contexte et les
     notes à leur place.
3. Si `ticket.md` existe, complète-le en gardant les numéros `D<n>`.

Termine par la liste des demandes et propose le skill `brainstorm`.
