# DrawPilot for OpenAI

Create, check and edit architecture diagrams using your [DrawPilot](https://drawpilot.ai) workspace’s notation, colours and building blocks.

## Get started

This plugin requires a DrawPilot account and an OpenAI environment that supports plugins with remote MCP servers. If your workspace restricts MCP access, ask an administrator to enable it.

### Install from GitHub with Codex

Run these commands in a terminal with a recent Codex CLI.

```sh
codex plugin marketplace add https://github.com/drawpilot-ai/drawpilot-ai-openai-plugin.git
codex plugin add drawpilot@drawpilot-ai
```

Start a new Codex session, sign in to DrawPilot when prompted and ask “Show my DrawPilot diagram types.”

### Build a ZIP for upload

To build the upload package from a checkout, run this command from the repository root.

```sh
git archive --format=zip --prefix=drawpilot/ -o ../drawpilot.zip HEAD plugin.json mcp.json assets skills
```

Import the ZIP in a compatible plugin manager and sign in to DrawPilot when prompted. The plugin connects to https://drawpilot.ai/mcp. Keep credentials out of the repository.

## Try it

- “Show my DrawPilot workspaces and tell me which is active.”
- “List my diagram types and explain the integration landscape type.”
- “Draw this repository’s architecture and save it in DrawPilot.”
- “Check architecture.drawpilot without saving it.”
- “Open the diagram named Checkout and show its source.”

Checking sends the full diagram source to DrawPilot. To select a workspace for a project, add “Use the DrawPilot workspace YOUR_WORKSPACE” to the project instructions.

See the [language guide](https://drawpilot.ai/docs) and [connection instructions](https://drawpilot.ai/docs/connect).

Adapted from [DrawPilot for Claude Code](https://github.com/drawpilot-ai/drawpilot-ai-claude-plugin/tree/27de6e7a647a3ca0c840263f4fffce9c5e3c5cce).
