---
name: remote-work-hub-market-analyzer
description: "Compare cities for remote work and coworking market opportunity with opportunityScore, benchmark deltas, internetQualityScore, and recommendedAction. Use when the user asks for this data or task, or mentions Remote Work Hub Market Analyzer."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/remote-work-hub-market-analyzer
---

# Remote Work Hub Market Analyzer

Runs the `trovevault/remote-work-hub-market-analyzer` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/remote-work-hub-market-analyzer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=remote-work-hub-market-analyzer).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `locations` (array, required): Cities to analyze for remote-work market opportunity. Use city and country when possible, for example `Lisbon, Portugal`, `Porto, Portugal`, or `Barcelona, Spain`. The actor returns one decision row per location.
- `buyerProfile` (string): The business profile behind the analysis. A coworking operator sees a different opportunity score than a tourism board, coliving operator, real estate developer, or remote team.
- `benchmarkAgainst` (array): Cities to use as a comparison set. This makes the output relative, for example whether Lisbon is above or below Porto on coworking supply, workspace density, community momentum, and opportunity score.

Example:
```json
{
  "locations": [
    "Lisbon, Portugal"
  ],
  "buyerProfile": "coworking_operator",
  "benchmarkAgainst": [
    "Porto, Portugal"
  ]
}
```

## Output
Each result can include: `location`, `city`, `country`, `region`, `buyerProfile`, `opportunityScore`, `marketStage`, `recommendedAction`, `relativePosition`, `benchmarkAgainst`, `betterThanBenchmarksOn`, `worseThanBenchmarksOn`, `osmCoworkingCount`, `coworkingSupplyScore`, `coworkingSupplySignal`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/remote-work-hub-market-analyzer"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~remote-work-hub-market-analyzer/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "locations": [
    "Lisbon, Portugal"
  ],
  "buyerProfile": "coworking_operator",
  "benchmarkAgainst": [
    "Porto, Portugal"
  ]
}'
```
