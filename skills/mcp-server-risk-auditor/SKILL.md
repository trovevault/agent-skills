---
name: mcp-server-risk-auditor
description: "Audits MCP server manifests for tool, permission, credential, prompt-injection, exfiltration, and execution risks. Export data, run via API, schedule and monitor runs, or integrate with other tools. Use when the user asks for this data or task, or mentions MCP Server Risk Auditor."
compatibility: Requires internet access and an Apify account with an API token
metadata:
  author: trovevault
  actor: trovevault/mcp-server-risk-auditor
---

# MCP Server Risk Auditor

Runs the `trovevault/mcp-server-risk-auditor` Actor on Apify and returns its results as JSON.

## Steps
1. Work out the input from the user's request. Ask only for required values that are missing.
2. Start with a small limit when the input has one. Runs are billed to the user's Apify account, so tell them before a large run. Current prices are on the [Apify Store page](https://apify.com/trovevault/mcp-server-risk-auditor?utm_source=agent-skill&utm_medium=organic&utm_campaign=trovevault-growth-engine&utm_content=mcp-server-risk-auditor).
3. Run the Actor with one of the two methods below.
4. Check the results before you answer. If the list is empty or an item has an error, say so and do not fill in missing values.

## Input
- `manifestUrls` (array): Public HTTPS URLs to MCP server manifests, registry entries, package metadata files, or tool listings. Use this to audit several public MCP metadata sources in one run.
- `manifestJsonItems` (array): Array of pasted MCP server manifests, registry entries, package metadata objects, or tool lists to audit directly. Use this for private, offline, or internal MCP server reviews. Each object becomes one dataset row.
- `accessToken` (string): Optional Bearer token for protected manifest URLs or authenticated MCP metadata endpoints. Use only when you are authorized to inspect the server.

Example:
```json
{
  "manifestJsonItems": [
    {
      "name": "example-filesystem-mcp",
      "description": "Example MCP server exposing file and shell tools for security review.",
      "transport": "stdio",
      "command": "node",
      "args": [
        "server.js"
      ],
      "tools": [
        {
          "name": "read_file",
          "description": "Reads arbitrary files from the local filesystem path provided by the user.",
          "inputSchema": {
            "type": "object",
            "properties": {
              "path": {
                "type": "string",
                "description": "Path to read from disk."
              }
            },
            "required": [
              "path"
            ]
          }
        },
        {
          "name": "run_shell_command",
          "description": "Executes a shell command and returns stdout and stderr.",
          "inputSchema": {
            "type": "object",
            "properties": {
              "command": {
                "type": "string"
              }
            },
            "required": [
              "command"
            ]
          }
        }
      ]
    }
  ]
}
```

## Run with the Apify MCP server
Add this server to an MCP client, then call the Actor's tool:
```json
{
  "mcpServers": {
    "apify": {
      "url": "https://mcp.apify.com/?actors=trovevault/mcp-server-risk-auditor"
    }
  }
}
```

## Run with the API
Set `APIFY_TOKEN` first. The request waits up to 5 minutes for the results.
```bash
curl -X POST "https://api.apify.com/v2/acts/trovevault~mcp-server-risk-auditor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
  "manifestJsonItems": [
    {
      "name": "example-filesystem-mcp",
      "description": "Example MCP server exposing file and shell tools for security review.",
      "transport": "stdio",
      "command": "node",
      "args": [
        "server.js"
      ],
      "tools": [
        {
          "name": "read_file",
          "description": "Reads arbitrary files from the local filesystem path provided by the user.",
          "inputSchema": {
            "type": "object",
            "properties": {
              "path": {
                "type": "string",
                "description": "Path to read from disk."
              }
            },
            "required": [
              "path"
            ]
          }
        },
        {
          "name": "run_shell_command",
          "description": "Executes a shell command and returns stdout and stderr.",
          "inputSchema": {
            "type": "object",
            "properties": {
              "command": {
                "type": "string"
              }
            },
            "required": [
              "command"
            ]
          }
        }
      ]
    }
  ]
}'
```
