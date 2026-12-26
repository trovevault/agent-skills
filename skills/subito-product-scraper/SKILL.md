---
name: subito-product-scraper
description: Extract Subito.it product listings, EUR prices, images, Italian regions, TuttoSubito shipping flags, and seller details by keyword or direct URL. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Subito.it Product Scraper (`trovevault/subito-product-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/subito-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=subito-product-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/subito-product-scraper`

## When to use this skill
Use `trovevault/subito-product-scraper` whenever a user or agent needs to:
- Extract Subito.it product listings, EUR prices, images, Italian regions, TuttoSubito shipping flags, and seller details by keyword or direct URL. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-subito-product-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/subito-product-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~subito-product-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
