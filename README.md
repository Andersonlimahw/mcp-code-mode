# mcp-code-mode

**Code Mode MCP server for Notion, GitHub, Vercel, and Supabase.** Instead of exposing one MCP tool per endpoint, it exposes four stable tools: `list_apis`, `search`, `describe`, and `execute`. Models discover compact API signatures, then run a Rhai script that chains API calls and returns only its final value.

This reduces repeated tool definitions and intermediate workflow payloads. The measured Notion five-step workflow uses **521 `o200k_base` tokens** for one `execute` call and its final result, compared with **1,264 tokens** for five calls and results. Including tool definitions and the preceding search round-trip, the measured resident context is **1,107 vs 18,764 tokens**. These are measured with `tiktoken-rs` 0.6.0 using `o200k_base`; they are not Claude tokenizer counts or estimates. Details and methodology: [RECEIPT.md](RECEIPT.md).

## Quickstart

Install Rust from `rust-toolchain.toml`, then build and run:

```bash
cargo install --path crates/mcp-code-mode
export NOTION_TOKEN=ntn_your_integration_token
mcp-code-mode
```

Server communicates over MCP stdio; logs go to stderr. Set provider tokens listed under [environment variables](#environment-variables). Configure your client using one of these examples; replace the executable path or use the installed command as appropriate.

### Claude Code

```bash
claude mcp add --transport stdio mcp-code-mode \
  --env NOTION_TOKEN=ntn_your_integration_token \
  -- mcp-code-mode
```

### Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.mcp-code-mode]
command = "mcp-code-mode"
enabled = true

[mcp_servers.mcp-code-mode.env]
NOTION_TOKEN = "ntn_your_integration_token"
```

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mcp-code-mode": {
      "command": "mcp-code-mode",
      "env": { "NOTION_TOKEN": "ntn_your_integration_token" }
    }
  }
}
```

### Grok Build

This repository is also a Grok Build plugin. `.grok-plugin/plugin.json` registers the `mcp-code-mode` stdio server and the `skill/` usage guide. Install the binary first, so `mcp-code-mode` is on your `PATH`, then install the plugin:

```bash
cargo install --path crates/mcp-code-mode
grok plugin install https://github.com/Andersonlimahw/mcp-code-mode.git
```

The plugin stores no tokens. The server inherits the environment `grok` starts in, so export the tokens you need (see [environment variables](#environment-variables)) before you start it, then check the connection:

```bash
export NOTION_TOKEN=ntn_your_integration_token
grok mcp list-tools mcp-code-mode
```

With no token set, the server exits at startup and Grok reports a failed handshake. The reason is in `~/.grok/logs/mcp/mcp-code-mode.stderr.log`.

## What it does

The Notion pilot uses the public REST API version `2022-06-28`: search, page and block operations, and database operations. GitHub, Vercel, and Supabase use vendored OpenAPI descriptions. Each adapter uses bearer-token authentication. The Vercel `getProjects` binding accepts `from` continuation cursors; `pagination.next` can be passed to `from` or to `until` on the next call. Because `until` is a Rhai keyword, assign it through map indexing:

```rhai
let first = getProjects(#{ limit: 20, teamId: "team_example" });
let next_args = #{ limit: 20, teamId: "team_example" };
next_args["until"] = first.pagination.next;
let second = getProjects(next_args);
```

Use `teamId` or `slug` to scope project requests to a team.

## Tools

| Tool | What the model sends | What comes back |
| --- | --- | --- |
| `list_apis` | nothing | Loaded API ids, base URLs, and operation counts |
| `search` | `query`, optional `adapter` and `limit` | Compact signatures: id, `METHOD /path`, one-line summary, required params as `name:in:type` |
| `describe` | `operation_id`, optional `adapter` | Parameters plus request and response schemas for one operation |
| `execute` | `code` | The script's final expression only |

Path and query parameters are keys on the single argument map. They are removed before the JSON body is sent.

```rhai
let found = search(#{ query: "Launch plan" });
let page = create_page(#{
    parent: #{ page_id: found.results[0].id },
    properties: #{
        title: #{ title: [#{ type: "text", text: #{ content: "Launch checklist" } }] }
    }
});
#{ page_id: page.id }
```

## Layout

| Crate | Role |
| --- | --- |
| `code-mode-core` | `Operation`, `Api` errors, `Clock`, `OperationInvoker` |
| `code-mode-index` | OpenAPI 3.x JSON loader, SQLite FTS5 search index, TTL response cache |
| `code-mode-sandbox` | Rhai engine. No filesystem, no `eval`, `print` discarded |
| `code-mode-adapters` | `ApiAdapter`, generic `OpenApiAdapter`, `NotionAdapter`, HTTP client |
| `code-mode-transport` | Newline-delimited JSON-RPC over stdio |
| `mcp-code-mode` | Binary, composition, token receipt |

`ApiAdapter` is the extension point. Notion, GitHub, Vercel, and Supabase are thin adapters over vendored OpenAPI files (`specs/vendor/SOURCES.json`). A new bearer-token API is another `OpenApiAdapter` plus a JSON spec. The tool list does not grow with the number of endpoints.

SQLite (`rusqlite`, bundled) stores the spec index and a TTL cache of successful GET/HEAD responses. POST, PATCH, PUT, and DELETE are not cached.

## Build, tests, and Notion live smoke

Rust is pinned in `rust-toolchain.toml` (1.99.1) because current crates require it.

```bash
export NOTION_TOKEN=ntn_your_integration_token
cargo run --bin mcp-code-mode
```

The server speaks MCP on stdin/stdout. Logs go to stderr.

```bash
cargo build
cargo test
cargo clippy --workspace --all-targets -- -D warnings
cargo run --bin token-receipt -- RECEIPT.md
```

`RECEIPT.md` is generated by `token-receipt`. It counts tokens with `tiktoken-rs` 0.6.0, encoding `o200k_base`. Regenerate it after changing tool schemas or workflow fixtures; `cargo test` checks that the file matches the generator.

Live Notion check, not part of `cargo test`:

```bash
export NOTION_TOKEN=ntn_your_integration_token
export NOTION_PARENT_PAGE_ID=the_parent_page_uuid
cargo run --bin notion-smoke
```

If either variable is missing, `notion-smoke` exits before it calls Notion. When both are set it creates a page under that parent, edits the page, creates a database under the page, edits the database, and prints an `o200k_base` receipt of the real response bodies versus the script's final value.

## Environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `NOTION_TOKEN` | | Notion bearer token. Enables the `notion` adapter when `CODE_MODE_ADAPTERS` is unset |
| `GITHUB_TOKEN` | | GitHub bearer token. Enables `github` |
| `VERCEL_TOKEN` | | Vercel bearer token. Enables `vercel` |
| `SUPABASE_ACCESS_TOKEN` | | Supabase Management API token. Enables `supabase` |
| `CODE_MODE_ADAPTERS` | every adapter whose token is set | Comma-separated ids: `notion,github,vercel,supabase` |
| `CODE_MODE_ADAPTER_ID` | | Single adapter id, including a custom one used with `CODE_MODE_SPEC` |
| `CODE_MODE_TOKEN_ENV` | `API_TOKEN` for a custom adapter | Env var that holds the bearer token |
| `CODE_MODE_BASE_URL` | `https://api.notion.com` | API origin |
| `CODE_MODE_SPEC` | embedded Notion pilot spec | Path to an OpenAPI 3.x JSON file |
| `CODE_MODE_NOTION_VERSION` | `2022-06-28` | `Notion-Version` header |
| `CODE_MODE_EXTRA_HEADERS` | empty | `Name:Value` pairs separated by `;` |
| `CODE_MODE_CACHE` | `$XDG_CACHE_HOME/mcp-code-mode/cache.db` or `~/.cache/mcp-code-mode/cache.db` | SQLite path. `:memory:` disables the file |
| `CODE_MODE_CACHE_TTL` | `60` | Seconds. `0` disables the response cache |
| `CODE_MODE_HTTP_TIMEOUT_SECS` | `20` | Per-request timeout |
| `CODE_MODE_MAX_CALLS` | `32` | HTTP calls allowed in one script |
| `CODE_MODE_MAX_STRING_SIZE` | `200000` | Maximum configured Rhai string size in characters |
| `CODE_MODE_MAX_RESPONSE_SIZE` | `5000000` | Maximum serialized API response size in bytes injected into Rhai |
| `CODE_MODE_DEBUG` | unset | `1` logs method and path to stderr |

The embedded spec is `specs/notion-2022-06-28.json`. Notion's hosted MCP server (`@notionhq/notion-mcp-server` 2.6.1) speaks the 2025-09-03 data-source API instead. This pilot follows the database endpoints from the 2022-06-28 public REST API, which is what `create database` / `update database` map to. Point `CODE_MODE_SPEC` at another document to load a different surface.

## Limitations

- This server currently uses bearer-token REST adapters. It does not implement OAuth flows or provider-specific interactive login.
- Notion spec intentionally follows `2022-06-28` database endpoints; newer Notion data-source operations are not the same API surface.
- Vendored GitHub, Vercel, and Supabase OpenAPI files can lag upstream changes. `specs/vendor/SOURCES.json` records source and version metadata.
- Rhai has no filesystem access; scripts can call only loaded API bindings. A configurable per-script HTTP call limit and bounded runtime sizes apply.
- The token receipt measures `o200k_base`, not Claude or Cursor model tokenizers. See [RECEIPT.md](RECEIPT.md) for scope and caveats.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for local checks and [SECURITY.md](SECURITY.md) for vulnerability reporting. Repository-specific agent guidance is in [AGENTS.md](AGENTS.md).

## Credits

Created by [Anderson Lima](https://lemon.dev.br). Source: [github.com/Andersonlimahw/mcp-code-mode](https://github.com/Andersonlimahw/mcp-code-mode).
