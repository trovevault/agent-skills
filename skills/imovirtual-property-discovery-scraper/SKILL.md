---
name: imovirtual-property-discovery-scraper
description: "Discover public Imovirtual property listings by location, operation, and property type. Extract prices, areas, rooms, seller labels, images, and listing URLs. Use when the user asks for this data or task, or mentions Imovirtual Property Discovery Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/imovirtual-property-discovery-scraper
---

# Imovirtual Property Discovery Scraper

Runs the `trovevault/imovirtual-property-discovery-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/imovirtual-property-discovery-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=imovirtual-property-discovery-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `location` (string, required): City, region, or country to search. Use English names when possible, for example Lisbon, Portugal; Porto; Madrid; United States. City-level searches are usually more precise and stable than whole-country searches.
- `operation` (string, required): Choose whether to discover properties offered for sale or for rent.
- `propertyType` (string, required): Choose the type of property to discover. Use Any to return the broadest listing set supported by Imovirtual.
- `maxItems` (integer): Maximum number of property listings to return. Use smaller values for quick checks and higher values for broader market discovery.

Example:
```json
{
  "location": "Lisbon, Portugal",
  "operation": "sale",
  "propertyType": "apartment"
}
```

## Output
Each result can include: `title`, `price`, `areaM2`, `bedrooms`, `url`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/imovirtual-property-discovery-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~imovirtual-property-discovery-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "location": "Lisbon, Portugal",
  "operation": "sale",
  "propertyType": "apartment"
}'
```
