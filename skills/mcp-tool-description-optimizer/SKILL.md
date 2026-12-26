---
name: mcp-tool-description-optimizer
description: "Optimizes MCP tool descriptions and input schemas with scores, risks, rewrites, and warnings. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions MCP Tool Description Optimizer."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/mcp-tool-description-optimizer
---

# MCP Tool Description Optimizer

Runs the `trovevault/mcp-tool-description-optimizer` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/mcp-tool-description-optimizer?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mcp-tool-description-optimizer).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `toolsJson` (string): Paste MCP tool definitions as JSON. Accepted formats: a single {"name":"..."} tool, an array like [{"name":"search_documents"}], or a tools/list response such as {"tools":[...]}.
- `agentContext` (string): Describe the agent workflow, tool catalog, or repeated wrong-tool-call pattern. Examples: "support agent with search and ticket update tools" or "knowledge-base agent with search and delete tools".
- `optimizationGoal` (string): Choose the main optimization target. tool_selection_accuracy gives the broadest rewrite, reduce_wrong_tool_calls emphasizes use/avoid boundaries, schema_clarity focuses on argument metadata, and compact_descriptions...

Example:
```json
{
  "toolsJson": "{\n  \"tools\": [\n    {\n      \"name\": \"search_documents\",\n      \"description\": \"Search docs\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"query\": { \"type\": \"string\", \"description\": \"query\" },\n          \"limit\": { \"type\": \"integer\" }\n        },\n        \"required\": [\"query\"]\n      }\n    },\n    {\n      \"name\": \"find_document\",\n      \"description\": \"Find a document\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"query\": { \"type\": \"string\" },\n          \"limit\": { \"type\": \"integer\" }\n        },\n        \"required\": [\"query\"]\n      }\n    },\n    {\n      \"name\": \"delete_document\",\n      \"description\": \"Delete a document by id\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"documentId\": { \"type\": \"string\" },\n          \"confirm\": { \"type\": \"boolean\", \"description\": \"confirm deletion\" }\n        },\n        \"required\": [\"documentId\", \"confirm\"]\n      }\n    }\n  ]\n}",
  "agentContext": "Knowledge-base agent with document search, retrieval, update, and deletion tools."
}
```

## Output
Each result can include: `toolName`, `riskLevel`, `selectionRiskScore`, `confusionRiskScore`, `descriptionScore`, `schemaClarityScore`, `optimizedDescription`, `potentiallyConfusedWith`, `warnings`.

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/mcp-tool-description-optimizer"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~mcp-tool-description-optimizer/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "toolsJson": "{\n  \"tools\": [\n    {\n      \"name\": \"search_documents\",\n      \"description\": \"Search docs\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"query\": { \"type\": \"string\", \"description\": \"query\" },\n          \"limit\": { \"type\": \"integer\" }\n        },\n        \"required\": [\"query\"]\n      }\n    },\n    {\n      \"name\": \"find_document\",\n      \"description\": \"Find a document\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"query\": { \"type\": \"string\" },\n          \"limit\": { \"type\": \"integer\" }\n        },\n        \"required\": [\"query\"]\n      }\n    },\n    {\n      \"name\": \"delete_document\",\n      \"description\": \"Delete a document by id\",\n      \"inputSchema\": {\n        \"type\": \"object\",\n        \"properties\": {\n          \"documentId\": { \"type\": \"string\" },\n          \"confirm\": { \"type\": \"boolean\", \"description\": \"confirm deletion\" }\n        },\n        \"required\": [\"documentId\", \"confirm\"]\n      }\n    }\n  ]\n}",
  "agentContext": "Knowledge-base agent with document search, retrieval, update, and deletion tools."
}'
```
