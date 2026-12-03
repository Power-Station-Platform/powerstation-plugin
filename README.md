# PowerStation

PowerStation is software for energy traders, schedulers and originators in the North American wholesale power markets. The PowerStation MCP server lets your AI assistant answer from live PowerStation data, as you and within your own PowerStation permissions.

This repository holds the connection details and the PowerStation plugin for Claude Code and Google Antigravity. The server itself is hosted by PowerStation; there is nothing to install or run.

**Server URL:** `https://mcp.powerstationplatform.com/mcp`

[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_PowerStation-0098FF?logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=powerstation&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.powerstationplatform.com%2Fmcp%22%7D)
[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=powerstation&config=eyJ1cmwiOiJodHRwczovL21jcC5wb3dlcnN0YXRpb25wbGF0Zm9ybS5jb20vbWNwIn0=)
[![PowerStation MCP connector on Glama](https://glama.ai/mcp/connectors/com.powerstationplatform/powerstation/badges/score.svg)](https://glama.ai/mcp/connectors/com.powerstationplatform/powerstation)

## Get started

1. **Create a free PowerStation account** at [powerstationplatform.com](https://www.powerstationplatform.com/?utm_source=github&utm_medium=readme&utm_campaign=mcp).
2. **Add the server to your AI client** (below).
3. **Ask a question.** The first time a tool runs, your client opens the PowerStation sign-in page. Sign in with your own account.

Some tools are free with an account. Others need a PowerStation subscription (Pro Trader or Enterprise) or a product permission. A tool your account cannot use returns a short "access required" message.

## Add the server to your AI client

| Client | How |
| --- | --- |
| **Claude** (claude.ai, Claude Desktop) | Settings > Connectors > Add custom connector. Paste the server URL. |
| **Claude Code** | Install the plugin (below). It adds the server and a skill that tells Claude which PowerStation tool to use. Or add the server only: `claude mcp add --transport http powerstation https://mcp.powerstationplatform.com/mcp` |
| **Google Antigravity** | Install this repository as a plugin, or add the server URL to `mcp_config.json`. |
| **VS Code** (GitHub Copilot) | Click the "Install in VS Code" button above. |
| **Cursor** | Click the "Add to Cursor" button above. |
| **Microsoft Copilot Studio** | Add an MCP tool with the server URL and "OAuth 2.0 > Dynamic discovery". A certified Microsoft connector is in review. |
| **Other MCP clients** | Any client that supports remote MCP servers (Streamable HTTP) with OAuth sign-in. |

For clients that read an `mcp.json` file:

```json
{
  "mcpServers": {
    "powerstation": {
      "url": "https://mcp.powerstationplatform.com/mcp"
    }
  }
}
```

## Install in Claude Code

Run this in Claude Code:

```
/plugin install powerstation --marketplace Power-Station-Platform/powerstation-plugin
```

On Claude Code versions before 2.1.275, add the marketplace first:

```
/plugin marketplace add Power-Station-Platform/powerstation-plugin
/plugin install powerstation@powerstation-platform
```

The plugin adds the PowerStation MCP server and the `powerstation-desk` skill. The skill tells Claude which tool answers a desk question and that it must preview and confirm any transmission action before it submits it. The plugin runs no local code; it connects only to `mcp.powerstationplatform.com`.

**For company administrators:** to make Claude Code suggest PowerStation to your developers when their work touches OASIS, ISO price or FERC data, add this marketplace to your managed settings:

```json
{
  "extraKnownMarketplaces": {
    "powerstation-platform": {
      "source": { "source": "github", "repo": "Power-Station-Platform/powerstation-plugin" }
    }
  },
  "pluginSuggestionMarketplaces": ["powerstation-platform"]
}
```

## What you can ask

- **Transmission (OASIS):** search transmission service requests across about 60 providers, read one request, list your own requests and long-term book, check posted available capacity, find capacity into a delivery point, list posted paths and offerings. With the right permission and your explicit request: reserve, confirm or withdraw a transmission request.
- **Trans Hub:** list your triggers; turn a trigger on or off.
- **Power prices:** hourly day-ahead and real-time LMPs for PJM, MISO, SPP, ERCOT, CAISO, NYISO, ISO-NE and IESO interties, or their daily and monthly averages.
- **Deal Rizz (read only):** search and read your company's deals, audit book hierarchies, search schedules and e-tags.
- **Origination:** public FERC Electric Quarterly Report data (organizations, contracts, transaction and capacity price summaries), buyers at a delivery point, new players in a region, and public RFPs.
- **Support:** raise a PowerStation support ticket from the chat.

Example questions:

- "Which of my transmission requests are confirmed for next week, and on which paths?"
- "What was the average on-peak day-ahead LMP at SP15 last month?"
- "Who bought power at the Four Corners delivery point last quarter, and at what average price?"

## Sign-in

Your client registers itself with PowerStation (OAuth 2.1 with PKCE). There is no API key to copy and no shared account. Each person signs in as themselves and sees only what their PowerStation account allows.

## Safety

Tools that change data are marked, so the assistant asks before it acts. A transmission reservation is a real market action on OASIS; the assistant previews it and repeats the details back before it submits. Read-only tools never change anything.

## Try it on Glama

The [PowerStation connector page on Glama](https://glama.ai/mcp/connectors/com.powerstationplatform/powerstation) lets you browse the server's tools and check its quality score before you add it to your client.

## Learn more

- Documentation: https://www.powerstationplatform.com/crystalball/mcp-server
- Official MCP Registry entry: `com.powerstationplatform/powerstation`

## Privacy and support

- Privacy policy: https://www.termsfeed.com/live/f1ac739e-1c87-4c6c-b87f-88f99e969b7c
- Support: support@powersysops.com, or ask the assistant to raise a support ticket.
- Questions and ideas: [Discussions](https://github.com/Power-Station-Platform/powerstation-plugin/discussions).
- Free power-market data sources and tools: [Awesome Power Market Data](https://github.com/Power-Station-Platform/awesome-power-market-data).
