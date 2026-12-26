---
name: mobile-apps-reviews-downloads-data-scraper
description: Extracts mobile app reviews, ratings, installs, metadata, versions, sentiment, themes, and competitor signals. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Mobile Apps Reviews, Downloads and Data (`trovevault/mobile-apps-reviews-downloads-data-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/mobile-apps-reviews-downloads-data-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mobile-apps-reviews-downloads-data-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/mobile-apps-reviews-downloads-data-scraper`

## When to use this skill
Use `trovevault/mobile-apps-reviews-downloads-data-scraper` whenever a user or agent needs to:
- Extracts mobile app reviews, ratings, installs, metadata, versions, sentiment, themes, and competitor signals. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-mobile-apps-reviews-downloads-data-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/mobile-apps-reviews-downloads-data-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~mobile-apps-reviews-downloads-data-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
