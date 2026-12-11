# Changelog for version 2.1.331

## Summary

This release expands experimental Code Mode to more cloud providers, adds optional plugin dependencies and API connectivity diagnostics, and fixes interruptions, compaction, terminal rendering, and plugin updates. Beyond the published notes, the code adds work toward watching branches outside GitHub, checking background MCP tasks, and automatically resuming expensive conversations from summaries. Windows administrators should check registry policies before upgrading; a future release will also change the default update policy for managed plugin marketplaces.

## New Features


### Optional Plugin Dependencies

Plugins can now install companion plugins without making them mandatory. Plugin authors declare them in `.claude-plugin/plugin.json`:

```json
{
  "name": "my-plugin",
  "optionalDependencies": ["companion-plugin"]
}
```

Optional dependencies are installed and enabled alongside the declaring plugin, unless a companion sets `defaultEnabled` to `false`. You can disable or uninstall them independently, and a failed optional installation does not prevent the main plugin from working.

- Bare names resolve against the declaring plugin’s marketplace.
- Version ranges select an installation version but do not enforce continued compatibility.
- No loading order is guaranteed.
- A plugin listed in both `dependencies` and `optionalDependencies` remains required.


### API Connectivity Diagnostics

`claude doctor` now includes an `API connectivity` section, helping distinguish API reachability problems from authentication, proxy, and configuration issues.

```bash
claude doctor
```

It reports the HTTP status or connection error when it can test the endpoint. When it cannot safely or meaningfully test—for example, because the session uses a cloud provider, managed settings have not loaded, or the route requires an unsupported authentication helper—it explains why no test was sent.


### Gateway Group Selection with JSONPath

Claude apps gateway administrators can use `oidc.groups_jsonpath` to extract group names from nested objects or filter a list before selecting its values.

For example, in an existing gateway configuration:

```json
{
  "oidc": {
    "groups_jsonpath": "$.groups[?@.type=='team'].name"
  }
}
```

The supported JSONPath subset includes named properties, bracketed property names, `[*]`, and equality filters such as `[?@.field=='value']`. It does not implement all of RFC 9535. Use this instead of a custom `oidc.groups_claim`.


### Code Mode on More Cloud Providers

Experimental Code Mode now works in terminal sessions using Amazon Bedrock, Google Cloud’s Agent Platform, Microsoft Foundry, and Claude Platform on AWS. Claude can use scripts to coordinate tool calls on these providers, rather than being limited to the previously supported API routes.

Code Mode remains an explicit opt-in. For example, enable it in your user settings:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_CODE_MODE": "1"
  }
}
```

Provider authentication, model support, and administrator restrictions still apply; this does not enable every custom endpoint or headless configuration.


### Uncompressed Responses for Problematic Proxies

Set `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION=1` to request uncompressed model responses when a proxy cuts compressed responses off:

```bash
CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION=1 claude
```

This is a workaround for affected network paths. Upstream does not yet advise using it with self-hosted runners or Remote Control.


### Proxy-Side Hostname Resolution for Gateway Sign-In

Gateway administrators can set `CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME=1` with `oidc.use_proxy: true` and `HTTPS_PROXY` to send HTTPS identity-provider hostnames to the proxy without resolving them locally.

Hosts matched by `NO_PROXY` still connect directly. For proxied identity-provider requests, the proxy’s destination restrictions replace the gateway’s local address check, so its allowlist must cover the required identity-provider endpoints and reject unsafe destinations.

## In Development


### Branch Watching Beyond GitHub

The existing `/ship` and `/steward` implementation gains a substantial alternative path for repositories that `gh` cannot handle. It can watch an already-pushed branch using Git, compare it with a base branch, and work through conflicts. For HTTPS remotes on `gitlab.com`, `bitbucket.org`, and `dev.azure.com`, it also contains readers for checks and review comments using Git’s saved credentials.

The implementation is wired into the commands, but command availability remains behind `tengu_ancient_backus`, which defaults to off. Where available, a base can be named explicitly:

```text
/steward origin/main
```

This path requires Git 2.38 or newer and a non-shallow checkout. Without supported host access, it cannot see CI or review comments and relies on branch state to decide when the work has landed. Host API access is read-only; the implementation does not post replies or rerun checks on those services.


### Background MCP Task Status and Questions

Two new tools let Claude check a background MCP task’s server-reported status when you ask, and display a question that the task needs you to answer. This includes checking whether a requested cancellation has actually taken effect.

Both tools have schemas, user-facing messages, and tool registration, but remain behind gates that default to off: `tengu_fuzzy_teapot` for status checks and `tengu_quirky_goblet`, plus additional MCP task gates, for questions. Status checks are deliberately limited rather than exposed as continuous polling.


### Automatic Summary-Based Resume

A new resume path can automatically compact a conversation whose prompt cache has expired when restoring the full context would consume substantial usage. It reuses a prepared summary when available, otherwise announces the compaction and offers Esc to keep the full conversation.

This is wired into terminal resume handling but remains behind `tengu_eager_brooks`, off by default, and the existing quota-warning eligibility checks. The visible notices distinguish generating a summary from resuming an already-saved one.

## Other Changes

- Changed the announced future policy for managed `extraKnownMarketplaces`: a release on or after November 30, 2026 will enable automatic updates by default unless an entry sets `"autoUpdate": false`.
- Changed Windows startup to honor registry-managed settings before `managed-settings.json`; an `HKLM` policy takes precedence, and an invalid value can prevent startup.
- Changed confirmations for stopping `/ide` auto-connect and running `/clear`, `/compact`, or `/rewind` from a subagent view to list Yes first while still selecting No initially.
- Changed `PermissionDenied` hook guidance so `retry: true` asks Claude to repeat the refused call only when the user requested that action.
- Added a notice when tap-mode dictation stops after 15 seconds without recognized speech or reaches its two-minute limit.
- Added `gen_ai.usage.*`, `gen_ai.response.model`, and `gen_ai.operation.name` to exported `claude_code.llm_request` trace spans, including prompt-cache tokens in `gen_ai.usage.input_tokens`.
- Improved startup by reusing a recently fetched model list and avoiding an unnecessary Git wait outside repositories without `.claude/settings.local.json`.
- Improved typing responsiveness in screen reader mode, especially during long sessions.
- Improved the first Bash command’s startup speed on Windows machines without custom shell startup files.
- Improved plugin auto-update notices to distinguish updated plugins from newly installed dependencies.
- Improved Code Mode tool search to retain more of an MCP tool’s description, including limits, formats, and defaults.
- Improved Console sign-in links in `/login` and `claude auth login --console` by making them much shorter.
- Improved artifact listings to identify web pages, reducing attempts to open them through the Claude Docs connector.
- Improved folder trust prompts in short terminals, keeping choices compact and long folder paths visible.
- Improved MCP diagnostics to show `skill list incomplete` and retain previously discovered skills after some transient discovery failures.
- Fixed malformed replies from local or WebSocket MCP servers leaving tool calls hanging for up to 30 minutes.
- Fixed headless runs, including scheduled runs, reporting an active terminal during their first minute instead of whether a mobile push was requested.
- Fixed `/install-github-app` skipping repository selection after setup warnings and Esc failing to return from workflow selection or sign-in.
- Fixed narrow-window tool results missing an ellipsis, Markdown stars appearing in `/permissions`’ Auto tab, and forked-skill stop-hook reasons appearing twice.
- Fixed `/diff` hiding key hints or failing to select files at terminal heights of 24–26 rows, and omitting `git add -N` files before a repository’s first commit.
- Fixed short-terminal rendering across the first-run theme picker, `/usage`, other tall screens, and fullscreen `/bug` confirmation choices.
- Fixed `/compact` and automatic compaction losing summary content when it contained certain XML tags.
- Fixed Claude receiving no explanation when Agent permission rules discard a queued message to an already-ended subagent.
- Fixed a Remote Control message appearing above the reply that was still finishing when the message arrived.
- Fixed Stop hooks reading a transcript before its final reply was saved in Claude Desktop; SubagentStop hooks now wait for that write too.
- Fixed turns and subagents failing after a response went silent during thinking by retrying the request once.
- Fixed Esc and Stop taking a minute or longer to respond when a cloud or network file read stalled.
- Fixed resumed Code Mode sessions losing thinking and prompt-cache continuity after permission-mode changes, while preserving script limits from sessions begun in an asking mode.
- Fixed Code Mode repeatedly sending requests when a `!` or slash command was entered during a running script.
- Fixed Code Mode losing the middle of long script output by giving Claude a path to the complete text, and supplying script capability instructions with `--bare`.
- Fixed interrupted plugin updates leaving partial installations that later loaded without some skills or components.
- Fixed Windows plugin sessions repeatedly requesting permission for file writes on FAT32 and exFAT drives.
- Fixed notebook reads failing on null outputs or error outputs without a traceback.
- Fixed rewind deleting files after an earlier restore operation failed.
- Fixed Auto mode refusing calls to stop `/loop`, which could leave another wake-up scheduled.
- Fixed Workflow agents leaving background shells and MCP servers running after returning their report.
- Fixed Windows `/desktop` downloading an older installer or requesting an update because an obsolete installation folder remained.
- Fixed plugin and marketplace CLI commands hanging silently when managed settings required an approval they could not display.
- Fixed `Agent(model:*)` rules blocking follow-up messages to subagents started without an explicitly named model.
- Fixed PermissionRequest hooks failing to save `Skill(name:*)` allow rules outside local settings.
- Fixed pooled group-budget messages suggesting users raise their own limit, and recent administrator approvals being reported as a newly sent request.
- Fixed hold-to-talk dictation ending early and losing words while Claude Code was busy.
- Fixed custom API responses with a missing tool name crashing the session; the affected call now returns an error.
- Fixed freezes on some model replies and quoted text being omitted or displayed twice.
- Fixed Windows startup rejecting registry-managed settings containing non-ASCII characters, possible crashes under severe memory pressure, and Remote Control omitting a new subagent’s steps.
- Fixed `@file#10-12` attaching the entire file instead of the requested lines.
- Fixed artifact invitation links being treated as artifact links; Claude now asks you to accept the invitation and provide the artifact’s own link.
- Fixed sandboxed Bash commands failing to start on a full temporary disk when filesystem rules excluded that directory.

## Notes

For managed marketplaces that should remain manually updated, add `"autoUpdate": false` to the relevant entry in managed `extraKnownMarketplaces` before adopting the future default. The release notes announce this for a later release; it is not an unconditional default change in 2.1.331.

On Windows, validate registry-managed settings before upgrading, especially `HKLM` policies. Fix malformed registry values at their source: changing `managed-settings.json` will not override an `HKLM` policy.

For the reordered confirmations, use the displayed labels rather than remembered arrow-key sequences: Down then Enter now selects No. Hook authors using `PermissionDenied` with `retry: true` should also account for the narrower retry instruction.


Generated by `harness-investigations@b04e0c1-dirty` using codex `gpt-6.1-sol` (medium effort)
Inputs: astdiff, strings, module sources, release notes
