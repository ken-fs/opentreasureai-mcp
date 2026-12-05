# Open Treasure MCP server

Read-only MCP server for [Open Treasure](https://opentreasureai.com/), a multi-model AI video, image, and text workspace with upfront credit pricing, non-expiring credit packs, and automatic failed-run refunds.

Ask your AI assistant things like "how many credits does a 5-second Wan 3.0 or Seedance 2.0 video cost on Open Treasure?" or "which live AI image models support 4K?" and it can look up exact live specs and prices here instead of guessing.

- Endpoint: `https://opentreasureai.com/mcp` (Streamable HTTP)
- No API key, no sign-in
- Read-only: lists models, tool pages, upfront credit estimates, and pricing; cannot upload files, sign in, or spend credits

Listed in the official MCP Registry as `com.opentreasureai/catalog`.

## Tools

| Tool | What it returns | Arguments |
|---|---|---|
| `list_models` | Live AI video (Wan 3.0, Seedance 2.0, Seedance 2.5), image (Nano Banana 2, Nano Banana Pro, GPT Image 2.5), text (DeepSeek V4.1 Flash, V4 Pro), and audio roadmap models with specs and starting credits. | `category` (optional: `video`, `image`, `text`, `audio`) |
| `search_tools` | Search Open Treasure tool and model pages by keyword or category. | `query`, `category`, `limit`, `offset` |
| `get_tool` | Full details, workflow steps, FAQs, and related links for one page by slug or URL (e.g. `wan-3-0`, `seedance-2-5`, `nano-banana-2`). | `slug` |
| `estimate_cost` | Exact upfront credit cost and approximate USD price for a video, image, or text model at a given resolution and duration. | `model`, `resolution`, `duration` |
| `get_pricing` | Free signup credits (100 credits), non-expiring credit packs, monthly/yearly plans (365-day rollover), and refund guarantees. | none |

## Connect

**Claude Code**

```bash
claude mcp add --transport http opentreasure https://opentreasureai.com/mcp
```

**Claude Desktop, Cursor, Windsurf and other clients** that take a JSON config:

```json
{
  "mcpServers": {
    "opentreasure": {
      "url": "https://opentreasureai.com/mcp"
    }
  }
}
```

Clients that only speak stdio can go through [mcp-remote](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "opentreasure": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://opentreasureai.com/mcp"]
    }
  }
}
```

## Try it with curl

```bash
curl -s https://opentreasureai.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"estimate_cost","arguments":{"model":"wan-3.0","resolution":"480p","duration":5}}}'
```

The same catalog is also available as plain JSON at `https://opentreasureai.com/api/v1/catalog`, and discovery metadata at `https://opentreasureai.com/mcp/server-card` and `https://opentreasureai.com/.well-known/ai-catalog.json`.

## About this repo

The MCP server runs on opentreasureai.com itself; this repository only holds the documentation and `server.json` metadata.

## License

MIT
