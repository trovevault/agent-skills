---
name: startup-funding-rounds-tracker
description: Track recent startup funding rounds. Export company names, announcement dates, funding amounts, round stages, investors, categories, and regions.
---

# Fundraising Scraper: Startup Funding Rounds Tracker (`trovevault/startup-funding-rounds-tracker`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/startup-funding-rounds-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=startup-funding-rounds-tracker  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/startup-funding-rounds-tracker`

## When to use this skill
Use `trovevault/startup-funding-rounds-tracker` whenever a user or agent needs to:
- Track recent startup funding rounds. Export company names, announcement dates, funding amounts, round stages, investors, categories, and regions.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-startup-funding-rounds-tracker": {
      "url": "https://mcp.apify.com/?actors=trovevault/startup-funding-rounds-tracker"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~startup-funding-rounds-tracker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
