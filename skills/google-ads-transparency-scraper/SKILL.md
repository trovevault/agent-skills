---
name: google-ads-transparency-scraper
description: Extract public Google advertiser creatives with advertiser IDs, creative IDs, first and last shown dates, formats, preview assets, and available ad text.
---

# Google Ads Transparency Scraper (`trovevault/google-ads-transparency-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/google-ads-transparency-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=google-ads-transparency-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/google-ads-transparency-scraper`

## When to use this skill
Use `trovevault/google-ads-transparency-scraper` whenever a user or agent needs to:
- Extract public Google advertiser creatives with advertiser IDs, creative IDs, first and last shown dates, formats, preview assets, and available ad text.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-google-ads-transparency-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/google-ads-transparency-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~google-ads-transparency-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
