---
name: marketplace-fee-calculator
description: "Calculates Amazon, eBay, and Etsy seller fees, fulfillment costs, net profit, margin, breakeven price, and pricing recommendations for marketplace products. Use when the user asks for this data or task, or mentions Marketplace Fee & Profit Calculator."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/marketplace-fee-calculator
---

# Marketplace Fee & Profit Calculator

Runs the `trovevault/marketplace-fee-calculator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/marketplace-fee-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=marketplace-fee-calculator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `country` (string, required): Country fee schedule to use. The current version supports US marketplace rules only.
- `marketplaces` (array, required): Marketplaces to compare. Select one for a focused estimate or several to compare fee burden and margin side by side.
- `fulfillmentScenario` (string, required): Choose seller fulfilled, marketplace fulfilled where supported, or compare both. Amazon supports FBA and seller fulfilled. eBay and Etsy are calculated as seller fulfilled in this version.
- `products` (array, required): Products to estimate. Include price, category, product cost, shipping charged to the buyer, shipping cost paid by the seller, and physical size when comparing Amazon FBA.
- `desiredMarginPercent` (number): Target profit margin used to calculate the recommended minimum sale price. Example: use 30 to target 30% margin after marketplace fees, fulfillment, shipping cost, and product cost.

Example:
```json
{
  "country": "US",
  "marketplaces": [
    "amazon",
    "ebay",
    "etsy"
  ],
  "fulfillmentScenario": "compare",
  "products": [
    {
      "sku": "ceramic-mug-12oz",
      "productName": "12 oz ceramic mug",
      "category": "home_kitchen",
      "salePrice": 24.99,
      "productCost": 6.25,
      "shippingCharged": 4.99,
      "shippingCostToSeller": 5.65,
      "weightOz": 14,
      "lengthIn": 5,
      "widthIn": 4,
      "heightIn": 4
    }
  ]
}
```

## Output
Each result can include: `sku`, `productName`, `marketplace`, `fulfillmentMethod`, `category`, `salePrice`, `shippingCharged`, `buyerPaidTotal`, `sellerGrossRevenue`, `feeBasisAmount`, `feeBasisIncludesShipping`, `marketplaceFees`, `fulfillmentFees`, `totalEstimatedFees`, `feeBurdenPercent`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/marketplace-fee-calculator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~marketplace-fee-calculator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "country": "US",
  "marketplaces": [
    "amazon",
    "ebay",
    "etsy"
  ],
  "fulfillmentScenario": "compare",
  "products": [
    {
      "sku": "ceramic-mug-12oz",
      "productName": "12 oz ceramic mug",
      "category": "home_kitchen",
      "salePrice": 24.99,
      "productCost": 6.25,
      "shippingCharged": 4.99,
      "shippingCostToSeller": 5.65,
      "weightOz": 14,
      "lengthIn": 5,
      "widthIn": 4,
      "heightIn": 4
    }
  ]
}'
```
