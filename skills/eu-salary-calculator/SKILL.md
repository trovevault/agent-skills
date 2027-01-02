---
name: eu-salary-calculator
description: "Calculate your net salary after income tax and social security across all 27 EU member states. Compare take-home pay for job offers, relocation decisions, and cross-border salary negotiations. Free movement means your €70,000 offer in Amsterdam pays very differently than in Lisbon. Use when the user asks for this data or task, or mentions EU Salary Calculator - Net Pay Across All 27 EU Countries."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/eu-salary-calculator
---

# EU Salary Calculator - Net Pay Across All 27 EU Countries

Runs the `trovevault/eu-salary-calculator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/eu-salary-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=eu-salary-calculator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `grossIncome` (integer, required): Your annual gross salary in EUR. For non-EUR countries (BG, CZ, DK, HU, PL, RO, SE) the conversion is handled automatically.
- `countries` (array): Select EU countries to include. Leave empty to compare all 27.
- `filingStatus` (string): Marital / filing status. Not used in the calculation yet: every result is for a single person.
- `numberOfDependents` (integer): Children or other dependents. Not used in the calculation yet: every result is for a person without dependents.
- `employmentType` (string): Employed (PAYE) or self-employed. Self-employed mode adds the estimated employer social security amount to worker deductions where exact freelancer regimes are not modelled separately.
- `includeLocalTax` (boolean): Where applicable, include municipal or local income tax estimates (Denmark, Finland, Sweden, Belgium). These are mandatory in practice.

Example:
```json
{
  "grossIncome": 70000,
  "countries": []
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/eu-salary-calculator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~eu-salary-calculator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "grossIncome": 70000,
  "countries": []
}'
```
