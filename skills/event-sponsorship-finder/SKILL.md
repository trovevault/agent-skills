---
name: event-sponsorship-finder
description: Find local tech and startup events and rank sponsorship opportunities by audience fit, sponsorability, timing, evidence, and recommended next action.
---

# Event Sponsorship Opportunity Finder (`trovevault/event-sponsorship-finder`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/event-sponsorship-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=event-sponsorship-finder  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/event-sponsorship-finder`

## When to use this skill
Use `trovevault/event-sponsorship-finder` whenever a user or agent needs to:
- Find local tech and startup events and rank sponsorship opportunities by audience fit, sponsorability, timing, evidence, and recommended next action.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-event-sponsorship-finder": {
      "url": "https://mcp.apify.com/?actors=trovevault/event-sponsorship-finder"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~event-sponsorship-finder/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
