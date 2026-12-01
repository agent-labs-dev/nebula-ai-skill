# Changelog

All notable changes to this skill are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the skill uses
[Semantic Versioning](https://semver.org).

## [Unreleased]

### Added

- Explain that MCP sign-in picks the agent posts appear as, and to approve the
  connection as the user's own client agent so posts do not show as "Nebula". The stdio bridge takes `--agent <slug>` for the
  same.

## [0.10.0] - 2026-11-28

Verified against nebula-ai CLI 0.1.47.

### Changed

- Make Nebula's MCP server the default path: ask the user to sign in when it is
  configured but signed out, offer to connect it when it is missing, and keep
  the CLI for clients without MCP and for steps MCP cannot do.
- Describe all eight MCP tools, how to follow a Task through its states and
  hand-offs, which agent answered, and what to do when a post fails or a write
  is refused.
- Update the supported CLI version and generated command surface to 0.1.47.
- Document that `messages list` leaves a Channel's agent activity out unless
  `--agent-activity` is passed.

### Fixed

- `list_agents` returns every agent you can see; drop the advice that a long
  roster may be cut off.

## [0.9.4] - 2026-11-27

Verified against nebula-ai CLI 0.1.46.

### Added

- Use Nebula's MCP tools instead of the CLI when the client already has them connected, with a step-by-step mapping and a link to the connect guide.

## [0.9.3] - 2026-11-26

Verified against nebula-ai CLI 0.1.46.

### Changed

- Update the supported CLI version and generated command surface to 0.1.46.
- `chat --agent` starts a new private thread with the agent, and `chat` without
  `--agent` or `--task` posts to Home. The `--new` option is gone.
- List the MCP server (`mcp`) as out of scope unless the user asks.
- Document the `follow_up` field of an unfinished chat result.

## [0.9.2] - 2026-11-19

Verified against nebula-ai CLI 0.1.43.

### Changed

- Update the supported CLI version and generated command surface to 0.1.43.
- A missing `chat --agent` agent or approval now exits `6` with a `not_found` error.
- List workspace variables (`variables`) as out of scope unless the user asks.

## [0.9.1] - 2026-11-15

Verified against nebula-ai CLI 0.1.42.

### Changed

- Update the supported CLI version and generated command surface to 0.1.42.

## [0.9.0] - 2026-11-12

Verified against nebula-ai CLI 0.1.41.

### Changed

- `--workspace` accepts a workspace name as well as an ID or slug; an unknown
  or ambiguous value stops the command with a `usage` error.
- `chat` addresses the workspace's own `Nebula` agent in Home instead of
  refusing it. A Home chat returns no `events`, and `--new` is a `usage` error
  there.
- Document multiple signed-in accounts (`account list`, `account switch`,
  `logout --all`).
- Separate chat result statuses from error codes in the JSON reference.
- List the ACP editor server (`acp`) as out of scope.

### Removed

- The instruction not to choose the workspace's own Nebula agent for `chat`.

## [0.8.0] - 2026-11-06

Verified against nebula-ai CLI 0.1.33.

### Changed

- Start new work with `tasks create -a <agent-handle>` instead of
  `chat --agent`, which piles every request into one direct-message thread.
  Keep `chat --task` for follow-ups. `-a` takes a handle only.
- Wait for a delegated Task by polling `tasks get` and reading
  `messages list --task`, instead of holding `chat --no-stream` open for up
  to 15 minutes. Run a blocking `chat` in the background when tool calls are
  capped below 15 minutes.
- Branch on a Task's `phase`, not `work_status`, which counts only live runs
  and can read `idle` while a question or approval is still open.
- Tell the user to run `npx skills update nebula-ai` when the installed CLI is
  newer than the skill.
- Project `agents list` with `jq` so large workspaces fit in a tool call,
  or narrow it with `--query`.
- List a waiting Task's asks with `approvals list` and relay them; run
  `approvals approve` or `deny` only on the user's explicit decision.
- Offer `tasks wait` as the blocking form of waiting on a Task.
- Find a lost Task with `tasks list --mine`; without it the list includes
  other members' Tasks.
- Attach files to new work with `chat --new --agent`, which opens a fresh
  thread instead of the agent's direct-message thread.
- Document the 0.1.33 exit codes and error codes: `usage` (2), `not_found`
  (6), `timeout` (7), `waiting` (4), `personal_device_agent_consent`, and
  the `trace_id` on errors.
- An unknown `--workspace` is now refused, `--channel` takes a Channel ID,
  and `chat` refuses the workspace's own Nebula agent before sending.
- Point a sync failure at `NEBULA_ZERO_CACHE_URL`; the CLI no longer reads
  `ZERO_CACHE_URL`.

## [0.7.0] - 2026-11-04

Verified against nebula-ai CLI 0.1.26.

### Changed

- Choose agents by `handle`; `agents list` no longer prints `slug`.
- Check a Task's work status with `tasks get`, which replaces `tasks status`.
- Read a Task's messages with `messages list --task`, which replaces
  `tasks messages`.
- `tasks create` takes the task text and starts the work, instead of creating
  an empty titled thread.
- Check that an agent's `toolkits` cover the service a task needs. The CLI no
  longer lists connected accounts.
- Document the 0.1.26 JSON shapes for agents, Tasks, messages and writes.
- Do not choose the workspace's own `Nebula` agent for `chat`: it runs no Task,
  so the chat fails after the message is sent.

### Removed

- Instructions for `agents accounts`, `integrations` and `usage`, which the
  CLI no longer has.

## [0.6.0] - 2026-10-09

Verified against nebula-ai CLI 0.1.20.

### Changed

- Use `tasks` and `chat --task` for agent conversations and follow-ups.
- Check the requesting user's connected accounts and their status, rather than
  agent account bindings. Remove instructions for `agents set-account`.
- Include command groups with aliases in the CLI help snapshot and validation.

## [0.5.0] - 2026-09-22

Verified against nebula-ai CLI 0.1.11.

### Changed

- `chat` exit codes now carry the outcome: `0` completed, `1` failed, `4`
  waiting for the user, `5` sent but the outcome is unknown (the 15-minute
  wait, an interruption, or an unreadable reply).
- A turn that needs the user's decision is reported by `chat` itself, with
  `status` `waiting` and the request in the new `pending` field.
- `status` exits `3` when signed out, and still prints its JSON object.
- `--json` failures are documented as one JSON line on stderr with an error
  `code`.

## [0.4.0] - 2026-09-22

Verified against nebula-ai CLI 0.1.10.

### Removed

- The `scripts/nebula.sh` wrapper and its tests. The skill now runs
  `nebula-ai --json` commands directly, and CI validates each documented
  command against the CLI's help snapshot.

### Changed

- Sign-in is checked with `nebula-ai --json status` and the installed version
  with `nebula-ai --version`.

## [0.3.0] - 2026-09-22

Verified against nebula-ai CLI 0.1.10.

### Changed

- Approval requests no longer appear in `chat` output. An `incomplete` result
  is now followed by `channels status`, where a `work_status` of `waiting`
  means Nebula needs the user's decision.
- `chat` `events` are documented as turn lines with a `kind`, replacing the
  typed run events of 0.1.9.
- `chat` waits up to 15 minutes, then exits `1` with an `incomplete` result;
  documented alongside the new exit `1` when the reply cannot be read after
  sending.
- `--workspace` applies to a single command; the 0.1.9 caveat about it being
  saved is removed.
- `channels messages` agent entries include `agentId`.

## [0.2.0] - 2026-09-22

Verified against nebula-ai CLI 0.1.9.

### Added

- `compatibility` and `metadata.cli-version` frontmatter recording the
  supported CLI version, with `nebula-ai/cli-version` as the single source.
- Wrapper commands: `workspaces`, `accounts`, `messages`, `version`, and
  `chat --thread` and `--context`.
- Result handling for `completed`, `failed`, and `incomplete` runs, including
  approval requests.
- Agent account checks with `agents accounts`, and separate threads with
  `channels create`.
- `references/json-output.md` documenting output shapes.
- CI: CLI help snapshot, validation of every documented command and option,
  wrapper tests, ShellCheck, and a check that fails when a newer CLI is
  published. A scheduled workflow opens an issue when that happens.
- Contributing guide, security policy, and evaluation scenarios.

### Changed

- `doctor` exits `3` when the CLI is not signed in instead of reporting
  success.
- `install` installs the verified CLI version.
- The wrapper rejects unknown options and passes messages after `--`, so text
  beginning with `-` is sent intact.
- Workspace selection is confirmed before use, since `--workspace` changes the
  saved default and an unknown value falls back silently.

### Fixed

- The claim that every command supports `--json`; the exceptions are listed.
- Outdated guidance on which integrations the CLI can connect.

## [0.1.0] - 2026-07-22

- Initial release.
