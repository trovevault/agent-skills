---
name: ecommerce-checkout-pixel-monitor
description: "Synthetically test e-commerce product-to-checkout flows in Chromium, catching JS errors, broken buttons, and missing Meta/GA4/GTM/TikTok/Klaviyo pixels without placing orders. Use when the user asks for this data or task, or mentions E-Commerce Checkout & Conversion Pixel Synthetic Monitor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/ecommerce-checkout-pixel-monitor
---

# E-Commerce Checkout & Conversion Pixel Synthetic Monitor

Runs the `trovevault/ecommerce-checkout-pixel-monitor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/ecommerce-checkout-pixel-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ecommerce-checkout-pixel-monitor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `productUrls` (array): List of product page URLs to monitor. Used when Custom storefronts (JSON) is empty.
- `platform` (string): E-commerce platform used for selector matching and fallback cart/checkout paths.
- `expectedPixels` (array): Conversion pixel providers expected to fire during the checkout flow. Missing pixels lower the health score and mark the storefront as degraded.
- `captureScreenshots` (boolean): Save PNG screenshots for each step (product load, add to cart, checkout load) to the Key-Value Store.
- `storefronts` (array): Optional list of storefront objects for custom flows. Each entry requires productUrl and optionally platform, addToCartSelector, cartUrl, checkoutSelector, expectedPixels, captureScreenshots, and timeoutMs.
- `maxStorefronts` (integer): Safety cap on the number of storefronts checked in a single batch run (1 to 1000).
- `timeoutMs` (integer): Default navigation and selector timeout in milliseconds per step (5000 to 120000).

Example:
```json
{
  "productUrls": [
    "https://www.deathwishcoffee.com/products/death-wish-coffee"
  ],
  "platform": "auto",
  "expectedPixels": [
    "meta",
    "ga4",
    "gtm"
  ]
}
```

## Output
Each result can include: `productUrl`, `detectedPlatform`, `status`, `healthScore`, `steps`, `timingsMs`, `expectedPixels`, `detectedPixels`, `missingPixels`, `pixelEvents`, `consoleErrors`, `pageErrors`, `failedRequests`, `screenshots`, `warnings`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/ecommerce-checkout-pixel-monitor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ecommerce-checkout-pixel-monitor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "productUrls": [
    "https://www.deathwishcoffee.com/products/death-wish-coffee"
  ],
  "platform": "auto",
  "expectedPixels": [
    "meta",
    "ga4",
    "gtm"
  ]
}'
```
