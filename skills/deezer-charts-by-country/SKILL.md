---
name: deezer-charts-by-country
description: Export the official Deezer Top 100 chart for 70+ countries and worldwide, with ISRC codes, Deezer track IDs, popularity scores, audio previews and rank movement between runs.
---

# Deezer Top Charts by Country (`trovevault/deezer-charts-by-country`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/deezer-charts-by-country?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=deezer-charts-by-country  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/deezer-charts-by-country`

## When to use this skill
Use `trovevault/deezer-charts-by-country` whenever a user or agent needs to:
- Export the official Deezer Top 100 chart for 70+ countries and worldwide, with ISRC codes, Deezer track IDs, popularity scores, audio previews and rank movement between runs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-deezer-charts-by-country": {
      "url": "https://mcp.apify.com/?actors=trovevault/deezer-charts-by-country"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~deezer-charts-by-country/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
