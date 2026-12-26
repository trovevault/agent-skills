---
name: turkey-football-results-tables
description: "Extracts Turkey football matches, scores, standings, teams, points, and rounds. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Turkey Football Results & Tables."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/turkey-football-results-tables
---

# Turkey Football Results & Tables

Runs the `trovevault/turkey-football-results-tables` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/turkey-football-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=turkey-football-results-tables).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `leagues` (array, required): Turkey football competitions to retrieve. The actor fetches season fixtures and results, then calculates standings from completed matches.
- `season` (integer): Season start year to retrieve. Turkey football seasons use the first year of the season, so 2025 means the 2025/2026 season for supported competitions. Use a recent year such as 2024 or 2025 for the most complete data.
- `round` (integer): Optional round or matchday number to retrieve for match rows. When filled, the actor returns only that matchday, for example 1 for opening matchday. Leave blank to retrieve all matches in the selected season.
- `includeMatches` (boolean): Whether to return match rows with teams, dates, scores, status, winner, and round. Disable this only when you need league tables without fixtures. Recommended: keep enabled for matchday feeds and dashboards.
- `includeStandings` (boolean): Whether to calculate and return standings rows for selected league competitions. The table is calculated from completed full-time results in the selected season.
- `maxMatches` (integer): Maximum match rows to return for each selected competition after round filtering. Higher values give a fuller season dataset but produce more rows and take longer.

Example:
```json
{
  "leagues": [
    "super-lig"
  ]
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/turkey-football-results-tables"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~turkey-football-results-tables/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "leagues": [
    "super-lig"
  ]
}'
```
