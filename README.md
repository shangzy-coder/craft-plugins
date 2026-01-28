# Craft Plugins

shangzy-coder's Claude Code plugins collection.

## Plugins

### docs-toolkit

Documentation management toolkit based on the Diataxis framework.

**Features:**
- Initialize documentation structure (`/docs init`)
- Generate CHANGELOG from git commits (`/docs changelog`)
- Check documentation quality (`/docs check`)
- Create new documents from templates (`/docs new`)
- Sync documentation with code changes (`/docs sync`)
- Update specific documents (`/docs update`)
- View documentation status (`/docs status`)

## Installation

### Option 1: Local Development

```bash
claude --plugin-dir /path/to/craft-plugins
```

### Option 2: User-level Installation

Add to `~/.claude/settings.json`:

```json
{
  "pluginDirs": ["/path/to/craft-plugins"]
}
```

### Option 3: Marketplace Distribution

After pushing to GitHub:

```bash
# Add marketplace
/plugin marketplace add shangzy-coder/craft-plugins

# Install plugin
/plugin install docs-toolkit@craft-plugins
```

## Usage

Once installed, use the skill with the namespace prefix:

```
/docs-toolkit:docs init
/docs-toolkit:docs changelog v1.0.0
/docs-toolkit:docs check
/docs-toolkit:docs new tutorial getting-started
/docs-toolkit:docs sync
/docs-toolkit:docs update docs/reference/api.md
/docs-toolkit:docs status
```

## License

MIT
