---
name: champions-league-results-tables
description: Extracts UEFA Champions League fixtures, results, scores, clubs, league-phase standings, and knockout matches.
---

# Champions League Results & Tables (`trovevault/champions-league-results-tables`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/champions-league-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=champions-league-results-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/champions-league-results-tables`

## When to use this skill
Use `trovevault/champions-league-results-tables` whenever a user or agent needs to:
- Extracts UEFA Champions League fixtures, results, scores, clubs, league-phase standings, and knockout matches.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-champions-league-results-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/champions-league-results-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~champions-league-results-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
