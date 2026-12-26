---
name: kleinanzeigen-product-scraper
description: Extract Kleinanzeigen.de classifieds listings, EUR prices, VB negotiable flags, shipping badges, locations, images, and seller info by keyword or direct URL. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Kleinanzeigen Product Scraper (`trovevault/kleinanzeigen-product-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/kleinanzeigen-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=kleinanzeigen-product-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/kleinanzeigen-product-scraper`

## When to use this skill
Use `trovevault/kleinanzeigen-product-scraper` whenever a user or agent needs to:
- Extract Kleinanzeigen.de classifieds listings, EUR prices, VB negotiable flags, shipping badges, locations, images, and seller info by keyword or direct URL. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-kleinanzeigen-product-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/kleinanzeigen-product-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~kleinanzeigen-product-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
