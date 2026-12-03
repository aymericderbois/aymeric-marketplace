---
name: commit
description: >-
  Prépare un plan de commits Git ou crée les commits demandés, un par intention, avec des messages Conventional Commits
  en français.
disable-model-invocation: true
argument-hint: "[intention, périmètre, délégation éventuelle]"
---

# Créer un commit par intention

Adapte tes actions à la demande de l’utilisateur.

- **Message ou plan uniquement.** Examine les changements, présente ta proposition et termine.
- **Demande de commit.** Fais valider le plan avant le premier `git add` ou `git commit`, même si les fichiers sont déjà
  indexés.
- **Délégation explicite pour la mission en cours.** Si l’utilisateur t’autorise à committer seul, crée les commits
  locaux de la mission une fois ses vérifications réussies. Un push exige une demande distincte.

## Examiner le dépôt

Lis les consignes de contribution. Si le dépôt a un historique, consulte les messages récents avec
`git log --oneline -20` pour retrouver les noms de modules utilisés dans les commits.

1. Lance `git status` pour repérer les changements indexés, les changements non indexés et les fichiers non suivis. En
   cas de fusion, de rebase ou de conflit en cours, signale la situation et demande comment poursuivre avant de toucher
   à l’index.
2. Retiens les chemins concernés par la demande. Si un fichier semble contenir des secrets, écarte-le et signale
   uniquement son chemin. Si aucun changement ne reste à traiter, indique-le et termine.
3. Pour ces chemins, lis ce qui est déjà indexé avec `git diff --cached -- <chemins>` et ce qui reste à indexer avec
   `git diff -- <chemins>`. Lis séparément les nouveaux fichiers non suivis pertinents, que ces commandes n’affichent
   pas.

## Découper les commits

Prévois un commit par intention. Inclus les tests, la documentation et les fichiers générés qui accompagnent le
changement.

Si deux intentions partagent un fichier, vérifie d’abord si l’index les sépare déjà. Si une sélection manuelle reste
nécessaire, propose un commit commun uniquement si les deux changements entrent dans la demande. Pour les garder
séparés, demande à l’utilisateur de sélectionner les passages du premier commit.

## Rédiger les messages

- Écris la première ligne au format `type(périmètre): sujet` ou `type: sujet`. Limite la ligne entière à 72 caractères.
  Nomme le module entre parenthèses si cela précise le changement.
- Choisis parmi `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `style`, `build`, `ci`, `chore` et `revert`. Rédige
  le sujet en français, à l’impératif, en minuscules et sans point final.
- Par défaut, le message tient en une ligne. Ajoute un corps seulement s’il répond à une question du lecteur sur la
  raison d’un choix, une contrainte ou un compromis, et si ni le diff, ni le ticket, ni la merge request ne répondent
  déjà à cette question. N’écris pas de corps pour résumer les changements que le diff montre : par exemple,
  « Ajoute ruff et configure les hooks pre-commit » sous le titre `chore(ruff): remplace black et isort par ruff`.
- Omets les lignes d’attribution.

## Présenter le plan

Pour chaque commit proposé, donne le message, une ligne `Corps :` et les chemins concernés. La ligne `Corps :` indique
`aucun`, ou la question du lecteur à laquelle le corps répond, puis la raison pour laquelle ni le diff, ni le ticket, ni
la merge request ne répondent à cette question. Sépare les groupes par une ligne `-------`.

```text
feat(export): ajoute le téléchargement des factures

Corps : aucun

- src/export.py
- tests/test_export.py

-------

fix(auth): limite les jetons de session à 24 h

Le fournisseur d’identité refuse les jetons plus anciens depuis sa
version 3.2.

Corps : pourquoi 24 h ? La contrainte vient du fournisseur, absente du
diff et du ticket.

- src/auth/tokens.py
```

Si le plan demande une validation, place les fichiers non suivis ambigus sous « Questions avant de committer », avant le
plan. Demande à quoi ils servent. Garde-les hors des commits tant que l’utilisateur ne les a pas inclus. Demande « OK
pour committer dans cet ordre ? » et attends sa réponse. Si le contenu, le périmètre ou le découpage change, fais
valider le plan complet révisé.

En mission déléguée, passe directement à la création des commits. Laisse les fichiers non suivis ambigus de côté et
signale-les au bilan. Si un changement indispensable dépasse la délégation, demande une décision.

## Enregistrer les commits

Pour chaque groupe validé ou couvert par la délégation, suis ces étapes dans l’ordre.

1. Vérifie l’index. S’il contient un changement étranger au groupe, arrête-toi et demande comment le traiter. Si les
   passages déjà indexés d’un fichier correspondent au groupe, conserve cette sélection. Un nouvel ajout du fichier
   inclurait aussi ses modifications locales.
2. Indexe les fichiers entiers nécessaires avec `git add -- <chemins>`. Utilise des chemins explicites. Compare
   `git diff --cached --stat` et `git diff --cached` au groupe prévu. Poursuis seulement si le contenu correspond.
3. Exécute `git commit -m "type(périmètre): sujet"` sans argument de chemin. Ajoute un second `-m` pour le corps
   éventuel. Laisse les hooks s’exécuter.
4. En cas d’échec, vérifie si Git a créé le commit. Si un hook a bloqué sa création, traite la cause dans le périmètre
   autorisé, vérifie à nouveau l’index et réessaie. Si le commit existe déjà, propose la correction dans un nouveau
   commit.

Après le dernier groupe, compare `git status --short` à l’état initial. Présente les identifiants et les sujets avec
`git log --oneline -n <nombre-de-commits-créés>`, puis indique les changements restants.
