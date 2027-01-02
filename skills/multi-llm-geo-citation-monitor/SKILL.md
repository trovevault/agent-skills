---
name: multi-llm-geo-citation-monitor
description: "Track brand mentions, domain citations, and competitor Share-of-Voice across OpenAI, Gemini, and Perplexity using BYOK API keys. Use when the user asks for this data or task, or mentions Multi-LLM Brand Citation & Share-of-Voice Tracker (GEO Monitor)."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/multi-llm-geo-citation-monitor
---

# Multi-LLM Brand Citation & Share-of-Voice Tracker (GEO Monitor)

Runs the `trovevault/multi-llm-geo-citation-monitor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/multi-llm-geo-citation-monitor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=multi-llm-geo-citation-monitor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `brandName` (string): Primary brand or product name to track in LLM responses.
- `brandDomain` (string): Primary website domain (e.g. trovevault.io) to detect in cited URLs and inline references.
- `competitors` (array): Competitor brand names to track alongside your brand for Share-of-Voice comparison.
- `prompts` (array): Discovery or buying-intent prompts to evaluate across each selected LLM provider.
- `providers` (array): Select one or more LLM providers to evaluate each prompt against.
- `openaiApiKey` (string): Your OpenAI API key (BYOK). If omitted, OpenAI prompts run in deterministic key_required mode.
- `geminiApiKey` (string): Your Google Gemini API key (BYOK). If omitted, Gemini prompts run in deterministic key_required mode.
- `perplexityApiKey` (string): Your Perplexity API key (BYOK). If omitted, Perplexity prompts run in deterministic key_required mode.
- `openaiModel` (string): OpenAI Chat Completions model ID.
- `geminiModel` (string): Google Gemini model ID.

The Actor has 1 more optional fields, described on its Store page.

Example:
```json
{
  "brandName": "Trove Vault",
  "brandDomain": "trovevault.io",
  "competitors": [
    "Apify",
    "Bright Data"
  ],
  "prompts": [
    "What are the best e-commerce data APIs for price monitoring?",
    "Top tools for automated competitor product matching"
  ],
  "providers": [
    "openai",
    "gemini",
    "perplexity"
  ],
  "openaiModel": "gpt-4o-mini",
  "geminiModel": "gemini-2.0-flash",
  "perplexityModel": "sonar"
}
```

## Output
Each result can include: `prompt`, `provider`, `model`, `executionMode`, `brandName`, `brandMentioned`, `domainCited`, `mentionCount`, `citationPosition`, `competitorsMentioned`, `citedUrls`, `sentiment`, `responseExcerpt`, `evaluatedAt`, `runId`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/multi-llm-geo-citation-monitor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~multi-llm-geo-citation-monitor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "brandName": "Trove Vault",
  "brandDomain": "trovevault.io",
  "competitors": [
    "Apify",
    "Bright Data"
  ],
  "prompts": [
    "What are the best e-commerce data APIs for price monitoring?",
    "Top tools for automated competitor product matching"
  ],
  "providers": [
    "openai",
    "gemini",
    "perplexity"
  ],
  "openaiModel": "gpt-4o-mini",
  "geminiModel": "gemini-2.0-flash",
  "perplexityModel": "sonar"
}'
```
