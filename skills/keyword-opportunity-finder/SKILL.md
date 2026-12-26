---
name: keyword-opportunity-finder
description: Find high-potential product and content opportunities from real Google search questions. The Keyword Opportunity Finder scrapes People Also Ask questions for any keyword, measures keyword difficulty via search counts, checks the Apify Store for existing actor coverage, and scores each question.
---

# Keyword Opportunity Finder (`trovevault/keyword-opportunity-finder`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/keyword-opportunity-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=keyword-opportunity-finder  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/keyword-opportunity-finder`

## When to use this skill
Use `trovevault/keyword-opportunity-finder` whenever a user or agent needs to:
- Find high-potential product and content opportunities from real Google search questions. The Keyword Opportunity Finder scrapes People Also Ask questions for any keyword, measures keyword difficulty via search counts, checks the Apify Store for existing actor coverage, and scores each question.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-keyword-opportunity-finder": {
      "url": "https://mcp.apify.com/?actors=trovevault/keyword-opportunity-finder"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~keyword-opportunity-finder/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
