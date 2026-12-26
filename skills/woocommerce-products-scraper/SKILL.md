---
name: woocommerce-products-scraper
description: "Scrape products from WooCommerce stores, category URLs, or product URLs without login or API keys. Extract prices, sale prices, images, ratings, stock status, variations, categories, and tags. Use when the user asks for this data or task, or mentions WooCommerce Products Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/woocommerce-products-scraper
---

# WooCommerce Products Scraper

Runs the `trovevault/woocommerce-products-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/woocommerce-products-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=woocommerce-products-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `domains` (array): One or more WooCommerce store domains (porterandyork.com), category URLs (https://store.com/product-category/coffee), or product URLs (https://store.com/product/dark-roast). Accepts with or without https:// or www.
- `storeKeywords` (array): Optional keywords to filter products by name, category, tags, SKU, or description. Leave empty to scrape all products.
- `maxProducts` (integer): Maximum number of matching products to scrape per target. Set to 0 (default) for the full catalogue, or 25/100 for a quick sample.
- `outputMode` (string): Choose one row per product (default) or one flat row per variation ID (useful for Excel and SKU tables).
- `onSaleOnly` (boolean): When enabled, returns only products currently on sale.
- `inStockOnly` (boolean): When enabled, excludes out-of-stock products.
- `minPrice` (number): Exclude products priced below this amount in the store currency.
- `maxPrice` (number): Exclude products priced above this amount in the store currency.
- `proxyConfiguration` (object): Proxy settings. Enable Apify Proxy (Residential) if a store blocks datacenter IPs.

Example:
```json
{
  "domains": [
    "porterandyork.com"
  ],
  "maxProducts": 25
}
```

## Output
Each result can include: `featuredImage`, `store`, `name`, `price`, `regularPrice`, `salePrice`, `currency`, `onSale`, `available`, `sku`, `type`, `variationId`, `variationAttributes`, `averageRating`, `reviewCount`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/woocommerce-products-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~woocommerce-products-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "domains": [
    "porterandyork.com"
  ],
  "maxProducts": 25
}'
```
