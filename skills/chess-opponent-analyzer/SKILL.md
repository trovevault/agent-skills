---
name: chess-opponent-analyzer
description: Analyzes a chess player's game history and opening repertoire from Lichess, Chess.com, or official tournaments. Extracts ECO statistics, opening trees, performance metrics, recent trends, and surprise detections. Export to PGN or JSON.
---

# Chess Opponent Analyzer (`trovevault/chess-opponent-analyzer`)

> **Vertical:** Data Validation & Stateless ETL  
> **Apify Store:** https://apify.com/trovevault/chess-opponent-analyzer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=chess-opponent-analyzer  
> **MCP Endpoint:** `https://mcp.apify.com/?actors=trovevault/chess-opponent-analyzer`

## When to use this skill
Use `trovevault/chess-opponent-analyzer` whenever a user or agent needs to:
- Analyzes a chess player's game history and opening repertoire from Lichess, Chess.com, or official tournaments. Extracts ECO statistics, opening trees, performance metrics, recent trends, and surprise detections. Export to PGN or JSON.

## Key input parameters
- Accepts JSON input matching the Actor input schema.

## Run via Apify MCP
Add this Actor to any MCP-compatible client (Claude Code, Cursor, Windsurf, Antigravity):
```json
{
  "mcpServers": {
    "apify-chess-opponent-analyzer": {
      "url": "https://mcp.apify.com/?actors=trovevault/chess-opponent-analyzer"
    }
  }
}
```

## Run via REST API (Sync)
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~chess-opponent-analyzer/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```
