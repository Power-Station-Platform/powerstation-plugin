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

**For company administrators:** to make Claude Code suggest PowerStation to your developers when their work touches transmission, power price or FERC data, add this marketplace to your managed settings:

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

## Why data teams use it

If you build reports, models or tools for a power trading desk, you usually collect the data yourself. Transmission capacity is posted on the websites of dozens of transmission providers. Prices come from eight grid operators, each with its own API, format and sign-in. FERC sales data comes in large quarterly files. Most of the work is collecting and cleaning, not analysis.

PowerStation already collects, cleans and stores this data. Connect your AI assistant to PowerStation, and the assistant gets the data for you in one consistent form, under your own account. For example, you can tell Claude Code:

- "Build a chart of last month's day-ahead and real-time prices at SP15 and NP15, and show the hours where they differed by more than $20."
- "Write a morning report of our confirmed transmission for the next seven days, path by path."
- "List the companies that bought power at the Four Corners delivery point last quarter, with their average prices."
- "Summarize our deals that deliver next month, by counterparty and delivery point."

Claude Code then writes the code and calls PowerStation for the data. You do not write a scraper or an API client for each source.

## What you can ask

- **Transmission capacity and reservations.** Transmission providers post how much capacity is available on each path, and companies send them requests to reserve it. PowerStation reads these postings and requests from about 60 North American transmission providers. You can:
  - search transmission requests by provider, path, date and status;
  - list your own company's requests and its long-term reservations;
  - check the available capacity on a path, or find the routes that can deliver power into a point;
  - with the right permission and your explicit request, reserve, confirm or withdraw a transmission request.
- **Automatic reservation rules.** In PowerStation, a trader can set a rule that requests transmission as soon as capacity becomes available on a path. You can list your rules and turn a rule on or off.
- **Wholesale power prices.** Grid operators publish a wholesale price for each point on their grid every hour. This price is the locational marginal price (LMP). You can get hourly day-ahead and real-time prices for PJM, MISO, SPP, ERCOT, CAISO, NYISO and ISO New England, and for Ontario (IESO) border points, or their daily and monthly averages.
- **Your company's deal book (read only).** You can search and read the power deals that your company records in PowerStation, check the book structure, and search schedules and e-tags. An e-tag is the electronic record that schedules one power transfer between grid operators.
- **Market intelligence from FERC filings.** Every seller that FERC regulates reports each power sale in its Electric Quarterly Report (EQR), and the reports are public. You can search sellers and contracts, summarize sale and capacity prices, find who buys power at a delivery point, find companies new to a region, and search public requests for proposals (RFPs).
- **Support.** You can raise a PowerStation support ticket from the chat.

## Sign-in

Your client registers itself with PowerStation (OAuth 2.1 with PKCE). There is no API key to copy and no shared account. Each person signs in as themselves and sees only what their PowerStation account allows.

## Safety

Tools that change data are marked, so the assistant asks before it acts. A transmission reservation is a real request to a transmission provider; the assistant previews it and repeats the details back before it submits. Read-only tools never change anything.

## Try it on Glama

The [PowerStation connector page on Glama](https://glama.ai/mcp/connectors/com.powerstationplatform/powerstation) lets you browse the server's tools and check its quality score before you add it to your client.

## Extra: a writing skill for AI agents

[Third grade writing](extras/third-grade-writing/) is a free skill that makes an AI agent explain its work so a person understands it on the first read: the point first with its "because", glue words between sentences, and the "why test". It is separate from the plugin.

## Learn more

- Documentation: https://www.powerstationplatform.com/crystalball/mcp-server
- Official MCP Registry entry: `com.powerstationplatform/powerstation`

## Privacy and support

- Privacy policy: https://www.termsfeed.com/live/f1ac739e-1c87-4c6c-b87f-88f99e969b7c
- Support: support@powersysops.com, or ask the assistant to raise a support ticket.
- Questions and ideas: [Discussions](https://github.com/Power-Station-Platform/powerstation-plugin/discussions).
- Free power-market data sources and tools: [Awesome Power Market Data](https://github.com/Power-Station-Platform/awesome-power-market-data).
