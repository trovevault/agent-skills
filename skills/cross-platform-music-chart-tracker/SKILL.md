---
name: cross-platform-music-chart-tracker
description: "Compare Spotify, Apple Music, Shazam and Deezer charts in one dataset: one row per song per country with its rank on each platform, a consensus rank, rank movement and signals such as songs Shazam picks up before streaming. Use when the user asks for this data or task, or mentions Cross-Platform Music Chart Tracker."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/cross-platform-music-chart-tracker
---

# Cross-Platform Music Chart Tracker

Runs the `trovevault/cross-platform-music-chart-tracker` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/cross-platform-music-chart-tracker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=cross-platform-music-chart-tracker).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `markets` (array, required): Markets to compare across platforms. Global uses the Spotify, Shazam and Deezer worldwide charts (Apple Music has no global chart). Examples: Global and United States, or Portugal, Spain and France. Default: Global.
- `platforms` (array): Charts to compare: Spotify daily Top 200, Apple Music Top 100, Shazam Top 200 and Deezer Top 100. Example: Spotify and Shazam to see which discoveries turn into streams. Default: all four.

Example:
```json
{
  "markets": [
    "Portugal"
  ]
}
```

## Output
Each result can include: `market`, `rank`, `change`, `artist`, `track`, `platforms`, `spotifyRank`, `appleMusicRank`, `shazamRank`, `deezerRank`, `spotifyDailyStreams`, `spotifyUrl`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/cross-platform-music-chart-tracker"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~cross-platform-music-chart-tracker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "markets": [
    "Portugal"
  ]
}'
```
