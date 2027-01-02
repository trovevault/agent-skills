---
name: freelancer-rate-calculator
description: "The only freelancer rate calculator that shows what you actually need to charge to hit your net income goal - after taxes, overhead, and non-billable time. Returns 5 billing models: hourly, daily, weekly, monthly retainer, and project minimum. Use when the user asks for this data or task, or mentions Freelancer Rate Calculator - Hourly, Daily & Retainer."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/freelancer-rate-calculator
---

# Freelancer Rate Calculator - Hourly, Daily & Retainer

Runs the `trovevault/freelancer-rate-calculator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/freelancer-rate-calculator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=freelancer-rate-calculator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `desiredAnnualIncome` (integer, required): Target net income per year in your local currency — what you want to actually take home after taxes and expenses.
- `countries` (array, required): One or more countries to calculate rates for. Each country uses its own estimated self-employed tax rate. You'll get one set of results per country.
- `billingModels` (array): Select which billing models to include in the output. All five are selected by default — deselect any you don't need.
- `currency` (string): Currency symbol to display in results. All input values should be in this currency.
- `weeklyWorkingHours` (integer): Total hours you work per week — including admin, sales, and learning, not just billable client work.
- `billableTimePercent` (integer): Percentage of your working hours that are billable to clients. Most freelancers bill 60–70%. The rest goes to admin, sales, and learning.
- `annualVacationDays` (integer): Total days off per year (paid and unpaid). Used to calculate your actual working weeks per year.
- `annualOverheadCosts` (integer): Yearly business expenses — software subscriptions, equipment, accountant fees, health insurance, marketing. Enter 0 if unsure.
- `desiredProfitMargin` (integer): Extra margin on top of all costs to reinvest in your business or build a buffer. 10–20% is typical for freelancers.

Example:
```json
{
  "desiredAnnualIncome": 60000,
  "countries": [
    "United States"
  ],
  "billingModels": [
    "Hourly",
    "Daily (8h)",
    "Weekly",
    "Monthly Retainer",
    "Project Minimum (5 days)"
  ],
  "currency": "USD",
  "weeklyWorkingHours": 40,
  "billableTimePercent": 65,
  "annualVacationDays": 20,
  "annualOverheadCosts": 5000,
  "desiredProfitMargin": 15
}
```

## Output
Each result can include: `billingModel`, `rate`, `currency`, `annualRevenueNeeded`, `effectiveBillableHoursPerYear`, `taxBurden`, `country`, `breakdownSummary`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/freelancer-rate-calculator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~freelancer-rate-calculator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "desiredAnnualIncome": 60000,
  "countries": [
    "United States"
  ],
  "billingModels": [
    "Hourly",
    "Daily (8h)",
    "Weekly",
    "Monthly Retainer",
    "Project Minimum (5 days)"
  ],
  "currency": "USD",
  "weeklyWorkingHours": 40,
  "billableTimePercent": 65,
  "annualVacationDays": 20,
  "annualOverheadCosts": 5000,
  "desiredProfitMargin": 15
}'
```
