---
name: apple-music-itunes-charts-by-country
description: Export Apple Music Top 100 songs and albums and iTunes Store top songs, albums and music videos for 170+ countries, with genre filters, Apple IDs, release dates, artwork and rank movement between runs.
---

# Apple Music & iTunes Top Charts by Country (`trovevault/apple-music-itunes-charts-by-country`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/apple-music-itunes-charts-by-country?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=apple-music-itunes-charts-by-country  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/apple-music-itunes-charts-by-country`

## When to use this skill
Use `trovevault/apple-music-itunes-charts-by-country` whenever a user or agent needs to:
- Export Apple Music Top 100 songs and albums and iTunes Store top songs, albums and music videos for 170+ countries, with genre filters, Apple IDs, release dates, artwork and rank movement between runs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-apple-music-itunes-charts-by-country": {
      "url": "https://mcp.apify.com/?actors=trovevault/apple-music-itunes-charts-by-country"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~apple-music-itunes-charts-by-country/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
