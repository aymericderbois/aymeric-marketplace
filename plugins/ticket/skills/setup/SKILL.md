---
name: setup
description: Prépare un projet pour les skills du parcours de développement en créant dans docs/agents/ la description du suivi des tickets, un glossaire et un dossier d'ADR, puis en les signalant dans AGENTS.md ou CLAUDE.md.
argument-hint: "[dossier, par défaut docs/agents]"
disable-model-invocation: true
---

# Préparer un projet pour les skills du parcours de développement

Ce skill crée dans le projet les documents que les agents consultent : la description du suivi des tickets, le
glossaire du domaine et le dossier des décisions d'architecture (ADR). Il ajoute ensuite aux instructions du projet
une section qui indique où les trouver. Claude Code et Codex chargent ces instructions à chaque session : les skills
trouvent ainsi les documents sans connaître leur dossier, qui peut changer d'un projet à l'autre.

## 1. Créer les documents

Le dossier est celui passé en paramètre, sinon `docs/agents`. Son chemin part de la racine du dépôt. Copie dans ce
dossier les modèles du dossier `templates/` de ce skill, en gardant leur chemin relatif : `issue.md`, `glossary.md` et
`adr/README.md`. Garde tel quel un fichier qui existe déjà, car il peut contenir des informations propres au projet.

## 2. Signaler les documents dans les instructions du projet

Par défaut, Claude Code lit `CLAUDE.md` lorsqu'il existe, et `AGENTS.md` sinon ; Codex lit `AGENTS.md`. Ajoute donc
la section ci-dessous aux fichiers d'instructions situés à la racine du dépôt :

- Si `CLAUDE.md` importe `AGENTS.md` avec une ligne `@AGENTS.md`, ou si l'un des deux fichiers est un lien symbolique
  vers l'autre, les deux outils lisent le même texte : ajoute la section une seule fois, dans `AGENTS.md` pour un
  import, ou dans la cible du lien.
- Sinon, ajoute-la à chaque fichier présent.
- Si aucun des deux n'existe, crée `AGENTS.md` avec le titre `# AGENTS.md`, suivi de la section.

Place la section à la fin du fichier et remplace `<dossier>` par le dossier retenu. Si le fichier contient déjà une
section `## Documentation pour les agents`, laisse-la à sa place : mets à jour ou ajoute ses entrées Tickets,
Vocabulaire et Décisions d'architecture, sans toucher à ses autres lignes.

```markdown
## Documentation pour les agents

- Tickets : `<dossier>/issue.md` indique où le projet range ses tickets et comment les lire ou les créer. Le lire
  avant de chercher, de lire ou de créer un ticket.
- Vocabulaire : `<dossier>/glossary.md` définit les termes du domaine. Employer ces termes dans les tickets, les
  spécifications et le code.
- Décisions d'architecture : `<dossier>/adr/` contient une ADR par fichier. Avant de modifier une partie du projet,
  lire les ADR qui la concernent et signaler à l'utilisateur tout changement qui en contredit une.
  `<dossier>/adr/README.md` décrit le format d'une ADR et les cas où en écrire une.
```

## 3. Compte rendu

Vérifie que les trois chemins de la section pointent vers les documents attendus. Liste les fichiers créés,
ceux qui existaient déjà et les fichiers d'instructions créés ou modifiés. Si `CLAUDE.md`
existe sans `AGENTS.md`, signale que Codex ne lira pas la section. Rappelle enfin que `issue.md` décrit par défaut des
tickets rangés dans `.task/` : si le projet suit ses tickets ailleurs, il faut adapter ce fichier.
