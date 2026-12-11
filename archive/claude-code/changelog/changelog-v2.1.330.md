# Changelog for version 2.1.330

## Summary

This release adds Enterprise Admin Console sign-in, introduces built-in easel charts, and fixes long pauses after compaction, during WebFetch, and in large repositories. Recurring schedules now last up to 30 days, while broader approval checks for destructive `rm` commands and several runner default changes may affect existing setups. Beyond the published notes, the code contains substantial work on local pull-request stewardship, MCP-served skills, and an experiment that switches eligible bypass-permissions sessions to auto mode, all gated off by default.

## New Features


### Enterprise-managed sign-in

Organizations managed through Anthropic’s Enterprise Admin Console can now sign in directly. Claude Code applies the organization’s settings and uses its configured cloud provider or gateway, reducing the configuration each developer needs to manage.

```bash
claude auth login
```


### Start runner sessions in a repository subfolder

Self-hosted runner operators can choose where Claude begins working, useful for monorepos whose application lives below the repository root.

```bash
claude self-hosted-runner --start-dir acme/web=services/api
```

- Repeat `--start-dir` for multiple repository mappings, or use comma-separated mappings in `SELF_HOSTED_RUNNER_START_DIR`.
- The folder must exist inside the repository and cannot pass through a symbolic link.
- Settings, hooks, and MCP servers load from their usual locations.
- The start folder is selected from the first repository listed by the session; an unusable mapping produces a notice and falls back to the usual directory.


### Built-in charts with easel [Gradual Rollout]

Ask Claude to draw charts directly in the transcript. The built-in easel mod also draws automatic charts beneath MCP results containing metrics over time.

Available on Pro and Max, and where enabled on Team and Enterprise, on macOS and Linux. In `/config`, turn off `Auto charts` to keep only explicitly requested charts, or use `Auto charts: servers to skip` to exclude particular MCP servers.

Availability remains controlled by `tengu_joyful_otter`, whose code default is off. Organization policy can block the chart tool, and HIPAA or Zero Data Retention configurations keep it unavailable.

## In Development


### Local pull-request review and stewardship

A substantial implementation of `/ship` and `/steward` is present behind `tengu_ancient_backus`, off by default.

`/ship` is designed to review your changes, fix findings, and then watch the pull request for failing checks, conflicts, and review comments. If no pull request exists, it can commit, push, and open one; public repositories require you to commit first. `/steward` starts the watch without the initial review.

The implementation supports an effort argument, pull-request numbers or URLs, additional bot commenters through `+name`, and `stop` and `terms` arguments. Watches last up to seven days while the session and computer stay running. They use the local GitHub CLI, can push fixes and post comments, and are instructed never to merge the pull request.

This is intended for interactive local sessions. Windows, Remote Control, bypass permissions, and configurations whose hooks or permissions prevent the watch’s checks are excluded.


### Skills served directly by MCP servers

New code discovers skills through the MCP `skills/list` and `skills/get` methods, verifies their contents, and presents approval choices including `Allow once` and `Allow this version`. It also supports loading a server-advertised skill by its address and reading supporting files from that same server.

This path requires MCP protocol revision `2026-07-28` or later, the server’s skills extension, and a compatible model. The main gate, `tengu_wiggly_crystal`, defaults to off; connector and gateway skills have an additional `tengu_encapsulated_sphinx` gate, also off.

Team and Enterprise use additionally requires managed settings to explicitly allow direct MCP skills with `disableDirectMcpSkills: false`. Policy, compliance settings, and session type can still prohibit them. The implementation limits each server to 100 skills and 512 KiB of listing entries.


### Add claude.ai connectors from the terminal

The previously unavailable `claude mcp add --web <name> <url>` path now has a fuller implementation. It opens the claude.ai connector setup flow, checks whether the connector is connected, and explains when an administrator must add it first.

It remains behind `tengu_twinkling_aurora`, off by default. It accepts public HTTPS addresses and rejects addresses that appear to contain credentials. Local configuration remains available through `claude mcp add --transport http`.


### Auto-mode transition for bypass-permissions users

An experiment behind `tengu_glittery_puppy`, with no active configuration by default, can start eligible Pro and Max terminal sessions in auto mode when they requested bypass permissions.

The implementation includes an explanation of the switch, an offer to teach auto mode about the environment, and choices to return to bypass permissions temporarily or keep using it. It excludes unattended runs, resumed sessions, containers, Remote Control, and several other launch configurations.

## Other Changes

- Changed recurring scheduled tasks and `/loop` to last up to 30 days while their session remains running, announce their final run, and retain the original seven-day expiry for existing tasks.
- Changed more `rm` commands targeting the root, home, top-level folders, or working directory to require approval; unattended sessions refuse them.
- Changed `deniedMcpServers` name entries to hide only the named claude.ai connector; blocking every connector at an address now requires an exact URL entry.
- Changed `claude --teleport` in some configurations to print branch-switching commands instead of executing them; `-p` exits 1 until you switch.
- Changed unrecognized model names containing `sonnet` or `haiku` to use the shorter system prompt; `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` restores the full prompt for every model.
- Changed ordinary skills with a `model` setting to leave subagents, forks, compaction, and `/recap` on the session model; `context: fork` skills retain their separate behavior.
- Changed subagent model fallback to carry through to subsequent agents and forks, including the fallback model’s Bedrock region.
- Changed self-hosted runner `spawn-runner` hooks to run concurrently, up to `--hook-concurrency`, which defaults to 4.
- Changed self-hosted runner Bash commands to skip unnecessary file diffs; managed `bashEditDiffEnabled: true` restores every diff.
- Changed checkout-hook exit status 108 to stop a self-hosted session’s startup immediately without trying other runners.
- Changed prompt hooks to accept model aliases such as `haiku` and `sonnet`.
- Changed `/design-sync`’s fallback reference build to use only a Storybook installed in the project.
- Changed subagent progress summaries on Claude apps gateways to use short notes instead of the whole conversation, reducing token usage.
- Added `CLAUDE_CODE_FULL_SIGN_IN_LINK=1` to print the full sign-in URL when the shorter link fails or a script needs its parameters.
- Added `commandPrinted` and `commandFailed` to `claude plugin install --json` results, identifying stderr output and failed, killed, or timed-out install commands.
- Added notices when cloud or self-hosted sessions cannot fetch a plugin marketplace because its repository or submodule is outside the session’s sources, or Anthropic-managed git refuses a plugin repository.
- Added self-hosted runner `/metrics` gauges `claude_code_self_hosted_runner_order_to_registered_seconds` and `claude_code_self_hosted_runner_order_to_first_session_seconds` for work-order startup latency.
- Added support for mods to provide version-control working copies, isolation, status, and cleanup beyond built-in git worktrees.
- Improved sign-in links shown by `/login`, `claude auth login`, and `claude setup-token` to be much shorter.
- Improved guidance for unusable `ANTHROPIC_PROFILE` configurations and sign-ins that the selected profile would prevent Claude Code from using.
- Improved file-diff speed and Windows Grep and Glob performance by avoiding a console host for each local ripgrep search.
- Improved `/config` search to prioritize name prefixes, find Model with `effort`, and find Theme with `dark` or `light`.
- Improved `/resume` to omit sessions where you only opened a screen such as `/model` and then left.
- Improved failed Reconnect actions in `/mcp` and `/plugin` to keep the server page open with the failure or sign-in requirement visible.
- Improved `/mcp` grouping with `Plugin MCPs` and `Other MCPs`, and identification of the supplying plugin on a server’s page.
- Improved `/plugin` in fullscreen mode to show a plugin’s errors first.
- Improved `/ultrareview` cost confirmation on Team and Enterprise to show remaining monthly spend when it is below a typical review’s cost.
- Improved macOS sandbox errors to identify oversized deny lists and explain how to shorten them.
- Improved Windows errors for session folders on drives Claude Code cannot verify, including whether retrying may help.
- Improved Code Mode instructions for viewing images and PDFs, interruption display, and responsiveness after subagent scripts make thousands of tool calls.
- Improved self-hosted runner startup messages when Bedrock or Google Cloud’s Agent Platform rejects the first default model and another is selected.
- Fixed multi-minute freezes immediately after compacting very long conversations.
- Fixed WebFetch freezing sessions on some pages or returning empty results on others, and made fallback summaries respect `/effort` when a gateway rejects the small fast model.
- Fixed `ExitWorktree` and the exit dialog deleting worktrees used by another running Claude Code session.
- Fixed concurrent writes losing user settings, installed-plugin entries, task dependencies, or task metadata.
- Fixed incomplete `~/.claude.json` backups displacing good backups when the disk is full.
- Fixed `--continue` and `--resume` opening empty sessions or failing when the last saved message has a missing or invalid timestamp.
- Fixed the first prompt after at least two minutes of sleep waiting three minutes on a dead connection on Linux and WSL.
- Fixed rejected MCP input schemas causing `JSON schema is invalid` failures and adding many megabytes to session files.
- Fixed Bash delays and missing diffs in slow Linux repositories with large ignored folders, and persistent Windows Bash slowdowns after a slow Git Bash startup without custom startup files.
- Fixed `/rewind` restoring an older file version when queued prompts or stacked skills ran together after a file-changing turn.
- Fixed text and images supplied with permission approval being lost when the approved command or tool failed.
- Fixed @-mentioned MCP resources from claude.ai connectors and plugin servers not attaching to terminal prompts.
- Fixed one subagent finishing shutting down an MCP server still used by other subagents or the main session.
- Fixed Claude in Chrome remaining `not connected` after a temporary connection failure.
- Fixed Bedrock Mantle sessions without an explicit model ignoring a pinned Opus model or continuing to call an unavailable default after announcing fallback.
- Fixed fullscreen mode dropping the rest of your input when a plan arrived.
- Fixed claude.ai connectors with different names disappearing when they share a server URL.
- Fixed Code Mode pausing after scripts read hundreds of files with path-scoped rules or Read deny rules, and fixed built-in chart calls failing from scripts.
- Fixed Code Mode ignoring an MCP tool’s request to end the turn in auto and bypass permissions modes.
- Fixed Code Mode losing earlier thinking and rewriting the prompt cache when a mod added a note after a script loaded a skill.
- Fixed Code Mode failing to restore a script-read file after Esc and `/compact`, and `/context` undercounting system tools before the first reply.
- Fixed stopped background agents restarting or leaving their caller waiting, and background sessions restoring the wrong permission mode after plan approval.
- Fixed Remote Control Stop notices appearing as typed terminal input, and mobile clients hiding Diff or pull-request buttons or showing stopped sessions as working after mid-conversation activation.
- Fixed SessionStart-hook environment variables being lost with `claude -p --continue`.
- Fixed `claude -p` silently exiting 0 when output redirected to a full disk; it now prints an error and exits 1, though full NFS exports may still go undetected.
- Fixed model switches retaining the previous model’s system instructions after `/context`, or causing Claude to answer its attribution reminder and end early; managed PR-attribution reminders remain an exception.
- Fixed Esc failing to cancel a waiting LSP call, and concurrent LSP calls or diagnostics failing while the language server was starting.
- Fixed policy-blocked easel servers producing a warning at every startup; the chart tool remains blocked.
- Fixed `/stats` assigning new activity to UTC days instead of your local time zone.
- Fixed `/ultrareview` reviewing the wrong repository after a shell directory change; it now stops and names both folders.
- Fixed Grep silently reporting no matches for a newline-containing pattern without multiline mode; it now reports the rejected pattern.
- Fixed Read and NotebookEdit rejecting Jupyter notebooks with a byte order mark, and Read page ranges repeating both halves of scanned two-page spreads.
- Fixed link reference definitions disappearing from CLAUDE.md and memory files containing HTML comments.
- Fixed running Monitors retaining the previous conversation in memory.
- Fixed some app-launched sessions on third-party providers failing with `Prompt is too long` when a large PDF followed a long conversation.
- Fixed duplicate agent names resolving according to filesystem search order, and nested agents or forks incorrectly using the plan-mode model under `opusplan` or `haiku`.
- Fixed `claude daemon logs` never exiting inside a git repository when no log file exists.
- Fixed Markdown losing characters after bold or italic text when a backslash preceded an emoji later in the paragraph.
- Fixed Edit rejecting some valid hook commands in Claude settings files.
- Fixed Mermaid diagrams in HTML artifacts losing line breaks and class stereotypes.
- Fixed `/config` showing only one Project instructions choice in a 24-row fullscreen terminal.
- Fixed `claude -p` on Google Cloud’s Agent Platform ignoring inline `fastMode: true` when the model came from `ANTHROPIC_MODEL` or settings; these runs now bill at fast-mode prices.
- Fixed startup under `forceLoginOrgUUID` failing after a single temporary server or connection error.
- Fixed `claude mcp remove` giving no actionable guidance for claude.ai connectors, and connection checks missing connectors whose saved URL omits the query.
- Fixed `/install-github-app` and `/design-login` showing generic errors for accounts on hold instead of the notice and appeal link.
- Fixed running MCP tasks being reported as stopped when moving a session to the background; tasks can now transfer unless their server uses stdio or configured headers.
- Fixed self-hosted runners ignoring sessions after a lost failure report or reassignment to the same runner, and losing prompt cache or thinking when skipped repositories changed across restarts.
- Fixed pending self-hosted tool calls disappearing during runner handover with telemetry off, and resumed `--push-outcome-on-release` sessions missing pushed work in large repositories.
- Fixed self-hosted sessions appearing active while startup repeatedly hangs with `--startup-timeout-min` between roughly 2 and 6.
- Fixed Linux self-hosted `pkill -f` commands killing their own shell or runner when the installed `pkill` supports `--ignore-ancestors`.
- Fixed scheduled self-hosted tasks lacking an owner-notification tool with telemetry off or on third-party providers.
- Fixed slow `spawn-runner` hooks blocking free orchestrator slots; polling now continues every 4–6 seconds while capacity remains.
- Fixed self-hosted runner 403 errors being mislabeled as bad credentials; most now lead with the server’s reason.
- Fixed `--confine-repo-settings warn` stopping after the first finding of most kinds; it now reports up to 50 findings per session and announces early termination.
- Fixed self-hosted runners accepting sessions on a full disk; they now wait for space and ordinarily exit 1 after a minute without a session, with a work-order exception.
- Fixed runner startup errors suggesting retries when git credentials are missing, and `last_poll_age_seconds` reading 0 before any successful poll.
- Fixed skipped scheduled-task notices without an organization name to recommend starting with `--resume`, since in-session `/resume` does not run the task.
- Fixed `claude plugin validate` incorrectly warning that mod `AbovePrompt` or `AbovePromptList` hooks never run in VS Code.
- Fixed `/design-sync` deleting a newly uploaded file when Claude Design stored it under a different name.
- Restored automatic retry when `max_tokens` exceeds a model or gateway limit, reversing its removal in 2.1.329.

## Notes

Existing recurring tasks keep their seven-day expiry. Recreate them if you want the new 30-day lifetime.

Review `deniedMcpServers` rules if you previously relied on one connector’s name to block others sharing its URL. Use an exact URL deny entry to block them all.

Runner operators whose `spawn-runner` hooks cannot overlap should set `--hook-concurrency 1`. Set managed `bashEditDiffEnabled: true` if downstream transcript processing requires a diff for every Bash command, and update log alerts that match the old 403 credential-error wording.

Scripts that parse sign-in URLs can preserve the full form with:

```bash
CLAUDE_CODE_FULL_SIGN_IN_LINK=1 claude auth login
```

On Google Cloud’s Agent Platform, inline `fastMode: true` now takes effect with models selected through environment variables or settings, including the corresponding fast-mode price.


Generated by `harness-investigations@b04e0c1-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
