# Changelog for version 0.177.0

## Summary

Codex keeps live output and drafts when you switch conversations, adds a searchable `/plugins` picker in Cloud, and supports numeric counts in Vim mode. Managed installations can export OpenTelemetry through their gateway, and experimental app-server history now includes steering inputs and attachment references. Two changes beyond the published highlights are model-defined deadlines for Persistent turns and a compatibility change for custom Vim keymaps that use digit bindings.

## New Features


### Switch conversations without losing your place

Switch among local and Cloud conversations, side chats, and Command Center tasks while Codex is working. Live views keep receiving output in the background and preserve drafts, editor state, and your place in the transcript. Use `/side` for a side chat or `/agents` to switch tasks when Command Center is available.


### Find and mention installed ChatGPT plugins in Cloud

Start an interactive Cloud session with `codex --cloud`, then open `/plugins` to search the eligible plugins installed on your signed-in ChatGPT account. Select a result to read its description. To use a plugin in a prompt, type `@` followed by part of its name and select the autocomplete result.

The Cloud client also supports account-scoped `plugin/installed` requests when `cwds` and `installSuggestionPluginNames` are omitted.


### Use Vim counts and more normal-mode commands

Run `/vim` to toggle Vim mode in the composer. In normal mode, `3w` moves forward three words, `2dd` deletes two lines, and `2d3w` combines the counts to delete across six words. Counts are capped at 999.

- `P` pastes before the cursor or above the current line for linewise text.
- `X` deletes the character before the cursor.
- `S` changes the current line and enters insert mode.

Customize these commands under `[tui.keymap.vim_normal]` with `paste_before`, `delete_char_backward`, and `substitute_line`.


### Export OpenTelemetry through a managed gateway

Send logs, metrics, and traces to your enrolled gateway using its saved OAuth login, even when another provider handles model requests. Select the exporter independently for each signal in `config.toml`.

```toml
[otel]
exporter = "gateway"
metrics_exporter = "gateway"
trace_exporter = "gateway"
```

The exporter uses binary OTLP over HTTP and requires managed `[gateway]` enrollment with OAuth credentials delivered in a header. If the gateway uses a custom header, configure it under `[gateway.auth.delivery]` in managed `requirements.toml`.


### View automation review cards in Dot conversations [Experimental]

Open `/dot` in a local session to see eligible automation review cards with the task title and its schedule or status, such as `Paused` or `Monitoring`. The cards also appear in reply previews. A signed-in ChatGPT account with access to the Dot’s automations is required.

```toml
[features]
tui_dots = true
```


### Read steering inputs and attachments from turn history [Experimental]

Set `capabilities.experimentalApi` to `true` during app-server initialization. For completed turns in local paginated history, read the metadata in `thread/turns/list` with `itemsView: "summary"`, or page through it with `thread/metadata/list`.

- `steer` carries the steering input and its `contentIndex`. The original `clientId`, when supplied, appears at index zero.
- `steerInlineImage` carries the content index for an inline steering image. Use `thread/items/read` with the entry’s `sourceItemId` to retrieve the original input for a preview.
- `attachment` carries the path of a local image supplied with the opening prompt.

## In Development


### Persistent turn deadlines

Persistent reasoning can use a model catalog’s `persistent_turn_budget` to give each root turn a model-visible deadline. A positive `refresh_interval_seconds` renews the deadline on the next model request after the interval, including during unattended turns. The model catalog must supply the budget, and the active reasoning effort must be Persistent.


### On-demand clock discovery in Code Mode

The off-by-default `features.defer_current_time_tool` flag lets Code Mode discover `clock.curr_time` on demand when the clock tool is available. The flag is marked under development.

## Other Changes

- Changed custom Vim keymap validation to reserve plain digit bindings and chord prefixes used by counts.
- Changed saved MCP call history to record `arguments: null` above 256 KiB of JSON and truncate error messages above 64 KiB.
- Added per-step tool restrictions for embedded hosts. They combine with startup restrictions and apply alongside sandbox and approval checks.
- Improved project instruction loading on slow environments by raising the shared timeout from 10 seconds to five minutes.
- Improved skill startup by skipping MCP server lookup when mentioned skills have no MCP dependencies.
- Fixed steering messages sent during automatic compaction so they reach the first model request after compaction.
- Fixed plugin mentions losing their target when prompts are recalled, edited, and resubmitted.
- Fixed model metadata exposing shell or patch arguments when a matching `PreToolUse` hook could block or rewrite them.
- Fixed resumed workers losing sandbox protections for workspace metadata.
- Fixed the `never` approval warning being omitted when filesystem access is unrestricted but network access is restricted.
- Fixed composer predictions in enrolled sessions to use the source turn’s cyber access program.
- Fixed copied content disappearing from the native clipboard on OpenBSD.

## Notes

- In `[tui.keymap.vim_normal]`, `[tui.keymap.vim_operator]`, and `[tui.keymap.vim_search]`, rebind standalone `1`–`9` and any chord that starts with a plain digit. In `[tui.keymap.vim_text_object]`, rebind chords that start with plain `0`. Modified digits such as `ctrl-1` and digits used as chord completions are still supported.
- App-server clients with strict decoders should accept the new metadata record types and the `"gateway"` exporter in `configRequirements/read`. For metadata, fetch the original items when a summary has `metadata: null` or a turn appears in `unavailableTurnIds`.


Generated by `harness-investigations@2f0bf2b-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: raw diff, release notes
