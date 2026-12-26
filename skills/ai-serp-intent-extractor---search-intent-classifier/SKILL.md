---
name: ai-serp-intent-extractor---search-intent-classifier
description: Scrape Google SERPs and classify search intent as informational, transactional, commercial, navigational, local, or comparative, with intent confidence, funnel stage, content type recommendations, SERP features, and organic results.
---

# SERP Intent Extractor - Search Intent Classifier (`trovevault/ai-serp-intent-extractor---search-intent-classifier`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/ai-serp-intent-extractor---search-intent-classifier?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ai-serp-intent-extractor---search-intent-classifier  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/ai-serp-intent-extractor---search-intent-classifier`

## When to use this skill
Use `trovevault/ai-serp-intent-extractor---search-intent-classifier` whenever a user or agent needs to:
- Scrape Google SERPs and classify search intent as informational, transactional, commercial, navigational, local, or comparative, with intent confidence, funnel stage, content type recommendations, SERP features, and organic results.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-ai-serp-intent-extractor---search-intent-classifier": {
      "url": "https://mcp.apify.com/?actors=trovevault/ai-serp-intent-extractor---search-intent-classifier"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ai-serp-intent-extractor---search-intent-classifier/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
