---
name: pingo-doce-portugal-prices
description: Scrape current Pingo Doce Portugal product prices, promotions, brands, package sizes, unit prices, images, and URLs.
---

# Pingo Doce Portugal Prices Scraper (`trovevault/pingo-doce-portugal-prices`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/pingo-doce-portugal-prices?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=pingo-doce-portugal-prices  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/pingo-doce-portugal-prices`

## When to use this skill
Use `trovevault/pingo-doce-portugal-prices` whenever a user or agent needs to:
- Scrape current Pingo Doce Portugal product prices, promotions, brands, package sizes, unit prices, images, and URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-pingo-doce-portugal-prices": {
      "url": "https://mcp.apify.com/?actors=trovevault/pingo-doce-portugal-prices"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~pingo-doce-portugal-prices/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
