# Changelog for version 2.1.336

## Summary

Enterprise Admin Console organizations can now distribute hooks and a status line, configure custom cloud endpoints, and use identity-provider sign-in for a Bedrock proxy. The CLI adds search to `/help` and lets you answer teammate permission prompts from Remote Control. Status-line context percentages now use the auto-compaction window, and the code also contains an upcoming Sonnet 4.6 migration and a managed sandbox setting absent from the published notes.

## New Features


### Enterprise-managed hooks, status lines, and cloud connections

Claude Code applies hooks and the status line configured in the Enterprise Admin Console, including hooks already saved there. Administrators can configure a base URL for Amazon Bedrock, Mantle, Google Cloud’s Agent Platform, or Microsoft Foundry. For a Bedrock proxy that uses an identity provider, register the `/gateway-sign-in/callback` address with the provider, then run `/login` in Claude Code. From a shell, use `claude auth login --organization-gateway`.

`/status` shows the AWS profile selected by your organization and whether its sign-in is used with your own `ANTHROPIC_BASE_URL`. Administrators who want to apply an organization’s settings after sign-in while still allowing API keys and tokens can set `allowedAdminConsoleOrgUUIDs` in machine-managed settings.

```json
{
  "allowedAdminConsoleOrgUUIDs": ["12345678-1234-1234-1234-123456789abc"]
}
```


### Teammate permissions from Remote Control

Approve or deny an in-process teammate’s tool request from your connected phone or browser. If the teammate stops while waiting for a decision, its prompt closes automatically.


### Searchable help and clickable terminal links

Open `/help` and type to filter its command lists. Search fields now use a single line. The terminal in Claude Code Desktop on macOS and Linux also supports clickable file names and labelled links.


### Long-lived processes for mods

Mod authors can use `$.process.open` to keep a child process alive across calls, send it input, and read its output. `view.isScrolledBack` lets a mod tell when the user has moved away from the bottom of the fullscreen transcript.


### Plugin publishing checks

`claude plugin validate` now warns if the plugin contains files in `bin/`. For a publishing check that fails on this warning, run:

```bash
claude plugin validate ./my-plugin --strict
```

If you publish to claude.ai, move the files to another folder and update the paths that invoke them. Local Claude Code can still load plugins with `bin/` files.


### Managed-only sandbox exclusions

Administrators can set `sandbox.allowManagedExcludedCommandsOnly` to `true` so only managed `sandbox.excludedCommands` entries count. When enabled, Claude Code ignores exclusions in user, project, local, and `--settings` configuration and refuses `/sandbox exclude`.


### Background shell and unattended retry controls

Set `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` to extend the default background shell deadline in supported Agent SDK and cloud sessions. The session’s maximum still applies, and foreground timeouts are configured independently.

Set `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS` with `CLAUDE_CODE_RETRY_WATCHDOG` to cap how long a subagent waits at certain usage limits. A subagent can then end its wait before the limit resets.


### Plugin-only Remote Control in the background [Gradual Rollout]

Eligible accounts can keep a plugin-only Remote Control host running after closing the terminal on supported Linux setups. The command now offers `--stop` to end the host, `--switch-account` to sign in again, and `--here` to use the current folder when the plugin would otherwise get a dedicated folder. The `tengu_violin_luthier` account gate defaults to off.

```bash
claude remote-control --only-plugins my-plugin
claude remote-control --only-plugins my-plugin --stop
```

## In Development


### Sonnet 4.6 retirement and saved-model migration

The CLI has a staged December 17, 2026 transition behind `tengu_iterative_dusk`, which defaults to off. For eligible first-party accounts, it can warn current Sonnet 4.6 users in advance and migrate an explicit Sonnet 4.6 or Sonnet 4.6 `[1m]` choice in the standard user settings to the `sonnet` alias, which the notice identifies as Sonnet 5.5. Managed model choices and custom Sonnet defaults can prevent the migration.

## Other Changes

- Changed status-line `used_percentage` and `remaining_percentage` to use the auto-compaction window, matching `/context`.
- Changed Enterprise Admin Console Bedrock connections in AWS GovCloud to use FIPS endpoints when no base URL is configured.
- Changed managed hooks, MCP servers, and credential helpers to stop inheriting `ANTHROPIC_BASE_URL` from Enterprise Admin Console settings.
- Changed startup `--add-dir` trust so answering No usually starts the session without the directory. Esc still exits.
- Changed auto mode to review more Bash and PowerShell commands, and to skip approval prompts for commands that cannot work under a managed sandbox with no network access.
- Changed macOS computer use to refuse more clicks and treat some apps as view-only.
- Changed `/model` to hide retired models except the one currently in use.
- Changed Windows Bash so the long-command, path-hint, and working-folder fixes from 2.1.335 also reach Team, Enterprise, and API-key users. The managed setting `disableWindowsBashCommandSplit` disables command splitting.
- Changed `plansDirectory` to reject paths inside `.claude` folders used to load skills, agents, rules, and other project configuration.
- Changed Claude-drafted feedback to appear less often for mistakes that cost you nothing.
- Added a message when automatic compaction gives up, and fixed the one-time compaction prompt reappearing with a read-only or reset `~/.claude.json` or across simultaneous launches.
- Added last-opened timestamps to the Artifact tool’s listing and fixed pauses when saving hundreds of artifact documents to files.
- Improved Glob speed in large repositories by limiting searches such as `src/**/*.ts` to the named folder.
- Improved WebFetch to give up after 30 seconds without data by default. Set `CLAUDE_CODE_WEBFETCH_SILENCE_MS` to override the timeout or `0` to disable it. Proxy pages no longer make the domain safety check report a block.
- Improved memory use in resumed sessions, sessions with many MCP servers or Remote Control enabled, long `claude -p` and Agent SDK runs, compacted conversations, and `/usage`. Old tool results are released after `/clear` and after compaction outside fullscreen.
- Improved `/plugin` by hiding Configure for single-choice options already using their default, unless command hooks need it, and distinguishing partial loads from total failures in install and list output.
- Improved the bundled dataviz skill to mark simulated data on charts and use a single number for a bar’s end label.
- Fixed large edits and overwrites freezing the terminal. Large diffs show line counts, and `Ctrl+O` opens the full diff.
- Fixed worktree exit hanging on slow Git, large worktree removal freezing on Windows or macOS, and slow `git status` delaying the first request after `/clear` or in a subagent.
- Fixed HTTP MCP tools taking up to 25 seconds to appear when the server never acknowledged the notification stream, and headless `/mcp__server__prompt` commands being sent as plain text while the server connected.
- Fixed `/plugin` failing to report unreadable or invalid MCP configuration, including files with a byte-order mark, and `/reload-plugins` sometimes dropping hooks.
- Fixed `claude plugin update` to retry GitHub over HTTPS when SSH fails and report when the marketplace could not be refreshed. Fixed `claude plugin eval` to load required managed plugins or fail the case explicitly.
- Fixed background sessions replaying work after restart when you had stopped a turn or withdrawn its prompt with Esc, or when the turn ended deliberately at a `/goal` Stop-hook limit.
- Fixed Remote Control and cloud uploads so rejected batches are retried in smaller parts, leaving out oversized content. Large messages on slow Remote Control links no longer block everything sent after them.
- Fixed Remote Control showing `SessionStart` hook titles in newly connected sessions, answering remote `/btw` questions during a turn, and keeping idle sessions in their previous list position on exit.
- Fixed reattaching a file in Remote Control or a cloud session overwriting Claude’s edited copy, and stopping immediately after Send losing a message in cloud or SDK sessions.
- Fixed very long cloud sessions repeatedly restarting during resume and cloud sessions ending mid-turn when a mod made many short calls. New recurring `/schedule` tasks retain their local time through daylight-saving changes.
- Fixed crash recovery losing recent messages in Anthropic API sessions without loaded feature flags, repeated permission answers rerunning completed calls in transcripts over 5 MB, and a 2.1.335 regression that could leave a session silently unresponsive.
- Fixed macOS background sessions losing folder access after some updates and resumed sessions sometimes losing their scratchpad files.
- Fixed Stop or Esc leaving a command running immediately after Send now, Stop waiting on built-in skills, and Windows Bash cancellation leaving scripts or their child processes running.
- Fixed Windows shell commands being refused in junctions to volumes without drive letters, and Claude Desktop’s Code sessions leaking memory when `%LOCALAPPDATA%\Temp\claude` is a junction or symlink.
- Fixed one-shot `claude -p` runs waiting on parent-session status requests or unreachable plugin npm registries, and `--resume` or `--continue` failing when a saved session name is not text.
- Fixed sandboxed `claude -p` being refused or delayed for Enterprise Admin Console organizations whose settings run commands, and `/status` marking partially applied machine settings as skipped.
- Fixed redundant Enterprise Admin Console sign-in prompts after `claude auth login`, misleading `/login` instructions in `/voice`, `claude agents`, and other notices, and identity-provider certificate failures being shown as network errors.
- Fixed `/setup-bedrock` verification when `AWS_BEARER_TOKEN_BEDROCK` is empty, managed OpenTelemetry metric temporality with an organization-provided collector, and managed `OTEL_RESOURCE_INCLUDE_HOST=0` in some Desktop-started sessions.
- Fixed missing monthly spend warnings for Team and Enterprise, repeated usage-limit notices after background work finished, and incorrect guest-pass counts and notices in `/passes`.
- Fixed forked subagents losing web access after loading the `claude-api` skill, and queued terminal messages failing to invoke a requested skill with `disable-model-invocation: true`.
- Fixed the `/claude-api` skill’s guidance on history editing. A failed history-editing check may return HTTP 400 regardless of account creation date.
- Fixed `/install-github-app` including quotation marks in commit messages, and mod marketplace URLs with a query string failing to load the user’s own mods in untrusted folders.
- Fixed fullscreen buttons and mod-drawn links sometimes needing a second click, Vim `ciw` and `ciW` on an empty prompt, truncated output leaking raw color codes, and agents view ignoring `CLAUDE_CODE_DISABLE_TERMINAL_TITLE`.
- Fixed slow turn start after an edited file changed externally or lived on a slow drive, and missed `CLAUDE.md` edits after an immediate post-resume `/btw` in a Desktop or editor-hosted session.
- Fixed Desktop computer use often taking an extra step to request access to an app and asking for Claude in Chrome when another browser was already available.

## Notes

- For status lines that show usage against the full context window, calculate the fraction as `total_input_tokens / context_window_size` and multiply by 100 for a percentage.
- If a managed hook, MCP server, or credential helper relied on the organization-provided `ANTHROPIC_BASE_URL`, configure its endpoint explicitly in machine-managed settings. GovCloud administrators who require a different endpoint can set an explicit base URL in the Admin Console.
- To adopt `allowedAdminConsoleOrgUUIDs` while retaining API keys and tokens, replace `forceLoginOrgUUID` in machine-managed settings. If both are set, `forceLoginOrgUUID` takes priority.
- If a sandbox exclusion stops applying under `sandbox.allowManagedExcludedCommandsOnly`, have the administrator add the required pattern to managed `sandbox.excludedCommands`. If your `plansDirectory` points into a Claude configuration folder, move it to a dedicated folder in the project, such as `docs/plans`.


Generated by `harness-investigations@a772354-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
