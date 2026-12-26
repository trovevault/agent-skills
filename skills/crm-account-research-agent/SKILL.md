---
name: crm-account-research-agent
description: Enriches CRM accounts with firmographics, signals, fit scores, evidence URLs, and account briefs. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# CRM Account Research Agent (`trovevault/crm-account-research-agent`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/crm-account-research-agent?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=crm-account-research-agent  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/crm-account-research-agent`

## When to use this skill
Use `trovevault/crm-account-research-agent` whenever a user or agent needs to:
- Enriches CRM accounts with firmographics, signals, fit scores, evidence URLs, and account briefs. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-crm-account-research-agent": {
      "url": "https://mcp.apify.com/?actors=trovevault/crm-account-research-agent"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~crm-account-research-agent/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
