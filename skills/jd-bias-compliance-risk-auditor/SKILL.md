---
name: jd-bias-compliance-risk-auditor
description: "Audits job descriptions for bias, pay transparency, location clarity, legal-risk signals, rewrites, and evidence. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions Job Description Bias And Risk Auditor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/jd-bias-compliance-risk-auditor
---

# Job Description Bias And Risk Auditor

Runs the `trovevault/jd-bias-compliance-risk-auditor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/jd-bias-compliance-risk-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=jd-bias-compliance-risk-auditor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `jobDescription` (string, required): Paste the full public or draft job description, including title, location, compensation, requirements, responsibilities, and benefits when available.

Example:
```json
{
  "jobDescription": "Senior Growth Rockstar\n\nWe are looking for a young and energetic digital native to join our fast-paced team in London. The ideal candidate is a native English speaker who can work long hours under pressure, travel at short notice, and thrive in a work-hard-play-hard culture. Must have 10+ years of SaaS experience and be able to lift office equipment when needed. Competitive salary. Remote friendly."
}
```

## Output
Each result can include: `jobTitle`, `riskLevel`, `overallRiskScore`, `recommendedActions`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/jd-bias-compliance-risk-auditor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~jd-bias-compliance-risk-auditor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "jobDescription": "Senior Growth Rockstar\n\nWe are looking for a young and energetic digital native to join our fast-paced team in London. The ideal candidate is a native English speaker who can work long hours under pressure, travel at short notice, and thrive in a work-hard-play-hard culture. Must have 10+ years of SaaS experience and be able to lift office equipment when needed. Competitive salary. Remote friendly."
}'
```
