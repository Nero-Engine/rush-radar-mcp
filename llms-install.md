# Installing Rush Radar: Where New Demand Is Opening (remote MCP server, no install needed)

Rush Radar: Where New Demand Is Opening is a hosted remote MCP server. There is nothing to download, build or run, and no API key.

Add this to the MCP settings file (in Cline: MCP Servers, Configure, then cline_mcp_settings.json):

```json
{
  "mcpServers": {
    "rush-radar": {
      "type": "streamableHttp",
      "url": "https://rush-radar.nerolabs.workers.dev/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Save the file. The server's tools appear straight away. To check it works, ask the assistant to list the server's tools.

Docs: https://rush-radar.nerolabs.workers.dev/docs
