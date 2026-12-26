---
name: luma-attendee-profile-exporter
description: Exports enriched Luma event attendee rows with registration answers, social profile links, company, job title, and follow-up segments.
---

# Luma Attendee Profile Exporter (`trovevault/luma-attendee-profile-exporter`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/luma-attendee-profile-exporter?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=luma-attendee-profile-exporter  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/luma-attendee-profile-exporter`

## When to use this skill
Use `trovevault/luma-attendee-profile-exporter` whenever a user or agent needs to:
- Exports enriched Luma event attendee rows with registration answers, social profile links, company, job title, and follow-up segments.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-luma-attendee-profile-exporter": {
      "url": "https://mcp.apify.com/?actors=trovevault/luma-attendee-profile-exporter"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~luma-attendee-profile-exporter/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
