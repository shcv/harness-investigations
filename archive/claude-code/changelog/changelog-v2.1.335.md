# Changelog for version 2.1.335

## Summary

Claude Code adds a side-by-side file viewer in fullscreen, Tab completion for common slash commands, and support for repository plugins and mods in cloud sessions. The published notes also announce `claude mcp add --web` and `/access`, which were already present behind rollout flags in 2.1.334, while the code reveals unannounced changes to self-hosted runner registration and a plugin-only Remote Control mode. Update affected Bitbucket runners before upgrading their users’ CLIs, and check any automation that relies on local MCP servers, bare `/mcp enable` or `/mcp disable`, or PDF page images after a tool call.

## New Features


### Click to view files beside the chat

Click a file path in a reply or tool row to open it beside the conversation. If the path includes a line number, the viewer jumps to that line. This works in the fullscreen terminal UI outside VS Code, in a Git repository, with a terminal at least 110 columns wide.


### Tab completion for slash-command arguments

Press Tab to complete arguments for `/model`, `/effort`, `/mcp`, `/advisor`, `/tui`, and `/color`. In those menus and in `/plugin` and `/config`, Enter runs the text you typed. Use the arrow keys to select a menu row before pressing Enter if you want that row.


### Repository plugins and mods in cloud sessions

Cloud sessions can load plugins and mods from a repository’s `.claude/skills`. Keep hook dependencies inside the plugin folder. A hook that uses `../` to reach outside that folder fails in the cloud and can block shell commands.


### Gateway sign-in over SSH or on headless Linux

Run `/login`, choose your organization’s gateway, and open the identity provider’s sign-in link in a browser you can reach. If the final redirect page fails to load, paste its full address into the waiting `/login` prompt to complete sign-in.


### Continue in Claude Desktop on Linux

Use `/desktop` to continue your current terminal session in Claude Desktop, or start with `claude --desktop`. This requires a graphical Linux desktop and a local terminal. SSH, WSL, and Docker launches are excluded.


### Audit an agent harness for model upgrades

Run `/claude-api harness-audit` in the harness repository to find code written around older model behavior. The audit looks at loop limits, subagent orchestration, context management, injected reminders, and session startup, then proposes changes as a diff.


### Interrupt hooks and dynamic mod hooks

Register an `Interrupt` hook to run when the main conversation’s turn is interrupted. Its JSON input identifies the `source` as `user`, `session`, or `system`, gives a `reason` such as `stop`, `permission_denied`, or `rewind`, and includes `via` when known. The hook runs for notification, and Claude Code ignores its output.

Mods can now call `on()` during `session.start`, including after a fetch or MCP call, to register hooks based on what they learn at startup. The `session.stop` mod event also carries `source` and `via`, so mods can tell who stopped the turn and how the stop arrived.


### Add claude.ai connectors from the terminal [Gradual Rollout]

On a paid claude.ai plan, pass a connector name and public HTTPS URL, then finish connecting it on claude.ai.

```bash
claude mcp add --web notion https://mcp.notion.com/mcp
```

`--web` takes only the name and URL. Team and Enterprise users can use the flow for eligible directory connectors, subject to organization policy. The flag was hidden in 2.1.334 and now appears in help. The `tengu_twinkling_aurora` gate defaults to off in the CLI.


### View account verification programs [Gradual Rollout]

Run `/access` in a local terminal session signed in to claude.ai to see which verification programs your account is enrolled in, such as the Cyber Verification Program. The release announces the command with the same `tengu_rustling_rainbow` gate as 2.1.334. It defaults to off in the CLI.


### Share selected plugin tools through Remote Control [Gradual Rollout]

`claude remote-control --only-plugins <plugin>[,<plugin>]` lets eligible claude.ai chats use selected MCP tools from your machine. It shares those tools only, with no shell, file tools, or full Claude Code sessions. It requires an interactive non-Windows terminal, a plugin from your claude.ai catalog, and account eligibility. The `tengu_violin_luthier` check defaults to off in the CLI.


### Request more usage through your organization [Gradual Rollout]

When your organization supplies a request page, the usage-limit menu can show `Request more usage at` followed by its hostname. You can open the page from the terminal. The `tengu_proud_chipmunk` gate defaults to off.


### Report an unwanted permission prompt [Gradual Rollout]

When a permission prompt shows `report unwanted prompt`, press Ctrl+X then R to report it. The prompt stays open for your approval or denial. This requires product feedback to be allowed and the `tengu_proud_wren` gate, which defaults to off.

## In Development


### Approval for network actions after reading past chats

The cloud worker has code to ask for approval before a tool can send data over the network after Claude reads another claude.ai conversation in the same turn. The `bot_protected_tengu_flickering_prism` gate supports counting or enforcing these checks and defaults to off.

## Other Changes

- Changed Enterprise Admin Console policy so turning off `Allow local MCP servers` blocks local MCP servers unless an administrator’s allowlist admits them.
- Changed Bitbucket Cloud source detection so `ssh.bitbucket.org` and `altssh.bitbucket.org` resolve to `bitbucket.org` for cloud sessions, `--teleport`, and OpenTelemetry repository attributes. Updated runners can apply SSH rewrite rules to those normalized sources.
- Changed self-hosted runners using an agent proxy to register through it by default for standard HTTPS API endpoints. Added `--no-agent-proxy-session-tokens` and `SELF_HOSTED_RUNNER_NO_AGENT_PROXY_SESSION_TOKENS=1` for direct registration while session traffic continues through the proxy.
- Changed `/mcp enable` and `/mcp disable` without a server name to open the MCP screen. Use `/mcp enable all` or `/mcp disable all` for a bulk change.
- Changed Read’s extracted PDF page images to be temporary for the tool call and the `PostToolUse` hooks it waits for.
- Changed headless first starts so plugins fetched during startup may load on a later launch or an explicit reload.
- Changed macOS computer use approvals to expire after two hours of inactivity, or 30 minutes for clipboard and system shortcuts, with a 24-hour maximum from approval.
- Changed first-time macOS computer-use enablement in `/mcp` to show a confirmation dialog. Updated computer-use policy to restrict more actions and apps.
- Changed the managed settings approval dialog to stay closed when an organization only enables a plugin.
- Changed Bedrock and Mantle to use the main AWS region when the main model matches the small fast model under another spelling. `ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION` still applies to small fast requests.
- Changed the Telemetry row in `/status` to describe what the session is configured to send to your organization’s collector.
- Documented the existing Windows managed setting `disableWindowsBashCommandSplit` for Pro and Max on 2.1.319 or later. Setting it to `true` keeps Bash command text in one argument for command-line matching tools. Long commands may then fail.
- Added `requiredByOrganization` to `claude plugin list --json` for plugins required by an organization.
- Improved `/claude-api prompt-audit` to flag broad ask-first, always-delegate, and treat-earlier-answers-as-done instructions while preserving stop-early guidance the model needs.
- Updated `/claude-api` reference material for SDK errors, streaming errors, retries, rate-limit headers, and C# exception names. Updated the Managed Agents Bug hunter template to cap concurrency at 20.
- Improved the `Autocompact is thrashing` error to name instruction files such as `CLAUDE.md` when they dominate the context.
- Improved `/usage` so screen readers read each limit percentage once.
- Improved disconnected-host handling so Claude moves on when the host app’s tools are unavailable.
- Improved terminal subagent progress summaries on Bedrock Mantle and Claude Platform on AWS by generating them from shorter notes.
- Improved Git Bash path guidance, failure messages, and working-directory tracking on Windows for Pro and Max. Long Bash commands now arrive whole or fail with an explanation.
- Fixed `/schedule` to list your organization’s self-hosted environments and use them when eligible.
- Fixed self-hosted runners reporting sessions as failed after the service archived or reassigned them. Post-session hooks generally receive `completed` or `interrupted`.
- Fixed cloud, self-hosted, and Remote Control sessions replaying a turn stopped at a permission prompt, and fixed cloud sessions restoring a retried or edited message after a failed request and restart.
- Fixed Remote Control getting stuck on `waiting for input` after an MCP form was interrupted or a link was accepted. Fixed cloud and Remote Control sessions losing their focus view after waking or restarting.
- Fixed the model button in the Claude mobile apps staying on the old model after `/model` in a cloud session.
- Fixed `claude -p` losing a running command’s result from the transcript on SIGTERM, and fixed resumed sessions showing `Background shell command didn't finish` for a Monitor that had already ended.
- Fixed `claude stop` and `claude rm` sometimes doing nothing immediately after the background service died. Fixed `/background` carrying its own command into the continued conversation and a woken background agent losing its task when transcripts were disabled.
- Fixed `/exit` hiding turns made in another terminal or leaving an empty session for `--continue`.
- Fixed `/resume <name>` and `claude --resume <name>` failing to find names with zero-width characters, including some Persian and Hindi text and emoji.
- Fixed simultaneous worktree-agent startup sometimes failing with `failed to read commondir`, and fixed the worktree cleanup prompt deleting new files or commits made while it was open.
- Fixed TaskUpdate reporting a dependency as added when the referenced task did not exist.
- Fixed `/diff` dropping blank lines with `diff.suppressBlankEmpty` enabled, cloud and Remote Control counts missing lines that start with `++` or `--`, and conversation startup including Git color codes with `color.ui=always`.
- Fixed `/code-review` incorrectly warning about `REVIEW.md` when only unaffected folders had one, and fixed `/rewind` attributing a stopped `context: fork` skill’s edits to the preceding prompt.
- Fixed transcripts missing pull requests opened or merged via `gh api`.
- Fixed `forceLoginOrgUUID` rejecting uppercase IDs, `/model` dropping the gateway model list after a null `display_name`, and repository-configured Haiku, Sonnet, or Opus subagent models failing to apply in Claude Desktop’s Code tab.
- Fixed `~/.claude.json` being overwritten with defaults after a drive I/O error or timeout, and fixed `/import` overwriting a `CLAUDE.md` saved in an encoding other than UTF-8.
- Fixed `/config` failing silently when it could not save `Show tips` or `Reduce motion`, and fixed the one-time auto-compact prompt interrupting a history search or menu.
- Fixed `/keybindings`, `/plan open`, and Ctrl+G to report a missing editor. Fixed `/terminal-setup` to accept trailing commas in VS Code’s `settings.json`.
- Fixed `/insights` report links on Windows and paths with spaces, `/setup-vertex` reading home-relative Windows paths such as `~\keys\key.json`, and Claude in Chrome connecting from non-ASCII Windows installation paths.
- Fixed dropped images with apostrophes in their names being pasted as paths in terminals that quote dropped files.
- Fixed MCP forms rejecting an optional text field that was filled and then cleared, and fixed five-minute OAuth access tokens refreshing on every call. Short-lived tokens now last for half their lifetime before proactive refresh.
- Fixed `/context` listing MCP tools as deferred after the endpoint refused tool search.
- Fixed `claude plugin list` showing the wrong state for managed plugins and `claude plugin marketplace add --claudeai` failing right after first sign-in.
- Fixed messages from IDE extensions and Claude Desktop waiting behind unanswered plugin questions or panes. Fixed mod toasts hiding warnings outside fullscreen, `placement: "full"` panes docking after a long wait, and Ctrl+X then Ctrl+A claiming to hide a panel when none was open.
- Fixed macOS sandboxed zsh printing `nice(5) failed: operation not permitted` for background jobs, and fixed sandboxed Git HTTPS requests failing when `NODE_EXTRA_CA_CERTS` contains blank lines.
- Fixed macOS computer use requiring a restart after Accessibility was granted and leaving the terminal behind the operated app at the end of a turn.
- Fixed `/design-sync` and Artifact updates overwriting a teammate’s newer edits after compaction and resume. Fixed `/design-sync` failing with `no design system` on large design systems shared outside the organization.
- Fixed the Artifact tool’s error for inaccessible cross-organization data and preserved edits to built-in styles or the `<body>` tag when republishing a page after restoring its missing source.
- Fixed chart parsing for headerless first rows, malformed durations, abbreviated currency values such as `$1.2bn`, and malformed or underflowing numbers such as `(7` and `1e-400`.
- Fixed syntax highlighting before `${` in some CSS template literals and inline code formatting when a tilde immediately precedes the opening backtick.

## Notes

- Update self-hosted runners before upgrading clients if `--git-ssh-rewrite` lists only `ssh.bitbucket.org` or `altssh.bitbucket.org`. Older runners can fall back to HTTPS for normalized sources. Verify that the SSH key can access the `bitbucket.org` repositories covered by the rewrite.
- If a runner’s agent proxy does not support proxy session tokens, use `--no-agent-proxy-session-tokens` for direct registration. When running through the proxy by default, check that it is reachable at startup and that it trusts the runner’s connection.
- If Enterprise policy blocks a local MCP server you need, ask an administrator to add it to the allowlist. For cloud plugins, move any shell-hook dependencies reached through `../` into the plugin folder.
- Update scripts that toggle all MCP servers to pass `all` explicitly. Copy any extracted PDF page images you need later while the Read call or its `PostToolUse` hook is still running.


Generated by `harness-investigations@a772354-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
