# claude-marketplace

My personal Claude Code plugin marketplace — a curated collection of skills, agents, hooks, and MCP servers sourced from across the community and built custom.

## Add This Marketplace

In Claude Code:
```
/plugin marketplace add RishabhMakes/claude-marketplace
```

Or add it permanently to any project's `.claude/settings.json`:
```json
{
  "extraKnownMarketplaces": {
    "rishabh-marketplace": {
      "source": {
        "source": "github",
        "repo": "RishabhMakes/claude-marketplace"
      }
    }
  }
}
```

## Install a Plugin

```
/plugin install <plugin-name>@rishabh-marketplace
```

## Available Plugins

| Plugin | Description | Source |
|--------|-------------|--------|
| _(none yet — add your first plugin!)_ | | |

## Structure

```
.claude-plugin/marketplace.json   ← Marketplace catalog
plugins/<name>/                   ← Locally-hosted plugins
```

## Contributing / Updating

To add a plugin from another GitHub repo, just send me the URL and tell me what you want to pull in. I'll handle the rest — exploring the source, copying the relevant parts, attributing properly, and keeping this repo as the source of truth.

See [CLAUDE.md](./CLAUDE.md) for the full workflow reference.
