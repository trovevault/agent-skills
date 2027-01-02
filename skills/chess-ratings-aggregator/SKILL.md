---
name: chess-ratings-aggregator
description: "Aggregate chess player ratings from FIDE, Chess.com, Lichess, and optional 2700chess. Compare side-by-side ratings, age insights, gap to the top, countries, titles, and source usernames for top lists or single-player lookup. Export data, run via API, schedule runs, or integrate with tools. Use when the user asks for this data or task, or mentions Chess Ratings Aggregator."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/chess-ratings-aggregator
---

# Chess Ratings Aggregator

Runs the `trovevault/chess-ratings-aggregator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/chess-ratings-aggregator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=chess-ratings-aggregator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `mode` (string): Choose 'Top players' to fetch a leaderboard of top N players, or 'Single player' to look up one player by name or FIDE ID across all sources.
- `topN` (integer): Number of top players to fetch when mode is 'Top players'. Default 100. Uses FIDE's official full rating list download, so values like 500 or country-specific top 10s are supported, with runtime scaling roughly linearly.
- `playerName` (string): When mode is 'Single player', the player's name (FIDE format 'Lastname, Firstname' or common format 'Firstname Lastname'). Ignored in 'Top players' mode.
- `fideId` (string): Alternative to player name when mode is 'Single player'. Most reliable lookup method - e.g. 1503014 for Magnus Carlsen.
- `timeControl` (string): Primary time control for FIDE top list ranking. Chess.com and Lichess return all time controls regardless of this setting.
- `filterByCountry` (array): ISO3 country codes to filter by (e.g. NOR, USA, IND). Leave empty for all countries.
- `filterByGender` (string): Filter by gender in FIDE data. 'All' returns both, 'Women' uses FIDE women's top lists, 'Men' uses open lists (which can include women).
- `includeChessCom` (boolean): Fetch Chess.com ratings (bullet, blitz, rapid) and FIDE rating from Chess.com profile. Uses free public API.
- `includeLichess` (boolean): Fetch Lichess ratings (classical, rapid, blitz, bullet) and per-day rating history. Uses free public API.
- `include2700chess` (boolean): Fetch live classical ratings from 2700chess.com. Requires PlaywrightCrawler with residential proxy to bypass Cloudflare. Adds approximately 0.30 USD to run cost and 2 minutes runtime. Opt-in.

Example:
```json
{
  "mode": "player",
  "topN": 1,
  "playerName": "Magnus Carlsen",
  "fideId": "1503014",
  "includeChessCom": false,
  "includeLichess": false
}
```

## Output
Each result can include: `name`, `fideId`, `country`, `age`, `ratings`, `insights`, `runId`, `scrapedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/chess-ratings-aggregator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~chess-ratings-aggregator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "mode": "player",
  "topN": 1,
  "playerName": "Magnus Carlsen",
  "fideId": "1503014",
  "includeChessCom": false,
  "includeLichess": false
}'
```
