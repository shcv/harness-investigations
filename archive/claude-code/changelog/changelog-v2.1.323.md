# Changelog for version 2.1.323

## Summary

Claude Code 2.1.323 introduces experimental Code Mode, version compatibility for plugins, and stricter handling of Bash permissions, sandbox settings, and background sign-ins. Unrecognized model IDs now default to a 1M context window, `MCP_SDK_GENERATION=v1` now uses the v2 client, and `/logout` from a background session signs out every session on the machine. The CLI also contains changes absent from the published notes, including a launch-time file-read restriction and gated support for testing a draft `REVIEW.md`.


## New Features


### Plugin Version Compatibility

Plugin authors can declare the Claude Code versions they support in `plugin.json`. Installs and updates select the newest compatible plugin release. Claude Code also checks compatibility when loading an installed plugin.

```json
{
  "engines": {
    "claude-code": ">=2.1.323"
  }
}
```


### Plugin Hook Validation

`claude plugin validate` now type-checks a plugin’s TypeScript hooks module and lists the `$` nouns that a mod’s `engine.create` hook adds, withholds, or replaces. Type diagnostics are warnings by default. Use strict validation to make them fail a CI check.

```bash
claude plugin validate --strict ./my-plugin
```


### Usage Credit Options

When a model requires usage credits and they’re disabled or exhausted, Claude Code offers a menu to stop, switch to usage credits, or upgrade, as applicable. The Fable weekly limit now shows its reset time and available options, including in headless output where applicable.


### Word Documents in Artifacts

The Artifact tool accepts `.docx` files as uploaded assets.


### Launch-Time File Read Restrictions

A program launching Claude Code can use `permissions.blockFileToolReadsOutsideWorkingDirectories` in `--settings` to restrict file tools and built-in file uploads, attachments, and connector file inputs to the launch directories. The restriction applies in every permission mode. Pass additional roots at launch with `--add-dir` or through the launcher’s `permissions.additionalDirectories`. Shell commands, hook programs, and MCP servers retain their own access controls.


### Code Mode [Gradual Rollout]

Code Mode lets Claude write JavaScript to call and combine tools, so it can process intermediate results before returning them to the conversation. It’s an experimental opt-in for eligible interactive CLI sessions using a supported first-party model.

Set `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` to `1` under `env` in `~/.claude/settings.json`, then start a new session and accept the confirmation. The server gate `tengu_rustling_blossom` defaults to off, and organization policy can disable the experiment. [Code Mode setup and organization controls](https://code.claude.com/docs/en/code-mode)


## In Development


### Draft `REVIEW.md` for Ultrareview Evaluations

The hidden `claude ultrareview eval --review-md <file>` option can send the same draft review instructions to each cloud evaluation in a batch. It checks that the file is plain UTF-8 text, requires its real path, and shows what will be sent before launch. The evaluation path requires `eval_enabled` in the server-controlled `tengu_review_bughunter_config`, which defaults to unavailable.


### One-Time Reminders on Self-Hosted Runners

A runner can steer eligible one-time reminders to a scheduling connector that can wake the session after the local process exits. This path requires an eligible connector and the `tengu_snug_crystal` gate, which defaults to off.


## Other Changes

- Changed the assumed context window for unrecognized model IDs from 200K to 1M. Sessions on smaller-window providers can get stuck at the provider limit until `/clear`.
- Changed organization settings and policy requests to honor `HTTPS_PROXY` for proxy routing when the previous setup relied on `ALL_PROXY`.
- Removed the v1 MCP client. `MCP_SDK_GENERATION=v1` now selects v2 compatibility mode with an earlier handshake and relaxed OAuth checks.
- Changed background `/logout` to sign out every session on the machine, clear saved MCP logins and plugin secrets, and end the session. A background sign-in also clears previous credentials machine-wide, and a refused sign-in can leave the machine signed out.
- Changed background continuation through `/fork`, the Left arrow, and `--bg` to preserve named Anthropic profiles. A missing, changed, or overridden profile, unsupported shell credentials, or an older background service now stops the handoff with an explanation. Update restarts preserve the distinction between named profiles and stored logins.
- Changed unavailable auto mode to fall back to Manual mode. Auto mode also rejects gateway model names containing `haiku`, with an exception for `claude-haiku-5-5`.
- Changed `/security-review` to require confirmation and tightened approval for inline Git commands in skills when they run in bare-repository worktrees or similar folders outside auto mode and bypass.
- Changed MCP sign-in completion to require confirmation even in bypass and auto modes. Use `/mcp` to reconnect when permission prompts are unavailable.
- Changed project MCP approvals to match the exact server name from `.mcp.json`.
- Changed artifact updates to require approval when external viewers may have access or visibility can’t be verified, even with an allow rule.
- Changed Bash sandbox writes to require the real destination when a writable folder contains a symlink pointing elsewhere or to a missing path.
- Changed the macOS and Linux sandbox to block `git worktree add`, `move`, and `remove`, plus commits in worktrees outside the session’s granted directories. Worktree creation also refuses linked or hard-linked `.git` layouts, and an existing worktree can stay on its prior base if it can’t be updated safely.
- Changed local `glab config set` and `glab config edit --local` to encounter read-only settings in the sandbox. The GitLab merge request badge is limited to the repository the sandboxed session opened in.
- Changed startup to stop when a malformed `--settings` file contains a `sandbox` key, including when it sets the sandbox to off. Headless and hosted CLI sessions also stop if settings intended to enable the sandbox fail validation.
- Changed “don’t ask again” rules that appear to contain secrets or would land in a Git-tracked `settings.local.json` to last for the current session only.
- Changed permission error handling after hooks. A failed check after `PreToolUse` returns `allow` falls back to the ordinary decision. A failed check on input rewritten by `PermissionRequest` prompts again or refuses when nobody can answer.
- Changed internal ripgrep and most internal Git commands to drop Claude Code sign-in tokens and API keys from their environment. Managed `policyHelper` also stops inheriting variables supplied by user settings or `--settings`.
- Changed mods so wildcard, namespace, and negated `engine.create` hooks only observe. Validation rejects declarations outside the supported form, and installed mods continue to load. Changes from `tool.list` now reach the main model and every agent.
- Changed plugin and marketplace installs to fail if a submodule checkout differs from the recorded commit. A successful install that writes to stderr now surfaces the output as a warning in `claude plugin install` and `/plugin`.
- Changed untrusted self-hosted runs started with `--trust-workspace false` so repository settings can’t disable personal hooks or toggle plugins.
- Changed split-pane teammates to accept requests only from their team lead. Resend plan approvals after `/clear` or `/resume`.
- Changed safeguards for forked skills and workflow agents to ask Claude to narrow the task or tell you when a run is stopped. Workflows also stop treating host-added text as a user request.
- Changed browser tools to reject certain escaped or JSON-text inputs with guidance for correcting them. macOS computer use also refuses more system shortcuts, including Control-Space and Option-Space chords.
- Changed self-hosted runners to pause sessions waiting for connector approval or sign-in at the idle or lifetime limit. A late answer resumes from a fresh clone. Superseded on-demand work orders again exit with status `1`.
- Changed cloud scheduled tasks to protect the approved plan from replacement by a personal `PostToolUse` hook. Hosted `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` continues to affect the main conversation and stops applying to auto-memory extraction and some `/btw` requests.
- Changed Desktop Code workflows to pause at a usage limit and continue after reset. Cloud and Remote Control spend-limit, 1M-context, and `/usage-credits` messages omit web addresses.
- Changed the inter-session message allowance from roughly 20 to 100,000 messages per sender, including Desktop Code sessions.
- Changed `claude rm` and the agents view to say the session is removed from the list. Its saved conversation remains available through `claude --resume`.
- Changed `/stickers` to say the sticker pack is all claimed for now. Terminal.app setup now explains `Use Option as Meta key`, its effect on typing, and how to undo it.
- Removed `subagentStatusLine`. Existing settings files still load, and subagents use the default display.
- Deprecated a plugin’s `agent` setting. It still applies and warns at startup, in `claude plugin list`, and in `claude plugin validate`.
- Added a 30-second progress heartbeat during long hooks in `claude -p` and hosted CLI sessions. Added managed `CLAUDE_CODE_AUTO_MODE_MODEL` support for Desktop sessions on third-party providers once Desktop ships this CLI version.
- Added `CLAUDE_CODE_RESUME_HINT_COMMAND` for launchers that provide their own resume command, and documented `CLAUDE_CODE_DISABLE_AGENT_PROGRESS_SUMMARIES=1`, available since 2.1.318.
- Added `unsetOptionCount` to `claude plugin install --json` and `isPromptCovered` to mod pane props.
- Added warnings for Bash allow rules with a wildcard in a variable value, plugin language-server startup failures, and detected Perforce settings when `CLAUDE_CODE_PERFORCE_MODE` is off.
- Added `/diff to close` to the diff panel and panel focus and close keys to `?`. Closing `/diff` in fullscreen now works while Claude is busy.
- Added `CLAUDE_CODE_OVERLOADED_RETRY_MAX_WAIT_MS` to set a 5–60 minute retry wait budget for main requests that encounter overload, subject to a server switch that defaults on. It applies when `CLAUDE_CODE_MAX_RETRIES` and the retry watchdog are unset. Raised the separate `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS` ceiling from 64,000 to 300,000 ms.
- Improved `/mcp` to count tools omitted because of invalid input schemas, explain why, and focus `Reconnect` for servers that need authentication. MCP link prompts explain unsupported link schemes, and connector errors can suggest the right tool when an ID contains a typo.
- Improved `claude mcp add --help` with a local command example and copyable commands in narrow terminals and piped output. `ToolSearch` now identifies already-available tools found by short name.
- Improved sign-in errors in `/login` and `claude setup-token`, and corrected Bedrock model-access errors to tell users to enable the model.
- Improved plugin startup for claude.ai accounts with more than 2,000 enabled plugins. `/plugin` and `claude plugin list` explain disabled version lists. Missing project plugins show an install command, including in `-p`, and hosted init output includes managed plugin load errors.
- Improved mod prompts to explain when a mod loads after choosing `Not now`. A `tool.check` approval prompt identifies the plugin that requested it.
- Improved Linux startup on autofs systems by avoiding lookups in the `/home` map itself. Set `CLAUDE_CODE_AUTOMOUNT_ROOTS` for deeper map roots.
- Improved memory use after large edits, across multiple subagents, and while fetching deeply nested pages. WebFetch preserves empty table cells and rechecks organization policy and `CLAUDE_CODE_DISABLE_WEB_FETCH` on every call.
- Improved `cleanupPeriodDays` reporting for unreadable folders and cleanup of temporary files after working-directory changes. `--no-session-persistence` now also cleans up long tool results on normal exit, Ctrl+C, or SIGTERM.
- Improved the Claude apps gateway’s `/v1/models` to report `max_input_tokens` when all upstreams agree, and fixed double escaping in its JSON logs.
- Changed OpenTelemetry OTLP export to default to `http/protobuf`, connect directly to `localhost:4318`, and cap the exporter timeout at 25 seconds. Valid `OTEL_RESOURCE_ATTRIBUTES` entries survive malformed ones, and `/status` identifies the omitted entry.
- Fixed OpenTelemetry recording assistant replies when `OTEL_LOG_ASSISTANT_RESPONSES=0` and exposing custom agent names when launched by official plugin skills. Named MCP server reporting now follows the connector directory.
- Fixed `/compact` dropping unanswered messages, `/resume` joining new input to a cut-off turn, and `CLAUDE_CODE_RESUME_INTERRUPTED_TURN` rerunning a turn stopped by `continue: false`.
- Fixed transcript loss on NFS or FUSE when discarding a reply and during `CLAUDE_CODE_TRANSCRIPT_LOCAL_GC` when another process rewrites the transcript.
- Fixed `/export` ending early after calls to a missing MCP tool, and resumed scrollback losing or repeating calls when an MCP server connects late.
- Fixed `/rewind` changing permission mode or reporting every tracked file as changed on slow network paths. Fixed `/teleport` opening an empty session when history is missing and `-p --teleport` failing silently.
- Fixed worktree exits choosing the wrong directory after the previous shell directory was deleted, worktree transcripts and large tool results landing apart, and reads of a session’s own background output prompting after entry. The sparse-worktree tip now includes `.claude`.
- Fixed Bash permission decisions for compound commands, directory changes before removals, attached wildcards, wrapped commands such as `sudo` and `env`, combined `sudo` flags, some `lsof` calls, certain zsh options, and Windows file-reading commands with wildcards or multiple paths. Checks are also more consistent on slow machines.
- Fixed the Bash sandbox switching off mid-session, misapplying `sandbox.excludedCommands`, and exposing the legacy config file or checkpoint copies. On macOS, sandboxed tools may show less about processes they didn’t start.
- Fixed Write and Edit respecting `Read` deny rules, `plansDirectory` writes escaping the project, and project settings being opened through a symlink that resolves outside the checked folder.
- Fixed saves overwriting recent manual edits to `settings.json` or recreating a deleted file. Startup retries managed settings reads during concurrent rewrites, keeps managed proxy and CA settings on a failed read, and shows unreadable linked settings accurately in `claude doctor` and `/status`.
- Fixed Linux `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` breaking HTTP hooks when sandboxing is off or causing read-only Git commands to require approval.
- Fixed Edit and Bash exhausting memory on certain `/proc` files, Edit hanging on devices and named pipes, and slow process listings leaving `ps` processes behind.
- Fixed Console profiles being signed out by `claude plugin` or `claude mcp list` during token refresh, and config-file save failures preventing startup or credential removal.
- Fixed sign-in recovery after gateway expiry, slow macOS keychain access, expired Desktop gateway tokens returned as HTTP 403, and concurrent `awsAuthRefresh` or `gcpAuthRefresh` requests. Sessions opened before login also refresh their feature flags.
- Fixed misleading credit errors after an expired claude.ai login and billing notices naming an `ant auth login` organization when a custom `X-Api-Key` is in use. The `-p` expired-login warning now explains what `claude auth logout` clears.
- Fixed expired MCP calls surfacing `TOKEN_EXPIRED` instead of asking for sign-in, safe-mode background sessions prompting about disabled project MCP servers, and MCP servers remaining disconnected after being removed and re-added by a host.
- Fixed premature headless MCP startup timeouts for explicitly allowed or hook-referenced servers, crashes on null MCP tool entries, and missing text-mode stderr when a `--plugin-dir` mod crashes or hangs the hooks worker.
- Fixed `/fast on` and `/fast off` on Vertex skipping `config.set`, mods rewriting built-in confirmation questions, and hot reload missing new files after a failed reload. Fixed valid marketplace names being rejected and malformed `renames` entries hiding valid ones.
- Fixed plugin and marketplace installs on Windows with paths of 260 characters or more, and hosted `defaultEnabled: false` plugins staying disabled after being enabled in claude.ai.
- Fixed Windows executable lookup to prefer a sibling `.exe` over `.cmd` or `.bat`, and shell startup on drives where a folder’s real path can’t be resolved.
- Fixed non-streaming requests failing on rejected images, thinking blocks, or beta headers that streaming requests could recover from. Fixed malformed characters in tool parameter names breaking subsequent strict JSON requests.
- Fixed fullscreen rendering of combining marks, multi-row status lines, dialog name labels, subagent model effort, browser tool names, and terminal control sequences in expanded subagent messages.
- Fixed shortcut handling for unavailable chords and invalid modifiers, and Option-key hints appearing while typing characters such as `ø` or `π`. Screen reader mode preserves dictated or pasted text in dialogs and survives system clock jumps.
- Fixed interrupted MCP and shell calls looking completed in collapsed groups, rejected tools showing as run, and Bash heredoc writes being labeled `Read 1 file`.
- Fixed `/memory` path display on Windows and in similarly named directories, `/btw` and recaps picking up earlier replies, and file or session mentions being mistaken for typed commands. A `/skill` or `@file` between picked items is no longer interpreted as typed input.
- Fixed Claude Docs links and Artifact previews opening incorrectly. `/upgrade` and fullscreen links now show the address if a browser can’t open. Claude in Chrome setup now says to restart with `claude --chrome` and explains when policy blocks startup.
- Fixed HTTPS proxy certificate handling and made certificate name-constraint failures stop immediately with an explanation.
- Fixed the model picker hiding the newest model’s highlight or showing an effort level overridden by `CLAUDE_CODE_EFFORT_LEVEL`. `claude -p` now warns on stderr when it substitutes a blocked model, while routine `deniedModels` and `availableModels` diagnostics stay in `/status` and `claude doctor`.
- Fixed `/usage` hiding session and weekly bars for setup tokens and `CLAUDE_CODE_OAUTH_TOKEN`, mislabeling subagent percentages, and presenting time with requests as total session duration. Fixed duplicate or missing Fable credit notices, silent changes to a selected reset time, and spend-limit choices based on an unavailable current limit.
- Fixed stale statuses and false “needs input” notifications in `claude agents`. Esc now takes two presses to clear a typed prompt, `Ctrl+Y` restores it, and `Ctrl+B` followed by `d` within 800 ms detaches from `claude attach` or `claude agents`.
- Fixed background sessions ignoring a shell-only `DISABLE_ERROR_REPORTING`, Desktop sessions getting stuck busy on duplicate or burst messages, and subagent progress summaries missing updates on 10–20 second replies.
- Fixed Remote Control reconnecting slowly after network changes and losing its machine identity after restart. Restarting `claude remote-control` in the same folder can keep its identity for up to 30 days.
- Fixed Remote Control displaying missing permission or credit prompts, showing idle during subagent work or running while waiting on terminal-only approval, and stalling when storage fails or a tool sends a non-string command.
- Fixed stopped prompt hooks showing an error in hosted sessions. Compaction hooks now receive `agent_id` and `agent_type` when a subagent compacts, and safeguards describe unavailable model switching more accurately.
- Fixed cloud and self-hosted session recovery after restarts, including missing questions, pending messages, plan approvals, attached images, partial streamed replies, rewritten history, and unwanted calls triggered by late attachments.
- Fixed remote changed-file lists omitting `git add -N` entries before the first commit, scheduled tasks being lost after another session uses `/clear`, `/resume`, or `/branch`, and first-attempt skill uploads from Cowork cloud sessions.
- Fixed successful updates being undone by a last-moment Ctrl+C, `--debug-file` replacing a regular file named `latest`, and `.claude/settings.local.json` missing from the global Git ignore list.
- Fixed unsupported Pro and Max feedback drafts being offered and feedback timeouts being reported as oversized submissions.


## Notes

- For a gateway or custom model with a smaller context window, configure its actual window in `modelPicker.options`, use `/autocompact` to compact earlier, or set `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` to keep the 200K fallback. If the session is already stuck at the provider limit, use `/clear`.
- If organization policy requests previously relied on `ALL_PROXY`, set `HTTPS_PROXY`. Supply variables needed by a managed `policyHelper` in managed `env` or in the launching shell.
- Reopen named-profile sessions that were open during the update. Restart an older background service if it can’t preserve the profile, and resume shell-credential sessions from the original launcher or shell. Background `/logout` also removes saved MCP logins and plugin secrets.
- Update `.mcp.json` approvals to use the exact server names. Use `/mcp` for sign-in confirmation in sessions where tool prompts are unavailable. Retest integrations that relied on the old v1 MCP client.
- Grant real paths for sandbox writes, start a session in an existing worktree or explicitly grant that directory, and use a plain clone for linked `.git` layouts. Run worktree management and local `glab` configuration from an appropriate shell outside the Claude sandbox.
- For mods that modify `$` nouns, register `engine.create` by its exact name and run `claude plugin validate --strict`. Move a plugin-provided `agent` choice to your own settings or pass `--agent`.


Generated by `harness-investigations@3208d7e-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
