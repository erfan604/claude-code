# Claude Code Source Snapshot - For Educational Purposes Only

This repository contains a mirrored snapshot of Anthropic's Claude Code CLI source code, publicly exposed on March 31, 2026, due to a source map exposure in its npm distribution. This archive is maintained for educational, defensive security research, and software supply-chain analysis.

## Key Findings from Initial Analysis:

**Project Overview:**
*   **Source:** Publicly leaked snapshot of Anthropic's Claude Code CLI.
*   **Exposure Date:** March 31, 2026, via source map in npm distribution.
*   **Scale:** ~1,900 TypeScript files, over 512,000 lines of code.
*   **Tech Stack Highlights:** Bun runtime, React + Ink (terminal UI), Commander.js (CLI), Zod (schema validation), ripgrep (code search), MCP SDK, LSP, Anthropic SDK, OpenTelemetry/gRPC (telemetry), GrowthBook (feature flags), OAuth 2.0/JWT/macOS Keychain (auth).

**Key Architectural Insights & Security Implications:**
1.  **Modular Tool System:** Self-contained tools with defined input schemas, permission models, and execution logic. The Permission System (prompting user approval or auto-resolving based on config like `bypassPermissions`) is crucial.
2.  **Sophisticated Authentication:** Uses OAuth 2.0, JWT, and macOS Keychain integration. The exposed implementation details could be analyzed for potential vulnerabilities.
3.  **IDE Bridge:** A bidirectional communication layer connects with IDE extensions (VS Code, JetBrains). This complex system is a high-risk attack surface if not perfectly secured.
4.  **Feature Flags:** Utilizes `bun:bundle` for dead code elimination, revealing internal features or different build configurations via flags like `PROACTIVE`, `KAIROS`, `VOICE_MODE`, and `AGENT_TRIGGERS`.
5.  **Core Engines:**
    *   `QueryEngine.ts` (~46K lines): Central LLM interaction engine, handling streaming, tool-call loops, and token counting.
    *   `Tool.ts` (~29K lines): Defines base types and interfaces for all tools.
    *   `main.tsx`: CLI parser, UI renderer, and critical startup logic including parallel prefetching of MDM settings and keychain data.

**Overall Security Implications:**
This leak is a significant defensive security research finding, offering a detailed view into an advanced agentic AI developer tool. While it doesn't directly expose sensitive user data directly, the full implementation details could be used to:
*   **Uncover Implementation Flaws:** Detailed knowledge of security features (permissions, auth, IPC) could be leveraged to find vulnerabilities.
*   **Reconnaissance:** Understanding the architecture and hidden features can inform potential attack vectors.
*   **Supply-Chain Analysis:** The exposure method (source map) highlights a critical vulnerability in their release process.
