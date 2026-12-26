---
name: chess-ratings-aggregator
description: Aggregate chess player ratings from FIDE, Chess.com, Lichess, and optional 2700chess. Compare side-by-side ratings, age insights, gap to the top, countries, titles, and source usernames for top lists or single-player lookup. Export data, run via API, schedule runs, or integrate with tools.
---

# Chess Ratings Aggregator (`trovevault/chess-ratings-aggregator`)

> **Vertical:** Sales Ops & Revenue Intelligence  
> **Apify Store:** https://apify.com/trovevault/chess-ratings-aggregator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=chess-ratings-aggregator  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/chess-ratings-aggregator`

## When to use this skill
Use `trovevault/chess-ratings-aggregator` whenever a user or agent needs to:
- Aggregate chess player ratings from FIDE, Chess.com, Lichess, and optional 2700chess. Compare side-by-side ratings, age insights, gap to the top, countries, titles, and source usernames for top lists or single-player lookup. Export data, run via API, schedule runs, or integrate with tools.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-chess-ratings-aggregator": {
      "url": "https://mcp.apify.com/?actors=trovevault/chess-ratings-aggregator"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~chess-ratings-aggregator/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
