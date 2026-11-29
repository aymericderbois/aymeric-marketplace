# Aymeric Marketplace

Ce dépôt regroupe des plugins pour Claude Code et Codex.

| Plugin | Usage |
| --- | --- |
| `git` | Consulter l’état du dépôt, préparer des commits par intention et créer un worktree. |
| `gitlab` | Diagnostiquer les pipelines GitLab avec `ci-check`. |
| `conventions` | Rédiger et relire des textes techniques et des commentaires de code. |
| `workflows-dev` | Préparer et spécifier les tickets, développer, relire et expliquer les changements. |

## Installer un plugin Claude Code pour un projet

Depuis la racine du **projet qui utilisera le plugin**, ajoute la marketplace une fois avec la CLI Claude Code.

```sh
claude plugin marketplace add --scope project aymericderbois/aymeric-marketplace
```

Pour installer le plugin Git dans ce projet, exécute la commande suivante.

```sh
claude plugin install --scope project git@aymeric-marketplace
```

Pour installer un autre plugin, choisis la commande correspondante.

```sh
claude plugin install --scope project gitlab@aymeric-marketplace
claude plugin install --scope project conventions@aymeric-marketplace
claude plugin install --scope project workflows-dev@aymeric-marketplace
```

## Vérifier et partager la configuration

Avec `--scope project`, Claude Code crée ou met à jour `.claude/settings.json` dans le projet.
Après l’installation de `git` depuis GitHub, tu y trouveras les entrées suivantes.

```json
{
  "extraKnownMarketplaces": {
    "aymeric-marketplace": {
      "source": {
        "source": "github",
        "repo": "aymericderbois/aymeric-marketplace"
      }
    }
  },
  "enabledPlugins": {
    "git@aymeric-marketplace": true
  }
}
```

Versionne ce fichier pour partager la configuration avec l’équipe. Ouvre ensuite une session Claude Code dans le projet
et lance `/git:status` pour vérifier que le plugin Git est disponible.

[Documentation Claude Code sur l’installation des plugins](https://code.claude.com/docs/en/plugins/install)

## Activer un plugin Codex dans un seul projet

Depuis la racine du **projet qui utilisera le plugin**, indique le chemin de ta copie locale de la marketplace.
Si les deux dépôts sont côte à côte, utilise les commandes suivantes pour copier les plugins et leur catalogue.

```sh
marketplace=../aymeric-marketplace
mkdir -p .agents/plugins .codex
cp -Ri "$marketplace/plugins" .
cp -i "$marketplace/.agents/plugins/marketplace.json" .agents/plugins/marketplace.json
```

Si le projet possède déjà un catalogue, conserve-le et ajoute uniquement l’entrée du plugin voulu dans `plugins`.
Le chemin `source.path` part de la racine du projet, par exemple `./plugins/git`.

Dans `.codex/config.toml` du projet, ajoute la section suivante pour activer le plugin Git. Si elle existe déjà,
mets à jour sa valeur. Le nom après `@` correspond au champ `name` du catalogue du projet.

```toml
[plugins."git@aymeric-marketplace"]
enabled = true
```

Ouvre Codex dans le projet et marque-le comme fiable pour que Codex charge sa configuration. Pour activer un autre
plugin, ajoute une section avec son nom, par exemple `[plugins."workflows-dev@aymeric-marketplace"]`.

[Documentation Codex sur l’activation par projet][codex-projet]

[codex-projet]: https://developers.openai.com/plugins/build/plugins#enable-or-disable-a-plugin-for-a-repo
