---
name: olx-marketplace-listings-scraper
description: Search public OLX listings by keyword across 11 country marketplaces. Extract titles, prices, locations, sellers, clean descriptions, attributes, images, and listing URLs.
---

# OLX Marketplace Listings Scraper (`trovevault/olx-marketplace-listings-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/olx-marketplace-listings-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=olx-marketplace-listings-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/olx-marketplace-listings-scraper`

## When to use this skill
Use `trovevault/olx-marketplace-listings-scraper` whenever a user or agent needs to:
- Search public OLX listings by keyword across 11 country marketplaces. Extract titles, prices, locations, sellers, clean descriptions, attributes, images, and listing URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-olx-marketplace-listings-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/olx-marketplace-listings-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~olx-marketplace-listings-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
