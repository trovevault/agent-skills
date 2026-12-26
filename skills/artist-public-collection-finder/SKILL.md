---
name: artist-public-collection-finder
description: "Find public collection records for artists with normalized institutions, creation dates, catalog details, links, images, rights statements, and evidence tiers. Use when the user asks for this data or task, or mentions Artist Public Collection Finder."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/artist-public-collection-finder
---

# Artist Public Collection Finder

Runs the `trovevault/artist-public-collection-finder` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/artist-public-collection-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=artist-public-collection-finder).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `artistNames` (array, required): One or more artist names to search across public collection data. Use common catalog names, for example `Louise Bourgeois`, `Leonardo da Vinci`, `Pablo Picasso`, or `Georgia O'Keeffe`.
- `dateFrom` (integer): Earliest work creation year to include when a machine-readable year is available. Leave blank to include all available dates.
- `dateTo` (integer): Latest work creation year to include when a machine-readable year is available. Leave blank to include all available dates.
- `onlyWorksWithImages` (boolean): When enabled, only returns records with an image URL or thumbnail. Keep disabled for broader research coverage because many official records do not expose reusable images.
- `maxResults` (integer): Maximum number of matching work rows to write for each artist. Use a smaller value for quick checks and a larger value for deeper research exports.

Example:
```json
{
  "artistNames": [
    "Louise Bourgeois",
    "Leonardo da Vinci"
  ]
}
```

## Output
Each result can include: `artistName`, `workTitle`, `institution`, `institutionCountry`, `objectDate`, `objectBeginYear`, `objectEndYear`, `medium`, `dimensions`, `department`, `acquisitionYear`, `creditLine`, `objectUrl`, `imageUrl`, `rightsStatus`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/artist-public-collection-finder"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~artist-public-collection-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "artistNames": [
    "Louise Bourgeois",
    "Leonardo da Vinci"
  ]
}'
```
