---
name: sanctions-pep-kyb-screener
description: Screen companies and individuals against official US Treasury OFAC SDN, OFAC Consolidated, and UN Security Council lists with fuzzy match scoring.
---

# Sanctions, PEP & Adverse-Registry KYB Screener (`trovevault/sanctions-pep-kyb-screener`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/sanctions-pep-kyb-screener?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=sanctions-pep-kyb-screener  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/sanctions-pep-kyb-screener`

## When to use this skill
Use `trovevault/sanctions-pep-kyb-screener` whenever a user or agent needs to:
- Screen companies and individuals against official US Treasury OFAC SDN, OFAC Consolidated, and UN Security Council lists with fuzzy match scoring.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-sanctions-pep-kyb-screener": {
      "url": "https://mcp.apify.com/?actors=trovevault/sanctions-pep-kyb-screener"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~sanctions-pep-kyb-screener/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
