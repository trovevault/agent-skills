---
name: nfl-game-log
description: Get NFL game logs for any player or team: date, opponent, home or away, result, score and per-game stats such as passing, rushing and receiving yards. Built for AI agents and analysts.
---

# NFL Game Log: Player & Team Match History (`trovevault/nfl-game-log`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/nfl-game-log?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=nfl-game-log  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/nfl-game-log`

## When to use this skill
Use `trovevault/nfl-game-log` whenever a user or agent needs to:
- Get NFL game logs for any player or team: date, opponent, home or away, result, score and per-game stats such as passing, rushing and receiving yards. Built for AI agents and analysts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-nfl-game-log": {
      "url": "https://mcp.apify.com/?actors=trovevault/nfl-game-log"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~nfl-game-log/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
