---
name: us-ev-charger-area-monitor
description: Monitors US EV charging stations by state, city, ZIP, network, pricing, connectors, and status. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# US EV Charger Area Monitor (`trovevault/us-ev-charger-area-monitor`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/us-ev-charger-area-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=us-ev-charger-area-monitor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/us-ev-charger-area-monitor`

## When to use this skill
Use `trovevault/us-ev-charger-area-monitor` whenever a user or agent needs to:
- Monitors US EV charging stations by state, city, ZIP, network, pricing, connectors, and status. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-us-ev-charger-area-monitor": {
      "url": "https://mcp.apify.com/?actors=trovevault/us-ev-charger-area-monitor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~us-ev-charger-area-monitor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
