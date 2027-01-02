---
name: apify-store-readme-optimizer
description: "Fetches public Apify Store Actor READMEs and generates cleaner, review-ready optimization drafts with stronger structure, use cases, examples, troubleshooting, and API-safe snippets. Use when the user asks for this data or task, or mentions Apify Store README Optimizer."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/apify-store-readme-optimizer
---

# Apify Store README Optimizer

Runs the `trovevault/apify-store-readme-optimizer` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/apify-store-readme-optimizer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=apify-store-readme-optimizer).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `actorIds` (array, required): One or more public Apify Actor identifiers. Accepted formats: username/actor-name, username~actor-name, https://apify.com/username/actor-name, or a public Actor ID.
- `maxCharacters` (integer): Maximum character budget for each optimized README. Use 9900 for Trove Vault launch-ready drafts, or a lower value when you want shorter Store copy.
- `llmProvider` (string): Optional second-pass LLM rewrite provider. Choose None to use the deterministic optimizer only. When a provider is selected, the actor sends the source README and deterministic draft to that provider using your API key.
- `llmApiKey` (string): API key for the selected LLM provider. Leave blank when LLM Provider is None. The key is used only for the provider request and is never saved to the dataset or key-value store.
- `llmModel` (string): Model name for the selected provider. Defaults are used when left blank: gpt-4o-mini for OpenAI, claude-3-5-haiku-latest for Anthropic, and openai/gpt-4o-mini for OpenRouter.
- `llmTemperature` (number): Creativity level for the optional LLM rewrite. Lower values keep the output closer to the source README.
- `llmInstructions` (string): Optional extra style or business instructions for the LLM rewrite. Example: Keep the tone direct, avoid hype, preserve all public output fields, and target e-commerce operators.
- `includeOriginalReadme` (boolean): When enabled, the original README body is included in the dataset item. It is always saved to the key-value store for review.
- `saveMarkdownFiles` (boolean): Save original and optimized Markdown files to the default key-value store. Recommended for review workflows.

Example:
```json
{
  "actorIds": [
    "trovevault/shopify-products-scraper"
  ]
}
```

## Output
Each result can include: `actorId`, `title`, `optimizedCharacters`, `optimizationMode`, `llmProvider`, `warnings`, `runId`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/apify-store-readme-optimizer"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~apify-store-readme-optimizer/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "actorIds": [
    "trovevault/shopify-products-scraper"
  ]
}'
```
