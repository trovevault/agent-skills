---
name: german-football-results-tables
description: Extracts German football matches, scores, scorers, standings, teams, points, and rounds. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# German Football Results & Tables (`trovevault/german-football-results-tables`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/german-football-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=german-football-results-tables  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/german-football-results-tables`

## When to use this skill
Use `trovevault/german-football-results-tables` whenever a user or agent needs to:
- Extracts German football matches, scores, scorers, standings, teams, points, and rounds. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-german-football-results-tables": {
      "url": "https://mcp.apify.com/?actors=trovevault/german-football-results-tables"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~german-football-results-tables/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
