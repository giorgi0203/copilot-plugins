# copilot-plugins

Custom GitHub Copilot plugins collection — skills, agents, MCP servers, and other extensibility tools.

## What's Inside

- **Skills** — Reusable instructions and workflows loaded on-demand by Copilot
- **Agents** — Custom agents with specialized personas and tool configurations
- **MCP Servers** — Model Context Protocol servers that give Copilot new capabilities

## Plugin Structure

```
copilot-plugins/
├── .github/
│   └── plugin/
│       └── marketplace.json     # Marketplace manifest
├── plugins/
│   └── my-plugin/
│       ├── skills/
│       │   └── code-reviewer/
│       │       └── SKILL.md     # Skill instructions
│       ├── agents/
│       │   └── code-reviewer.agent.md  # Custom agent
│       ├── .mcp.json            # MCP server definitions
│       └── README.md
└── README.md
```

## Usage

### As a plugin marketplace

Add this repository to your VS Code settings to discover plugins:

```json
"chat.plugins.marketplaces": [
    "your-org/copilot-plugins"
]
```

### Install a single plugin from source

1. Open the Command Palette (`Ctrl+Shift+P`)
2. Run `Chat: Install Plugin From Source`
3. Enter the Git repository URL

### Use a plugin locally

Point VS Code directly at a plugin folder:

```json
"chat.pluginLocations": {
    "C:\\dev\\copilot-plugins\\plugins\\my-plugin": true
}
```

## Adding a New Plugin

1. Create a new folder under `plugins/`
2. Add a `skills/` directory with `SKILL.md` files for each skill
3. Add an `agents/` directory with `.agent.md` files for custom agents
4. Add a `.mcp.json` file for MCP server definitions
5. Add a `README.md` describing the plugin
6. Register the plugin in `.github/plugin/marketplace.json`

## Prerequisites

- VS Code 1.99+
- GitHub Copilot extension
- Enable agent plugins: `"chat.plugins.enabled": true`

## License

MIT
