---
name: ecommerce-migration-risk-auditor
description: Audits storefront URLs for migration complexity, source platform, visible integrations, replacement workstreams, discovery questions, and risk fields.
---

# E-Commerce Migration Risk Auditor (`trovevault/ecommerce-migration-risk-auditor`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/ecommerce-migration-risk-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ecommerce-migration-risk-auditor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/ecommerce-migration-risk-auditor`

## When to use this skill
Use `trovevault/ecommerce-migration-risk-auditor` whenever a user or agent needs to:
- Audits storefront URLs for migration complexity, source platform, visible integrations, replacement workstreams, discovery questions, and risk fields.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-ecommerce-migration-risk-auditor": {
      "url": "https://mcp.apify.com/?actors=trovevault/ecommerce-migration-risk-auditor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ecommerce-migration-risk-auditor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
