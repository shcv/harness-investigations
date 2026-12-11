# Changelog for version 0.172.0

## Summary

Codex adds navigation through conversation links, slash-command argument completion, per-tool approval reviewers, and lazy startup for eligible MCP servers. Compatibility changes include stricter recovery of saved permission profiles, a reserved credentials table in managed requirements, and mandatory gRPC transport for Code Mode hosts. Beyond the published highlights, the source changes add more flexible thread sampling, batched filesystem metadata requests, and experimental controls for Guardian and realtime history.

## New Features


### Open Conversation Links in the Terminal

Follow conversation links in search results and transcripts to open saved conversations directly inside Codex. Links to nested agents resolve their owning session and select the requested agent transcript.

Links use `codex://threads/<thread-id>` and refer to conversations on the current app server. Conversations without saved transcripts cannot be opened this way.


### Complete Slash-Command Arguments

Press `Tab` to complete the first argument of supported slash commands. For example, typing `/mcp lo` and pressing `Tab` produces `/mcp login`.

Use `Up` and `Down` to select a suggestion, `Tab` to accept it, and `Esc` to dismiss the suggestions. Completion covers available commands including `/mcp`, `/usage`, `/voice`, `/goal`, `/ide`, `/raw`, `/keymap`, and `/pets`.


### Choose Approval Reviewers for Individual App Tools

Set `approvals_reviewer` for a specific connected app tool, allowing you to route selected tools to your own approval prompts while using automatic review elsewhere.

```toml
[apps.calendar]
approvals_reviewer = "auto_review"

[apps.calendar.tools.calendar_create_event]
approvals_reviewer = "user"
```

Replace the app and tool identifiers with those exposed by your connected app.

- Supported reviewers are `"user"` and `"auto_review"`.
- Tool settings override connected-account and app-level reviewer preferences.
- Tool matching uses the raw tool name first, with its title as a fallback.
- Managed requirements can still require automatic review.


### Start Eligible MCP Servers Only When Needed

Optional stdio MCP servers with cached tool lists now start on their first tool call by default, reducing startup work for servers you might not use.

Required servers and servers without usable cached tool lists still start normally. To restore eager startup:

```toml
[features]
mcp_lazy_stdio_startup = false
```


### Jump Between Task Groups

In the agent command center, press `Shift+Down` or `Shift+Up` to select the first task in the next or previous group.

The bindings are configurable through `next_group` and `previous_group`:

```toml
[tui.keymap.agents]
next_group = "shift-down"
previous_group = "shift-up"
```


### Batch Filesystem Metadata Requests

Exec-server clients can use `fs/getMetadataBatch` to inspect multiple paths in one request. Results retain input order and contain metadata or an error for each path.

```json
{
  "id": 1,
  "method": "fs/getMetadataBatch",
  "params": {
    "paths": ["file:///workspace/README.md", "file:///workspace/src"],
    "followSymlinks": true
  }
}
```

Check the executor’s `fsMetadataBatch` capability before using the method. Batches allow up to 1,024 paths and 1 MiB of combined path text.


### Select Amazon Bedrock Runtime During Setup [Experimental]

App-server clients can select Amazon Bedrock Runtime when configuring AWS authentication, rather than configuring the provider separately afterward.

```json
{
  "id": 2,
  "method": "account/bedrock/setup",
  "params": {
    "type": "profile",
    "profile": "engineering",
    "region": "us-west-2",
    "providerId": "amazon-bedrock-runtime"
  }
}
```

Use an app-server connection with `experimentalApi` enabled. The optional `providerId` is supported by profile and environment setup, and by the Amazon Bedrock API-key and access-key variants of `account/login/start`.

Omitting `providerId`, or passing `null`, continues to select Amazon Bedrock Mantle (`amazon-bedrock`). Setup rejects a selected provider with `aws.credential_export` configured until that exporter configuration is removed.


### More Flexible Thread Sampling [Experimental]

`thread/sample` accepts a `model` override for an individual sample without changing the source thread’s model. It also removes the previous 4,000-byte prompt limit.

```json
{
  "id": 3,
  "method": "thread/sample",
  "params": {
    "threadId": "<thread-id>",
    "expectedTurnId": "<turn-id>",
    "prompt": "Suggest the next response.",
    "model": "<model-id>"
  }
}
```

Use the experimental app-server API. Omit `model`, or pass `null`, to inherit the source thread’s model. Prompts must remain nonblank; the existing 30-second timeout and 64 KiB output limit remain.


### Control Daybreak Propagation Enrollment [Experimental]

Clients preparing a thread for later use can opt a new root thread out of Daybreak propagation:

```json
{
  "id": 4,
  "method": "thread/start",
  "params": {
    "daybreakProgramPropagationEnrolled": false
  }
}
```

This requires `experimentalApi`. Managed requirements take precedence; omitted, `null`, or `true` uses the configured enrollment rule.

The new `thread.daybreakProgramPropagationEnrolled` field reports actual enrollment for a live thread. Stored metadata alone returns `null`; reopening from storage starts without propagation enrollment.


### Customize Guardian V3 Evidence Handling [Experimental]

Guardian V3 gains optional in-memory message boards and configurable guidance for organizing and retrieving review evidence.

```toml
[features.guardianv3]
enabled = true
message_board_in_memory = true
max_instruction_tokens = 1000

[features.guardianv3.housekeeper]
routing_instructions = "Group related deployment evidence."
batch_timeout_ms = 90000

[features.guardianv3.reviewer]
retrieval_instructions = "Search relevant channels before reviewing."
```

These controls extend an opt-in reviewer still marked under development. In-memory boards last until the runtime closes. Custom routing instructions, retrieval instructions, and their token cap are ignored in project configuration; specifying these settings alone does not enable Guardian V3.


### Local Realtime Frame History [Experimental]

Local threads using paginated storage can opt into canonical realtime frame history, supporting more durable voice handoffs and saved speech input.

```toml
[features]
realtime_frames_local = true
```

This is off by default and still marked under development. It requires paginated local thread storage.

## In Development


### Connector Result Passthrough

The disabled-by-default `features.connector_tool_result_passthrough` path can attach eligible connected-app results directly to ChatGPT Responses requests, including WebSocket requests and nested Code Mode calls.

The implementation includes authorization, provider, and size checks. It remains marked under development and does not apply to arbitrary MCP servers or providers.


### Tool-Specific Code Mode Helpers

Code Mode hosts gain support for trusted JavaScript helpers that load only when a matching tool is available. Matching checks the exact dispatched tool identity.

The host/runtime integration is implemented, but the standard host supplies no helpers and there is no `config.toml` interface for registering them.


### Config-Server OAuth Discovery

Managed config-server loaders gain opt-in OAuth endpoint discovery, with explicit OAuth settings taking precedence. Discovery failures can be retried on later reads.

Normal Codex loading and login paths still disable discovery, so this is currently an integration capability rather than a user-facing configuration option.


### Credential Permission Tables

Configuration reserves credential-policy tables alongside filesystem and network permissions. The new credential table has no supported policy fields yet, so it does not provide credential access controls in this release.

## Other Changes

- Changed saved-profile recovery to require an explicit permission selection when a saved profile is unavailable or disallowed.
- Changed managed `requirements.toml` to reserve `[permissions.credentials]`, preventing its use as a named managed profile.
- Changed Code Mode to use gRPC for all host connections; `features.code_mode_host_grpc` is deprecated and ignored.
- Added `daybreakAvailability` to model-discovery access-program metadata, distinguishing availability, required enrollment, and unsupported models.
- Added private MCP request metadata contributions for extensions, with the registering plugin’s identity available for scoping.
- Added inbound Noise connections for remote exec-server sessions through `--listen ws://IP:PORT`, requiring Noise transport and no forwarding command.
- Added custom status lines to the `/experimental` menu.
- Improved managed Guardian policy refreshes to update across threads independently of MCP reloads.
- Improved attached Guardian approvals to use board evidence, reconsider denials when configured, and honor elastic review budgets.
- Improved fullscreen terminal interaction with hover highlighting for clickable links and controls.
- Improved sidebar file-preview errors with clearer recovery information.
- Improved startup responsiveness by deferring Git worktree status checks until a turn starts.
- Improved Windows sandbox diagnostics to distinguish provisioning timeouts from closed service pipes and provide actionable `codex doctor` guidance.
- Fixed `codex exec resume` to restore saved permissions, working directory, and workspace roots unless explicitly overridden.
- Fixed remote sessions losing working directories, workspace roots, or writable paths when client and server operating systems differ.
- Fixed provider stream errors being delayed until stream closure or timeout, including policy rejections without HTTP status codes.
- Fixed spend-limit errors to identify API-key, project, or organization scope, with corresponding app-server error variants.
- Fixed interrupted parent turns losing queued replies from child agents.
- Fixed long answer choices so `PageUp` and `PageDown` let users read and submit choices taller than the answer area.
- Fixed unfinished Cloud replies updating out of order after history loads; completed replies now update in place.
- Fixed pending realtime speech being lost when a call ends, and persisted handoffs before accepting their turn input.
- Fixed duplicate initial context when injected content races the first turn.
- Fixed managed Linux proxy routes to use bubblewrap even when legacy Landlock is requested.
- Improved provider-error screens to allow opening the agent command center.
- Improved the bundled `openai-docs` skill with GPT-6.2 Astra and Sol migration guidance, endpoint choices, and tool-calling requirements.
- Changed repository Python formatting and SDK type-generation tooling to verify dependency hashes against the lockfile.

## Notes

If resuming a session fails because its saved permission profile no longer exists, restore that profile or explicitly select a valid one. Codex no longer silently substitutes the configured default.

Rename managed profiles called `credentials` in `requirements.toml`, then update `default_permissions`, `allowed_permission_profiles`, `extends`, and saved-session references. Profiles named `credentials` in `config.toml` remain valid. Omit the shared credentials table until supported policy settings exist.

Remove `features.code_mode_host_grpc` from configuration. Setting it to `false` no longer selects the previous transport.

Experimental realtime clients must handle `sessionInputSaved` with `reason: "chunk"` or `"sessionEnd"` in place of `sessionEndInputSaved`.

App-server clients should recognize the new error variants `apiKeySpendLimitExceeded`, `projectSpendLimitExceeded`, and `organizationSpendLimitExceeded`. Treat remote path strings according to their execution environment’s path conventions, including when they differ from the client’s operating system.


Generated by `harness-investigations@582c713-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: raw diff, release notes
