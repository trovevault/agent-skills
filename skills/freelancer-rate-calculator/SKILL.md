---
name: freelancer-rate-calculator
description: The only freelancer rate calculator that shows what you actually need to charge to hit your net income goal - after taxes, overhead, and non-billable time. Returns 5 billing models: hourly, daily, weekly, monthly retainer, and project minimum.
---

# Freelancer Rate Calculator - Hourly, Daily & Retainer (`trovevault/freelancer-rate-calculator`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/freelancer-rate-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=freelancer-rate-calculator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/freelancer-rate-calculator`

## When to use this skill
Use `trovevault/freelancer-rate-calculator` whenever a user or agent needs to:
- The only freelancer rate calculator that shows what you actually need to charge to hit your net income goal - after taxes, overhead, and non-billable time. Returns 5 billing models: hourly, daily, weekly, monthly retainer, and project minimum.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-freelancer-rate-calculator": {
      "url": "https://mcp.apify.com/?actors=trovevault/freelancer-rate-calculator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~freelancer-rate-calculator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
