---
name: shopify-products-scraper
description: Scrape full catalogues from specific Shopify stores or search across millions of Shopify stores globally by keyword with no API keys or proxies. Extract prices, real inventory counts when public, variant IDs, SKUs, barcodes/GTINs, options, weights, images, SEO, and metafields.
---

# Shopify Products Scraper (`trovevault/shopify-products-scraper`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/shopify-products-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=shopify-products-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/shopify-products-scraper`

## When to use this skill
Use `trovevault/shopify-products-scraper` whenever a user or agent needs to:
- Scrape full catalogues from specific Shopify stores or search across millions of Shopify stores globally by keyword with no API keys or proxies. Extract prices, real inventory counts when public, variant IDs, SKUs, barcodes/GTINs, options, weights, images, SEO, and metafields.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-shopify-products-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/shopify-products-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~shopify-products-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
