---
name: competitor-battle-card-generator
description: "Generate structured, evidence-backed sales battle cards comparing any two companies. Extract public pricing, positioning, security, and ecosystem signals into JSON, Markdown, and neutral HTML. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Competitor Battle Card Generator."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/competitor-battle-card-generator
---

# Competitor Battle Card Generator

Runs the `trovevault/competitor-battle-card-generator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/competitor-battle-card-generator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=competitor-battle-card-generator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `myCompanyName` (string): Sets your company or product name on the battle card. Format: plain text string. Examples: 'Shopify', 'HubSpot', 'Stripe', 'Acme Cloud'. When empty, falls back to myCompany.name if provided.
- `myCompanyWebsite` (string): Public website URL of your company used to extract positioning, pricing, and security signals. Format: full https URL or domain. Examples: 'https://www.shopify.com', 'https://hubspot.com', 'https://stripe.com'.
- `competitorName` (string): Sets the competitor company or product name to evaluate. Format: plain text string. Examples: 'WooCommerce', 'Salesforce', 'Adyen', 'LegacyFlow'. When empty, falls back to competitor.name if provided.
- `competitorWebsite` (string): Public website URL of the competitor used to read public homepage, pricing, features, and security pages. Format: full https URL or domain.
- `targetPersona` (string): Tailors discovery questions and executive framing to the buyer role. Format: job title string. Examples: 'Head of E-Commerce', 'VP of Revenue Operations', 'IT Security Director', 'CFO'.
- `useCase` (string): Focuses the quick pitch and discovery questions on one buying scenario. Format: short phrase. Examples: 'Direct-to-consumer store launch', 'CRM deduplication', 'Global checkout expansion'.
- `claimToCheck` (string): Evaluates a prospect-reported competitor claim against collected evidence. Format: plain text sentence.
- `myKeyStrengths` (array): Highlights your team's strongest differentiators in Where We Win and the Quick Pitch. Format: list of short bullet strings, one per line.
- `notesOrReviewSnippets` (string): Adds first-hand call notes, buyer quotes, or public review excerpts as numbered evidence. Format: plain text paragraph.
- `fetchPublicPages` (boolean): Controls whether the Actor fetches public homepage, pricing, features, and security pages. Format: boolean. Examples: true (live web extraction), false (offline mode using only supplied text). Defaults to true.

The Actor has 5 more optional fields, described on its Store page.

Example:
```json
{
  "myCompanyName": "Shopify",
  "myCompanyWebsite": "https://www.shopify.com",
  "competitorName": "WooCommerce",
  "competitorWebsite": "https://woocommerce.com",
  "targetPersona": "Head of E-Commerce",
  "useCase": "Direct-to-consumer store launch"
}
```

## Output
Each result can include: `myCompanyName`, `competitorName`, `targetPersona`, `useCase`, `synthesisMode`, `evidenceCount`, `summary`, `generatedAt`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/competitor-battle-card-generator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~competitor-battle-card-generator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "myCompanyName": "Shopify",
  "myCompanyWebsite": "https://www.shopify.com",
  "competitorName": "WooCommerce",
  "competitorWebsite": "https://woocommerce.com",
  "targetPersona": "Head of E-Commerce",
  "useCase": "Direct-to-consumer store launch"
}'
```
