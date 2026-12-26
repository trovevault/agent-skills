---
name: ryanair-fare-finder
description: Find Ryanair fares by city, flexible dates, total price, route airports, booking link, and monthly fare deal signal.
---

# Ryanair Fare Finder (`trovevault/ryanair-fare-finder`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/ryanair-fare-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ryanair-fare-finder  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/ryanair-fare-finder`

## When to use this skill
Use `trovevault/ryanair-fare-finder` whenever a user or agent needs to:
- Find Ryanair fares by city, flexible dates, total price, route airports, booking link, and monthly fare deal signal.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-ryanair-fare-finder": {
      "url": "https://mcp.apify.com/?actors=trovevault/ryanair-fare-finder"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ryanair-fare-finder/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
