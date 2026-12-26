---
name: takealot-product-scraper
description: Extract Takealot.com products, ZAR prices, original prices, brands, star ratings, review counts, stock availability, and images by keyword or direct URL. Export to JSON, CSV, Excel, or API.
---

# Takealot Product Scraper (`trovevault/takealot-product-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/takealot-product-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=takealot-product-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/takealot-product-scraper`

## When to use this skill
Use `trovevault/takealot-product-scraper` whenever a user or agent needs to:
- Extract Takealot.com products, ZAR prices, original prices, brands, star ratings, review counts, stock availability, and images by keyword or direct URL. Export to JSON, CSV, Excel, or API.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-takealot-product-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/takealot-product-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~takealot-product-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
