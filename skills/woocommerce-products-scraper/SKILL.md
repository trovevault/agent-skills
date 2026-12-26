---
name: woocommerce-products-scraper
description: Scrape products from WooCommerce stores, category URLs, or product URLs without login or API keys. Extract prices, sale prices, images, ratings, stock status, variations, categories, and tags.
---

# WooCommerce Products Scraper (`trovevault/woocommerce-products-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/woocommerce-products-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=woocommerce-products-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/woocommerce-products-scraper`

## When to use this skill
Use `trovevault/woocommerce-products-scraper` whenever a user or agent needs to:
- Scrape products from WooCommerce stores, category URLs, or product URLs without login or API keys. Extract prices, sale prices, images, ratings, stock status, variations, categories, and tags.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-woocommerce-products-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/woocommerce-products-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~woocommerce-products-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
