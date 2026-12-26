---
name: soccer-match-history
description: "Get football (soccer) match history for any player or club: date, competition, opponent, home or away, result, score and per-match player stats such as goals, assists and shots. Built for AI agents and analysts. Use when the user asks for this data or task, or mentions Football (Soccer) Match History: Player & Team Results."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/soccer-match-history
---

# Football (Soccer) Match History: Player & Team Results

Runs the `trovevault/soccer-match-history` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/soccer-match-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=soccer-match-history).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `players` (array): Football (soccer) players by name, ESPN player URL or ESPN id. Format: one name per line. Examples: Bukayo Saka, Erling Haaland, Kylian Mbappe, Lamine Yamal.
- `teams` (array): Clubs by name, ESPN club URL or ESPN id. Covers the club's domestic league plus Champions League, Europa League and Conference League. Format: one club per line. Examples: Arsenal, Real Madrid, Benfica, Bayern Munich.
- `maxItems` (integer): How many of the most recent matches to return for each name, newest first. Example: 10 for recent form, 82 for a full NBA regular season. Each matche is one dataset row.
- `season` (string): Season to read, as the year it starts. Example: 2025 for 2025-26. Leave empty to get the most recent matches, going back across seasons until maxItems is reached.

Example:
```json
{
  "players": [
    "Bukayo Saka"
  ],
  "maxItems": 10
}
```

## Output
Each result can include: `query`, `sport`, `entityType`, `entityId`, `entityName`, `team`, `date`, `competition`, `season`, `stage`, `opponent`, `opponentId`, `homeAway`, `result`, `score`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/soccer-match-history"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~soccer-match-history/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "players": [
    "Bukayo Saka"
  ],
  "maxItems": 10
}'
```
