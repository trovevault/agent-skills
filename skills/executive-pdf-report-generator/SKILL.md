---
name: executive-pdf-report-generator
description: Generate print-ready branded PDF reports, audit scorecards, sales proposals, and invoices from JSON or Markdown with inline SVG charts.
---

# Executive PDF & Branded Report Generator (`trovevault/executive-pdf-report-generator`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/executive-pdf-report-generator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=executive-pdf-report-generator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/executive-pdf-report-generator`

## When to use this skill
Use `trovevault/executive-pdf-report-generator` whenever a user or agent needs to:
- Generate print-ready branded PDF reports, audit scorecards, sales proposals, and invoices from JSON or Markdown with inline SVG charts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-executive-pdf-report-generator": {
      "url": "https://mcp.apify.com/?actors=trovevault/executive-pdf-report-generator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~executive-pdf-report-generator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
