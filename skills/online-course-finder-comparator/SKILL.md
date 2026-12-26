---
name: online-course-finder-comparator
description: Find and compare online courses for a learner goal using public Coursera search pages and Skillshare class sitemap discovery. Produces ranked shortlist rows with buyingDecision, goalFitScore, valueForMoneyScore, confidenceTier, missingData and redFlags.
---

# Online Course Finder & Comparator (`trovevault/online-course-finder-comparator`)

> **Vertical:** E-Commerce Ops, Catalog & Margin  
> **Apify Store:** https://apify.com/trovevault/online-course-finder-comparator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=online-course-finder-comparator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/online-course-finder-comparator`

## When to use this skill
Use `trovevault/online-course-finder-comparator` whenever a user or agent needs to:
- Find and compare online courses for a learner goal using public Coursera search pages and Skillshare class sitemap discovery. Produces ranked shortlist rows with buyingDecision, goalFitScore, valueForMoneyScore, confidenceTier, missingData and redFlags.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-online-course-finder-comparator": {
      "url": "https://mcp.apify.com/?actors=trovevault/online-course-finder-comparator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~online-course-finder-comparator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
