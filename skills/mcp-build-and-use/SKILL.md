---
name: MCP build and use
description: >-
  use this when building, connecting, or charging for an MCP server, WebMCP
  tools, or x402 agent payments
---
# MCP build and use

Open protocol that lets AI apps call your tools. Spec as of 2026-07-28 is stateless JSON-RPC 2.0.

## Do not confuse
- **MCP**: host (Cursor, Claude, Grok Bot) → client → server exposing tools/resources/prompts. Stdio (local) or Streamable HTTP (remote).
- **WebMCP**: browser page registers tools (`document.modelContext`). Shopify Liquid stores already ship this. Not a payment rail.
- **x402**: HTTP 402 + USDC on Base. Agent pays, retries. That is how a public MCP charges other agents.

## Consume (use someone else's server)
1. Prefer a catalog connector (SearchPlugins → InstallPlugin → auth).
2. Remote HTTP: URL + auth. Local stdio: command + args, never log to stdout.
3. Discover: `server/discover` then `tools/list` then `tools/call`.
4. In Grok Bot: GetDynamicTools for the namespace, then CallDynamicTool. Always read schema first.

## Build a server (Python template)
```
uv init my-mcp && cd my-mcp
uv add "mcp[cli]"
```
```python
from mcp.server import MCPServer
mcp = MCPServer("my-mcp")

@mcp.tool()
async def search_places(near: str, radius_miles: float = 15) -> str:
    """Search places near a locality. Returns JSON."""
    return "{}"

if __name__ == "__main__":
    mcp.run(transport="stdio")  # local
    # mcp.run(transport="streamable-http")  # public
```
- Stdio: log to stderr only. No print().
- Test with MCP Inspector: `uv run mcp dev server.py`
- Claude/Cursor config: mcpServers command = `uv --directory ABSOLUTE_PATH run server.py`
- Public: Streamable HTTP, headers `Mcp-Method` and `Mcp-Name`, OAuth or API key. Gate paid tools with x402.

## Product pattern that charges
Free discovery tool. Paid depth tool (x402 or API key). Do not live-proxy a metered upstream (Outscraper) on every call — ingest to local DB, sell the query.

## Official
https://modelcontextprotocol.io
https://modelcontextprotocol.io/specification/2026-07-28
https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server
https://blog.modelcontextprotocol.io/posts/2026-07-28/
