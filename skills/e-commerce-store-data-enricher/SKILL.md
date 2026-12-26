---
name: e-commerce-store-data-enricher
description: Takes a list of e-commerce store domains and extracts comprehensive public data from each store, including merchant info, contact details, social media profiles, platform detection, and more.
---

# E-commerce Store Data Enricher (`trovevault/e-commerce-store-data-enricher`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/e-commerce-store-data-enricher?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=e-commerce-store-data-enricher  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/e-commerce-store-data-enricher`

## When to use this skill
Use `trovevault/e-commerce-store-data-enricher` whenever a user or agent needs to:
- Takes a list of e-commerce store domains and extracts comprehensive public data from each store, including merchant info, contact details, social media profiles, platform detection, and more.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-e-commerce-store-data-enricher": {
      "url": "https://mcp.apify.com/?actors=trovevault/e-commerce-store-data-enricher"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~e-commerce-store-data-enricher/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
