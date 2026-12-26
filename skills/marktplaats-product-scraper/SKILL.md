---
name: marktplaats-product-scraper
description: Extract Marktplaats.nl product listings, EUR prices, descriptions, cities, seller verification, attributes, and images by keyword or direct URL. Export data to JSON, CSV, or Excel, or run via API.
---

# Marktplaats Product Scraper (`trovevault/marktplaats-product-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/marktplaats-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=marktplaats-product-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/marktplaats-product-scraper`

## When to use this skill
Use `trovevault/marktplaats-product-scraper` whenever a user or agent needs to:
- Extract Marktplaats.nl product listings, EUR prices, descriptions, cities, seller verification, attributes, and images by keyword or direct URL. Export data to JSON, CSV, or Excel, or run via API.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-marktplaats-product-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/marktplaats-product-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~marktplaats-product-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
