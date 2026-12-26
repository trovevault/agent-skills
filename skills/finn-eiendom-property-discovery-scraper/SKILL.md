---
name: finn-eiendom-property-discovery-scraper
description: Discover public FINN Eiendom property listings by location, sale or rent, and property type. Extract prices, descriptions, areas, rooms, images, agents, and URLs.
---

# FINN Eiendom Property Discovery Scraper (`trovevault/finn-eiendom-property-discovery-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/finn-eiendom-property-discovery-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=finn-eiendom-property-discovery-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/finn-eiendom-property-discovery-scraper`

## When to use this skill
Use `trovevault/finn-eiendom-property-discovery-scraper` whenever a user or agent needs to:
- Discover public FINN Eiendom property listings by location, sale or rent, and property type. Extract prices, descriptions, areas, rooms, images, agents, and URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-finn-eiendom-property-discovery-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/finn-eiendom-property-discovery-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~finn-eiendom-property-discovery-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
