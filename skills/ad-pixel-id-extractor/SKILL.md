---
name: ad-pixel-id-extractor
description: Extract advertising pixel IDs from any website. Get the actual pixel ID values for Facebook Pixel, TikTok Pixel, Google Ads, Google Analytics, GTM, LinkedIn, Pinterest, Snapchat, Twitter/X, Bing Ads, HotJar, Criteo, Klaviyo, Segment, Heap, and Mixpanel from a plain list of URLs.
---

# Ad Pixel Id Extractor (`trovevault/ad-pixel-id-extractor`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/ad-pixel-id-extractor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ad-pixel-id-extractor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/ad-pixel-id-extractor`

## When to use this skill
Use `trovevault/ad-pixel-id-extractor` whenever a user or agent needs to:
- Extract advertising pixel IDs from any website. Get the actual pixel ID values for Facebook Pixel, TikTok Pixel, Google Ads, Google Analytics, GTM, LinkedIn, Pinterest, Snapchat, Twitter/X, Bing Ads, HotJar, Criteo, Klaviyo, Segment, Heap, and Mixpanel from a plain list of URLs.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-ad-pixel-id-extractor": {
      "url": "https://mcp.apify.com/?actors=trovevault/ad-pixel-id-extractor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ad-pixel-id-extractor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
