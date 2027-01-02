---
name: shopify-products-scraper
description: "Scrape full catalogues from specific Shopify stores or search across millions of Shopify stores globally by keyword with no API keys or proxies. Extract prices, real inventory counts when public, variant IDs, SKUs, barcodes/GTINs, options, weights, images, SEO, and metafields. Use when the user asks for this data or task, or mentions Shopify Products Scraper."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/shopify-products-scraper
---

# Shopify Products Scraper

Runs the `trovevault/shopify-products-scraper` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/shopify-products-scraper?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=shopify-products-scraper).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `domains` (array): One or more Shopify store domains, collection URLs, or product URLs (one per line). Automatically detects full stores (deathwishcoffee.com), collections (/collections/coffee), and single products (/products/dark-roast).
- `storeKeywords` (array): Optional keywords to filter products inside the stores listed above (one keyword or phrase per line). Matches title, vendor, type, tags, handle, or description. Leave empty to scrape all products.
- `maxProducts` (integer): Maximum number of products to return per store domain. Use 25 for a quick test, 100 for a sample, or 0 for the full public catalogue. Default: 0 (unlimited). Note: this limit counts products, not variants.
- `outputMode` (string): Choose how dataset rows are structured. Product mode outputs one row per product with variants nested inside.
- `globalKeywords` (array): Product keywords to search across all Shopify stores globally (one per line), such as "linen shirt", "dark roast coffee", or "trail running shoes".
- `countries` (array): Buyer markets to query for each Global Search keyword. Runs every keyword against each selected country to return localized prices, currencies, and shipping availability. Default: United States (US).
- `globalMaxProducts` (integer): Maximum number of products to return for each keyword and market combination. The search itself currently returns about 20 products per keyword, so add several specific keywords to get more. Default: 100.
- `globalOutputMode` (string): Choose how dataset rows are structured. Product mode outputs one row per product with variants nested inside.
- `includeInventoryDetails` (boolean): Applies to both Specific Store runs and Global Keyword Search runs. Fetches each product's public store detail page to add barcodes/GTINs, SEO metadata, brand, inventory management, quantity rules, and selling plans...
- `includeRecommendedProducts` (boolean): Applies to Specific Store runs only. Fetches each product's related and cross-sell products from Shopify's public recommendations endpoint. Billing: 1 Recommended Products event per product that returns recommendations.

The Actor has 4 more optional fields, described on its Store page.

Example:
```json
{
  "domains": [
    "https://deathwishcoffee.com"
  ],
  "maxProducts": 25,
  "countries": [
    "US"
  ],
  "globalMaxProducts": 100
}
```

## Output
Each result can include: `featuredImage`, `title`, `variantTitle`, `store`, `vendor`, `brand`, `url`, `price`, `priceMin`, `priceMax`, `compareAtPrice`, `currency`, `onSale`, `discountPercent`, `available`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/shopify-products-scraper"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~shopify-products-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "domains": [
    "https://deathwishcoffee.com"
  ],
  "maxProducts": 25,
  "countries": [
    "US"
  ],
  "globalMaxProducts": 100
}'
```
