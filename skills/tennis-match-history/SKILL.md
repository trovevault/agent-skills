---
name: tennis-match-history
description: Get the match history of any ATP or WTA tennis player: date, tournament, round, opponent, seeds, result and set-by-set score with tiebreaks. Built for AI agents, bettors and analysts.
---

# Tennis Match History: ATP & WTA Player Results (`trovevault/tennis-match-history`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/tennis-match-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=tennis-match-history  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/tennis-match-history`

## When to use this skill
Use `trovevault/tennis-match-history` whenever a user or agent needs to:
- Get the match history of any ATP or WTA tennis player: date, tournament, round, opponent, seeds, result and set-by-set score with tiebreaks. Built for AI agents, bettors and analysts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-tennis-match-history": {
      "url": "https://mcp.apify.com/?actors=trovevault/tennis-match-history"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~tennis-match-history/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
