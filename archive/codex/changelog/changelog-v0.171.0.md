# Changelog for version 0.171.0

## Summary

Codex adds GPT-6.2 Sol and Astra, enables the terminal workspace by default, and supports noninteractive execution on remote app servers. The release also adds composer undo/redo, remote-control management, and experimental custom status lines. Beyond the published highlights, source changes add SPIFFE authentication and new client APIs; protocol removals and transport changes require attention from integration authors.

## New Features


### Terminal Workspace Enabled by Default

View documents, images, and subagent transcripts alongside your main conversation without enabling `tui_workspace`.

Open local file links for read-only previews with search, selection, copying, and link navigation. Source links preserve line and column targets. The sidebar chooser lists conversation files and subagents with their status, and agent activity links open the corresponding transcript.

- Source previews are limited to 1 MiB and 10,000 lines.
- Generated images appear after the answer, with sidebar image previews available.


### GPT-6.2 Sol and Astra

The model catalogs now include `gpt-6.2-sol` and `gpt-6.2-astra`. Sol becomes the default catalog selection; Astra provides another choice for complex coding and professional work.

```bash
codex --model gpt-6.2-astra
```


### Composer Undo and Redo

The non-Vim prompt composer now supports undo and redo, including restoration of attachments and large pasted text.

Use `Alt+Z` on Unix or `Ctrl+Z` on Windows to undo, and add Shift to redo. `F7` and `Shift+F7` also work; macOS additionally supports Command-based bindings when the terminal reports them.

Customize the shortcuts in `config.toml`:

```toml
[tui.keymap.composer]
undo = "alt-z"
redo = "alt-shift-z"
```


### Remote Noninteractive Sessions

Use `codex exec --remote <ADDR>` to start a noninteractive session on an existing app server, or resume one by thread UUID. Execution uses the server’s configuration and credentials.

```bash
codex exec --remote ws://127.0.0.1:4500 "Run the test suite"

codex exec --remote ws://127.0.0.1:4500 \
  resume "$THREAD_UUID" "Continue the investigation"
```

For authenticated WebSocket connections, use `--remote-auth-token-env ENV_VAR` with `wss://` or loopback `ws://`.

- Supports prompts, UUID-based resume, and output options such as `--json`.
- Local model, sandbox, working-directory, image, and configuration overrides are rejected; configure those on the server.
- Remote resume requires an idle thread and does not support `--last`.


### Remote Control from the TUI

Run `/rc`, or its alias `/remote`, to enable or disable remote control for the local background server. Choose “Add device” to display a pairing code for another device.

The setting applies to local sessions and persists across daemon restarts. Managing it requires a supported Codex-managed local background server, ChatGPT authentication, and permission from managed requirements. `/daemon` provides server update guidance when needed.


### Change the Default Model Provider through the App Server

Clients can select a configured provider for new threads and unscoped model listings without restarting the server:

```json
{"jsonrpc":"2.0","id":1,"method":"modelProvider/default/set","params":{"providerId":"my_gateway"}}
```

`model/list` now follows the current default when `modelProvider` is omitted. Existing threads retain their provider; pass that provider explicitly when listing models for them. Editing the active provider through `modelProvider/config/write` also refreshes its catalog.


### SPIFFE Workload Identity Authentication

On Unix, Codex can acquire JWT-SVID assertions from a SPIFFE Workload API instead of reading an identity-token file. This lets automated deployments use rotating workload credentials.

Set these variables on the process that owns Codex authentication:

```bash
export OPENAI_FEDERATION_RULE_ID="your-federation-rule"
export OPENAI_IDENTITY_TOKEN_SOURCE="spiffe"
export SPIFFE_ENDPOINT_SOCKET="unix:///run/spire/agent.sock"
export OPENAI_SPIFFE_AUDIENCE="your-audience"
export OPENAI_SPIFFE_ID="spiffe://example.org/workload"
```

`OPENAI_SPIFFE_ID` is optional when exactly one JWT-SVID is returned. Unset `OPENAI_IDENTITY_TOKEN_FILE` in SPIFFE mode. Only Unix socket endpoints are supported; remote deployments need the socket on the authentication host.


### Process Responses after Completion

A new setting lets Codex buffer response items, including text and tool calls, until the response completes, synchronous post-hooks finish, and budget charges are posted.

```toml
[responses]
process_mode = "after_complete_response"
```

The default remains `"streaming"`, which permits processing items as they arrive.


### Custom MCP Status Lines [Experimental]

Replace the built-in footer with a status line supplied by an MCP server. `/statusline` now offers provider selection and an authoring flow backed by a bundled starter skill and TypeScript contracts.

Enable the feature, restart the TUI, then open `/statusline`:

```toml
[features]
tui_extensions_statusline = true
```

A saved provider can also be selected explicitly:

```toml
[tui]
status_line_provider = { server = "my-statusline", tool = "statusline" }
```

Providers receive the displayed thread’s model, workspace, permissions, usage, costs, and account information where available. They advertise a `statusline` entrypoint and return a JSON UI tree through `resources/read`.

- Reads have a one-second deadline; successful reads are followed by a one-second polling interval.
- Failures fall back to the built-in footer; reselect the provider to restart polling.
- Set `status_line_provider = "default"` to restore built-in items. Project configuration cannot select a provider.


### Transparent TCP for Linux Sandboxes [Experimental]

Managed network proxying can now capture outbound TCP from programs that do not honor HTTP proxy variables, including native database clients.

With managed SOCKS5 enabled, opt in through the network policy:

```toml
[permissions.network]
enabled = true
transparent_tcp = true
```

For direct sandbox diagnostics:

```bash
codex sandbox --transparent-tcp --permission-profile db -- psql -h pg.example
```

This requires Linux, supported distro `bwrap`, user and network namespaces, IPv6, and read/write access to `/dev/net/tun`. Remote executors must advertise `networkProxyTransparentTcp`. General UDP, QUIC, and ICMP are outside this mode.


### Streaming Thread Search [Experimental]

App-server clients initialized with `experimentalApi: true` can use `thread/search/stream` to display provisional results while a search runs.

```json
{"jsonrpc":"2.0","id":42,"method":"thread/search/stream","params":{"searchTerm":"deployment"}}
```

Results arrive through `thread/search/partial`, correlated by `requestId`. Replace provisional results with the final response, which defines authoritative ordering and pagination.

Cancel searches on the same connection using `thread/search/cancel` or `thread/search/stream/cancel`. Streaming queries allow up to 65,536 UTF-8 bytes after trimming.


### Persisted Realtime History [Experimental]

The new `thread/realtime/list` method provides paginated access to persisted realtime events for clients using `experimentalApi: true`.

```json
{"jsonrpc":"2.0","id":1,"method":"thread/realtime/list","params":{"threadId":"THREAD_ID","limit":50}}
```

Clients can filter by session, observation time, or event ID, and page through an immutable snapshot. Responses report whether coverage is `unsupported`, `pending`, or `ready`. Realtime events also gain timestamped transcript frames and records connecting accepted voice input to started or steered turns.

## In Development


### Automatic Marketplace Updates

`marketplaces.<name>.auto_update` is now parsed and preserved when re-adding the same marketplace source. It defaults to false. The changes establish configuration support, but do not wire the setting into automatic update execution.


### Guardian Review Improvements

Guardian v3 gains live evidence retrieval, reusable reviewer conversations, subscriber inboxes, and lifecycle-managed evidence routing behind `GuardianV3`. Additional opt-ins add asynchronous elastic context budgeting and enclosing-call context for nested approvals. These remain gated review-system capabilities.


### Per-Environment Context and Model Instructions

The off-by-default `per_environment_context` flag prepares separate filesystem and permission descriptions for each selected environment. `utc_environment_date` switches model-visible environment dates to UTC, while `catalog_apps_instructions` lets model catalogs supply Apps usage instructions.


### Image, Audio, and Resume Preparation

Off-by-default flags add prompt-image sanitization with `safe_image_decoder`, file-backed tool audio with `file_backed_tool_audio`, and cold-resume history warming with `restored_history_prewarm`. These prepare safer media handling and faster restored sessions but are not enabled in normal operation.

## Other Changes

- Removed the experimental `currentTime/read` server request and numeric `Project.position` response field.
- Removed `codex stdio-to-uds` and the standalone `codex-stdio-to-uds` helper.
- Changed `codex tcp-tunnel` to an SSH stdio transport, removing the previous listener and stdin credential-update interface.
- Changed experimental `thread/readState/changed` delivery to broadcast durable receipt changes to initialized experimental clients, including unopened threads.
- Added `thread/list.includedThreadIds` for up to 100 IDs, applied before pagination using indexed metadata.
- Added `environmentId` to MCP operations and events, plus `/mcp login <name> --environment <id>` for selecting a registration scope.
- Added `account/updated.reason = "workspaceRoutingReady"` to signal completed routing discovery.
- Added `bioPolicy` errors to app-server v2.
- Added device-code sign-in for config servers through the existing device-code login flow.
- Added configurable Code Mode stream heartbeats through `code_mode.heartbeat_interval_s`; zero disables them.
- Added `features.multi_agent_v2.interrupt_at_item_boundary` so subagents can finish their current output item while tools cancel immediately.
- Added `features.rollout_budget.limit_budget` and `reminder_at_context_start` for budget-unit limits and reminder control.
- Added rollout trace capture limits through `rollout_trace.max_payload_bytes` and `max_bytes`, defaulting to 64 MiB per payload and 256 MiB per bundle.
- Added opt-in upstream proxy attribution through `CODEX_TOOL_CALL_ATTRIBUTION_PROXY`.
- Improved Cloud conversations with renaming, automatic titles, conversation-scoped speed selection, and saved environment selection for new conversations.
- Improved archived-thread handling with read-only views and TUI unarchiving.
- Improved transcript tables with cell-aware mouse and keyboard selection, and Mermaid flowcharts with flat subgraphs.
- Improved agent search to match thread IDs and Git branches.
- Improved SSH tunnels with HTTP/2 fallback and support for system HTTPS proxies.
- Improved managed CA compatibility for Deno and Google Cloud SDK.
- Improved plugin and skill refresh behavior while preserving active plugin runtimes and picker ranking.
- Fixed drafts, queued follow-ups, and interrupted input staying with their original threads when switching or resuming sessions.
- Fixed permission profiles being lost when changing working directories.
- Fixed late completion events cancelling approvals for newer turns.
- Fixed aggregate turn diffs losing earlier edits when steering an active turn.
- Fixed scrolling inserting stray characters, composer caret jumps, and redraws using stale terminal dimensions.
- Fixed external-editor return handling and restoration of the terminal’s original alternate-scroll mode.
- Fixed WSL handling of pasted Windows paths and single-line ASCII clipboard copies.
- Fixed enterprise MCP sign-in when an identity provider issues ID tokens without refresh tokens.
- Fixed Windows sandbox runtime registration recovery and strengthened sandbox service access controls.
- Fixed Linux sandbox filtering for x32 syscalls and `request_key`, and Bubblewrap 0.12 proc-mount fallback detection.
- Changed the source-build toolchain to Rust 1.99.1.
- Updated XML dependencies and removed obsolete security advisory exceptions.

## Notes

App-server clients should remove `currentTime/read` handling and stop depending on `Project.position`. Use returned project ordering and `project/move` with `beforeProjectId` instead of numeric positions.

For thread inclusion filters, repeat the same IDs on every page. Exclusions win; an empty inclusion list matches nothing. Older servers ignore `includedThreadIds`, so establish server support before interpreting missing results as deleted threads.

Replace app-server uses of the removed socket relay with:

```bash
codex app-server proxy --sock /path/to/socket
```

SSH integrations using the old tunnel listener or stdin credential protocol must migrate to the `codex tcp-tunnel --environment-id ENV` stdio interface.

Rollout trace consumers should read reduced `state.json`; payloads now use compressed shards and `recording_status` replaces `recording_complete`. Reduce bundles with the exact executable that recorded them.

For rollout budgets, set either `limit_tokens` or `limit_budget`, not both. For managed network requirements, keep a consistent legacy or nested policy surface across sources; duplicate surfaces within one layer must describe the same policy.


Generated by `harness-investigations@582c713-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: raw diff, release notes
