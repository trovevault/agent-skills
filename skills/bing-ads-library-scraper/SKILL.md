---
name: bing-ads-library-scraper
description: Extract public Microsoft and Bing ad creatives with advertiser IDs, titles, descriptions, landing pages, display URLs, and image assets.
---

# Microsoft Bing Ads Library Scraper (`trovevault/bing-ads-library-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/bing-ads-library-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=bing-ads-library-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/bing-ads-library-scraper`

## When to use this skill
Use `trovevault/bing-ads-library-scraper` whenever a user or agent needs to:
- Extract public Microsoft and Bing ad creatives with advertiser IDs, titles, descriptions, landing pages, display URLs, and image assets.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-bing-ads-library-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/bing-ads-library-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~bing-ads-library-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
