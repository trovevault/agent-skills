---
name: cost-of-living-scraper
description: Compare cost of living across cities worldwide with purchasing power calculations, salary stretch factors, and a Remote Work Score. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Cost of Living Scraper - Remote Work Score & Budget (`trovevault/cost-of-living-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/cost-of-living-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=cost-of-living-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/cost-of-living-scraper`

## When to use this skill
Use `trovevault/cost-of-living-scraper` whenever a user or agent needs to:
- Compare cost of living across cities worldwide with purchasing power calculations, salary stretch factors, and a Remote Work Score. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-cost-of-living-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/cost-of-living-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~cost-of-living-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
