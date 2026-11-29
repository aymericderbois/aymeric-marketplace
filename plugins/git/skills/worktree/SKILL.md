---
name: worktree
description: >-
  Prépare puis crée une branche et un répertoire de travail Git pour un ticket ou une tâche, après validation
  du nom de branche, du chemin et du point de départ.
disable-model-invocation: true
---

# Créer un worktree pour une tâche

1. Identifie la tâche à partir de la demande ou du ticket. Pour un ticket, utilise le suivi configuré dans le dépôt
   pour en lire le titre et le type. Si tu ne peux pas le lire, demande les informations qui manquent pour nommer
   la branche.
2. Déduis le nom de branche et le chemin des conventions du projet, des branches récentes et des répertoires
   indiqués par `git worktree list --porcelain`. Si le projet inclut la clé du ticket, garde-la. Choisis un nom
   court qui décrit la tâche.
3. Utilise la branche de départ demandée ou prévue par le projet. Si plusieurs bases sont plausibles, fais préciser
   laquelle utiliser. Vérifie que la nouvelle branche est disponible et que le chemin est libre.
4. Présente le nom de branche, le chemin absolu et la référence de départ. Attends leur validation avant tout
   téléchargement ou toute création.
5. Pour une base distante, récupère la branche du dépôt distant et crée le worktree depuis le commit récupéré.
   Exécute les commandes séparément et arrête-toi si la récupération échoue.

   ```sh
   git fetch <distant> <branche-de-base>
   git worktree add --no-track -b <nouvelle-branche> <chemin> FETCH_HEAD
   ```

   Pour une base locale, passe directement la référence validée à `git worktree add` à la place de `FETCH_HEAD`.
   L’option `--no-track` évite d’associer la nouvelle branche à la branche de départ pour ses échanges futurs.

6. Vérifie le chemin, la branche et le commit avec `git worktree list --porcelain`. Donne le chemin absolu obtenu.
