---
name: unified-ats-job-board-aggregator
description: Query public JSON job boards across Greenhouse, Lever, Ashby, SmartRecruiters, and Workable and return normalized job listings.
---

# Unified ATS Job Board Aggregator (`trovevault/unified-ats-job-board-aggregator`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/unified-ats-job-board-aggregator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=unified-ats-job-board-aggregator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/unified-ats-job-board-aggregator`

## When to use this skill
Use `trovevault/unified-ats-job-board-aggregator` whenever a user or agent needs to:
- Query public JSON job boards across Greenhouse, Lever, Ashby, SmartRecruiters, and Workable and return normalized job listings.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-unified-ats-job-board-aggregator": {
      "url": "https://mcp.apify.com/?actors=trovevault/unified-ats-job-board-aggregator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~unified-ats-job-board-aggregator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
