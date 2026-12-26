---
name: pokemon-card-price-analyzer
description: Search current ungraded Pokémon card prices by name or set, with optional collector-number, variant, and asking-price filters.
---

# Pokémon Card Price Analyzer (`trovevault/pokemon-card-price-analyzer`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/pokemon-card-price-analyzer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=pokemon-card-price-analyzer  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/pokemon-card-price-analyzer`

## When to use this skill
Use `trovevault/pokemon-card-price-analyzer` whenever a user or agent needs to:
- Search current ungraded Pokémon card prices by name or set, with optional collector-number, variant, and asking-price filters.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-pokemon-card-price-analyzer": {
      "url": "https://mcp.apify.com/?actors=trovevault/pokemon-card-price-analyzer"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~pokemon-card-price-analyzer/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
