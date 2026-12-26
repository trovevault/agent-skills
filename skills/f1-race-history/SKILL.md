---
name: f1-race-history
description: Get the Grand Prix history of any Formula 1 driver or team: date, race, circuit, grid, finishing position, points, laps and status. Built for AI agents, bettors and analysts.
---

# Formula 1 Race History: Driver & Team Results (`trovevault/f1-race-history`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/f1-race-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=f1-race-history  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/f1-race-history`

## When to use this skill
Use `trovevault/f1-race-history` whenever a user or agent needs to:
- Get the Grand Prix history of any Formula 1 driver or team: date, race, circuit, grid, finishing position, points, laps and status. Built for AI agents, bettors and analysts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-f1-race-history": {
      "url": "https://mcp.apify.com/?actors=trovevault/f1-race-history"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~f1-race-history/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
