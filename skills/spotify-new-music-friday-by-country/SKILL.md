---
name: spotify-new-music-friday-by-country
description: Export the latest tracks from supported Spotify New Music Friday playlist pages with position, track, artist, album, release date, and Spotify URL.
---

# Spotify New Music Friday by Country (`trovevault/spotify-new-music-friday-by-country`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/spotify-new-music-friday-by-country?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=spotify-new-music-friday-by-country  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/spotify-new-music-friday-by-country`

## When to use this skill
Use `trovevault/spotify-new-music-friday-by-country` whenever a user or agent needs to:
- Export the latest tracks from supported Spotify New Music Friday playlist pages with position, track, artist, album, release date, and Spotify URL.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-spotify-new-music-friday-by-country": {
      "url": "https://mcp.apify.com/?actors=trovevault/spotify-new-music-friday-by-country"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~spotify-new-music-friday-by-country/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
