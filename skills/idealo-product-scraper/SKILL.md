---
name: idealo-product-scraper
description: Extract Idealo product listings, prices, offer counts, brands, categories, ratings, and images across 6 European Idealo marketplaces by keyword or direct URL.
---

# Idealo Product Scraper (`trovevault/idealo-product-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/idealo-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=idealo-product-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/idealo-product-scraper`

## When to use this skill
Use `trovevault/idealo-product-scraper` whenever a user or agent needs to:
- Extract Idealo product listings, prices, offer counts, brands, categories, ratings, and images across 6 European Idealo marketplaces by keyword or direct URL.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-idealo-product-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/idealo-product-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~idealo-product-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
