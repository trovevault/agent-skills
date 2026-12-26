---
name: waterfall-b2b-lead-enricher
description: "Deterministic B2B lead and company enrichment waterfall using DNS/MX, website tech stack, public ATS hiring boards, and GLEIF LEI with zero-charge on miss. Use when the user asks for this data or task, or mentions Waterfall B2B Lead & Account Enricher."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/waterfall-b2b-lead-enricher
---

# Waterfall B2B Lead & Account Enricher

Runs the `trovevault/waterfall-b2b-lead-enricher` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/waterfall-b2b-lead-enricher?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=waterfall-b2b-lead-enricher).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `domains` (array): List of company domains to enrich (e.g. stripe.com, apify.com). Ignored if the advanced Leads / Accounts JSON array is non-empty.
- `emails` (array): Optional list of work email addresses (e.g. alice@stripe.com). Corporate domains are extracted automatically; free email providers are flagged.
- `items` (array): Optional array of lead or account objects. Each item requires at least one of domain, companyName, or email. When non-empty, this overrides the Company domains and Work email addresses lists.
- `includeMetadata` (boolean): When enabled, includes fieldConfidence, sourcesUsed, and processedAt timestamp on every output item.
- `maxItems` (integer): Optional safety cap on how many items to process in a single batch run (1 to 10000).

Example:
```json
{
  "domains": [
    "stripe.com",
    "apify.com"
  ]
}
```

## Output
Each result can include: `domain`, `companyName`, `email`, `isFreeEmail`, `found`, `overallConfidence`, `mxProvider`, `hasSpf`, `hasDmarc`, `techStack`, `atsPlatform`, `openRolesCount`, `leiCode`, `linkedinUrl`, `sourcesUsed`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/waterfall-b2b-lead-enricher"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~waterfall-b2b-lead-enricher/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "domains": [
    "stripe.com",
    "apify.com"
  ]
}'
```
