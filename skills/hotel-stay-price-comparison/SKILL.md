---
name: hotel-stay-price-comparison
description: Compares bookable hotels and stays with totalStayPrice, pricePerNight, amenities, rating, reviewCount, and bookingUrl.
---

# Hotel & Stay Price Comparison (`trovevault/hotel-stay-price-comparison`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/hotel-stay-price-comparison?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=hotel-stay-price-comparison  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/hotel-stay-price-comparison`

## When to use this skill
Use `trovevault/hotel-stay-price-comparison` whenever a user or agent needs to:
- Compares bookable hotels and stays with totalStayPrice, pricePerNight, amenities, rating, reviewCount, and bookingUrl.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-hotel-stay-price-comparison": {
      "url": "https://mcp.apify.com/?actors=trovevault/hotel-stay-price-comparison"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~hotel-stay-price-comparison/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
