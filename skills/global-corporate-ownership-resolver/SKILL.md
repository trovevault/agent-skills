---
name: global-corporate-ownership-resolver
description: Resolve LEI records, legal status, direct/ultimate parents, and subsidiaries from the official GLEIF registry with zero-charge on miss.
---

# Global Corporate Ownership & UBO Graph Resolver (`trovevault/global-corporate-ownership-resolver`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/global-corporate-ownership-resolver?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=global-corporate-ownership-resolver  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/global-corporate-ownership-resolver`

## When to use this skill
Use `trovevault/global-corporate-ownership-resolver` whenever a user or agent needs to:
- Resolve LEI records, legal status, direct/ultimate parents, and subsidiaries from the official GLEIF registry with zero-charge on miss.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-global-corporate-ownership-resolver": {
      "url": "https://mcp.apify.com/?actors=trovevault/global-corporate-ownership-resolver"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~global-corporate-ownership-resolver/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
