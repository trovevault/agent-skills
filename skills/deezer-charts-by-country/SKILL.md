---
name: deezer-charts-by-country
description: "Export the official Deezer Top 100 chart for 70+ countries and worldwide, with ISRC codes, Deezer track IDs, popularity scores, audio previews and rank movement between runs. Use when the user asks for this data or task, or mentions Deezer Top Charts by Country."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/deezer-charts-by-country
---

# Deezer Top Charts by Country

Runs the `trovevault/deezer-charts-by-country` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/deezer-charts-by-country?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=deezer-charts-by-country).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `markets` (array, required): Deezer chart markets to export. Global is Deezer's Top Worldwide chart. Choose All markets to fetch every country chart. Examples: France and Germany, where Deezer is strongest, or Global and Brazil. Default: Global.

Example:
```json
{
  "markets": [
    "Global"
  ]
}
```

## Output
Each result can include: `market`, `rank`, `change`, `artist`, `track`, `album`, `isrc`, `deezerUrl`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/deezer-charts-by-country"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~deezer-charts-by-country/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "markets": [
    "Global"
  ]
}'
```
