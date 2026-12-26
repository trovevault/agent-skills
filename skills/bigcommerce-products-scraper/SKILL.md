---
name: bigcommerce-products-scraper
description: Use this actor to extract public BigCommerce catalog data without building a custom integration. It uses public sitemaps and storefront HTML to normalize titles, prices, stock signals, SKUs, images, categories, and product URLs for price monitoring, competitor analysis, and market research.
---

# BigCommerce Products Scraper (`trovevault/bigcommerce-products-scraper`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/bigcommerce-products-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=bigcommerce-products-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/bigcommerce-products-scraper`

## When to use this skill
Use `trovevault/bigcommerce-products-scraper` whenever a user or agent needs to:
- Use this actor to extract public BigCommerce catalog data without building a custom integration. It uses public sitemaps and storefront HTML to normalize titles, prices, stock signals, SKUs, images, categories, and product URLs for price monitoring, competitor analysis, and market research.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-bigcommerce-products-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/bigcommerce-products-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~bigcommerce-products-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
