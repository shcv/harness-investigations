# Changelog for version 2.1.328

## Summary

Auto mode is now the interactive default for eligible Claude Opus 4.6 and Sonnet 4.6 sessions on Bedrock, Google Cloud’s Agent Platform, Microsoft Foundry, and the Claude apps gateway when no permission mode is configured. Code Mode shows live command output and recovers more reliably after an interruption, while `/code-review` focuses on bugs and `CLAUDE.md` violations on most models. Update any hooks that redact Code Mode output or audit blocked tool calls, and check the new self-hosted runner defaults if you rely on its built-in `gh api` or symlinked checkouts. The published notes omit plugin network declarations and the gated work on cross-session delivery and MCP task recovery.

## New Features


### Auto mode for Opus 4.6 and Sonnet 4.6 on more providers

Interactive sessions using these models on Amazon Bedrock, Google Cloud’s Agent Platform, Microsoft Foundry, or the Claude apps gateway start in auto mode when no permission mode is set and policy permits it. Plan mode can use auto mode, and Bash approval prompts can offer it. Set `disableAutoMode` to `"disable"` to turn off both behaviors, or pick an explicit permission mode for a session.

```bash
claude --permission-mode default
```


### Live command output in Code Mode

Code Mode shows the shell command a script is running and streams its output while the script runs. In auto and bypass-permissions modes, most scripts also start the next step without the previous 0.75-second pause, and Claude is directed to start dev servers as background tasks you can see in `/tasks`.


### Fail-closed MCP hooks and safer headless resume

Set `"onFailure": "block"` on an `mcp_tool` hook to block the action if the MCP call fails or returns an unusable answer. This brings MCP hooks in line with command and HTTP hooks. Embedded hosts can also enable the policy plugin’s `allowManagedModsOnly` option, with administrator-managed settings taking precedence.

Set `CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME=1` when a headless host should resume a session without executing a tool call deferred by a hook. It applies to both `claude -p --resume` and `claude -p --continue`.

```bash
CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME=1 claude -p --continue
```


### Self-hosted runner checkout folders and session labels

At `--capacity 1`, `--repository-folder` points a repository at an existing checkout or empty directory, such as a folder on a mounted volume. The path must exist when the runner starts and use its real path. The flag is repeatable and also accepts a quoted owner-wide mapping such as `'acme/*=/mnt/checkouts/*'`.

```bash
claude self-hosted-runner --capacity 1 \
  --repository-folder acme/widgets=/mnt/checkouts/widgets
```

For on-demand runners, `--hook-label` declares which session labels the orchestrator passes to `spawn-runner`. Use repeatable `--metadata key=value` flags when starting a session with `--environment`. A label can allow a list such as `size=small,large` or an integer range such as `cpus=1..64`. The hook receives an admitted value as an environment variable such as `CLAUDE_RUNNER_META_SIZE`. `--hook-label` is incompatible with `--min-idle`.

```bash
claude self-hosted-runner orchestrator --hook-label size=small,large
claude --environment ccpool_EXAMPLE --metadata size=large
```


### Network declarations in plugin validation

Plugin authors can declare `network.hosts` in `plugin.json` and on individual stdio MCP server definitions. `claude plugin validate` lists declared alongside detected hosts and identifies components whose hosts it could not inspect. The declarations are informational and grant no network permissions.

```bash
claude plugin validate ./my-plugin
```

## In Development


### Cross-session delivery receipts and approval preferences

The CLI can show whether a message to a cloud or Remote Control session was held, released, refused, or dropped. The `tengu_toasty_phoenix` gate defaults off, while `remoteMessageReceipts` defaults to `"on"` once the feature is enabled. The separate `tengu_eager_sutton` gate, also off by default, guards the `Always deliver in this session` choices and a computer-wide preference for messages from your own sessions. Session-level approval can pause if the receiving session switches to bypassing permission prompts.


### Resume tracking a background MCP task

Cloud sessions have a tool that can resume polling a stopped background MCP task by the ID in its notification. Claude is instructed to use it when you explicitly ask to resume tracking. The tool is wired up, but `tengu_zippy_piglet` and `tengu_mossy_ferry` default off, and the session must have the `allow_mcp_task_worker_wake` entitlement.


### Edit part of a Project document

Claude has support for updating a Project text document with targeted search-and-replace edits, with a check for changes since the document was last read or written. The `tengu_pure_turtle` gate defaults off.

## Other Changes

- Changed Code Mode to skip `UserPromptSubmit` hooks on script output, including managed hooks. Use a `PostToolUse` hook with `updatedToolOutput` to redact that output.
- Changed managed `PostToolUse` hooks to skip calls refused before execution. `PostToolBatch` still receives most of those calls without a refusal marker.
- Changed `deniedMcpServers` entries named `claude.ai <name>` to cover the matching connector in cloud and self-hosted runner sessions.
- Changed commands rewritten by `PermissionRequest` hooks to run outside the sandbox when the replacement matches a sandbox exclusion.
- Changed sandbox startup failure handling so the next sandboxed Bash command is refused with an explanation, unless `sandbox.failIfUnavailable` is set.
- Changed `/code-review` on most models to report bugs and `CLAUDE.md` violations, label findings `Important`, `Pre-existing`, or `Nit`, and give each a suggested fix. A clean review says `Code review found no issues.`
- Changed `claude -p` and embedded sessions with `CLAUDE_CODE_FORK_SUBAGENT=0` so subagents wait for their own subagents by default. In `claude -p`, the whole chain shares one 10-minute wait.
- Changed embedded sessions on third-party providers or with telemetry or feature flags off to end the turn if the host closes with a question unanswered. Pasted text is also marked as pasted for Claude in those configurations.
- Changed self-hosted runners to withhold the built-in `gh api` by default where settings restrict Claude’s GitHub tools by name. Wrapper-launched CLI processes outside the session’s lifetime also lose Anthropic-managed Git access.
- Changed self-hosted runners at `--capacity 1` to reject symlinked repository paths earlier for repositories they push to.
- Changed self-hosted runners to set both `CLAUDE_RUNNER_SESSION_UUID` and `CLAUDE_CODE_REMOTE_SESSION_UUID` for sessions and their `checkout`, `post-session`, and `spawn-runner` hooks.
- Changed `/list-agents` to show its output only to you. Claude can still look up sessions when needed.
- Changed `/bug` to require an explicit Yes or No before sending a report or opening GitHub, and fixed the cancellation message after a report was sent.
- Changed `/chrome` and the Claude in Chrome welcome screen to explain that Claude Code asks before site actions unless your permission mode or a `/permissions` rule answers.
- Changed terminal subagent progress summaries on the Anthropic API to use the default small, fast model and shorter notes, including with telemetry off.
- Added `/status` and `claude doctor` notices when an OpenTelemetry exporter has no endpoint and would likely lose data, and a gateway startup warning for invalid `maxEffortLevel` values.
- Added a warning when a session that skips permission prompts sends a message a cloud session may hold and drop. `claude -p` text mode reports held or dropped messages on stderr and explains how to allow delivery.
- Added a self-hosted runner startup warning for a host `settings.json` default permission mode that sessions ignore.
- Added orchestrator `/metrics` series `claude_code_self_hosted_orchestrator_session_queue_wait_by_reason_seconds` and `claude_code_self_hosted_orchestrator_sessions_given_up_total` to distinguish reasons for queueing and causes of failed runner starts.
- Improved resume speed for large sessions, memory use when resuming image-heavy sessions, and responsiveness in long headless and embedded sessions running slow tools.
- Improved managed plugin startup in headless and embedded sessions. Standalone Git plugins can be fetched in the background for a later session, and Git marketplace plugins load sooner on fresh machines at the cost of up to 30 seconds before a short run exits.
- Improved Code Mode prompt caching and MCP discovery. Claude is told which servers are connecting and when the list changes, and tool descriptions use fewer tokens.
- Improved Code Mode edits and failure recovery. No-op edits let scripts continue, failed edits show the closest match, and Claude is told which calls were still running and whether a failing command’s output was truncated.
- Improved Windows Code Mode guidance about Git Bash shell syntax and PowerShell aliases that shadow functions.
- Improved cross-session discovery and replies. Claude explains when Remote Control is off, when a cloud session can reply, and how to retrieve its result. Newly started sessions and titles containing `@` can now be addressed.
- Improved computer-use approvals with per-app access levels and clearer warnings, and artifact sharing answers with fresh checks of folder access and ownership.
- Improved concurrent in-process teammate startup to avoid lock contention. Reserved teammate names and names shaped like session or agent IDs are now rejected.
- Improved self-hosted runner resumes by checking whether earlier work is still on disk and telling Claude which repositories are missing and why.
- Fixed zsh commands such as `echo ====` and `[ a == b ]` failing on words beginning with `=`. zsh’s `=cmd` path expansion is now disabled for these shell commands.
- Fixed automatic compaction to rebuild the system prompt as `/compact` does, and fixed resumed cloud sessions losing compacted summaries or recent messages after a late save.
- Fixed scheduled-task saves so an unreadable `.claude/scheduled_tasks.json` is left alone and a malformed task entry survives when other tasks are saved.
- Fixed spinner and subagent token counts through retries, non-streamed replies, and thinking. Running out of usage credits mid-response now reports the credit limit.
- Fixed auto mode with `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` on gateways that reject beta headers, and fixed `CLAUDE_STREAM_IDLE_TIMEOUT_MS` failing to extend the five-minute idle limit on gateways, custom URLs, and cloud providers.
- Fixed missing MCP tools whose schemas start with `anyOf`, `oneOf`, or `allOf` on third-party providers or with telemetry or feature flags off. Invalid tools are skipped with an explanation instead of breaking requests.
- Fixed some third-party Claude Desktop sessions ending permanently on `Prompt is too long` after large tool results. Fixed a 2.1.327 regression where a rejected progress summary disabled effort for its subagent’s model on Bedrock, Agent Platform, or Foundry.
- Fixed Code Mode scripts timing out after ten minutes at an unanswered permission prompt, plan approval, or question, and scripts missing an MCP server that connected while the previous script ran.
- Fixed Code Mode resumes to restore background execution in auto and bypass modes from the picker, preserve loaded skills, hook context, and approval notes, and tell Claude when a script was cut off.
- Fixed Code Mode scripts with a leading `{` block or both top-level `await` and `return`, and made a read of an unset variable from a failed script report an error instead of silently using `undefined`.
- Fixed Code Mode dropping small `@`-mentioned file attachments after script access, offering write tools to read-only subagents, starting an unrequested turn after Esc followed by `/model`, and overlooking workflow opt-in and the `/config` size preference.
- Fixed Remote Control repeating disconnect notices or suggesting retries for sessions that cannot reconnect, and losing a pending permission prompt or its answer during a slow restart.
- Fixed cloud sessions restoring a cleared conversation after rewind and `/clear`, and remote sessions dropping tool calls and results after a stream retry followed by worker loss.
- Fixed `/diff`, Remote Control’s Changes pane, and inline edit diffs omitting committed work after switching repositories.
- Fixed Remote Control showing idle embedded sessions as running or omitting agents in long-idle workflows. Interrupting an embedded session now tells Claude its background agents stopped, and an interrupted web search reports cancellation.
- Fixed terminal freezes on long or malformed Markdown and rare screen freezes. Esc is more reliable in prompts, and split pastes or terminal replies stay out of the input box.
- Fixed fullscreen mouse clicks, scrolling, selection and copy, dialog borders during notification bursts, and rapid key entry in Ctrl+R search and the `/theme`, `/config`, and `/plugin` interfaces.
- Fixed Cmd+letter typing into the prompt, Shift+Enter in Konsole, Alt shortcuts on non-Latin kitty keyboard layouts, and incorrect colors inside GNU screen.
- Fixed Linux clipboard hangs and stale or missed image pastes, image paths turning into attachments in `!` commands, and image pastes to background agents becoming long file paths.
- Fixed Ctrl+C exit warnings while the `?` shortcuts list is open, Esc dismissal of the Pro and Max transcript-share question, `/hooks` losing its place, `/export` writing `.txt` for a blank filename, and inconsistent `/exit` and Ctrl+D warnings about running work.
- Fixed `/terminal-setup` replacing Zed’s symlinked `keymap.json`, `/install-github-app` adding a review workflow during an update, and Esc exiting `/login` from the Bedrock access-key step.
- Fixed `/plugin` stale dialogs and navigation after slow saves or removals, lost keyboard focus on `Installed`, repeated Enter toggling several plugins, mismatched plugin toasts, and mid-turn mod reloads.
- Fixed plugin token estimates in `/usage` and `/plugin` with no model selected, and removed the erroneous 2,000-token plugin total cap on 1M-context models.
- Fixed `/goal` colliding with an identically worded Stop hook, agent hook timeouts during compaction, malformed `OTEL_RESOURCE_ATTRIBUTES` entries discarding valid labels, and crashes with negative `FORCE_COLOR` or during secret masking under memory pressure.
- Fixed the Linux Bash sandbox renaming `.git/HEAD` when the branch name contains invalid UTF-8.
- Fixed self-hosted runners stopping all sessions after a malformed HTTP 200 poll response, losing tokens after a clock setback, and deleting refs or commits in retained clones after transient disk failures.
- Fixed self-hosted runner Git access after nested `claude` launches and fetch or push failures where the host sets `http.proactiveAuth`.
- Fixed self-hosted runners to deregister with a reason after failed startup, report failed on-demand starts, honor archive or requeue requests while waiting on a repository lock, and preserve the actual error when checkout output is long.
- Fixed self-hosted sessions recovering from damaged `.claude.json` under `--trust-workspace false` and retaining their task lists across a change of config directory.
- Fixed self-hosted post-session hooks being skipped after short disk stalls. A dead disk can now add up to 25 seconds to shutdown by default.
- Fixed `--correlation-id` reaching `spawn-runner`, and updated the self-hosted runner setup wizard to explain that revoking a key stops sessions running under it.

## Notes

- To keep the previous interactive permission mode on the newly supported providers, set `permissions.defaultMode` to `"default"` or pass `--permission-mode default`. Set `"disableAutoMode": "disable"` to turn off auto mode in plan mode and Bash prompts too.
- Move Code Mode output redaction to `PostToolUse` with `updatedToolOutput`. If you audit refused tool calls, review any managed `PostToolUse` logging before upgrading. `PostToolBatch` covers most such calls but cannot identify them as pre-execution refusals.
- Use `/simplify` for reuse, simplification, and efficiency findings that `/code-review` now omits on most models.
- If a headless nested-agent chain needs more than 10 minutes, raise `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`. Replace zsh `=cmd` with `command -v cmd` when a command needs the resolved executable path.
- On a self-hosted runner, point `--repository-folder` at the real checkout path and review any `claude.ai <name>` connector deny rules before rollout. Use `--use-anthropic-gh true` if you intentionally need the built-in `gh api` where named GitHub tool rules turn it off by default.


Generated by `harness-investigations@a772354-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
