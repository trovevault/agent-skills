---
name: email-subject-line-evaluator
description: "Compare and rank email subject lines by clarity, specificity, attention, mobile fit, trust, and context, then generate a controlled A/B test pair. Use when the user asks for this data or task, or mentions Email Subject Line A/B Test Evaluator."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/email-subject-line-evaluator
---

# Email Subject Line A/B Test Evaluator

Runs the `trovevault/email-subject-line-evaluator` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/email-subject-line-evaluator?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=email-subject-line-evaluator).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `subjectLines` (array, required): Enter 2–50 subject line variants, one per line. Use the exact personalization tokens that your email platform will receive, such as {{first_name}} or *|FNAME|*.
- `campaignType` (string, required): Choose the email workflow these subject lines belong to. This changes context scoring and test recommendations.
- `industry` (string, required): Select the closest industry. Industry is used only where the evidence supports a contextual difference; it is not treated as a universal benchmark.
- `audienceContext` (string, required): Describe the recipient relationship. Change this when the same campaign could be sent to prospects, active subscribers, customers, or inactive contacts.
- `campaignTopic` (string): Briefly state what the email contains, for example “20% off the summer collection until Sunday”. This helps the Actor judge clarity and produce a safer rewrite without inventing an offer.

Example:
```json
{
  "subjectLines": [
    "Summer sale: 20% off until Sunday",
    "Something special just landed ☀️",
    "{{first_name}}, your summer offer is here"
  ],
  "campaignType": "promotion",
  "industry": "ecommerce",
  "audienceContext": "existing_customers",
  "campaignTopic": "20% off the summer collection until Sunday"
}
```

## Output
Each result can include: `rank`, `subjectLine`, `comparativeScore`, `recommendation`, `patternFamilies`, `characterCount`, `wordCount`, `emojiCount`, `personalizationType`, `clarityScore`, `specificityScore`, `attentionScore`, `mobileFitScore`, `trustScore`, `contextFitScore`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/email-subject-line-evaluator"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~email-subject-line-evaluator/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "subjectLines": [
    "Summer sale: 20% off until Sunday",
    "Something special just landed ☀️",
    "{{first_name}}, your summer offer is here"
  ],
  "campaignType": "promotion",
  "industry": "ecommerce",
  "audienceContext": "existing_customers",
  "campaignTopic": "20% off the summer collection until Sunday"
}'
```
