---
name: nhl-game-log
description: Get NHL game logs for any hockey player or team: date, opponent, home or away, result, score and per-game stats such as goals, assists, shots and time on ice. Built for AI agents, bettors and analysts.
---

# NHL Game Log: Player & Team Match History (`trovevault/nhl-game-log`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/nhl-game-log?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=nhl-game-log  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/nhl-game-log`

## When to use this skill
Use `trovevault/nhl-game-log` whenever a user or agent needs to:
- Get NHL game logs for any hockey player or team: date, opponent, home or away, result, score and per-game stats such as goals, assists, shots and time on ice. Built for AI agents, bettors and analysts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-nhl-game-log": {
      "url": "https://mcp.apify.com/?actors=trovevault/nhl-game-log"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~nhl-game-log/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
