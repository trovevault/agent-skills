---
name: autoscout24-scraper
description: Extract AutoScout24 car and vehicle listings across European markets, including EUR prices, make, model, year, mileage, fuel type, transmission, power, location, and seller details.
---

# AutoScout24 Scraper (`trovevault/autoscout24-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/autoscout24-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=autoscout24-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/autoscout24-scraper`

## When to use this skill
Use `trovevault/autoscout24-scraper` whenever a user or agent needs to:
- Extract AutoScout24 car and vehicle listings across European markets, including EUR prices, make, model, year, mileage, fuel type, transmission, power, location, and seller details.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-autoscout24-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/autoscout24-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~autoscout24-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
