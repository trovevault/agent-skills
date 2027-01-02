---
name: world-cup-results-tables
description: "Extracts World Cup fixtures, results, scores, teams, groups, venues, and tables. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions World Cup Results & Tables."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/world-cup-results-tables
---

# World Cup Results & Tables

Runs the `trovevault/world-cup-results-tables` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/world-cup-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=world-cup-results-tables).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `year` (string, required): World Cup tournament year to retrieve. The default is 2026 for the Canada, Mexico, and USA tournament. Earlier supported tournaments are included for historical dashboards and comparisons.
- `stage` (string): Tournament stage to return. Use all for the full tournament, group for group-stage matches and tables, or knockout for knockout-round match rows only.
- `group` (string): Optional group filter. Leave as all to include every group. Group tables are calculated only from completed group matches.
- `team` (string): Optional team name filter. When filled, match rows include only games where either team contains this text. Leave blank for the full selected tournament scope.
- `includeMatches` (boolean): Whether to return match rows with dates, teams, venues, scores, stage, group, status, and winner.
- `includeGroupTables` (boolean): Whether to calculate and return group standings from completed group-stage matches. Knockout matches never affect group tables.
- `completedOnly` (boolean): When enabled, match rows include only games that already have a full-time score. Group tables are always calculated from completed group-stage matches.
- `maxMatches` (integer): Maximum match rows to return after filters. Use a small value for test runs and scheduled checks, or a larger value for full-tournament exports.

Example:
```json
{
  "year": "2026"
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/world-cup-results-tables"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~world-cup-results-tables/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "year": "2026"
}'
```
