---
name: prestashop-products-scraper
description: Use this actor to collect public PrestaShop catalog data without a webservice key. It discovers product pages through sitemaps and storefront HTML, then normalizes titles, prices, stock signals, SKUs, images, categories, or product URLs for price monitoring, competitor analysis, and market research.
---

# PrestaShop Products Scraper (`trovevault/prestashop-products-scraper`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/prestashop-products-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=prestashop-products-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/prestashop-products-scraper`

## When to use this skill
Use `trovevault/prestashop-products-scraper` whenever a user or agent needs to:
- Use this actor to collect public PrestaShop catalog data without a webservice key. It discovers product pages through sitemaps and storefront HTML, then normalizes titles, prices, stock signals, SKUs, images, categories, or product URLs for price monitoring, competitor analysis, and market research.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-prestashop-products-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/prestashop-products-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~prestashop-products-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
