---
name: mlb-game-log
description: Get MLB game logs for any baseball player or team: date, opponent, home or away, result, score and per-game stats for hitters and pitchers. Built for AI agents, bettors and analysts.
---

# MLB Game Log: Player & Team Match History (`trovevault/mlb-game-log`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/mlb-game-log?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mlb-game-log  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/mlb-game-log`

## When to use this skill
Use `trovevault/mlb-game-log` whenever a user or agent needs to:
- Get MLB game logs for any baseball player or team: date, opponent, home or away, result, score and per-game stats for hitters and pitchers. Built for AI agents, bettors and analysts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-mlb-game-log": {
      "url": "https://mcp.apify.com/?actors=trovevault/mlb-game-log"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~mlb-game-log/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
