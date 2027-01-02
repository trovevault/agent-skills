---
name: spotify-new-music-friday-by-country
description: "Export the latest tracks from supported Spotify New Music Friday playlist pages with position, track, artist, album, release date, and Spotify URL. Use when the user asks for this data or task, or mentions Spotify New Music Friday by Country."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/spotify-new-music-friday-by-country
---

# Spotify New Music Friday by Country

Runs the `trovevault/spotify-new-music-friday-by-country` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/spotify-new-music-friday-by-country?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=spotify-new-music-friday-by-country).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `markets` (array, required): Markets to export. Select one or more supported New Music Friday playlists.

Example:
```json
{
  "markets": [
    "USA",
    "Brazil",
    "Portugal"
  ]
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/spotify-new-music-friday-by-country"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~spotify-new-music-friday-by-country/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "markets": [
    "USA",
    "Brazil",
    "Portugal"
  ]
}'
```
