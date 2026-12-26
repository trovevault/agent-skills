---
name: conference-events-scout
description: Discovers conferences and returns opportunityScore, icpMatch, recommendedEngagement, audienceFit, dates, locations, and websites. Export data, run via API, schedule runs, or integrate with tools.
---

# Conference Events Scout (`trovevault/conference-events-scout`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/conference-events-scout?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=conference-events-scout  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/conference-events-scout`

## When to use this skill
Use `trovevault/conference-events-scout` whenever a user or agent needs to:
- Discovers conferences and returns opportunityScore, icpMatch, recommendedEngagement, audienceFit, dates, locations, and websites. Export data, run via API, schedule runs, or integrate with tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-conference-events-scout": {
      "url": "https://mcp.apify.com/?actors=trovevault/conference-events-scout"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~conference-events-scout/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
