---
name: crm-account-research-agent
description: "Enriches CRM accounts with firmographics, signals, fit scores, evidence URLs, and account briefs. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions CRM Account Research Agent."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/crm-account-research-agent
---

# CRM Account Research Agent

Runs the `trovevault/crm-account-research-agent` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/crm-account-research-agent?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=crm-account-research-agent).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `accountList` (string): Paste one account per line. Use `Company | domain | notes`, for example `Apify | apify.com | Developer platform account`. The domain and notes are optional, but adding a domain improves research quality.
- `researchGoal` (string): Business goal for the account brief. This changes the recommended angle, hooks, and next actions.
- `marketContext` (string): Optional ICP, product, geography, campaign, or market context. Add this when the brief should evaluate fit against a specific offer or segment.
- `maxAccounts` (integer): Maximum number of account records to research in this run. Lower values keep test runs fast and cheap.

Example:
```json
{
  "accountList": "Apify | apify.com | Developer platform account. Interested in web data, automation, and AI agent workflows.\nOpenAI | openai.com | AI platform account for developer and enterprise workflows."
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/crm-account-research-agent"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~crm-account-research-agent/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "accountList": "Apify | apify.com | Developer platform account. Interested in web data, automation, and AI agent workflows.\nOpenAI | openai.com | AI platform account for developer and enterprise workflows."
}'
```
