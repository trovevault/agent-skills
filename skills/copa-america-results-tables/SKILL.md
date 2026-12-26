---
name: copa-america-results-tables
description: Extracts Copa America fixtures, results, scores, teams, groups, venues, and tables for supported editions.
---

# Copa America Results & Tables (`trovevault/copa-america-results-tables`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/copa-america-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=copa-america-results-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/copa-america-results-tables`

## When to use this skill
Use `trovevault/copa-america-results-tables` whenever a user or agent needs to:
- Extracts Copa America fixtures, results, scores, teams, groups, venues, and tables for supported editions.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-copa-america-results-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/copa-america-results-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~copa-america-results-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
