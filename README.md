# Claude Code ↔ Dynamics 365 F&O: MCP integration

How to connect [Claude Code](https://code.claude.com/docs) to the MCP server built into Microsoft Dynamics 365 Finance & Operations, so you can query data, walk through forms and call custom X++ actions in plain language.

It takes one command and no extra code. Claude Code talks to the D365 endpoint over HTTP and asks Azure CLI for a fresh token whenever it connects.

This repo started in March 2026 as a small Node.js proxy, because back then that was the only way to get the two talking. The proxy is no longer needed. It is still here, described in [Legacy: the stdio proxy](#legacy-the-stdio-proxy), in case you run an older Claude Code or just want to see how it worked.

Last tested in December 2026 with Claude Code 2.1.346 and Azure CLI 2.94 on WSL Ubuntu.

## How it works

```
┌─────────────┐      HTTPS + Bearer token      ┌──────────────────┐
│ Claude Code │ ◄────────────────────────────► │ D365 F&O MCP     │
└─────────────┘                                │ server (remote)  │
       │                                       └──────────────────┘
       │ headersHelper
       ▼
┌──────────────────────────────┐
│ az account get-access-token  │
└──────────────────────────────┘
```

The server entry has a `headersHelper`: a shell command that prints the HTTP headers to send. Here it calls `az account get-access-token` and wraps the result in an `Authorization` header. Claude Code runs it when it connects, so you never paste a token anywhere and you don't have to think about tokens expiring after an hour. Details are in the [Claude Code MCP docs](https://code.claude.com/docs/en/mcp).

## Prerequisites

- D365 F&O version 10.0.47 or later (or 10.0.46 PQU-2 / 10.0.45 PQU-7), on a Tier 2+ or Unified Developer Environment. Microsoft does not support the MCP server on Cloud Hosted Environments. See [Microsoft's MCP server docs](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/copilot-mcp).
- Azure CLI, logged in (`az login`) as a user who has access to the D365 environment.
- Claude Code (CLI or the VS Code extension).

## Setup

### Step 1: Azure CLI

```bash
# Install if needed: https://learn.microsoft.com/en-us/cli/azure/install-azure-cli

az login

# Quick test: should print a long token string
az account get-access-token \
  --resource "https://YOUR-ENVIRONMENT.operations.dynamics.com" \
  --query accessToken -o tsv
```

### Step 2: Allow the Azure CLI client in D365

D365 only accepts MCP connections from client apps on its allow list, and Azure CLI is not on it by default.

1. Open your D365 F&O environment in the browser.
2. Go to **System administration > Setup > Allowed MCP clients**.
3. Add a row:
   - **Name**: `AzureCLI-ClaudeCode` (anything you like)
   - **Client ID**: `04b07795-8ddb-461a-bbee-02f9e1bf7b46`
   - **Allowed**: yes
4. Save. It can take about a minute before every server picks up the change.

![Allowed MCP Clients form in D365](d365foMCPclient_form.jpg)

That client ID belongs to Azure CLI itself. It is a Microsoft first-party app and the same for everyone, so you don't need your own app registration. If you want to check it, paste the token from Step 1 into [jwt.ms](https://jwt.ms) and look at the `appid` claim.

Microsoft's list of clients that are allowed out of the box is in [their MCP security docs](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/mcp/mcp-security).

### Step 3: Add the server to Claude Code

Run this in the project where you want to use D365, with your environment URL in both places:

```bash
claude mcp add-json --scope local dynamics365fo "$(cat <<'EOF'
{
  "type": "http",
  "url": "https://YOUR-ENVIRONMENT.operations.dynamics.com/mcp",
  "headersHelper": "printf '{\"Authorization\":\"Bearer %s\"}' \"$(az account get-access-token --resource https://YOUR-ENVIRONMENT.operations.dynamics.com --query accessToken -o tsv | tr -d '\\r\\n')\""
}
EOF
)"
```

`--scope local` keeps the entry in your own Claude Code config for this project, so your environment URL doesn't end up in git.

The same JSON object also works as an entry under `mcpServers` in a project `.mcp.json` if you want to share the setup with a team. In that case Claude Code runs the helper only after you accept the workspace trust prompt. The local-scope variant is the one tested here.

### Step 4: Check it

```bash
claude mcp get dynamics365fo
```

You should see `Status: ✔ Connected`. In a running session, type `/mcp` and reconnect the server, then try something like: *"Find the SalesOrderHeaders entity in D365"*.

## Limiting writes

The server can create, update and delete records, and you may not want that on a production environment. The rules below go in `.claude/settings.local.json`. They block the direct write tools and make Claude ask you before it uses the ones that can change data indirectly (setting form fields, clicking buttons, calling X++ actions):

```json
{
  "permissions": {
    "deny": [
      "mcp__dynamics365fo__data_create_entities",
      "mcp__dynamics365fo__data_update_entities",
      "mcp__dynamics365fo__data_delete_entities",
      "mcp__dynamics365fo__form_save_form"
    ],
    "ask": [
      "mcp__dynamics365fo__form_set_control_values",
      "mcp__dynamics365fo__form_click_control",
      "mcp__dynamics365fo__api_invoke_action"
    ]
  }
}
```

The tools under `ask` can still write once you approve them. The D365 security roles of the user you logged in with still apply, and a read-only role protects better than these rules.

## D365 MCP tools

Once connected you get 21 tools in three groups:

- Data: `data_find_entity_type`, `data_get_entity_metadata`, `data_find_entities_sql`, `data_create_entities`, `data_update_entities`, `data_delete_entities`
- Form: `form_find_menu_item`, `form_open_menu_item`, `form_find_controls`, `form_set_control_values`, `form_click_control`, `form_filter_form`, `form_filter_grid`, `form_sort_grid_column`, `form_select_grid_row`, `form_open_lookup`, `form_open_or_close_tab`, `form_save_form`, `form_close_form`
- API: `api_find_actions`, `api_invoke_action` (custom X++ classes exposed as actions)

For reading and writing records, the data tools are faster and more reliable than driving forms. The server's own instructions tell Claude to prefer them too.

## Cost and token usage

Microsoft bills tool calls. According to [Microsoft's docs](https://learn.microsoft.com/en-us/dynamics365/fin-ops-core/dev-itpro/copilot/copilot-mcp), clients other than Copilot Studio are charged one Copilot credit per 10 tool calls, and Claude Code can make a lot of calls in one conversation.

D365 also returns large payloads. Entity metadata and wide query results eat the context window. Two habits keep that down:

- Queries go through `data_find_entities_sql`. Ask Claude for the specific columns you need, a `TOP N` and a `WHERE` clause.
- Let Claude keep a local notes file with things that rarely change, such as entity names, field lists and control names. It can read that file instead of asking the server again.

An opening prompt that sets this up:

```txt
## Session context:
- The file `d365fo-mcp-memory.md` in the project root is a local cache for dynamics365fo MCP tool data
- Before any query to the dynamics365fo MCP tool, check this file first — if data is there and current, use it without calling MCP tools
- If data is missing, insufficient, or ambiguous — call dynamics365fo MCP tool and save the result to the memory file
- Save to memory: entity metadata, field schemas, control names, semi-static query results (with query date)
- Modify the memory file without asking for confirmation

##Start by reading d365fo-mcp-memory.md to load context.
```

## Troubleshooting

`claude mcp get dynamics365fo` shows the error the server returned, which usually tells you which of these you hit.

- A 403 with `Appid '04b07795-...' is not allowed to access the MCP endpoint` means the client ID from Step 2 is missing, or was added less than a minute ago.
- If the helper fails or the server answers 401, your `az login` session has expired or you are logged in to a different tenant. Run `az login` again and repeat the token test from Step 1.
- If `az` is not found, remember that the helper runs in a shell, so `az` has to be on the `PATH` that Claude Code sees. On WSL, a Linux-side install of Azure CLI is the simplest option.
- If the server connects but tools fail, check that your user has the right D365 security roles and that the *Dynamics 365 ERP Model Context Protocol server* feature is enabled in Feature management.

## Legacy: the stdio proxy

> Current Claude Code versions don't need this. It is kept for reference and for older versions.

When this repo was first published (March 2026), connecting Claude Code straight to the D365 endpoint wasn't practical, for three reasons:

1. D365 needs an `Authorization: Bearer <token>` header from Entra ID on every request, and Claude Code's server configuration was static, with no way to compute a header at connect time.
2. Even a hardcoded token would die after 60 to 90 minutes, and the session would start failing with `401 Unauthorized`.
3. Claude Code was built around `stdio` and preferred to spawn MCP servers as local child processes.

So `mcp-dynamics365fo-proxy.mjs` sat in the middle. Claude Code saw a local stdio server, and D365 saw an HTTP client with a valid token.

```
┌─────────────┐  stdio (JSON-RPC)  ┌───────────────────┐  HTTPS + Bearer  ┌──────────────────┐
│ Claude Code │ ◄───────────────►  │ mcp-dynamics365fo │ ◄──────────────► │ D365 F&O MCP     │
│ (IDE/CLI)   │  stdin / stdout    │ proxy.mjs         │  HTTP POST       │ Server (remote)  │
└─────────────┘                    └───────────────────┘                  └──────────────────┘
                                          │
                                          │ az account get-access-token
                                          ▼
                                   ┌──────────────────┐
                                   │ Azure CLI (az)   │
                                   │ Token Provider   │
                                   └──────────────────┘
```

1. Claude Code spawns the proxy as a child process (configured in `.mcp.json`).
2. It sends JSON-RPC messages to the proxy's stdin.
3. The proxy gets a Bearer token from Azure CLI and forwards each message as an HTTP POST to the D365 MCP endpoint.
4. D365 responds with plain JSON or an SSE stream. The proxy parses it and writes the result to stdout.
5. The `mcp-session-id` header is carried across requests so D365 keeps its server-side state.

The proxy fetches a new token every 45 minutes, because Entra ID tokens last roughly 60 to 75 minutes.

### Using the proxy

You need Node.js 22+ in addition to the prerequisites above. Steps 1 and 2 are the same.

```bash
git clone https://github.com/axpolik/claude-code-d365fo-mcp.git
cp claude-code-d365fo-mcp/.mcp.json /path/to/your/project/.mcp.json
```

Then edit `.mcp.json`:

```json
{
  "mcpServers": {
    "dynamics365fo": {
      "command": "/absolute/path/to/node",
      "args": ["/absolute/path/to/mcp-dynamics365fo-proxy.mjs"],
      "env": {
        "PATH": "/mnt/c/Program Files/Microsoft SDKs/Azure/CLI2/wbin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
        "D365_MCP_URL": "https://YOUR-ENVIRONMENT.sandbox.operations.dynamics.com/mcp",
        "D365_RESOURCE": "https://YOUR-ENVIRONMENT.sandbox.operations.dynamics.com"
      }
    }
  }
}
```

- `command` can be just `"node"` if it's on your PATH, or a full path such as `"/home/user/.nvm/versions/node/v22.22.0/bin/node"`.
- `args` needs the absolute path to the proxy script.
- `D365_MCP_URL` / `D365_RESOURCE` are your environment URL, with and without `/mcp`.
- `env.PATH` must include the directory where `az` lives. On WSL with a Windows-side Azure CLI, that is the `/mnt/c/...` entry above.

To debug it, run the proxy by hand. If it crashes you see the Node.js error right away. If it sits there silently, it is working and waiting for JSON-RPC on stdin.

```bash
D365_MCP_URL="https://YOUR-ENV.operations.dynamics.com/mcp" \
D365_RESOURCE="https://YOUR-ENV.operations.dynamics.com" \
node mcp-dynamics365fo-proxy.mjs
```

"Token refresh failed" in its output means your `az login` session expired.

## Files

```
claude-code-d365fo-mcp/
├── README.md                       # You're reading it
├── d365foMCPclient_form.jpg        # Screenshot of the Allowed MCP clients form
├── mcp-dynamics365fo-proxy.mjs     # Legacy: the stdio ↔ HTTP proxy
└── .mcp.json                       # Legacy: Claude Code config template for the proxy
```

## License

MIT
