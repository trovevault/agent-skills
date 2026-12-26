---
name: portugal-supermarket-prices
description: Scrape current product and promotional prices from Continente, Auchan, and Pingo Doce in one normalized dataset.
---

# Portugal Supermarket Prices Scraper (`trovevault/portugal-supermarket-prices`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/portugal-supermarket-prices?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=portugal-supermarket-prices  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/portugal-supermarket-prices`

## When to use this skill
Use `trovevault/portugal-supermarket-prices` whenever a user or agent needs to:
- Scrape current product and promotional prices from Continente, Auchan, and Pingo Doce in one normalized dataset.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-portugal-supermarket-prices": {
      "url": "https://mcp.apify.com/?actors=trovevault/portugal-supermarket-prices"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~portugal-supermarket-prices/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
