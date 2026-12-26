---
name: vuelta-a-espana-stage-classification-tables
description: Returns Vuelta a Espana stage results and stage-by-stage GC, points, mountains, young rider, and team standings.
---

# Vuelta a Espana Stage & Classification Tables (`trovevault/vuelta-a-espana-stage-classification-tables`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/vuelta-a-espana-stage-classification-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=vuelta-a-espana-stage-classification-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/vuelta-a-espana-stage-classification-tables`

## When to use this skill
Use `trovevault/vuelta-a-espana-stage-classification-tables` whenever a user or agent needs to:
- Returns Vuelta a Espana stage results and stage-by-stage GC, points, mountains, young rider, and team standings.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-vuelta-a-espana-stage-classification-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/vuelta-a-espana-stage-classification-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~vuelta-a-espana-stage-classification-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
