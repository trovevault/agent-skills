---
name: encar-scraper
description: Extract Encar.com Korean used car listings, KRW prices, make, model, badge, year, mileage, fuel type, location, and images by keyword or direct URL.
---

# Encar Scraper (`trovevault/encar-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/encar-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=encar-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/encar-scraper`

## When to use this skill
Use `trovevault/encar-scraper` whenever a user or agent needs to:
- Extract Encar.com Korean used car listings, KRW prices, make, model, badge, year, mileage, fuel type, location, and images by keyword or direct URL.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-encar-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/encar-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~encar-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
