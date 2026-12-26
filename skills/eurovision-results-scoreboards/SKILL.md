---
name: eurovision-results-scoreboards
description: Extract Eurovision Song Contest rankings, running order, total points, jury points, public points, and optional country-by-country vote details.
---

# Eurovision Results & Scoreboards (`trovevault/eurovision-results-scoreboards`)

> **Vertical:** RegTech, Legal & EU Compliance  
> **Apify Store:** https://apify.com/trovevault/eurovision-results-scoreboards?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=eurovision-results-scoreboards  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/eurovision-results-scoreboards`

## When to use this skill
Use `trovevault/eurovision-results-scoreboards` whenever a user or agent needs to:
- Extract Eurovision Song Contest rankings, running order, total points, jury points, public points, and optional country-by-country vote details.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-eurovision-results-scoreboards": {
      "url": "https://mcp.apify.com/?actors=trovevault/eurovision-results-scoreboards"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~eurovision-results-scoreboards/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
