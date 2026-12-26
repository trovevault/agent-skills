---
name: professional-cycling-results-classifications
description: Returns cycling race winners, stage results, GC, points, mountains, youth, and team classifications. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Professional Cycling Results & Classifications (`trovevault/professional-cycling-results-classifications`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/professional-cycling-results-classifications?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=professional-cycling-results-classifications  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/professional-cycling-results-classifications`

## When to use this skill
Use `trovevault/professional-cycling-results-classifications` whenever a user or agent needs to:
- Returns cycling race winners, stage results, GC, points, mountains, youth, and team classifications. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-professional-cycling-results-classifications": {
      "url": "https://mcp.apify.com/?actors=trovevault/professional-cycling-results-classifications"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~professional-cycling-results-classifications/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
