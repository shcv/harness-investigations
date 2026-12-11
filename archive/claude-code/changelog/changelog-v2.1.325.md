# Changelog for version 2.1.325

## Summary

Sandboxed Bash now follows the normal permission flow by default, and scheduled skills and read-only Git commands outside trusted repositories can require approval. The published notes also cover a zstd security fix, better recovery for resumed sessions, and MCP tasks whose questions you can answer later. The bundle comparison shows one removal absent from the published notes: the animated-backdrop commands `/custom-theme` and `/fireworks` are gone from the Claude Code surfaces that previously offered them.

## Other Changes

- Changed sandboxed Bash to follow normal permission rules by default, including when managed settings enable the sandbox. Set `sandbox.autoAllowBashIfSandboxed` to `true` to keep automatic approval.
- Changed read-only Git commands to ask before running in an untrusted repository outside the project. Use `--add-dir` to trust that repository for the session.
- Changed scheduled tasks and `/loop` to ask before running skills that declare `allowed-tools` or hooks. An explicit `Skill(name)` allow rule permits unattended runs.
- Changed `Always allow` in Desktop, IDE, and SDK hosts to offer a rule by itself only when that rule would cover the next run. Scheduled tasks may now pause for approval.
- Changed sandboxed Bash to protect `.claude` settings, skills, agents, commands, and hooks in added directories. Fixed gaps in protection for worktree settings and hooks, shared Git directories, and the updater download folder.
- Changed isolated worktree sessions and agents to refuse `git bisect run`, `git maintenance register`, `git maintenance start`, and Scalar setup commands. `EnterWorktree` also refuses `WorktreeCreate` hook paths that traverse a symlink inside the project.
- Changed headless `-p` and SDK runs in container-mounted worktrees or submodules to require folder trust before applying allow rules from `.claude/settings.local.json`.
- Changed plugin loading to skip unsafe paths and links, with `claude plugin validate` reporting them. Nested `.claude/skills` in a `--plugin-dir` plugin now load when the session starts in the plugin folder.
- Changed eligible remote marketplace plugins declared and enabled by managed settings to count as organization plugins when listed in `prependPlugins` or `appendPlugins`. `pluginDigests` is deprecated and ignored.
- Changed marketplace `ref` to accept the full ID of a commit reachable from a branch or tag. Earlier clients cannot load a marketplace pinned this way.
- Changed `.mcpb` and `.dxt` bundles to unpack under the plugins directory, allowing read-only plugin folders. URL-based bundles download again once.
- Changed marketplace and plugin downloads to use a CONNECT tunnel when `ALL_PROXY` is the only proxy configured. Downloads fail if that proxy refuses CONNECT.
- Changed `/resume` and `/teleport` to disconnect Remote Control first if the session has a share link or Claude Code cannot check its link status.
- Changed hosted Claude Code, scheduled cloud tasks, and Cowork cloud sessions to start with `sandbox.failIfUnavailable` set. The hosted container provides session isolation and has no command sandbox.
- Changed self-hosted runners to refuse symlinked session or repository paths, with an exception for checkouts made by a `checkout` hook. Remote requests for settings, permissions, hooks, or status may return less information or be refused.
- Changed `/login` to ask before changing privacy settings. Changed an uncached `claude -p` run to wait for account data before sending its first request.
- Changed `CLAUDE_CODE_MAX_CONTEXT_TOKENS` to cover unrecognized model IDs beginning with `claude-`, such as `claude-sonnet-latest`.
- Changed `/cost`, `$.session.usage()`, `--max-budget-usd`, and usage metrics to count a mod’s `$.model.complete` and `$.model.classify` calls.
- Changed sandbox helpers to run without Claude Code sign-in tokens or API keys. Ripgrep, local Git, and sandbox helpers now also run without the mTLS client key passphrase.
- Changed tmux and iTerm2 teammates and sessions opened with Left Arrow in the agents view to start in the session’s folder, independent of the shell’s latest `cd`.
- Changed terminal prompt suggestions to refresh less often after eight consecutive background or scheduled turns, until you press a key or return to the terminal. Claude also gets clearer instructions to keep files you’ll need outside its temporary scratchpad.
- Removed the bundled `/custom-theme` and `/fireworks` commands, along with their animated backdrops and automatic fireworks. The terminal color-theme command `/theme` is still available.
- Removed the suggestion to ask an administrator to raise the limit from cloud and Remote Control spend-limit and shared-budget errors.
- Added a notebook spinner tip in VS Code and similar integrated terminals after Claude reads or edits a notebook. Re-run the affected cell and its dependents to regenerate cleared output.
- Added `/rewind` and `/clear` recovery guidance below organization policy errors, and a message to Claude when a sandboxed checkout, stash, or autostash pull cannot update protected files.
- Improved background MCP questions. Esc defers the question without sending an answer, Enter in `/tasks` reopens it, and new questions wait for you to send or clear your draft. The spinner and timer continue, and Claude can point you to `/tasks` when input is needed.
- Improved `claude remote-control` for service managers. It exits with status `4` when it stops on its own, `69` when registration fails, and `0` for a completed single-session run.
- Improved subagents cut off by the output limit by asking them to regenerate a shorter complete answer. Fixed explicit subagent model selection in `opusplan` and `haiku`, file-read and MCP-result sizing for subagent models, and permission mode reverting after a subagent plan approval.
- Improved sign-in diagnostics for `claude --desktop` and background sessions. Valid Anthropic profile and keyless Console tokens can also be read at startup without waiting for the credentials lock.
- Improved plugin install and marketplace prompts to explain that plugins can run code with access to files and the shell. Private marketplace HTTPS errors now explain that Git terminal prompts and askpass helpers are disabled.
- Improved `/voice` microphone selection guidance on macOS and Windows, and explained when managed, `--settings`, project, or local settings prevent a voice-mode change.
- Improved the bundled dataviz skill’s advice for static part-to-whole charts and naturally ordered categories. Extended the account-email check to scripts, file writes, web fetches, and MCP calls that try to use your email as a client identity.
- Fixed a security issue in zstd response decoding.
- Fixed Bash permission handling for some compound commands and cases where an allow rule matched the wrong executable. Relative deny and ask rules remain tied to the project after `cd` and also cover added directories.
- Fixed permission enforcement for mixed-case plugin MCP tool names, approvals received after a runner or Remote Control restart, and cloud connector prompts raised while plugins are loading. Slash-command `allowed-tools` grants no longer carry over to background agents.
- Fixed artifact permissions in cloud sessions, including deny and ask rules, hooks, and approval for externally visible edits, uploads, and publishes. Auto mode approval covers one such change at a time, and Claude can read your own artifact and its data without an unnecessary prompt.
- Fixed managed `strictPluginOnlyCustomization` changes reaching already-running sessions and a committed `.claude/settings.local.json` being mistaken for user-local settings when starting in certain repository subfolders.
- Fixed recent turns disappearing after an unclean exit, focus view hiding your reply behind a scheduled task’s reply, and prompts going missing from background subagents when fullscreen is off.
- Fixed shell commands silently running in the launch directory after the working directory was deleted. Claude Code now reports the failure so the command can be reissued. Approved plan edits fall back to the default plans directory with a warning if `plansDirectory` cannot accept them.
- Fixed context compaction on many third-party gateways and Foundry, invalid rewrites of saved `sonnet[1m]` settings, and `/model` attributing a failed availability check to organization policy.
- Fixed background sessions inheriting the service shell’s API credentials or switching sign-ins unexpectedly. A second Enter in the exit dialog also preserves background work after a refused move.
- Fixed canceled or failed sign-ins replacing an existing Console login or showing browser success. Short Console commands release their credential locks, stray `.oauth_refresh.lock.owner.tmp.*` files no longer accumulate, and `/fast` avoids claiming an organization block when keyless Console sign-in could not check one.
- Fixed Amazon Bedrock token counting to honor managed `allowedProviders`, and AWS `credential_process` and Google Cloud default credentials when `HOME` is missing.
- Fixed MCP reconnection and task recovery after a transient token refresh refusal, connection replacement, or a later reconnect. This restores `mcp_tool` hooks, headless questions, SDK-host tool calls, and background task updates in the affected cases.
- Fixed stale plugin MCP servers surviving a plugin reload and project MCP servers being misclassified, omitted, or left disconnected over WebSocket after a folder move or pre-warmed start. Cloud connectors also avoid false failure reports for Atlassian, Asana, and Sentry when a plugin lists another URL.
- Fixed `/security-review` and skill inline Git commands in bare-repository worktrees, `--separate-git-dir` checkouts, and Android `repo` checkouts. Fixed missing root files in worktree, plugin, and marketplace sparse checkouts on older Git versions.
- Fixed first-run `--worktree` support for plugin `WorktreeCreate` hooks from `CLAUDE_CODE_PLUGIN_SEED_DIR`, repositories added mid-session on multi-repository runners, and `/teleport` stash selection in unusual Git states.
- Fixed Code Mode to honor `EnterWorktree`, handle `~` paths correctly, update `/mcp` after sign-in expiration, deliver text typed with a permission or plan approval, and wait for your next prompt after resuming an interrupted script.
- Fixed wrapped list options and permission prompts, clipped first-run screens, and startup warnings marked as read while off-screen. Welcome headers sanitize control characters and line breaks, and user-only slash commands explain that you must type them at the prompt.
- Fixed `/stats` overcounting active days and `/insights` announcing a report with no qualifying sessions. `/insights` also escapes two previously unescaped values in its HTML.
- Fixed `claude purge` hanging without a terminal and ignoring keyboard input in its picker and `-i` prompts with piped stdin. `claude plugin eval --output-dir ''` now errors, and `claude -p` filters non-styling control sequences from terminal text output.
- Fixed `/feedback` and `/bug` to attach other sessions only when they belong to the signed-in account or organization. Slack app tips now honor organization policy on cloud sessions.
- Fixed OpenTelemetry `user_prompt` events for mid-turn messages and merged queued messages, including image-bearing messages. Mid-turn events carry `delivery.mode: "mid_turn"` and the running turn’s `prompt.id`.
- Fixed brief-mode sessions such as Dispatch sending duplicate replies, completed pull requests leaving sessions marked as waiting for input, and invalid `teammateMode` values being silently skipped. Skipped values now appear at startup, in `claude -p`, and in `claude doctor`.
- Fixed Windows `/resume` matching and project trust when path spelling differs, Windows startup stalls from inaccessible `PATH` entries, and the IDE Quick Launch shortcut label on Windows and Linux.
- Fixed Linux sandbox failures with `bwrap: Can't create file` below an `allowRead` directory nested inside a `denyRead` directory.
- Fixed invalid Agent SDK `applyFlagSettings()` calls to return an error while preserving earlier settings, and Claude Desktop third-party sessions getting stuck on `Stopping` during token renewal once Desktop includes this CLI.
- Added VS Code panel prompt suggestions, accepted with Tab and disabled with `promptSuggestionEnabled: false`, plus keyless Console sign-in and MCP redirect URL entry in SSH, WSL, and container windows.
- Fixed VS Code model picker synchronization after restarts or Remote Control changes, effort levels above the configured cap, sign-in options blocked by `allowedProviders`, MCP safety approval explanations, and managed-settings retry wording.
- Improved VS Code guidance for untrusted folders, blocked execution, and localhost sign-in errors. The marketplace install confirmation now reads `Trust marketplace and continue`.
- Fixed Claude Code on the web truncating MCP tool-search descriptions at 4,096 characters in new cloud sessions. The limit is now 16,384 characters. Fixed Claude Tag to show a plain Slack card for an artifact link when the poster’s sign-in has expired in a workspace their organization does not manage.

## Notes

- To keep the previous sandbox auto-approval behavior, set `"sandbox": { "autoAllowBashIfSandboxed": true }`. If managed settings enable the sandbox, put the setting in the highest-ranking managed source.
- To keep a scheduled skill running unattended, add `Skill(name)` to `permissions.allow`. For external repositories whose read-only Git commands should run without a prompt, pass their directories via `--add-dir`. The `additionalDirectories` setting alone does not grant that trust.
- Update clients before switching a marketplace to a full commit pin. Replace `pluginDigests` with the managed marketplace declaration, plugin enablement, and `prependPlugins` or `appendPlugins` configuration.
- Start Claude Code inside a plugin folder to load its nested `.claude/skills`. Have `WorktreeCreate` hooks print a real path, and use real paths for self-hosted runner session and repository directories.
- Run `/remote-control` again after `/resume` or `/teleport` disconnects a shared session. Service definitions that rely on exit status should account for `4` and `69`.
- The published notes cover some behavior already present in the 2.1.324 snapshot, including the notebook spinner tip. The VS Code extension entries above come from the published notes.


Generated by `harness-investigations@3208d7e-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
