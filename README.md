# Maglev MCP server

[![Maglev MCP connector](https://glama.ai/mcp/connectors/sh.maglev/maglev/badges/score.svg)](https://glama.ai/mcp/connectors/sh.maglev/maglev)

[Maglev](https://maglev.sh) is one remote MCP server that gives AI agents 679 paid tools from 41 providers. Agents search the catalog with `find_tools` and run a tool with `run_tool`. Each call is paid from your Maglev balance at the provider's price, within spend limits you set. Failed calls cost nothing.

This repository holds Maglev's public setup guide and directory listing files. The server is hosted by Maglev; its code is not in this repository.

| | |
|---|---|
| Endpoint | `https://app.maglev.sh/mcp` (Streamable HTTP) |
| Sign-in | OAuth 2.1. The first time you connect, your browser opens: sign in with Google, which creates your Maglev account, and click Allow. API keys also work. |
| Website | https://maglev.sh |
| All tools and prices | https://maglev.sh/tools |

## What agents can do with it

- **Live data:** product prices and rankings, Google search results, company and people data, social media posts and profiles, local businesses and reviews, company filings, stock prices, options and ownership, crypto prices, currency rates, US weather.
- **Actions:** image, video and speech generation, code sandboxes, cloud browsers and research jobs.

## Tools

The server lists three tools. Every other tool is found with `find_tools` and run with `run_tool`.

| Tool | What it does | Cost |
|---|---|---|
| `find_tools` | Finds Maglev tools for a task from a few words (`query`, plus an optional `limit` of 1 to 10, 5 by default). Returns each tool's price and input schema. | Free |
| `run_tool` | Runs a tool that `find_tools` returned: its name as `tool` and its input as `arguments`. | That tool's price. Failed calls cost nothing |
| `report_issue` | Tells the Maglev team that a tool's result was wrong, empty, stale or unusable. | Free |

## Connect

### Claude Code

```
claude mcp add --scope user --transport http maglev https://app.maglev.sh/mcp
```

Then start a new Claude Code session, type `/mcp`, choose maglev, then Authenticate.

### Claude Desktop or claude.ai

Open Settings → Connectors → Add custom connector, paste `https://app.maglev.sh/mcp`, then Connect, sign in and allow it.

### Codex

```
codex mcp add maglev --url https://app.maglev.sh/mcp
```

Your browser opens to sign in. Then restart Codex.

### Cursor

Add the `maglev` entry to `mcpServers` in `~/.cursor/mcp.json`, keeping any other servers:

```json
{
  "mcpServers": {
    "maglev": { "url": "https://app.maglev.sh/mcp" }
  }
}
```

Then open Cursor Settings → MCP, where maglev shows "Needs login", and click it to sign in.

### Any other MCP client

Add a remote (Streamable HTTP) MCP server at `https://app.maglev.sh/mcp`. Clients that support MCP sign-in open the browser by themselves.

Otherwise, use an API key: make one under API keys on the Connect page of your [Maglev dashboard](https://app.maglev.sh/ui/setup/keys) and send it as a header:

```
Authorization: Bearer <your Maglev API key>
```

### Let your agent set it up

Ask your agent to read https://maglev.sh/skill.md. It has setup steps for many more agents, including Gemini CLI, OpenCode, Antigravity and hosted agents that sign in with a code.

## Pricing

Each tool has its own price per call, shown by `find_tools` and on the [pricing page](https://maglev.sh/pricing). You pay from a prepaid Maglev balance, within spend limits you set. Failed calls cost nothing.

## Support

Use Send feedback in your [Maglev dashboard](https://app.maglev.sh/ui/feedback), or email hi@maglev.sh.
