---
name: michelin-restaurant-finder
description: "Extract structured data from the Michelin Guide, including restaurant name, Michelin distinction, cuisine type, price range, and location for any of 54 major cities worldwide. No API key required. Use when the user asks for this data or task, or mentions Michelin Restaurant Finder."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/michelin-restaurant-finder
---

# Michelin Restaurant Finder

Runs the `trovevault/michelin-restaurant-finder` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/michelin-restaurant-finder?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=michelin-restaurant-finder).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `cities` (array): One or more cities to scrape. Each city maps to the official Michelin Guide region page (e.g. 'Paris' covers Île-de-France, 'Milan' covers Lombardia). Leave empty to scrape all available cities.
- `distinctions` (array): Filter by Michelin distinction. Leave empty to include all restaurants (including those without stars). Bib Gourmand = great quality at moderate price. Green Star = commitment to sustainability.
- `maxRestaurantsPerCity` (integer): Maximum number of restaurants to return per city. Set to 0 for no limit.

Example:
```json
{
  "cities": [
    "Lisbon"
  ],
  "distinctions": [],
  "maxRestaurantsPerCity": 3
}
```

## Output
Each result can include: `city`, `name`, `distinction`, `cuisine`, `priceRange`, `location`, `michelinUrl`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/michelin-restaurant-finder"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~michelin-restaurant-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "cities": [
    "Lisbon"
  ],
  "distinctions": [],
  "maxRestaurantsPerCity": 3
}'
```
