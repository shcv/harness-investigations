# Changelog for version 2.1.337

## Summary

You can now install plugins directly from Git addresses in the terminal, and supported Desktop, cloud, and Remote Control sessions can move running skills into the background. Headless runs now fail with exit code `1` when auto mode leaves actions unchecked, and the CLI retires the Artifact tool’s `preview` and `room_send` actions. The published notes omit those Artifact removals, an account-gated beta for testing `/code-review` against your own repository history, and a new `/config` control for how soon messages can wake Claude after you stop it.

## New Features


### Install a plugin from a Git address

Type or paste `/plugin install` followed by a Git SSH address, an HTTPS Git URL, or an `owner/repo` shorthand. Claude Code adds the repository as a marketplace in your user settings and installs and activates its plugin in the current session if the marketplace contains exactly one.

```text
/plugin install owner/repo
```

For a marketplace with several plugins, Claude Code lists their names. Choose one with `/plugin install <name>@<marketplace>`. If Claude Code interprets an HTTPS address as a regular URL, add `.git` to the repository address.


### Send a running skill to the background

Choose `Run in background` for a running skill in a Desktop, cloud, or Remote Control session to free up the conversation while the skill continues. The action is unavailable on third-party providers. Skill authors can keep a skill in the conversation by adding `background: false` to its frontmatter.


### Scrollable mod panes and picture buttons

Mod panes can use `overflowY="scroll"`, and their Markdown can contain clickable file paths. A single `Button` can wrap `Box` and `Image` elements as one interactive control. A running `Progress` shows a spinner, and `ui.key` can receive unbound key chords.


### Message delay after Stop [Gradual Rollout]

In `/config`, `Message delay after Stop` controls how long messages from other sessions wait before they can wake Claude again. In cloud sessions, the delay also applies to notifications. The choices are `off`, 10 seconds, 30 seconds, 1 minute, and 2 minutes, with 30 seconds as the default. Cloud changes take effect the next time a session starts or wakes.

The local and cloud controls use separate server flags, `tengu_peppy_finch` and `tengu_whimsical_crayon`. Both default to off.

## In Development


### Code review evaluations

`/eval-builder` helps you build an evaluation set from your repository’s past bugs, reverts, and fixes. The CLI can run paid `/code-review` passes on those cases, measure how often the reviewer catches expected findings and raises unnecessary findings on healthy changes, and compare runs as you tune `REVIEW.md`. The implementation also supports held-out test cases, a cost cap, and resuming an interrupted run.

```bash
claude code-review eval init
claude code-review eval run --sample 6
claude code-review eval show --compare
```

The commands are wired up for beta accounts through `tengu_melodic_tide`, which defaults to off. The CLI’s access message calls for signing in to an eligible account with telemetry enabled. Running reviews also requires trusting the repository’s top-level folder.


### Approving moved or newly installed programs

Claude Code can remember where it found programs it launches itself, such as `git` or `bwrap`, and warn when `PATH` points to a different copy. With the feature enabled, `claude accept-program` lists detected changes. Run `claude accept-program /absolute/path/to/git` in your own terminal and restart Claude Code to accept an intentional move.

The command is registered, but saved program paths depend on `tengu_delegated_alpaca`, which defaults to off. This implementation excludes Windows.

## Other Changes

- Changed `claude -p` and CLI-backed SDK runs to report `is_error: true` and exit `1` when auto mode leaves actions unchecked. Set `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` to opt out.
- Removed the Artifact tool’s local `preview` and live-event `room_send` actions, along with the `CLAUDE_CODE_ARTIFACT_PREVIEW_EMULATOR` and `CLAUDE_CODE_ARTIFACT_ROOM` switches.
- Changed `claude plugin configure`, `claude plugin install --config`, and `/plugin install` to reject options for plugins blocked by your organization.
- Changed `←` and `/background` to refuse backgrounding when `CLAUDE_CODE_OAUTH_TOKEN` belongs to a different organization from the saved login.
- Changed Enterprise Admin Console sign-in to retain the computer’s managed allow rules and default permission mode, and to retain its status line and MCP server configuration unless the console supplies its own.
- Changed `allowedMcpServers` to exempt Claude Code’s built-in Artifacts server. `deniedMcpServers` and the organization’s Artifacts setting can still block it.
- Changed folder trust handling to ask again when an earlier approval does not cover the folder, and to keep its scheduled tasks, allow rules, project plugins, and agent hooks off until it is trusted.
- Changed self-hosted runners to release reopened sessions with nothing to run at `--release-idle-session-min` if that deadline comes first, and added a `ready_idle_sessions` metric.
- Changed self-hosted runners to report when their host requests another model provider, defaults to plan or accept-edits mode, or disables auto mode through managed settings.
- Changed most in-conversation warnings, errors, and notices to start with `∷`.
- Changed numbered shortcuts to leave pasted digits and digits recalled from prompt history in the composer as text.
- Changed fullscreen clicks that focus the terminal window to also activate the tab, agent row, or suggestion under the pointer.
- Changed `←` to open the agent view on the first press after you empty the prompt or navigate prompt history.
- Changed dialogs to use less vertical space, including borderless text fields and more compact output style and theme menus.
- Added `built_in: true` to MCP server details in tool hook inputs for host-provided servers, including Claude Desktop servers that can run commands or control the computer.
- Improved auto-mode diagnostics on gateways, cloud providers, and self-hosted runners to explain when the safety check is refused or may be blocked, and who can address it.
- Improved auto mode’s handling of short replies such as `yes` by considering Claude’s preceding question in more sessions, including Remote Control and Team and Enterprise cloud sessions.
- Improved delivery of streamed replies by detecting corruption earlier, reducing tool calls made with incomplete input.
- Improved MCP tool recovery after compaction on third-party providers and in sessions with telemetry or feature flags disabled.
- Improved memory use in terminal, Desktop, VS Code, and `claude -p` sessions, including long fullscreen sessions where Code Mode makes many MCP calls.
- Improved the clicked-file viewer with end-of-file scrolling and keyboard focus via `Ctrl+X Tab`. Reply paths are underlined only where the viewer can open them.
- Improved mod panes so tabs retain their scroll positions, hidden tabs are counted as `+N more`, and `PgUp` and `PgDn` scroll while a text field has focus.
- Improved plugin loading so an open session can pick up installs from another terminal or a `SessionStart` hook without `/reload-plugins`.
- Improved dialog key hints, including what a second `Ctrl+C` will do, and made shell and plan-mode permission prompts more compact.
- Fixed Artifact sharing descriptions and publish prompts that called pages private even when other people could open them.
- Fixed compaction dropping Git branch and status context when `git status` is slow, and fullscreen transcripts losing pre-compaction messages after `/tui`, resume, or a return from agent view.
- Fixed shell mode mishandling indented multiline commands copied from replies or running a long pasted `!` command twice when pasted again to expand it.
- Fixed long diffs with tabs or many small hunks freezing with syntax highlighting off, and `/diff` showing `No diff content` when Git color is set to `always`.
- Fixed cloud and `claude remote-control` edit diffs sometimes showing a different file when the filename contains brackets or `*`.
- Fixed worktree sessions and subagents refusing commands that name paths or branches such as `tests/eval` or `x/source`.
- Fixed `/loop` and other session-only scheduled tasks running twice after a fork while the original session was still open.
- Fixed background sessions being restarted as `Session not responding` during slow startup, or replaying a turn cancelled before Claude’s reply began.
- Fixed background subagents failing to wake when a Monitor watch ended, and stopped `Claude is waiting for your input` notifications while an agent is waiting on its own command or monitor.
- Fixed cloud and self-hosted sessions misreporting resumable workflows as lost, and cloud sessions losing post-compaction messages when an earlier message replayed after restart.
- Fixed in-process teammates displaying the lead’s effort level and using it for compaction even when the teammate had its own level.
- Fixed self-hosted runner resume with `--push-outcome-on-release` falling back to no branch after Git refuses the pushed branch, when the local branch has no unpushed commits.
- Fixed empty Remote Control sessions lingering when Claude Code was killed before the first prompt, and teleporting opening a blank session when there was nothing to copy.
- Fixed read-only helper processes from IDE extensions and Desktop appearing in `/list-agents` and `claude agents` as sessions that could receive messages.
- Fixed voice dictation staying active during `Ctrl+G` or `Ctrl+Z`, and falling back to English for region-qualified language settings such as `Português (Brasil)`.
- Fixed session names splitting Persian, Urdu, or Hindi words or joined emoji at zero-width joiners and non-joiners, and cloud sessions failing to recognize attachments named like `報告.txt`.
- Fixed startup and printed resume commands rejecting some old tool names and bare `*` entries in `--allowedTools` or `--tools`, a regression from 2.1.333.
- Fixed cloud sessions at a usage limit repeatedly sending rejected requests when notifications arrive, and Enterprise Admin Console gateway sign-ins missing spend warnings and the limit in `/usage`.
- Fixed organization-managed Bedrock proxy sign-in so `/login` can restart into the conversation, and fixed `claude auth login` losing a fresh sign-in after slow token renewal.
- Fixed headless `--model default` on Amazon Bedrock Mantle when the newest Opus model is unavailable, and made requests retry without the advisor when the API rejects its model.
- Fixed auto mode asking for approval for most actions it cannot check in VS Code, Desktop’s Code tab, and background agents.
- Fixed background notifications from attached Terminal.app sessions triggering a macOS prompt to control Terminal.
- Fixed macOS computer use failing to type multiline text with a trailing newline, or selecting all text instead of pasting, copying, or saving on some keyboard layouts.
- Fixed long Git Bash commands being truncated on Windows, improved temporary-folder `cd` and error reporting in affected setups, and fixed child commands sometimes surviving Claude Code’s exit under load.
- Fixed `/feedback`, `/bug`, and `/share` getting stuck on `Submitting report…` and losing text when report preparation fails. `/feedback` also handles answer clicks and says when a transcript was left out.
- Fixed MCP sign-in from VS Code, Desktop, or Remote Control clearing another session’s working sign-in, and fixed `/mcp` and `/plugin` actions targeting stale server state.
- Fixed MCP refusal of emails, messages, and calendar invites containing both your email address and an SEC link, and fixed beta MCP skills disappearing after a rate-limited startup request.
- Fixed menus and surveys ignoring early keystrokes, fullscreen controls ignoring early clicks, and mod redraws dropping clicks, typed text, or selections while a hook is running.
- Fixed `Ctrl+R` opening prompt history behind a slash-command screen and two presses of `Ctrl+C` exiting Claude Code from the thinking-mode picker.
- Fixed fullscreen transcript search reporting a match without scrolling to it, and fixed a crash when cancelling a `Ctrl+O` search started deep in a long message.
- Fixed `/code-review` skipping `REVIEW.md` rules beyond 150,000 bytes, in folders with brackets or parentheses, or across large repositories.
- Fixed `/plugin help` failing to leave its command list on screen, `/plugin tag` hanging or interpreting report text as Markdown, and the plugin usage page omitting skills and their context cost.
- Fixed marketplace removal disabling plugins when removal was refused or uninstalling plugins absent from the confirmation, and added an error when `/plugin` cannot save a computer-use change.
- Fixed `/desktop` exiting when transcript saving is off, and made it name launch flags Desktop will skip.
- Fixed transcripts being lost at exit when `claude` runs in a terminal opened by another Claude Code session, and read-only Desktop side chats incorrectly reporting that `CLAUDE.md` and rules files disappeared.
- Fixed the Artifact tool’s gateway sign-in error telling users to unset a required credential, and fixed newly generated pages recording the page-load time for timed entries. Existing pages retain their original behavior.
- Fixed clicked file paths breaking after Claude changes directories, and restored terminal titles with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` set.
- Fixed the CLI losing its VS Code connection after an editor reload and missing new editor errors after a reload or `/clear`.
- Fixed many cases where an earlier flagged message prevented later messages from going through.

## Notes

- If a script consumes `claude -p` or CLI-backed SDK results, handle `is_error: true` and exit code `1` even when a final answer is present. Structured output marks affected entries in `permission_denials` with `auto_mode_unchecked`. Use `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` if the script needs the previous exit behavior.
- If you use `allowedMcpServers` to control Artifacts access, use `deniedMcpServers` or your organization’s Artifacts setting to block the built-in server.
- If you need to background a session started with `CLAUDE_CODE_OAUTH_TOKEN`, start Claude Code with a saved login for the same organization or relaunch without the variable to use the saved login.
- If you relied on Artifact `preview`, open the published page and use `verify` to check browser diagnostics. Remove `room_send` calls from CLI workflows that used them to broadcast live events.
- If you used `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` to suppress terminal title generation, set `CLAUDE_CODE_DISABLE_TERMINAL_TITLE=1`. Title generation makes a model request.


Generated by `harness-investigations@a772354-dirty` using codex `gpt-6.2-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
