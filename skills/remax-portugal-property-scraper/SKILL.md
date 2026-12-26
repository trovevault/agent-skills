---
name: remax-portugal-property-scraper
description: Discover public RE/MAX Portugal property listings by location, operation, and property type. Extract prices, areas, rooms, features, images, and URLs.
---

# RE/MAX Portugal Property Scraper (`trovevault/remax-portugal-property-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/remax-portugal-property-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=remax-portugal-property-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/remax-portugal-property-scraper`

## When to use this skill
Use `trovevault/remax-portugal-property-scraper` whenever a user or agent needs to:
- Discover public RE/MAX Portugal property listings by location, operation, and property type. Extract prices, areas, rooms, features, images, and URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-remax-portugal-property-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/remax-portugal-property-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~remax-portugal-property-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
