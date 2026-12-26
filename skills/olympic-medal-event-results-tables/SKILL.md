---
name: olympic-medal-event-results-tables
description: Returns Olympic medal tables, event podiums, sport medal tables, and country event medal breakdowns.
---

# Olympic Medal & Event Results Tables (`trovevault/olympic-medal-event-results-tables`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/olympic-medal-event-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=olympic-medal-event-results-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/olympic-medal-event-results-tables`

## When to use this skill
Use `trovevault/olympic-medal-event-results-tables` whenever a user or agent needs to:
- Returns Olympic medal tables, event podiums, sport medal tables, and country event medal breakdowns.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-olympic-medal-event-results-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/olympic-medal-event-results-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~olympic-medal-event-results-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
