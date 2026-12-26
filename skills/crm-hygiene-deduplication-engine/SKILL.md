---
name: crm-hygiene-deduplication-engine
description: Normalize legal company names, domains, E.164 phones, job seniority/department, and deduplicate CRM records into golden records.
---

# CRM Hygiene & Deduplication Engine (`trovevault/crm-hygiene-deduplication-engine`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/crm-hygiene-deduplication-engine?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=crm-hygiene-deduplication-engine  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/crm-hygiene-deduplication-engine`

## When to use this skill
Use `trovevault/crm-hygiene-deduplication-engine` whenever a user or agent needs to:
- Normalize legal company names, domains, E.164 phones, job seniority/department, and deduplicate CRM records into golden records.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-crm-hygiene-deduplication-engine": {
      "url": "https://mcp.apify.com/?actors=trovevault/crm-hygiene-deduplication-engine"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~crm-hygiene-deduplication-engine/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
