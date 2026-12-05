---
name: dev
description: Développe une demande spécifiée en un lancement. Explore les usages, écrit ou reprend le plan technique, développe les tâches, exécute les vérifications et fait relire les changements.
---

# Développer une demande

Lance `/dev [spécification]` dans Claude Code ou `$dev [spécification]` dans Codex.

## Préparer la demande

1. Lis les consignes du dépôt, les conventions et la spécification indiquée. Une
   description dans la conversation suffit. Pour une référence, suis les conventions du
   projet. Si plusieurs demandes conviennent encore, demande laquelle développer. Annonce
   la demande retenue.
2. Lis le plan existant. À défaut, retrouve les anciennes fiches de la demande, leurs
   décisions, dépendances, vérifications en attente et commits de départ. Compare
   l’avancement au code et aux tests pour reprendre là où le travail s’est arrêté. Une
   demande déjà vérifiée et relue peut être déclarée terminée.
3. Avant toute modification, relève `HEAD`, le statut Git, les diffs indexés et non
   indexés et les fichiers non suivis. Repère les changements antérieurs, y compris les
   passages déjà modifiés dans les fichiers de la demande. Conserve au besoin une copie
   locale de référence jusqu’à la fin de la revue. Préserve le travail en cours.
4. Examine toute la demande, les appels, les données, les tests et les usages actuels.
   Cherche dès maintenant les conséquences prévisibles des tâches ultérieures, par exemple
   un usage local qui dépend d’une valeur par défaut. Rends le plan ci-dessous consultable
   dès cette exploration et indique les choix ouverts dans les tâches concernées. Applique
   les règles du dépôt et les décisions acquises. Groupe avant le développement les choix
   encore ouverts qui changent le résultat. Pour chacun, explique l’usage actuel, les
   options, leurs effets et ta recommandation. Inscris les décisions dans le plan et
   commence le développement dès que ces choix sont réglés, ou directement si tout est
   clair.

## Tenir un plan technique par demande

Écris ou actualise un plan consultable. Suis l’emplacement que donne le fichier de suivi
des tickets, même quand ce n’est pas un fichier du dépôt, par exemple un champ du ticket.
Écris alors les tâches, leurs statuts et leurs dépendances comme ce fichier l’indique, par
exemple des sous-tickets reliés par des liens de dépendance. Si ce fichier ne précise
rien, utilise `plan.md` dans le dossier de la demande, y compris si la convention décrit
encore les anciennes fiches `tache-<m>*.md`. Pour une demande hors de ce suivi, choisis un
chemin propre à la demande, par exemple `.task/<nom-court>/plan.md`. Annonce le chemin ou
l’emplacement. Conserve les anciennes fiches en place. Au premier passage, reprends leurs
informations utiles dans le plan. En reprise, le plan fait foi pour l’avancement.

En tête du plan, indique la source de la demande, les décisions communes et le point de
départ de la revue. Inscris le SHA complet de `HEAD` pour une nouvelle demande. Conserve
ce point et la description des modifications antérieures en reprise. Note où retrouver la
copie locale si des passages d’un même fichier doivent être distingués. En reprise,
compare les changements au relevé du premier lancement. Pour d’anciennes fiches, prends le
commit de départ le plus ancien couvrant les travaux de la demande et identifie les
changements qui lui sont étrangers.

Liste les tâches dans le plan, ou là où le fichier de suivi les place, dans l’ordre des
dépendances, avec leur statut et leurs dépendances. Suis les champs et statuts du projet.
Par défaut, renseigne `**Statut**` (`ready-for-agent`, `in-progress` ou `done`) et
`**Bloqué par**` (numéros des tâches ou « Aucune »). Pour un plan dans un fichier du
dépôt, jusqu’à trois tâches, écris la section de chaque tâche dans le plan. Au-delà, pour
garder le plan court, écris chaque tâche dans sa fiche `<mm>-<titre-court>.md` à côté du
plan, par exemple `01-ajouter-le-bouton-d-export.md`, et relie-la depuis la liste. Une
tâche correspond à un résultat vérifiable. Sa section ou sa fiche indique le changement
concret, les fichiers concernés, les éléments existants à réutiliser si utile, le test, la
commande ou le parcours de vérification, et les décisions et résultats utiles à la
reprise. Une tâche dont la vérification reste en attente garde le statut `in-progress`.
Les critères d’acceptation et leurs cases figurent uniquement dans la spécification. Pour
une demande donnée dans la conversation, réfère-toi à son texte et rapporte les résultats
dans la conversation.

## Développer et vérifier

- Enchaîne les tâches disponibles dans le même lancement. Le plan est consultable dès la
  préparation. Sa rédaction et le passage à la tâche suivante ne demandent aucune
  validation ni aucun commit.
- Avance un comportement à la fois. Quand il s’y prête, écris un test sur une interface
  publique, constate l’échec attendu, puis fais-le passer. Tire la valeur attendue de la
  demande ou d’un exemple calculé indépendamment. Exécute les contrôles du projet adaptés
  aux fichiers modifiés. Pour un texte d’instructions, fais suivre le parcours prévu et
  compare le résultat aux critères.
- Note dans la section ou la fiche de la tâche les vérifications exécutées et leurs
  résultats. Coche dans la spécification chaque critère effectivement vérifié. Si un
  contrôle nécessite le développeur, consigne la commande ou le parcours et le résultat
  attendu. Laisse le critère ouvert et poursuis les tâches indépendantes.
- Si une découverte exige une décision nouvelle qui change le résultat, expose le choix et
  ses conséquences avant de poursuivre le travail qui en dépend. À la reprise, intègre la
  réponse ou le résultat du contrôle manuel et poursuis les travaux restants. Par défaut,
  le développeur garde la main sur les opérations Git.

## Faire relire la demande et rendre compte

Après les travaux réalisables, lance `codereview` sur les changements de toute la demande,
avec son point de départ et sa spécification (ou son texte si elle vient de la
conversation). Transmets le périmètre, les fichiers nouveaux et les changements antérieurs
relevés au démarrage pour que les relecteurs puissent attribuer les modifications, y
compris dans un fichier partagé avec un autre travail.

Corrige les écarts établis avec la spécification ou une règle applicable et relance les
contrôles concernés. Applique les décisions déjà prises aux avis de revue. Si un retour
révèle une conséquence nouvelle exigeant un arbitrage, explique au développeur l’effet du
choix avant d’engager la correction qui en dépend.

Relis le diff final et mets à jour le plan avec le résultat de la revue et des contrôles.

Si l’utilisateur te délègue explicitement les commits locaux de la mission, cherche parmi
les skills utilisables dans la session celui dont la description couvre la création de
commits. Suis ses consignes pour les changements vérifiés et relus de la mission. À
défaut, applique les conventions de commit du dépôt. Un push exige une demande distincte.

Rends compte une fois pour la demande entière. Commence par les vérifications restant au
développeur avec leur raison, leur parcours et le résultat attendu. Indique les
changements réalisés, les tests et leurs résultats, les corrections de revue, les échecs
préexistants constatés et les travaux encore bloqués.
