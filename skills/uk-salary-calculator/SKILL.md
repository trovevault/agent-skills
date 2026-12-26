---
name: uk-salary-calculator
description: Calculate your UK net take-home pay with full PAYE breakdown: income tax by region (England/Wales/NI or Scotland), National Insurance, and optional student loan deductions. Uses 2025/26 tax year figures from HMRC.
---

# UK Salary Calculator - PAYE Net Pay by Region (`trovevault/uk-salary-calculator`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/uk-salary-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=uk-salary-calculator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/uk-salary-calculator`

## When to use this skill
Use `trovevault/uk-salary-calculator` whenever a user or agent needs to:
- Calculate your UK net take-home pay with full PAYE breakdown: income tax by region (England/Wales/NI or Scotland), National Insurance, and optional student loan deductions. Uses 2025/26 tax year figures from HMRC.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-uk-salary-calculator": {
      "url": "https://mcp.apify.com/?actors=trovevault/uk-salary-calculator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~uk-salary-calculator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
