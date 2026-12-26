---
name: gumtree-product-scraper
description: Extract Gumtree UK classifieds listings, GBP prices, descriptions, locations, and images by keyword or direct URL. Export structured datasets to JSON, CSV, Excel, or API.
---

# Gumtree Product Scraper (`trovevault/gumtree-product-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/gumtree-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=gumtree-product-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/gumtree-product-scraper`

## When to use this skill
Use `trovevault/gumtree-product-scraper` whenever a user or agent needs to:
- Extract Gumtree UK classifieds listings, GBP prices, descriptions, locations, and images by keyword or direct URL. Export structured datasets to JSON, CSV, Excel, or API.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-gumtree-product-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/gumtree-product-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~gumtree-product-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
