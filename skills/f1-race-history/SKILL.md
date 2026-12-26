---
name: f1-race-history
description: "Get the Grand Prix history of any Formula 1 driver or team: date, race, circuit, grid, finishing position, points, laps and status. Built for AI agents, bettors and analysts. Use when the user asks for this data or task, or mentions Formula 1 Race History: Driver & Team Results."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/f1-race-history
---

# Formula 1 Race History: Driver & Team Results

Runs the `trovevault/f1-race-history` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/f1-race-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=f1-race-history).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `drivers` (array): Formula 1 drivers by full name, surname or three-letter code. Format: one name per line. Examples: Max Verstappen, Lando Norris, Charles Leclerc, HAM.
- `teams` (array): Formula 1 teams (constructors) by name. Each race returns one row per team driver. Format: one team per line. Examples: Red Bull, Ferrari, McLaren, Mercedes.
- `maxItems` (integer): How many of the most recent race results to return for each name, newest first. Example: 10 for recent form, 24 for a full season. Each result is one dataset row; team requests return one row per driver.
- `season` (string): Season to read, as its year. Example: 2025. Leave empty to get the most recent races across seasons.

Example:
```json
{
  "drivers": [
    "Max Verstappen"
  ],
  "maxItems": 10
}
```

## Output
Each result can include: `query`, `sport`, `entityType`, `entityId`, `entityName`, `date`, `season`, `round`, `race`, `circuit`, `country`, `driver`, `team`, `grid`, `position`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/f1-race-history"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~f1-race-history/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "drivers": [
    "Max Verstappen"
  ],
  "maxItems": 10
}'
```
