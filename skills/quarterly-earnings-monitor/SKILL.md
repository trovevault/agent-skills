---
name: quarterly-earnings-monitor
description: Track quarterly revenue, EPS, margin, cash flow, and trend signals for public company tickers.
---

# Quarterly Earnings Monitor (`trovevault/quarterly-earnings-monitor`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/quarterly-earnings-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=quarterly-earnings-monitor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/quarterly-earnings-monitor`

## When to use this skill
Use `trovevault/quarterly-earnings-monitor` whenever a user or agent needs to:
- Track quarterly revenue, EPS, margin, cash flow, and trend signals for public company tickers.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-quarterly-earnings-monitor": {
      "url": "https://mcp.apify.com/?actors=trovevault/quarterly-earnings-monitor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~quarterly-earnings-monitor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
