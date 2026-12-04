# openapi-explorer · MCP server for OpenAPI specs

Lets an LLM (Claude Desktop or any MCP client) query a large OpenAPI spec piece by piece instead of pasting it into the chat.

Code generated with AI (Claude) from my specification; reviewed, tested and debugged by me. See [day 3](../day3-notes.md) and [day 4](../day4-notes.md) notes.

## Tools
| Tool | What it does |
|---|---|
| `list_endpoints` | Method, path, summary and operationId; optional text filter; max 50 results (`total`, `truncated`) |
| `get_endpoint` | Parameters, requestBody and responses of one endpoint; `$ref` resolved up to depth 2 |
| `get_schema` | A schema from `components/schemas` by name, same depth limit |

Responses over 50 KB are trimmed and flagged with `truncated: true`. All tools are read-only.

## Run
```powershell
npm install
npm run build
# Specs: petstore.json is included; download Stripe (8 MB, not versioned):
curl.exe -L -o specs\stripe.json https://raw.githubusercontent.com/stripe/openapi/master/openapi/spec3.json
# Test with the MCP Inspector
npx @modelcontextprotocol/inspector -e OPENAPI_SPEC=<absolute path>\specs\stripe.json node build/index.js
```

## Claude Desktop (Windows)
Add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "openapi-explorer": {
      "command": "node",
      "args": ["<absolute path>\\build\\index.js"],
      "env": { "OPENAPI_SPEC": "<absolute path>\\specs\\stripe.json" }
    }
  }
}
```
On the Microsoft Store version the file location may not be `%APPDATA%\Claude`: check `main.log` in `%LOCALAPPDATA%\Claude\logs` (details in the day 4 notes).
