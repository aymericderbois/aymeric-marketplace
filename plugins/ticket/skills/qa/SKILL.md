---
name: qa
description: Prépare la QA d'un travail réalisé, avec les parcours à vérifier, les tests, les documents et les données utiles. À utiliser pour définir la QA d'une tâche ou compléter ses vérifications, même sans plan préalable.
argument-hint: "[tâche réalisée et QA souhaitée]"
---

# Préparer la QA

Prépare les cas et les supports qui permettent de vérifier le travail décrit par
l'utilisateur. Lis le changement, le ticket, le plan et la QA existante s'ils sont
disponibles. Ne demande que ce qui manque pour savoir quel résultat vérifier.

## Où écrire la QA

Suis l'emplacement que donne le fichier de suivi des tickets pour la QA, par exemple un
champ du ticket, et ses consignes d'écriture. La section « Documentation pour les
agents » de `AGENTS.md` ou `CLAUDE.md` désigne ce fichier.

Sinon, utilise `.task/<KEY>/qa.md`, commun aux demandes du ticket, où `<KEY>` est son
numéro ou son nom validé. Réutilise l'emplacement déjà choisi.

## Préparer les cas

Fais une section par demande du ticket : `D1`, `D2`, etc., avec son titre. Sans lien
clair avec une demande numérotée, prends un titre qui décrit le travail, sans inventer de
numéro. Décris chaque cas utile au format donné en fin de fichier.

Dans chaque section, garde uniquement ce qui aide à vérifier le comportement attendu de
la demande. Décris les prérequis et les étapes pour que chacun puisse refaire la
vérification sur un autre poste ou en recette, même après le commit des changements. N'y
note pas l'état du travail en cours, comme les modifications locales, les stashes, les
commits ou les branches : ces informations ne servent plus une fois le travail livré.

Si la QA existe, complète ou crée seulement la section de la demande concernée. Garde les
autres sections et les résultats encore valables. Décoche les cas que le changement
remet en cause et marque-les « à vérifier », en gardant l'ancien résultat.

## Créer les supports

Crée seulement les supports qui aident à vérifier un cas : tests, parcours expliqués,
PDF, fichiers à importer ou scripts pour peupler la base de données. Range-les dans le
dépôt ou en pièces jointes du ticket, selon le fichier de suivi. Par défaut, range-les
dans le dossier de `qa.md`, sous `assets/`, `tests/` ou `scripts/`. Donne les liens et
les commandes pour les utiliser.

## Vérifier si demandé

Une demande de préparation produit les supports, sans passer la QA. Si l'utilisateur
demande aussi de passer la QA, exécute les cas accessibles et note les résultats.
N'exécute un script de peuplement que sur une base de données de développement ou de test
clairement désignée.

Coche seulement les cas vérifiés avec succès. Garde visibles les échecs et les cas non
exécutés. Termine par les liens vers la QA et ses supports, puis les résultats s'il y en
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
