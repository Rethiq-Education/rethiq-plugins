# Rethiq plugin marketplace

The official marketplace for the [Rethiq](https://rethiq.io) plugin for ChatGPT and Codex.
Rethiq turns your own lecture notes and readings into cited practice questions, flashcards,
study packs and plans. The plugin lets ChatGPT work with your Rethiq study data.

## Add the marketplace

```bash
codex plugin marketplace add Rethiq-Education/rethiq-plugins
```

Then open the Plugins Directory in the ChatGPT desktop app (Work mode or Codex), choose
**Rethiq**, install the plugin and sign in to Rethiq when asked. You need a Rethiq account
(create one in the Rethiq app on iPhone or iPad).

## What's here

- `.agents/plugins/marketplace.json`: the marketplace definition.
- `plugins/rethiq/`: the plugin package (manifest, MCP server connection, skills and logos).
  The plugin connects to Rethiq's remote MCP server at `https://mcp.rethiq.io/mcp` and signs
  you in with OAuth. No credentials or personal data are stored in this repository.

## Privacy and terms

- Privacy policy: https://rethiq.io/privacy
- Terms: https://rethiq.io/terms
- Support: https://rethiq.io/support

You can remove Rethiq's access at any time in the Rethiq app: Settings › AI and tutor ›
Connected assistants.

## Updating

This repository is generated from the Rethiq app repository (`apps/chatgpt-plugin`). Don't edit
the plugin here; changes are made there and published to this repository.
