# Aymeric Marketplace

Ce dépôt regroupe trois plugins pour Claude Code et Codex.

| Plugin | Usage |
| --- | --- |
| `git` | Consulter l’état du dépôt et préparer des commits par intention. |
| `conventions` | Rédiger et relire des textes techniques et des commentaires de code. |
| `workflows-dev` | Préparer une demande, la spécifier, la développer et la faire relire. |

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
