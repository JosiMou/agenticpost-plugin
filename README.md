# AgenticPost for AI agents

[![AgenticPost MCP connector](https://glama.ai/mcp/connectors/app.agenticpost/agenticpost/badges/score.svg)](https://glama.ai/mcp/connectors/app.agenticpost/agenticpost)

[AgenticPost](https://agenticpost.app) lets you manage your social media with AI agents. Your agent uploads videos, writes captions, schedules posts in your free time slots and reads how each one did. You decide what it may do and which posts wait for your approval. Today it posts Instagram reels and YouTube videos and Shorts.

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

**Claude.ai and Claude Desktop:** Customize, then Connectors, then Add custom connector. Name it AgenticPost and paste `https://agenticpost.app/mcp`. Every plan, Free included (one custom connector on Free).

**Cursor:** add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "agenticpost": { "url": "https://agenticpost.app/mcp" } } }
```

**ChatGPT (web):** Plugins, the plus button, Add custom MCP server. Enter a name and the URL above, and set authentication to OAuth. Scheduling needs ChatGPT Business, Enterprise or Edu; on Pro, ChatGPT gives custom servers read access only ([OpenAI's help](https://help.openai.com/en/articles/12584461)).

**Clients that only speak stdio:** `npx -y mcp-remote https://agenticpost.app/mcp`

**The skill on its own**, for agents that load skills: `npx skills add JosiMou/agenticpost-plugin`

## What the agent can do

The server has six tools:

| Tool | What it does |
|---|---|
| `accounts_list` | Lists your Instagram accounts and YouTube channels, their posting times and the next free slot |
| `media_upload` | Adds a video from a link, or gives a one-time upload command for a local file |
| `post_create` | Schedules a reel or a YouTube video at the next free slot, at an exact time or as a draft; on YouTube with an optional title |
| `posts_list` | Shows posts with status, live link or the exact error |
| `post_update` | Changes or cancels a post |
| `channel_update` | Changes posting times, days off, the minimum gap or a pause, with undo |

No tool can approve a post. A person approves in the web app.

## Platforms

- **Instagram reels.** Business or Creator accounts. In early access: until Meta approves the app, only invited accounts can connect.
- **YouTube videos and Shorts,** files up to 1 GB. YouTube decides the format: a vertical or square video of up to 3 minutes becomes a Short, anything else a regular video. Videos over 15 minutes need a verified channel. Until Google verifies the app, Google shows an "unverified app" notice and at most 100 Google accounts can connect.

Details: [Instagram MCP server](https://agenticpost.app/instagram-mcp), [YouTube MCP server](https://agenticpost.app/youtube-mcp).

## MCP Registry

The server is listed in the official MCP Registry as `app.agenticpost/agenticpost`. [server.json](server.json) is the listing.

## License

MIT
