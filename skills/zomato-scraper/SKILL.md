---
name: zomato-scraper
description: Extract Zomato restaurant listings, INR cost for two, ratings, review counts, cuisines, locality, and images across Indian cities by keyword or direct URL.
---

# Zomato Scraper (`trovevault/zomato-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/zomato-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=zomato-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/zomato-scraper`

## When to use this skill
Use `trovevault/zomato-scraper` whenever a user or agent needs to:
- Extract Zomato restaurant listings, INR cost for two, ratings, review counts, cuisines, locality, and images across Indian cities by keyword or direct URL.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-zomato-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/zomato-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~zomato-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
