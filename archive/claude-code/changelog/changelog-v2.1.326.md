# Changelog for version 2.1.326

## Summary

Code Mode now works with agent teams, Remote Control streams replies live to your phone or browser, and resumed sessions are less likely to lose conversation history after a crash or under memory pressure. Organizations should review the new auto mode defaults, stricter sandbox and permission checks, and folder trust requirements for `--add-dir`. The code also reveals changes absent from the published notes, including live artifact watching enabled by default for eligible sessions and new support for sending messages to Claude Projects from cloud sessions.

## New Features


### Live Replies in Remote Control

Replies from `claude remote-control` and connected Claude Desktop and VS Code sessions now stream to your phone or browser as Claude writes them. Remote Control also shows work that background subagents are still doing, and pressing Stop on the phone or web stops those subagents along with the turn.


### Command-Specific Help

Run `/help <command>` for usage, such as `/help clear`. At an idle prompt, built-in commands such as `/clear --help` now show help without executing the command.


### Startup Notices and Feature Availability

Press Ctrl+O to see hidden startup notices. `/status` now includes a `Features` row when your provider or a setting such as `DISABLE_TELEMETRY` disables features. Affected commands can explain why they are unavailable instead of returning `Unknown command`.

Startup also warns about likely incomplete rules passed to `--allowedTools`, `--disallowedTools`, or `--tools`. `/plugin` and `claude plugin list` identify malformed display fields that were ignored, and the CLI explains when a newly added `managed-mcp.json` stops other MCP servers from loading.


### Built-In `gh api` for Self-Hosted Runners

Eligible Linux and macOS runners with capacity 1 now provide a built-in `gh api` to sessions that lack `gh`. It sends GitHub.com REST requests through Anthropic, using the GitHub credential Anthropic holds for the session when available. An installed `gh` takes precedence. The built-in command supports GitHub.com REST only.

To opt out:

```bash
claude self-hosted-runner --use-anthropic-gh false
```


### Scrollable and Clipped Mod Layouts

Mod authors can use `overflowX="scroll"` on `Box` for wide content, and `maxLines` or `wrap="clip"` on `Text` to keep output within a panel.


### Host Attributes in OpenTelemetry

Set `OTEL_RESOURCE_INCLUDE_HOST=1` to include `host.name` and, where available, `host.id` in eligible OpenTelemetry exports. The setting defaults to off and requires telemetry to be enabled separately.


### Code Mode With Agent Teams [Gradual Rollout]

You can now turn on Code Mode while agent teams are enabled. If you already opted in, eligible sessions with teams start in Code Mode. To request it, set `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` in the `env` section of `~/.claude/settings.json`, start a new session, and accept the confirmation when offered. The existing `tengu_rustling_blossom` rollout gate defaults to off, and organization policy can restrict availability.

Code Mode also handles skills and slash commands with inline `!` commands more reliably in auto mode and in background subagents. Mods can use Bash, Read, and other tools through `$.tool.call` and `$.tool.check` again.


### Live Artifact Updates [Gradual Rollout]

Eligible local sessions with Artifacts can now watch for versions published by another session or saved from the artifact page. Ask Claude to watch an artifact by URL. Republishing updates the watch without starting a turn or sending a notification.

The `tengu_slate_lantern` and `tengu_slate_lantern_ember` gates now default to on. Start Claude Code with `CLAUDE_CODE_ARTIFACT_LIVE_WATCH=0` to turn live watching off.


### Send a Message to a Claude Project From a Cloud Session [Gradual Rollout]

In an eligible interactive cloud session, `/send-to-project "Billing service" The staging fix is ready for review.` lets you preview and confirm a message to a Claude Project. Run `/send-to-project` on its own to pick a destination or create a project. This cloud entry point requires the `tengu_amber_tributary_dotterel` gate, which defaults to off, and your organization must allow remote sessions.

## In Development


### GPU Backdrops for Mods

The CLI can validate and compile a mod’s `Shader` for a `Backdrop`. It sends the compiled shader only to a connected client that advertises shader support. The terminal draws the required `Svg` fallback, and `claude plugin validate` can already report shader source and validation errors.


### Windows MXC Sandbox

The CLI now wires the optional `sandbox.windows.backend: "mxc"` setting into sandbox startup, command execution, and `/sandbox` diagnostics. It depends on the Windows sandbox rollout, whose `tengu_nankeen_kestrel` gate defaults to off, and on a build and host that provide the MXC runtime. The standard sandbox account remains the default, and the CLI explains when an MXC selection is set aside. The MXC path currently runs PowerShell only.

## Other Changes

- Changed terminal sessions in organizations with the Claude Code + Cowork HIPAA configuration to start in auto mode by default and use the server-side classifier on direct Anthropic API connections. Sessions with no mode set can also start in auto while organization policy loads, then adopt the managed `defaultMode` or fall back to Manual when policy or a settings failure requires it.
- Changed auto mode to reconsider more shell commands, including commands covered by some wildcard allow rules without a concrete program, rules starting with `$HOME`, and rules using Windows backslash paths. Exact Windows rules retain their allow behavior.
- Changed managed `autoMode.environment` lists without `"$defaults"` to replace all built-in entries in hosted clients as well.
- Changed Bash, PowerShell, and Code Mode permission checks so more commands require approval or are refused, including some calls in bypass mode, very long commands, malformed PowerShell, PowerShell functions that shadow built-ins, some `cp` and `mv` calls, and unsupported values passed to Code Mode’s `$` helper.
- Changed the Bash sandbox on macOS, Linux, and WSL to protect more home-directory paths, require approval for more edits in session mod folders, set aside unexpected `.git` entries, and sometimes retain sandbox state until `/sandbox` or `/cd`.
- Changed Linux and WSL sandboxing to create some missing `--add-dir` paths before commands run. Changed `/rewind` on macOS, Linux, and WSL to report protected files it skipped while sandboxing was enabled.
- Changed sandboxed Bash commands to ask about some environment assignments when auto-allow is off. Commands rewritten during permission approval now retain the original sandbox decision, and `claude mcp serve` ignores `sandbox.excludedCommands`.
- Changed file tools to refuse writes to Claude Code sign-in files such as `.credentials.json` and restrict access to some device and process files. Bash prompts before more operations involving sign-in files.
- Changed `--add-dir` and `/add-dir` to prompt before adding an untrusted directory. `claude --bg` refuses an untrusted added directory.
- Changed `managed-mcp.json` added during a session to take effect at the next check in some cases. A restart applies the full managed configuration.
- Changed hook handling so `"decision": "block"` applies in more cases. Managed HTTP hooks also have revised handling for `allowedHttpHookUrls` and `httpHookAllowedEnvVars`, and HTTP hooks ignore configured `Content-Length` and `Transfer-Encoding` headers.
- Changed self-hosted runners using `--trust-workspace false` to ignore more repository settings and changed how Remote Control and runners persist “always allow” answers.
- Changed self-hosted runners using `--agent-proxy-url` to send HTTP(S) repository clones through that proxy by default, without the machine’s Git login. This path requires Git 2.31 or later and can be disabled with `--no-clone-through-agent-proxy`.
- Changed Remote Control to require CONNECT support from its proxy and write `--verbose` child logs under `~/.claude/child-logs/`.
- Changed cross-machine session messaging to reject alternate credentials such as an API key, auth token, profile, or workload identity alongside a saved claude.ai login. Backgrounding a `--bare` session with an unapproved API key is also restricted when the background service lacks the key.
- Changed worktree-isolated subagents to refuse some Git commands that can rewrite shared branches. `ExitWorktree` now refuses removal while a background agent or shell may still be running unless `discard_changes` is passed. Worktree creation, `/teleport`, and IDE checkouts use a stricter Git `PATH`.
- Changed enabled plugins with malformed display metadata to load their hooks and MCP servers. Uninstall now cleans up extracted `.mcpb` and `.dxt` bundles that no other plugin uses, and worktree sessions report plugin settings they skip.
- Changed `/plugin` uninstall, remove, and switch confirmations to use arrow keys, Enter, and Esc. Changed subagent plan approval to offer `Yes, and switch to default (ask each time) for this session` or `No`.
- Changed exiting an active session after entering agent view with Left to end that session immediately. `--await-initialize` now rejects combinations such as `--bg` and `--worktree --tmux`.
- Changed automatic compaction in plan mode to use the active model, such as Opus under `opusplan`. Changed the `/claude-api` skill to default to Managed Agents when building an agent.
- Changed automatic continuation at a usage limit to stop if your login changes or ends during the wait. Cowork cloud sessions now defer organization OpenTelemetry export until the first turn, which can reduce `claude_code.session.count`.
- Changed fullscreen `/usage` to put subscription limits first, first-run setup to preselect `Auto (match terminal)`, and fullscreen `/cd` to require enough room to show the trust prompt before accepting it. The macOS computer-use permissions panel now uses arrow keys or Ctrl+P/Ctrl+N for movement.
- Improved typing, streaming, resizing, and large-file previews in long sessions. Idle sessions wake the machine less often, background-agent counters use less CPU, the first Bash command on Windows starts faster, and the first response after `/compact` is faster in Git repositories.
- Improved queued prompts and initial on-demand MCP loading in Claude Desktop’s Code tab. Improved visible progress for slow worktree setup, API retries, Web Search retries, and `/doctor`.
- Improved folder trust prompts to list project settings files, mark files that can run commands at startup, and explain why Claude Code exited. Improved settings and `.mcp.json` parse errors with line and column information.
- Improved `PreToolUse` input rewrites when several hooks answer, clarified exit status `127`, and made hook failures, blocks, timeouts, and their reasons easier to spot. Ctrl+O shows up to 10,000 characters of a crashed hook’s output.
- Improved managed `PreToolUse` audit reporting for direct tool calls, non-interactive permission-check errors, and Linux sandbox guidance about local servers. `/update-config` now uses less context and quotes only the changed settings when it rejects an edit.
- Improved sign-in fields, URL and verification-code guidance, rejected-code errors, and pasted-code progress across `/login`, `claude auth login`, `claude setup-token`, `/design-login`, `/install-github-app`, MCP, and the Claude apps gateway. Logout retries credential revocation and explains where to revoke it if needed.
- Improved provider and account errors, including `CERT_SIGNATURE_FAILURE`, pooled-budget reset times, Console sign-in failures, and HTTP 403 errors during forced organization or settings checks.
- Improved `/plugin` Discover, Installed, Marketplaces, Errors, and Stats with paging, mouse and keyboard navigation, compact layouts, clearer errors, and confirmation before uninstalling from an error. Terminal subcommands use more consistent success, failure, and warning markers, with JSON output preserved.
- Improved key hints, input fields, and narrow or short terminal layouts across `/help`, `/hooks`, `/permissions`, `/add-dir`, `/export`, `/feedback`, setup, and other panels. Long menus count hidden rows, more lists wrap around, and `/autocompact` and `/scroll-speed` have keyboard- and mouse-friendly sliders.
- Improved agent view pickers and selection markers, added `esc to stop` where Esc stops a subagent, and offered `↓ to resume subagent` after Ctrl+C stops background agents. The empty prompt now gives a next step after a failed request.
- Improved fullscreen prompt overflow indicators, the `Queued` hint, on/off labels, and terminal setup’s preview of proposed changes. Improved status reporting over OSC 7501 to include background commands, monitors, and MCP tasks.
- Improved Monitor’s reporting when a watch expires without events but writes to stderr, and extended Claude in Chrome’s `browser_batch` timeout from 90 to 150 seconds. Remote Chrome permission cards now name the site, and push notifications mask secrets more consistently.
- Fixed Bash transcript summaries for commands that delete or overwrite files, false `Dangerous rm operation` warnings, `grep` silently skipping some text files, and `cp` being refused when only the source matched an `Edit` deny rule.
- Fixed Linux sandbox startup through symlinks into `/net` and cleanup of placeholders such as `.git/config.lock` after an interrupted command.
- Fixed `/permissions`, main-conversation permission prompts, and `/add-dir` reporting choices as saved when the settings file was unwritable. Managed settings handle problematic keys safely, nested values beyond 64 levels are dropped with a warning, and files that become invalid mid-session are named.
- Fixed accidental approvals in folder trust, auto mode setup, sandbox and delete dialogs, and the spend-limit menu. Hidden notes on permission prompts stay unsent, and `claude purge` shows confirmation on the terminal even with stdout redirected.
- Fixed background sessions losing exported gateway or authentication settings after a crash or reopen, the background service targeting a reused process ID, and actions on an older session stopping background work that had resumed its conversation.
- Fixed `/resume` history loss after crashes or low memory and restored older sessions in search. Fixed `/rewind` racing slow `/branch` backups, hiding warnings or entries in fullscreen, and claiming `No code changes` for untracked shell edits. Esc now cancels a rewind summary.
- Fixed MCP `headersHelper` failures affecting other sessions, concurrent calls mixing saved results, exact tool search choosing a different server, near-identical server names hiding prompts, and calls reconnecting to servers already removed from the session.
- Fixed MCP handling of declined questions, root `anyOf` and `oneOf` schemas, and approved resources lost after worker replacement. Cloud proxy failures after a tool call was sent now say when its outcome is unknown.
- Fixed `/mcp` startup diagnostics, reconnect cancellation, enable progress and double presses, `claude mcp add-json` validation, copied sign-in URLs leaking a stray `c`, and form navigation and required-field indicators.
- Fixed Remote Control disconnects during brief outages, clipped QR codes, incorrect working and waiting states, and stopped turns restarting after a restart. Cloud and self-hosted Stop can take effect while MCP connects, and file uploads retry transient proxy errors.
- Fixed re-sent Linux cloud or Remote Control files overwriting Claude’s edited copy. Edited copies can move to a `.kept-` folder, or the upload is declined. Fixed cloud file sharing after `Send it` and inspection of Office and other archive-based files for secrets.
- Fixed self-hosted runner token refresh loops, `/autofix-pr` claiming cancellation when it could only link to the still-running session, and `/teleport` hiding entries in narrow terminals.
- Fixed artifact publishing from background temporary folders, artifact tools offered to subagents that disallow `Artifact`, incorrect privacy wording for folder-shared artifacts, and missing links after publishing or updating.
- Fixed background agent status, retry spinners, counts, model labels, pasted images, queued-message focus, and result wrapping. `/tasks` identifies which subagent started a command, stopped and failed agents are distinguishable, and the main conversation learns when one subagent reports to another.
- Fixed worktree exit counting a new folder as one file, and workflow resume reporting which cached agent results were reused and where reuse stopped.
- Fixed `/login` replacing subscription sign-in when Console sign-in used the subscription, hiding active or unused `ANTHROPIC_API_KEY` credentials, and leaving credentials behind when Console storage rejects folder timestamp changes. Hosted model requests retry a transient 401 once.
- Fixed first-run sign-in cancellation and exit, missing `Finishing sign-in…` and logged-out feedback, and several Ctrl+C/Ctrl+D freezes or shell-prompt overlaps.
- Fixed startup terms and `/privacy-settings` saves being overwritten by quick input, applied to the wrong account, or reported incorrectly after a failed or reversed save.
- Fixed `/skills` dropping edits on exit, usage dialogs erasing prompt drafts, Esc-cleared drafts losing pasted content, edited answers reverting, and revisiting an answer resetting the selection. `/feedback` and `/bug` preserve drafts across Ctrl+O and Ctrl+Z and no longer submit on an incidental space.
- Fixed startup list flags silently swallowing a positional prompt, `/plan <description>` dropping its description in plan mode, and `/goal` updates being lost while Stop hooks run. Automatic recaps stop after a reply billed to usage credits, while `/recap` remains available.
- Fixed compaction on Bedrock, Vertex, Foundry, and telemetry-disabled sessions, retries for oversized image requests on Vertex, retries when the Anthropic API supplies a lower `max_tokens` limit, and a rejected PDF causing other valid PDFs in the same batch to disappear.
- Fixed malformed globs hanging settings, marketplaces, and Grep. Plugin and marketplace requests using only `ALL_PROXY` now time out after 25 seconds. Duplicate command names, IME and dictation input, and the Installed-tab search cursor are handled more reliably.
- Fixed `/model`’s `Default (recommended)` choice to select the plan default and fixed dropped input around `/model` and `/effort`. Newly created skills, commands, and agents are discovered during the session.
- Fixed renderer scrambling on `/tui default`, a single drawing allocation failure ending the session, and fullscreen jumps, blank areas, clipped dialogs, stale pinned prompts, missing scrollback, and selection problems during streaming or resizing.
- Fixed multiline entry immediately after paste, cursor movement within wrapped prompts, Ctrl+_ undo, shell-mode Tab completion and quoting, rebound `chat:submit`, Esc handling around `/loop` and Rewind, and Ctrl+R history navigation.
- Fixed pasted code and diff formatting, image placeholders and Ctrl+Y, literal asterisks in user prompts, Windows path backslashes, CJK Markdown emphasis, Indic and emoji widths, JSON indentation, diff line numbers, wide tables, and notebook edit labels.
- Fixed live shell output, elapsed timers, wrapped multiline commands, and collapsed tool states so waiting, refused, failed, and stopped tools are distinguishable. Long output names the saved file, and failed turns no longer show a successful completion line.
- Fixed `/btw` when the model tries to use a tool and when long replies need scrolling. Fixed `claude -p` retry and failure diagnostics with redirected output and restored keyboard handling in paged `claude --help`.
- Fixed `/memory` warnings for read-only files, Reduce motion and Show tips applying only in the current folder, tmux redraws and notifications, iTerm2 clipboard and keyboard behavior over SSH, and terminal-setup guidance for tmux and older Windows Terminal versions.
- Fixed status lines leaving stale directory, size, or session names after `/cd`, resize, or `/rename`, disappearing during input, or offering incorrect Esc hints. Fixed progress reporting around trust prompts, background attach and resume, idle compaction, Ctrl+Z, and Ghostty.
- Fixed clipped key hints, usage and context displays, screen-reader leftovers, poor contrast, linked URLs, and draft or survey overlays in constrained terminals. Fixed stale PR badges and Git summaries claiming a push, merge, or close that did not happen.
- Fixed `/usage-credits` reporting refused requests as sent, stale upgrade and share prompts, repeated effort notices, duplicate install warnings in `/status`, and `claude logs` drawing over prior terminal content.
- Removed the tmux notice requiring `set -g mouse on` for fullscreen wheel scrolling and the spinner tip suggesting `/clear` after 30 minutes.

## Notes

- Review managed `defaultMode` and `disableAutoMode` if your organization requires a particular startup mode. Add `"$defaults"` to managed `autoMode.environment` if your list should extend the built-ins. Review shell allow rules and hooks that always emit `"decision": "block"` before updating unattended jobs.
- Trust each extra directory interactively before passing it to `claude --bg`. Restart open sessions after deploying `managed-mcp.json`. For self-hosted runners with `--trust-workspace false`, put required settings in user or managed settings.
- Review write paths used by sandboxed jobs. Where supported, add the narrowly scoped path through `sandbox.filesystem.allowWrite` in user or managed settings. If every edit in a session mods folder prompts, check for links to unreadable or network paths. If Git helpers or filters fail during worktree creation or `/teleport`, configure them with absolute paths.
- Review managed plugins with malformed manifest metadata. Their hooks and MCP servers can now load. Check managed HTTP hook URL and environment restrictions, and remove custom `Content-Length` and `Transfer-Encoding` headers from hook configurations.
- For Remote Control, configure the proxy to allow CONNECT and point log collection at `~/.claude/child-logs/`. For self-hosted runner clones through an agent proxy, provision repository credentials at the proxy or use `--no-clone-through-agent-proxy` to retain the existing clone route.


Generated by `harness-investigations@3208d7e-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
