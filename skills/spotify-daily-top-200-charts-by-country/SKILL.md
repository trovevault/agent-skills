---
name: spotify-daily-top-200-charts-by-country
description: Export Spotify Daily & Weekly Top 200 chart rows across 70+ countries with ranks, movement, daily/weekly/total streams, new-entry flags, and optional track metadata enrichment.
---

# Spotify Top 200 Charts Scraper (`trovevault/spotify-daily-top-200-charts-by-country`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/spotify-daily-top-200-charts-by-country?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=spotify-daily-top-200-charts-by-country  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/spotify-daily-top-200-charts-by-country`

## When to use this skill
Use `trovevault/spotify-daily-top-200-charts-by-country` whenever a user or agent needs to:
- Export Spotify Daily & Weekly Top 200 chart rows across 70+ countries with ranks, movement, daily/weekly/total streams, new-entry flags, and optional track metadata enrichment.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-spotify-daily-top-200-charts-by-country": {
      "url": "https://mcp.apify.com/?actors=trovevault/spotify-daily-top-200-charts-by-country"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~spotify-daily-top-200-charts-by-country/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
