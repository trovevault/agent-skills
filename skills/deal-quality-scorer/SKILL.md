---
name: deal-quality-scorer
description: Track marketplaces and storefront product pages, build price history, detect fake discounts, and score whether deals are real, weak, or inflated.
---

# Product Price History & Deal Quality Scorer (`trovevault/deal-quality-scorer`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/deal-quality-scorer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=deal-quality-scorer  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/deal-quality-scorer`

## When to use this skill
Use `trovevault/deal-quality-scorer` whenever a user or agent needs to:
- Track marketplaces and storefront product pages, build price history, detect fake discounts, and score whether deals are real, weak, or inflated.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-deal-quality-scorer": {
      "url": "https://mcp.apify.com/?actors=trovevault/deal-quality-scorer"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~deal-quality-scorer/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
