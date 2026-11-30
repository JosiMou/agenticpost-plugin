# AgenticPost for AI agents

[![AgenticPost MCP connector](https://glama.ai/mcp/connectors/app.agenticpost/agenticpost/badges/score.svg)](https://glama.ai/mcp/connectors/app.agenticpost/agenticpost)

[AgenticPost](https://agenticpost.app) lets you manage your social media with AI agents. Your agent uploads videos, writes captions, schedules posts in your free time slots and reads how each one did. You decide what it may do and which posts wait for your approval. Today it posts Instagram reels.

This repository holds no product code. It holds three ways to connect an agent to the hosted MCP server at `https://agenticpost.app/mcp`:

- the Claude Code plugin;
- the agent skill;
- the MCP Registry listing.

The first call opens a sign-in page: sign in to AgenticPost, choose what the agent may do, and press Allow. You don't copy any API key.

## Install

**Claude Code, as a plugin** (MCP server plus skill):

```
/plugin marketplace add JosiMou/agenticpost-plugin
/plugin install agenticpost@agenticpost
```

Then run `/mcp`, pick `agenticpost` and choose Authenticate.

**Claude Code, server only:**

```
claude mcp add --transport http agenticpost https://agenticpost.app/mcp
```

**Claude.ai and Claude Desktop:** Settings, then Connectors, then Add custom connector, with `https://agenticpost.app/mcp`.

**Cursor:** add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "agenticpost": { "url": "https://agenticpost.app/mcp" } } }
```

**ChatGPT:** Settings, then Apps, then Advanced settings, then Developer mode. Create an app with the URL above and OAuth.

**Clients that only speak stdio:** `npx -y mcp-remote https://agenticpost.app/mcp`

**The skill on its own**, for agents that load skills: `npx skills add JosiMou/agenticpost-plugin`

## What the agent can do

The server has six tools:

| Tool | What it does |
|---|---|
| `accounts_list` | Lists your Instagram channels, their posting times and the next free slot |
| `media_upload` | Adds a reel video from a link, or gives a one-time upload command for a local file |
| `post_create` | Schedules a reel at the next free slot, at an exact time or as a draft |
| `posts_list` | Shows posts with status, live link or the exact error |
| `post_update` | Changes or cancels a post |
| `channel_update` | Changes posting times, days off, the minimum gap or a pause, with undo |

No tool can approve a post. A person approves in the web app.

## MCP Registry

The server is listed in the official MCP Registry as `app.agenticpost/agenticpost`. [server.json](server.json) is the listing.

## License

MIT
