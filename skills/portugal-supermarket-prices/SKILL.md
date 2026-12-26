---
name: portugal-supermarket-prices
description: "Scrape current product and promotional prices from Continente, Auchan, and Pingo Doce in one normalized dataset. Use when the user asks for this data or task, or mentions Portugal Supermarket Prices Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/portugal-supermarket-prices
---

# Portugal Supermarket Prices Scraper

Runs the `trovevault/portugal-supermarket-prices` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/portugal-supermarket-prices?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=portugal-supermarket-prices).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `supermarkets` (array, required): Choose one or more Portuguese supermarket catalogs to scrape in the same run. Options: Continente, Auchan, and Pingo Doce. Default: all three; the Console prefill uses Continente for a faster first test.
- `keyword` (string): Search product names and catalog text. Examples: leite, café, arroz, and detergente. If omitted, Brand can still filter results; if both fields are empty, the Actor scrapes the complete selected catalogs.
- `brand` (string): Filter the displayed brand using case- and accent-insensitive free text. Examples: Mimosa, Delta, Compal, and Fairy. If omitted, products from every brand matching Keyword are returned.
- `maxProductsPerSupermarket` (integer): Maximum products returned from each selected supermarket. The small default keeps tests fast; raise it up to 20000 for deeper catalog runs.
- `proxyConfiguration` (object): Configure Apify Proxy only when a retailer repeatedly blocks direct cloud requests. If omitted, the Actor connects directly, which is the recommended and lowest-cost default.

Example:
```json
{
  "supermarkets": [
    "continente"
  ],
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
      "url": "https://mcp.apify.com/?actors=trovevault/portugal-supermarket-prices"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~portugal-supermarket-prices/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "supermarkets": [
    "continente"
  ],
  "keyword": "leite",
  "maxProductsPerSupermarket": 20
}'
```
