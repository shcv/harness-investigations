# Changelog for version 2.1.329

## Summary

This release expands `/tasks` into a more complete session dashboard, makes Code Mode work in more configurations, and fixes substantial reliability, memory, authentication, and terminal-interface problems. The code also adds organization-managed gateway sign-in, MCP-backed WebFetch routing, and gated first-session onboarding that are not described in the published notes. Existing setups should review the changes to saved schedules, Code Mode hook failures, gateway output-token limits, and self-hosted repository paths.

## New Features


### A More Complete `/tasks` Dashboard

`/tasks` now includes the current session’s scheduled tasks, `/loop` wakeups, goal, and conversation forks alongside background work. Select an item and press `x` to stop it after confirmation.

The `/tasks` header and the footer’s background count now use the same total, covering shells, monitors, MCP calls, agents, workflows, and scheduled tasks.


### Code Mode Works in More Configurations

Code Mode can now operate with OpenTelemetry events and metrics enabled. Tool calls made inside scripts emit their own events; OpenTelemetry tracing still prevents Code Mode from starting.

Disabling telemetry, nonessential traffic, or feature flags no longer automatically prevents Code Mode from starting. Mods that expose only a subset of tools also no longer silently disable it; administrators who require Code Mode to remain off should use managed settings.

Script execution is substantially more reliable:

- Scripts may declare their own `log`, `preview`, or `sleep` bindings.
- Tools that take no arguments can be called without a missing-parameter error.
- The `tools` interface remains usable with more than 4,096 tools.
- A declaration such as `let x;` no longer inherits a value from an earlier script.
- Foreground scripts honor an MCP tool’s request to end the turn.
- Most MCP calls that exceed two minutes now remain awaited for up to ten minutes, rather than returning a “moved to the background” message as tool data.
- Time spent waiting for an MCP form, link prompt, or always-ask permission prompt no longer consumes the script’s ten-minute execution allowance.
- Starting a subagent provides the same guidance about waiting for it as outside Code Mode.


### Clearer Trust, Hook, and Connection Diagnostics

The folder trust dialog now identifies where the folder’s hooks are declared, making it easier to understand what trusting a project will allow to run.

Additional diagnostics make managed configurations easier to troubleshoot:

- Conversations in Claude Desktop and other non-interactive hosts show a warning when managed hooks cannot be loaded.
- A remote HTTP MCP server’s page in `/mcp` includes a `Server message` row containing its JSON-RPC connection-refusal message.
- `/status` includes a `Marketplace auto-update` row naming managed marketplaces excluded from automatic updates and explaining why.


### Organization-Managed Gateway Sign-In

Organizations can configure gateway authentication through their identity provider. When the organization and computer settings provide a compatible connection, users can authenticate through `/login` or the new terminal option:

```bash
claude auth login --organization-gateway
```

This is an organization-configured sign-in path, not a replacement for an ordinary claude.ai subscription login.

- The command requires an interactive terminal and opens a browser after confirmation.
- It cannot be combined with another sign-in option.
- Missing organization settings or an unavailable identity-provider connection produce an explanation rather than starting an unusable login.
- Applying an organization sign-in requires a new Claude Code session; the login flow provides restart guidance.
- Cloud sessions still require a claude.ai login and are unavailable under an organization-only sign-in.


### Route WebFetch Through an Organization’s MCP Tool

A new `CLAUDE_CODE_WEBFETCH_MCP_TOOL` environment variable lets a configured session route WebFetch through a designated MCP server and tool instead of fetching pages directly.

For an integration configured with the corresponding server and tool:

```bash
export CLAUDE_CODE_WEBFETCH_MCP_TOOL='{"server":"company-fetch","tool":"fetch"}'
claude
```

The designated MCP tool is hidden from Claude’s ordinary tool list because WebFetch invokes it under WebFetch’s permission rules. If that tool is unavailable, WebFetch reports that the organization’s fetch tool is not connected rather than falling back to a direct fetch.

This requires a compatible, connected MCP fetch tool; setting the variable alone does not provide one.


### First-Session Workstyle Choices [Gradual Rollout]

Eligible new Enterprise users can receive two setup questions: their experience with AI coding tools and how they want Claude to work with them initially.

The available workstyles are:

- `Let Claude work on its own`
- `Check in on bigger changes`
- `Review each step`

These choices influence Claude’s initial explanations and check-ins. After five sessions, a notice offers to keep the extra check-ins or explanations; otherwise, they taper off. `/config` can turn this assistance off, with a warning that it cannot be turned on again.

This is controlled by organization/account eligibility and the `tengu_sharded_magpie` experiment. The code requires an explicit treatment assignment; there is no locally enabled treatment default.

## In Development


### Move the Current Session to the Cloud by Restarting

A new `/teleport` path is being built to move the current conversation into a cloud session by saving it and restarting with its session identity, rather than simply continuing a separate cloud conversation.

The implementation includes confirmation, transcript-saving checks, permission and model handoff, and checks for running turns, queued messages, background work, unsupported settings, and unsent drafts. However, its availability detector unconditionally returns false in this build, so the new `Move this session to the cloud` path is not available.

This is distinct from the existing `/teleport` functionality, which receives fixes in this release.

## Other Changes

- Changed saved schedules so most tasks created by earlier versions must be scheduled again in new signed-in sessions; resuming their original session still runs them.
- Changed `Exit and stop tasks` to permanently cancel the session’s scheduled tasks across resume, except when exiting while Claude is responding.
- Changed Code Mode to allow a tool call when its `PreToolUse` hook errors, matching execution outside Code Mode; hooks that must block on failure need `"onFailure": "block"`.
- Removed the automatic retry introduced in 2.1.326 for a `max_tokens` error; gateways with lower model limits need an explicit `CLAUDE_CODE_MAX_OUTPUT_TOKENS`.
- Changed `Stop` and `SubagentStop` hook data so a Monitor’s script has `type: "monitor"`, not `type: "shell"`, in `background_tasks`.
- Changed some teammate panes to launch through `/bin/sh`, so they may no longer read your usual shell startup files.
- Changed macOS computer use to newer safety rules, which can refuse previously allowed actions or reduce application access, and to time out application launches after 30 seconds.
- Changed gateway startup warnings for an empty `access_control.allow_cidrs` to appear at every start, including a boxed notice in text logs.
- Changed self-hosted clones of the same owner/repository on a second host to use `_repos/clones/<host>/`; existing clones are not moved.
- Changed self-hosted repositories with unusual address-path characters to use a new clone folder, preserving the old clone but no longer applying rules or volumes that name its old path.
- Changed self-hosted `--repository-folder` to accept most locations inside the base folder at `--capacity 1`, reject those locations at higher capacity, and refuse overlaps with another repository’s session.
- Changed `/code-review` without a target, on most models, to review the whole branch against its default branch, preserving the diff across multiple commits.
- Changed explicit pull-request reviews to use `gh pr diff` or explain why the PR cannot be read; PR URLs and `/code-review <pr number> --fix` stop without reviewing if that command fails or is denied.
- Improved auto mode responsiveness in large repositories by checking `git status` less often; commands that discard changes may wait for a working-tree check.
- Improved `/auto-mode-setup` suggestions by considering recent auto mode denials, with each suggested allow rule reviewed before saving.
- Improved auto mode’s handling of short answers such as “yes” when telemetry is disabled, behind an Anthropic API gateway, or on Microsoft Foundry.
- Improved automatic cleanup of old sessions on managed computers.
- Improved `/tui` and other in-place restarts by briefly waiting for an in-progress login refresh instead of unnecessarily signing out.
- Improved memory use during long editing sessions, large MCP-result conversations, idle hosted sessions, and resumes containing screenshots or large tool results.
- Improved Remote Control memory use after compaction or `/clear`, and reduced the wait before Desktop-hosted sessions accept the next message.
- Improved Code Mode responsiveness after thousands of tool calls and stopped retaining large file reads or accumulating memory across background-subagent wakeups.
- Improved Windows startup and first-search performance when the bundled search executable starts slowly.
- Improved cloud startup by retrying failed plugin downloads.
- Fixed `~/.claude.json` being reset to defaults when a network stall or file lock made it unreadable during a save.
- Fixed repeated macOS sign-outs when the Keychain was readable but unwritable; the affected session now explains the problem at expiry without signing out other sessions.
- Changed macOS login renewal to test Keychain writes using a `Claude Code-write-check` item, and fixed `claude doctor` recommending an ineffective Keychain unlock inside a sandbox.
- Fixed managed-settings approval leaving a frozen empty screen while the resume picker, trust dialog, or another setup screen was open.
- Fixed `/model`’s `Default` selection overwriting a saved model with the organization default, and `/status` omitting the plan-mode model behind `opusplan` or `haiku`.
- Fixed `/usage-credits` unnecessarily requesting another Pro or Max login and losing its fallback browser link after eight seconds when a task stopped for credits.
- Fixed `/usage`, `/model`, and the spend-limit menu misreporting exhausted credits, monthly limits, credit-dependent model availability, or the limit amount.
- Fixed `/passes` showing incorrect counts after server errors or offering sharing credits when no guest passes remained.
- Fixed clearing MCP authentication during a token refresh silently signing the server back in.
- Fixed stalled background MCP tasks after slow reconnects by automatically reconnecting most HTTP servers left on an older protocol version.
- Fixed failed MCP tool-list loading being mistaken for a server with no tools, retired client registrations producing misleading login errors, and removed plugin servers remaining connected in headless sessions.
- Fixed Claude Docs connector tools disappearing when another connection at the same address failed, and removed the incorrect `/login` advice in that case.
- Fixed PDFs, images, and Office documents served as `application/octet-stream` being saved as `.bin`; file-type detection now preserves usable extensions.
- Fixed first-attempt file delivery failures on Opus 4.8 and Opus 5.
- Fixed macOS claude.ai-synced plugin hooks intermittently failing with `Plugin directory does not exist` during an active session.
- Fixed new skills, commands, or agents folders being missed when `--add-dir` names the working directory or Claude Code starts in the home folder.
- Fixed prewarmed sessions ignoring project `autoCompactWindow` settings and removed `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` values remaining active.
- Fixed false `Couldn't save this change` warnings when adding permissions or directories from subfolders or worktrees with unreadable or malformed local settings.
- Fixed `/teleport` cloud-session selection replacing the open conversation; it now starts a new session, leaving the previous conversation available through `/resume`.
- Fixed resumed interrupted edits, questions, and plans being labelled `Rejected` or `Declined`, and intact transcripts being described as damaged.
- Fixed headless rewind and fork racing a queued message after a model change, and cloud restarts failing to tell Claude that a background task stopped.
- Fixed stopped background agents continuing to run when stopped during resume, and background shells retaining earlier conversation memory.
- Fixed named teammates ignoring the Agent tool’s `effort` parameter and Remote Control losing changed effort levels after restart, except in sessions that started in Ultracode.
- Fixed Bedrock requests remaining stuck after Stop while waiting for a hung AWS `credential_process` or sign-in call in Desktop-hosted sessions.
- Fixed cloud request failures prompting a network-proxy check that auto mode would then block.
- Fixed `/code-review` requesting permission to check a nonexistent `~/.claude/CLAUDE.md` on most models and displaying `high` for reviews that ran at medium effort.
- Fixed Code Mode losing completed edits and the stopped-command display after Esc or exit, and stopped runaway loops at a memory limit.
- Changed Code Mode to reject requested line ranges over 256 MiB and fixed reads of extremely long lines timing out.
- Fixed `/terminal-setup` corrupting VS Code terminal configuration around block comments or falsely succeeding with an unclosed keybinding string.
- Fixed `/terminal-setup` enabling Option-as-Meta in Terminal.app on macOS 27 and corrected its tips to recommend Shift+Enter.
- Fixed accepted IDE diffs losing the final newline or byte-order mark, and Read or `@`-mentions counting an extra line for newline-terminated files.
- Fixed `/install-github-app` ending sign-in when Esc was pressed twice to clear an incorrect code, and `/team-onboarding` claiming a refused upload was shared.
- Fixed an endlessly printing statusline script freezing the prompt and consuming gigabytes of memory.
- Fixed fullscreen panels, questions, help, history search, task lists, and dialog tables clipping or wrapping incorrectly in small windows.
- Fixed key hints ignoring `keybindings.json`, custom cancel keys failing in `/add-dir`, `/tui` feedback, and save-workflow forms, and workflow-form arrows changing the view behind the form.
- Fixed live `/config` changes not updating autoscroll, the PR badge, autocompaction warnings, or the Ultracode tag, and fixed missing confirmation after changing many settings.
- Fixed fullscreen jump-to-bottom visibility, blank rows after its label changed, PageUp overscroll, missed low-memory redraws, and blank-line corruption in long scrollback code blocks.
- Fixed placeholder prompt suggestions, disappearing prompt characters around combined ANSI styles and highlighting, and truncated piped `claude --help` output.
- Fixed `/rename` and `UserPromptSubmit` titles not propagating from `claude remote-control` to web/mobile, and duplicate Remote Control diff entries for renamed-then-edited files.
- Fixed auto mode unnecessarily requesting approval to remove symlinks pointing outside the working directory or to themselves.
- Fixed Linux `/sandbox` describing `allowUnixSockets` entries as effective permissions when they do not open those sockets on Linux.
- Fixed self-hosted `--push-outcome-on-release` sometimes deleting the remote session branch.
- Fixed self-hosted startup with Git LFS repositories, SSH host aliases, GitHub SSH certificates, and GHE.com SSH users; LFS sessions can start with pointer files and fetch content with `git lfs pull`.
- Fixed self-hosted remote MCP connections failing to recover after timeouts or network errors, and sessions being reported unresponsive while still starting.

## Notes

- Reschedule older durable tasks when starting a new signed-in session, or use `--resume` to return to the session that owns them. Treat `Exit and stop tasks` as cancellation, not suspension.
- If a hook enforces a mandatory check, explicitly set `"onFailure": "block"` on the relevant command, HTTP, or MCP tool hook. Do not rely on a hook execution error to block a Code Mode call.
- Behind a gateway with a lower output-token ceiling, set the limit explicitly before starting Claude Code:

  ```bash
  export CLAUDE_CODE_MAX_OUTPUT_TOKENS=8192
  claude
  ```

  Replace `8192` with the actual model or gateway limit.

- Update hook consumers that classify `background_tasks` to recognize `monitor`. Move essential teammate-shell initialization out of shell-specific startup files if a pane now starts through `/bin/sh`.
- For self-hosted runners, review repository-specific permission rules and volume mounts after clone-path changes, and check `--repository-folder` against the configured capacity.
- An empty gateway `access_control.allow_cidrs` remains a security warning, not a safe public-access configuration: do not expose that gateway to the public internet.


Generated by `harness-investigations@b04e0c1-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
