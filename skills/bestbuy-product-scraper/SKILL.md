---
name: bestbuy-product-scraper
description: Extract Best Buy Canada product listings, regular and sale prices, promotions, customer ratings, SKUs, and images by keyword or direct URL.
---

# Best Buy Product Scraper (`trovevault/bestbuy-product-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/bestbuy-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=bestbuy-product-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/bestbuy-product-scraper`

## When to use this skill
Use `trovevault/bestbuy-product-scraper` whenever a user or agent needs to:
- Extract Best Buy Canada product listings, regular and sale prices, promotions, customer ratings, SKUs, and images by keyword or direct URL.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-bestbuy-product-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/bestbuy-product-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~bestbuy-product-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
