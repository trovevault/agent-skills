---
name: nfl-game-log
description: "Get NFL game logs for any player or team: date, opponent, home or away, result, score and per-game stats such as passing, rushing and receiving yards. Built for AI agents and analysts. Use when the user asks for this data or task, or mentions NFL Game Log: Player & Team Match History."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/nfl-game-log
---

# NFL Game Log: Player & Team Match History

Runs the `trovevault/nfl-game-log` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/nfl-game-log?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=nfl-game-log).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `players` (array): NFL players by name, ESPN player URL or ESPN id. Format: one name per line. Examples: Patrick Mahomes, Josh Allen, Christian McCaffrey, Justin Jefferson.
- `teams` (array): NFL teams by name, ESPN team URL or ESPN id, for team results without player stats. Format: one team per line. Examples: Kansas City Chiefs, Buffalo Bills, Philadelphia Eagles, Detroit Lions.
- `maxItems` (integer): How many of the most recent games to return for each name, newest first. Example: 10 for recent form, 82 for a full NBA regular season. Each game is one dataset row.
- `season` (string): Season to read, as the year it starts. Example: 2025 for the 2025 season including its playoffs in early 2026. Leave empty to get the most recent games, going back across seasons until maxItems is reached.

Example:
```json
{
  "players": [
    "Patrick Mahomes"
  ],
  "maxItems": 10
}
```

## Output
Each result can include: `query`, `sport`, `entityType`, `entityId`, `entityName`, `team`, `date`, `competition`, `season`, `seasonType`, `opponent`, `opponentId`, `homeAway`, `result`, `score`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/nfl-game-log"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~nfl-game-log/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "players": [
    "Patrick Mahomes"
  ],
  "maxItems": 10
}'
```
