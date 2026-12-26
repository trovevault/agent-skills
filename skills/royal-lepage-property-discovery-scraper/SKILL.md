---
name: royal-lepage-property-discovery-scraper
description: Discover public Royal LePage listings by location, sale or rent, and property type. Extract prices, descriptions, rooms, images, agents, and URLs.
---

# Royal LePage Property Discovery Scraper (`trovevault/royal-lepage-property-discovery-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/royal-lepage-property-discovery-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=royal-lepage-property-discovery-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/royal-lepage-property-discovery-scraper`

## When to use this skill
Use `trovevault/royal-lepage-property-discovery-scraper` whenever a user or agent needs to:
- Discover public Royal LePage listings by location, sale or rent, and property type. Extract prices, descriptions, rooms, images, agents, and URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-royal-lepage-property-discovery-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/royal-lepage-property-discovery-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~royal-lepage-property-discovery-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
