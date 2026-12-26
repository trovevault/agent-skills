---
name: rightmove-property-discovery-scraper
description: Discover public Rightmove property listings by location, sale or rent, and property type. Extract prices, descriptions, areas, rooms, images, agents, and URLs.
---

# Rightmove Property Discovery Scraper (`trovevault/rightmove-property-discovery-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/rightmove-property-discovery-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=rightmove-property-discovery-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/rightmove-property-discovery-scraper`

## When to use this skill
Use `trovevault/rightmove-property-discovery-scraper` whenever a user or agent needs to:
- Discover public Rightmove property listings by location, sale or rent, and property type. Extract prices, descriptions, areas, rooms, images, agents, and URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-rightmove-property-discovery-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/rightmove-property-discovery-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~rightmove-property-discovery-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
