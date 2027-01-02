---
name: apple-music-itunes-charts-by-country
description: "Export Apple Music Top 100 songs and albums and iTunes Store top songs, albums and music videos for 170+ countries, with genre filters, Apple IDs, release dates, artwork and rank movement between runs. Use when the user asks for this data or task, or mentions Apple Music & iTunes Top Charts by Country."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/apple-music-itunes-charts-by-country
---

# Apple Music & iTunes Top Charts by Country

Runs the `trovevault/apple-music-itunes-charts-by-country` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/apple-music-itunes-charts-by-country?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=apple-music-itunes-charts-by-country).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `markets` (array, required): Apple storefronts to export. Apple publishes charts per country, so there is no global chart. Choose All markets to fetch every storefront. Examples: United States and United Kingdom, or Portugal, Brazil and Angola.
- `chart` (string): Which Apple chart to export for each market. Apple Music charts rank streaming plays (Top 100); iTunes charts rank paid downloads (up to 200 positions).
- `genres` (array): Optional genre filters for iTunes charts. Each selected genre adds one genre chart per market; Apple Music charts ignore this field. Examples: Country and Rock for the United States, K-Pop for South Korea and Japan.

Example:
```json
{
  "markets": [
    "United States"
  ]
}
```

## Output
Each result can include: `market`, `chart`, `rank`, `change`, `artist`, `track`, `album`, `genre`, `releaseDate`, `appleUrl`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/apple-music-itunes-charts-by-country"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~apple-music-itunes-charts-by-country/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "markets": [
    "United States"
  ]
}'
```
