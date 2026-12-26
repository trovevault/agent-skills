---
name: redfin-property-discovery-scraper
description: Discover public Redfin sale listings by location and property type. Extract descriptions, prices, areas, rooms, features, images, brokers, and URLs.
---

# Redfin Property Discovery Scraper (`trovevault/redfin-property-discovery-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/redfin-property-discovery-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=redfin-property-discovery-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/redfin-property-discovery-scraper`

## When to use this skill
Use `trovevault/redfin-property-discovery-scraper` whenever a user or agent needs to:
- Discover public Redfin sale listings by location and property type. Extract descriptions, prices, areas, rooms, features, images, brokers, and URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-redfin-property-discovery-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/redfin-property-discovery-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~redfin-property-discovery-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
