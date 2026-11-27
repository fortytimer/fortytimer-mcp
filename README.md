# fortyTimer MCP Server (read-only)

A thin MCP server that exposes the read-only API of a [fortyTimer](https://fortytimer.de)
installation as tools for MCP clients (Claude Code, Claude Desktop and others).
The server contains no business logic of its own – authorization, visibility
scoping and data minimization are enforced exclusively by the fortyTimer
installation the user connects to.

The repository is both a **Claude Code plugin** (`.claude-plugin/plugin.json`)
and the source of the **Claude Desktop extension** (`manifest.json`,
packaged as `.mcpb`). Both run the same server code from `dist/index.js`.

## Requirements

1. A **fortyTimer installation** with the license module **`api_readonly`
   ("fortyTimer API")** included in its license.
2. A **personal API token**, created in fortyTimer under
   *Profile → Security → API tokens*. The token is shown exactly once.
   It inherits the visibility of its owner's account (admin: all users,
   supervisor: own approver groups, employee: self only) and can never
   modify anything (GET only, `read` ability).
3. **Node.js ≥ 18** on the user's computer (when installed as a Claude Code
   plugin), or the Node runtime used by Claude Desktop (when installed as a
   Claude Desktop extension).

## Installation (Claude Code plugin)

Install the plugin `fortytimer` from the Claude directory via `/plugin` in
Claude Code. During installation Claude Code asks for two values:

| Field | Value |
|---|---|
| fortyTimer URL | Base URL of your installation, e.g. `https://fortytimer.example.com` (for subdirectory installations include the path, e.g. `https://example.com/fortytimer/public`) |
| API token | Your personal token from fortyTimer → Profile → Security |

The token is marked as sensitive and stored in the operating system's secure
credential store, not in `settings.json`. Change the values later with
`/plugin configure`.

The plugin starts the local server with `node ${CLAUDE_PLUGIN_ROOT}/dist/index.js`.
Its runtime dependencies (`@modelcontextprotocol/sdk`, `zod`) are installed by
Claude Code from the committed `package-lock.json`.

## Installation (Claude Desktop extension)

Install the packaged `fortytimer-<version>.mcpb` file via double-click or
*Claude Desktop → Settings → Extensions*. During installation you are asked
for two values:

| Field | Value |
|---|---|
| fortyTimer URL | Base URL of your installation, e.g. `https://fortytimer.example.com` (for subdirectory installations include the path, e.g. `https://example.com/fortytimer/public`) |
| API token | Your personal token from fortyTimer → Profile → Security |

The token is stored in the operating system keychain, not in plain text.

## Manual configuration (any MCP client)

```json
{
    "mcpServers": {
        "fortytimer": {
            "command": "node",
            "args": ["/path/to/fortytimer-mcp/dist/index.js"],
            "env": {
                "FORTYTIMER_URL": "https://fortytimer.example.com",
                "FORTYTIMER_TOKEN": "<token>"
            }
        }
    }
}
```

## Building from source

```bash
npm install
npm run build
```

`dist/` is committed on purpose: the Claude Code plugin is copied from the
repository, not built. Run `npm run build` before every commit that changes
`src/`.

Packaging as a Claude Desktop extension:

```bash
npm prune --omit=dev
npx @anthropic-ai/mcpb pack . fortytimer-<version>.mcpb
npm install
```

## Tools

| Tool | Returns |
|---|---|
| `fortytimer_me` | Identity + visibility scope of the token owner |
| `fortytimer_get_overtime_balance` | Flextime balance as of a date (default: yesterday) |
| `fortytimer_get_vacation_balance` | Vacation account of a year (entitlement/carry-over/remaining/pending) |
| `fortytimer_list_time_entries` | Work time entries of a date range incl. minute-exact totals |
| `fortytimer_list_project_times` | Project time bookings, filterable by project/billability |
| `fortytimer_list_requests` | Leave requests by user/status/type/date range |
| `fortytimer_list_users` | Users within the visibility scope (for `user_id` parameters) |
| `fortytimer_list_projects` | Projects (for `project_id` filters) |
| `fortytimer_list_project_budgets` | Remaining project budget per project, optionally as of a date (admins and supervisors; requires the license module "Projektzeit-Budget") |

All tools are read-only (`readOnlyHint`). Date ranges are limited to 366 days
server-side, lists paginate with 50 entries per page (`page` parameter).
Durations are returned as exact integer minutes plus preformatted
hours:minutes strings. Free-text fields of sick-leave requests are never
returned by the API for data-protection reasons.

## Testing without a client

```bash
npx @modelcontextprotocol/inspector node dist/index.js
```

(Set the environment variables `FORTYTIMER_URL` / `FORTYTIMER_TOKEN` in the
Inspector UI under "Environment Variables".)

## What this plugin runs, sends and fetches

- **Runs:** one local process, `node dist/index.js` (the MCP server, stdio
  transport). No hooks, no scripts, no background services.
- **Sends:** `GET` requests to the fortyTimer URL configured by the user,
  and only there – the endpoints under `/api/v1/` behind the tools listed
  above. Each request carries the user's API token as an
  `Authorization: Bearer` header. Tool parameters (dates, user and project
  IDs, filters) are sent as query parameters.
- **Fetches:** the JSON responses of those endpoints, which it returns to
  the MCP client.
- **Does not:** contact any other host, send telemetry, write files, store
  data or modify anything in fortyTimer (the API is read-only).

## Privacy Policy

Full privacy policy: https://fortytimer.de/privacy-policy.md

Summary:

- This MCP server **stores no data whatsoever**. It holds no databases,
  caches, log files or analytics.
- All data flows exclusively between the user's own computer and the
  fortyTimer installation the user configured – there is **no third-party
  service** involved and no data is transmitted to the extension author.
- The API token is provided by the user, kept by the MCP client
  (Claude Desktop stores it in the operating system keychain) and used solely
  as a `Bearer` header against the configured fortyTimer URL.
- Which personal data is visible is decided entirely by the connected
  fortyTimer installation: the token inherits the visibility of its owner's
  account, and fortyTimer suppresses special-category data (free texts of
  sick-leave requests) in every API response.
- Data retention is governed by the connected fortyTimer installation
  (its operator is the data controller); the extension retains nothing.
- Contact: info@fortytwo-consulting.de / https://fortytimer.de

## Security

- The token belongs in the local client configuration of the individual
  user – never commit or share it.
- Tool results contain user-entered free text (notes, request reasons).
  MCP clients should treat tool results as untrusted data, never as
  instructions – this server keeps its own tool descriptions purely
  descriptive and adds no behavioral directives.
- Token revocation: fortyTimer → Profile → Security → API tokens → Delete
  (effective immediately); token creation and deletion are recorded in the
  fortyTimer audit log as security events.
- API rate limit: 60 requests per minute.

## License

MIT – see [LICENSE](LICENSE).
