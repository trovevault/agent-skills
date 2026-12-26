---
name: bigcommerce-products-scraper
description: "Use this actor to extract public BigCommerce catalog data without building a custom integration. It uses public sitemaps and storefront HTML to normalize titles, prices, stock signals, SKUs, images, categories, and product URLs for price monitoring, competitor analysis, and market research. Use when the user asks for this data or task, or mentions BigCommerce Products Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/bigcommerce-products-scraper
---

# BigCommerce Products Scraper

Runs the `trovevault/bigcommerce-products-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/bigcommerce-products-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=bigcommerce-products-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `storeUrls` (array, required): One or more BigCommerce storefront domains or root URLs to scrape. The actor uses each value as the store entry point, discovers product pages through public storefront discovery paths, and extracts URLs, titles,...
- `maxProducts` (integer): Maximum number of products to extract per store. The actor stops after this many product detail pages return usable product data.
- `discoveryMode` (string): Controls how product page URLs are discovered. `AUTO` uses the strongest public path first for BigCommerce, then falls back to other public sources until it reaches the requested cap.
- `storefrontToken` (string): Optional BigCommerce Storefront GraphQL token. The actor uses it to request product paths directly from the storefront GraphQL endpoint and then extracts titles, prices, stock, SKUs, and images from product pages.
- `requestTimeoutSecs` (integer): HTTP timeout used for storefront requests. The actor applies this limit to sitemap downloads, HTML pages, and API discovery calls.
- `includeRawJsonLd` (boolean): When enabled, the actor includes the parsed Product JSON-LD object in each successful dataset item when the storefront exposes it. This is useful for QA, debugging, and schema comparison across stores.
- `proxyConfiguration` (object): Proxy settings for storefront requests. The actor applies this configuration to discovery requests, sitemap downloads, product pages, and supported API calls.

Example:
```json
{
  "storeUrls": [
    "https://apacdemostore.mybigcommerce.com/"
  ],
  "maxProducts": 3
}
```

## Output
Each result can include: `url`, `title`, `sku`, `price`, `currency`, `available`, `discoveredVia`, `scrapedAt`, `error`, `errorType`, `fix`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/bigcommerce-products-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~bigcommerce-products-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "storeUrls": [
    "https://apacdemostore.mybigcommerce.com/"
  ],
  "maxProducts": 3
}'
```
