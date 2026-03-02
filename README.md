# Personal Claude Plugins

My personal Claude Code plugin marketplace for consistent Claude behavior across accounts and machines.

## Installation

Add this marketplace to Claude Code once per machine:

```bash
# Claude Code will prompt you to confirm
/plugin marketplace add jsh https://github.com/jeremiahshirk/claude-plugins
```

Then install individual plugins:

```bash
/plugin install ha-ssh@jsh
```

## Plugins

| Plugin | Description |
|--------|-------------|
| [ha-ssh](plugins/ha-ssh/) | Home Assistant SSH operations for my HAOS instance |

## Structure

```
plugins/
└── <plugin-name>/
    ├── .claude-plugin/
    │   └── plugin.json   # required metadata
    ├── skills/           # auto-triggered context injection
    ├── commands/         # slash commands
    ├── .mcp.json         # MCP server config (optional)
    └── README.md
```

## Adding a New Plugin

1. Create `plugins/<plugin-name>/` with the structure above
2. Fill out `.claude-plugin/plugin.json`
3. Add skills, commands, or MCP config as needed
4. Update this README's plugin table
5. Commit and push — available immediately on next marketplace refresh
