# Changelog for version 2.1.333

## Summary

Local `/code-review` now follows the repository’s `REVIEW.md` from the default branch, `/plugin` lets you manage more built-in terminal features, and mods gain APIs for controlling sessions, drawing terminal UI, and streaming model output. Update scripts that pass `--allowedTools` or `--tools` as separate arguments, and update mods that match `/compact` output or compare call origins field for field. Changes absent from the published notes include an API-account session handoff to Claude Desktop, hidden settings-validation commands, and a gated tool for reading your own cloud sessions.

## New Features


### Repository instructions for `/code-review`

Put a `REVIEW.md` at the repository root and merge it into the default branch to give local reviews project-specific checks. Run `/code-review` from a trusted session started in that repository. Claude Code reads the copy from the last fetched commit on `origin`’s default branch, so a newer merged version takes effect once you fetch it.

- A standalone `@filename` line can include a file beside `REVIEW.md` at the same commit. The review can read up to eight such files within a combined 150,000-byte budget, subject to `Read` deny rules.
- The instructions can add checks and prioritize findings. Security findings remain reportable even when the file asks the review to suppress or downgrade them.


### Built-in plugin controls

Open `/plugin` and select `Built-in` to browse shipped plugins by group, see their display names, and find switches your organization has locked on or off. The terminal progress bar now follows the tab’s busy state. The bar, tab-title busy mark, spinner tips and verbs, example prompts, and features such as `/radio` and `/stickers` depend on their corresponding built-ins. Turning off `Example prompts` removes the dim `Try …` examples. Custom `spinnerTipsOverride` and `spinnerVerbs` still apply.

- The `Spinner verbs` switch also applies to headless and app-hosted sessions, including conversations exported from VS Code.
- `/plugin` shows `Used by` when other mods call an interface the selected mod provides.
- `claude plugin list --json --locked-off` includes built-ins your organization has turned off. `--locked-off` is hidden from normal help.


### Stop one agent in a workflow

Ask Claude in the main session to stop a specific running workflow agent. The rest of the workflow keeps running, and the workflow script receives `null` for the stopped agent. Use the agent’s task ID if its name is ambiguous.


### More control for mods

Mods can now build their own terminal interactions, manage conversation transitions, and persist values with the transcript.

- Use `$.session.load` between turns to resume, clear, branch, or rewind. A `session.load` hook can veto these actions, including the corresponding slash commands. `session.state` and `$.session.info().state` expose busy, waiting, and idle states.
- Use `$.session.messages({ id })` from a terminal mod to read another saved session in the same project, or pass the running session’s ID to read rows since its last compaction with handles. `$.session.append` accepts `name` and `data`, including a named row with no content. Read those rows back with `$.session.messages({ name })`. The terminal raises `ui.render` at the row’s name and falls back to one dim line of text.
- Set `lasts: "transcript"` in `$.state.set` to carry values through resume, fork, rewind, and compaction. Read engine state under `plugin: "engine"` for permissions, MCP servers, terminal focus, and loaded plugins.
- Set `consent` on `$.prompt.submit` for prompts sent in response to a person’s action. Hooks see that attribution in `next.origin.isByPerson`. Set `wait: false` to put a prompt into the running turn at its next step.
- Use `$.ui.render` for components other mods can wrap, restyle, or replace. `CommandRow` customizes a slash-menu label, `Placeholder` customizes the empty prompt, and `Ask` draws above a tool permission prompt. `AskUserQuestion` render props now include `tool_use_id`.
- Use `ui.key` to intercept or remap terminal input at the prompt, in a pane, or above the prompt. mod buttons accept ASCII punctuation such as `/` and `?` as hotkeys. `$.ui.open` with `wait` resolves with the value passed to `$.ui.close`, and `$.ui.toast` accepts `place`, `key`, and `priority` for persistent or replaceable notification lines.
- Use `$.model.stream` for incremental completions, or pass `schema` and `thinking` to `$.model.complete` for structured JSON and extended thinking. Completion results identify the answering model. `$.session.usage()` and `session.measure` expose `promptCache` status, expiry, and the last miss reason.
- Use `$.http.stream` for incremental response bodies. `$.http.fetch` adds `{ base64 }` request bodies, `redirect: "manual"`, and `timeoutMs` up to ten minutes. `$.process` adds `terminal` and `sandbox` options.
- Use `$.fs.remove`, `$.fs.rename`, `$.fs.copy`, and byte writes with `$.fs.write`. `$.fs.stat` returns a `version` for conditional writes and removals via `ifVersion`. `$.store` also supports versioned reads and conditional `set` and `delete`.
- Declare whether a registered tool is read-only, concurrency-safe, destructive, or runs code, and give it a search hint, a when-to-use line, and a display title. A `tool.run` answer can return text and image blocks in `content` and end the turn with `isEnd`. Command, tool, and agent registrations return `dispose()`.
- Expose streaming methods on mod-provided interfaces with `async function*`. A second parameter without a default receives `{ signal }`. Hooks on those methods can identify the caller through `next.origin.agentId` and `next.origin.tool_use_id`.
- Handle `session.end` on a Claude Code restart such as `/tui`, and handle `unload` when a plugin is disabled or uninstalled. Use `$.session.waitUntil` to give registered work up to 30 seconds at exit in `claude -p` and SDK-hosted runs. Mods can also emit their own `claude_code.plugin_event` records to the configured OpenTelemetry collector.


### Plugin validation reports executable entries and registered names

Run `claude plugin validate <path>` to see a `Runs` list of commands and servers named in the plugin or marketplace’s own files. Validation also lists names written directly in `$.command.register`, `$.tool.register`, and `$.agent.register`, flags calls that may register additional names, and warns when a mod’s `ui.key` hook may intercept Enter in the prompt. Use `--json` for a machine-readable report.


### Copy an API-account session to Claude Desktop

With a supported version of Claude Desktop installed, `/desktop` can offer `Yes, copy and exit` for a terminal session that has received a reply. The copy includes the session and files Claude read, and the account signed in to Desktop pays for subsequent work there. Organization policy or enforced sign-in rules can block copying. `Open without this session` starts a fresh Desktop session.


### Inspect and check settings from the shell

Two hidden CLI entry points can help validate settings in scripts. The check reads from standard input and returns JSON with `loads` and `problems`. Inspect the JSON to decide whether validation passed, since the command exits successfully even when it reports problems.

```bash
claude --settings-schema
claude --check-settings-text < .claude/settings.json
```


### Read your cloud sessions from the terminal [Gradual Rollout]

In eligible local sessions, ask Claude what one of your cloud sessions reported or whether it has finished. Claude can look up the session by name or ID, search its replies, and page back through them. The tool is limited to sessions on your account and can prompt for permission. It is controlled by `tengu_mossy_brook`, which defaults to off.


### Named subagents [Gradual Rollout]

In eligible local CLI sessions, Claude can give individual subagents names that it can use to address them later. The `tengu_structured_fountain` rollout defaults to off. Set `CLAUDE_CODE_DISABLE_SUBAGENT_NAMES=1` to opt out where it is enabled.

## In Development


### MCP server-assisted tool discovery

The CLI can advertise Tool Search and, where applicable, Code Mode when requesting the tool list from an eligible MCP server. It retries with an ordinary tool-list request if the server rejects the extra metadata. The negotiation defaults to off under `tengu_floofy_dragonfly`, with `CLAUDE_CODE_MCP_TOOL_DISCOVERY` available as an override.

## Other Changes

- Changed `--allowedTools` and `--tools` to reject some lists supplied as multiple arguments.
- Changed SDK-hosted sessions to stop background commands, monitors, and wakeups when the host is gone and no subagent remains. `stream-json` output now includes `keep_alive` records.
- Changed compaction to stop reattaching uploaded files, downloads, and saved tool results. Claude can read them again when needed.
- Changed `/compact` output to reach `session.append` through the `compaction` door. A mod’s own `$` calls now include `pluginId` and, where applicable, `isOfficial` in `next.origin`.
- Changed resume to reuse `prompt.attachment` hook rewrites and omissions unless a new mod hooks the attachment or a mod calls `$.ui.invalidate('prompt.attachment')`.
- Changed self-hosted Linux runners to stop programs started by an over-time `SessionEnd` hook on affected hosts.
- Changed macOS searches from parent directories to skip `~/Library/Containers` and `~/Library/Group Containers` by default, including Claude’s `find` and `grep` and Code tab Grep and Glob.
- Changed `/team-onboarding` on Team and Enterprise to offer team sharing in sessions signed in to claude.ai.
- Changed `claude mcp add-from-claude-desktop` on WSL to identify the source config and name skipped servers with Windows-style paths or unset variables. It also finds current configs from packaged Claude Desktop installations.
- Changed built-in command errors to use the plugin names shown in `/plugin`, and command answers to name the plugin that wrote them.
- Changed `You should know` to let an earlier topic come up again in different words while still suppressing exact repeats.
- Added `CLAUDE_CODE_DISABLE_POWERSHELL_PARSER_OVERLAP=1` to stop a slow PowerShell parser before starting its retry.
- Added `error.details.error_code: spend_limit_reached` to gateway HTTP 429 responses when a user hits their spend limit.
- Added a notice when a held cross-session message expires unanswered, and terminal notices in `claude remote-control` when messages are held, released, or dropped.
- Added a one-time notice when a new Claude Code process resumes a subagent, warning that earlier unpushed file changes may be gone.
- Added OpenTelemetry tracing support to Code Mode, with a span for each tool call made by its code.
- Improved Artifact asset uploads to accept up to 32 MiB, up from 20 MiB, and image-size error recovery to remove only the images the API identifies and keep them out of later turns.
- Improved file diff speed for large rewrites and long diffs, including in screen reader mode and with syntax highlighting off. Bash edit diffs also back off for the session after eight unsuccessful attempts without a quick success.
- Improved responsiveness during tool calls with many hooks and while Bash permission checks process large writes on slow disks, including in auto mode.
- Improved Windows image paste, PowerShell command startup, Git Bash hook startup, and marketplace retries when another program holds downloaded files open.
- Improved error messages for background-session startup failures, macOS sandbox startup, and Bedrock model identifiers with an unconfirmed region prefix.
- Improved `/diff` to say when its ask button leaves out an attachment, and `/autofix-pr` to say to archive a cloud session and warn that Esc can race with launch.
- Improved startup, typing, and validation with mods loaded, including ignoring nonmatching hooks and checking large sets of `tool.call` matchers faster.
- Improved mod authorization handles to survive claude.ai sign-in refreshes, and `ui.offer` to let mods decline the `Your issue has been closed` notice.
- Improved memory use in terminal and mod sessions and in `/usage` on machines with many recent sessions.
- Fixed `claude -p` truncating successful piped output on macOS and Linux. It now waits up to 30 seconds for a slow reader and warns if output remains unread.
- Fixed stalls in `git status` during startup, subagents, and `-p` by continuing after 30 seconds, and bounded stalled token-count requests affecting large reads, MCP results, `@` mentions, and `/context`.
- Fixed HTTP MCP tool calls stalling after a response stream closes without an answer, and language-server calls stalling when the server exits or stays silent during startup. Silent language servers get 60 seconds by default.
- Fixed cloud and headless `!` commands hanging when they read standard input, and `asyncRewake` hooks looping on exit code 2. Consecutive wakes now stop after eight by default, configurable through `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`.
- Fixed fullscreen and background sessions hiding the error when `sandbox.failIfUnavailable` prevents startup.
- Fixed heading parsing in CRLF rules, skills, commands, agents, and output styles containing unquoted colons or globs.
- Fixed Edit and NotebookEdit silently corrupting odd-length UTF-16LE files. Both now refuse the edit.
- Fixed `/rewind` deleting a restored file after an earlier edit failed while it was missing, and fixed desktop-hosted sessions losing their plan after a rewind or returning to an old worktree after restart.
- Fixed queued prompts losing the interrupted tool result on Esc or disappearing from history when Claude Code exits before sending them.
- Fixed remote restarts replaying stopped replies or dropping stopped messages, and cloud `/compact` losing the last status and one-line summary.
- Fixed background sessions waking with an unavailable model, `/model` and SDK model checks giving up on the first overload response, and subagents reporting the main session’s effort level after fallback. Model checks now retry for up to 2.5 seconds.
- Fixed interrupted-turn resume issuing an unsolicited request when the session has no stored prompt or reply, and background requests such as `/btw`, `/recap`, and prompt suggestions consulting the advisor on affected models.
- Fixed refreshed mTLS certificates failing to reach requests after an HTTP 400 certificate response, interrupted `awsAuthRefresh` and `gcpAuthRefresh` hooks counting as successful, and Bedrock `aws login` sessions rerunning refresh hooks or appearing expired after token renewal.
- Fixed Google Cloud Agent Platform requests hanging on missing or killed credential helpers and macOS requesting local-network access during credential discovery. `GCE_METADATA_HOST` still takes precedence when set.
- Fixed self-hosted runner `git fetch` and `git push` failing after a token refresh.
- Fixed pull requests opened with multiline, quoted-path, or `--input` forms of `gh api` missing from the session link and count. Git summaries also identify merged branches more accurately and avoid reporting already merged or closed PRs as fresh actions.
- Fixed plugin marketplace races during concurrent downloads, incomplete first-session optional dependency installs, ambiguous plugin skill names, and `SessionEnd` hooks failing for zipped plugins. `/plugin` names the folders behind duplicate skill names.
- Fixed cloud sessions warning about unreachable marketplaces when every enabled plugin from them is already present.
- Fixed subagents receiving the wrong MCP tool descriptions when servers share a name, remote MCP calls running twice during background handoff, and skipped read-only MCP calls looking like empty results after late permission answers.
- Fixed failed `Always allow` saves going unreported to hosts and settings saves overwriting a fresher edit approved by a host’s `ConfigChange` hook.
- Fixed stale tool descriptions after settings or mode changes. They now refresh when the main conversation compacts and on `/clear`.
- Fixed agent-team inbox writes losing messages or causing endless teammate turns, and corrected `SendMessage` guidance about busy recipients and addressing a lead as `main`.
- Fixed messaging a running workflow agent spawning a duplicate, teammates going blank during long calls, and deleted linked tasks returning.
- Fixed cross-session messaging mislabeling cloud sessions as offline Remote Control sessions and failing during brief service pauses. Delivery now retries for up to a minute.
- Fixed `claude remote-control` crashing when its output goes away, repeatedly logging unchanged status, spinning on rejected refreshed credentials, and replaying Stop after reconnecting.
- Fixed Windows and WSL clipboard stalls leaving the prompt on `Pasting…`, along with Windows CPU spikes after watched directories disappear, permission failures at some network or virtual drive roots, crashes with some security software, and `/desktop` or `claude --desktop` launching without showing a window.
- Fixed Linux CPU and memory spikes from heavy repository churn, missed Bash diffs after a directory is recreated, and doubled pauses after sandboxed commands in large repositories.
- Fixed file-watch CPU spikes on unreadable paths, busy or newly created folders, symlinked settings in directories such as `/nix/store`, and mod folders full of build output. `FileChanged` now also catches multiple missing-at-startup files in one directory.
- Fixed unbounded output or diagnostic accumulation from hooks, MCP and language servers, busy workflow logs, Code Mode calls, large images, and OpenTelemetry content logging with a slow collector.
- Fixed Grep freezing when many matches must be checked against `Read` deny rules, gateways freezing the CLI by echoing large invalid image or PDF requests, and decompression failures behind some proxies.
- Fixed dictation losing words or submitting early, running dictated text as a shell command in `!` mode, and continuously redrawing the agents view in screen reader mode.
- Fixed slow typing in the agents view with long session prompts, bare `@` hiding file suggestions after a subagent ran, and Ctrl+R missing history written with decomposed Unicode.
- Fixed missing terminal scrollback, narrow model-retirement warnings, blank fullscreen space after repeated Ctrl+O, fullscreen crashes when collapsing many tool rows, and Ctrl+X then Tab focusing a hidden panel.
- Fixed Ctrl+O freezing after edits with thousands of IDE diagnostics, and the `Running SessionStart hooks…` spinner persisting after a mod replaces auto-compaction.
- Fixed mod render flashes, `Code` layout crashes, and `CodeBlock` output or sent prompts disappearing from scrollback. `$.agent.spawn` now honors `cwd` or reports why it cannot.
- Fixed a foreground `$BROWSER` being closed after ten minutes or on exit, startup shells lingering after Claude Code exits, and idle background sessions persisting after a task-completion wake.
- Fixed CLI-hosted desktop sessions ignoring the configured language in read-only side chats, offering unusable task tools to subagents, attaching the wrong file after a directory change, looking idle after `/goal`, or delaying background completion notices until reload.
- Fixed internal turn or skill text leaking into apps or Remote Control, cloud Cowork writes reporting success for connected-folder mount paths, and artifact creation asking follow-up questions after the requested choices were answered.

## Notes

- Pass each tool list as one quoted value, for example `claude --allowedTools "Read,Edit,Write"` or `claude --tools "Read,Edit,Write"`.
- Update mods that intercept `/compact` output to match the `compaction` door. Update exact `next.origin` assertions for `pluginId` and `isOfficial` where applicable, and review wildcard `*` and `session.*` hooks for the new `session.load` and `session.state` events.
- Set `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0` if a headless integration intentionally waits indefinitely for background work. Consumers of `stream-json` should accept `keep_alive` records.
- On self-hosted runners, expose the session token file’s containing directory so Git sees refreshed tokens. Keep `SessionEnd` work within its timeout or move longer work to the post-session hook.


Generated by `harness-investigations@a772354-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
