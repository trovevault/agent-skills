---
name: tour-de-france-stage-classification-tables
description: "Returns Tour de France stage results and stage-by-stage GC, points, mountains, young rider, and team standings. Use when the user asks for this data or task, or mentions Tour de France Stage & Classification Tables."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/tour-de-france-stage-classification-tables
---

# Tour de France Stage & Classification Tables

Runs the `trovevault/tour-de-france-stage-classification-tables` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/tour-de-france-stage-classification-tables?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=tour-de-france-stage-classification-tables).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `year` (integer, required): Tour de France edition to return. The archive covers 1903 to 1914, 1919 to 1939, and 1947 to 2026. Any other year returns no rows and a message with the available years. Recent editions have the most complete tables.
- `stage` (string): Use all for every stage of the edition, or enter a stage number such as 1, 12, or 21. Stage-specific classification rows represent standings after that stage.
- `classifications` (array): Result tables to return. Stage gives the stage result. General, points, mountains, young rider, and team give the standing after each selected stage. Older editions do not have every table.
- `maxRank` (integer): Highest rank returned for each selected table. Use 1 for winners/leaders, 10 to 25 for compact analysis, or a higher value for fuller tables.
- `proxyConfiguration` (object): Not used. The Actor reads a bundled archive and makes no requests to other websites. The field is kept so that saved inputs keep working.

Example:
```json
{
  "year": 2024
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/tour-de-france-stage-classification-tables"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~tour-de-france-stage-classification-tables/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "year": 2024
}'
```
