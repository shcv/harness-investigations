# Changelog for version 0.174.0

## Summary

Codex can now start and resume Cloud chats directly from the terminal, with a unified task overview, sidebar review tools, and an interactive status report. Beyond the published highlights, this release adds structured dynamic-tool replies, richer custom status lines, and new MCP configuration options. Voice selection moves from local configuration to ChatGPT account preferences, while managed network composition and plugin filtering changes may affect existing setups.

## New Features


### Start Cloud Chats from the CLI

Start an interactive Cloud conversation without leaving the terminal, or reopen an existing one. Select a saved environment explicitly, or use the environment remembered for your project.

```bash
codex --cloud
codex --cloud --env <ENV_ID>
codex resume --cloud
```

- Cloud resume uses the conversation’s saved environment and model; it rejects environment or model overrides.
- Cloud sessions reject local provider, permission, profile, and worktree options that the backend cannot enforce.
- Cloud launch supports interactive sessions, `agents`, and `resume`; Cloud fork is unavailable.


### Review Files and Diffs Beside Your Conversation

Open `/diff` in a sidebar tab to review changes alongside the chat. File citations open with the entire cited line range highlighted, and sidebar previews let you view and copy file paths.

```text
/diff
```

Supported terminals also display local Markdown images directly in replies. Sidebar image previews now handle large JPEGs.


### Choose Reasoning Summary Detail

Under Sessions in `/config`, choose Auto, Concise, Detailed, or None for new chats on the connected server. OpenAI models now default to Auto in the terminal, and concurrent reasoning summaries are enabled by default.

```toml
model_reasoning_summary = "concise"
```

The picker saves a preference for new chats. Configuration and launch overrides can take precedence.


### Guided Vertex AI and Gateway Setup

Terminal sign-in now offers guided setup for Google Cloud Vertex AI and custom gateways by default. Compatible HTTPS gateways can populate the model picker automatically from their `/models` endpoint, without requiring an explicit `model_catalog_url`.

```bash
codex
```

Amazon Bedrock onboarding now selects the Amazon Bedrock Runtime provider.


### Inspect and Copy Live Status

`/status` opens a tabbed report with live usage, rate limits, quota-plan information, and the active conversation’s server-confirmed permissions. Copy a single field or the complete report.

```text
/status
```


### Richer Custom Status Lines

MCP status line providers can now return vertical layouts, directional boxes, flexible spacers, lists, inline code, named icons, and colored badges. Text blocks support whitespace preservation and a wrapped-line limit through `preserveWhitespace` and `maxLines`.

For example, a provider can return this badge element:

```json
{
  "type": "badge",
  "props": {"color": "success"},
  "children": ["Ready"]
}
```

The bundled MCP status line guide documents field layout, badges, and plain-text fallbacks for older clients.


### Structured Dynamic-Tool Replies

App-server clients serving `item/tool/call` can return JSON directly for Code Mode to consume, instead of encoding every result as text. Calls advertise support with `supportedResultFormat: "structuredContent"`.

A successful reply can contain:

```json
{
  "structuredContent": {"files": ["src/main.rs"], "count": 1},
  "success": true
}
```

A failed reply can contain:

```json
{
  "errorMessage": "The requested resource was unavailable",
  "success": false
}
```

Each reply must contain exactly one of `contentItems`, `structuredContent`, or `errorMessage`. Existing `contentItems` replies remain supported.


### Pass Selected Environment Variables to MCP Header Helpers

Local MCP HTTP header helpers can receive explicitly selected host environment variables, allowing credential helpers to use host-side settings.

```toml
[mcp_servers.company]
url = "https://mcp.example.com/mcp"
http_headers_helper = "/absolute/path/to/header-helper"
http_headers_helper_env_vars = ["COMPANY_AUTH_PROFILE"]
```

The URL, absolute helper path, and nonempty variable list must appear together in user or administrator configuration. Declaring the list selects direct executable invocation; use an unquoted executable path, ending in `.exe` on Windows. An empty list revokes inherited variable access.


### Configuration-Server Sign-In Before App-Server Startup

Client authors can complete required configuration-server OAuth before launching the full app server.

```bash
codex app-server --startup-oauth
```

On this dedicated line-delimited JSON connection, begin with:

```json
{"id":0,"method":"configRequirements/read"}
```

If the response requests `configServerLogin`, keep the connection open and send:

```json
{
  "id": 1,
  "method": "account/gatewayOAuth/login",
  "params": {"target": {"kind": "configServer"}}
}
```

The helper emits the browser authorization URL through `account/gatewayOAuth/changed`. After login succeeds, read requirements again before continuing startup. This connection requires no initialize handshake; `account/gatewayOAuth/cancel` cancels a pending attempt.


### Dock the Unified Task Overview [Experimental]

The Agent Command Center discovers local and connected Cloud tasks together. With `features.tui_workspace` enabled, wide terminals can dock and resize the task list beside a full-screen conversation.

```toml
[features]
tui_workspace = true
```

The task panel supports mouse-wheel scrolling, creation-time sorting, and clearer loading and task-status feedback.


### Configure Async Messages and Subagent Service Tiers [Experimental]

Async user messaging now has separate controls for the root agent and spawned subagents. You can also allow messaging through Code Mode.

```toml
[features.send_message_to_user_async]
root_agent = true
subagents = true
direct_only = false
```

Subagent access defaults to false. `direct_only` defaults to true; setting it to false follows the session’s tool mode.

Separately, expose a per-child `service_tier` argument on V1 and V2 `spawn_agent`:

```toml
[features.multi_agent_v2]
expose_spawn_agent_service_tier = true
```

The requested tier must be available for the child’s model and provider. A child-specific override does not change the ordinary tier inherited by its descendants.


### Opt Into Indexed Search by Default [Experimental]

Prefer indexed search when no explicit web-search mode is configured and policy permits upgrading the implicit cached default.

```toml
[features]
web_search_indexed_default = true
```

Explicit `web_search` settings retain precedence. Full-access sessions can still promote an implicit preference to live search.


### Review Recorded Actions with Guardian [Experimental]

`thread/guardianReview` now assesses an explicitly supplied `toolCall` against an idle thread’s history without appending or executing the action. Transcript-based reviews can also receive parent messages through `rootEvidence`.

```json
{
  "id": 1,
  "method": "thread/guardianReview",
  "params": {
    "threadId": "<thread-id>",
    "toolCall": {
      "type": "function_call",
      "name": "exec_command",
      "call_id": "pending",
      "arguments": "{\"cmd\":\"git ls-files\"}"
    }
  }
}
```

Guardian V3 recorded reviews require `features.guardianv3.enabled = true` at app-server startup and a fresh, non-ephemeral root thread with paginated history. V3 processes pending injected history before reviewing and rejects `rootEvidence`.

Guardian V3 can also run shadow reviews alongside the existing automatic reviewer:

```toml
[features.guardianv3]
shadow_enabled = true
```

Shadow reviews do not change approval decisions. This setting must come from outside project configuration.

## In Development


### Model-Selected Multi-Agent V3

A V3 tool set is implemented on the existing V2 runtime. Its `send_message` can wake idle workers, and `stop_agent` replaces the V2 interruption interface; workers can also request to stop after their tool calls finish.

Availability depends on a model catalog selecting V3. Enabling the V2 feature alone does not select it, and the public app-server model enum continues to report these models as V2.

## Other Changes

- Changed full-screen transcripts to collapse completed turn details by default; set `tui.collapse_turn_details = false` to retain expanded details.
- Changed voice conversations to use ChatGPT account preferences, replacing `realtime.voice` and the `voice` field in `thread/realtime/start`.
- Changed `codex exec` to honor configured approvals for new chats and saved approval policies and reviewers when resuming or forking.
- Changed `codex exec --remote` so explicit `--model` and `-c model_reasoning_effort=...` overrides persist on the remote thread.
- Changed managed network composition to support legacy and nested domain declarations across layers, with list replacement and per-host update semantics.
- Changed `disabledPluginIds` to filter plugin capabilities, including associated Apps tools subject to shared-connector ownership.
- Changed explicit plugin `enabled = false` settings to take effect even when `plugins._default` is absent.
- Changed shared MCP REPL launch-directory support to be enabled by default.
- Changed child-thread shutdown to skip `SessionEnd` hooks.
- Added digest and signature verification before extracting signed remote plugin archives during installation and updates.
- Added `connectorId` filtering to `mcpServerStatus/list` and optional `durationMs` measurements to `mcpServer/startupStatus/updated`.
- Added per-image metadata to app-server image-generation items.
- Added `additionalContextLimit` for MCP hooks and encrypted context support for synchronous MCP `SessionStart` hooks.
- Added experimental `account/voiceSettings/read` and `account/voiceSettings/write` methods for the connected server’s ChatGPT account.
- Added experimental `savedSideChatIds` to `thread/delete` for deleting verified saved side chats with their parent task.
- Added opt-in Code Mode features `code_mode_all_tools_schema`, `code_mode_mcp_result_dedup`, and `defer_image_generation` for tool signatures, cleaner MCP output, and on-demand image-tool discovery.
- Improved Cloud reconnection to recover missed replies across paginated history, preserve drafts, and delay queued messages until history catches up.
- Improved long-chat restoration by batching history pages and terminal writes to reduce repeated scrollback redraws.
- Improved transcript copying with Markdown block selection and preservation of fenced-code source.
- Improved slash commands with named-setting completion and ranking by recent usage.
- Improved side chats with saved conversations, cycling in scrollback mode, and `/archive` support.
- Improved terminal integration with Orca support, Wayland PRIMARY selection, and clipboard handling in VS Code dev containers.
- Improved MCP HTTP compatibility and recovery when replies encounter expired sessions.
- Improved `codex exec` diagnostics for MCP startup failures and noninteractive approval requests.
- Fixed read-only restrictions being lost across repeated conversation resumes.
- Fixed Linux and Windows filesystem restrictions being bypassed through symlink or junction aliases.
- Fixed interruption during turn startup to preserve accepted prompts and stop resumable commands still being launched.
- Fixed multiline pastes losing line breaks or indentation and accidentally submitting prompts in terminals without bracketed paste markers.
- Fixed Arabic and Hebrew text mixed with code, URLs, or numbers in transcripts and resume previews while preserving original copied text.
- Fixed session-directory restoration after `/cd` and token-usage restoration after compaction on paginated resume.
- Fixed local `/diff` permission handling and untracked-file display.
- Fixed explicit skill mentions selecting the wrong installation.
- Fixed headless Linux authentication triggering keyring unlock prompts and Windows bitmap-image pasting.
- Fixed app-server daemon startup with BusyBox `ps` and package repair through `codex app-server daemon update --from-cli`.
- Updated bundled ripgrep to 16.0.0.
- Updated the CLI README with an inline code diff and a side-by-side benchmark-results preview.

## Notes

- Voice migration: remove reliance on `realtime.voice`; the legacy key remains readable but no longer selects the voice. Use the terminal voice settings picker or the experimental account voice-settings methods. Clients should stop sending `voice` in `thread/realtime/start`.
- Approval migration: automation that previously relied on `codex exec` ignoring approval settings may now encounter rejected requests. It warns when a human reviewer is configured and immediately declines requests requiring interactive approval; use the TUI to review those requests.
- Dynamic-tool compatibility: keep returning `contentItems` to older servers. Use structured replies when the call advertises support, and update generated clients for the expanded result union.
- Guardian compatibility: `thread/guardianReview` now requires `toolCall`; it no longer implicitly reviews the final injected command. When supplying parent evidence, check both `usedRootEvidence: true` and the expected `callId`.
- Managed network migration: `allowed_domains` and `denied_domains` each replace the preceding list of the same kind; a host in both surviving lists is denied. Use `domains` maps for per-host updates. An empty allowlist clears lower managed grants, while an empty map makes no updates. Mirrored declarations must use matching operations, and Unix socket rules still require one table spelling across sources.
- MCP hook limits: `additionalContextLimit` defaults to approximately 2,500 tokens. For MCP hooks, `0` or values above 10,000 produce a warning and use 10,000; command hooks retain support for disabling spilling or using higher limits.
- Status line compatibility: return a plain string for older clients that lack the new layout elements or properties; positional-array element and property representations are rejected.


Generated by `harness-investigations@582c713-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: raw diff, release notes
