---
name: product-scam-risk-checker
description: Checks store URLs for verdict, riskScore, storeMaturityScore, paymentSafetyStatus, and redFlagDensity. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Product Scam Risk Checker (`trovevault/product-scam-risk-checker`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/product-scam-risk-checker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=product-scam-risk-checker  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/product-scam-risk-checker`

## When to use this skill
Use `trovevault/product-scam-risk-checker` whenever a user or agent needs to:
- Checks store URLs for verdict, riskScore, storeMaturityScore, paymentSafetyStatus, and redFlagDensity. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-product-scam-risk-checker": {
      "url": "https://mcp.apify.com/?actors=trovevault/product-scam-risk-checker"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~product-scam-risk-checker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
