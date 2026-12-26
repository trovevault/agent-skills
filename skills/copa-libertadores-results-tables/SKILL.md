---
name: copa-libertadores-results-tables
description: Extracts Copa Libertadores fixtures, results, scores, clubs, group-stage standings, and knockout matches.
---

# Copa Libertadores Results & Tables (`trovevault/copa-libertadores-results-tables`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/copa-libertadores-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=copa-libertadores-results-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/copa-libertadores-results-tables`

## When to use this skill
Use `trovevault/copa-libertadores-results-tables` whenever a user or agent needs to:
- Extracts Copa Libertadores fixtures, results, scores, clubs, group-stage standings, and knockout matches.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-copa-libertadores-results-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/copa-libertadores-results-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~copa-libertadores-results-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
