---
name: olx-portugal-property-scraper
description: Discover public OLX Portugal property listings by location, operation, and property type. Extract prices, areas, rooms, features, images, and URLs.
---

# OLX Portugal Property Scraper (`trovevault/olx-portugal-property-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/olx-portugal-property-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=olx-portugal-property-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/olx-portugal-property-scraper`

## When to use this skill
Use `trovevault/olx-portugal-property-scraper` whenever a user or agent needs to:
- Discover public OLX Portugal property listings by location, operation, and property type. Extract prices, areas, rooms, features, images, and URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-olx-portugal-property-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/olx-portugal-property-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~olx-portugal-property-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
