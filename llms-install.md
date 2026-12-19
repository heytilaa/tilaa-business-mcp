# Installing tilaa Business in Cline

These steps are for an agent such as Cline setting up the tilaa Business MCP server for a user.

tilaa Business is a hosted, remote MCP server. There is nothing to clone, build or run locally.

- URL: `https://tilaa.app/business/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with PKCE. The client registers itself through dynamic client registration, and the user signs in at tilaa.app in the browser.

## What the user needs

A tilaa Business account with a trial or a plan, from https://tilaa.app/business. If they don't have one, tell them so and give them that link. Don't create an account, start a trial or enter card details for them.

## Steps

1. Add the server to the MCP settings file (`cline_mcp_settings.json`, or `~/.cline/data/settings/cline_mcp_settings.json` for the Cline CLI) under `mcpServers`:

   ```json
   {
     "mcpServers": {
       "tilaa": {
         "type": "streamableHttp",
         "url": "https://tilaa.app/business/mcp",
         "disabled": false,
         "autoApprove": []
       }
     }
   }
   ```

   In the IDE, the same can be done in MCP Servers → Remote Servers: Server Name `tilaa`, Server URL `https://tilaa.app/business/mcp`, Transport Type Streamable HTTP, then Add Server.

   With the Cline CLI:

   ```shell
   cline mcp add tilaa https://tilaa.app/business/mcp --transport http --yes
   ```

2. Don't add any `headers`. No API key or bearer token belongs in this entry. If an older `tilaa` entry has `X-Tilaa-Key` or `Authorization` headers, remove them.

3. Start the OAuth sign-in. In the Cline CLI, run `cline mcp` and choose Authorize OAuth for `tilaa`. The browser opens tilaa.app, where the user signs in with their email and approves the connection. Never ask the user to paste a sign-in code, password, API key or card number into the chat.

4. Check that the server lists these tools: `find_trains`, `plan_journey`, `search_places`, `get_stop_times`, `get_trip`, `nearby_stops`, `get_plans`.

5. Try one search to confirm it works, for example `find_trains` with:

   ```json
   { "from": "Ljubljana", "to": "Vienna", "limit": 3 }
   ```

   A successful search uses one journey from the account's allowance. Station boards, trip details and place or stop lookups use none.

## If something fails

- `key_required` or `401`: the entry has old headers, or the sign-in didn't finish. Remove the headers and authorize again.
- `access_revoked`: the user disconnected the app at https://tilaa.app/business/account#connections. Authorize again.
- `quota_exceeded`: the account's journey allowance is used up. Don't retry.
- `rate_limited`: wait 60 seconds.

Setup guide: https://tilaa.app/business/docs/en/agent.md · Support: business@tilaa.app
