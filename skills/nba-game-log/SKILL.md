---
name: nba-game-log
description: Get NBA game logs for any player or team: date, opponent, home or away, result, score and per-game box score stats such as points, rebounds and assists. Built for AI agents and analysts.
---

# NBA Game Log: Player & Team Match History (`trovevault/nba-game-log`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/nba-game-log?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=nba-game-log  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/nba-game-log`

## When to use this skill
Use `trovevault/nba-game-log` whenever a user or agent needs to:
- Get NBA game logs for any player or team: date, opponent, home or away, result, score and per-game box score stats such as points, rebounds and assists. Built for AI agents and analysts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-nba-game-log": {
      "url": "https://mcp.apify.com/?actors=trovevault/nba-game-log"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~nba-game-log/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
