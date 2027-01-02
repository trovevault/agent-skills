---
name: us-ca-salary-calculator
description: "Calculate your net take-home pay in the United States or Canada. Includes federal income tax, state/provincial tax for all 50 US states and all Canadian provinces, FICA (Social Security & Medicare), CPP/QPP, EI/QPIP, and self-employment tax. Based on 2026 IRS and CRA rates. Use when the user asks for this data or task, or mentions US & Canada Salary Calculator - State & Provincial Net Pay."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/us-ca-salary-calculator
---

# US & Canada Salary Calculator - State & Provincial Net Pay

Runs the `trovevault/us-ca-salary-calculator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/us-ca-salary-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=us-ca-salary-calculator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `country` (string, required): United States (USD) or Canada (CAD).
- `grossIncome` (integer, required): Annual gross salary in USD (US) or CAD (Canada).
- `state` (string): Two-letter US state code (US only). Examples: CA, NY, TX, FL, WA.
- `province` (string): Two-letter Canadian province code (Canada only). Examples: ON, BC, AB, QC.
- `filingStatus` (string): Tax filing status. Affects US federal brackets and standard deduction.
- `employmentType` (string): Employed (W-2/T4) or self-employed. Self-employed pay both sides of payroll tax.
- `compareAll` (boolean): If true, calculate for all 50 US states (or all Canadian provinces) and return a sorted comparison. Ignores the state/province field.

Example:
```json
{
  "country": "US",
  "grossIncome": 70000,
  "state": "TX"
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/us-ca-salary-calculator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~us-ca-salary-calculator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "country": "US",
  "grossIncome": 70000,
  "state": "TX"
}'
```
