---
name: cross-border-landed-cost-engine
description: Deterministic cross-border landed cost, customs duty, VAT/GST, de-minimis, and marketplace margin calculator for e-commerce SKUs.
---

# Cross-Border Landed Cost & Marketplace Margin Engine (`trovevault/cross-border-landed-cost-engine`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/cross-border-landed-cost-engine?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=cross-border-landed-cost-engine  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/cross-border-landed-cost-engine`

## When to use this skill
Use `trovevault/cross-border-landed-cost-engine` whenever a user or agent needs to:
- Deterministic cross-border landed cost, customs duty, VAT/GST, de-minimis, and marketplace margin calculator for e-commerce SKUs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-cross-border-landed-cost-engine": {
      "url": "https://mcp.apify.com/?actors=trovevault/cross-border-landed-cost-engine"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~cross-border-landed-cost-engine/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
