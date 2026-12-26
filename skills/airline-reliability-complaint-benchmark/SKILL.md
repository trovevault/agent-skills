---
name: airline-reliability-complaint-benchmark
description: "Rank U.S. airlines by on-time performance, cancellations, complaints, and mishandled baggage using the latest official DOT report. Use when the user asks for this data or task, or mentions Airline Reliability & Complaint Benchmark."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/airline-reliability-complaint-benchmark
---

# Airline Reliability & Complaint Benchmark

Runs the `trovevault/airline-reliability-complaint-benchmark` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/airline-reliability-complaint-benchmark?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=airline-reliability-complaint-benchmark).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `market` (string): Choose All markets for international comparison, or one market for a country-specific benchmark. International scores normalize each airline's position within its local peer cohort.
- `airlines` (array): Select airlines from one or several countries. Labels include the market code. Leave empty to return every comparable airline in the chosen scope.
- `reportUrl` (string): Optional official report URL for a historical backfill when one specific market is selected. It cannot be combined with All markets.

Example:
```json
{
  "market": "united_states",
  "airlines": [
    "delta",
    "united"
  ]
}
```

## Output
Each result can include: `crossMarketRank`, `crossMarketScore`, `marketRank`, `marketCohortSize`, `airline`, `market`, `reportDataMonth`, `benchmarkScore`, `riskTier`, `onTimeArrivalPercent`, `cancellationPercent`, `complaintsPer100kScheduledOperations`, `mishandledBagsPer100Enplaned`, `scoreChange`, `rankChange`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/airline-reliability-complaint-benchmark"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~airline-reliability-complaint-benchmark/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "market": "united_states",
  "airlines": [
    "delta",
    "united"
  ]
}'
```
