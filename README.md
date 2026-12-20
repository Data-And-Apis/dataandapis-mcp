# Data and APIs — MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-data-and-apis-dataandapis-mcp-400c5f10/badge.svg)](https://www.tensorblock.co/mcp/servers/github-data-and-apis-dataandapis-mcp-400c5f10)


A remote [Model Context Protocol](https://modelcontextprotocol.io) server that puts the whole
[dataandapis.com](https://dataandapis.com) catalog inside your AI assistant: 128 REST APIs over
public and official datasets, one API key for all of them.

- **Server URL:** `https://dataandapis.com/mcp` (Streamable HTTP, protocol 2025-06-18, stateless)
- **Setup guide:** https://dataandapis.com/mcp/setup
- **Auth:** your API key as the `X-Api-Key` header (or `Authorization: Bearer`, or `?key=` in the URL for clients that cannot set headers). Searching and reading references work without a key; live calls need one. [Free account](https://dataandapis.com/sign-up): 500 tokens a month, no card.

## Tools

| Tool | What it does |
|---|---|
| `search_apis` | Find APIs by the data they hold: “barcode nutrition”, “IP geolocation”, “company by domain”, “OFAC”. |
| `get_api` | Every endpoint of one API with parameters, example values, request body, example response and token cost. |
| `call_api` | Make a live request with your key: slug, endpoint path, query parameters, optional JSON body. |

## What's in the catalog

Sanctions screening (OFAC, UN, EU, UK + PEPs), barcode lookup (4.3M products), IP intelligence,
company enrichment, US healthcare providers (NPI), vehicle and product recalls, public holidays,
geography (235k cities), stock tickers, inflation, earthquakes, hurricanes, airports, aircraft,
banks, grants, federal contracts, tariff codes, emission factors, and 100+ more.
Full list for language models: https://dataandapis.com/llms.txt

## Configure

**Cursor / Windsurf / VS Code** — `.cursor/mcp.json` (or this repo's `.mcp.json`):

```json
{
  "mcpServers": {
    "dataandapis": {
      "url": "https://dataandapis.com/mcp",
      "headers": { "X-Api-Key": "your-api-key" }
    }
  }
}
```

**Claude.ai** — Settings → Connectors → Add custom connector, URL `https://dataandapis.com/mcp?key=your-api-key`.

**Claude Desktop (config file)** — via [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "dataandapis": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://dataandapis.com/mcp", "--header", "X-Api-Key:${DATAANDAPIS_KEY}"],
      "env": { "DATAANDAPIS_KEY": "your-api-key" }
    }
  }
}
```

**Plain HTTP**

```bash
curl https://dataandapis.com/mcp -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_apis","arguments":{"query":"public holidays"}}}'
```

## Try asking

- “Is Viktor Bout on any sanctions list?”
- “What product is barcode 3017620422003 and what is its Nutri-Score?”
- “Which public holidays does Mexico have in the next 60 days?”
- “Enrich stripe.com: industry, size, headquarters, tickers.”

The server itself is hosted; this repository holds the manifest (`server.json`, published to the
official MCP Registry as `com.dataandapis/catalog`) and the client config. Every API also publishes an
OpenAPI 3.1 document at `https://dataandapis.com/apis/<slug>/openapi.json`.
