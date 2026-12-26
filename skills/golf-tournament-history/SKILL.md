---
name: golf-tournament-history
description: Get the tournament history of any professional golfer: date, tournament, tour, finishing position, score to par, total strokes, round scores and made or missed cut. Built for AI agents, bettors and analysts.
---

# Golf Tournament History: PGA, LPGA, DP World & LIV Results (`trovevault/golf-tournament-history`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/golf-tournament-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=golf-tournament-history  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/golf-tournament-history`

## When to use this skill
Use `trovevault/golf-tournament-history` whenever a user or agent needs to:
- Get the tournament history of any professional golfer: date, tournament, tour, finishing position, score to par, total strokes, round scores and made or missed cut. Built for AI agents, bettors and analysts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-golf-tournament-history": {
      "url": "https://mcp.apify.com/?actors=trovevault/golf-tournament-history"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~golf-tournament-history/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
