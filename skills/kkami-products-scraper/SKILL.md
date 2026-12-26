---
name: kkami-products-scraper
description: "Scrape product data from kkami.nl like title, SKU, images, categories, availability, breadcrumbs, and more. Supports category and brand pages for bulk scraping. Optional login for price data. Use when the user asks for this data or task, or mentions KKAMI Product Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/kkami-products-scraper
---

# KKAMI Product Scraper

Runs the `trovevault/kkami-products-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/kkami-products-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=kkami-products-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `startUrls` (array, required): One or more kkami.nl URLs to scrape. Accepts product pages (e.g. https://www.kkami.nl/shop/child/child-unisex/madeleine-set-set-of-3/) and category or brand pages (e.g. https://www.kkami.nl/brand/bonito/).
- `maxProducts` (integer): Maximum total number of products to scrape across all input URLs. Set to 0 to scrape all products found.
- `proxyConfiguration` (object): Optional proxy settings for requests. KKAMI may require interactive human verification even when a residential proxy is used.

Example:
```json
{
  "startUrls": [
    "https://www.kkami.nl/shop/child/child-unisex/stripe-roro-tee/"
  ],
  "maxProducts": 1
}
```

## Output
Each result can include: `title`, `sku`, `price`, `originalPrice`, `currency`, `availability`, `brand`, `categories`, `partialResult`, `source`, `lastModified`, `url`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/kkami-products-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~kkami-products-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "startUrls": [
    "https://www.kkami.nl/shop/child/child-unisex/stripe-roro-tee/"
  ],
  "maxProducts": 1
}'
```
