# Skilyst MCP

[![Skilyst MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/ai.skilyst/skilyst/badges/score.svg)](https://glama.ai/mcp/connectors/ai.skilyst/skilyst)

**Skilyst** is a registry of agent skills — evaluated as they go, with real run results, one click from running on the cloud.

This repository is the public documentation stub for the hosted **Skilyst MCP server**.

- **Endpoint (Streamable HTTP):** `https://mcp.skilyst.ai/mcp`
- **Docs:** https://skilyst.ai/mcp
- **Registry name:** `ai.skilyst/skilyst` ([Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=skilyst))
- **Glama connector:** https://glama.ai/mcp/connectors/ai.skilyst/skilyst

## Authentication

Create an API key pair at https://skilyst.ai (API keys) and send it as two headers:

```
X-Api-Key: <access key>
X-Api-Secret: <secret key>
```

(or `Authorization: Bearer <access_key>:<secret_key>`)

## Tools

| Tool | What it does |
|---|---|
| `beehive_search_skills` | Search the public skill catalog (free; filters, evaluation status, quality min score, facets) |
| `beehive_submit_job` | Submit one billed generation node (e.g. `generate:nb2-image`) with config + quote/confirm |
| `beehive_get_job` | Fetch job state (optionally wait for terminal) |
| `beehive_upload_asset` | Mint a one-shot upload URL for reference material |
| `beehive_confirm_upload` | Confirm the upload after PUTting the bytes |
| `beehive_list_assets` | List your uploaded reference assets |
| `beehive_publish_asset` | Publish one of your assets to the public works wall (explicit consent only) |
| `beehive_unpublish_asset` | Withdraw an asset from the public wall |
| `beehive_delete_asset` | Delete an uploaded reference asset |
| `beehive_verify_artifact` | Verify an artifact URL returned by a job |

## Client setup

**Claude Code**

```bash
claude mcp add --transport http skilyst https://mcp.skilyst.ai/mcp \
  --header "X-Api-Key: $SKILYST_API_KEY" \
  --header "X-Api-Secret: $SKILYST_API_SECRET"
```

**mcp.json** (Cursor, VS Code, etc.)

```json
{
  "mcpServers": {
    "skilyst": {
      "url": "https://mcp.skilyst.ai/mcp",
      "headers": {
        "X-Api-Key": "YOUR_ACCESS_KEY",
        "X-Api-Secret": "YOUR_SECRET_KEY"
      }
    }
  }
}
```
