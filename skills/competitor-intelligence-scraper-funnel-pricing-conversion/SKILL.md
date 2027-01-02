---
name: competitor-intelligence-scraper-funnel-pricing-conversion
description: "Scrape any competitor's public website and extract full conversion intelligence - sales funnel structure, lead magnets, CTAs at every stage, pricing model, upsells, cross-sells, social proof signals, and conversion tactics - all in one structured JSON report per competitor. Use when the user asks for this data or task, or mentions Competitor Intelligence Scraper – Funnel, Pricing & Conversion."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/competitor-intelligence-scraper---funnel-pricing-conversion
---

# Competitor Intelligence Scraper – Funnel, Pricing & Conversion

Runs the `trovevault/competitor-intelligence-scraper---funnel-pricing-conversion` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/competitor-intelligence-scraper---funnel-pricing-conversion?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=competitor-intelligence-scraper---funnel-pricing-conversion).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `competitorUrls` (array, required): List of competitor website URLs to analyse. The actor will crawl each site and reconstruct its sales funnel — including lead magnets, CTAs, pricing model, upsells, and conversion tactics.
- `maxPagesPerSite` (integer): Maximum number of pages to crawl per competitor website. Higher values give a more complete funnel picture but take longer. Recommended: 15–30 for most SaaS sites.
- `language` (string): Language header sent with requests. Affects the language of content returned by the competitor's server if they serve localised versions.

Example:
```json
{
  "competitorUrls": [
    "https://notion.so",
    "https://airtable.com"
  ]
}
```

## Output
Each result can include: `competitor`, `monetization_model`, `pages_analysed`, `conversion_tactics`, `scraped_at`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/competitor-intelligence-scraper---funnel-pricing-conversion"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~competitor-intelligence-scraper---funnel-pricing-conversion/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "competitorUrls": [
    "https://notion.so",
    "https://airtable.com"
  ]
}'
```
