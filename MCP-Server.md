# MCP Server

PQM.guide exposes a [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants query M documentation directly.

**Endpoint:** `POST https://pqm.guide/api/mcp`
**Transport:** Streamable HTTP (JSON-RPC 2.0)
**Protocol version:** `2024-11-05`

---

## Connecting Claude Desktop

Add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "pqm-guide": {
      "command": "npx",
      "args": ["mcp-remote", "https://pqm.guide/api/mcp"]
    }
  }
}
```

Any MCP client supporting Streamable HTTP can also connect directly to `https://pqm.guide/api/mcp`.

---

## Available Tools

The MCP server exposes 11 tools:

| Tool | Description |
|---|---|
| `search_functions` | Fuzzy search across all functions by name or description |
| `get_function` | Full details for a single function (syntax, parameters, remarks, examples) |
| `list_categories` | All 24 category names and slugs |
| `list_functions_by_category` | All functions in a given category |
| `get_concept` | Full content of a concept guide |
| `list_concepts` | All concept guide titles and slugs |
| `get_pattern` | Full content of a pattern page |
| `list_patterns` | All pattern titles, slugs, and difficulty levels |
| `get_sample_table` | Schema and data for a sample table (Sales, Customers, Products, Employees, OrderLog) |
| `list_sample_tables` | All available sample tables |
| `get_compatibility` | Compatibility matrix for a function across Power BI, Excel, Fabric, etc. |

---

## Testing Locally

The MCP endpoint is a standard Next.js API route at `src/app/api/mcp/route.ts`. You can test it with curl:

```bash
# Initialize
curl -X POST http://localhost:3000/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'

# List tools
curl -X POST http://localhost:3000/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

# Call a tool
curl -X POST http://localhost:3000/api/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"search_functions","arguments":{"query":"Table.AddColumn"}}}'
```

---

## Implementation Notes

- No external MCP SDK — the server is hand-rolled JSON-RPC 2.0 over HTTP
- Session management via `Mcp-Session-Id` header
- All tool responses are plain text (Markdown-formatted for readability)
- The server does not stream partial results — each tool call returns a complete response

---

## llms.txt

PQM.guide also exposes a plain-text index at `GET /llms.txt` following the [llmstxt.org](https://llmstxt.org) format. This is used by LLM crawlers that support the standard.
