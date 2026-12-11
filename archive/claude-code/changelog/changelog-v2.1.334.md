# Changelog for version 2.1.334

## Summary

You can now search long `/model` lists, adjust the auto-compaction window from `/config`, and apply folder-specific `REVIEW.md` checks in local code reviews. The `auto` window is moving to about 400K tokens on most current 1M-context models, so long sessions may compact earlier. The CLI code also shows changes missing from the published notes, including stricter checks on managed MCP hooks, agent-proxy support for nested model calls, and an experiment for reading long PDFs.

## New Features


### Search the model picker

`/model` shows a `Search models…` box when the list contains more than 25 models. Search matches both display names and model IDs. Press Down to move into the results and use `s` or the number shortcuts there.


### Change the auto-compaction window from `/config`

Open `/config` and select `Auto-compact window` to see the current model’s setting and choose `auto` or a specific token budget. This edits the same setting as `/autocompact`. If `CLAUDE_CODE_AUTO_COMPACT_WINDOW` supplies the active value, unset it before changing the window in the menu.


### Folder-specific instructions for local code reviews

Put a `REVIEW.md` in a package or subdirectory on the repository’s default branch. When `/code-review` reviews a commit range, Claude applies that file’s checks to committed changes in and below the folder. Folder rules can add checks or raise a finding’s severity. Use an explicit range such as `/code-review origin/HEAD...HEAD` when the review target would otherwise leave the changed files unclear.


### Open Claude Desktop on Windows Arm

Anthropic’s Windows release adds `/desktop` and `claude --desktop` on Arm computers. Use `/desktop` from a terminal session to hand it off, or start with `claude --desktop` to open the app directly. The archived bundle has the desktop launcher stubbed, so Windows Arm availability comes from the published notes.


### Fullscreen panes for mods

Use `placement: "full"` to let a mod pane fill the terminal in fullscreen mode. Set `autoFocus: true` on its `Client` to give it keyboard input when it opens. Press Esc to close the pane.


### Validate a gateway configuration before startup

```bash
claude gateway --config gateway.yaml --check config
```

The check reads the configuration and exits. It covers configuration and managed policy. Database connectivity, identity providers, upstreams, credentials, certificates, and the listen address are checked separately during operation. A normal startup now reports invalid managed policy before connecting to Postgres.


### Separate cache-write and long-prompt prices

`modelPricing` accepts `cacheWrite5m` and `cacheWrite1h` for the two prompt-cache write lifetimes, plus `longPrompt` for Haiku 5.5. The corresponding gateway `pricing.overrides` keys are `cache_write_5m`, `cache_write_1h`, and `long_prompt`. The existing `cacheWrite` and `cache_write` keys supply the price for any cache-write lifetime without its own override.


### Bind orchestrator health and metrics to loopback

```bash
claude self-hosted-runner orchestrator --health-host 127.0.0.1
```

With this option, `/healthz` and `/metrics` listen on loopback inside the orchestrator’s host, container, or pod. The default listener still binds to all interfaces.


### Run nested Claude Code through the runner’s agent proxy

Self-hosted runners can now combine `--nested-model-access` with `--agent-proxy-url`. Model requests from a nested Claude Code process use the session’s agent proxy. Nested model access still requires an allowed-model list.


### Earlier auto-compaction on 1M-context models [Gradual Rollout]

The per-model `auto` setting now targets roughly 400K tokens on most current 1M-context models, including in `-p` and SDK-launched sessions. The change is rolling out on Anthropic’s first-party path and already applies to eligible sessions using third-party providers or with telemetry disabled. Run `/autocompact` to inspect the current window, or use `/autocompact 1m` to restore a 1M-token setting for the current model.

## In Development


### Read the text of long PDFs in one call

The `Read` tool has a path that extracts the text layer from every page of a PDF longer than 10 pages when the text fits the session’s available context. This path is behind `tengu_jaunty_willow`, off by default. The explicit `pages` option still returns page images and can be used for scans, diagrams, and layout.


### Rules supplied by cloud launchers for plugins

Cloud sessions can receive plugin-specific instructions from their launcher and bring them into context when a matching plugin, skill, or MCP tool becomes relevant. The implementation is wired to cloud session metadata and launcher-provided `CLAUDE_CODE_PLUGIN_RULES`. A normal local plugin install has no entry point for this capability.

## Other Changes

- Changed managed MCP hooks to check the server’s provenance before accepting approvals or tool rewrites. Claude Code can limit the response from an unconfirmed server to blocking or asking about an action.
- Changed managed `PostToolUse` hooks to report an error to Claude when a rewrite fails to match the tool’s output shape.
- Changed Grep to consult fewer ignore files in some sessions, which can expose files previously omitted from search results.
- Changed `--system-prompt` handling on Bedrock, Google Cloud’s Agent Platform, Foundry, gateways, and sessions with experimental betas off so text above `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` gets its own cache breakpoint.
- Changed the transcript-sharing survey to require `y` followed by Tab to confirm `Yes`.
- Improved the Privacy plugin’s account-email check to cover Git email addresses and to run with API keys, Bedrock, and Google Cloud’s Agent Platform.
- Improved `/design-sync` to explain publishing restrictions, publish with telemetry off, accept up to 4,080 files instead of 1,024, and wait up to 10 seconds for its connection when launched as `claude /design-sync`.
- Improved gateway logs by reducing warnings during upstream and Postgres outages and on early client disconnects, including the model in more refused-request audit rows, and warning at startup about literal `${...}` placeholders in managed MCP settings.
- Improved GitHub triggers for cloud scheduled tasks by giving Claude the supported event names and request fields.
- Fixed requests on models that require thinking by retrying without `thinking: disabled` when the model rejects that setting. The retried request may use thinking.
- Fixed unexplained HTTP 400 and 422 errors from gateways that rewrite API errors. Claude Code retries once with the same request and then without replayed thinking. Set `CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE=1` to disable this recovery.
- Fixed side queries that fail because a model rejects `temperature` as deprecated by retrying without the parameter.
- Fixed mTLS sessions switching to expired or unusable certificate files after a single temporary HTTP 400 certificate error.
- Fixed worktrees starting from the wrong branch after a repository change or in some bare repositories, dropping branch-only unpushed commits on resume, skipping non-ASCII names in `.worktreeinclude`, and hanging when a later worktree-exit step fails.
- Fixed `/cd` missing the new folder’s `CLAUDE.md` after leaving a worktree, and running workflows losing saved progress after switching folders or worktrees.
- Fixed plugin `SessionStart` hooks skipped when a plugin loads late in a terminal or background session. Mods listening for `SessionStart` may now see it twice.
- Fixed plugins enabled in user settings or through `--settings` failing to load on a new machine’s second start, including resumed and background sessions.
- Fixed plugin installs dropping other install records after a failed read, recording the wrong project or local scope after a shell `cd`, and consuming excessive disk space before hitting the copy limit.
- Fixed `claude plugin update` hiding dependency installation failures for plugins stored in marketplace subdirectories, and claude.ai-hosted marketplace plugins failing to update or redownload in another project where they are enabled.
- Fixed official plugin marketplace updates on Windows when another program briefly holds a file open.
- Fixed saving a plugin’s options converting an untouched list to a string, and `${user_config.KEY}` in plugin skills and agents skipping the option’s declared default.
- Fixed `claude plugin details` omitting agents declared by file, `claude plugin tag` printing broken commands for paths with spaces, and plugin lists mislabeling or duplicating entries.
- Fixed `prompt.attachment` hooks failing to ask again after a plugin update and resume, and `/hooks` hiding plugin hooks whose event takes no matcher.
- Fixed `CwdChanged` and `FileChanged` dropping `watchPaths` from HTTP hooks or letting a slower hook from an earlier `cd` replace newer paths.
- Fixed compaction after a response hit its output-token limit before returning text, `/context` showing a compact buffer with auto-compact off, and `/compact` or auto-compaction carrying draft notes into the summary.
- Fixed a blocked `PreCompact` callback losing its reason, and sessions with more than 4,096 skills resending the skill list and losing prompt cache on every resume.
- Fixed malformed tool inputs poisoning later requests, and most unreadable session messages now render as `Couldn't show this message` instead of ending the session.
- Fixed `claude -p --resume` with colons in session titles, `claude -p --continue` failing silently when it cannot load a conversation, and `/resume` previewing or renaming the wrong session after a group is reopened.
- Fixed `--continue` restoring the worktree and permission mode for sessions containing only slash commands, and resumed `/branch` sessions retaining the agent selected with `--agent`.
- Fixed `--tmux` and `--worktree` being read as flags after `--` or when passed as another option’s value.
- Fixed Remote Control re-enabling itself after a sign-in failure and Remote Control or self-hosted sessions exiting when a host message arrives in two parts.
- Fixed `Send now` ending background subagents in sessions started with `claude remote-control`.
- Fixed self-hosted runners and orchestrators hanging indefinitely on calls, with a 60-second default timeout, and stopped runners staying alive.
- Fixed cloud Stop requests stalling while credentials refresh, `/teleport`, `/autofix-pr`, and cloud agents asking for a fresh sign-in right after a refresh, and cloud workers skipping `SessionEnd` when archived.
- Fixed non-image attachments disappearing when a cloud session moves containers mid-turn, and background status getting overwritten by a simultaneous `/clear` or `/cd`.
- Fixed gateway telemetry failures delaying model requests or dropping exports to healthy collectors or signals, and Desktop-launched CLI sessions continuing to use expired tokens for OTLP/HTTP exports.
- Fixed `/design-sync` missing Storybook CSF factory previews and losing access in signed-in sessions after a separate Claude Code process used an API key. Claude also stops asking for a design system on every deck or design after you opt out of the organization default.
- Fixed Code Mode showing empty tool rows, hiding script errors, or marking finished scripts as lost on resume when a mod rewrites tool results.
- Fixed Code Mode compacting early by counting script tool calls toward context, resending rejected images or PDFs, and in some cases overwriting outside edits after `/compact`.
- Fixed Code Mode freezing while checking large file removals, refusing hook-approved MCP skills, and showing an MCP call as made after its permission prompt was cancelled.
- Fixed Code Mode subagents failing with `Agent stalled` or losing their command during scripts that run longer than 10 minutes.
- Fixed MCP connections using excessive CPU on zero-delay reconnects or retaining memory across reconnects. Invalid items in MCP results now produce a clearer error.
- Fixed MCP forms blocking valid selections or mishandling pasted and edited dates, and imports from Claude Desktop creating servers with duplicate names.
- Fixed `/ide` and auto-connect on Linux hosts without `ps`, and malformed IDE diagnostic entries discarding a whole turn’s diagnostics.
- Fixed LSP returning git-ignored files with non-ASCII names, mishandling Windows drive colons encoded as `%3A` and uppercase extensions, missing servers during plugin reload, and pointing to comments or annotations instead of symbols.
- Fixed computer-use permissions refreshing as you grant them, identifying your terminal, and opening a single Accessibility settings window.
- Fixed sandboxed `git` on macOS rejecting corporate CAs trusted through Keychain or `NODE_EXTRA_CA_CERTS`, and mods invoking `git` triggering Apple’s developer tools installer.
- Fixed Bash treating no-match results from `grep`, `rg`, `diff`, or `git diff` with a leading environment assignment as failures outside the `&&` case, and shell aliases named `hash` or `typeset` running during command setup.
- Fixed PowerShell permission prompts showing long encoded commands when PowerShell cannot start.
- Fixed Glob and Grep handling patterns beginning with `./`, Grep handling brace patterns in comma-separated globs, and the Grep description referring to a nonexistent `include` parameter.
- Fixed Read starting at line 0 when called with offset 0, subsequent changed-file snippets showing incorrect line numbers, and Edit writing curly quotes into code when the original text used a `\u2019`-style escape.
- Fixed NotebookEdit reporting markdown cells as code to hooks and SDK hosts, and Read using the wrong image format when notebook output metadata disagrees with the image bytes.
- Fixed WebFetch handling uppercase content types and reporting connection failures for hosts with multiple addresses.
- Fixed UTF-8 byte-order marks in `/team-onboarding` MCP configs, custom themes, plugin LSP configs, and gateway managed settings.
- Fixed settings replacements during watcher startup, nested brace patterns in rule and skill `paths`, and skill reloads from locations under `.git`.
- Fixed `claude purge` reporting a symlinked history file as deleted. It now identifies the history as retained and directs you to the file the symlink points to.
- Fixed `/export` hanging after a subagent runs with a mod that draws assistant messages, `/insights` failing on unnamed tool calls, and the transcript freezing on deeply nested JSON.
- Fixed @-mentions for agents whose names contain `agent-`, slash-menu rows for names resembling internal prefixes, and stale path suggestions in the prompt or `/add-dir`.
- Fixed agent-team pane IDs under cmux, task updates sending stale subjects or descriptions to teammates and `TaskCompleted` hooks, and agent rows showing the wrong approval or input status.
- Fixed `/model` omitting effort in screen reader mode, `/memory` ignoring `CLAUDE_CONFIG_DIR` in its displayed path, and `/stats` mishandling days where daylight saving time skips midnight or date ranges changed while scrolled.
- Fixed fullscreen one-line JSON output failing to expand, ANSI colors disappearing in command output or multiline status lines, and Markdown tables and MCP results misaligning with wide characters or unusual spaces.
- Fixed missing checkboxes before block content in Markdown task lists, cursor placement after leading full-width spaces on wrapped lines, and full-width digits failing to select preview answers.
- Fixed Vim edits breaking image and pasted-text placeholders, corrected `b`, `db`, `dF`, `ci"`, `;` after `t`, and arrow keys after `r` or `f`, and preserved pasted text when a key chord is pending.
- Fixed hold-to-talk losing the last words if Space is pressed again during `Transcribing…`, and Norwegian Bokmål and Nynorsk dictation falling back to English.
- Fixed sign-in hanging when the sign-in page cannot open and `claude auth status` reversing Hebrew or Arabic folder names.
- Fixed `/remote-env` reporting success when a save failed, scheduled tasks mislabeling oversized cron steps, stream-json messages with `uuid: null`, and the Bedrock profile picker listing sections that are not profiles.
- Fixed a false `matches no known tool` warning for `Cd(...)` deny rules.

## Notes

- For managed `PostToolUse` hooks, make `updatedToolOutput` match the tool’s native output shape. If a managed MCP hook needs to grant approval or rewrite tool data, supply its server in `managed-mcp.json` or `managedMcpServers`, or list the plugin that supplies it under managed `enabledPlugins`.
- If `auto` starts compacting earlier than you want, use `/autocompact 1m` for the current model or select a window in `/config`. An explicit `CLAUDE_CODE_AUTO_COMPACT_WINDOW` value takes precedence.
- If you enable `--health-host 127.0.0.1`, run health checks and metrics scrapes from inside the host, container, or pod, or adjust how they reach the listener. `--nested-model-access` still rejects `--proxy-authorization-command`, `--proxy-authorization-file`, and `ANTHROPIC_UNIX_SOCKET`.


Generated by `harness-investigations@a772354-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
