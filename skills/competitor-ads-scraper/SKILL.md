---
name: competitor-ads-scraper
description: Find competitor ads across Google, Meta, TikTok, LinkedIn, and Microsoft/Bing with normalized creative text, headlines, dates, landing pages, creative media URLs, formats, and ad links.
---

# Competitor Ads Scraper (`trovevault/competitor-ads-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/competitor-ads-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=competitor-ads-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/competitor-ads-scraper`

## When to use this skill
Use `trovevault/competitor-ads-scraper` whenever a user or agent needs to:
- Find competitor ads across Google, Meta, TikTok, LinkedIn, and Microsoft/Bing with normalized creative text, headlines, dates, landing pages, creative media URLs, formats, and ad links.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-competitor-ads-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/competitor-ads-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~competitor-ads-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
