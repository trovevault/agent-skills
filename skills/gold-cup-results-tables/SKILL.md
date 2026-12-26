---
name: gold-cup-results-tables
description: Extracts CONCACAF Gold Cup fixtures, results, scores, teams, groups, and tables for supported editions.
---

# Gold Cup Results & Tables (`trovevault/gold-cup-results-tables`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/gold-cup-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=gold-cup-results-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/gold-cup-results-tables`

## When to use this skill
Use `trovevault/gold-cup-results-tables` whenever a user or agent needs to:
- Extracts CONCACAF Gold Cup fixtures, results, scores, teams, groups, and tables for supported editions.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-gold-cup-results-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/gold-cup-results-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~gold-cup-results-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
