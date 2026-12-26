---
name: federal-contracts-scraper
description: Search US federal contract awards by keyword, agency, recipient, NAICS code, and date. Export award values, recipients, agencies, and performance details.
---

# US Federal Contracts Scraper (`trovevault/federal-contracts-scraper`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/federal-contracts-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=federal-contracts-scraper  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/federal-contracts-scraper`

## When to use this skill
Use `trovevault/federal-contracts-scraper` whenever a user or agent needs to:
- Search US federal contract awards by keyword, agency, recipient, NAICS code, and date. Export award values, recipients, agencies, and performance details.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-federal-contracts-scraper": {
      "url": "https://mcp.apify.com/?actors=trovevault/federal-contracts-scraper"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~federal-contracts-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
