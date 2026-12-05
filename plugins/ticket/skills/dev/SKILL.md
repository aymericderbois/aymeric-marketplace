---
name: dev
description: Développe une demande spécifiée en un lancement. Explore les usages, écrit ou reprend le plan technique, développe les tâches, exécute les vérifications et fait relire les changements.
---

# Développer une demande

Lance `/dev [spécification]` dans Claude Code ou `$dev [spécification]` dans Codex.

## Préparer la demande

### Choisir la demande

Lis les consignes du dépôt, les conventions et la spécification. Une description dans la
conversation suffit ; pour une référence, suis les conventions du projet. Si plusieurs
demandes conviennent, demande laquelle développer. Annonce la demande retenue.

### Reprendre l'existant

Lis le plan, ou à défaut les anciennes fiches de la demande. Compare l'avancement au code
et aux tests pour reprendre là où le travail s'est arrêté. Une demande déjà vérifiée et
relue peut être déclarée terminée.

### Relever l'état initial

Avant toute modification, relève :

- `HEAD` et le statut Git ;
- les diffs indexés et non indexés, et les fichiers non suivis ;
- les changements antérieurs, y compris dans les fichiers de la demande.

Au besoin, garde une copie locale de référence jusqu'à la fin de la revue. Préserve le
travail en cours.

### Explorer

Examine la demande, les appels, les données, les tests et les usages actuels. Cherche dès
maintenant les conséquences des tâches suivantes, par exemple un usage local qui dépend
d'une valeur par défaut. Écris le plan dès cette étape.

### Régler les choix ouverts

Applique les règles du dépôt et les décisions acquises. S'il reste des choix qui changent
le résultat, présente-les ensemble avant de développer, chacun avec l'usage actuel, les
options, leurs effets et ta recommandation. Inscris les décisions dans le plan. Si tout
est clair, commence directement.

## Tenir un plan technique par demande

### Emplacement

Suis l'emplacement que donne le fichier de suivi des tickets, même hors du dépôt, par
exemple un champ de ticket. Écris alors les tâches, statuts et dépendances comme il
l'indique.

Si ce fichier ne précise rien, utilise `plan.md` dans le dossier de la demande, même si
la convention décrit encore les anciennes fiches `tache-<m>*.md`. Pour une demande hors
du suivi, choisis un chemin propre, par exemple `.task/<nom-court>/plan.md`. Annonce
l'emplacement retenu.

Laisse les anciennes fiches en place. Au premier passage, reprends leurs informations
utiles dans le plan. Ensuite, le plan fait foi pour l'avancement.

### En-tête

En tête du plan, indique :

- la source de la demande ;
- les décisions communes ;
- le point de départ de la revue.

Le point de départ est le SHA complet de `HEAD` au premier lancement, avec la description
des changements antérieurs. `codereview` en a besoin pour séparer le travail de la
demande des modifications qui l'ont précédée. Pour d'anciennes fiches, prends le commit
de départ le plus ancien qui couvre la demande et décris les changements qui lui sont
étrangers. Si des passages d'un même fichier doivent être distingués, note où retrouver
la copie locale.

En reprise, garde ces informations et compare les changements au relevé du premier
lancement.

### Tâches

Une tâche correspond à un résultat vérifiable. Liste les tâches dans l'ordre des
dépendances, avec leur statut et leurs dépendances. Suis les champs et statuts du projet.
Par défaut, renseigne `**Statut**` (`ready-for-agent`, `in-progress` ou `done`) et
`**Bloqué par**` (numéros des tâches ou « Aucune »). Une tâche dont la vérification
attend reste `in-progress`.

Chaque tâche indique :

- le changement concret et les fichiers concernés ;
- les éléments à réutiliser, si utile ;
- la vérification : test, commande ou parcours ;
- les décisions et résultats utiles à la reprise.

Dans un plan en fichier, écris jusqu'à trois tâches dans le plan. Au-delà, donne à
chacune sa fiche `<mm>-<titre-court>.md` à côté du plan, reliée depuis la liste.

Les critères d'acceptation restent dans la spécification. Pour une demande donnée dans la
conversation, réfère-toi à son texte et rapporte les résultats dans la conversation.

## Développer et vérifier

Enchaîne les tâches disponibles dans le même lancement, sans attendre de validation ni de
commit entre deux tâches. Par défaut, le développeur garde la main sur les opérations Git.

Avance un comportement à la fois. Quand c'est possible, écris un test sur une interface
publique, constate l'échec, puis fais-le passer. Tire la valeur attendue de la demande ou
d'un calcul indépendant. Exécute les contrôles du projet adaptés aux fichiers modifiés.
Pour un texte d'instructions, fais suivre le parcours prévu et compare le résultat aux
critères.

Note dans la tâche les vérifications exécutées et leurs résultats, et coche dans la
spécification chaque critère vérifié. Si un contrôle demande le développeur, note la
commande ou le parcours et le résultat attendu, laisse le critère ouvert et passe aux
tâches indépendantes.

Si une découverte exige une nouvelle décision qui change le résultat, expose le choix et
ses conséquences avant de poursuivre le travail qui en dépend. À la reprise, intègre la
réponse ou le résultat du contrôle manuel, puis poursuis.

## Faire relire la demande

Lance `codereview` sur les changements de toute la demande, avec son point de départ et
sa spécification (ou son texte). Transmets le périmètre, les nouveaux fichiers et les
changements antérieurs, pour que les relecteurs attribuent chaque modification.

Corrige les écarts avec la spécification ou une règle applicable, et relance les
contrôles concernés. Applique les décisions déjà prises aux avis de revue. Si un avis
demande un nouvel arbitrage, explique son effet au développeur avant de corriger.

Relis le diff final et mets à jour le plan avec le résultat de la revue et des contrôles.

## Committer si c'est délégué

Si l'utilisateur te délègue les commits locaux, suis le skill de la session qui crée des
commits, ou à défaut les conventions du dépôt. Un push exige une demande distincte.

## Rendre compte

Rends compte une fois pour toute la demande. Commence par les vérifications qui restent
au développeur, avec leur raison, leur parcours et le résultat attendu. Donne ensuite les
changements, les tests et leurs résultats, les corrections de revue, les échecs
préexistants et les travaux bloqués.
