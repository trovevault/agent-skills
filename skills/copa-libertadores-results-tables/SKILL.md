---
name: copa-libertadores-results-tables
description: "Extracts Copa Libertadores fixtures, results, scores, clubs, group-stage standings, and knockout matches. Use when the user asks for this data or task, or mentions Copa Libertadores Results & Tables."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/copa-libertadores-results-tables
---

# Copa Libertadores Results & Tables

Runs the `trovevault/copa-libertadores-results-tables` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/copa-libertadores-results-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=copa-libertadores-results-tables).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `season` (string, required): Supported Copa Libertadores season or edition. New seasons work after the public dataset adds the matching source file and the actor is updated to expose it.
- `stage` (string): Tournament stage to return. League phase is used by UEFA club competitions with a single table.
- `group` (string): Optional exact group filter such as Group A. Leave blank or all to include every group or league-phase table.
- `team` (string): Optional team or club name filter. Match rows include games where either team contains this text.
- `includeMatches` (boolean): Whether to return match rows with dates, teams, scores, stage, round, status, and winner.
- `includeStandings` (boolean): Whether to calculate standings from completed group-stage or league-phase matches.
- `completedOnly` (boolean): When enabled, match rows include only games that already have a full-time score. Standings are always calculated from completed matches.
- `maxMatches` (integer): Maximum match rows to return after filters. Use a small value for test runs and a larger value for full exports.

Example:
```json
{
  "season": "2026"
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/copa-libertadores-results-tables"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~copa-libertadores-results-tables/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "season": "2026"
}'
```
