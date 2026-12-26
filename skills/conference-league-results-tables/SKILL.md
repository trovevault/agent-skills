---
name: conference-league-results-tables
description: Extracts UEFA Conference League fixtures, results, scores, clubs, league-phase standings, and knockout matches.
---

# Conference League Results & Tables (`trovevault/conference-league-results-tables`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/conference-league-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=conference-league-results-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/conference-league-results-tables`

## When to use this skill
Use `trovevault/conference-league-results-tables` whenever a user or agent needs to:
- Extracts UEFA Conference League fixtures, results, scores, clubs, league-phase standings, and knockout matches.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-conference-league-results-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/conference-league-results-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~conference-league-results-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
