# tilaa Business MCP server

tilaa Business answers public transport questions for AI agents and travel products: trains between cities, journeys to an address by a set time, departures at a station and the stops of a single service. It runs as a hosted MCP server and as a REST API.

- MCP endpoint: `https://tilaa.app/business/mcp` (Streamable HTTP, OAuth 2.1 with PKCE)
- Website: https://tilaa.app/business

This repository holds no server code. It holds the files that list and install the hosted server: the MCP Registry entry, plugin manifests for Claude, Grok Build (formerly Cursor) and Gemini CLI / Antigravity, setup notes for Cline, and the tilaa agent skill.

## Before you connect

You need a tilaa Business account with a trial or a plan. Sign up at https://tilaa.app/business.

Your MCP client connects with OAuth: you sign in at tilaa.app in your browser and approve the connection. MCP needs no API key. Signing out in an app can leave access active, so to revoke it choose Disconnect under [Connected apps](https://tilaa.app/business/account#connections).

## Connect

### Claude

1. In Claude, open [Customize → Connectors](https://claude.ai/customize/connectors) → Add custom connector.
2. Paste `https://tilaa.app/business/mcp` and select Continue.
3. Select OAuth → Claude's OAuth client (CIMD). Choose Add, then Connect.
4. Sign in at tilaa.app and approve the connection.

### Claude Code

```shell
claude mcp add --transport http --scope user tilaa https://tilaa.app/business/mcp && claude mcp login tilaa
```

Already added tilaa? In Claude Code, choose `/mcp` → tilaa → Authenticate.

To add the server together with the tilaa skill, install the plugin from this repository:

```shell
/plugin marketplace add heytilaa/tilaa-business-mcp
/plugin install tilaa-business@tilaa
```

### ChatGPT

1. In [ChatGPT Plugins](https://chatgpt.com/plugins), select + → Add custom MCP server. Your workspace must allow custom servers.
2. Name it tilaa and paste `https://tilaa.app/business/mcp`.
3. Choose OAuth and connect. If you added tilaa before, remove any old authentication headers first.
4. Sign in at tilaa.app and approve the connection.

### Codex

In Codex, open Settings → MCP servers → Add server. Name it tilaa, choose Streamable HTTP and paste `https://tilaa.app/business/mcp`. Save the server, select Restart if prompted, then Authenticate next to tilaa.

Codex CLI:

```shell
codex mcp add tilaa --url https://tilaa.app/business/mcp
codex mcp login tilaa
```

Already added tilaa? Remove any old headers from its settings, then run `codex mcp login tilaa`.

### Grok Build (formerly Cursor)

Use [Open in Cursor](https://tilaa.app/business#setup-cursor), then choose OAuth and connect.

Or add this entry to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "tilaa": {
      "url": "https://tilaa.app/business/mcp"
    }
  }
}
```

This repository is also a Grok Build plugin (`.cursor-plugin/plugin.json` and `mcp.json`), which adds the server and the skill.

### VS Code

Use [Open in VS Code](https://tilaa.app/business#setup-vscode), then choose OAuth and connect.

Or add this entry to `.vscode/mcp.json`:

```json
{
  "servers": {
    "tilaa": {
      "type": "http",
      "url": "https://tilaa.app/business/mcp"
    }
  }
}
```

### Gemini CLI and Antigravity

```shell
gemini extensions install https://github.com/heytilaa/tilaa-business-mcp
```

On first use the CLI opens tilaa.app to sign in. To sign in again, run `/mcp auth tilaa`. In Antigravity CLI, bring the extension over with `agy plugin import gemini`.

### Cline

See [llms-install.md](llms-install.md).

### Any other MCP client

Add `https://tilaa.app/business/mcp` as a Streamable HTTP server and choose OAuth. Clients that don't use Client ID Metadata Documents register themselves through dynamic client registration. If you added tilaa before, remove any old authentication headers first.

For your own chatbot or booking site, call the REST API from your server with an API key instead: [REST guide](https://tilaa.app/business/docs/en/chatbot.md) and [OpenAPI](https://tilaa.app/business/openapi.json).

## Tools

| Tool | What it does | Uses a journey from the allowance |
|---|---|---|
| `find_trains` | Trains between two cities or stations in one search. Up to three rail options with transfer walks, never buses. `max_transfers: 0` means direct only. | Yes, one per successful search |
| `plan_journey` | A public transport journey between stations, stops, places or coordinates. Arrive by a deadline or leave after a time. Optional modes, vias, transfer limits, walking, wheelchair and bicycle preferences. | Yes, one per successful search |
| `search_places` | Addresses, attractions and stops, optionally by country, mode or near a point. | No |
| `get_stop_times` | Next departures or arrivals at one station, with platforms, changes and cancellations. | No |
| `get_trip` | Stop calls, times, platforms and cancellations of one service, from a `trip_id`. | No |
| `nearby_stops` | Stops within a radius of a point, nearest first. Distance is straight-line. | No |
| `get_plans` | tilaa Business plans, journey limits, trial terms and a checkout link for the account owner. It never charges a card or starts a trial. | No |

Every tool carries a title and `readOnlyHint`, `destructiveHint` and `openWorldHint` annotations. `find_trains` and `plan_journey` are marked `readOnlyHint: false` only because a successful search uses one journey from the account's monthly allowance. No tool changes anything else.

The server also offers two prompts (`compare_trains`, `postojna_visit`) and three resources (setup, coverage, pricing).

Answers give local times, the stops to board and leave at, transfers, the time each change takes, platforms where known and the last walk. Each time is marked scheduled, adjusted or live. Live times appear where the operator provides them.

tilaa Business plans journeys only. It doesn't sell tickets, seats or fares.

## Coverage

Journeys have been checked in 43 countries and territories, from Slovenia, Austria and Italy to Japan, Brazil and the United States. Service varies by stop and day. The [coverage list](https://tilaa.app/business/coverage.md) gives a sample route in each.

## Pricing

A 7-day trial with 250 journeys, then Studio at €49 a month (5,000 journeys) or Agency at €149 a month (25,000): https://tilaa.app/business#pricing

## Links

- Setup guide: https://tilaa.app/business/docs/en/agent.md
- Agent skill: https://tilaa.app/business/SKILL.md (copied in [skills/tilaa-transit](skills/tilaa-transit/SKILL.md))
- MCP Server Card: https://tilaa.app/business/mcp/server-card
- OpenAPI: https://tilaa.app/business/openapi.json
- Terms and privacy: https://tilaa.app/business/terms
- Support: business@tilaa.app

## What's in this repository

| Path | For |
|---|---|
| `server.json` | The official MCP Registry entry (`app.tilaa/business`) |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | Claude plugin and Claude Code marketplace |
| `.cursor-plugin/plugin.json`, `mcp.json` | Grok Build plugin |
| `gemini-extension.json` | Gemini CLI extension, also importable into Antigravity |
| `skills/tilaa-transit/SKILL.md` | The tilaa agent skill, as served at tilaa.app |
| `llms-install.md` | Setup steps for Cline and other agents |
| `icons/` | The tilaa app icon: SVG and PNG at 512, 400, 256, 128 and 48 px |

The plugins connect only to `https://tilaa.app/business/mcp`. They run no local code and send nothing anywhere else.
