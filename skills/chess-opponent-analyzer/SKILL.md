---
name: chess-opponent-analyzer
description: "Analyzes a chess player's game history and opening repertoire from Lichess, Chess.com, or official tournaments. Extracts ECO statistics, opening trees, performance metrics, recent trends, and surprise detections. Export to PGN or JSON. Use when the user asks for this data or task, or mentions Chess Opponent Analyzer."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/chess-opponent-analyzer
---

# Chess Opponent Analyzer

Runs the `trovevault/chess-opponent-analyzer` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/chess-opponent-analyzer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=chess-opponent-analyzer).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `lichessUsername` (string): The Lichess username of the player to analyze. The actor fetches all available rated games for this player and builds a full opening repertoire analysis.
- `chesscomUsername` (string): The Chess.com username of the player to analyze. The actor fetches games from the Chess.com public API. Example: 'MagnusCarlsen' or 'Hikaru'. Required when platform is 'chesscom' or 'all'.
- `platform` (string): Which platform(s) to fetch games from. 'lichess' uses the free Lichess API (no token required). 'chesscom' uses the public Chess.com API. 'all' fetches from both and merges results.
- `dateFrom` (string): Start of the date range to fetch games from, in ISO format (YYYY-MM-DD). Example: '2024-01-01'. Leave empty to fetch from the beginning of the player's history.
- `dateTo` (string): End of the date range to fetch games from, in ISO format (YYYY-MM-DD). Example: '2024-12-31'. Leave empty to fetch up to today. Useful for studying a player's form before a specific event.
- `timeControls` (array): Which time controls to include. Select multiple to compare repertoire differences across speeds.
- `rated` (string): Whether to include rated games, casual games, or both. Recommendation: use 'rated' -- rated games reflect a player's real preparation and effort. Casual games may include experiments or intentional losses.
- `color` (string): Whether to analyze games where the target player had white, black, or both colors. Use 'both' for a full repertoire overview. Use 'white' or 'black' to study a specific color in depth -- e.g.
- `minOpponentRating` (integer): Only include games where the opponent's rating is at or above this value. Example: 2400 filters out games vs club players and focuses on elite-level games. Set to 0 to include all games.
- `maxGames` (integer): Maximum number of games to fetch and analyze. Higher values give more statistically significant opening frequencies but take longer and cost more. Recommendation: 200-500 for most players.

The Actor has 3 more optional fields, described on its Store page.

Example:
```json
{
  "lichessUsername": "DrNykterstein",
  "dateFrom": "",
  "dateTo": ""
}
```

## Output
Each result can include: `player`, `gamesAnalyzed`, `scrapedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/chess-opponent-analyzer"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~chess-opponent-analyzer/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "lichessUsername": "DrNykterstein",
  "dateFrom": "",
  "dateTo": ""
}'
```
