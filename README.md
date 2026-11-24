# Peeve MCP

[![Peeve Docs MCP connector](https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp)

Peeve is an AI support agent for SaaS. This repository documents Peeve's hosted [remote MCP servers](https://peeve.ai/mcp/) so clients such as Claude, Cursor, ChatGPT and Claude Code can connect over a URL.

- Product: [peeve.ai/mcp](https://peeve.ai/mcp/)
- Docs: [MCP overview](https://docs.peeve.ai/mcp/overview) · [Connect a client](https://docs.peeve.ai/mcp/connect-a-client)
- Glama: [Peeve Docs MCP connector](https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp)

## Peeve Docs MCP

Search and read Peeve's documentation — install, REST API, MCP, and pricing — from any MCP client. No authentication.

- **Endpoint:** `https://docs.peeve.ai/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none

### Connect

**Claude Code**

```bash
claude mcp add --transport http peeve-docs https://docs.peeve.ai/mcp
```

**Cursor**

Add a custom MCP server with URL `https://docs.peeve.ai/mcp`, or use this install link:

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=peeve-docs&config=eyJ1cmwiOiJodHRwczovL2RvY3MucGVldmUuYWkvbWNwIn0%3D)

**Claude or ChatGPT**

Add `https://docs.peeve.ai/mcp` as a custom MCP connector. No token is required.

**Any MCP client**

Point the client at `https://docs.peeve.ai/mcp` over Streamable HTTP. The server answers an MCP `initialize` request with no credential.

## Workspace MCP (product)

Connect a teammate's assistant to a Peeve workspace so it can use the product over MCP.

- **Endpoint:** `https://mcp.peeve.ai/{workspace}`
- **Transport:** HTTP JSON-RPC
- **Auth:** `Authorization: Bearer` with a teammate API token (`pv_ut_…`) from the workspace. Replace `{workspace}` with the workspace UUID from Settings → Workspace.

Signed-in customers use `https://mcp.peeve.ai/{workspace}/me` (OAuth). A named contact uses `https://mcp.peeve.ai/{workspace}/u/{contact}`. See the [workspace endpoint](https://docs.peeve.ai/mcp/workspace-endpoint) and [connect a client](https://docs.peeve.ai/mcp/connect-a-client) docs for the credential each address takes.

### Connect

**Claude Code**

```bash
claude mcp add --transport http peeve https://mcp.peeve.ai/<workspace-id> \
  --header "Authorization: Bearer <token>"
```

**A client that can send a header**

```json
{
  "mcpServers": {
    "peeve": {
      "url": "https://mcp.peeve.ai/<workspace-id>",
      "headers": {
        "Authorization": "Bearer <token>"
      }
    }
  }
}
```

Replace `<workspace-id>` and `<token>` with values from your workspace. Never commit a real token. If the client cannot send a custom header, see [Connect a client](https://docs.peeve.ai/mcp/connect-a-client) for a local bridge.
