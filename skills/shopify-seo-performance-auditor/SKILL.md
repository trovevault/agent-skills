---
name: shopify-seo-performance-auditor
description: Audits public Shopify stores for prioritized technical SEO, canonical, duplicate-content, structured-data, image, Lighthouse, and third-party bloat findings.
---

# Shopify SEO & Performance Auditor (`trovevault/shopify-seo-performance-auditor`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/shopify-seo-performance-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=shopify-seo-performance-auditor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/shopify-seo-performance-auditor`

## When to use this skill
Use `trovevault/shopify-seo-performance-auditor` whenever a user or agent needs to:
- Audits public Shopify stores for prioritized technical SEO, canonical, duplicate-content, structured-data, image, Lighthouse, and third-party bloat findings.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-shopify-seo-performance-auditor": {
      "url": "https://mcp.apify.com/?actors=trovevault/shopify-seo-performance-auditor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~shopify-seo-performance-auditor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
