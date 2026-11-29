---
name: status
description: >-
  Explique en lecture seule ce qui a changé dans un dépôt Git, ce que contiendrait le prochain commit et quels
  changements restent hors de l’index.
---

# Expliquer l’état du dépôt

Lis `git status --short --branch`. Pour un état général, indique la branche courante. Si `HEAD` est détachée,
précise qu’aucune branche n’est active. Si Git indique une avance ou un retard, nomme la branche amont et donne
le nombre de commits d’écart d’après les références locales.

Pour répondre à « que contiendrait le prochain commit ? », commence par les changements indexés. Sur une ligne
sans conflit, chaque colonne correspond à une comparaison.

- La première indique les changements indexés. Consulte `git diff --cached -- <chemin>` pour en voir le détail.
- La seconde indique les changements non indexés. Consulte `git diff -- <chemin>` pour en voir le détail.

Avec `MM facture.py`, Git signale à la fois des modifications indexées et non indexées.
Un commit ordinaire enregistrerait la version indexée. Les modifications supplémentaires resteraient dans le
répertoire de travail.

Signale les chemins marqués `??` comme non suivis et les conflits comme restant à résoudre. Si tu résumes un diff,
omets les valeurs sensibles. Si le dépôt est propre, indique-le en une phrase.
