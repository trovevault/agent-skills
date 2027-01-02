---
name: product-scam-risk-checker
description: "Checks store URLs for verdict, riskScore, storeMaturityScore, paymentSafetyStatus, and redFlagDensity. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Product Scam Risk Checker."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/product-scam-risk-checker
---

# Product Scam Risk Checker

Runs the `trovevault/product-scam-risk-checker` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/product-scam-risk-checker?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=product-scam-risk-checker).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `urls` (array, required): Shopping, store, product, landing, or deal URLs to check for visible scam-risk and seller-trust signals. Each URL produces one output row.

Example:
```json
{
  "urls": [
    {
      "url": "https://webscraper.io/test-sites/e-commerce/static",
      "label": "demo store homepage"
    },
    {
      "url": "https://webscraper.io/test-sites/e-commerce/static/product/31",
      "label": "demo product page"
    }
  ]
}
```

## Output
Each result can include: `checkedUrl`, `finalUrl`, `domain`, `pageType`, `verdict`, `riskScore`, `trustScore`, `trustLevel`, `storeMaturityScore`, `businessIdentityCompleteness`, `catalogDepthStatus`, `policyQualityStatus`, `contactQualityStatus`, `paymentSafetyStatus`, `socialProofStatus`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/product-scam-risk-checker"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~product-scam-risk-checker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "urls": [
    {
      "url": "https://webscraper.io/test-sites/e-commerce/static",
      "label": "demo store homepage"
    },
    {
      "url": "https://webscraper.io/test-sites/e-commerce/static/product/31",
      "label": "demo product page"
    }
  ]
}'
```
