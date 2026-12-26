---
name: eu-withdrawal-button-auditor
description: Audits websites for observable EU withdrawal-button risk signals, including withdrawal function visibility, confirmation flow, acknowledgement signals, friction, findings, and evidence.
---

# EU Withdrawal Button Compliance Auditor (`trovevault/eu-withdrawal-button-auditor`)

> **Vertical:** RegTech, Legal & EU Compliance  
> **Apify Store:** https://apify.com/trovevault/eu-withdrawal-button-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=eu-withdrawal-button-auditor  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/eu-withdrawal-button-auditor`

## When to use this skill
Use `trovevault/eu-withdrawal-button-auditor` whenever a user or agent needs to:
- Audits websites for observable EU withdrawal-button risk signals, including withdrawal function visibility, confirmation flow, acknowledgement signals, friction, findings, and evidence.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-eu-withdrawal-button-auditor": {
      "url": "https://mcp.apify.com/?actors=trovevault/eu-withdrawal-button-auditor"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~eu-withdrawal-button-auditor/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
