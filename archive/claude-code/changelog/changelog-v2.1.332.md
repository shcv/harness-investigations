# Changelog for version 2.1.332

## Summary

This release adds MCP-provided skills in beta, a hook for checking skills’ inline shell commands, and extensive fixes for freezes, compaction, session recovery, and Code Mode. Cloud users should review changed model aliases, Foundry’s new default, and automatic permission-mode selection before upgrading. Code inspection also reveals a standalone self-hosted agent-proxy command and scheduling suggestions that are absent from the published notes.

## New Features


### Check Inline Shell Commands Before a Skill Loads

The new `PreSkillShellCommand` hook lets you refuse inline shell commands embedded in skills and slash commands before they execute. This covers commands run while loading the skill, giving administrators and hook authors a dedicated inspection point.

```json
{
  "hooks": {
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "./check-skill-shell-command"
          }
        ]
      }
    ]
  }
}
```

The hook receives the expanded command in `tool_input.command`, the shell tool name, the skill or command name and source, and `invoked_by`: `user`, `claude`, or `other`.

- Exit code `2` blocks execution.
- A JSON `permissionDecision` of `deny`, `ask`, or `defer` prevents execution; skill loading cannot wait for interactive approval.
- Rewriting the command or changing permissions is unsupported and prevents execution.
- Prompt and agent hooks are unsupported for this event.


### Standalone Self-Hosted Agent Proxy

Administrators can now install, configure, run, and diagnose a standalone agent proxy through Claude Code. The CLI downloads and verifies the proxy version pinned to that Claude Code release, and setup guides you through choosing an account, storing the key, and configuring a systemd service.

```bash
claude self-hosted-agent-proxy setup
claude self-hosted-agent-proxy status
claude self-hosted-agent-proxy doctor
claude self-hosted-agent-proxy run
```

This requires an organization with standalone agent-proxy access and an agent-proxy key from Admin settings. The implementation targets Linux x86-64 and arm64 and pins proxy version `0.2.1`.

Setup recommends a separate account without sudo privileges. It shows privileged commands for you to run separately; updating Claude Code changes the proxy pin, and restarting the service applies it.


### Always Deliver Messages From Other Sessions

Held-message prompts now offer `Always deliver`, allowing subsequent eligible messages to arrive without approving each one individually. Session-scoped choices distinguish messages from your own sessions from messages sent by anyone who can reach the session.

You can review or turn off the session choice through `Always deliver in this session` in `/config`. Delivery still respects restrictions that cannot be overridden by the prompt.


### MCP Server Skills [Gradual Rollout]

Compatible MCP servers can provide skills that appear in the `/` menu as `server:skill`. Existing skills retain their names, so server-provided guidance is clearly identifiable.

```text
/server:skill
```

The rollout uses `tengu_wiggly_crystal`, which defaults to off. Servers must advertise the skills extension and use MCP protocol version `2026-07-28` or later.

- Team and Enterprise administrators must explicitly allow directly connected MCP skills with managed `disableDirectMcpSkills: false`.
- Model support, organization policy, and session type can further restrict availability.
- Connector skills have an additional `tengu_encapsulated_sphinx` gate, also off by default.
- Changed or unavailable server skill content is checked before loading, with guidance to reload or reconnect where appropriate.

## In Development


### Suggest Scheduling Frequently Used Commands

Claude Code contains a completed prompt flow for suggesting that a frequently used slash command run as a cloud scheduled task. It tracks use on three distinct days within a 14-day window and offers `Yes, draft the request`, `Not now`, and `Don’t ask again`.

Accepting drafts a request such as:

```text
/schedule run /my-command in this repo
```

It does not create a task immediately. The implementation checks eligibility, whether the command is tracked in a GitHub repository, and whether the account already has scheduled tasks.

Collection is behind `tengu_shiny_painting`, off by default. Display additionally requires the `card` variant of `tengu_magical_treehouse`, whose default is `off`.

## Other Changes

- Changed `sonnet` on Google Cloud’s Agent Platform and Microsoft Foundry to Sonnet 5.5, Foundry’s `opus` to Opus 5.5, and Foundry’s default model to Sonnet 5.5; standard Amazon Bedrock’s `sonnet` remains Sonnet 4.5.
- Changed Bedrock Mantle’s `sonnet` alias to Sonnet 5 instead of incorrectly resolving to Haiku 4.5; accounts without Sonnet 5 now receive an error.
- Changed Agent Platform’s `sonnet` and background requests to use `VERTEX_REGION_CLAUDE_5_5_SONNET`, falling back to `CLOUD_ML_REGION` or `us-east5`.
- Changed terminal and VS Code sessions moved to Sonnet 5 or 5.5 on Bedrock Mantle, Agent Platform, and Foundry to start in auto mode when no permission mode is set.
- Changed `--model default` and the Default picker entry to try an available older model when necessary, restricting auto-mode fallbacks to compatible models.
- Changed Foundry to treat Sonnet 4, Opus 4, and Opus 4.1 as retired, excluding them from step-downs and warning when explicitly selected.
- Changed the Claude apps gateway’s built-in second model to Sonnet 5.5, including Desktop’s default where policy excludes Opus 4.6.
- Changed `computer-use` into a reserved skill name on Macs with computer use enabled; conflicting custom skills or commands stop loading and trigger a rename notice.
- Changed SDK-hosted and `claude -p` mid-turn messages to count as user messages from Opus 4.8 onward when feature flags are unavailable; relayed text should use `isSynthetic: true`.
- Changed Desktop Code tab OpenTelemetry `service.name` to `claude-code-desktop`, and message-tool `tool_input` logging to record text length unless assistant-response logging is enabled.
- Changed self-hosted runner OAuth tokens to accept both `oat01-` and `oat02-` prefixes.
- Changed Desktop Code tab sessions using Anthropic’s API to ignore non-`claude` model overrides and context-window overrides below 200K supplied alongside a custom gateway address; use `/autocompact` for the latter.
- Changed plan mode in Desktop and VS Code to request approval when no auto-mode safety check can judge a command, for plans entered from Manual or Accept edits.
- Changed active sessions to retain their original sign-in profile and refuse requests when credential, organization, or API-address changes would move them elsewhere.
- Changed `awsCredentialExport` to time out after 10 minutes.
- Changed PgUp and Home to select No on destructive confirmation prompts, and `/feedback` drafts to open on `Not now` with separate report-only and transcript-sharing options.
- Changed tap-mode dictation to stop after 60 seconds without new words or 10 minutes total, retain text unsent, append on the next tap, and stop with an explanation when sending, editing, losing focus, or losing the connection or recorder.
- Changed `/schedule`, scheduling permission prompts, and `/loop` offers to use “cloud scheduled task”; `/routines` remains supported.
- Changed model switches initiated from mobile or claude.ai to preserve the previous model’s saved effort when the new model has none.
- Changed mod `PromptHint` input to omit the selected-text hint while the fullscreen footer displays a right-hand label.
- Added a persistent footer notice when a flagged message switches the session’s model; it remains until you choose a model with `/model`.
- Added applicable Cyber Verification Program access tiers beside the startup model name for claude.ai accounts.
- Added OpenTelemetry `assistant_response` events for text sent through SendUserMessage or Cowork’s message tool when `OTEL_LOG_ASSISTANT_RESPONSES=1`.
- Added CLI-backed save warnings in Desktop and VS Code explaining when `/compact` can preserve a partially saved session, and notices when resumed history was not loaded.
- Improved `/permissions` to reject invalid rules immediately and explain why they would otherwise be ignored at startup.
- Improved `/context` with shorter fullscreen output and a legend that states its unit once.
- Improved `/usage` speed and peak memory use with many recent sessions, and reduced memory use when resuming long conversations, discovering many MCP tools, or starting headless sessions.
- Improved computer-use setup so Screen Recording permission changes can restart Claude Code and resume the chat, and reduced context use before computer use is invoked.
- Improved macOS computer-use safety checks, which can refuse additional actions and make typing slower.
- Improved Code Mode guidance to confirm before discarding worktree changes, read artifacts before publishing, update existing artifacts, and explain that script variables are gone after resume.
- Improved Code Mode tool search to retain long MCP descriptions where they fit.
- Improved Linux image-paste errors to name the missing `wl-clipboard` or `xclip` package.
- Improved Windows Glob searches in large local folders on machines with at least six CPUs through parallel traversal and partial results when the time limit is reached.
- Improved Windows marketplace installation to retry temporarily locked downloads, and startup stability on some company-managed PCs.
- Improved compressed-response and proxy-size-limit failures with readable errors and recovery for long conversations whose requests and `/compact` previously failed with HTTP 413.
- Improved plugin installation checks to discard links that escape the plugin or cannot be verified, with warnings explaining affected files.
- Fixed `claude auth login` reporting success when credentials could not be saved; it now exits with status `1` and reports causes such as stale locks or a full disk.
- Fixed Read, file mentions, and compaction hanging on unwritten named pipes by failing after 20 seconds; oversized mentioned text files now report their size and how Claude can read them.
- Fixed turns ending with `Prompt is too long` after repeated compaction failures, added a shorter-summary request after three truncated summaries, and restored idle compaction for eligible subscribers.
- Fixed freezes from wildcard-heavy permission rules, endless hook output, oversized hook failure logs, flooded local MCP stdout, and extremely long unbroken `@` mentions.
- Fixed long rewind freezes after large tracked-file rewrites, and slow resume or `/stats` processing of transcripts with many damaged lines.
- Fixed keyboard lag while `/stats` reads large transcripts, including after closing it, and while debug logging handles excessive language-server stderr.
- Fixed SSE MCP reconnection after an event stream disappears or returns at a new endpoint, and preserved local MCP session IDs across Remote Control process restarts.
- Fixed Remote Control status during permission dialogs, MCP questions, and hosted `/compact`, cleared expired usage-limit states, and preserved Desktop’s “needs input” status after background reports.
- Fixed repeated loading of `CLAUDE.md` and rules after entering or resuming worktrees under `.claude/worktrees`, and incorrect completed-tool counts after declined permissions in restarted sessions.
- Fixed Linux Bash edit diffs marking unchanged symlinks as modified, and made Esc interrupt Bash while waiting for file diffs in large or slow repositories.
- Fixed `--fallback-model` family aliases being discarded by older-model allowlists, default-model rejection with unenforced lists, and ordered fallback through enforced older-model lists.
- Fixed cloud model fallback through gateways with unfamiliar rejection messages, Foundry fallback within an allowed model family, and upgrade offers naming models excluded by `availableModels`.
- Fixed Bedrock subagents failing when their model lacks a profile in the parent’s region by allowing the model’s own regional profile.
- Fixed Ctrl+C starting an unwanted turn or failing to exit when interrupted background agents have unread reports.
- Fixed `/install-github-app` reselecting workflows after Esc, dictated text beyond 10,000 characters being lost, and `--effort` being ignored with `--environment` in some environment-variable combinations.
- Fixed raw JSON parsing and abort errors during non-streaming API retries, and rare hangs when helper commands exceed their time limit.
- Fixed Esc failing to stop macOS computer use between actions; an Esc intended for the foreground app’s popup now also stops computer use.
- Fixed fullscreen text selection shifting the footer and copying the wrong line, stale Ctrl+R history rows with matching timestamps, and `meta`/`alt` chord unbindings leaving prefix keys active.
- Fixed PreToolUse approval reasons missing from terminal Read, Grep, Glob, Edit, and Write permission prompts.
- Fixed abandoned plugin-cache `temp_*` folders and corrected uncached-plugin guidance to use `/reload-plugins`.
- Fixed foreground Agent forks being reported complete before they finish in headless and cloud sessions, and empty sessions failing to move to the background.
- Fixed self-hosted runners’ first clone with conditional git configuration, distinguished a hung `git --version` from missing git, and changed no-argument setup on macOS and Linux to collect the environment key privately before starting Claude.
- Fixed normal replies beginning with phrases such as “You’ve used” being mistaken for usage-limit errors, and restored trailing conversation messages after crashes on third-party providers.
- Fixed NotebookEdit producing invalid notebooks after cell-type changes; converting cells with attachments into code is now refused.
- Fixed long imported Claude Design READMEs losing their lists of files to load.
- Fixed MCP task handles rejecting server task IDs longer than 128 characters; IDs up to 1,024 characters now work.
- Fixed concurrent task updates and deletions reusing IDs or reviving deleted tasks, and TaskGet treating completed tasks as blockers.
- Fixed Code Mode silently dropping tool inputs with lists over 4,096 items and freezing on oversized typed arrays, which are now refused.
- Fixed Code Mode leaving messages unanswered after Esc, losing the last reply when resuming interrupted scripts, and failing to run typed slash commands’ inline shell commands after background output.
- Fixed Code Mode failing to report background transitions and headless background-command time limits, waiting on stopped commands, delaying paused workflow resumes, and stalling subagents on scripts running longer than 10 minutes.
- Fixed Grep’s empty end-of-file matches, multiline output and line numbering in non-UTF-8 files, and `-A`/`-B` being ignored alongside `-C 0`.
- Fixed disabled built-in MCP servers producing failed connection telemetry or being counted by `/mcp reconnect all` and `/mcp disable all`.
- Fixed pasted image links and relative image paths appearing late and consuming an immediately pressed Enter.
- Fixed interrupted mod `turn.step` hooks displaying `user-cancel` as an error instead of `Interrupted`.
- Fixed `~/.claude.json` being reported corrupt during another session’s save, and Web Search rejecting empty or duplicate domain filters.

## Notes

Cloud deployments should review model availability before upgrading:

- On Foundry, deploy `claude-sonnet-5-5` or set `ANTHROPIC_DEFAULT_SONNET_MODEL` to a deployed model.
- On Agent Platform, replace Sonnet-specific region configuration with `VERTEX_REGION_CLAUDE_5_5_SONNET`; the old `4_5` variable no longer controls alias-based Sonnet requests.
- On Bedrock Mantle, enable Sonnet 5 before using `sonnet`.
- To prevent automatic selection of auto mode on affected cloud models, set `disableAutoMode` to `"disable"` in settings.

Rename custom `computer-use` skills or commands on affected Macs. When sharing hook settings with older installations, note that `PreSkillShellCommand` is new: version 2.1.331 and earlier open a startup dialog when settings name it.

Update observability filters for Desktop’s new `claude-code-desktop` service name, or set `OTEL_SERVICE_NAME` to retain your existing name. Message-tool text is logged only with assistant-response logging enabled.

Update self-hosted runner proxy rules and log scrubbers to recognize both OAuth-token prefixes and mask the entire token. The standalone proxy’s setup disables automatic updates in Claude settings; explicit `claude update` remains available, and the proxy service must be restarted to use the new pin.

For SDK-hosted or headless integrations that relay external text mid-turn, mark it `isSynthetic: true` so it is not treated as a direct user instruction.


Generated by `harness-investigations@b04e0c1-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
