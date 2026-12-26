---
name: ufc-mma-fight-history
description: Get the fight history of any UFC or MMA fighter: date, event, opponent, weight class, result, method, round and time. Built for AI agents, bettors and analysts.
---

# UFC & MMA Fight History: Fighter Records & Results (`trovevault/ufc-mma-fight-history`)

> **Vertical:** Agent-to-Agent & MCP Infrastructure  
> **Apify Store:** https://apify.com/trovevault/ufc-mma-fight-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ufc-mma-fight-history  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/ufc-mma-fight-history`

## When to use this skill
Use `trovevault/ufc-mma-fight-history` whenever a user or agent needs to:
- Get the fight history of any UFC or MMA fighter: date, event, opponent, weight class, result, method, round and time. Built for AI agents, bettors and analysts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-ufc-mma-fight-history": {
      "url": "https://mcp.apify.com/?actors=trovevault/ufc-mma-fight-history"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ufc-mma-fight-history/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
