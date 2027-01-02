---
name: ecommerce-theme-detector
description: "Detect the active theme of any e-commerce store from its HTML. Works on Shopify, WooCommerce, WordPress, Magento, PrestaShop, Shopware, OpenCart, BigCommerce, Wix, and Squarespace. No API keys. No proxies. Bulk detection in seconds. Use when the user asks for this data or task, or mentions E-commerce Theme Detector."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/ecommerce-theme-detector
---

# E-commerce Theme Detector

Runs the `trovevault/ecommerce-theme-detector` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/ecommerce-theme-detector?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ecommerce-theme-detector).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `urls` (array, required): Homepage URLs or bare domains of stores to detect — use the store homepage, NOT a product or category page. The detector reads the homepage HTML and JS to identify the platform and active theme name.
- `maxStoresPerMinute` (integer): Slows the run down to at most this many stores per minute, for example 20. Leave empty to run at normal speed. Raise the run timeout when you combine a low value with a long list.

Example:
```json
{
  "urls": [
    "porterandyork.com",
    "nalgene.com",
    "woocommerce.com"
  ]
}
```

## Output
Each result can include: `url`, `platform`, `theme`, `themeLabel`, `themeVersion`, `themeStoreId`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/ecommerce-theme-detector"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ecommerce-theme-detector/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "urls": [
    "porterandyork.com",
    "nalgene.com",
    "woocommerce.com"
  ]
}'
```
