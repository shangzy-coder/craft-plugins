# Craft Plugins

shangzy-coder's Claude Code plugins collection (marketplace).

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

### nano-banana-pro

AI image generation skill using Google's Gemini models.

**Features:**
- Generate images with Gemini Flash (fast) or Pro (high-quality)
- Support for reference images for style guidance
- Multiple aspect ratios and resolutions (up to 4K with Pro)
- Integration with frontend design workflows

## Installation

### Option 1: Marketplace (Recommended)

```bash
# Add marketplace
/plugin marketplace add shangzy-coder/craft-plugins

# Install specific plugin
/plugin install docs-toolkit@craft-plugins
/plugin install nano-banana-pro@craft-plugins
```

### Option 2: Local Development

```bash
claude --plugin-dir /path/to/craft-plugins
```

### Option 3: User-level Installation

Add to `~/.claude/settings.json`:

```json
{
  "pluginDirs": ["/path/to/craft-plugins"]
}
```

## Usage

### docs-toolkit

```
/docs-toolkit:docs init
/docs-toolkit:docs changelog v1.0.0
/docs-toolkit:docs check
/docs-toolkit:docs new tutorial getting-started
/docs-toolkit:docs sync
/docs-toolkit:docs update docs/reference/api.md
/docs-toolkit:docs status
```

### nano-banana-pro

```
/nano-banana-pro:generate "A minimalist logo design"
```

## License

MIT
