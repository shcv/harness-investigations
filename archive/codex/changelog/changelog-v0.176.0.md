# Changelog for version 0.176.0

## Summary

Approval requests now go directly to you by default, and the Agents overview can search, open, and restore archived chats. The terminal UI supports pasting multiple images and viewing them in the transcript pager, while compatible terminals can reopen saved conversations when restoring a pane. Beyond the published highlights, this release adds experimental app-server APIs for saved turn metadata and enforces managed local-session and permission-profile restrictions that can affect existing clients.

## New Features


### Manual approval review by default

When Codex needs approval, it now sends the request to you by default. To keep automatic review in an existing setup, set this at the top level of `config.toml`:

```toml
approvals_reviewer = "auto_review"
```


### Multiple images and transcript previews

Copy several image files and paste them into the composer together. Codex keeps the filenames on the attachments and displays transcript images in the pager on terminals that support image rendering.


### Restore a conversation with a terminal pane

Compatible terminals can reopen an eligible saved local Codex conversation when they restore its pane. Start Codex directly in an OSC 7577-capable terminal and use the default Codex home. The terminal handles restoration from its saved pane state.


### Richer `codex exec --json` events

JSONL output now includes an optional `phase` on `agent_message` items when the model reports one. Subagent creation emits an `item.started` and `item.completed` pair for a `collab_tool_call` item with `tool: "spawn_agent"` and the new thread ID in `receiver_thread_ids`.

```bash
codex exec --json "Summarize the changes in this working tree"
```


### Correlate app-server turns with client IDs

Set `clientTurnId` on `turn/start` to correlate your request with the resulting turn. Codex now carries that value through lifecycle notifications and saved history. Continue using the Codex-generated turn `id` for subsequent RPCs. Treat `clientTurnId` as nullable, and accept its omission when connecting to older servers.


### Managed inference provider allowlist

Administrators can restrict which inference providers users may select with `allowed_model_providers` in `requirements.toml`. The first entry is the default when no provider is selected, and each custom provider requires a managed definition.

```toml
allowed_model_providers = ["company", "openai"]

[model_providers.company]
name = "Company"
base_url = "https://company.example/v1"
```

An exact `model_provider` requirement can pin one allowed provider. In a standalone policy, an empty list blocks inference. With a managed gateway, the enrolled gateway is always included and remains the default unless policy selects another approved route.


### Host-managed MCP authentication

Hosts that supply their own MCP authentication can disable local OAuth credential storage. Codex skips local credential lookup and OAuth login, and uses the credentials supplied for the server. Existing stored credentials are preserved.

```toml
mcp_oauth_credentials_store = "disabled"
```


### Search and restore archived chats [Experimental]

Open `/experimental`, enable **Local and Cloud tasks**, and restart the local macOS or Linux TUI. In `/agents`, search by chat title to find active and archived conversations. Open an archived result to browse its history read-only, then press `R` to restore it. Search results can be sorted by title relevance, creation time, or last update.

```toml
[features]
tui_multi_backend = true
```


### Approve live changes to reasoning and subagent limits [Experimental]

In an interactive Code Mode session, ask Codex to adjust its reasoning effort or the number of subagents it can run concurrently. Review and edit the proposed values before applying them for the current session or saving them as defaults.

```toml
[features]
config_tools = true
step_model_switching = true
```

Reasoning changes require step model switching and a model that supports the requested effort. Concurrency changes require the V2 subagent runtime. The limit shown in the approval prompt counts subagents and excludes the lead agent.


### Read saved turn metadata [Experimental]

Set `capabilities.experimentalApi` to `true` during app-server initialization. Request `thread/turns/list` with `itemsView: "summary"` to receive saved facts such as web search queries and links alongside completed turns in local paginated history. Use `thread/metadata/list` with `threadId` and an optional `turnId` to page through those records.

A null `metadata` value or an entry in `unavailableTurnIds` means the client should fetch the original items. An empty metadata page with no continuation means extraction found zero records. Existing history is not backfilled.


### Create a uniquely named directory [Experimental]

With `capabilities.experimentalApi` enabled, call `fs/createUniqueDirectory` with a preferred absolute `path` and, optionally, `subdirectories`. The server claims the directory atomically, adds a suffix on collision, and returns the actual path.

```json
{"jsonrpc":"2.0","id":1,"method":"fs/createUniqueDirectory","params":{"path":"/srv/runs/report","subdirectories":["data","logs"]}}
```

Check `subdirectoriesCreated` before using the children. If a child fails to create, the claimed directory and any successful children remain.


### Attach an execution environment during a turn [Experimental]

A trusted stdio app-server host can enable `capabilities.experimentalApi` and call `thread/environment/attach` with `threadId`, the active `turnId`, a registered `environmentId`, and `cwd`. The prepared environment is available from the next model step and is added to the thread’s defaults for later turns.


### Select a web search backend per thread [Experimental]

With `capabilities.experimentalApi` enabled, pass `useSearchMcp` on `thread/start`, `thread/resume`, or `thread/fork`. Use `true` to request Search MCP or `false` to select native search. Omitting the field keeps existing routing. Native search also covers cases where Apps is unavailable or managed settings require standalone search.


### Localized voice previews [Experimental]

With `capabilities.experimentalApi` enabled, pass `spokenLanguage` to `account/voiceSettings/read` to request localized previews. Available voices can now include a description, an accent, and a `previewUrl`.

## In Development


### Dot conversations in the terminal

The terminal UI now has a `/dot` command and Dot entries in the Agents overview, with live messages, replies, reactions, and image handling. The `tui_dots` feature is off by default and requires a local Codex session and a ChatGPT account with a Dot.

## Other Changes

- Changed managed `allow_local = false` to block local session initialization, including sessions that use a remote executor.
- Changed app-server legacy sandbox overrides to enforce managed permission-profile allowlists and writable-root restrictions.
- Changed `codex exec review` to reject `--output-schema`.
- Changed config-server and gateway OAuth discovery to request advertised scopes by default when `scopes` is omitted, and to prefer device-code sign-in for config servers in headless terminals.
- Changed synchronous automatic reviews to use elastic context budgeting by default. Set `features.guardianv2.sync_elastic_budgeting = false` for fixed budgeting.
- Changed tool discovery to load goal tools and subagent model choices on demand where supported, and shortened model-facing skill listings by default.
- Removed plugin and connector installation tools from noninteractive `codex exec` sessions.
- Added `tui.keymap.chat.scroll_up` and `tui.keymap.chat.scroll_down` for single-row scrolling in fullscreen chat.
- Added `httpUrl` to `mcpServerStatus/list` for the full configured HTTP endpoint, alongside `httpOrigin`.
- Added support for Enterprise consumption plans and Windows shell selection through `CODEX_POWERSHELL_PATH`.
- Improved the sidebar to preview local files opened by Codex automatically, with manual opening available for files that exceed the preview limit.
- Improved startup by loading configured plugins concurrently and skipping redundant skill discovery. Skill lists also refresh when the effective plugins change.
- Improved terminal rendering by coalescing redraws and doing less syntax highlighting for large patch previews.
- Improved `codex exec` to report missing OpenAI credentials earlier on the built-in provider’s default endpoint and handle output backpressure on Unix.
- Improved the TypeScript SDK guide with build and watch workflows and instructions for running samples on Node.js 24.
- Fixed streaming replies, plans, queued input, and prompt responses staying with their originating conversation when switching threads.
- Fixed Cloud sessions losing completed replies and queued input during reconnects.
- Fixed legacy MCP servers failing to connect when they reject discovery over HTTP or stdio.
- Fixed plugin MCP enablement overrides and disabled Apps defaults for apps supplied only by plugins.
- Fixed Windows plugin installs failing on deeply nested Git paths.
- Fixed `codex exec review` hanging when Git cannot resolve the review target, and fixed duplicate web-search IDs in `codex exec --json`.
- Fixed TypeScript SDK declarations requiring consumers to install the MCP SDK separately.
- Fixed app-server notification opt-outs being ignored during initialization and large integers losing precision in MCP input forms.
- Fixed `UserPromptSubmit` hook messages being dropped when the hook allows the prompt, and MCP tool approvals being forgotten when automatic review falls back to the user.

## Notes

- For unattended workflows that previously relied on automatic review, set `approvals_reviewer = "auto_review"` explicitly.
- If managed `allow_local = false` blocks `thread/start` or a resume of an unloaded thread, use a permitted backend for new work. Clients can still display saved history with `thread/read` and `includeTurns: true`.
- When managed permission allowlists are active, migrate legacy app-server sandbox overrides to an allowed named permission profile. For managed inference allowlists, put custom provider definitions and endpoint overrides in `requirements.toml`.
- Replace `codex exec review --output-schema …` with `codex exec --output-schema …` and supply the review instructions as the prompt.
- Set `scopes = []` in `[config_server.oauth]` or `[gateway.auth]` to preserve a no-scopes request when the server advertises scopes.
- Regenerate strict app-server bindings for the nullable `clientTurnId` field. Rust clients using `ThreadTurnsListResponse.data` now receive `ThreadTurnsListTurn` entries and can access the underlying `Turn` through `.turn`. JSON clients continue to read the turn fields at the top level of each entry.


Generated by `harness-investigations@2f0bf2b-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: raw diff, release notes
