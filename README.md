# Pariter for Claude

Pariter is a rules guard for apps built with coding agents. Your agent writes the app's rulebook: each business rule in
plain words, such as who can see whose data, who can change what and how money is counted, linked to the line of code
that enforces it, or flagged when nothing does. The rulebook lives in your repo as `RULES.md` and `.pariter/rules.json`.

This plugin adds Pariter's remote MCP server (`https://pariter.ai/api/connector`) and one skill, `pariter-setup`, that
tells Claude how to set Pariter up and how to check a change against the rules before committing it.

## Install

In Claude Code:

```
/plugin install pariter --marketplace Pariter-AI/pariter-claude
```

In Claude (web and desktop), add the connector from https://claude.ai/directory/connectors/pariter. In Claude Code
without the plugin:

```
claude mcp add --transport http pariter https://pariter.ai/api/connector
```

Then ask Claude to "set up Pariter for this repo". You sign in with a link sent to your email; no key to paste.

## What it runs and sends

- No local code, hooks or scripts. The plugin is one skill (plain text) and one remote MCP server.
- The MCP server is Pariter's, at pariter.ai, over HTTPS with OAuth sign-in.
- What Pariter reads and keeps: the rulebook your agent saves, and, for the one repo you connect through Pariter's
  read-only GitHub App, the changes it checks. Details: https://pariter.ai/privacy

Pariter never writes to your repo, never deploys your app and never calls your live site.

## Pricing

Free: the rulebook, the self-check on your own Claude and one setup proof alert per account.

## Links

- Docs: https://pariter.ai/docs
- Privacy: https://pariter.ai/privacy
- Terms: https://pariter.ai/terms
- Support: hello@pariter.ai

## License

MIT
