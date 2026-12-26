---
name: cross-platform-music-chart-tracker
description: Compare Spotify, Apple Music, Shazam and Deezer charts in one dataset: one row per song per country with its rank on each platform, a consensus rank, rank movement and signals such as songs Shazam picks up before streaming.
---

# Cross-Platform Music Chart Tracker (`trovevault/cross-platform-music-chart-tracker`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/cross-platform-music-chart-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=cross-platform-music-chart-tracker  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/cross-platform-music-chart-tracker`

## When to use this skill
Use `trovevault/cross-platform-music-chart-tracker` whenever a user or agent needs to:
- Compare Spotify, Apple Music, Shazam and Deezer charts in one dataset: one row per song per country with its rank on each platform, a consensus rank, rank movement and signals such as songs Shazam picks up before streaming.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-cross-platform-music-chart-tracker": {
      "url": "https://mcp.apify.com/?actors=trovevault/cross-platform-music-chart-tracker"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~cross-platform-music-chart-tracker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
