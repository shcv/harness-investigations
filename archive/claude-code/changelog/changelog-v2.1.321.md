# Changelog for version 2.1.321

## Summary

Claude Fable 5.2 is now the default Fable model, and `claude remote-control --settings <file>` applies one settings file to every session it starts. Remote Control sessions stay in their starting folder, mod approval behavior changes, and Claude apps gateway administrators using custom Bedrock, Vertex or Foundry endpoints need to move those URLs into upstream configuration. Beyond the published notes, the CLI adds Excel attachments for Artifacts, startup notices about privacy checkups and upcoming minimum versions, and groundwork for choosing a Remote Control subfolder from claude.ai.

## New Features


### Claude Fable 5.2

Select `claude-fable-5-2` with `/model` in an existing session or pin it at launch. It has a 1 million token context window and costs $8 per million input tokens, $40 per million output tokens, and $0.20 per million cache-read tokens.

```bash
claude --model claude-fable-5-2
```

Saved Fable 5.1 selections move to the `fable` alias immediately on Pro and Max, and on Team and Enterprise once the organization allows it. Enterprise seats that include Fable no longer see an incorrect `Draws from usage credits` note after switching to it.


### Settings for Remote Control sessions

Pass a JSON settings file when starting Remote Control to apply it to every session that process starts. If the file changes, restart `claude remote-control` before starting another session.

```bash
claude remote-control --settings /path/to/settings.json
```


### Recover plugin options and secrets after a managed marketplace takeover

When an organization takes over a marketplace name through `extraKnownMarketplaces`, Claude Code sets aside the old plugins’ options and secrets. Use the full plugin ID to give those values to the plugin now installed under that ID. Add `--discard` to delete the saved values.

```bash
claude plugin restore-set-aside my-plugin@my-marketplace
```

The old plugin’s data directory is set aside separately for `cleanupPeriodDays`. Move it elsewhere if you need to keep it longer.


### Excel attachments for Artifacts

Ask Claude to attach a local `.xlsx` workbook to an Artifact with asset uploads enabled. Workbooks can be up to 20 MiB and require individual approval. They’re served as downloads, and an Artifact containing one cannot be made public or shared outside the organization.


### Advance notice of required CLI updates

Claude Code can warn you when your organization announces a higher minimum CLI version. The notice gives the effective date, the version you need, and whether to run `claude update` or contact your administrator.


### Privacy checkups at startup [Gradual Rollout]

Eligible claude.ai sign-ins can see a startup notice linking to a privacy checkup when the server says one is due. The `tengu_quiet_almanac` gate defaults to on, and the server decides whether and when to show the notice.

## In Development


### Pick a Remote Control subfolder from claude.ai

The CLI can answer folder-browsing requests and start a new session in a selected subfolder of the directory the host shares. It checks the host’s read rules and whether the selected folder exists in the new worktree when applicable. The `tengu_precious_sprout` gate defaults to off.


### Choose a computer from a cloud chat

The cloud-session browser tool can ask claude.ai to show a computer picker when the chat has no computer linked. The CLI has the approval and timeout handling in place behind `tengu_noble_spring`, which defaults to off.


### Open privacy settings on claude.ai

A new path for `/privacy-settings` opens the browser when available and prints a link otherwise. It also identifies the signed-in account so you can review the right settings. The `tengu_playful_puzzle` gate defaults to off.


### Review a pull request as it was merged

UltraReview has a path to review the merged version of a pull request instead of its current state. It requires `eval_enabled` in the server’s `tengu_review_bughunter_config`, plus ordinary UltraReview access. Setting `CLAUDE_CODE_ULTRAREVIEW_PR_AS_MERGED` while that path is unavailable stops the launch with an explanation.

## Other Changes

- Changed Remote Control to keep sessions in their starting folder. To work in another folder, start a new session there.
- Changed Claude-written mods to turn on without asking in auto and bypass modes, including with managed `allowUnsandboxedCommands: false` or `allowManagedDomainsOnly`. In `dontAsk` mode, Claude-written mods stay unloaded.
- Changed mods’ own `$.tool.call` and `$.mcp.call` requests to run without permission prompts, including under personal ask rules, `dontAsk` and `claude -p`. Deny rules and organization policy still apply.
- Changed managed `extraKnownMarketplaces` to reserve declared names, hide entries from other sources, and reinstall listed plugins from the managed source.
- Changed nested skill discovery to skip `.claude/skills` inside `~/.claude/plugins`.
- Changed headless sessions to reload mods in `.claude/skills` when files change. Set `CLAUDE_CODE_PLUGIN_DIR_WATCH=0` to opt out.
- Changed Claude apps gateway `policy_mode: layered` to combine managed MCP servers from every matching policy, including `match: {}`.
- Changed Claude apps gateway Bedrock, Vertex and Foundry upstreams to ignore gateway-process `ANTHROPIC_*_BASE_URL` variables. Set `base_url` on the upstream.
- Changed Windows program lookup to skip relative and UNC `PATH` entries and links onto network shares, and to pick up `PATH` changes from settings.
- Changed Claude in Chrome tools supplied by a host app to follow the organization’s Claude in Chrome policy.
- Changed MCP uploads to require protocol version `2026-07-28` and a server that advertises `upload` in its file-uploads extension.
- Changed `AskUserQuestion` in `claude -p` and SDK sessions to reject host permission answers that set the undocumented `afkTimeoutMs` input.
- Changed Cowork cloud sessions to preserve the original `AskUserQuestion` answer and `ExitPlanMode` plan when a `PostToolUse` hook tries to replace them.
- Changed `cp` and `mv` invoked by full path to receive the same permission checks as their bare command names.
- Changed the account-email check to refuse shell commands that contain the account email and specify a `User-Agent`, so other commands and scheduled runs can proceed.
- Changed non-interactive OpenTelemetry hook counts to exclude two built-in hooks after Bash and PowerShell calls.
- Changed on-demand self-hosted runners to exit `0` when the server says their work is no longer needed.
- Changed the Claude Desktop Code tab’s cross-session message allowance from 10 to 20 before it waits for you to type again.
- Changed background-command notifications and `TaskStop` results to show only the start and end of commands longer than 1,000 characters.
- Improved `/model` with an unnumbered `More models` row that expands older choices without renumbering the main list.
- Improved `/fast`, `/config` and `/model` to name the current model when it supports fast mode. Fast mode now retries at standard speed on the same model first when fast serving fails or hits capacity limits.
- Improved handling of image-heavy sessions by telling Claude which dropped images it already saw and limiting repeat reads of unchanged images.
- Improved Claude apps gateway spend-limit checks on busy replicas and displayed reset times in the user’s local time zone.
- Improved Claude apps gateway errors by showing the gateway address without credentials and keeping configuration names in gateway logs rather than sign-in messages.
- Improved startup by loading trusted TLS certificates faster and, on Windows, finding executables without a helper process or a per-launch Git lookup for standard Git installations.
- Improved `claude install` and the install scripts, which finish two to four seconds sooner according to the published notes.
- Improved Remote Control recovery after a process crash and added next-step instructions when the first-run question goes unanswered.
- Improved auto mode in headless and app-hosted sessions by answering queued background subagent reports in one model call, matching terminal behavior.
- Improved agent view to show the beginning of a worktree startup error for a failed `claude --bg --worktree` session.
- Improved Artifact errors across organizations, including when to offer `/login` and where to look for a copy after an account move.
- Updated upgrade prompts, session feedback and `allowedProviders` to include Ultra, and the `forceLoginMethod` description to cover paid Claude plans.
- Updated the bundled dataviz skill to suggest one meter per item for ratios with separate limits, and Artifact design guidance to suggest Inter and Space Grotesk.
- Updated the Cyber Verification Program message on safeguard blocks to match claude.ai.
- Fixed MCP OAuth redirects exposing secrets such as refresh tokens to another host, and repeated SEP-2352 issuer warnings when signing back in to a server Claude Code registered with.
- Fixed MCP servers appearing connected with no tools after reconnecting or changing directories, Desktop project servers being disconnected by same-named app servers, and null saved sign-in records breaking startup or `claude mcp list`.
- Fixed Bash reads running outside the sandbox without a prompt, writes being checked against the wrong directory, and `cp` or `mv` into a directory bypassing deny rules or protected-file prompts on the destination.
- Fixed concurrent Bash commands using the wrong folder, ordinary reads through `"$PWD"` prompting unnecessarily, and empty output when `.zshrc` sets `KSH_OPTION_PRINT`.
- Fixed unsafe `Edit` and `NotebookEdit` behavior on UNC shares, WSL folders and `/net` mounts, and stopped reporting failed notebook edits as successes.
- Fixed hook output files being overwritten by another hook on the same call, overlapping `PreToolUse` decisions losing the correct `ask`, and oversized `mcp_tool` hook answers silently skipping the hook. Answers over 16 MiB now block the tool call.
- Fixed Windows `FileChanged` hooks losing `watchPaths` after the first shell command when the working directory uses a lowercase drive letter.
- Fixed `/config` showing Manual as the default when sessions start in auto mode, and pressing Space on `Auto (default)` saving Plan instead of Don’t Ask.
- Fixed project skills, commands and agents failing to reappear after a folder is restored or disappearing from app-hosted menus after entering a worktree.
- Fixed plugin updates downloading the same plugin for multiple worktrees or folders, and `--plugin-dir .` or `--plugin-dir ./builtin` generating built-in type files in the workspace.
- Fixed the fallback model referring to an interrupted answer or declining the request when the first model was blocked before replying.
- Fixed mid-reply TLS failures by keeping the partial reply or retrying, and added a timeout for stalled TLS handshakes during sign-in, token refresh and logout.
- Fixed Remote Control showing duplicate `/compact` entries, dropping queued messages into active turns, showing a spurious `login expired`, or remaining connected after a permanent disconnect while history uploads.
- Fixed restarted remote and cloud sessions losing replies after replayed permission answers, dropping large-image messages or leaving subagent messages unanswered.
- Fixed cloud sessions mislabeling service-interrupted background agents as stopped by the user, and auto mode losing a report during compaction or sending too many reports after a stop.
- Fixed background commands in `claude -p` being described as having 30 minutes when they have 10, and cloud `pkill`, `pgrep` and `pidwait` matching the session’s parent processes.
- Fixed Claude in Chrome and computer-use server processes surviving their parent when a proxy stalls the connection.
- Fixed cloud connector listings with very long resource names hanging or exhausting memory, and proxy connection failures being reported as likely host-policy denials.
- Fixed cloud and Remote Control file sends to retry once after a proxy returns HTTP `507`, and to reject filenames with hidden text-direction or control characters.
- Fixed transcript-read memory failures that could hang headless or app-hosted sessions and prevent new messages from saving. On Linux, `claude -p` reports failed NFS transcript writes and exits `1` in text and JSON output modes.
- Fixed startup Git status reporting a failed check as clean or marking the first unstaged file as staged.
- Fixed overcounted tool definitions in approximate context usage and high memory use when repeatedly reading single lines from large files.
- Fixed `WebFetch` treating `No response from model` as page content, and stopped extra requests when a prompt suggestion or subagent progress summary receives a tool call.
- Fixed screen reader startup delays after a backward clock adjustment, mode loss when returning from agent view, and stray `y` input answering newly opened questions.
- Fixed panels failing to return after a dialog, a rare permissions or background-task crash, and fullscreen errors when a shortened tool result scrolls offscreen.
- Fixed agent view clearing another view’s draft after an update and Desktop cross-session messages staying paused after you type during an active turn.
- Fixed `claude agents` ignoring leading `--permission-mode`, `--dangerously-skip-permissions`, `--model`, `--effort` or `--agent` when a flag such as `--verbose` was also present.
- Fixed `/desktop` on macOS finding Claude Desktop in `~/Applications`, and restored `vcs.*` OpenTelemetry attributes for Desktop sessions started on a pre-started process.
- Fixed slow macOS MDM reads by retrying once and reporting a timeout accurately.
- Fixed the Claude apps gateway rejecting unfamiliar `desktop` fields such as `oauth.omitResource`, and restored Desktop spend warnings when gateway policy has no `code:` rules.
- Fixed skill and command names accepting a Bamum character that can render as blank.
- Fixed Artifact guidance for collections too large to sort to recommend paging through the collection and sorting the results.
- Fixed Claude being told a workflow is still running after you stop or pause it.
- Added CLI support for the VS Code prompt warning when both an auth token and API key are configured. The published notes also report that VS Code permission prompts use `a plugin` when a plugin name contains hidden characters.

## Notes

- To keep using Fable 5.1 after migration, run `/model claude-fable-5-1` or start with `claude --model claude-fable-5-1`.
- For a custom Bedrock, Vertex or Foundry endpoint, set `base_url` on each affected Claude apps gateway upstream. Review the full set of managed MCP servers served by existing layered policies, especially catch-all policies.
- On Windows, put programs Claude Code launches on an absolute local `PATH` entry. For project skills stored under `~/.claude/plugins`, move them to the project’s `.claude/skills` or include them in the plugin’s own `skills` directory.


Generated by `harness-investigations@3208d7e-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
