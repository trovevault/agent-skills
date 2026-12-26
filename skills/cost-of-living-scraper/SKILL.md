---
name: cost-of-living-scraper
description: "Compare cost of living across cities worldwide with purchasing power calculations, salary stretch factors, and a Remote Work Score. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Cost of Living Scraper - Remote Work Score & Budget."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/cost-of-living-scraper
---

# Cost of Living Scraper - Remote Work Score & Budget

Runs the `trovevault/cost-of-living-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/cost-of-living-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=cost-of-living-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `cities` (array, required): List of city names to scrape cost of living data for. Use common English names — e.g. 'Lisbon', 'Buenos Aires', 'New York', 'Bali'.
- `referenceSalary` (integer): Your annual salary in USD, used to compute how far it would stretch in each city. Example: 80000 means $80,000/year. The actor returns equivalentSalary (what $80k buys in each city) and salaryStretchFactor (e.g.
- `referenceCurrency` (string): Currency of your reference salary. Used for labelling only — all cost data is normalised to USD for cross-city comparison.
- `maxConcurrency` (integer): Maximum number of concurrent HTTP requests. Keep between 1 and 5 to avoid rate limiting from the data source.

Example:
```json
{
  "cities": [
    "New York",
    "London",
    "Lisbon",
    "Berlin",
    "Bangkok",
    "Buenos Aires",
    "Medellin",
    "Tallinn",
    "Tbilisi",
    "Bali"
  ],
  "referenceSalary": 80000
}
```

## Output
Each result can include: `city`, `country`, `costOfLivingIndex`, `monthlyBudgetEstimate`, `rent1BdrmCentre`, `monthlyUtilities`, `internet`, `purchasingPowerIndex`, `salaryStretchFactor`, `equivalentSalary`, `remoteWorkScore`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/cost-of-living-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~cost-of-living-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "cities": [
    "New York",
    "London",
    "Lisbon",
    "Berlin",
    "Bangkok",
    "Buenos Aires",
    "Medellin",
    "Tallinn",
    "Tbilisi",
    "Bali"
  ],
  "referenceSalary": 80000
}'
```
