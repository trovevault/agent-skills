---
name: club-world-cup-results-tables
description: Extracts Club World Cup fixtures, results, scores, clubs, stages, and tables for supported editions.
---

# Club World Cup Results & Tables (`trovevault/club-world-cup-results-tables`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/club-world-cup-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=club-world-cup-results-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/club-world-cup-results-tables`

## When to use this skill
Use `trovevault/club-world-cup-results-tables` whenever a user or agent needs to:
- Extracts Club World Cup fixtures, results, scores, clubs, stages, and tables for supported editions.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-club-world-cup-results-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/club-world-cup-results-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~club-world-cup-results-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
