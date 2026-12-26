---
name: waterfall-b2b-lead-enricher
description: Deterministic B2B lead and company enrichment waterfall using DNS/MX, website tech stack, public ATS hiring boards, and GLEIF LEI with zero-charge on miss.
---

# Waterfall B2B Lead & Account Enricher (`trovevault/waterfall-b2b-lead-enricher`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/waterfall-b2b-lead-enricher?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=waterfall-b2b-lead-enricher  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/waterfall-b2b-lead-enricher`

## When to use this skill
Use `trovevault/waterfall-b2b-lead-enricher` whenever a user or agent needs to:
- Deterministic B2B lead and company enrichment waterfall using DNS/MX, website tech stack, public ATS hiring boards, and GLEIF LEI with zero-charge on miss.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-waterfall-b2b-lead-enricher": {
      "url": "https://mcp.apify.com/?actors=trovevault/waterfall-b2b-lead-enricher"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~waterfall-b2b-lead-enricher/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
