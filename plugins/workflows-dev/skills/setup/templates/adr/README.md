# Décisions d'architecture

Ce dossier contient les décisions d'architecture du projet (ADR), une par fichier. Les fichiers sont numérotés dans
l'ordre de création : `0001-<sujet>.md`, `0002-<sujet>.md`, etc. Une nouvelle ADR prend le plus grand numéro du
dossier plus un.

## Quand écrire une ADR

Une décision mérite une ADR lorsqu'elle remplit ces trois conditions :

1. Elle est difficile à annuler : revenir dessus plus tard coûterait cher.
2. Elle surprendrait sans explication : un lecteur du code se demanderait pourquoi ce choix a été fait.
3. Elle résulte d'un vrai compromis : d'autres solutions étaient possibles, et le choix retenu a des raisons précises.

Exemples de décisions qui méritent une ADR : le choix de la base de données, la communication par événements entre
deux modules, l'abandon de l'ORM dans une partie du code, l'exclusion d'un hébergeur pour une raison de conformité.
Une décision facile à annuler, évidente ou sans autre solution possible n'a pas besoin d'ADR.

## Format

```markdown
# <Titre court de la décision>

<Une à trois phrases : le contexte, la décision et sa raison.>
```

Une ADR peut se limiter à ce paragraphe. Lorsque la décision est rediscutée, ajouter une ligne `Statut :` avec
`proposée`, `acceptée`, `abandonnée` ou `remplacée par l'ADR 0007`. Ajouter une section `## Options écartées` ou
`## Conséquences` seulement si elle apporte une information que le lecteur ne trouverait pas ailleurs.
