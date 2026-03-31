For educational purposes only.

# Findings

## Snapshot Facts

- ZIP analyzed locally on `2026-03-31`
- Archive path: `/Users/erfan/Downloads/claude-code-main.zip`
- SHA-256: `adc95ec7951c890e8524bd42ed936b09881b3f8512895dd613fa9e00fcb29663`
- Observed top-level contents: `README.md` and `src/`
- Observed total lines under `src/`: `512,685`
- Observed command directories: `86`
- Observed tool directories: `42`
- Observed service directories: `20`

## Top Things Found

### 1. The entrypoint surface is large

`src/main.tsx` is `4,683` lines and appears to own the main CLI bootstrap and command wiring.

High-signal observations from `main.tsx`:

- Headless print mode exists with structured output options.
- There is a built-in session server mode.
- There is an SSH flow for running the CLI remotely.
- There are explicit auth, plugin, update, doctor, and agent-related commands.
- Permission bypass switches exist, including `--dangerously-skip-permissions`.

### 2. The command system is wide

`src/commands.ts` is the registry entry point for built-in commands and feature-gated commands.

Concrete observations:

- Commands include review, plan, permissions, tasks, MCP, plugins, bridge, chrome, voice, desktop, mobile, export, status, skills, and others.
- Some commands are conditionally loaded behind build flags such as `BRIDGE_MODE`, `VOICE_MODE`, `ULTRAPLAN`, `KAIROS`, `BUDDY`, and `TORCH`.

### 3. The tool model is broad and powerful

`src/tools.ts` shows a large built-in tool set.

Concrete observations:

- Tools include shell execution, file read/write/edit, notebook editing, web fetch/search, MCP, LSP, task management, subagents, team creation, worktree entry/exit, cron scheduling, remote triggers, and tool search.
- Some tools are feature-gated, including browser, terminal capture, workflow, remote-trigger, monitor, and notification-related tools.

### 4. Query orchestration is a dedicated subsystem

`src/QueryEngine.ts` is `1,295` lines and appears to own the turn lifecycle.

Concrete observations:

- It tracks session state and mutable messages across turns.
- It integrates tool execution, budget controls, system prompt assembly, session storage, and compaction behavior.
- It references feature-gated logic for coordinator mode and history snipping.

### 5. MCP is deeply integrated

`src/services/mcp/client.ts` is `3,348` lines and is one of the most valuable files in the archive.

Concrete observations:

- It supports multiple MCP transport types including stdio, SSE, streamable HTTP, and WebSocket-related transport.
- It handles MCP auth, resource listing, prompt/resource/tool flows, truncation, persistence, and reconnect/error handling.
- MCP skill-related code paths are present behind feature flags.

### 6. Shell permissions are not naive

`src/tools/BashTool/bashPermissions.ts` is `2,621` lines.

Concrete observations:

- The file references `BASH_CLASSIFIER`, `TRANSCRIPT_CLASSIFIER`, and `TREE_SITTER_BASH_SHADOW`.
- The permission flow appears to support speculative classifier checks and possible auto-approval for some commands.
- This suggests the shell layer is mediated by structured policy logic, not just a simple confirm-or-run prompt.

### 7. Multi-agent support looks first-class

`src/tools/AgentTool/AgentTool.tsx` is `1,397` lines.

Concrete observations:

- Agent input supports background execution, named agents, team context, permission mode, optional cwd override, and isolation modes.
- Isolation modes include worktree, and the code references remote launch behavior as well.
- The file references teammate spawning, remote eligibility checks, task registration, and worktree creation/removal.

### 8. Worktree isolation is substantial

`src/utils/worktree.ts` is `1,519` lines.

Concrete observations:

- It validates worktree names to prevent directory escape.
- It creates and resumes named worktrees.
- It handles cleanup, stale worktree removal, and branch deletion.
- It also supports hook-based worktree creation/removal for non-git or custom workflows.

### 9. Bridge and remote-control code is real product infrastructure

`src/bridge/bridgeMain.ts` is `2,999` lines, and there is a broader `src/bridge/` tree plus `src/remote/`.

Concrete observations:

- The archive includes JWT utilities, permission callbacks, transport code, session runners, and remote session management.
- That strongly suggests editor integration and remote-control/session features are more than a thin wrapper.

### 10. Auth and token handling are a major subsystem

`src/services/api/claude.ts`, `src/cli/handlers/auth.ts`, `src/utils/auth.ts`, and auth-related pieces in `src/main.tsx` show significant complexity around login and token lifecycle.

Concrete observations:

- OAuth, refresh, token source selection, keychain interaction, setup-token flows, and org validation are all present.
- There are also auth-related code paths for server mode, remote sessions, and MCP.

## Highest-Value Files To Read First

1. `src/main.tsx` (`4,683` lines)
Reason: Best single file for understanding CLI modes, subcommands, auth flags, print mode, server mode, and startup behavior.

2. `src/services/api/claude.ts` (`3,419` lines)
Reason: Best file for request/streaming behavior, API orchestration, usage handling, and fallback logic.

3. `src/services/mcp/client.ts` (`3,348` lines)
Reason: Best file for MCP transport, auth, resources, tools, and error-handling design.

4. `src/bridge/bridgeMain.ts` (`2,999` lines)
Reason: Best file for IDE/bridge/remote-control mechanics.

5. `src/tools/BashTool/bashPermissions.ts` (`2,621` lines)
Reason: Best file for understanding the shell permission and classifier model.

6. `src/utils/worktree.ts` (`1,519` lines)
Reason: Best file for agent isolation and cleanup behavior.

7. `src/tools/AgentTool/AgentTool.tsx` (`1,397` lines)
Reason: Best file for subagent orchestration and background/remote agent behavior.

8. `src/QueryEngine.ts` (`1,295` lines)
Reason: Best file for the message loop and tool-use lifecycle.

9. `src/commands.ts` (`754` lines)
Reason: Best registry for surfacing the user-facing command map and feature gates.

10. `src/tools.ts` (`389` lines)
Reason: Best registry for surfacing the complete tool map.

## Feature Flags Worth Tracking

The archive references many gated capabilities. The most interesting ones I saw include:

- `BRIDGE_MODE`
- `VOICE_MODE`
- `ULTRAPLAN`
- `KAIROS`
- `BUDDY`
- `TORCH`
- `COORDINATOR_MODE`
- `WORKFLOW_SCRIPTS`
- `AGENT_TRIGGERS`
- `AGENT_TRIGGERS_REMOTE`
- `TEAMMEM`
- `WEB_BROWSER_TOOL`
- `MONITOR_TOOL`
- `HISTORY_SNIP`
- `EXPERIMENTAL_SKILL_SEARCH`

## Practical Uses Of The Snapshot

- Reverse-engineering architecture and product scope
- Mapping hidden or gated features
- Studying permission and sandbox design
- Understanding MCP and plugin extensibility
- Comparing implementation strategies with other coding-agent CLIs
- Building defensive or research notes without redistributing the source

## Limits Of These Notes

- These notes are based on the archive contents only.
- I did not verify that the snapshot exactly matches a current production build.
- I did not treat comments or README claims inside the archive as authoritative.
- I did not include source code excerpts beyond file names, counts, and paraphrased behavior.
