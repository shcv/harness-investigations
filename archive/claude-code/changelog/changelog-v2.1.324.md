# Changelog for version 2.1.324

## Summary

Claude Code starts rolling out local session archiving, editing queued cloud messages, and pinning plugin marketplaces to Git commits. On macOS and Linux/WSL, sandboxed Bash now follows the regular permission flow by default, and managed plugin configurations that use `pluginDigests` need to move to marketplace declarations and plugin ordering. `/teleport` adds checks around worktrees, stashes, and which account can move a session.

## New Features


### Archive local sessions [Gradual Rollout]

Open `/resume` or run `claude --resume`, highlight a session, and press `Ctrl+E` to archive or unarchive it. Archived sessions are hidden by default. Press `Ctrl+S` to show them. This is controlled by `tengu_tender_wren`, which defaults to off.


### Edit queued cloud messages [Gradual Rollout]

In a terminal attached to a cloud session, press Up while Claude is still working to select a queued message, then press Enter to take it back into the prompt for editing. Claude Code reports when the message is already on its way or when it cannot confirm that the session took it back. This is controlled by `tengu_lazy_creek`, which defaults to off.


### Pin a plugin marketplace to a commit [Gradual Rollout]

Set `ref` on a Git or GitHub marketplace source to a full lowercase commit ID. This keeps refreshes and automatic updates on that commit. A branch or tag in the repository must contain it. Official Anthropic marketplaces still follow branches or tags, and plugins fetched from a separate remote source need their own `sha` to stay pinned. The `tengu_tender_raven` gate defaults to enabled.


### Manage training consent in the terminal [Gradual Rollout]

Eligible Pro and Max users can use `/privacy-settings` to review and save the `Help improve our AI models` choice through the new consent service. Eligible sign-ins can also show the choice during onboarding or when updated terms require a response. The `tengu_generic_flask` gate defaults to off, and the in-terminal flow requires a sign-in with the consent permission.

## In Development


### Animated chat backdrops

The bundle includes `/custom-theme` to preview and apply animated backdrops, either per project or with a trailing `session` for the current chat. `/fireworks` starts a short effect, and `/fireworks auto off` disables the automatic show triggered when Claude says “merged” with a theme active. Command registration is wired to compatible hosted chat surfaces. The standalone terminal has no entry point for these commands in this build.


### Microsoft MXC Windows sandbox backend

The bundled sandbox runtime can probe and launch a Microsoft MXC container and reject configurations the host cannot enforce. The CLI still uses `srt-win` on native Windows. The new backend selection is present in the runtime and has no CLI settings entry point in this release.

## Other Changes

- Changed `sandbox.autoAllowBashIfSandboxed` to default to `false` on macOS and Linux/WSL. Explicit settings still take precedence.
- Changed `sandbox.failIfUnavailable` to let Anthropic-hosted cloud sessions start in their isolated container with a warning. The command sandbox’s filesystem and network rules do not apply there.
- Changed native Windows sandbox setup to grant access to per-user tool directories and selected configuration files. The rest of the profile stays closed unless explicitly allowed.
- Changed `.mcp.json` approvals in `enabledMcpjsonServers` to require the exact server name.
- Changed managed `blockedMarketplaces` entries that name a branch or tag to also block full commit pins for that repository.
- Removed enforcement of `pluginDigests`. Existing settings files containing it still load.
- Removed the interactive `/plugin eval` skill-trigger checker. The separate `claude plugin eval` case runner is still available.
- Improved `/teleport` checks for active turns, worktree mismatches, and stash failures. Move messages also explain when scheduled work, local changes, or an oversized plan will stay behind.
- Improved Remote Control and view-only auto-upload so a shared connection stops when the terminal switches conversations, including when Claude Code cannot verify whether the old connection was shared.
- Improved usage-credit prompts with clearer distinctions between exhausted credits, monthly spend limits, and organization caps, plus a `Switch models` option where available.
- Improved connector file transfers with stricter MCP upload compatibility checks and clearer messages about whether a file arrived, partially transferred, or can be retried.
- Added a notification when a background MCP task needs an answer. Open the task in `/tasks` and press Enter to respond.
- Added `CLAUDE_CODE_PLUGIN_MCPB_DIR` to set the extraction directory for plugin MCP bundles.
- Improved voice input errors so they distinguish a silent microphone, a failed connection, and audio with no detected speech.
- Improved `/insights` when no sessions qualify by explaining the minimum conversation length and message count.
- Fixed `claude purge -i` opening a picker when output is redirected and the confirmation prompt would be invisible.
- Fixed approved plan saves that fail on disk so the session can continue from the approved text and tell you where the save failed.

## Notes

To preserve automatic approval for sandboxed Bash on macOS or Linux/WSL, explicitly set `sandbox.autoAllowBashIfSandboxed` to `true`, or choose the auto-allow option in `/sandbox`.

For managed plugins previously configured with `pluginDigests`, enable the plugin in managed settings, declare its marketplace with a remote source, and list the plugin in `prependPlugins` or `appendPlugins` to grant organization-tier status.

For plugin evaluations, move interactive skill-trigger checks to cases that `claude plugin eval` can run. Use `claude plugin eval init --bare <name>` to create a case template.


Generated by `harness-investigations@3208d7e-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources
