---
name: competitor-battle-card-generator
description: Generate structured, evidence-backed sales battle cards comparing any two companies. Extract public pricing, positioning, security, and ecosystem signals into JSON, Markdown, and neutral HTML. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Competitor Battle Card Generator (`trovevault/competitor-battle-card-generator`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/competitor-battle-card-generator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=competitor-battle-card-generator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/competitor-battle-card-generator`

## When to use this skill
Use `trovevault/competitor-battle-card-generator` whenever a user or agent needs to:
- Generate structured, evidence-backed sales battle cards comparing any two companies. Extract public pricing, positioning, security, and ecosystem signals into JSON, Markdown, and neutral HTML. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-competitor-battle-card-generator": {
      "url": "https://mcp.apify.com/?actors=trovevault/competitor-battle-card-generator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~competitor-battle-card-generator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
