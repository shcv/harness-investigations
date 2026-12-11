# Changelog for version 0.175.0

## Summary

`codex exec --cloud` brings scripted runs and JSON event streaming to Codex Cloud, `/diff` shows changes across the whole worktree, and custom providers can report monthly spending limits in `/status` and through the app-server. The legacy `codex cloud` and `codex apply` commands are gone, and `-c` and `--config` now accept only a fixed set of legacy keys. Two migration details beyond the published highlights are that managed OAuth discovery requires an explicit client ID and experimental multi-environment turns require explicit tool targets.

## New Features


### Run Codex Cloud tasks from scripts

Use `codex exec --cloud` with a saved ChatGPT login to start a Cloud thread or continue one by UUID. Add `--json` to stream newline-delimited events to stdout. For new threads, `--env` selects a saved Cloud environment. Resumed threads use their saved environment and model.

```bash
codex exec --cloud --env "$ENV_ID" --json "Review the latest changes"
codex exec --cloud --json resume "$THREAD_ID" "Summarize the remaining work"
```


### Review the whole worktree with `/diff`

Run `/diff` from any directory inside a Git worktree to see staged, unstaged, and untracked changes throughout the worktree. This makes it possible to review a complete change before committing, even if you started Codex in a subdirectory.


### See custom-provider spending limits

Point `usage_url` at your provider’s trusted current-user spending endpoint to show monthly usage in `/status`. Codex uses the provider’s credentials for the request.

```toml
[model_providers.gateway]
usage_url = "https://gateway.example/v1/usage/me"
```

App-server clients can call `account/rateLimits/read` with `{"threadId":"<loaded-thread-id>"}` to select that thread’s provider. Read monthly spend from `rateLimits.individualLimit`. Amounts arrive as decimal strings with `unit: "usd"`. Use `rateLimits.spendControlReached` to determine whether the cap has been reached, and show the amount spent without a percentage bar when `limit` is `"unlimited"`. Older servers that omit `unit` use credits.


### Declare hooks in Agent Plugins

Agent Plugin authors can add `extensions["com.openai"].hooks` to the root `plugin.json`. Declare hooks inline or point to regular files inside the plugin bundle. Hooks follow the existing approval flow and share the plugin’s isolated data directory with its MCP servers.

```json
{
  "extensions": {
    "com.openai": {
      "hooks": "./hooks/check.json"
    }
  }
}
```


### Limit conversation width on wide terminals

Set `tui.max_conversation_width` to cap the conversation and prompt box at a chosen number of terminal columns. The minimum is 20 columns. Raw inline scrollback continues to wrap at the terminal width.

```toml
[tui]
max_conversation_width = 100
```


### Customize Unicode shortcuts

Use Unicode characters in `tui.keymap` bindings, including modified keys such as `shift-ф`. The shortcut guide’s keyboard view lets you browse modifier combinations and see the action assigned to each key. Use `/keymap customize` to edit bindings.

```toml
[tui.keymap.list]
move_down = "shift-ф"
```


### Use WebSocket transport for OAuth SSH tunnels

`codex tcp-tunnel` now falls back to WebSocket when the gateway connection blocks HTTP `CONNECT` in recognized ways. Use `--transport websocket` to select it explicitly or `--transport connect` to require CONNECT. An explicit HTTP proxy still needs to permit the tunnel to the gateway.

```bash
codex tcp-tunnel --environment-id "$ENV_ID" --transport websocket
```


### Stream assistant text from `thread/sample` [Experimental]

Initialize the app-server connection with `capabilities.experimentalApi: true`, then set `stream: true` on `thread/sample`.

```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "method": "thread/sample",
  "params": {
    "threadId": "<thread-id>",
    "expectedTurnId": "<turn-id>",
    "prompt": "Summarize this conversation",
    "stream": true
  }
}
```

`thread/sample/textDelta` notifications carry the original `requestId` and provisional assistant text. Use the final response for the complete sample and token usage. Discard the deltas if the request fails or returns `text: null`.

## In Development


### Managed control over local sessions

Administrators can set `allow_local` in `requirements.toml`, and clients can read the effective value from `configRequirements/read` as `requirements.allowLocal`. Missing values default to `true`. Enforcement of `false` by the app-server is still pending.


### Per-turn web search metadata

The app-server has cache and extraction code for recovering search queries, viewed URLs, and result links from recorded turns. A client-facing request is still pending.


### Cloud voice and account catalogs

The Cloud client has a WebSocket path for voice signaling, and account catalog code can retrieve account skills and Cloud-compatible plugin installations. These pieces are groundwork for client entry points.


### Conversation-scoped MCP approvals

Hosts can supply an approval store so eligible MCP tool approvals persist when a conversation is resumed. Grants are bound to the conversation and do not follow forks. Availability depends on the host supplying the store.


### Vim editing in list filters

The TUI list component can use Vim bindings to edit a filter when the picker opts in. The change adds the editing support for pickers to adopt.

## Other Changes

- Removed `codex cloud` and `codex apply`, including the `cloud-tasks` and `a` aliases.
- Deprecated `-c` and `--config` and restricted explicit CLI overrides to a fixed set of legacy keys.
- Changed managed OAuth discovery to require an explicit client ID and reuse discovered OAuth settings for gateway inference.
- Changed experimental multi-environment turns to require an explicit `environment_id` on tools that need one target when multiple environments are selected.
- Changed MCP HTTP header helpers to require a local runtime. Plain HTTP MCP connections can still run without one.
- Changed approval reviewer selection to follow the destination thread’s settings, and scoped interactive `--approve-for-me` to the initial conversation.
- Added `--listen stdio-mux` to the exec server for clients that multiplex sessions over one standard I/O connection.
- Added `[features].pets` and `[features].pets_creation`, both enabled by default, for clients that offer pets and custom pet creation.
- Improved Cloud task navigation with inline opening progress, concurrent initial history loading, and reconnect recovery scoped to the affected backend.
- Improved `/model --speed` to suggest and validate speeds for the selected model.
- Improved custom status lines to refresh when their inputs change and retry transient read failures.
- Improved Amazon Bedrock support by inheriting bundled model tool capabilities and using Responses Lite for Bedrock Runtime profiles.
- Improved workload identity diagnostics in `codex doctor` and `codex login status`, including clearer TLS errors during sign-in.
- Improved MCP startup by overlapping remote configuration reads with capability discovery.
- Improved managed OpenTelemetry export support for OTLP HTTP destinations allowed by policy.
- Fixed image preview loading and WSL clipboard image paste so they no longer block TUI interaction.
- Fixed Ctrl+C and Ctrl+D on non-ASCII keyboard layouts in supported terminals, and enabled bracketed paste in the Windows TUI.
- Fixed missing `--add-dir` roots at local conversation startup and preserved workspace changes made by other clients.
- Fixed local `codex exec` on Unix so it can be interrupted when an output pipe is blocked.
- Fixed terminal colors failing to refresh after a theme change, focus regain, or return from an external editor.
- Fixed `--search` and supported `--oss` launches with the shared background server.
- Fixed patch hooks being skipped when a shell command was intercepted and routed through `apply_patch`.
- Fixed managed sign-in replacing saved credentials before validating the config server’s policy.
- Fixed background compaction ignoring the thread’s configured auto-compaction settings.
- Fixed OAuth gateway requests dropping primary authentication in supported dual-auth configurations.

## Notes

- Migrate scripted Cloud starts and continuations to `codex exec --cloud`. For scripts that used `codex apply`, obtain the patch separately and apply it with `git apply`.
- Move unsupported `-c` overrides to `config.toml`. Use dedicated flags where available, such as `--model` for model selection and `--enable` or `--disable` for feature toggles.
- For managed OAuth discovery, set `gateway.auth.client_id` or `config_server.oauth.client_id` in `requirements.toml`.
- App-server clients that send experimental environment selections should treat a sole environment as the default. When several are selected, identify the intended environment explicitly for each tool that requires one.
- When a thread-scoped `account/rateLimits/read` returns `error.data.reason: "usageUnavailable"`, omit the usage display for that thread. Retrying without `threadId` can return limits for a different account.


Generated by `harness-investigations@2f0bf2b-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: raw diff, release notes
