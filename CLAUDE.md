# Claude Marketplace — Reference Guide

This is my personal Claude Code plugin marketplace. This file is my (Claude's) reference for how to maintain and evolve it. Read this before making any changes to the repo.

---

## What This Repo Is

A private Claude Code plugin marketplace hosted at `RishabhMakes/claude-marketplace`. It serves as a curated personal collection of skills, agents, hooks, and MCP servers — some sourced from the community, some built here.

The marketplace is registered in Claude Code via:
```
/plugin marketplace add RishabhMakes/claude-marketplace
```

---

## Repository Structure

```
claude-marketplace/
├── .claude-plugin/
│   └── marketplace.json        ← Marketplace catalog (source of truth)
├── plugins/                    ← Local plugin directories (files copied into this repo)
│   └── <plugin-name>/
│       ├── .claude-plugin/
│       │   └── plugin.json     ← Plugin manifest
│       ├── skills/             ← Skill SKILL.md files
│       ├── agents/             ← Agent .md files
│       └── hooks/              ← Hook scripts
└── CLAUDE.md                   ← This file
```

---

## marketplace.json Schema (Quick Reference)

File: `.claude-plugin/marketplace.json`

```json
{
  "name": "rishabh-marketplace",
  "owner": { "name": "RishabhMakes" },
  "metadata": {
    "description": "...",
    "version": "1.0.0",
    "pluginRoot": "./plugins"
  },
  "plugins": [
    {
      "name": "plugin-name",
      "source": "./plugin-name",
      "description": "What it does",
      "version": "1.0.0",
      "author": { "name": "Original Author", "homepage": "https://github.com/..." },
      "repository": "https://github.com/source-repo"
    }
  ]
}
```

Because `pluginRoot` is set to `"./plugins"`, relative sources like `"./plugin-name"` resolve to `./plugins/plugin-name`.

For plugins sourced directly from GitHub without local copying:
```json
{
  "name": "plugin-name",
  "source": {
    "source": "github",
    "repo": "owner/repo",
    "ref": "main"
  }
}
```

---

## Two Ways to Add a Plugin

### Option A — Link to External GitHub Repo (no local copy)

Use this when the whole repo is a well-structured plugin and I want upstream updates automatically.

1. Add a `github` source entry in `marketplace.json` pointing to the repo.
2. Optionally pin to a `ref` (branch/tag) or `sha`.
3. No files are copied into this repo.

**When to use:** The source repo is a clean, self-contained plugin and the owner maintains it.

### Option B — Copy Relevant Parts Locally (this repo is the source of truth)

Use this when the user wants to cherry-pick specific skills/agents from a larger repo, or customize them, or the source repo is not structured as a plugin.

Steps:
1. Explore the source repo for relevant skill `.md` files, agent `.md` files, hooks, or MCP server configs.
2. Create a plugin directory at `plugins/<plugin-name>/`.
3. Copy only the relevant files into the correct subdirectory:
   - Skills → `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`
   - Agents → `plugins/<plugin-name>/agents/<agent-name>.md`
   - Hooks → `plugins/<plugin-name>/hooks/`
4. Create `plugins/<plugin-name>/.claude-plugin/plugin.json`.
5. Add an entry to `.claude-plugin/marketplace.json` with `"source": "./<plugin-name>"`.
6. Commit and push.

**When to use:** Cherry-picking, customization, or the source is not a plugin repo.

---

## Plugin Directory Layout (Option B)

```
plugins/<plugin-name>/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── <skill-name>/
│       └── SKILL.md
├── agents/
│   └── <agent-name>.md
└── hooks/
    └── <hook-script>.sh
```

### plugin.json Minimum

```json
{
  "name": "<plugin-name>",
  "description": "Short description",
  "version": "1.0.0"
}
```

### SKILL.md Minimum

```markdown
---
description: One-line description shown to user
---

The skill prompt body goes here.
```

### Agent .md Minimum

```markdown
---
description: One-line description
---

The agent system prompt goes here.
```

---

## Workflow: User Sends Me a GitHub Repo URL

When the user messages me with a GitHub repo URL and asks me to pull skills/agents/plugins from it:

1. **Explore** the repo — fetch the README, browse directory structure, look for:
   - Any `skills/` or `commands/` directories with `.md` files
   - Any `agents/` directories
   - Any `.claude-plugin/` directories (it might already be a plugin)
   - Hook scripts, MCP server configs
   - The repo README for what capabilities it advertises

2. **Decide the approach** with the user if needed:
   - Is the whole repo a plugin → Option A (external link)
   - Are there specific parts worth pulling → Option B (local copy)

3. **For Option B**, determine a good `<plugin-name>` (kebab-case, descriptive).

4. **Copy the relevant files**, adapting paths and frontmatter as needed.

5. **Create `plugin.json`** for the new plugin, attributing the original author and linking the source repo.

6. **Update `marketplace.json`** — add the plugin entry.

7. **Commit** with a message like: `feat: add <plugin-name> from <source-repo>`

8. **Push** to `main`.

---

## Versioning Convention

- Plugins copied locally: version in `plugin.json` reflects the upstream version at time of copy, or `1.0.0` if unknown.
- After local edits, bump the patch version.
- After significant changes, bump minor or major.

---

## Attribution Convention

Always record the source in `plugin.json`:
```json
{
  "repository": "https://github.com/original-owner/original-repo",
  "author": { "name": "Original Author Name" },
  "license": "MIT"
}
```

And in the `marketplace.json` plugin entry:
```json
{
  "homepage": "https://github.com/original-owner/original-repo"
}
```

---

## Registering This Marketplace in a Project

Add to `.claude/settings.json` in any project repo:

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

Then in Claude Code:
```
/plugin marketplace add RishabhMakes/claude-marketplace
/plugin install <plugin-name>@rishabh-marketplace
```

---

## Validation

Before pushing, validate the marketplace:
```bash
claude plugin validate .
# or from within Claude Code:
/plugin validate .
```

Common errors to check:
- Duplicate `name` values in `plugins[]`
- Invalid JSON syntax
- Source paths that don't exist locally

---

## Important Rules

- **This repo is the source of truth.** Never point marketplace entries to forks or mirrors unless intentional.
- **`pluginRoot` is `"./plugins"`** — all relative sources resolve relative to that directory.
- **Kebab-case only** for all `name` fields.
- **Always attribute** the original source repo and author.
- **Commit messages** follow: `feat: add <name>`, `fix: <name>`, `update: <name> to v<x>`.
- **Never break existing plugin entries** without checking whether they are installed somewhere.
