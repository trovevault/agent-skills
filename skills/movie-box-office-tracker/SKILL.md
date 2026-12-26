---
name: movie-box-office-tracker
description: "Track domestic weekend and weekly box office rankings, or look up full career performance data for any film like budget, opening weekend, domestic and worldwide gross, and ROI, sourced directly from Box Office Mojo. No API keys. No proxies. Results in seconds. Use when the user asks for this data or task, or mentions Movie Box Office Tracker."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/movie-box-office-tracker
---

# Movie Box Office Tracker

Runs the `trovevault/movie-box-office-tracker` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/movie-box-office-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=movie-box-office-tracker).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `movies` (array, required): Films to look up. Enter titles or IMDb IDs — you can mix both in the same list. For titles shared by multiple films, include the year to avoid ambiguity (e.g. 'Barbie 2023').

Example:
```json
{
  "movies": [
    "Interstellar",
    "The Dark Knight",
    "tt0816692"
  ]
}
```

## Output
Each result can include: `title`, `year`, `distributor`, `mpaaRating`, `productionBudget`, `openingWeekend`, `domesticGross`, `internationalGross`, `worldwideGross`, `roi`, `profitLoss`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/movie-box-office-tracker"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~movie-box-office-tracker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "movies": [
    "Interstellar",
    "The Dark Knight",
    "tt0816692"
  ]
}'
```
