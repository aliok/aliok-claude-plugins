# Development Guide

## Adding a New Plugin

1. Create plugin directory:
```bash
mkdir -p plugins/new-plugin/.claude-plugin
mkdir -p plugins/new-plugin/commands
```

2. Create `plugins/new-plugin/.claude-plugin/plugin.json`:
```json
{
  "name": "new-plugin",
  "version": "0.1.0",
  "description": "Description of the plugin",
  "author": "aliok",
  "commands": {
    "command-name": "./commands/command-name.md"
  }
}
```

3. Add to marketplace catalog (`.claude-plugin/marketplace.json`):
```json
{
  "name": "new-plugin",
  "source": "./plugins/new-plugin",
  "description": "Description"
}
```

## Testing Locally

Test a plugin without installing:
```bash
claude --plugin-dir /Users/aliok/go/src/github.com/aliok/aliok-claude-plugins/plugins/plan-execute
```