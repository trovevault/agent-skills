---
name: olympic-medal-event-results-tables
description: "Returns Olympic medal tables, event podiums, sport medal tables, and country event medal breakdowns. Use when the user asks for this data or task, or mentions Olympic Medal & Event Results Tables."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/olympic-medal-event-results-tables
---

# Olympic Medal & Event Results Tables

Runs the `trovevault/olympic-medal-event-results-tables` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/olympic-medal-event-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=olympic-medal-event-results-tables).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `games` (string, required): Choose one Olympic Games edition to collect. Examples: Paris 2024, Tokyo 2020, Beijing 2022, and London 2012. Default: Paris 2024.
- `country` (string): Optional country filter as a country name or NOC code. Examples: USA, Portugal, Brazil, France, and Japan. Leave empty to include all countries.
- `sport` (string): Choose a sport or discipline from the selected Games. Examples: Athletics, Swimming, Judo, and Cycling Track. Leave empty to include all sports.
- `medals` (array): Choose which podium medal types to return. Allowed values: gold, silver, and bronze. Default: all three medal types.
- `maxEvents` (integer): Set the maximum number of matching medal events to process after country, sport, and medal filters. Range: 1 to 500 events. Default: 400.
- `includeTeamMembers` (boolean): Set to true to open event detail pages and extract athlete rows for medal-winning team events. Default: false, which keeps the run focused on medal tables and event podium rows.
- `includeFullEventStandings` (boolean): Set to true to open event detail pages and return full event standings, not only medal rows. Default: false. Use with a sport or country filter for faster, smaller runs.
- `maxEventDetails` (integer): Limit how many event detail pages are opened when team members or full standings are enabled. Range: 1 to 100 pages. Default: 25.

Example:
```json
{
  "games": "Paris 2024",
  "sport": ""
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/olympic-medal-event-results-tables"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~olympic-medal-event-results-tables/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "games": "Paris 2024",
  "sport": ""
}'
```
