---
name: vinted-scraper-monitor
description: Monitor multiple Vinted searches across countries and return only listings discovered since the previous successful run.
---

# Vinted Scraper & New Listing Monitor (`trovevault/vinted-scraper-monitor`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/vinted-scraper-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=vinted-scraper-monitor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/vinted-scraper-monitor`

## When to use this skill
Use `trovevault/vinted-scraper-monitor` whenever a user or agent needs to:
- Monitor multiple Vinted searches across countries and return only listings discovered since the previous successful run.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-vinted-scraper-monitor": {
      "url": "https://mcp.apify.com/?actors=trovevault/vinted-scraper-monitor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~vinted-scraper-monitor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
