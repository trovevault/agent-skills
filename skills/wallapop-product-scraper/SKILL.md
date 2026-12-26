---
name: wallapop-product-scraper
description: Extract Wallapop listings, prices, coordinates, shipping flags, images, and seller info across Spain, Italy, Portugal, UK, and France by keyword or direct URL. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Wallapop Product Scraper (`trovevault/wallapop-product-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/wallapop-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=wallapop-product-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/wallapop-product-scraper`

## When to use this skill
Use `trovevault/wallapop-product-scraper` whenever a user or agent needs to:
- Extract Wallapop listings, prices, coordinates, shipping flags, images, and seller info across Spain, Italy, Portugal, UK, and France by keyword or direct URL. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-wallapop-product-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/wallapop-product-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~wallapop-product-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
