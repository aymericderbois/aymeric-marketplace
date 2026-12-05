---
name: journal
description: Tient le journal de bord d'un ticket au fil de l'eau, là où le fichier de suivi des tickets le place (par défaut .task/<ticket>.journal.md). À utiliser pendant tout travail sur un ticket dès qu'une décision technique se prend, qu'une décision en remplace une autre, qu'un point à savoir apparaît (migration longue, commande à exécuter, comportement à connaître), et à chaque tâche terminée pour tenir le résumé à jour. Aussi invocable via /journal pour créer le journal ou y consigner une entrée.
argument-hint: "[optionnel : décision ou point à consigner]"
---

## Rôle

Tenir, par ticket, un **journal de bord** que le développeur relit d'un coup avant la MR
ou la QA, et qu'un agent qui reprend le ticket lit pour se remettre dans le contexte. Cinq
contenus : ce qui a été fait, les décisions prises, le reste à faire de la tâche, les
actions de mise en prod, les points à savoir.

Le journal capte ce qui s'évapore : le **pourquoi** des choix, les revirements, et les
actions à ne pas oublier (migration à lancer, commande à rejouer). Le git log porte le
quoi, le journal porte le reste.

**En reprise d'un ticket, lire le journal en premier** — c'est sa raison d'être.

Ce skill ne se relance pas tout seul au fil du travail. Pour l'écriture continue, le
projet ajoute une règle dans son `CLAUDE.md` (ex. « après chaque décision technique ou
tâche terminée, invoque le skill `journal` »).

## Contexte

Lis la branche avec `git branch --show-current` et prends l'argument donné à l'appel du
skill. Obtiens l'horodatage avec `date '+%F %H:%M'` au moment d'écrire une décision.

Lis aussi le fichier de suivi des tickets que désigne la section « Documentation pour les
agents » de `AGENTS.md` ou `CLAUDE.md`. S'il décrit où et comment tenir le journal d'une
demande, par exemple avec des commentaires dans le ticket, suis cette description : pour
ce qu'elle précise, elle remplace l'emplacement, le gabarit et le format des entrées
décrits ci-dessous. Pour le reste, et quand ce fichier ne dit rien du journal, applique
les règles de ce skill.

## Le fichier par défaut

- Emplacement : `.task/<ticket>.journal.md`. `.task/` est un dossier à la racine du
  projet, réservé aux fichiers de travail par ticket. Il peut aussi contenir une trame du
  ticket écrite par le développeur (`.task/<ticket>.md`) ; le journal se met à côté. Créer
  `.task/` s'il manque.
- Si `.task/` est destiné à rester local et qu'il n'est pas ignoré, signale-le au
  développeur avant de modifier le `.gitignore` du projet.
- `<ticket>` : premier identifiant dans le nom de la branche courante, au format de clé
  que donne le fichier de suivi des tickets, par exemple `PROJ-<numéro>`. Sans format
  donné, prendre le premier identifiant au motif `LETTRES-CHIFFRES` (ex. `ABC-123`). Sans
  identifiant, prendre le nom de la branche avec les `/` remplacés par `-`.
- Créé à la première entrée si absent, à partir du gabarit ci-dessous — sections vides,
  sans puce d'exemple.
- Un seul rédacteur côté agents : **l'agent principal**. Les sous-agents n'écrivent pas
  dedans ; l'agent principal consigne leurs conclusions utiles au moment où il reçoit leur
  rapport. Le développeur, lui, écrit ce qu'il veut.

### Gabarit

```markdown
# <ticket> — Journal de bord

## Ce qui a été fait

## Décisions

## Reste à faire

## Mise en prod

## À savoir
```

## Quand écrire

**Au fil de l'eau.** Chaque entrée s'écrit au moment où l'information apparaît, jamais en
une passe de rattrapage en fin de session.

| Moment | Section | Action |
|---|---|---|
| Une décision technique se prend | Décisions | Ajouter une puce horodatée **en fin de liste** (ordre chronologique) |
| Une décision en remplace une autre | Décisions | Ajouter la nouvelle puce en fin de liste, **barrer** l'ancienne (`~~…~~`) avec le renvoi « remplacée : voir plus bas » |
| Un point à savoir apparaît | À savoir | Ajouter la puce immédiatement |
| Il reste du travail sur la tâche (développement, tests, QA, commit) | Reste à faire | Ajouter la case à cocher immédiatement |
| Une action attend la mise en prod (migration longue, commande à rejouer, flag à activer) | Mise en prod | Ajouter la case à cocher immédiatement |
| Une tâche se termine | Ce qui a été fait | Mettre à jour le résumé, tâche par tâche |
| L'agent exécute une action cochée dans Reste à faire ou Mise en prod | La section concernée | Cocher la case ; sinon elle reste au développeur |

Une **tâche** est une unité de travail livrée : une tâche du plan technique de la demande
si un plan existe, sinon un lot de changements de la taille d'un commit.

Si un argument est fourni, consigne-le dans la section correspondant à son contenu. Sinon,
relis le journal et ajoute les éléments nouveaux ou actualise les entrées dont l'état a
changé.

## Format des entrées

### Décisions

Une puce par décision : `- <date heure> — <choix> — <pourquoi en quelques mots>`. Quelques
mots, pas un paragraphe.

```markdown
- 2026-09-11 14:32 — Champ city sur Provider plutôt qu'une table Address — une seule adresse par tiers
- ~~2026-09-11 15:03 — Parsing des adresses en Python pur~~ (remplacée : voir plus bas)
- 2026-09-11 15:47 — Parsing des adresses via libpostal — les regex maison cassaient sur les adresses étrangères
```

### Reste à faire

Le travail restant **sur la tâche** (développement, tests, QA, commit). Une case à cocher
par action :
`- [ ] QA du formulaire tiers — modale de création depuis une facture étrangère`

### Mise en prod

Les actions qui attendent le **déploiement**, une fois la tâche terminée. Une case à
cocher par action, commande exacte en inline code, prête à copier :
`- [ ] Lancer la migration 0042 — ~5 min sur la prod, table providers`

### À savoir

Informatif uniquement, puce simple — une action à mener va dans Reste à faire ou Mise en
prod : `- L'export garde l'ancien format tant que le feature flag est off`

### Ce qui a été fait

Quelques phrases, comme un développeur l'expliquerait à un collègue — le **quoi d'ensemble
et le comment**, là où le git log ne donne que des messages de commit isolés. Un diagramme
Mermaid **seulement si un schéma aide vraiment** (flux entre composants, enchaînement
d'états) — pas de diagramme qui paraphrase deux phrases.

## Garde-fous

- Écrire court : mots courts, voix active, pas de figure de style. Le lecteur est un
  développeur pressé.
- Une décision sans pourquoi n'apporte rien — le pourquoi est la charge utile de l'entrée.
- Ne pas réécrire l'historique : une décision annulée se barre, elle ne se supprime pas.
- Le journal ne remplace ni la trame du ticket ni un fichier de plan — il les complète.
