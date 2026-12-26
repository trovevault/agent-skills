---
name: swiggy-scraper
description: Extract Swiggy restaurant listings, cuisines, INR cost for two, ratings, delivery times, locality, and images across Indian cities by keyword or direct URL.
---

# Swiggy Scraper (`trovevault/swiggy-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/swiggy-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=swiggy-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/swiggy-scraper`

## When to use this skill
Use `trovevault/swiggy-scraper` whenever a user or agent needs to:
- Extract Swiggy restaurant listings, cuisines, INR cost for two, ratings, delivery times, locality, and images across Indian cities by keyword or direct URL.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-swiggy-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/swiggy-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~swiggy-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
