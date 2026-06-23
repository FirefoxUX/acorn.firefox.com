# agents



## What's inside

- Claude Code plugin manifest in `.claude-plugin/plugin.json`.
- Claude Code marketplace manifest in `.claude-plugin/marketplace.json`.
- Context-scoped Supernova MCP configuration in `.mcp.json` (https://mcp.supernova.io/mcp/c/301885).
- Supernova context skills in `skills/`.
- Bundled guidance for using Supernova MCP and, when enabled for the context, capturing feedback.

Design tokens, documentation pages, components, and assets are not committed to this repository. They are returned live by the Supernova MCP for the selected context.

## Requirements

- Claude Code with plugin support.
- A Supernova account with access to the exported context.
- First MCP use may ask you to sign in through Supernova OAuth.

## Install

From a marketplace, add the repository and install the plugin:

```text
/plugin marketplace add <repository-url>
/plugin install agents
```

For local development, load this directory as a local Claude Code plugin:

```text
claude --plugin-dir .
```

## Skills shipped

- `using-supernova-mcp` - How to use the context-scoped Supernova MCP tools, with search_documentation as the primary docs workflow.
- `capture-feedback` - Capture design-system and MCP feedback through the Supernova collect_agent_feedback tool.

## Links

- Supernova: https://supernova.io
