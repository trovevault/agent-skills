---
name: instacart-scraper
description: Extract Instacart.com grocery product listings, USD prices, sizes, brands, retailer names, and images by keyword or direct URL.
---

# Instacart Scraper (`trovevault/instacart-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/instacart-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=instacart-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/instacart-scraper`

## When to use this skill
Use `trovevault/instacart-scraper` whenever a user or agent needs to:
- Extract Instacart.com grocery product listings, USD prices, sizes, brands, retailer names, and images by keyword or direct URL.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-instacart-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/instacart-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~instacart-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
