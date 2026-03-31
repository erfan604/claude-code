For educational purposes only.

# Claude Code Snapshot Notes

This repository contains my own high-level notes from inspecting a local ZIP archive named `claude-code-main.zip` on March 31, 2026.

It does not include the original source snapshot. It only includes paraphrased observations, file names, counts, and architectural takeaways.

## Scope

- Artifact inspected: `/Users/erfan/Downloads/claude-code-main.zip`
- SHA-256: `adc95ec7951c890e8524bd42ed936b09881b3f8512895dd613fa9e00fcb29663`
- Uncompressed size observed: about `30.4 MB`
- Files observed: `2205`
- Total source lines observed under `src/`: about `512,685`

## Top Findings

- The archive is not just a toy CLI. It exposes a large Bun + TypeScript + React/Ink terminal application with substantial product surface area.
- The command surface is broad. I counted `86` top-level command directories under `src/commands`.
- The tool system is broad. I counted `42` top-level tool directories under `src/tools`.
- MCP is a first-class subsystem rather than an add-on. The codebase contains deep MCP client, auth, resource, and tool plumbing.
- Multi-agent behavior appears central. The snapshot includes agent spawning, teammate/swarm utilities, background agents, remote agents, and isolated worktree flows.
- The permission model is sophisticated. Bash and file operations appear to be wrapped in explicit permission flows, allow/deny rules, and classifier-assisted decisions.
- The product appears to support IDE/remote bridge behavior, remote sessions, server mode, SSH flows, plugins, skills, LSP, web fetch/search, and voice-mode-related code paths.
- Feature flags expose a broader roadmap than the default public CLI surface. Flags reference bridge, voice, browser, remote triggers, workflow scripts, team memory, and other gated behavior.
- The snapshot looks source-heavy but repo-light. I did not find root build scaffolding like `package.json` in the archive, so this looks more like a source tree snapshot than a directly buildable full repository.

## What This Is Good For

- Mapping the real architecture and capability surface of the CLI.
- Understanding the permission and sandbox model around shell and file access.
- Studying how agents, worktrees, remote sessions, and background tasks are wired.
- Inspecting MCP, plugin, skill, and LSP integration patterns.
- Inferring hidden or gated features from the feature-flag structure.
- Comparing this design against other coding-agent CLIs.

## Highest-Value Files

See [FINDINGS.md](./FINDINGS.md) for the file shortlist and concrete notes.

## What This Repo Does Not Include

- The source snapshot itself
- A mirror of the original files
- Credentials or extracted secrets
- Build claims beyond what can be supported from the archive contents alone
