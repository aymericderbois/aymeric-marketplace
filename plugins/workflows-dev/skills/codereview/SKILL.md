---
name: codereview
description: Relit les changements depuis un point de départ (commit, branche, tag) selon deux axes, les standards du dépôt et la spécification, avec deux sous-agents lancés en parallèle, puis présente les deux rapports côte à côte sans modifier de fichier. À utiliser pour relire une branche, une tâche terminée ou des changements en cours, ou quand dev demande une revue.
argument-hint: "[point de départ] [spécification]"
---

# Relire les changements selon les standards et la spécification

Ce skill relit les changements faits depuis un point de départ selon deux axes :

- **Standards** : le code respecte-t-il les règles documentées du dépôt ?
- **Spec** : le code fait-il exactement ce que demande la spécification ?

Un sous-agent traite chaque axe, avec un contexte neuf, pour qu'un axe n'influence pas l'autre. Ce skill et ses
sous-agents ne modifient aucun fichier : la correction des constats revient à `dev` ou au développeur.

## 1. Fixer le point de départ

- Le point de départ est le commit, la branche ou le tag passé en paramètre (`main`, `HEAD~3`, un SHA…). S'il manque,
  demande-le et attends la réponse.
- Vérifie qu'il existe avec `git rev-parse --verify <point>^{commit}`. S'il est introuvable, signale-le et arrête-toi.
- Calcule la base de comparaison avec `git merge-base <point> HEAD`. La revue porte sur `git diff <base>`, qui compare
  cette base aux fichiers du répertoire de travail : les changements non commités, indexés ou non, sont compris.
  Ajoute les fichiers non suivis que liste `git status --short` (lignes `??`), qui n'apparaissent pas dans ce diff.
- Quand `dev` transmet le périmètre et l’état initial de la demande, utilise-les pour isoler ses changements
  dans le diff et les fichiers non suivis. Donne ces indications aux deux relecteurs, notamment pour les fichiers
  qui contenaient déjà des modifications.
- Note la liste des commits avec `git log --oneline <base>..HEAD`.
- Si le diff est vide et qu'aucun fichier non suivi n'apparaît, signale qu'il n'y a aucun changement et arrête-toi.

## 2. Retrouver la spécification

Cherche la spécification dans cet ordre :

1. Le chemin ou le texte de la spécification passé en paramètre.
2. Le fichier de tâche ou la spécification trouvé selon le fichier de suivi des tickets. La section « Documentation
   pour les agents » de `AGENTS.md` ou de `CLAUDE.md`, à la racine du dépôt, indique ce fichier (souvent
   `docs/agents/issue.md`). Repère le ticket grâce au nom de la branche, aux messages de commit et aux fichiers
   modifiés. Un fichier de tâche renvoie à la spécification de sa demande : transmets les deux.
3. Sinon, demande à l'utilisateur où se trouve la spécification. S'il répond qu'il n'y en a pas, l'axe Spec est sauté
   et le rapport l'indique.

## 3. Rassembler les règles du dépôt

- Liste les fichiers qui décrivent comment écrire le code : `AGENTS.md`, `CLAUDE.md`, les fichiers de conventions
  (`CONTRIBUTING.md`, `CODING_STANDARDS.md`…) et les ADR, par exemple `docs/agents/adr/`.
- Liste aussi la configuration des outils qui contrôlent déjà le code (pre-commit, formateur, linter, type-checker,
  par exemple `.pre-commit-config.yaml` ou `pyproject.toml`). Les sous-agents ne rapportent pas ce que ces outils
  contrôlent.

## 4. Lancer les deux sous-agents en parallèle

Lance les deux sous-agents dans le même message (outil `Agent` dans Claude Code, sous-agents dans Codex), au premier
plan, chacun avec un contexte neuf. Un sous-agent ne voit que sa consigne : donne-lui toutes les informations
ci-dessous. Demande-lui de ne modifier aucun fichier. Sans spécification, ne lance que le sous-agent Standards.

### Consigne du sous-agent Standards

Donne-lui :

- le point de départ, la base, la commande `git diff <base>`, la liste des fichiers non suivis et celle des commits ;
- la liste des fichiers de règles et de configuration des outils trouvés à l'étape 3 ;
- le chemin absolu de [la liste des défauts](references/defauts-de-code.md), à lire pour cet axe ;
- cette consigne : « Lis le diff et les fichiers non suivis sans modifier de fichier. Rapporte, par fichier :
  (a) les **violations** des règles documentées du dépôt, en citant le fichier et la règle ; (b) les **avis** sur les
  défauts de code de la liste, en nommant le défaut et en citant le passage concerné. Un défaut de la liste reste un
  avis, jamais une violation. Une règle documentée du dépôt l'emporte sur la liste : si elle autorise ce que la liste
  signalerait, ne rapporte rien. Ne rapporte pas ce que les outils du projet contrôlent déjà (formatage, linter,
  type-checker). Sépare les violations des avis. 400 mots au plus. »

### Consigne du sous-agent Spec

Donne-lui :

- le point de départ, la base, la commande `git diff <base>`, la liste des fichiers non suivis et celle des commits ;
- la spécification (chemin ou texte) et, s’il existe, le fichier de tâche fourni ;
- cette consigne : « Lis la spécification, puis le diff et les fichiers non suivis, sans modifier de fichier.
  Rapporte : (a) les exigences manquantes ou partielles ; (b) les comportements ajoutés sans être demandés ; (c) les
  exigences qui semblent faites mais le sont mal. Pour chaque constat, cite la case de la spécification concernée ;
  pour un comportement ajouté, cite la case la plus proche ou indique qu'aucune ne le couvre. Ne rapporte pas ce que
  les outils du projet contrôlent déjà. 400 mots au plus. »

## 5. Présenter le rapport

- Présente le rapport du sous-agent Standards sous `## Standards` et celui du sous-agent Spec sous `## Spec`, tels
  quels ou à peine remis en forme. Ne fusionne pas les constats et ne les reclasse pas d'un axe à l'autre : un code
  peut respecter toutes les règles et faire autre chose que la spécification, ou l'inverse.
- Sans spécification, écris sous `## Spec` que l'axe a été sauté faute de spécification.
- Si une revue demandée échoue ou rend une réponse inexploitable, indique l'axe concerné et la cause connue.
  Compte les constats uniquement pour les rapports reçus.
- Termine par une ligne qui donne, pour chaque axe, le nombre de constats et le constat le plus grave de cet axe. Ne
  désigne pas de constat le plus grave entre les deux axes.
- Ne modifie aucun fichier, ni la spécification, ni le fichier de tâche, ni le code.
