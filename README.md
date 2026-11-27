# Rush Radar: Where New Demand Is Opening

[![Rush Radar: Where New Demand Is Opening MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/rush-radar/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/rush-radar)

Daily radar of new doors for tool builders: rising tools, MCP, x402, launches. 3 free checks a day.

**Endpoint:** `https://rush-radar.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** none
**About:** https://rush-radar.nerolabs.workers.dev/docs
**Privacy:** https://rush-radar.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `get_daily_brief` | Returns today's Rush Radar brief: platform launches that open new doors (new APIs, ad channels, marketplaces, rule changes), the fastest-rising tools on the Apify Store with users this week and this month, how many new servers appeared on the official MCP R... |
| `check_lane` | Checks one product idea or keyword live against the Apify Store and the x402 Bazaar. |
| `get_new_doors` | Lists platform launches and new business rules from the last days that may open new demand for tools: new UK legislation and US Federal Register rules that affect sellers, payments, data, AI, customs or tax (with effective dates); official news from Shopify... |
| `get_rising_tools` | Lists the fastest-rising tools in one marketplace from the newest brief. |

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http rush-radar https://rush-radar.nerolabs.workers.dev/mcp`
- **Cline:** add `"rush-radar": { "type": "streamableHttp", "url": "https://rush-radar.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/rush-radar-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "rush-radar": { "type": "http", "url": "https://rush-radar.nerolabs.workers.dev/mcp" } } }
```

This repository holds the listing only (README, server.json and the Gemini CLI extension manifest). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
