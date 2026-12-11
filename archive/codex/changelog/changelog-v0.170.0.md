# Changelog for version 0.170.0

## Summary

Codex 0.170.0 adds WebRTC negotiation for experimental TUI voice calls, refreshable authentication headers for OpenTelemetry exporters, and experimental support for same-named MCP servers across environments. It also improves Cloud reconnection and preserves sandbox restrictions across permission updates and child threads. Changes beyond the published highlights include a breaking answer-display protocol update, biometric verification metadata, and more resilient thread titles.

## New Features


### Refreshable OpenTelemetry Authentication

Explicitly configured OTLP HTTP exporters can now obtain authentication headers from a command and refresh them automatically. This supports collectors that require short-lived credentials without restarting Codex.

Add this to your user `config.toml`, alongside your existing HTTP exporter configuration:

```toml
[otel]
headers_helper = "/absolute/path/to/otel-headers"
headers_helper_refresh_interval_ms = 1740000
```

The helper must print a JSON object whose values are strings, such as:

```json
{"Authorization":"Bearer <token>"}
```

- The helper runs from `CODEX_HOME`; the default refresh interval is 29 minutes.
- Helper headers override matching static headers.
- A failed helper run suspends affected exports until credentials recover.
- Repository-local configuration cannot set these options. Built-in analytics and exporters imposed by administrator requirements do not use the helper.


### Versioned Answer Presentation for App-Server Clients

Answer moderation metadata now provides structured instructions for showing, hiding, or blocking a recovered answer. Clients can distinguish replacement content, wellbeing annotations, protection blocks, and cyber access blocks.

For example, `moderation.display` can contain:

```json
{
  "version": 1,
  "mode": "show",
  "trustedContacts": "skip"
}
```

The new contract replaces the previous `action` object. Client authors must update their decoders and rendering logic; see Notes.


### WebRTC Voice Call Negotiation [Experimental]

The TUI now negotiates its WebRTC media connection using the local user's configured provider and credentials, then attaches the resulting call to the conversation. Negotiation uses the selected voice and realtime model settings, and stopping a pending startup cancels that attempt.

Enable the existing experimental voice feature in `config.toml`:

```toml
[features]
realtime_conversation = true

[realtime]
type = "conversational"
transport = "webrtc"
```

This extends the existing voice interface rather than adding a new command. It requires a provider and account with access to the realtime call service.


### Same-Named MCP Servers Across Environments [Experimental]

Codex can now keep identically named MCP servers from different attached environments separate. Tool execution, approvals, resource access, and plugin attribution retain the selected server's environment instead of resolving everything by name alone.

```toml
[features]
multi_environment_mcp = true
```

Environment-aware resource tools expose `environment_id` to select the intended server. For environment-owned servers, that selector is required when multiple environments are attached; shared servers omit it.

The flag is off by default and marked under development. Legacy name-only status and resource APIs continue to describe the original first server.

## Other Changes

- Changed GCP integrations to enable incremental tool declarations by default.
- Changed automatic title-generation requests to use read-only permissions and the `never` approval policy.
- Added optional `biometricType` to experimental `userVerification/verify` responses, reporting `"fingerprint"` for successful Touch ID signing or `null` when unknown.
- Added `nested_tool_names` and a `transcript_selected_exec_results` section to Guardian's opt-in elastic context budgeting, allowing reserved space for selected Code Mode tool results.
- Improved `thread/guardianReview` to reuse reviewer history across sequential direct reviews and live approvals on the same loaded thread.
- Improved thread titles to display a shortened first-message title immediately and save it as a fallback when title generation fails.
- Improved Command Center task ownership and usage displays when switching between backends.
- Improved status-line rendering to preserve multiline content in unfocused chat panes.
- Fixed oversized WebSocket requests to switch directly to HTTP when exceeding advertised limits or receiving an initial message-too-large close.
- Fixed MCP OAuth races so canceled or stale refreshes cannot overwrite newer login credentials or undo logout.
- Fixed idle Cloud conversations failing to reconnect automatically after transient reply-stream loss.
- Fixed client reconnection discarding recovery turns that already own an active turn slot.
- Fixed permission updates and child threads losing existing sandbox restrictions, including denied-read rules and legacy sandbox settings.
- Fixed resume override comparisons for permission profiles that correspond to legacy sandbox modes.
- Fixed Windows atomic file replacement, file-permission preservation during repeated sandbox setup, and runtime registration recovery after service privilege errors.
- Fixed duplicate file-search results when search roots overlap.
- Fixed thread-search snippets for queries containing whitespace.
- Fixed saved draft restoration replacing the current session's collaboration, model, or reasoning settings.
- Fixed Code Mode session startup retries when a proxy returns HTTP 503.
- Fixed conversation replay and compaction losing model-facing ID allocations or retained assistant revisions.
- Fixed subagent turns to resolve saved automatic program choices using the child's current turn settings.
- Updated sandbox documentation to explain permission profiles and filesystem rules.

## Notes

App-server clients consuming `moderation.display` must migrate from `action`, `blockType`, `cyberTrustedAccess`, and `checkTrustedContacts` to the versioned union:

- `mode: "show"` includes `trustedContacts` and an optional `annotation`.
- `mode: "hide"` includes a `replacement`.
- `mode: "block"` includes a structured `reason`.

All supported variants require `version: 1`. Regenerate protocol bindings and update renderers before upgrading. Unsupported versions, unknown modes, and old unversioned display payloads leave the answer restricted: the server sets `moderated` to `true` and drops the unreadable display instruction.

Clients reading `userVerification/verify` responses should accept an absent or `null` `biometricType` for compatibility. This field describes the native authentication method and is not part of the signed proof.

For Guardian elastic-budget configurations, `nested_tool_names` is valid only in `transcript_selected_exec_results` and must contain at least one nonblank tool name.


Generated by `harness-investigations@582c713-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: raw diff, release notes
