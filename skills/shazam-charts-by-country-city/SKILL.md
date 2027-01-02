---
name: shazam-charts-by-country-city
description: "Export Shazam Top 200 charts for 70 countries and the world, Top 50 charts for 175 cities and genre charts, with rank movement, new entries and peak positions to spot songs people discover before streaming charts. Use when the user asks for this data or task, or mentions Shazam Charts Scraper by Country, City & Genre."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/shazam-charts-by-country-city
---

# Shazam Charts Scraper by Country, City & Genre

Runs the `trovevault/shazam-charts-by-country-city` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/shazam-charts-by-country-city?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=shazam-charts-by-country-city).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `markets` (array, required): Shazam Top 200 markets to export. Global is the worldwide chart. Choose All markets to fetch every country Shazam publishes. Examples: Global and United States, or Portugal and Brazil. Default: Global.
- `cities` (array): Optional cities to export the Shazam Top 50 for, one per line. Names are matched ignoring case and accents, and the city's country does not need to be in Markets.
- `genres` (array): Optional genre charts to export for each selected market that publishes them; unavailable combinations are skipped. Examples: Pop and Dance with Global, Country with United States. Default: empty.

Example:
```json
{
  "markets": [
    "Portugal"
  ],
  "cities": [
    "Lisbon"
  ]
}
```

## Output
Each result can include: `market`, `chart`, `rank`, `change`, `artist`, `track`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/shazam-charts-by-country-city"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~shazam-charts-by-country-city/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "markets": [
    "Portugal"
  ],
  "cities": [
    "Lisbon"
  ]
}'
```
