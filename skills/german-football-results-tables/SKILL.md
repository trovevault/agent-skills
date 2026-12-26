---
name: german-football-results-tables
description: "Extracts German football matches, scores, scorers, standings, teams, points, and rounds. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions German Football Results & Tables."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/german-football-results-tables
---

# German Football Results & Tables

Runs the `trovevault/german-football-results-tables` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/german-football-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=german-football-results-tables).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `leagues` (array, required): German football competitions to retrieve. The actor fetches fixtures, scores, and standings for each selected competition, then returns a normalized dataset across men's and women's football.
- `season` (integer): Season start year to retrieve. German football seasons use the first year of the season, so 2025 means the 2025/2026 season for most competitions. Use a recent year such as 2024 or 2025 for the most complete data.
- `round` (integer): Optional round or matchday number to retrieve for match rows. When filled, the actor returns only that matchday or cup round, for example 1 for opening matchday or an early DFB-Pokal round.
- `includeMatches` (boolean): Whether to return match rows with teams, dates, scores, status, winner, and round. Disable this only when you need league tables without fixtures.
- `includeStandings` (boolean): Whether to return current season standings rows for league competitions. The actor ignores standings for DFB-Pokal because cup competitions do not have a league table, and the Round input does not rewind tables to a...
- `maxMatches` (integer): Maximum match rows to return for each selected competition after round filtering. Higher values give a fuller season dataset but produce more rows and take longer.

Example:
```json
{
  "leagues": [
    "bundesliga"
  ]
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/german-football-results-tables"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~german-football-results-tables/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "leagues": [
    "bundesliga"
  ]
}'
```
