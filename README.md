# claude-plugins

A Claude Code plugin marketplace, named `pbaris`. Each plugin lives in its own repository; this one only
lists them in `.claude-plugin/marketplace.json`.

## Add the marketplace

```bash
claude plugin marketplace add pbaris/claude-plugins
```

## Plugins

| Plugin | What it does | Install |
|---|---|---|
| [spring-rest-scaffold](https://github.com/pbaris/spring-rest-scaffold) | Scaffolds a new Spring Boot 4 REST API project | `claude plugin install spring-rest-scaffold@pbaris` |

## Updates

Claude Code does not update plugins of your own marketplaces by itself:

```bash
claude plugin marketplace update pbaris
claude plugin update spring-rest-scaffold@pbaris
```

## Adding a plugin

Add an entry to `plugins` in `.claude-plugin/marketplace.json`, with the plugin's repository as its source:

```json
{
  "name": "<plugin>",
  "source": { "source": "github", "repo": "pbaris/<repo>" },
  "description": "<one line>"
}
```

Leave `version` out, here and in the plugin's `plugin.json`: then every pushed commit of the plugin is an
update. Check with `claude plugin validate .`.
