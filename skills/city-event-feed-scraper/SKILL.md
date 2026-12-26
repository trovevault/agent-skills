---
name: city-event-feed-scraper
description: Scrape upcoming events across any city simultaneously, no API key, no registration, no credit card. Returns event schedules, venue data, ticket price ranges, and demand signals in structured JSON ready to feed hotel revenue management systems, hospitality workflows, and transport planning tools.
---

# City Event Feed Scraper (`trovevault/city-event-feed-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/city-event-feed-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=city-event-feed-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/city-event-feed-scraper`

## When to use this skill
Use `trovevault/city-event-feed-scraper` whenever a user or agent needs to:
- Scrape upcoming events across any city simultaneously, no API key, no registration, no credit card. Returns event schedules, venue data, ticket price ranges, and demand signals in structured JSON ready to feed hotel revenue management systems, hospitality workflows, and transport planning tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-city-event-feed-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/city-event-feed-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~city-event-feed-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
