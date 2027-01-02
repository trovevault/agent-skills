---
name: ecommerce-migration-risk-auditor
description: "Audits storefront URLs for migration complexity, source platform, visible integrations, replacement workstreams, discovery questions, and risk fields. Use when the user asks for this data or task, or mentions E-Commerce Migration Risk Auditor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/ecommerce-migration-risk-auditor
---

# E-Commerce Migration Risk Auditor

Runs the `trovevault/ecommerce-migration-risk-auditor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/ecommerce-migration-risk-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=ecommerce-migration-risk-auditor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `storeUrls` (array, required): Public e-commerce store URLs to audit for migration complexity and readiness signals.
- `targetPlatform` (string): Platform the store is being assessed against. Choose the likely target of the migration plan.
- `knownSourcePlatform` (string): Optional. Use this only when you already know the current platform. Otherwise the Actor infers it from public signals.
- `proxyConfiguration` (object): Optional Apify Proxy configuration for stores that block automated datacenter requests.

Example:
```json
{
  "storeUrls": [
    {
      "url": "https://webscraper.io/test-sites/e-commerce/static",
      "label": "demo e-commerce storefront"
    }
  ]
}
```

## Output
Each result can include: `storeUrl`, `finalUrl`, `domain`, `sourcePlatformDetected`, `sourcePlatformConfidence`, `targetPlatform`, `migrationComplexityScore`, `complexityLevel`, `readinessLevel`, `estimatedDiscoveryEffort`, `detectedIntegrations`, `integrationCategories`, `commerceSignals`, `migrationRisks`, `recommendedWorkstreams`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/ecommerce-migration-risk-auditor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~ecommerce-migration-risk-auditor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "storeUrls": [
    {
      "url": "https://webscraper.io/test-sites/e-commerce/static",
      "label": "demo e-commerce storefront"
    }
  ]
}'
```
