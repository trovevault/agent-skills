---
name: spotify-daily-top-200-charts-by-country
description: "Export Spotify Daily & Weekly Top 200 chart rows across 70+ countries with ranks, movement, daily/weekly/total streams, new-entry flags, and optional track metadata enrichment. Use when the user asks for this data or task, or mentions Spotify Top 200 Charts Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/spotify-daily-top-200-charts-by-country
---

# Spotify Top 200 Charts Scraper

Runs the `trovevault/spotify-daily-top-200-charts-by-country` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/spotify-daily-top-200-charts-by-country?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=spotify-daily-top-200-charts-by-country).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `markets` (array, required): Spotify chart markets to export. Choose All markets to fetch every supported market.
- `chartType` (string): Select Daily Top 200 (default) or Weekly Top 200.
- `topN` (integer): Limit output to the top N ranked songs per market (for example 10 for Top 10, 50 for Top 50, or 200 for the full chart). Default: 200.
- `newEntriesOnly` (boolean): When enabled, returns only songs marked as NEW entries on the selected chart.
- `artistFilter` (array): Optional list of artist names (case-insensitive partial match). Leave empty to return all artists.
- `trackFilter` (array): Optional list of track titles or keywords (case-insensitive partial match). Leave empty to return all tracks.
- `minStreams` (integer): Exclude songs with fewer than this many daily (or weekly) streams. Leave empty for no minimum.
- `includeTrackDetails` (boolean): Enriches each unique track with HD coverImage, releaseDate, durationMs/durationFormatted, isExplicit, allArtists (with Spotify URLs), audioPreviewUrl, and hasMusicVideo.

Example:
```json
{
  "markets": [
    "Global",
    "United States",
    "Brazil",
    "Portugal"
  ],
  "chartType": "daily"
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/spotify-daily-top-200-charts-by-country"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~spotify-daily-top-200-charts-by-country/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "markets": [
    "Global",
    "United States",
    "Brazil",
    "Portugal"
  ],
  "chartType": "daily"
}'
```
