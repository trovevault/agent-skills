---
name: michelin-restaurant-finder
description: Extract structured data from the Michelin Guide, including restaurant name, Michelin distinction, cuisine type, price range, and location for any of 54 major cities worldwide. No API key required.
---

# Michelin Restaurant Finder (`trovevault/michelin-restaurant-finder`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/michelin-restaurant-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=michelin-restaurant-finder  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/michelin-restaurant-finder`

## When to use this skill
Use `trovevault/michelin-restaurant-finder` whenever a user or agent needs to:
- Extract structured data from the Michelin Guide, including restaurant name, Michelin distinction, cuisine type, price range, and location for any of 54 major cities worldwide. No API key required.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-michelin-restaurant-finder": {
      "url": "https://mcp.apify.com/?actors=trovevault/michelin-restaurant-finder"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~michelin-restaurant-finder/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
