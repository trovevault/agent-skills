---
name: golf-tournament-history
description: "Get the tournament history of any professional golfer: date, tournament, tour, finishing position, score to par, total strokes, round scores and made or missed cut. Built for AI agents, bettors and analysts. Use when the user asks for this data or task, or mentions Golf Tournament History: PGA, LPGA, DP World & LIV Results."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/golf-tournament-history
---

# Golf Tournament History: PGA, LPGA, DP World & LIV Results

Runs the `trovevault/golf-tournament-history` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/golf-tournament-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=golf-tournament-history).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `players` (array): Golfers by name, ESPN player URL or ESPN id. PGA TOUR, LPGA, DP World Tour and LIV Golf events are combined. Format: one name per line. Examples: Scottie Scheffler, Rory McIlroy, Jon Rahm, Nelly Korda.
- `maxItems` (integer): How many of the most recent tournaments to return for each golfer, newest first. Example: 10 for recent form, 25 for a full season. Each tournament is one dataset row.
- `season` (string): Season to read, as its year. Example: 2025. Leave empty to get the most recent tournaments, going back up to three seasons until maxItems is reached.

Example:
```json
{
  "players": [
    "Scottie Scheffler"
  ],
  "maxItems": 10
}
```

## Output
Each result can include: `query`, `sport`, `tour`, `entityType`, `entityId`, `entityName`, `date`, `tournament`, `position`, `positionNumber`, `toPar`, `totalStrokes`, `rounds`, `madeCut`, `status`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/golf-tournament-history"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~golf-tournament-history/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "players": [
    "Scottie Scheffler"
  ],
  "maxItems": 10
}'
```
