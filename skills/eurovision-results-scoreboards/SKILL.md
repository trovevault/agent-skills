---
name: eurovision-results-scoreboards
description: "Extract Eurovision Song Contest rankings, running order, total points, jury points, public points, and optional country-by-country vote details. Use when the user asks for this data or task, or mentions Eurovision Results & Scoreboards."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/eurovision-results-scoreboards
---

# Eurovision Results & Scoreboards

Runs the `trovevault/eurovision-results-scoreboards` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/eurovision-results-scoreboards?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=eurovision-results-scoreboards).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `startYear` (integer, required): Set the first Eurovision Song Contest year to retrieve. Range: 1956 to 2030. Examples: 2025 for a compact current-year run or 1956 for a full historical export. Default: 2025.
- `endYear` (integer, required): Set the last Eurovision Song Contest year to retrieve. Range: 1956 to 2030. Use the same value as Start Year for one contest; wider ranges return more rows. Default: 2025.
- `stages` (array): Choose which contest stages to include in result rows. Use final-only for the cleanest one-row-per-finalist export, or all stages for semi-final plus final analysis. Default: final.
- `includeVoteDetails` (boolean): Set to true to write individual country-by-country scoreboard rows for score types such as total, public, and jury. Default: false, which keeps only compact result rows in the main dataset.

Example:
```json
{
  "startYear": 2025,
  "endYear": 2025,
  "stages": [
    "final"
  ]
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/eurovision-results-scoreboards"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~eurovision-results-scoreboards/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "startYear": 2025,
  "endYear": 2025,
  "stages": [
    "final"
  ]
}'
```
