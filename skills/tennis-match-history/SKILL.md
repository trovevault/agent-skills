---
name: tennis-match-history
description: "Get the match history of any ATP or WTA tennis player: date, tournament, round, opponent, seeds, result and set-by-set score with tiebreaks. Built for AI agents, bettors and analysts. Use when the user asks for this data or task, or mentions Tennis Match History: ATP & WTA Player Results."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/tennis-match-history
---

# Tennis Match History: ATP & WTA Player Results

Runs the `trovevault/tennis-match-history` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/tennis-match-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=tennis-match-history).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `players` (array): ATP or WTA players by name, ESPN player URL or ESPN id. The tour is detected automatically. Format: one name per line. Examples: Jannik Sinner, Carlos Alcaraz, Iga Swiatek, Aryna Sabalenka.
- `maxItems` (integer): How many of the most recent matches to return for each name, newest first. Example: 10 for recent form, 82 for a full NBA regular season. Each matche is one dataset row.
- `season` (string): Calendar year to read. Example: 2025. Leave empty to get the most recent matches, going back up to three seasons until maxItems is reached.

Example:
```json
{
  "players": [
    "Jannik Sinner"
  ],
  "maxItems": 10
}
```

## Output
Each result can include: `query`, `sport`, `tour`, `entityType`, `entityId`, `entityName`, `date`, `tournament`, `location`, `indoor`, `round`, `statusDetail`, `matchType`, `seed`, `opponent`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/tennis-match-history"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~tennis-match-history/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "players": [
    "Jannik Sinner"
  ],
  "maxItems": 10
}'
```
