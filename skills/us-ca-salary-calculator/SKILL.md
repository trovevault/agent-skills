---
name: us-ca-salary-calculator
description: Calculate your net take-home pay in the United States or Canada. Includes federal income tax, state/provincial tax for all 50 US states and all Canadian provinces, FICA (Social Security & Medicare), CPP/QPP, EI/QPIP, and self-employment tax. Based on 2026 IRS and CRA rates.
---

# US & Canada Salary Calculator - State & Provincial Net Pay (`trovevault/us-ca-salary-calculator`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/us-ca-salary-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=us-ca-salary-calculator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/us-ca-salary-calculator`

## When to use this skill
Use `trovevault/us-ca-salary-calculator` whenever a user or agent needs to:
- Calculate your net take-home pay in the United States or Canada. Includes federal income tax, state/provincial tax for all 50 US states and all Canadian provinces, FICA (Social Security & Medicare), CPP/QPP, EI/QPIP, and self-employment tax. Based on 2026 IRS and CRA rates.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-us-ca-salary-calculator": {
      "url": "https://mcp.apify.com/?actors=trovevault/us-ca-salary-calculator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~us-ca-salary-calculator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
