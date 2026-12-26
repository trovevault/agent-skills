---
name: giro-ditalia-stage-classification-tables
description: Returns Giro d'Italia stage results and stage-by-stage GC, points, mountains, young rider, and team standings.
---

# Giro d'Italia Stage & Classification Tables (`trovevault/giro-ditalia-stage-classification-tables`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/giro-ditalia-stage-classification-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=giro-ditalia-stage-classification-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/giro-ditalia-stage-classification-tables`

## When to use this skill
Use `trovevault/giro-ditalia-stage-classification-tables` whenever a user or agent needs to:
- Returns Giro d'Italia stage results and stage-by-stage GC, points, mountains, young rider, and team standings.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-giro-ditalia-stage-classification-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/giro-ditalia-stage-classification-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~giro-ditalia-stage-classification-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
