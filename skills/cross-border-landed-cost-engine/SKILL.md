---
name: cross-border-landed-cost-engine
description: "Deterministic cross-border landed cost, customs duty, VAT/GST, de-minimis, and marketplace margin calculator for e-commerce SKUs. Use when the user asks for this data or task, or mentions Cross-Border Landed Cost & Marketplace Margin Engine."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/cross-border-landed-cost-engine
---

# Cross-Border Landed Cost & Marketplace Margin Engine

Runs the `trovevault/cross-border-landed-cost-engine` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/cross-border-landed-cost-engine?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=cross-border-landed-cost-engine).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `sku` (string): Unique product identifier or SKU code for the single-SKU calculation.
- `unitCost` (number): Supplier unit manufacturing or wholesale cost in the Cost Currency.
- `costCurrency` (string): 3-letter ISO currency code for unitCost and shippingCost.
- `shippingCost` (number): International freight or shipping cost per unit in the Cost Currency.
- `sellingPrice` (number): Customer-facing retail price in the Selling Currency.
- `sellingCurrency` (string): 3-letter ISO currency code for sellingPrice and all output monetary fields.
- `originCountry` (string): 2-letter ISO country code where the goods ship from.
- `destinationCountry` (string): 2-letter ISO country code of the buyer destination market.
- `category` (string): Product category used to resolve default customs duty rates when no HS code or override is supplied.
- `marketplace` (string): Marketplace or payment preset used to calculate referral and fulfillment/payment fees.

The Actor has 8 more optional fields, described on its Store page.

Example:
```json
{
  "sku": "SKU-DEMO-01",
  "unitCost": 14.5,
  "costCurrency": "USD",
  "shippingCost": 4.2,
  "sellingPrice": 49.99,
  "sellingCurrency": "EUR",
  "originCountry": "CN",
  "destinationCountry": "DE",
  "category": "apparel",
  "marketplace": "amazon_fba_eu",
  "weightKg": 0.45,
  "returnRatePct": 8,
  "targetMarginPct": 25
}
```

## Output
Each result can include: `sku`, `originCountry`, `destinationCountry`, `marketplace`, `currency`, `sellingPrice`, `landedCost`, `dutyAmount`, `vatAmount`, `marketplaceFees`, `returnReserve`, `netProfit`, `netMarginPct`, `roiPct`, `breakEvenPrice`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/cross-border-landed-cost-engine"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~cross-border-landed-cost-engine/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "sku": "SKU-DEMO-01",
  "unitCost": 14.5,
  "costCurrency": "USD",
  "shippingCost": 4.2,
  "sellingPrice": 49.99,
  "sellingCurrency": "EUR",
  "originCountry": "CN",
  "destinationCountry": "DE",
  "category": "apparel",
  "marketplace": "amazon_fba_eu",
  "weightKg": 0.45,
  "returnRatePct": 8,
  "targetMarginPct": 25
}'
```
