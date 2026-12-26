---
name: marketplace-fee-calculator
description: Calculates Amazon, eBay, and Etsy seller fees, fulfillment costs, net profit, margin, breakeven price, and pricing recommendations for marketplace products.
---

# Marketplace Fee & Profit Calculator (`trovevault/marketplace-fee-calculator`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/marketplace-fee-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=marketplace-fee-calculator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/marketplace-fee-calculator`

## When to use this skill
Use `trovevault/marketplace-fee-calculator` whenever a user or agent needs to:
- Calculates Amazon, eBay, and Etsy seller fees, fulfillment costs, net profit, margin, breakeven price, and pricing recommendations for marketplace products.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-marketplace-fee-calculator": {
      "url": "https://mcp.apify.com/?actors=trovevault/marketplace-fee-calculator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~marketplace-fee-calculator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
