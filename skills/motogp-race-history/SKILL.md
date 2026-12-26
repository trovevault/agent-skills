---
name: motogp-race-history
description: Get the race history of any MotoGP, Moto2 or Moto3 rider: date, Grand Prix, circuit, race or sprint, finishing position, points, laps, gap and team. Built for AI agents, bettors and analysts.
---

# MotoGP Race History: Rider Results incl. Sprints (`trovevault/motogp-race-history`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/motogp-race-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=motogp-race-history  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/motogp-race-history`

## When to use this skill
Use `trovevault/motogp-race-history` whenever a user or agent needs to:
- Get the race history of any MotoGP, Moto2 or Moto3 rider: date, Grand Prix, circuit, race or sprint, finishing position, points, laps, gap and team. Built for AI agents, bettors and analysts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-motogp-race-history": {
      "url": "https://mcp.apify.com/?actors=trovevault/motogp-race-history"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~motogp-race-history/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
