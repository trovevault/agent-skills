---
name: shazam-charts-by-country-city
description: Export Shazam Top 200 charts for 70 countries and the world, Top 50 charts for 175 cities and genre charts, with rank movement, new entries and peak positions to spot songs people discover before streaming charts.
---

# Shazam Charts Scraper by Country, City & Genre (`trovevault/shazam-charts-by-country-city`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/shazam-charts-by-country-city?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=shazam-charts-by-country-city  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/shazam-charts-by-country-city`

## When to use this skill
Use `trovevault/shazam-charts-by-country-city` whenever a user or agent needs to:
- Export Shazam Top 200 charts for 70 countries and the world, Top 50 charts for 175 cities and genre charts, with rank movement, new entries and peak positions to spot songs people discover before streaming charts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-shazam-charts-by-country-city": {
      "url": "https://mcp.apify.com/?actors=trovevault/shazam-charts-by-country-city"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~shazam-charts-by-country-city/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
