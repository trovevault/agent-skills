---
name: royal-lepage-property-discovery-scraper
description: "Discover public Royal LePage listings by location, sale or rent, and property type. Extract prices, descriptions, rooms, images, agents, and URLs. Use when the user asks for this data or task, or mentions Royal LePage Property Discovery Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/royal-lepage-property-discovery-scraper
---

# Royal LePage Property Discovery Scraper

Runs the `trovevault/royal-lepage-property-discovery-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/royal-lepage-property-discovery-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=royal-lepage-property-discovery-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `location` (string, required): Canadian city or city plus province to search. Examples: Toronto, ON; Vancouver, BC; Calgary, AB; Montreal, QC; Ottawa, ON. Default: Toronto, ON.
- `operation` (string, required): Choose the listing operation to discover. Use sale for properties offered for purchase or rent for rental listings. Default: sale.
- `propertyType` (string, required): Choose the property category to discover. Options: any, apartment, house, land, commercial. Default: any, which returns the broadest listing set supported by Royal LePage.
- `maxItems` (integer): Maximum number of property listings to save, from 1 to 1000. Default: 3. Use small values for quick checks and higher values for broader city-level market discovery.

Example:
```json
{
  "location": "Toronto, ON",
  "operation": "sale",
  "propertyType": "any"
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
      "url": "https://mcp.apify.com/?actors=trovevault/royal-lepage-property-discovery-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~royal-lepage-property-discovery-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "location": "Toronto, ON",
  "operation": "sale",
  "propertyType": "any"
}'
```
