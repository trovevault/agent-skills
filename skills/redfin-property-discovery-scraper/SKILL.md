---
name: redfin-property-discovery-scraper
description: "Discover public Redfin sale listings by location and property type. Extract descriptions, prices, areas, rooms, features, images, brokers, and URLs. Use when the user asks for this data or task, or mentions Redfin Property Discovery Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/redfin-property-discovery-scraper
---

# Redfin Property Discovery Scraper

Runs the `trovevault/redfin-property-discovery-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/redfin-property-discovery-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=redfin-property-discovery-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `location` (string, required): US city or ZIP code to search. Supported cities: New York, NY; Los Angeles, CA; Chicago, IL; Houston, TX; Phoenix, AZ; Philadelphia, PA; San Antonio, TX; San Diego, CA; Dallas, TX; Austin, TX; and Seattle, WA.
- `operation` (string, required): Only properties for sale are supported. Rentals are not.
- `propertyType` (string, required): Type of property to return. Apartment includes condos, co-ops, and townhouses. House includes multi-family and manufactured homes.
- `maxItems` (integer): Maximum number of property listings to return. Use smaller values for quick checks and higher values for broader market discovery.

Example:
```json
{
  "location": "New York, NY",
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
      "url": "https://mcp.apify.com/?actors=trovevault/redfin-property-discovery-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~redfin-property-discovery-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "location": "New York, NY",
  "operation": "sale",
  "propertyType": "apartment"
}'
```
