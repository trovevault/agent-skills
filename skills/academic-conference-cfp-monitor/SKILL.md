---
name: academic-conference-cfp-monitor
description: Monitors conference names, CFP deadlines, registration dates, fees, and attendance mode from academic conference pages. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Academic Conference CFP & Registration Monitor (`trovevault/academic-conference-cfp-monitor`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/academic-conference-cfp-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=academic-conference-cfp-monitor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/academic-conference-cfp-monitor`

## When to use this skill
Use `trovevault/academic-conference-cfp-monitor` whenever a user or agent needs to:
- Monitors conference names, CFP deadlines, registration dates, fees, and attendance mode from academic conference pages. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-academic-conference-cfp-monitor": {
      "url": "https://mcp.apify.com/?actors=trovevault/academic-conference-cfp-monitor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~academic-conference-cfp-monitor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
