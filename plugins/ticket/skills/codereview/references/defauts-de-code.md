# Défauts à rechercher dans la revue Standards

Défauts de code (Martin Fowler, *Refactoring*, chapitre 3). Chaque ligne donne le défaut, puis la correction :

- **Nom obscur** : le nom d'une fonction, d'une variable ou d'un type ne dit pas ce qu'elle fait ou contient. →
  la renommer ; si aucun nom juste ne vient, la conception est floue.
- **Code dupliqué** : la même logique apparaît dans plusieurs passages ou fichiers du changement. → extraire la
  partie commune et l'appeler aux deux endroits.
- **Envie de fonctionnalité** : une méthode utilise davantage les données d'un autre objet que les siennes. → la
  déplacer vers l'objet dont elle utilise les données.
- **Groupes de données** : les mêmes champs ou paramètres voyagent toujours ensemble. → les regrouper dans un type et
  passer ce type.
- **Obsession des types primitifs** : une chaîne ou un nombre représente une notion du domaine qui mérite son type. →
  créer un petit type pour cette notion.
- **`switch` répétés** : le même `switch` ou la même suite de `if` sur le même type revient à plusieurs endroits. →
  utiliser le polymorphisme, ou une table partagée par ces endroits.
- **Modification en cascade** : un seul changement logique oblige à modifier de nombreux fichiers. → regrouper dans
  un module ce qui change ensemble.
- **Modification divergente** : un fichier ou un module est modifié pour plusieurs raisons sans lien. → le découper
  pour que chaque module change pour une seule raison.
- **Généralité spéculative** : une abstraction, un paramètre ou un point d'extension répond à un besoin absent de la
  spécification. → le supprimer et remettre le code en ligne jusqu'à l'apparition d'un vrai besoin.
- **Chaînes de messages** : une longue navigation `a.b().c().d()` dont l'appelant ne devrait pas dépendre. → la
  cacher derrière une méthode du premier objet.
- **Intermédiaire inutile** : une classe ou une fonction se contente surtout de transmettre les appels. → la
  supprimer et appeler directement la cible.
- **Héritage refusé** : une sous-classe ignore ou redéfinit l'essentiel de ce dont elle hérite. → remplacer
  l'héritage par une composition.
