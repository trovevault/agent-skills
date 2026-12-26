---
name: tour-de-france-stage-classification-tables
description: Returns Tour de France stage results and stage-by-stage GC, points, mountains, young rider, and team standings.
---

# Tour de France Stage & Classification Tables (`trovevault/tour-de-france-stage-classification-tables`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/tour-de-france-stage-classification-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=tour-de-france-stage-classification-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/tour-de-france-stage-classification-tables`

## When to use this skill
Use `trovevault/tour-de-france-stage-classification-tables` whenever a user or agent needs to:
- Returns Tour de France stage results and stage-by-stage GC, points, mountains, young rider, and team standings.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-tour-de-france-stage-classification-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/tour-de-france-stage-classification-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~tour-de-france-stage-classification-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
