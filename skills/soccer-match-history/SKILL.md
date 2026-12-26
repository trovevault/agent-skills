---
name: soccer-match-history
description: Get football (soccer) match history for any player or club: date, competition, opponent, home or away, result, score and per-match player stats such as goals, assists and shots. Built for AI agents and analysts.
---

# Football (Soccer) Match History: Player & Team Results (`trovevault/soccer-match-history`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/soccer-match-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=soccer-match-history  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/soccer-match-history`

## When to use this skill
Use `trovevault/soccer-match-history` whenever a user or agent needs to:
- Get football (soccer) match history for any player or club: date, competition, opponent, home or away, result, score and per-match player stats such as goals, assists and shots. Built for AI agents and analysts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-soccer-match-history": {
      "url": "https://mcp.apify.com/?actors=trovevault/soccer-match-history"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~soccer-match-history/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
