---
name: portugal-emergency-wait-times-tracker
description: "Official average emergency waits in Portuguese public hospitals, by health region and day. Includes daily episodes and admission rate, with up to a year of history. Use when the user asks for this data or task, or mentions Portugal SNS Emergency Wait Times Tracker."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/portugal-emergency-wait-times-tracker
---

# Portugal SNS Emergency Wait Times Tracker

Runs the `trovevault/portugal-emergency-wait-times-tracker` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/portugal-emergency-wait-times-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=portugal-emergency-wait-times-tracker).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `districts` (array): Portuguese districts to cover. The SNS publishes waits by health region, so each district returns the row of its region: Lisboa returns Lisboa e Vale do Tejo.
- `days` (integer): How many published days to return, counting back from the latest one. Use 1 for the latest day, 7 for a week, or 365 for a year. Each region and day is one row.

Example:
```json
{
  "districts": [
    "Lisboa"
  ],
  "days": 1
}
```

## Output
Each result can include: `date`, `region`, `districts`, `waitMinutes`, `overloadLevel`, `dailyEpisodes`, `admissionRatePercent`, `lowPriorityPer100k`, `scrapedAt`, `runId`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/portugal-emergency-wait-times-tracker"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~portugal-emergency-wait-times-tracker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "districts": [
    "Lisboa"
  ],
  "days": 1
}'
```
