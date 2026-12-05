---
name: ask
description: Lit l'état du projet (tickets, spécifications, tâches, journaux, changements git), présente où en est chaque ticket et recommande le prochain skill du parcours de développement à lancer, avec la commande exacte à taper. À lancer pour savoir quoi faire ensuite ou quel skill du parcours de développement utiliser.
argument-hint: "[ticket, demande ou question]"
disable-model-invocation: true
---

# Proposer la prochaine action du parcours de développement

Ce skill lit l'état du projet, présente où en est chaque ticket et recommande une seule
action. Avec un paramètre, il limite sa réponse au ticket, à la demande ou à la question
donnée. Il s'arrête après sa proposition, et le développeur tape lui-même la commande
recommandée.

## Limites

- N'écris, ne modifie et ne supprime aucun fichier.
- Ne lance pas le skill que tu recommandes.
- Ne lance ni `git add`, ni `git commit`, ni `git push`.
- Ne propose que les skills du parcours de développement ainsi que `journal`. Si aucun
  d'eux ne correspond, dis-le sans proposer d'autre skill.

## Parcours des skills

Les skills du parcours de développement se lancent dans cet ordre :

| Ordre | Commande | Effet | Session |
|---|---|---|---|
| 1 | `setup` | Une fois par projet, crée la documentation pour les agents et la signale dans `AGENTS.md` ou `CLAUDE.md`. | Session en cours |
| 2 | `import <clé>` | Facultatif. Pour un ticket qui vient d'un autre système que celui du projet, par exemple Jira, importe le ticket et ses pièces jointes dans le suivi du projet. | Session en cours |
| 3 | `brainstorm [sujet]` | Précise avec le développeur le comportement attendu d'une demande. | Session en cours |
| 4 | `to-spec` | Rédige la spécification à partir de la conversation. | Session de `brainstorm` |
| 5 | `dev <spécification>` | Prépare ou reprend le plan, développe les tâches disponibles, les vérifie et fait relire la demande. | Session en cours ou nouvelle session en reprise |

`dev` lance lui-même `codereview`. `journal` ne fait pas partie du parcours. Il tient le
journal d'un ticket pendant le travail, dans la session en cours.

Avant de recommander un skill ou de dire ce qu'il fait, lis son `SKILL.md`. Il se trouve
dans le dossier voisin de celui de ce skill : `../<nom>/SKILL.md`. Vérifie que la commande
et le paramètre que tu proposes correspondent à ce fichier.

## 1. Lire l'état du projet

Avant de parcourir les tickets, classe le paramètre selon la section 2. Pour reconnaître
un ticket existant, seuls le fichier de suivi des tickets et la liste des tickets du
projet sont nécessaires : les dossiers de `.task/` par défaut, ou les tickets du système
que décrit ce fichier. Pour une question sur un skill, lis le `SKILL.md` concerné et
réponds sans ouvrir les tickets, les journaux ou les diffs. Si le suivi des tickets n'est
pas configuré, ajoute la recommandation `setup` prévue ci-dessous.

1. Lis la section « Documentation pour les agents » de `AGENTS.md` ou de `CLAUDE.md`, à la
   racine du dépôt, puis le fichier de suivi des tickets qu'elle désigne. Si cette section
   manque mais qu'une autre section de ces fichiers désigne le fichier de suivi des
   tickets, utilise ce fichier et signale l'écart à la fin de ta réponse. Si aucune
   section ne le désigne, l'emplacement des tickets est inconnu. Saute alors les étapes 2
   à 4 et réponds seulement par les sections suivantes, chacune avec sa commande exacte et
   sa session.
   - Sous « Action recommandée », donne `setup` et sa raison.
   - Pour une clé de ticket, comme `PROJ-123`, ajoute « Ensuite » avec `import <clé>`.
     Pour une demande en texte, donne `brainstorm <texte>`. Une question sur un skill
     reçoit sa réponse avant « Action recommandée », sans section « Ensuite ».
2. Lis les tickets aux emplacements donnés par le fichier de suivi. Si un ticket est
   désigné, lis seulement ce ticket. Sans paramètre ou pour une demande en texte, lis tous
   les tickets du projet. Pour chaque demande, relève :
   - si sa spécification existe ;
   - le plan technique, les tâches par statut et dépendance, les vérifications en attente
     et le résultat de revue. À défaut de plan, relève ces informations dans les anciennes
     fiches de tâche.

   Lis les tâches là où le fichier de suivi les place, par exemple des sous-tickets. Les
   noms `**Statut**`, `**Bloqué par**`, `ready-for-agent`, `in-progress` et `done` sont
   les noms par défaut. Si le fichier de suivi des tickets en définit d'autres, comme des
   statuts Jira ou des liens de dépendance, lis ceux du projet.
3. Lis le journal de chaque ticket là où le fichier de suivi le place, par défaut
   `.task/<ticket>.journal.md`, et relève les cases non cochées de sa section « Reste à
   faire ». Si ce fichier range le travail restant ailleurs, par exemple dans des tâches,
   l'étape 2 l'a déjà relevé. Pour les journaux par défaut, rattache un journal au ticket
   dont la clé est le nom du journal ou figure dans ce nom. Par exemple, le journal
   `feat-export-csv.journal.md` est celui du ticket `export-csv`.
4. Lance `git status --short` et `git branch --show-current`. Le ticket de la branche
   courante est celui dont la clé figure dans le nom de la branche ; il peut ne pas
   exister.

## 2. Avec un paramètre

Sans paramètre, passe à la section 3. Sinon, retiens la première forme du tableau qui
convient :

| Forme | Critère | Réponse |
|---|---|---|
| Ticket existant | Paramètre sans espace qui désigne un ticket du suivi du projet : le nom d'un dossier de ticket par défaut, ou la clé d'un ticket du système que décrit le fichier de suivi. | Sections 3 et 4, limitées à ce ticket et à son journal. |
| Question sur un skill | Question sur un skill ou sur le parcours, ou nom de skill seul, comme `dev`. | La réponse seule, tirée du `SKILL.md` du skill concerné. Pour un skill extérieur au parcours de développement, à l’exception de `journal`, dis qu'aucun de ces skills ne correspond. |
| Ticket d'un autre système | Clé d'un ticket qui vient d'un autre système que celui du projet, comme `PROJ-123` pour un projet qui suit ses tickets dans `.task/`. | `import <clé>` |
| Clé introuvable | Tout autre paramètre sans espace. | Une phrase qui annonce que le ticket est introuvable, puis les clés des tickets existants. |
| Demande en texte | Tout autre paramètre, y compris un travail qui nomme un skill, comme « réécrire dev ». | Voir ci-dessous. |

Pour une demande en texte, compare-la aux demandes de chaque ticket et retiens le premier
cas qui convient :

1. Si un ticket couvre la demande, nomme ce ticket, dis pourquoi en une phrase, puis
   réponds comme pour un ticket existant.
2. Si la demande correspond à la description d'un skill autre que `brainstorm`, comme
   « noter une décision » pour `journal`, deux skills peuvent convenir. Recommande ce
   skill et cite `brainstorm` parmi les autres actions possibles, chacun avec son effet.
3. Si aucun ticket ne couvre la demande, recommande `brainstorm <texte de la demande>`.

Dans les cas 2 et 3, la réponse ne contient pas d'état des tickets.

## 3. Choisir l'action recommandée

Relève une seule action par demande, celle de plus petit rang parmi les rangs 1 à 4, et
une action de rang 5 par case non cochée d'un journal :

1. Pour une demande commencée, propose `dev` si du travail indépendant peut avancer ou si
   la revue reste à faire. Si seuls des contrôles du développeur bloquent la suite,
   indique leur parcours et le résultat attendu, puis donne la commande de reprise avec
   les résultats.
2. Pour une demande planifiée qui a une tâche disponible, propose `dev` sur sa
   spécification.
3. Pour une demande spécifiée sans plan ni anciennes fiches, propose `dev` pour la
   développer.
4. Si une demande n'a pas de spécification, l'action est `brainstorm` sur cette demande.
   `to-spec` se lance ensuite dans la même session.
5. Si une case de « Reste à faire » n'est pas cochée dans un journal, cite la case et
   propose le skill du parcours de développement qui lui correspond, ou indique qu'aucun
   ne correspond.

Une demande terminée et relue n’a pas d’action. Pour les anciennes fiches, toutes les
tâches `done` indiquent la fin de la demande si aucune revue ni vérification ne reste en
attente.

Recommande une seule action, celle de plus petit rang, tous tickets confondus. À rang
égal, recommande celle du ticket de la branche courante, puis celle de la demande de plus
petit numéro dans un même ticket. Si plusieurs actions restent à égalité, recommande l'une
d'elles et indique que les autres ont le même rang.

Si aucun ticket n'a d'action possible, annonce-le et demande au développeur sur quel sujet
travailler.

## 4. Présenter la proposition

Réponds avec les trois sections du modèle ci-dessous, ou avec la réponse plus courte que
la section 1 ou 2 prévoit.

- Sans paramètre, présente en premier le ticket de la branche courante. S'il n'existe pas,
  indique-le en une ligne. Présente à part un journal qui ne correspond à aucun ticket.
- Donne pour chaque demande la présence d'une spécification et le nombre de tâches par
  statut, et pour chaque ticket les cases non cochées de son journal.
- Donne pour chaque action la commande exacte à taper, avec son paramètre, et la session
  où la lancer, d'après le tableau du parcours. Écris la commande avec `/` dans Claude
  Code et avec `$` dans Codex.
- Donne la raison de l'action recommandée en une phrase.
- Sous « Autres actions possibles », écris « Aucune » s'il n'y en a pas.

Exemple, dans Claude Code, sur la branche `export-csv` :

```markdown
## État des tickets

### export-csv (branche courante)

- D1 — Export des factures : spécification présente ; tâches : 1 `done`, 1 `in-progress`, 2 `ready-for-agent`
- D2 — Export des tiers : pas de spécification
- Journal : 1 case non cochée — « Mesurer la durée de l'export sur 10 000 factures »

### PROJ-123

- D1 — Relance automatique : spécification présente ; plan à préparer
- Pas de journal

## Action recommandée

`/dev .task/export-csv/01-exporter-les-factures-en-csv/spec.md` — session en cours

Raison : la tâche 2 de D1 est au statut `in-progress`, et une tâche commencée passe avant tout autre travail.

## Autres actions possibles

- `/dev .task/PROJ-123/01-automatiser-les-relances/spec.md` — session en cours — développer D1.
- `/brainstorm export-csv D2` — session en cours — préciser D2, puis `/to-spec` dans la même session.
- Journal de `export-csv`, « Mesurer la durée de l'export sur 10 000 factures » — aucun skill du parcours de développement ne correspond.
```
