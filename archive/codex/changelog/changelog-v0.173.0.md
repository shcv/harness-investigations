# Changelog for version 0.173.0

## Summary

Codex 0.173.0 adds custom status-line alignment, blocking hook failure policies, shared MCP connections by default, and administrator controls for daemon updates. It also improves terminal rendering and keeps previews, attachments, and Cloud thread lists more reliable. Changes beyond the published release highlights include finer control over injected context retention and compatibility changes to search configuration and app-server context handling.

## New Features


### Custom Status-Line Alignment

Custom status-line renderers can position row contents at the left, center, or right, or distribute them across the available terminal width. Set the row’s `justify` property to `start`, `center`, `end`, or `between`.

```json
{
  "type": "row",
  "props": { "gap": 1, "justify": "between" },
  "children": [
    { "type": "text", "children": ["Project"] },
    { "type": "text", "children": ["Model"] }
  ]
}
```

Root rows receive the available footer width; nested rows use up to their content width. With explicit `justify`, adjacent bare strings form one item, so use separate `text` or `row` elements for independently positioned fields.


### Hooks Can Block on Failure

Synchronous command hooks and supported MCP tool hooks can now require a successful check before Codex continues. Set `onFailure` to `block`; the default remains `continue`.

For example, in a managed `requirements.toml`:

```toml
[[hooks.PreToolUse]]
matcher = "^Bash$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = "python3 /enterprise/hooks/check_command.py"
onFailure = "block"
```

A failed `PreToolUse` check prevents the tool from running and reports the failure to the model. Blocking follows each event’s behavior: a failed `PostToolUse` check can withhold the tool result, while a failed `Stop` hook prevents completion.

- Unsupported combinations, including asynchronous command hooks and `SessionEnd`, `PreModelRequest`, or `PostModelRequest` hooks, are rejected during loading.
- App-server configuration responses expose the policy as `onFailure`.


### Shared MCP Connections by Default

Codex now shares eligible MCP connections by default, reducing repeated server startup and connection setup across threads. Local MCP servers that require `initialize` to be their first request are also supported.

No configuration change is required. To disable sharing:

```toml
[features]
mcp_connection_sharing = false
```


### Administrator Control of Daemon Updates

Administrators can prohibit both scheduled and explicitly requested daemon updates:

```toml
# Managed requirements.toml
[features]
daemon_updates = false
```

This policy also applies when a user requests an update manually. The TUI explains the restriction and removes unavailable update actions.

The setting must come from managed `requirements.toml` or local MDM policy. User configuration and cloud-delivered requirements cannot set this restriction.


### Automatic Config-Server OAuth Discovery

When `config_server.oauth` is omitted, Codex now automatically discovers OAuth endpoints advertised by the configuration server. Organizations using discoverable authentication no longer need to duplicate those endpoint settings in Codex configuration.

Explicit OAuth configuration continues to take precedence.


### Separate Retention for Threads and Child Agents

App-server clients using `thread/inject_items` can now choose whether injected context persists within the current thread or is passed to child agents.

```json
{
  "id": 1,
  "method": "thread/inject_items",
  "params": {
    "threadId": "<thread-id>",
    "items": [
      {
        "item": {
          "type": "message",
          "role": "developer",
          "content": [
            { "type": "input_text", "text": "Keep progress updates in this thread." }
          ]
        },
        "retention": "alwaysInThread"
      }
    ]
  }
}
```

- `alwaysInThread` carries the item across context windows in this thread and excludes it from spawned agents.
- `alwaysInChildren` passes the item to spawned agents while it remains in the parent’s context; each thread otherwise applies ordinary retention when its context window changes.
- Existing `always` retention continues to cover both destinations.

Explicitly pinned items now remain whole outside the ordinary carryover token budget.


### Richer Terminal Markdown

Terminal Markdown now renders multiline labels on Mermaid flowchart arrows, labeled underbraces in display equations, and `\widetilde` over a single character. Diagrams and mathematical explanations can retain more of their intended structure directly in the terminal.


### File Sizes in App-Server Metadata

`fs/getMetadata` responses now include `sizeBytes`, allowing clients to inspect file sizes without reading the file.

```json
{
  "id": 2,
  "method": "fs/getMetadata",
  "params": { "path": "/absolute/path/to/file" }
}
```

`sizeBytes` is the byte count for a regular file and `null` otherwise. Older servers omit the field.

## In Development


### Config-Server OAuth During Startup

New protocol definitions describe authorizing a configuration server through a dedicated `--startup-oauth` connection. They add a `configServer` target and a browser-handoff payload containing authentication status and an authorization URL.

This release adds the protocol shapes, but the diff does not wire up the dedicated startup flow. Ordinary gateway OAuth requests reject explicit targets.


### Independent Guardian Inference Provider

Embedding hosts gain infrastructure for routing Guardian reviews and background scoring through a provider separate from the main agent’s provider. The route uses its own model catalog and review history rather than reusing the agent’s opaque compaction checkpoints.

The review and scoring paths are substantially wired, including background model-discovery retries. Selection remains host-supplied: the normal configuration loader leaves it unset, and no user-facing `config.toml` key or CLI option is added.

## Other Changes

- Removed model-selected Search MCP routing, `tools.client_search_provider`, the `hosted_search_policy` feature, and the app-server config field `client_search_provider`.
- Changed experimental `additionalContext` handling in `turn/start` and `turn/steer` to replace the supplied set when input is delivered.
- Changed explicit `thread/guardianReview` responses to always return an `assessment`.
- Improved running threads to apply refreshed approval requirements and Guardian policies after configuration reloads, sign-in, and sign-out.
- Improved open sidebar previews to refresh after on-disk changes, including editor saves that replace the file.
- Improved image-path pasting to create a private attachment copy that survives moving or deleting the original; pasted images have a 1 GiB input limit.
- Improved the Agents overview to refresh Cloud thread names, status, unread indicators, and archive changes made by other clients.
- Improved task mentions to fuzzy-match displayed titles and retain recent threads in search results.
- Improved plugin recommendations to refresh after installation state changes.
- Improved `codex plugin add` and `codex plugin list` to load managed cloud configuration.
- Improved thread-listing performance and reduced active-turn memory use for persisted MCP results.
- Improved app-server `fs/readFile` responses over stdio to stream serialization with less intermediate buffering.
- Improved remote executor startup with retries for transient connection failures.
- Improved experimental executor capability discovery with inventory reuse, startup prewarming, invalidation rescans, and retry backoff.
- Improved npm installation and update downloads with smaller release packages.
- Fixed WebSocket error reporting to recover server rejection details, including oversized requests, during failed or stalled uploads.
- Fixed remote app-server shutdown and thread-resume request replay stalls caused by full queues.
- Fixed TUI reconnect handling to reset stale thread-switch state and restore sidebar document subscriptions.
- Fixed concurrent command-state updates losing exit, failure, or sandbox-denial information.
- Fixed automatic agent-mail wakes to respect app-server turn admission and defer queue-only mail after a retained final answer.
- Fixed rollout budget handling to reject overflowing charges and honor exhaustion decisions consistently.
- Fixed Guardian retention limits to persist in thread settings and apply to retained assistant messages and sender evidence.
- Fixed Windows sandbox logon failures to explain relevant local security-policy restrictions.
- Fixed macOS installer cleanup in the presence of unrelated mount warnings and release pruning with GNU coreutils.
- Changed built-in Default-mode instructions to be deferred until after Plan mode has been used.
- Added TUI style-guide examples for pairing keyboard shortcuts with actions, such as `esc close`.

## Notes

Remove `tools.client_search_provider` and `features.hosted_search_policy` from configurations that used them. Continue controlling web-search access through `web_search` and supported search settings. Client code should stop expecting `client_search_provider` in config responses or `web_search_provider` in model metadata.

For experimental `additionalContext`, omission or `null` preserves the current set, a map replaces it, and `{}` clears it. Clients that previously sent incremental maps should now send the complete desired set. Clearing does not remove messages already recorded in conversation history.

Clients calling `thread/guardianReview` should expect a non-null `assessment` from this release while remaining compatible with older servers that can return `null`. Treat `fs/getMetadata.sizeBytes` as optional when connecting to older servers.


Generated by `harness-investigations@582c713-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: raw diff, release notes
