---
name: sustainable-travel-certification-tracker
description: Extracts sustainable travel certifications, properties, locations, business types, statuses, and official listing URLs. Export data, run via API, schedule and monitor runs, or integrate with other tools.
---

# Sustainable Travel Certification Tracker (`trovevault/sustainable-travel-certification-tracker`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/sustainable-travel-certification-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=sustainable-travel-certification-tracker  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/sustainable-travel-certification-tracker`

## When to use this skill
Use `trovevault/sustainable-travel-certification-tracker` whenever a user or agent needs to:
- Extracts sustainable travel certifications, properties, locations, business types, statuses, and official listing URLs. Export data, run via API, schedule and monitor runs, or integrate with other tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-sustainable-travel-certification-tracker": {
      "url": "https://mcp.apify.com/?actors=trovevault/sustainable-travel-certification-tracker"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~sustainable-travel-certification-tracker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
