# Mots et phrases

Règles reformulées à partir des unités « Words », « Active voice », « Clear sentences » et « Short sentences » du
cours [Google Technical Writing One](https://developers.google.com/tech-writing/one). Les règles propres à
l’anglais (*which* et *that*) sont retirées.

## Termes et sigles

- Définis un terme que le lecteur risque de ne pas connaître. S’il existe déjà une bonne explication, mets un lien
  vers elle. Si le document introduit beaucoup de termes, regroupe-les dans un glossaire.
- Garde le même nom pour un même objet dans tout le document. Ne passe pas de « tâche planifiée » à « job » puis à
  « cron » pour désigner la même chose.
- Pour un nom long, donne une forme courte à la première mention, puis utilise-la partout.
  - « Le service de rapprochement bancaire (le *rapprochement*, dans la suite) compare… »
- À la première mention d’un sigle, écris le terme complet suivi du sigle entre parenthèses. Ensuite, n’alterne plus
  entre les deux formes.
- Crée un sigle seulement s’il est nettement plus court que le terme et s’il revient souvent. Pour deux ou trois
  mentions, écris le terme complet.

## Pronoms

- Emploie un pronom seulement après le nom qu’il remplace, et près de lui. Si plus de cinq mots les séparent, ou si
  un autre nom s’intercale, répète le nom.
  - Avant : « Celery relance la tâche quand Redis est indisponible. Il attend ensuite 30 s. »
  - Après : « Celery relance la tâche quand Redis est indisponible. Celery attend ensuite 30 s. »
- Après « cela », « ceci » ou « ce », place un nom qui précise de quoi il s’agit.
  - Avant : « La commande crée les droits et génère un identifiant. Cela permet à l’utilisateur de se connecter. »
  - Après : « La commande crée les droits et génère un identifiant. Cet identifiant permet à l’utilisateur de se
    connecter. »

## Voix active

- Écris la plupart des phrases sous la forme : acteur, verbe, objet. La voix passive cache souvent l’acteur et
  allonge la phrase.
  - Avant : « Les fichiers sont supprimés après 30 jours. »
  - Après : « La tâche `purge_exports` supprime les fichiers après 30 jours. »
- Une consigne à l’impératif (« Lance `make test` ») est à la voix active : garde-la telle quelle.
- Dans une phrase qui contient deux verbes passifs, convertis chacun.
  - Avant : « Le code est interprété par Python, mais il est compilé par GCC. »
  - Après : « Python interprète le code, mais GCC le compile. »
- La voix passive reste acceptable quand l’acteur n’a aucun intérêt pour le lecteur ou qu’il est inconnu ; dans ce
  cas, dis qu’il est inconnu.

## Verbes précis

- Remplace les verbes vagues (« être », « avoir lieu », « se produire », « permettre de », « gérer ») par le verbe
  qui décrit l’action.
  - Avant : « L’erreur se produit lors d’une division par zéro. »
  - Après : « Une division par zéro lève l’exception `ZeroDivisionError`. »
- Un verbe vague signale souvent un acteur absent : cherche qui ou quoi agit.
- Remplace « il y a » par le vrai sujet et le vrai verbe. Si aucun sujet n’existe, crée-le.
  - Avant : « Il y a une variable `retry_count` qui compte les tentatives. »
  - Après : « La variable `retry_count` compte les tentatives. »
  - Avant : « Il n’y a aucune garantie que les messages arrivent dans l’ordre. »
  - Après : « Les clients peuvent recevoir les messages dans le désordre. »
- Remplace un adjectif ou un adverbe d’appréciation par une donnée mesurée.
  - Avant : « Cette option rend l’import beaucoup plus rapide. »
  - Après : « Avec cette option, l’import de 10 000 lignes passe de 40 s à 6 s. »
- N’ajoute pas d’arguments commerciaux dans un texte technique.

## Phrases courtes

- Une phrase porte une idée. Découpe une phrase qui en enchaîne plusieurs avec « et », « car » ou « ce qui ».
- Transforme une énumération noyée dans une phrase en liste, surtout quand elle contient « ou ».
- Supprime les mots qui n’apportent rien.

| Au lieu de | Écrire |
| --- | --- |
| « à l’heure actuelle » | « maintenant » |
| « est en mesure de » | « peut » |
| « procéder à la suppression de » | « supprimer » |
| « fournit une description détaillée de » | « décrit » |
| « au niveau de la base de données » | « dans la base de données » |

- Garde une proposition subordonnée si elle précise l’idée principale. Si elle introduit une autre idée, fais-en
  une phrase séparée.

## Traductions littérales à éviter

| Anglais | Traduction trompeuse | Écrire |
| --- | --- | --- |
| *to address* | « adresser un problème » | « traiter », « corriger » |
| *card* (interface) | « la carte » | « le bloc », « l’encart » |
| *to implement* | « implémenter » (au sens de « faire ») | « mettre en place », « écrire » |
| *eventually* | « éventuellement » | « finalement », « à terme » |
| *actually* | « actuellement » | « en réalité » |
| *boundary*, *seam* | « frontière », « couture » | décrire ce qui se passe (« le module A appelle B ») |
| *to support* | « supporter » | « prendre en charge », « accepter » |
