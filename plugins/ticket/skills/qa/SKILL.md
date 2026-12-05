---
name: qa
description: Prépare la QA d'un travail réalisé, avec les parcours à vérifier, les tests, les documents et les données utiles. À utiliser pour définir la QA d'une tâche ou compléter ses vérifications, même sans plan préalable.
argument-hint: "[tâche réalisée et QA souhaitée]"
---

# Préparer la QA

Préparer les cas et les supports de vérification pour le travail décrit par l'utilisateur.
Lire le changement, le ticket, le plan et la QA existante s'ils sont disponibles. Demander
seulement ce qui manque pour savoir quel résultat vérifier.

Lire le fichier de suivi des tickets que désigne la section « Documentation pour les
agents » de `AGENTS.md` ou `CLAUDE.md`. Écrire la QA à l'emplacement qu'il donne pour la
QA, par exemple un champ du ticket, en suivant ses consignes d'écriture. Sans précision,
utiliser `.task/<KEY>/qa.md`, commun aux demandes du ticket, où `<KEY>` est son numéro ou
son nom validé. Réutiliser l'emplacement déjà choisi.

## Préparer ce qui aide à vérifier

Regrouper les cas dans une section par demande du ticket : `D1`, `D2`, etc., avec son
titre. Sans lien clair avec une demande numérotée, utiliser un titre qui décrit le travail
à vérifier, sans inventer de numéro.

Dans chaque section de la QA, garder uniquement ce qui aide à vérifier le comportement
attendu de la demande concernée. Décrire les prérequis et les étapes pour que chacun
puisse refaire la vérification sur un autre poste ou en recette, même après le commit des
changements. Ne pas y noter l'état du travail en cours, comme les modifications locales,
les stashes, les commits ou les branches : ces informations ne servent plus une fois le
travail livré.

Si la QA existe, compléter ou mettre à jour la section de la demande concernée ; créer sa
section si elle manque. Conserver les autres sections et les résultats encore valables.
Décocher les cas que le changement remet en cause et les marquer « à vérifier », en
gardant leur ancien résultat.

Pour chaque cas utile, préciser :

- la préparation : environnement, droits, données et fichiers nécessaires ;
- les actions à suivre, avec les mots de l'interface ;
- le résultat attendu ;
- une case de vérification et le résultat observé, initialement « à vérifier ».

Créer les supports utiles au cas : tests, parcours expliqués, PDF, fichiers à importer, ou
scripts pour peupler la base. Les ranger dans le dépôt ou en pièces jointes du ticket,
selon ce que dit le fichier de suivi. Par défaut, les ranger dans le dossier de `qa.md`,
sous `assets/`, `tests/` ou `scripts/` si besoin. Donner les liens et les commandes pour
les utiliser. Le format dépend du travail à vérifier ; ne pas produire un support qui
n'aide à vérifier aucun cas.

## Vérifier si demandé

Une demande de préparation produit les supports. Si l'utilisateur demande aussi de passer
la QA, exécuter les cas accessibles et noter les résultats. Exécuter les scripts de
peuplement seulement sur une base de développement ou de test clairement désignée.

Cocher seulement les cas vérifiés avec succès. Garder les échecs et les cas non exécutés
visibles. Terminer avec les liens vers la QA et ses supports, puis les résultats s'il y en
a.

## Format de la QA

Ce format vaut aussi pour une QA écrite hors du dépôt, sauf si le fichier de suivi en
donne un autre.

```markdown
# QA — <KEY>

<Lien vers le ticket s'il existe.>

## D1 — <titre de la demande>

### <cas à vérifier>

- Préparation : <environnement, droits, données et liens vers les supports>.
- Actions : <parcours à suivre>.
- Attendu : <résultat attendu>.
- Résultat observé : à vérifier.
- [ ] Vérifié avec succès.

## D2 — <titre de la demande suivante>

<Cas de cette demande, au même format.>
```
