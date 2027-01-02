---
name: steam-game-price-tracker
description: "Scrape current Steam prices, active sale discounts, user review scores, Metacritic scores, and game metadata for any list of games. Accepts game titles or numeric Steam App IDs. Use it to monitor Steam sales, build game deal alerts, benchmark pricing across regions, or enrich a game catalog. Use when the user asks for this data or task, or mentions Steam Game Price Tracker."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/steam-game-price-tracker
---

# Steam Game Price Tracker

Runs the `trovevault/steam-game-price-tracker` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/steam-game-price-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=steam-game-price-tracker).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `games` (array, required): List of game titles or numeric Steam App IDs to look up. You can mix titles and IDs in the same list. To find a game's App ID, open its Steam store page — the number in the URL is the ID (e.g.
- `country` (string): Two-letter ISO 3166-1 country code for regional pricing and currency. Examples: us (USD), gb (GBP), de (EUR), fr (EUR), au (AUD), br (BRL), jp (JPY). Default: us

Example:
```json
{
  "games": [
    "Cyberpunk 2077",
    "730",
    "Elden Ring"
  ]
}
```

## Output
Each result can include: `query`, `appId`, `title`, `url`, `isFree`, `currency`, `currentPrice`, `originalPrice`, `discountPercent`, `reviewScore`, `reviewSummary`, `totalReviews`, `metacriticScore`, `releaseDate`, `developer`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/steam-game-price-tracker"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~steam-game-price-tracker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "games": [
    "Cyberpunk 2077",
    "730",
    "Elden Ring"
  ]
}'
```
