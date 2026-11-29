---
name: ci-check
description: >-
  Diagnostique le dernier pipeline GitLab de la branche courante (jobs en échec, échecs autorisés,
  tentatives relancées, pipelines enfants) et produit un rapport avec preuves et pistes de correction,
  sans modifier le dépôt. À utiliser quand l'utilisateur demande pourquoi la CI ou un pipeline échoue,
  ou l'état de la CI de sa branche.
allowed-tools: >-
  Bash(glab mr list:*) Bash(glab ci list:*) Bash(glab ci get:*) Bash(glab ci trace:*)
  Bash(glab api --method GET:*) Bash(git rev-parse:*) Bash(git status:*) Bash(git diff:*)
  Bash(git show:*) Bash(git grep:*) Read
---

# Diagnostiquer la CI GitLab

Pendant ce diagnostic, ne modifier aucun fichier, ne relancer aucun job et ne déclencher aucun pipeline.
Produire uniquement un rapport : la spécification et le développement seront demandés séparément.

## Choisir le pipeline, puis analyser les résultats

1. Identifier la branche courante, puis chercher une merge request ouverte depuis cette branche avec
   `glab mr list --source-branch <branche> --output json`.
   - Si une merge request existe, sélectionner son pipeline avec
     `glab ci get --merge-request <iid> --with-job-details --output json`. Le pipeline d'une merge
     request peut avoir pour ref `refs/merge-requests/<iid>/…` au lieu du nom de la branche, et ne pas
     apparaître avec `glab ci list --ref <branche>`.
   - Sinon, sélectionner le dernier pipeline de la branche avec
     `glab ci list --ref <branche> --per-page 1 --output json`, puis récupérer ses détails avec
     `glab ci get --pipeline-id <id> --with-job-details --output json`.

   Si aucun pipeline n'existe ou si l'accès échoue, le signaler et arrêter.

2. Conserver le projet, l'identifiant et le SHA du pipeline pour analyser toujours le même pipeline.
   Comparer ce SHA à celui de `git rev-parse HEAD` et signaler un écart dans le rapport, par exemple
   des commits locaux pas encore poussés.

3. Recenser tous les jobs et leurs anciennes tentatives avec
   `glab api --method GET --paginate "projects/:id/pipelines/<id>/jobs?include_retried=true"`.
   Recenser aussi les jobs déclencheurs, que GitLab fournit par un endpoint séparé :
   `glab api --method GET --paginate "projects/:id/pipelines/<id>/trigger_jobs"`. Sur une instance
   qui ne connaît pas `trigger_jobs`, utiliser l'ancienne route `bridges`. Répéter cette étape pour
   chaque pipeline enfant. Pour un pipeline d’un autre projet, utilise `downstream_pipeline.project_id`
   pour cibler le projet et `downstream_pipeline.id` pour cibler le pipeline. Garde ce projet pour la lecture
   des jobs, de leurs traces et des rapports.

4. Examiner le statut des jobs et le résumé des rapports de tests, même si le pipeline est réussi, avec
   `glab api --method GET "projects/:id/pipelines/<id>/test_report_summary"`. Chaque suite y indique
   ses tests en échec (`failed_count`, `error_count`) et les jobs qui l'ont produite (`build_ids`).
   Inclure les échecs autorisés par `allow_failure` et les tentatives échouées avant une réussite,
   en distinguant leur impact sur le résultat actuel.

5. Lire les traces complètes des jobs en échec avec `glab ci trace <job-id>`, ainsi que celles des
   jobs dont le résultat paraît contradictoire, par exemple un job réussi alors que le résumé des
   tests lui attribue des tests en échec. Ne pas lire la trace d'un job en cours : `glab ci trace`
   suit le journal en temps réel tant que le job s'exécute.
   Pour un job d’un autre projet, utilise `glab api --method GET "projects/<projet>/jobs/<job>/trace"`.
   Consulter le code concerné au SHA analysé, avec `git show <sha>:<fichier>` ou
   `git grep <motif> <sha>`, pour étayer le diagnostic.
   Distinguer la cause initiale des erreurs en cascade, les faits des hypothèses.

6. Regrouper les échecs ayant une même cause et attribuer un identifiant à chaque problème.
   Une réussite après relance ne suffit pas à conclure qu'un test est instable.
   Proposer une piste de correction et préciser les vérifications encore nécessaires.

Signaler les éléments inaccessibles ou tronqués et toute autre limite de couverture.
Pour un pipeline en cours, produire le rapport à partir des jobs terminés et indiquer que le diagnostic est
provisoire. Les jobs manuels, ignorés ou annulés ne constituent pas à eux seuls des échecs.

## Rapport

Utiliser le format suivant et répéter le bloc P1 pour chaque problème distinct :

```markdown
## Pipeline #<id> — <statut> · branche `<branche>`

<URL> · Projet : <projet> · Commit : <SHA>
Commit local : <identique au pipeline, ou écart constaté>
Couverture : <jobs, anciennes tentatives, pipelines enfants et rapports examinés ; limites éventuelles>
Résultats actuels : <résumé par statut, en distinguant les échecs autorisés>

### P1 — <titre du problème>

- Jobs concernés : <noms et liens>
- Observation : <erreur ou anomalie, avec une preuve courte>
- Diagnostic : <cause confirmée ou hypothèse justifiée>
- Impact : <échec bloquant, autorisé ou tentative ensuite réussie>
- Piste de correction : <action suggérée, fichiers et lignes si identifiés>
- À vérifier : <information manquante ; omettre ce champ s'il est vide>

### Synthèse

<Une ou deux phrases sur les problèmes distincts, leur impact et les incertitudes.>
```

Créer un bloc de problème uniquement pour une anomalie observée dans une trace ou un rapport.
Si aucune anomalie n'est détectée et que la couverture est complète, répondre brièvement avec
le lien du pipeline, son statut et la portée des vérifications.
