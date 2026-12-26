---
name: competitor-intelligence-scraper---funnel-pricing-conversion
description: Scrape any competitor's public website and extract full conversion intelligence - sales funnel structure, lead magnets, CTAs at every stage, pricing model, upsells, cross-sells, social proof signals, and conversion tactics - all in one structured JSON report per competitor.
---

# Competitor Intelligence Scraper – Funnel, Pricing & Conversion (`trovevault/competitor-intelligence-scraper---funnel-pricing-conversion`)

> **Vertical:** Specialized Scrapers & Market Intelligence  
> **Apify Store:** https://apify.com/trovevault/competitor-intelligence-scraper---funnel-pricing-conversion?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=competitor-intelligence-scraper---funnel-pricing-conversion  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/competitor-intelligence-scraper---funnel-pricing-conversion`

## When to use this skill
Use `trovevault/competitor-intelligence-scraper---funnel-pricing-conversion` whenever a user or agent needs to:
- Scrape any competitor's public website and extract full conversion intelligence - sales funnel structure, lead magnets, CTAs at every stage, pricing model, upsells, cross-sells, social proof signals, and conversion tactics - all in one structured JSON report per competitor.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-competitor-intelligence-scraper---funnel-pricing-conversion": {
      "url": "https://mcp.apify.com/?actors=trovevault/competitor-intelligence-scraper---funnel-pricing-conversion"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~competitor-intelligence-scraper---funnel-pricing-conversion/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
