# Changelog for version 0.168.0

## Summary

Codex adds model-provider browsing and default selection, uploaded recordings for audio-capable models, and opt-in side-by-side conversations and animated GIF generation. Existing chats now keep their saved provider when defaults change, while local history discovery filters newly created chats by ChatGPT account. Beyond the published highlights, this release adds provider configuration APIs, search-provider preferences, and experimental deferred command-output reads; it also deprecates `features.multi_agent`.

## New Features


### Browse and Configure Model Providers

Open Sessions → Model providers to browse configured providers, inspect their settings, and choose the default for new chats. Existing and resumed chats continue using their saved provider.

App-server clients can use `modelProvider/list` to discover providers and `modelProvider/config/write` to create custom gateways or update gateway, Bedrock, and GCP settings.

```json
{
  "id": 1,
  "method": "modelProvider/list",
  "params": {}
}
```

For example, create a custom gateway:

```json
{
  "id": 2,
  "method": "modelProvider/config/write",
  "params": {
    "settings": {
      "type": "customGateway",
      "name": "Team gateway",
      "baseUrl": "https://gateway.example.com/v1",
      "envKey": "TEAM_GATEWAY_TOKEN"
    }
  }
}
```

- Discovery reports `defaultProviderId`, `canChangeDefault`, and each provider’s `canEdit` capability without exposing credential values.
- Omitted patch fields preserve existing settings; `null` removes a nullable user-level override.
- Saving provider settings does not select the default, authenticate, or contact the provider.
- The app-server reference documents discovery, gateway creation, and provider-specific updates.


### Attach Audio Recordings

Uploaded recordings can now be submitted to models that advertise audio input support. Recordings remain available across follow-up turns, resume, and compaction, with measured clip duration used to budget retained audio so more short recordings can fit.

Codex skips recordings conclusively rejected by the backend on later turns, preventing a rejected attachment from repeatedly breaking the conversation. Models without audio support report that you must select an audio-capable model or remove the attachment.


### Image Previews and Pets in tmux

Fullscreen Codex can display image previews and pets inside tmux panes on Ghostty and Kitty. Enable passthrough in your tmux configuration:

```tmux
set -g allow-passthrough all
```

Image previews use the pane’s available area.


### OSC 777 Terminal Notifications

Terminals supporting OSC 777 can now receive Codex notifications through that protocol:

```toml
[tui]
notification_method = "osc777"
```

Approval notifications also show longer command previews and distinguish requests for terminal input from network access.


### Choose a Search Provider

Set `tools.client_search_provider` to express a preference when the model catalog does not select a search provider:

```toml
[tools]
client_search_provider = "standalone"
```

Supported values are `"standalone"` and `"search_mcp"`. Model-selected search takes precedence over this preference, subject to managed requirements. Search MCP requires an available search integration; provider selection and fallback preserve applicable search restrictions.


### Side-by-Side Conversations [Experimental]

Keep a side conversation visible beside the main chat instead of switching between full-screen views. Enable workspace mode, then use `/side` to start a side conversation:

```toml
[features]
tui_workspace = true

[tui]
sidebar_width_percent = 35
```

The sidebar defaults to one third of the terminal width. Drag the divider to resize panes, or use the workspace shortcuts:

- `leader h` / `leader l`: focus the main or side conversation.
- `leader c`: focus the main composer.
- `leader -`: hide the focused side pane while retaining its conversation.
- `leader z`: zoom the focused pane.
- `leader =`: equalize pane widths.
- `leader r`: enter pane-resizing controls.

Workspace panes require the owned fullscreen interface. Explicit custom keybindings take precedence over implicit leader shortcuts.


### Generate Animated GIFs [Experimental]

Enable animated output, then ask Codex to create or edit a simple looping GIF:

```toml
[features]
image_generation_animation = true
```

You can request 2–16 frames and a frame duration of 20–2000 milliseconds. Defaults are nine frames at 200 milliseconds each.

Editing an existing GIF uses inspected frames assembled into a spritesheet as the reference image. Availability also depends on access to the image-generation tool and a supported provider.


### Fetch Command Output on Demand [Experimental]

App-server clients can request lighter history pages by deferring successful command output in `thread/items/list`:

```json
{
  "id": 3,
  "method": "thread/items/list",
  "params": {
    "threadId": "thread-id",
    "turnId": "turn-id",
    "deferOutput": {
      "commandExecution": true
    }
  }
}
```

This requires experimental API access and a `turnId`. Eligible completed commands return `outputDeferred: true` with `aggregatedOutput: null`; retrieve the complete item through `thread/items/read`.

Only successful commands with recorded completion times and nonempty output are deferred. Omitting the option preserves full output.


### Shared Agent Boards Through MCP [Experimental]

Agent discussion boards can now be exposed through ordinary HTTP MCP discovery. For temporary boards launched automatically for a V2 agent tree:

```toml
[features]
multi_agent_v2 = true
agent_message_board_mcp = true
```

No plugin or endpoint configuration is needed for this mode. The MCP flag takes precedence over native `agent_message_board` exposure.

A standalone `codex-message-board-mcp` HTTP server and a connection-only plugin are also provided for custom deployments. The server uses `CODEX_MESSAGE_BOARD_TOKEN`; installing the plugin does not start the server process.

## In Development


### Native Cloud Conversations

The native Cloud client gains paginated thread and history discovery, decoded transcript and item lifecycle events, text submission, turn interruption, activation, and managed-thread prewarming. A new app-server client adapter maps supported conversation operations onto this backend.

This remains partial integration: public native ingress availability is unproven, approval replies and automatic reconnect are unfinished, and history/live reconciliation still requires a coordinated resynchronization layer. It is not yet a general promise of seamless Cloud conversation support.


### Guardian V3 Evidence Management

Guardian V3 gains original-history evidence snapshots, incremental capture with explicit acknowledgements, and housekeeping operations. Permanent thread deletion can also remove its evidence boards.

The storage and housekeeping pieces are implemented, but live worker and review integration remain unfinished. These changes do not establish an enabled, end-to-end V3 approval flow.

## Other Changes

- Changed local TUI history and resume discovery to filter newly created threads by the signed-in ChatGPT account; older unattributed history remains visible.
- Changed `features.multi_agent` to deprecated status and added a warning directing users to `agents.enabled` for disabling subagent tools.
- Changed unified image budgeting and client tool-output retention to enabled by default.
- Changed repository skill discovery and reads to honor current filesystem permissions.
- Changed granular `sandbox_approval = false` behavior to allow dangerous-command review within existing permissions without granting escalation or reusable allow rules.
- Removed the `incremental_tools_legacy` and `incremental_tools_legacy_gcp` feature flags.
- Added `currentAccountOnly` filtering to app-server `thread/list` and `thread/search`.
- Added optional `_meta` forwarding to `mcpServer/resource/read`, with reserved routing keys rejected.
- Added nullable `contentTokenCount` to `item/completed` notifications for completed assistant messages.
- Added API workload-identity authentication alongside the existing ChatGPT workload-identity flow.
- Added `--registration-bearer-stdin`, `--chatgpt-token-stdin`, and `--chatgpt-account-id` to the experimental remote exec-server service.
- Added opt-in Guardian denial reconsideration through `features.guardian_denial_reconsideration`, retaining the denial if reconsideration times out.
- Added opt-in synchronous Guardian elastic context budgeting through `features.guardianv2.sync_elastic_budgeting` and `sync_elastic_sections`.
- Added `features.async_compaction_root_only` to restrict background compaction to root sessions.
- Added host cycling through `leader b` and saved project/account host preferences when multiple conversation backends are available.
- Improved Bedrock onboarding through the local daemon and clarified that detected credentials come from the server environment.
- Improved project-instruction loading warnings when `project_doc_max_bytes` truncates or skips instructions.
- Improved `codex doctor` MCP remediation to distinguish configuration errors, missing environment variables, and unreachable servers.
- Improved fuzzy file search to favor filename matches over matching parent directories.
- Improved Guardian direct review support for native patches, permission requests, and recorded MCP calls.
- Changed TUI voice calls to stop when the OS session locks; use `/voice` to restart after unlocking.
- Fixed open and resumed chats rejecting their saved provider merely because the default provider changed.
- Fixed steering messages being lost during final transcript saves or after returning to a long-running chat.
- Fixed assistant replies interrupted by tool calls rendering as separate Markdown messages and restored reasoning summaries during replay.
- Fixed live transcript reflow at the allocated conversation width and background-terminal restoration after thread switches.
- Fixed `/fork` validation consuming the composer draft before reporting an error.
- Fixed thread pagination losing entries with identical timestamps.
- Fixed inherited-history recovery when an alternate rollout copy is available.
- Fixed concurrent SQLite startup migrations and made observed thread metadata writes atomic and retryable.
- Fixed idle local MCP servers on Windows blocking unrelated filesystem I/O.
- Fixed environment-hook decisions waiting behind queued output reads.
- Improved contributor tooling so Bazel CI jobs can run locally without BuildBuddy credentials.

## Notes

Replace legacy subagent opt-outs with:

```toml
[agents]
enabled = false
```

An explicit `features.multi_agent_v2` opt-in remains an exception to this disable setting. Higher-priority project agent opt-ins now take precedence over lower-priority legacy opt-outs.

Remove `incremental_tools_legacy` and `incremental_tools_legacy_gcp` from configuration; those flags no longer exist.

Account-scoped discovery is a history filter, not an access-control boundary. API-key logins see all local history, older threads without creator attribution remain visible across account switches, and direct access by thread ID remains available. The separate `features.cli_resume_account_check` restriction is off by default.

App-server clients should no longer require users to switch the global default provider before resuming a chat. The saved provider must still be configured and permitted by managed policy; explicitly choosing another provider in a resume request does not migrate the chat.

Provider editors should send only edited fields. A returned `baseUrl: null` can indicate redaction, and authentication marked `externallyConfigured` must be preserved.

Rust protocol consumers converting `ThreadItemEntry` into `ThreadItem` must use the fallible conversion and handle deferred output. JSON clients opting into deferral must fetch `thread/items/read` before treating omitted output as complete.


Generated by `harness-investigations@582c713-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: raw diff, release notes
