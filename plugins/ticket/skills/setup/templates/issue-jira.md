<!--
Modèle de suivi des tickets dans Jira. Remplace chaque valeur entre chevrons, par exemple
`<CLÉ>`, par celle du projet, puis supprime ce commentaire. Les identifiants des champs
personnalisés sont visibles dans la réponse de `getJiraIssue` ou dans l'administration du
projet Jira.
-->

# Suivi des tickets

Les tickets du projet sont dans Jira, dans le projet `<CLÉ>` du site
`<site>.atlassian.net` (cloudId `<cloudId>`). Les agents y accèdent par le serveur MCP
`atlassian`. Si ce serveur ne répond pas, signale-le et arrête-toi avant d'écrire quoi que
ce soit.

<Moyen de filtrer les tickets du dépôt. Par exemple : « Le projet `<CLÉ>` regroupe les
tickets de plusieurs dépôts. L'étiquette `<étiquette>` désigne ceux de ce dépôt :
ajoute-la à chaque ticket que tu crées et à chaque requête JQL. » Supprime ce paragraphe
si le projet Jira ne contient que les tickets de ce dépôt.>

## Organisation

| Élément du parcours | Type Jira | Rattachement |
|---|---|---|
| Sujet qui regroupe plusieurs demandes | Epic | Aucun |
| Demande | `<type de la demande, par exemple Story>`, ou `<type d'un défaut, par exemple Bug>` | Enfant de l'Epic du sujet, s'il y en a une |
| Tâche du plan technique | Subtask | Enfant de la demande |

- Une demande correspond à un ticket. Sa clé Jira, par exemple `<CLÉ>-123`, remplace la
  numérotation `D<n>`. Si le brainstorm découpe un sujet en plusieurs demandes, crée un
  ticket par demande sous la même Epic.
- La clé d'un ticket a le format `<CLÉ>-<numéro>`. Cherche ce format dans le nom de la
  branche courante.

## Champs d'une demande

| Champ | Identifiant | Contenu | Qui l'écrit |
|---|---|---|---|
| Description | `description` | La demande initiale, telle que le développeur l'a écrite | Le développeur, jamais un agent |
| Spécification | `customfield_<id>` | La spécification, au format du skill `to-spec` | `to-spec`, puis `dev` qui coche les cases vérifiées |
| Plan technique | `customfield_<id>` | L'en-tête du plan, ce qui a été fait, la revue et les actions de mise en prod | `dev` et `journal` |
| QA | `customfield_<id>` | Les cas de vérification, au format du skill `qa` | `qa` |
| Pièces jointes | `attachment` | Les documents utiles à la demande | Le développeur ou un agent |

Le champ Plan technique contient ces sections, dans cet ordre :

1. `## Point de départ` : la source de la demande, le SHA complet de `HEAD` au premier
   lancement de `dev` et la description des changements antérieurs à la demande.
2. `## Décisions communes` : les décisions qui valent pour toutes les tâches.
3. `## Ce qui a été fait` : quelques phrases sur l'ensemble du travail, mises à jour à
   chaque tâche terminée.
4. `## Revue` : le résultat de `codereview` et des contrôles finaux.
5. `## Mise en prod` : une case à cocher par action qui attend le déploiement, avec la
   commande exacte en code inline.

Les tâches ne sont pas listées dans ce champ : ce sont les subtasks de la demande.

Les tests et les scripts de QA vont dans le dépôt. <Où ranger les autres supports de QA
(PDF, fichiers à importer) : dans le dépôt, à un chemin à préciser, ou en pièces jointes
de la demande.>

## Tâches

Chaque tâche est une subtask de la demande.

- Titre : `T<m> — <titre court>`, par exemple `T1 — Ajouter le bouton d'export`. `<m>`
  suit l'ordre des dépendances.
- Description : le changement prévu, les fichiers concernés, les éléments à réutiliser, la
  vérification, puis les vérifications exécutées et leurs résultats.
- Statut : `<statut Jira>` correspond à `ready-for-agent`, `<statut Jira>` à `in-progress`
  et `<statut Jira>` à `done`. Une tâche dont la vérification attend le développeur reste
  au statut qui correspond à `in-progress`.
- Dépendance : un lien de type `Blocks`. Avec `createJiraIssueLink`, `inwardIssue` est la
  tâche à terminer d'abord et `outwardIssue` la tâche bloquée. La tâche bloquée affiche
  alors « is blocked by ».
- Une tâche est disponible quand son statut correspond à `ready-for-agent` et que toutes
  les tâches qui la bloquent ont le statut qui correspond à `done`.

## Statuts d'une demande

| Statut Jira | Quand l'utiliser |
|---|---|
| `<statut Jira>` | Le développement n'a pas commencé, que la spécification existe ou non. |
| `<statut Jira>` | `dev` a commencé le plan ou une tâche. |
| `<statut Jira>` | Seul un contrôle du développeur bloque la suite. Un commentaire donne la commande ou le parcours, et le résultat attendu. |
| `<statut Jira>` | La demande est développée, relue et vérifiée. |

Change le statut avec `transitionJiraIssue`.

## Journal d'une demande

Le journal d'une demande est fait de commentaires Jira, qui portent leur date. Un
commentaire contient une seule entrée et commence par l'un de ces préfixes :

- `**Décision** — <choix> — <raison en quelques mots>`.
- `**Décision, remplace celle du <date>** — <choix> — <raison>`. Ne modifie pas l'ancien
  commentaire.
- `**À savoir** — <information>`. Une action à mener n'est pas un « À savoir ».

Les autres sections du journal par défaut ont leur place ailleurs :

- Le travail restant sur la demande devient une subtask.
- Une action qui attend le déploiement va dans la section `## Mise en prod` du champ Plan
  technique.
- Le résumé du travail va dans la section `## Ce qui a été fait` du même champ.

## Lire un ticket

1. Prends la clé passée en paramètre. À défaut, cherche une clé `<CLÉ>-<numéro>` dans le
   nom de la branche courante. Sinon, cherche avec les requêtes ci-dessous. Si plusieurs
   tickets restent possibles, demande à l'utilisateur lequel utiliser.
2. Lis la demande avec `getJiraIssue` et les identifiants des champs Spécification, Plan
   technique et QA dans `fields`. Le résultat donne aussi les subtasks, les liens et
   l'Epic parente.
3. Lis les commentaires avec `listJiraIssueComments`.
4. Lis la description de chaque subtask avec `getJiraIssue`. Ses liens donnent les
   dépendances.

Requêtes JQL utiles, à compléter avec le filtre des tickets du dépôt s'il y en a un :

- Demandes sans spécification :
  `project = <CLÉ> AND cf[<id de Spécification>] is EMPTY AND statusCategory != Done`
- Demandes commencées :
  `project = <CLÉ> AND status in (<statuts Jira d'une demande commencée>)`
- Tâches d'une demande : `parent = <CLÉ>-123 ORDER BY key`

## Créer un ticket

- Demande : `createJiraIssue` avec le type de la demande et `parent` pour l'Epic du sujet.
  Mets dans la description le texte de la demande tel que le développeur l'a donné, sans
  le reformuler.
- Tâche : `createJiraIssue` avec `issueType: "Subtask"` et `parent` égal à la clé de la
  demande.
- Epic : `createJiraIssue` avec `issueType: "Epic"`.

## Écrire dans un ticket

Une écriture remplace tout le contenu du champ. Relis le champ juste avant de l'écrire,
pour garder les modifications faites par le développeur entre-temps.

- Description, commentaires et description des subtasks : écris en Markdown. Les cases
  `- [ ]` et `- [x]` deviennent de vraies cases à cocher Jira.
- Champs personnalisés de type Paragraphe (Spécification, Plan technique, QA) : écris en
  ADF, le format JSON du texte riche de Jira, en passant le document dans `editJiraIssue`,
  `fields`. Dans ces champs, le serveur MCP Atlassian ne convertit pas les cases `- [ ]`
  en vraies cases dès que le champ contient aussi une autre liste : elles restent du texte
  brut. Pour lire ces champs, demande le format Markdown.

Exemple de document ADF, avec un titre, un paragraphe, du code inline, une liste simple,
une liste de cases et un bloc de code :

```json
{
  "type": "doc",
  "version": 1,
  "content": [
    {"type": "heading", "attrs": {"level": 2}, "content": [{"type": "text", "text": "Étape 1 — Saisie"}]},
    {"type": "paragraph", "content": [
      {"type": "text", "text": "Revue depuis "},
      {"type": "text", "text": "0a48587", "marks": [{"type": "code"}]}
    ]},
    {"type": "bulletList", "content": [
      {"type": "listItem", "content": [{"type": "paragraph", "content": [{"type": "text", "text": "Une exclusion"}]}]}
    ]},
    {"type": "taskList", "attrs": {"localId": "etape-1"}, "content": [
      {"type": "taskItem", "attrs": {"localId": "etape-1-1", "state": "TODO"}, "content": [{"type": "text", "text": "Case à faire"}]},
      {"type": "taskItem", "attrs": {"localId": "etape-1-2", "state": "DONE"}, "content": [{"type": "text", "text": "Case vérifiée"}]}
    ]},
    {"type": "codeBlock", "attrs": {"language": "bash"}, "content": [{"type": "text", "text": "make test"}]}
  ]
}
```

- Le contenu d'un `taskItem` est du texte directement, sans `paragraph`.
- Chaque `taskList` et chaque `taskItem` a un `localId` unique dans le document.
- Un lien s'écrit avec la marque `{"type": "link", "attrs": {"href": "https://…"}}`, et le
  gras avec la marque `{"type": "strong"}`.

## Limites du serveur MCP Atlassian

- Il ne sait pas supprimer un ticket. Pour un ticket créé par erreur, demande au
  développeur de le supprimer.
- Il ne sait créer ni un champ personnalisé ni un composant. Si un champ manque, demande
  au développeur de le créer dans l'administration du projet Jira.
- Un projet team-managed n'a pas de composants : utilise les étiquettes pour classer les
  tickets.
