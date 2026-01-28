# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Overview

This is a Claude Code **plugin marketplace** repository containing multiple plugins.

## Architecture

```
craft-plugins/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace manifest
├── plugins/
│   ├── docs-toolkit/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   └── skills/
│   │       └── docs/
│   │           ├── SKILL.md
│   │           ├── reference/
│   │           └── templates/
│   └── nano-banana-pro/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── generate/
│               ├── SKILL.md
│               └── scripts/
├── CLAUDE.md
├── README.md
└── .gitignore
```

## Key Files

| File | Purpose |
|------|---------|
| `.claude-plugin/marketplace.json` | Marketplace manifest, lists all plugins |
| `plugins/<name>/.claude-plugin/plugin.json` | Plugin manifest |
| `plugins/<name>/skills/<skill>/SKILL.md` | Skill definition (YAML frontmatter) |

## Adding a New Plugin

1. Create `plugins/<plugin-name>/`
2. Create `plugins/<plugin-name>/.claude-plugin/plugin.json`
3. Add skills/commands/agents as needed
4. Register in `.claude-plugin/marketplace.json`
