---
name: artist-public-collection-finder
description: Find public collection records for artists with normalized institutions, creation dates, catalog details, links, images, rights statements, and evidence tiers.
---

# Artist Public Collection Finder (`trovevault/artist-public-collection-finder`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/artist-public-collection-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=artist-public-collection-finder  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/artist-public-collection-finder`

## When to use this skill
Use `trovevault/artist-public-collection-finder` whenever a user or agent needs to:
- Find public collection records for artists with normalized institutions, creation dates, catalog details, links, images, rights statements, and evidence tiers.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-artist-public-collection-finder": {
      "url": "https://mcp.apify.com/?actors=trovevault/artist-public-collection-finder"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~artist-public-collection-finder/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
