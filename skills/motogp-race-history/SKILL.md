---
name: motogp-race-history
description: "Get the race history of any MotoGP, Moto2 or Moto3 rider: date, Grand Prix, circuit, race or sprint, finishing position, points, laps, gap and team. Built for AI agents, bettors and analysts. Use when the user asks for this data or task, or mentions MotoGP Race History: Rider Results incl. Sprints."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/motogp-race-history
---

# MotoGP Race History: Rider Results incl. Sprints

Runs the `trovevault/motogp-race-history` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/motogp-race-history?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=motogp-race-history).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `riders` (array): Current MotoGP, Moto2 or Moto3 riders by full name, surname or race number. Format: one name per line. Examples: Marc Marquez, Francesco Bagnaia, Pedro Acosta, 93.
- `maxItems` (integer): How many of the most recent races and sprints to return for each rider, newest first. Example: 10 for recent form, 44 for a full season of races and sprints. Each session is one dataset row.
- `season` (string): Season to read, as its year. Example: 2025. Leave empty to get the most recent races, going back up to four seasons.

Example:
```json
{
  "riders": [
    "Marc Marquez"
  ],
  "maxItems": 10
}
```

## Output
Each result can include: `query`, `sport`, `category`, `entityType`, `entityId`, `entityName`, `date`, `season`, `event`, `eventShortName`, `circuit`, `country`, `session`, `position`, `classified`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/motogp-race-history"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~motogp-race-history/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "riders": [
    "Marc Marquez"
  ],
  "maxItems": 10
}'
```
