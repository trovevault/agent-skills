---
name: century21-portugal-property-scraper
description: "Discover public Century 21 Portugal property listings by location, operation, and property type. Extract descriptions, prices, areas, rooms, features, images, agency names, and URLs. Use when the user asks for this data or task, or mentions Century 21 Portugal Property Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/century21-portugal-property-scraper
---

# Century 21 Portugal Property Scraper

Runs the `trovevault/century21-portugal-property-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/century21-portugal-property-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=century21-portugal-property-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `location` (string, required): City, region, or country to search. Use English names when possible, for example Lisbon, Portugal; Porto; Madrid; United States. City-level searches are usually more precise and stable than whole-country searches.
- `operation` (string, required): Choose whether to discover properties offered for sale or for rent.
- `propertyType` (string, required): Choose the type of property to discover. Use Any to return the broadest listing set supported by Century 21 Portugal.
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
      "url": "https://mcp.apify.com/?actors=trovevault/century21-portugal-property-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~century21-portugal-property-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "location": "Lisbon, Portugal",
  "operation": "sale",
  "propertyType": "apartment"
}'
```
