---
name: world-cup-results-tables
description: Extracts World Cup fixtures, results, scores, teams, groups, venues, and tables. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# World Cup Results & Tables (`trovevault/world-cup-results-tables`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/world-cup-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=world-cup-results-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/world-cup-results-tables`

## When to use this skill
Use `trovevault/world-cup-results-tables` whenever a user or agent needs to:
- Extracts World Cup fixtures, results, scores, teams, groups, venues, and tables. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-world-cup-results-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/world-cup-results-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~world-cup-results-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
