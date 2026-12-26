---
name: casa-sapo-property-discovery-scraper
description: Discover public CASA SAPO property listings by location, operation, and property type. Extract prices, areas, rooms, seller labels, images, and listing URLs.
---

# CASA SAPO Property Discovery Scraper (`trovevault/casa-sapo-property-discovery-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/casa-sapo-property-discovery-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=casa-sapo-property-discovery-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/casa-sapo-property-discovery-scraper`

## When to use this skill
Use `trovevault/casa-sapo-property-discovery-scraper` whenever a user or agent needs to:
- Discover public CASA SAPO property listings by location, operation, and property type. Extract prices, areas, rooms, seller labels, images, and listing URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-casa-sapo-property-discovery-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/casa-sapo-property-discovery-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~casa-sapo-property-discovery-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
