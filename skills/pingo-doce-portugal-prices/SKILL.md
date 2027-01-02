---
name: pingo-doce-portugal-prices
description: "Scrape current Pingo Doce Portugal product prices, promotions, brands, package sizes, unit prices, images, and URLs. Use when the user asks for this data or task, or mentions Pingo Doce Portugal Prices Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/pingo-doce-portugal-prices
---

# Pingo Doce Portugal Prices Scraper

Runs the `trovevault/pingo-doce-portugal-prices` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/pingo-doce-portugal-prices?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=pingo-doce-portugal-prices).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `keyword` (string): Search Pingo Doce product names and catalog text. Examples: leite, café, arroz, and detergente. If omitted, Brand can still filter results; if both fields are empty, the Actor scrapes the complete catalog.
- `brand` (string): Filter the displayed brand using case- and accent-insensitive free text. Examples: Pingo Doce, Mimosa, Delta, and Compal. If omitted, products from every brand matching Keyword are returned.
- `maxProductsPerSupermarket` (integer): Maximum products returned from Pingo Doce. The small default keeps tests fast; raise it up to 20000 for deeper catalog runs.
- `proxyConfiguration` (object): Configure Apify Proxy only when Pingo Doce repeatedly blocks direct cloud requests. If omitted, the Actor connects directly, which is the recommended and lowest-cost default.

Example:
```json
{
  "keyword": "leite",
  "maxProductsPerSupermarket": 20
}
```

## Output
Each result can include: `supermarket`, `productId`, `productName`, `brand`, `category`, `packageSize`, `price`, `discountPrice`, `unitPrice`, `currency`, `url`, `imageUrl`, `runId`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/pingo-doce-portugal-prices"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~pingo-doce-portugal-prices/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "keyword": "leite",
  "maxProductsPerSupermarket": 20
}'
```
