---
name: uk-salary-calculator
description: "Calculate your UK net take-home pay with full PAYE breakdown: income tax by region (England/Wales/NI or Scotland), National Insurance, and optional student loan deductions. Uses 2025/26 tax year figures from HMRC. Use when the user asks for this data or task, or mentions UK Salary Calculator - PAYE Net Pay by Region."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/uk-salary-calculator
---

# UK Salary Calculator - PAYE Net Pay by Region

Runs the `trovevault/uk-salary-calculator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/uk-salary-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=uk-salary-calculator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `grossIncome` (integer, required): Annual gross salary in GBP.
- `region` (string): Scotland has different income tax bands set by the Scottish Parliament. England, Wales, and Northern Ireland use the same bands.
- `studentLoanPlan` (string): Student loan repayment plan. Select 'none' if you have no student loan.
- `pensionContribution` (number): Employee pension contribution as % of gross salary (reduces taxable income for income tax purposes, but not NI). Common: 5% auto-enrolment.
- `marriageAllowance` (boolean): Transfer £1,260 of Personal Allowance to spouse/partner. Saves up to £252/year. Eligible if your income is below £12,570 and your partner is a basic rate taxpayer.
- `isMarriageAllowanceReceiver` (boolean): Your Personal Allowance is increased by £1,260 because your partner transferred theirs to you.

Example:
```json
{
  "grossIncome": 45000
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/uk-salary-calculator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~uk-salary-calculator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "grossIncome": 45000
}'
```
