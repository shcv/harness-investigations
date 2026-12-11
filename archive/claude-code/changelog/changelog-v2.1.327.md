# Changelog for version 2.1.327

## Summary

Claude Code can now diagnose broken setup files in `/status`, read MCP server JSON from stdin, and ask before `/install-github-app` changes a repository. This release also tightens shell, worktree, and artifact approvals, protects existing exports, and starts some Bash startup files before the first command is approved. Changes absent from the published notes include opt-in model access for nested Claude Code on self-hosted runners and the removal of the bundled Claude Test plugin.

## New Features


### Setup diagnostics in `/status` and `/config`

Run `/status` to find broken agent, skill, command, and output style files, keybinding errors, an unavailable sandbox, ignored permission settings, and hook matchers that never match. `/config` identifies settings overridden elsewhere, and a failed settings save now shows a warning under the prompt.


### Add an MCP server from stdin

Use `-` as the JSON argument to keep server configuration, including any embedded tokens, out of the command-line arguments.

```bash
claude mcp add-json my-server - < server.json
```

Run this from a terminal outside a Claude Code session. Stdin accepts up to 1 MiB of JSON, and `--scope` still selects `local`, `user`, or `project`.


### Billing groups and managed settings for gateways

On a Claude apps gateway configured with `admin.billing_group_tag`, set `attributionProject` to the billing group you want the session to report. The gateway must advertise its tag name in the token’s `billing_group_tag` claim.

Managed settings that already set `CLAUDE_CODE_GATEWAY_HINT_HEADERS=1` now also send `x-claude-code-managed-settings-checksum` with the gateway hints. Existing deployments with the setting enabled pick up the header on upgrade.


### Nested Claude Code on self-hosted runners

Runner operators can opt in to let commands inside a session start their own `claude -p` and make model calls billed to the session owner. The runner attaches the credential through a private socket and requires a model allowlist.

```bash
claude self-hosted-runner --nested-model-access \
  --nested-model-allow '<model-id>' --nested-model-call-budget 200
```

The per-session budget defaults to 200 requests and caps request count. The option is off by default, is unavailable with a session proxy or `ANTHROPIC_UNIX_SOCKET`, and is withheld from sessions covered by HIPAA, server-managed settings, or governed Git.


### Local files in Microsoft 365 connector uploads [Gradual Rollout]

The Microsoft 365 connector can take a reference to a local file when Claude uploads or updates a file in SharePoint or OneDrive. Eligible uploads accept files up to 4 MB. The `tengu_curried_forest` gate defaults to off, and organization policy must also allow file references.


### Automatic context window adjustment [Gradual Rollout]

In eligible local sessions with a reduced auto-compaction window, Claude Code can raise the window for the current conversation when instructions, tools, and other content carried on every request would otherwise trigger compaction too early. A notice can point you to `/context` for the reason. This requires the offer arm of `tengu_binary_music`, with the adjustment itself controlled by `tengu_nested_kite`, which defaults to on within that arm.

## In Development


### Compare a cloud turn from the same starting point

Cloud worker code can capture the inputs to a turn’s first model request so a service can fork a comparison from that point. The worker protocol is present, and `tengu_sable_ledger` gates input capture with a default of off. The CLI exposes no command for this flow.

## Other Changes

- Removed the bundled Claude Test plugin and its `/claude-test` command. Background cleanup can remove eligible legacy plugin data.
- Changed `/install-github-app` to confirm before changing a repository. The repository, secret, and API key steps now use standard lists and show clearer progress and errors.
- Changed `/export` to ask before overwriting. `/export <name>` preserves an existing file and directs you to `/export` to confirm an overwrite.
- Changed `ExitWorktree` to ask before removing a worktree that may contain unsaved work. Unattended and `dontAsk` sessions can refuse the removal unless it is authorized.
- Changed project-scoped `claude mcp add` to refuse a flat `.mcp.json`. Project-scoped `add` and `remove` now preserve unrelated keys such as `$schema` and `servers`.
- Changed working-directory and symlink checks to ask about or refuse more paths. With `permissions.blockReadsOutsideWorkingDirectories`, Bash can prompt more often in auto and bypass modes, and more commands that reference a path covered by a Read or Edit deny rule are refused.
- Changed relative `--add-dir` handling with `--worktree` to resolve sibling directories from the launch folder. Some ancestor paths, such as `..`, leave only the worktree available to the sandbox and background session.
- Changed auto mode to check more broad package-runner rules, including `Bash(pnpm dlx *)` and path-qualified npm rules. Its fallback notice now says a future release will prompt or deny where it currently uses a billed classifier.
- Changed Bash to refuse commands whose variable expansions exceed the permission check’s limit, and PowerShell to require additional approval for `Get-Module` in more cases.
- Changed resumed subagents to retain their initial model and follow the session’s current permissions when a sibling wakes them. The first subagent on a model waits up to 1.5 seconds for model settings, or 10 seconds in `claude -p`.
- Changed restarted background subagents and automatically started turns to wait for plugins. Launch prompts from sessions started by another Claude Code session are now usually omitted from prompt history.
- Changed artifact approval in organizations requiring approval for every new artifact. Plugin-only approval can be refused, unattended sessions fail promptly, and `don't ask again` is unavailable in subagents and after some system-initiated turns. Running sessions honor settings that turn Artifacts off.
- Changed `claude plugin eval` to enforce deny rules despite a plugin permission hook and report calls the hook tried to allow. Code Mode can start with mods that hook tool calls, subject to managed settings.
- Changed Claude in Chrome to refuse uploads of some credential files. Attach those files yourself if you intend to send them.
- Changed Anthropic-hosted cloud sessions to ignore more repository settings that affect flags and plugin delivery. A repository’s `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` can now suppress telemetry only.
- Changed MCP logs to record elicitation modes, actions, and field names while omitting full request contents and hook answers.
- Changed most permission prompts to stop at `No` when navigating past the last option. `/sandbox`, most `/config` value lists, and MCP server actions use arrow keys and Enter outside screen reader mode.
- Changed most prompts to briefly ignore answers other than Esc after `fg`. First-run terminal setup is skipped in remote VS Code, Cursor, and Devin Desktop sessions.
- Changed pre-started background sessions to be discarded in more cases after an account change. A workflow paused at a usage limit stays paused after signing in as someone else until you send a prompt or restore the earlier login.
- Added `/tui classic` for the non-fullscreen renderer. `/tui default` remains an alias. Fullscreen text selection now omits the glyphs that mark system, thinking, and inbound messages.
- Improved first-command Bash latency by letting shell startup files run early in eligible sessions, even if the command is later refused. Set `CLAUDE_CODE_DISABLE_SHELL_HEAD_START=1` to disable this.
- Improved Windows startup by checking standard PowerShell install locations concurrently, preferring System32’s `powershell.exe` over PATH, and launching Git for Windows directly. PowerShell tool calls can also run faster.
- Improved startup in `claude -p` by running fewer Git commands and continuing after 10 seconds if the model-settings fetch stalls.
- Improved Bash diff previews in auto and bypass modes and listed binary, oversized, or excess files by name. Rejected large writes now show a short preview.
- Improved shell permission feedback when a sandbox exemption cannot be used or a harmless command needs simpler syntax. Deep missing-path checks and masking secrets in very long text are faster.
- Improved commit guidance on newer models and in PowerShell so Claude is told to leave likely secrets out of commits.
- Improved long replies on unrecognized models by retrying at up to 128,000 output tokens after a 32,000-token cutoff. Subagent replies that hit their limit twice are more likely to return a shorter full answer or identify themselves as partial.
- Improved completed-agent reminders after compaction by suggesting `SendMessage` when the output file is unreadable. Subagent progress summaries on Bedrock, Vertex AI, and Microsoft Foundry use shorter notes to reduce token use.
- Improved transcript recovery by retrying a short read once and warning when earlier messages could not be loaded. Transcript search now finds text in edits and writes.
- Improved the Artifact tool to read an uploaded file from the address shown on the artifact page and ignore unused `prompt`, `limit`, or `label` arguments where appropriate.
- Improved `/mcp` with a consistent server layout, `Back` actions, and guidance for newly added or declined servers. `/mcp` and `/plugin` remember the selected tool when returning from its details.
- Improved `/plugin` by explaining which settings and saved data marketplace removal deletes and showing errors for the marketplace you opened. Improved `/desktop` by using a standard list for the download prompt.
- Improved narrow-terminal layouts, including `/status`, forms, and detail screens. `/model` and `/effort` fit at about 40 columns.
- Improved the warning when an API key and Anthropic profile are both configured by naming the active credential and explaining how to switch.
- Improved large PNG reads and the quality of the JPEG sent to the model when conversion is needed.
- Fixed Remote Control shutdown in worktree mode deleting a running session’s ignored files, such as `.env`. Fixed runner startup with `--use-anthropic-git-proxy` deleting a non-empty directory named by `GIT_CONFIG_GLOBAL`.
- Fixed cloud and runner sessions acting on approval received after Stop, losing post-Stop messages across a restart and crash, or restoring stale tasks after `/clear`.
- Fixed transcript loss after a duplicate message UUID in headless mode, an empty reply, or a killed command. A second crash or move to the background no longer resurrects the rewound prompt in the affected cases.
- Fixed compaction losing a tool call and its result immediately after an output-limit cutoff. Fixed Edit forgetting unchanged files outside the project that Claude read in full before compaction.
- Fixed background agents using the wrong model, effort, or compaction limit after resuming or running as a teammate. Fixed missing completion and follow-up notices, redundant auto-mode wake-ups, misleading running status while waiting for permission, and raw task notices appearing as prompts.
- Fixed cross-session messages marked `later` entering the active turn, delivery errors misreporting timeouts or rate limits as stale addresses, and cloud sessions silently dropping messages blocked by `UserPromptSubmit`.
- Fixed missing hook errors for background `SubagentStop`, `/clear` and `/resume` `SessionEnd`, and fullscreen `CwdChanged` and `FileChanged`. Fixed misleading Stop hook errors, focus view hiding finished replies, duplicate managed `PostToolUse` output, and `/hooks` omitting `--settings` hooks or listing nonexistent fields.
- Fixed permission parsing for some `--disallowedTools` rules containing parentheses and auto-mode matching for PowerShell wildcard rules with `.\` script paths. Concurrent Code Mode scripts retain their own auto-mode approvals.
- Fixed nested CLI launches with their own token inheriting the parent session’s `CLAUDE_CODE_OAUTH_SCOPES`. Self-hosted runner scripts and hooks also stop inheriting the parent’s rate-limit retry behavior.
- Fixed headless startup with bare `host:port` in `https_proxy` or `HTTPS_PROXY`, Linux startup restarts returning to the shell, false crash reports when Linux blocks self-signalling, and transient memory or display failures freezing the terminal.
- Fixed cloud session network proxies being overwhelmed by thousands of open connections. Remote HTTPS MCP servers reached by hostname now generally retry in the background for about a day.
- Fixed mod calls to `$.model.complete` and `$.model.classify` hanging at usage limits. They now return the API error immediately.
- Fixed stalls caused by malformed compaction replies, long WebFetch URLs, and prompts with thousands of `@` mentions. WebFetch rejects URLs over 2,000 characters before prompting, and only the first 100 mentions are looked up as files.
- Fixed Grep pagination by sorting content and count results by file path. Read now skips unknown notebook output types and reports the real size of oversized files. NotebookEdit preserves the final newline.
- Fixed artifact publishing when only a source file’s timestamp changed and when a scheduled task or SDK host supplied a required approval. `/artifacts` retries failed pages and warns if the list is incomplete.
- Fixed `--agents` definitions being lost during plugin reload and plugin agents being dropped by the `--resume` picker. Long `ListAgents` results now come in pages.
- Fixed `/model` showing the wrong choices with a project LLM gateway, `/statusline` ignoring `CLAUDE_CONFIG_DIR`, and `claudeMdExcludes` mismatching Windows drive-letter case.
- Fixed `claude agents` and `claude rm` mistaking a worktree file named `HEAD` for unpushed commits. Resumed sessions with very large connector permission lists also run faster.
- Fixed `/teleport` failing silently and Enter dismissing its load error. Fixed `/rewind` failing silently on unrestored files and exit failing to report a kept worktree.
- Fixed accidental actions after a usage-limit menu, a click followed by Enter in `/plugin`, and a second `x` in `/tasks`. Fixed plugin search crashing during rapid typing, ignored Esc on new permission prompts, and ignored keys in lists that load late.
- Fixed `/autofix-pr` Esc to close immediately and report a failed cloud stop with a link. The spend limit menu now reports server refusals, and most spend caps no longer suggest resending.
- Fixed terminal cleanup when quitting around the trust prompt or fullscreen agents view, shell flashes when opening that view, and some Ghostty, tmux, Windows Terminal, VTE, and 16-color display issues.
- Fixed duplicate skills in the slash menu, pasted images disappearing after a leading file path, transcript search skipping matches or losing its starting position, vertical movement losing the cursor column, and shell Tab completion offering filenames where a command goes.
- Fixed resume lists clipping a session or scrolling the selection out of view, MCP questions clipping long text, pasted text overflowing fields without a cue, doubled dividers, colored output inflating `+N lines`, and transcript help hiding its exit key.
- Fixed Ctrl+C twice failing to close `/chrome` from its browser list, early numeric input disrupting screen-reader plan approval, and dialogs showing the old external-editor shortcut after rebinding.
- Fixed design work trying to open absent token files, Console-only sign-in errors pointing to a Claude subscription, and `/config` misreporting a completed theme change as a dismissal.

## Notes

- Move flat project MCP server entries under `"mcpServers"` before using `claude mcp add --scope project`. Keep metadata such as `$schema` at the top level.
- Set `CLAUDE_CODE_DISABLE_SHELL_HEAD_START=1` if your shell startup files must wait until the first Bash command is approved. For worktree scripts that depend on an added directory, pass its absolute path when the relative path is ambiguous.
- Set `CLAUDE_CODE_OAUTH_SCOPES` explicitly for nested commands that use their own token and require scopes. Mods using `$.model.complete` or `$.model.classify` should handle the API’s usage-limit error.
- If you used the bundled `/claude-test`, check whether your test workflow depends on that plugin before upgrading. Preserve any legacy plugin data you still need before the new version’s background cleanup runs.


Generated by `harness-investigations@3208d7e-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
