---
name: eu-salary-calculator
description: Calculate your net salary after income tax and social security across all 27 EU member states. Compare take-home pay for job offers, relocation decisions, and cross-border salary negotiations. Free movement means your €70,000 offer in Amsterdam pays very differently than in Lisbon.
---

# EU Salary Calculator - Net Pay Across All 27 EU Countries (`trovevault/eu-salary-calculator`)

> **Vertical:** RegTech, Legal & EU Compliance  
> **Apify Store:** https://apify.com/trovevault/eu-salary-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=eu-salary-calculator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/eu-salary-calculator`

## When to use this skill
Use `trovevault/eu-salary-calculator` whenever a user or agent needs to:
- Calculate your net salary after income tax and social security across all 27 EU member states. Compare take-home pay for job offers, relocation decisions, and cross-border salary negotiations. Free movement means your €70,000 offer in Amsterdam pays very differently than in Lisbon.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-eu-salary-calculator": {
      "url": "https://mcp.apify.com/?actors=trovevault/eu-salary-calculator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~eu-salary-calculator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
