---
name: explain-changes
description: >-
  Explique les changements d’une session fichier par fichier, avec des extraits du diff, quand l’utilisateur demande
  ce qui a changé ou pourquoi.
---

# Expliquer les changements de la session

Pars du résultat visible pour l’utilisateur. Utilise le diff indexé, le diff du répertoire de travail et le contenu
des nouveaux fichiers pour retrouver les passages concernés. Si la session a créé des commits, examine-les aussi.
Compare avec l’état de départ ou les actions de la session pour distinguer le travail antérieur. Signale les passages
dont l’origine reste incertaine.

Pour chaque fichier concerné, indique le chemin et montre l’extrait du diff qui permet de comprendre la modification.
Décris son effet sur le comportement, les données ou le lecteur. Explique la raison d’un choix si elle est connue et
que le diff ne la rend pas évidente. Relie un test à la modification qu’il vérifie.
