---
name: apify-store-readme-optimizer
description: Fetches public Apify Store Actor READMEs and generates cleaner, review-ready optimization drafts with stronger structure, use cases, examples, troubleshooting, and API-safe snippets.
---

# Apify Store README Optimizer (`trovevault/apify-store-readme-optimizer`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/apify-store-readme-optimizer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=apify-store-readme-optimizer  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/apify-store-readme-optimizer`

## When to use this skill
Use `trovevault/apify-store-readme-optimizer` whenever a user or agent needs to:
- Fetches public Apify Store Actor READMEs and generates cleaner, review-ready optimization drafts with stronger structure, use cases, examples, troubleshooting, and API-safe snippets.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-apify-store-readme-optimizer": {
      "url": "https://mcp.apify.com/?actors=trovevault/apify-store-readme-optimizer"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~apify-store-readme-optimizer/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
