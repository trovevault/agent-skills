---
name: portugal-emergency-wait-times-tracker
description: Track SNS hospital emergency wait times in Portugal by district. Export normalized service waits, load levels, and patient-access guidance for dashboards or alerts.
---

# Portugal SNS Emergency Wait Times Tracker (`trovevault/portugal-emergency-wait-times-tracker`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/portugal-emergency-wait-times-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=portugal-emergency-wait-times-tracker  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/portugal-emergency-wait-times-tracker`

## When to use this skill
Use `trovevault/portugal-emergency-wait-times-tracker` whenever a user or agent needs to:
- Track SNS hospital emergency wait times in Portugal by district. Export normalized service waits, load levels, and patient-access guidance for dashboards or alerts.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-portugal-emergency-wait-times-tracker": {
      "url": "https://mcp.apify.com/?actors=trovevault/portugal-emergency-wait-times-tracker"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~portugal-emergency-wait-times-tracker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
