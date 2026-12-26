---
name: era-portugal-property-scraper
description: Discover public ERA Portugal property listings by location, operation, and property type. Extract prices, areas, rooms, features, images, and URLs.
---

# ERA Portugal Property Scraper (`trovevault/era-portugal-property-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/era-portugal-property-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=era-portugal-property-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/era-portugal-property-scraper`

## When to use this skill
Use `trovevault/era-portugal-property-scraper` whenever a user or agent needs to:
- Discover public ERA Portugal property listings by location, operation, and property type. Extract prices, areas, rooms, features, images, and URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-era-portugal-property-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/era-portugal-property-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~era-portugal-property-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
