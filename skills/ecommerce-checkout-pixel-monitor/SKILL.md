---
name: ecommerce-checkout-pixel-monitor
description: Synthetically test e-commerce product-to-checkout flows in Chromium, catching JS errors, broken buttons, and missing Meta/GA4/GTM/TikTok/Klaviyo pixels without placing orders.
---

# E-Commerce Checkout & Conversion Pixel Synthetic Monitor (`trovevault/ecommerce-checkout-pixel-monitor`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/ecommerce-checkout-pixel-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ecommerce-checkout-pixel-monitor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/ecommerce-checkout-pixel-monitor`

## When to use this skill
Use `trovevault/ecommerce-checkout-pixel-monitor` whenever a user or agent needs to:
- Synthetically test e-commerce product-to-checkout flows in Chromium, catching JS errors, broken buttons, and missing Meta/GA4/GTM/TikTok/Klaviyo pixels without placing orders.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-ecommerce-checkout-pixel-monitor": {
      "url": "https://mcp.apify.com/?actors=trovevault/ecommerce-checkout-pixel-monitor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ecommerce-checkout-pixel-monitor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
