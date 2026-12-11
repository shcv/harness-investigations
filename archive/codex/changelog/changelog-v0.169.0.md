# Changelog for version 0.169.0

## Summary

Codex 0.169.0 adds collapsible transcript activity, terminal-based provider editing, and search across older tasks, while expanding the opt-in workspace and Cloud experiences. Non-interactive runs now require explicit project trust, and user-configured Guardian policy overrides have been removed. Beyond the published highlights, the source adds gateway credential commands, new app-server capabilities, and an SSH tunnel mode.

## New Features


### Collapse Completed Turn Details

Keep long conversations readable by folding completed activity beneath each prompt while leaving assistant answers visible. Tool calls receive compact summaries, related calls are grouped, and hidden tool output remains searchable.

Enable **Collapse turn details** under Sessions in `/config`, or set:

```toml
[tui]
collapse_turn_details = true
```

This setting defaults to `false` and applies to the full-screen transcript.


### Edit Model Providers in the Terminal

Open `/config` → Sessions → Model providers to create a custom provider or edit an existing provider’s supported settings. Custom providers can specify a name, base URL, and API-key environment variable; editable Bedrock and GCP providers expose their relevant configuration fields.

Choose **Create a custom provider or gateway**, or open a provider’s details and select **Edit configuration**. Managed, read-only providers remain protected. After choosing a default provider, use `/new` to start a conversation with it.


### Search Older Tasks

The agent command center now searches saved history by task name, prompt preview, or working directory, instead of only filtering tasks already loaded in the interface.

```bash
codex agents
```

You can also open `/agents` during a conversation. Search results load additional matching tasks as needed, and task details show the latest available prompt.


### Save Diagnostic Reports Locally

Open `/feedback` and press `Ctrl+S` in the report editor to save a diagnostic ZIP without uploading it. Local saves remain available when feedback uploads are disabled.

The archive is saved under the app-server host’s `$CODEX_HOME/feedback/`, and Codex displays its location. When connected to a remote server, the archive resides on that server.


### Gateway Device Sign-In and Credential Commands

Configured gateways can now support device-code authorization, allowing sign-in over SSH or on machines without a browser. Add the gateway’s device endpoint alongside its existing OAuth settings:

```toml
[model_providers.team.gateway_oauth]
authorization_url = "https://gateway.example/authorize"
device_authorization_url = "https://gateway.example/device"
token_url = "https://gateway.example/token"
client_id = "codex"
```

Codex prefers device authorization in headless environments when the gateway advertises support.

Gateways can alternatively obtain access tokens from a command:

```toml
[model_providers.team.gateway_oauth.credential_export]
command = "/usr/local/bin/team-gateway-token"
args = ["print"]
timeout_ms = 30000
```

The command must print one access token. Codex invokes it directly, caches the token in memory, and can rerun it after an unauthorized response. Choose either OAuth settings or `credential_export` for a gateway.


### Select Providers in App-Server Model and Login Requests

Clients can inspect and authorize a configured provider without changing the default provider or an existing thread’s provider.

```json
{"id":1,"method":"model/list","params":{"modelProvider":"team"}}
{"id":2,"method":"account/gatewayOAuth/read","params":{"modelProvider":"team"}}
{"id":3,"method":"account/gatewayOAuth/login","params":{"modelProvider":"team","deviceAuth":true}}
```

Omitting `modelProvider` preserves the existing default-provider behavior.

- Gateway readiness responses expose `supportsDeviceAuth`.
- Device login returns a `prompt` containing `loginId`, `verificationUrl`, and `userCode`; completion notifications identify the login attempt.
- Providers with a same-origin `model_catalog_url` can discover models using gateway authentication without opening a browser during catalog refresh.


### Multiple Persistent Side Chats [Experimental]

The terminal workspace now supports multiple side-chat tabs. Start side conversations with `/side` or `/btw`, switch tabs using the keyboard or mouse, and reopen saved local side chats after restarting Codex.

```toml
[features]
tui_workspace = true
```

The workspace adds a sidebar chooser, tab close controls, resizing, and floating shortcut guides. Creating or reopening a side chat keeps the interface responsive.

Local side chats can persist with their parent conversation; unsupported backends retain temporary side-chat behavior. Side chats use inherited history as reference context and cannot retain worktree attachments.


### Cloud Conversations in the Terminal [Experimental]

On macOS and Linux, enable the Cloud connection to work with Cloud conversations alongside local sessions:

```toml
[features]
tui_multi_backend = true
```

From the connection picker, choose Cloud to start or reopen conversations. The terminal supports image messages, model and reasoning-effort selection, and archiving or restoring Cloud conversations. New Cloud conversations can use the GitHub project associated with the local working directory.

Drafts remain editable while a Cloud handoff is being prepared. This preview requires a supported ChatGPT login and selected account; workload identities, FedRAMP accounts, and configurations using a managed config server are excluded.


### Custom Gateway Onboarding [Experimental]

Offer custom gateway selection and creation during terminal sign-in:

```toml
[features]
gateway_setup_wizard = true
```

The onboarding flow lets users select an existing gateway or create a provider before continuing authentication. Supported gateways can complete sign-in with a device code on headless machines.


### Defer Cached MCP Server Startup [Experimental]

Regular chats can reuse a cached tool catalog without immediately starting every eligible stdio MCP server:

```toml
[features]
mcp_lazy_stdio_startup = true
```

Servers start when needed, reducing startup work for configurations with many tools. This applies to optional stdio servers and required stdio servers configured for catalog-level readiness; other servers retain their startup requirements. Deferred servers remain discoverable through resource listings.


### Update App-Server Environments [Experimental]

Clients can replace a thread’s environment selection for future turns, or change environments for subsequent steps of the running turn.

```json
{"id":1,"method":"thread/settings/update","params":{"threadId":"THREAD_ID","environments":[]}}
```

An empty array clears the selection. Omitting `environments`, or passing `null`, preserves it, except that supplying a new `cwd` without an environment selection chooses that directory’s defaults.

`turn/settings/update` accepts the same field for the current turn without changing future turns or an already-started step. These fields require experimental API access.

## In Development


### Guardian Evidence Retrieval

Guardian V3 gains read-only evidence search and retrieval, reviewer channel subscriptions, model-assisted channel selection, and bounded delivery of original evidence in source order.

The storage and reviewer tools are implemented, but their installation and scheduling remain host-owned. The changes do not expose a complete new Guardian workflow through the normal CLI.

## Other Changes

- Removed `auto_review.extra_policy` and `auto_review.experimental_policy_template` from user configuration; see Notes.
- Changed `features.plugin_discovery_prefetch` into an ignored compatibility flag and stopped prefetching plugin discovery at app-server startup.
- Changed serialized rollout turn context to use `permission_profile` instead of separate legacy sandbox fields, while retaining reads of older histories.
- Changed network enforcement to preserve valid saved denials and apply restrictive IP rules across equivalent IPv4 and IPv6 address forms.
- Changed repository-change checks to skip dirty submodule worktree scans while still detecting changed submodule commits.
- Enabled gRPC transport and host-side output truncation by default for Code Mode.
- Enabled `untrusted_as_tool_output` by default so untrusted context uses tool-output representation.
- Added incremental tool declarations for GCP by default and opt-in Bedrock support through `features.incremental_tools_legacy`.
- Added hidden `codex tcp-tunnel --environment-id ENV --port PORT` support for OpenSSH `ProxyCommand`, using the existing ChatGPT OAuth login.
- Added hidden `codex git-credential` support for authenticating supported Codex Sites Git URLs with an existing file-backed ChatGPT login.
- Added `account/securitySetup/read` for optional account security reminders and `userId` to `account/read` responses.
- Added optional moderation and display metadata to app-server assistant-message items.
- Added experimental `thread/sample` support for sampling the latest active turn with `allowInProgressTurn: true`.
- Added experimental MCP output deferral through `thread/items/list` with `deferOutput.mcpToolCall`, retrieving full results through `thread/items/read`.
- Added experimental `thread/prepareApprovedPlan` for preparing a fresh thread’s first prompt from an approved plan.
- Added attached-thread search options and experimental `attachedToThreadId` metadata for persisted side chats.
- Added `claude-code-local-skills` as an external-agent migration source that excludes synced home skills and trash.
- Added the Code Mode `content(...)` helper for forwarding individual MCP content blocks or collections of blocks.
- Improved Code Mode tool-catalog updates to preserve declarations across session changes and compaction.
- Improved MCP automatic approval to honor read-only tool hints.
- Improved plugin marketplace upgrades by reusing Git objects already on disk, reducing repeat downloads.
- Increased plugin starter-prompt limits to 512 characters per entry, retaining the three-entry cap.
- Improved terminal rendering of typed prompts and delegated messages with Markdown, and kept fitting URLs intact.
- Improved footer wrapping and shortcut hints to preserve composer space in narrow terminals.
- Improved terminal completion status so background terminals alone do not keep a finished task busy.
- Improved model selection to use each thread’s catalog and settings, preserve catalogs in child agents, and warn about unavailable CLI-selected models.
- Improved app-server daemon startup to honor explicit feature overrides.
- Updated the bundled `openai-docs` skill for Codex and ChatGPT Work questions, first-time API setup, and team configuration guidance.
- Updated app-server documentation for provider-specific model listing and gateway authorization.
- Updated bundled SQLite to 3.54 for write-ahead log fixes.
- Fixed **Yes, clear context and implement** to hand the full approved plan to the fresh session and keep the current session open if handoff fails.
- Fixed `codex exec` loading project configuration or MCP servers in untrusted directories when `--sandbox workspace-write` was supplied.
- Fixed MCP startup tracking when attaching to shared app servers, preventing indefinite busy states for unreported servers.
- Fixed interrupted turns remaining unfinished and late aborts or file-approval cancellations affecting subsequent turns.
- Fixed Windows sandbox handling of quoted `cmd.exe` paths, PowerShell working directories with unreadable parents, and saved junction-based home paths.
- Fixed macOS image pastes to preserve orientation and prefer native PNG or JPEG clipboard data.
- Fixed Cloud resume behavior that could duplicate assistant messages or report stale disconnects after reopening a conversation.
- Fixed restored history containing unfinished tool calls and previews inherited by paginated forks.
- Fixed retries continuing after explicit workspace, access-program, content-policy, or inference-hook denials.
- Fixed diagnostic-log failures preventing thread storage from remaining available.
- Fixed file-backed audio being lost from tool outputs.

## Notes

Non-interactive sandbox selection no longer implies project trust. If automation needs project configuration or project MCP servers, explicitly save trust:

```bash
codex exec --trust --sandbox workspace-write "Run the project checks"
codex review --trust --uncommitted
```

`--trust` persists for future chats, including when used with `--ephemeral`, and does not override a project explicitly marked untrusted. Trust also permits configured MCP commands to run outside the execution sandbox.

Remove `auto_review.experimental_policy_template` and `auto_review.extra_policy` from `config.toml`. Additional enforced Guardian rules now belong in `guardian_extra_policy` in managed `requirements.toml`; prompt templates come from trusted host configuration.

Tools that parse raw rollout files should read `permission_profile` from newly written turn-context records. Codex continues to normalize older records containing legacy sandbox fields.

App-server clients should accommodate the new gateway login response fields and optional assistant-message moderation metadata. Gateway read and login requests still accept omitted or `null` parameters. Security reminders are account-specific and must be discarded after an account change.


Generated by `harness-investigations@582c713-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: raw diff, release notes
