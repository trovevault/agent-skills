---
name: ranked-mba-emba-deadline-finder
description: Finds current MBA and EMBA application deadlines from official business school pages. Filter by region, country, and program type for applicant and admissions consulting workflows.
---

# Ranked MBA & EMBA Deadline Finder (`trovevault/ranked-mba-emba-deadline-finder`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/ranked-mba-emba-deadline-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ranked-mba-emba-deadline-finder  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/ranked-mba-emba-deadline-finder`

## When to use this skill
Use `trovevault/ranked-mba-emba-deadline-finder` whenever a user or agent needs to:
- Finds current MBA and EMBA application deadlines from official business school pages. Filter by region, country, and program type for applicant and admissions consulting workflows.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-ranked-mba-emba-deadline-finder": {
      "url": "https://mcp.apify.com/?actors=trovevault/ranked-mba-emba-deadline-finder"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ranked-mba-emba-deadline-finder/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
