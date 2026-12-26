---
name: movie-box-office-tracker
description: Track domestic weekend and weekly box office rankings, or look up full career performance data for any film like budget, opening weekend, domestic and worldwide gross, and ROI, sourced directly from Box Office Mojo. No API keys. No proxies. Results in seconds.
---

# Movie Box Office Tracker (`trovevault/movie-box-office-tracker`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/movie-box-office-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=movie-box-office-tracker  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/movie-box-office-tracker`

## When to use this skill
Use `trovevault/movie-box-office-tracker` whenever a user or agent needs to:
- Track domestic weekend and weekly box office rankings, or look up full career performance data for any film like budget, opening weekend, domestic and worldwide gross, and ROI, sourced directly from Box Office Mojo. No API keys. No proxies. Results in seconds.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-movie-box-office-tracker": {
      "url": "https://mcp.apify.com/?actors=trovevault/movie-box-office-tracker"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~movie-box-office-tracker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
