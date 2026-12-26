---
name: auchan-portugal-prices
description: Scrape current Auchan Portugal product prices, promotions, brands, package sizes, unit prices, images, and URLs.
---

# Auchan Portugal Prices Scraper (`trovevault/auchan-portugal-prices`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/auchan-portugal-prices?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=auchan-portugal-prices  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/auchan-portugal-prices`

## When to use this skill
Use `trovevault/auchan-portugal-prices` whenever a user or agent needs to:
- Scrape current Auchan Portugal product prices, promotions, brands, package sizes, unit prices, images, and URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-auchan-portugal-prices": {
      "url": "https://mcp.apify.com/?actors=trovevault/auchan-portugal-prices"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~auchan-portugal-prices/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
