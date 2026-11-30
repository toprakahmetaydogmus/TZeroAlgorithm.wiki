> **Repository source:** [`extensions/vscode/README.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/extensions/vscode/README.md)  
> Snapshot of the source document; follow the repository link for the current version.
> **Implementation check:** The command names below are taken from the checked-in [`package.json`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/extensions/vscode/package.json) and registered extension source. Declaring a command does not guarantee that its backend dependency is installed or that every feature works in every environment.

---

# T-Zero Context Architect & MCP (VS Code & Cursor Extension)

<p align="center">
  <a href="https://github.com/toprakahmetaydogmus/TZeroAlgorithm">
    <img src="https://raw.githubusercontent.com/toprakahmetaydogmus/TZeroAlgorithm/main/assets/siber_akademi_logo.png" width="128" height="128" alt="Siber Akademi - T-Zero Logo" style="border-radius: 20px;" /><br>
  </a>
  <b>Enterprise-Grade Codebase Context Builder, AST Signatures Analyzer &amp; Token Reducer</b><br>
  <i>Prepare compact, AST-derived code context; output and token reduction vary by language and workload.</i>
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=siber-akademi.tzero-vscode"><img src="https://img.shields.io/badge/Version-12.3.4-0284c7?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Version 12.3.4" /></a>
  <a href="https://open-vsx.org/extension/siber-akademi/tzero-vscode"><img src="https://img.shields.io/open-vsx/dt/siber-akademi/tzero-vscode?style=for-the-badge&logo=openvsx&color=purple&label=Downloads" alt="Open VSX Downloads" /></a>
  <a href="https://github.com/toprakahmetaydogmus/TZeroAlgorithm"><img src="https://img.shields.io/github/stars/toprakahmetaydogmus/TZeroAlgorithm?style=for-the-badge&logo=github&color=f59e0b&logoColor=white" alt="GitHub Stars" /></a>
  <a href="https://www.npmjs.com/package/tzero-mcp"><img src="https://img.shields.io/npm/v/tzero-mcp?color=cb3837&logo=npm&style=for-the-badge&logoColor=white" alt="NPM Version" /></a>
  <a href="https://www.producthunt.com/products/tzeroalgorithm?launch=tzeroalgorithm"><img src="https://img.shields.io/badge/Product%20Hunt-T--Zero%20Launch-DA552F?style=for-the-badge&logo=producthunt&logoColor=white" alt="T-Zero on Product Hunt" /></a>
  <a href="https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0--only-10b981?style=for-the-badge" alt="License AGPL-3.0-only" /></a>
</p>

> Download counts change over time; use the live badges above for current registry data. Some workflows use network-enabled clients or services; review the [privacy policy](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/PRIVACY.md).

<p align="center">
  <a href="https://github.com/toprakahmetaydogmus/TZeroAlgorithm">
    <img src="https://raw.githubusercontent.com/toprakahmetaydogmus/TZeroAlgorithm/main/assets/tzero_badge_card.png" alt="T-Zero Context Architect Badge Card" width="100%" style="max-width: 800px; border-radius: 12px;" />
  </a>
</p>

---

## Features

- **🚀 1-Click MCP Initialize:** Automatically configures Cursor (`.cursor/mcp.json`), Claude Desktop, Windsurf, and VS Code Copilot with zero manual setup.
- **✂️ Focus-Aware AST Pruner:** Compress large Python, TypeScript, Rust, Go, and C++ files down to minimal interface signatures before passing to AI.
- **Secret audit:** Best-effort static detection of known patterns; a clean scan does not prove that no secret can enter a model context.
- **📊 Status Bar ROI Meter:** Displays real-time session token reduction and estimated cost savings.
- **Static grounding checks:** Check selected AST symbols and signatures; these checks cannot eliminate all hallucinations or guarantee runtime correctness.

---

## Terminal Benchmark Preview

<p align="center">
  <img src="https://raw.githubusercontent.com/toprakahmetaydogmus/TZeroAlgorithm/main/assets/tzero_terminal_benchmark.png" width="100%" alt="T-Zero Autonomous Benchmark Terminal" style="border-radius: 12px;" />
</p>

---

## Instant Setup

Run directly with zero installation via `npx` or install globally:

```bash
# Instant MCP Execution:
npx -y tzero-mcp@latest

# Or install CLI via npm / pip:
npm install -g tzero-mcp
# or
pip install --upgrade tzero-mcp
```

---

## Commands declared by the extension package

These are the Command Palette titles declared in `extensions/vscode/package.json`; the extension registers corresponding handlers in `extensions/vscode/src/extension.js`. A handler may still require an installed CLI, supported project, or configuration.

- `T-Zero: Open Command Center`
- `T-Zero: Refresh Live AST Telemetry`
- `T-Zero: Initialize AI Context & MCP (Cursor / Claude / Copilot)`
- `T-Zero: Compress Active File AST to Clipboard`
- `T-Zero: Compress Selected Code AST to Clipboard`
- `T-Zero: Generate & View Workspace Context Tree`
- `T-Zero: Run Zero-Leak Security Secret Audit` (best-effort scan; not a guarantee)
- `T-Zero: Generate AST Architectural Passport (--explain)`
- `T-Zero: Autonomous Pre-Commit & PR Review (--review)`
- `T-Zero: Start Live AST Context Watcher (--watch)`
- `T-Zero: System Diagnostics & Auto-Fix (--doctor)`
- `T-Zero: Analyze Code Health & Technical Debt (--debt)`
- `T-Zero: Optimize Token Budget & Issue Certificate (--budget)`
- `T-Zero: Audit Public API Contracts & SemVer (--contracts)`
- `T-Zero: Generate or Verify Golden AST Baseline (--golden)`
- `T-Zero: Run AST Mutation Test on Active File (--mutate)`
- `T-Zero: Transpile Polyglot Types & Schemas (--bridge)`
- `T-Zero: Semantic 3-Way Merge Conflict Healer (--merge-heal)`
- `T-Zero: Open Local Web Benchmark & Console`
- `T-Zero: Copy Symbol AST Contract`
- `T-Zero: Check Architecture & Zero-Leak Diagnostics (--check-arch)`
- `T-Zero: Install AI Lifecycle Hooks (--hook-install all)`
- `T-Zero: Cross-Repo Federation Impact (--federation impact)`
- `T-Zero: Copy Immutable AST Grounding Contract (--grounding-contract)`
- `T-Zero: Pack Repository Context to Token Budget (--pack)`
- `T-Zero: Apply Anti-REA 180-Tier Armor (--armor)`
- `T-Zero: Audit AI Decompilation Resistance (--audit-rea)`
- `T-Zero: ⭐ Star on GitHub (45/100 Goal)`

---

**Publisher:** Siber Akademi ([Toprak Ahmet Aydoğmuş](https://linkedin.com/in/toprak-ahmet-aydo%C4%9Fmu%C5%9F-60462534b/))  
**GitHub Repository:** [https://github.com/toprakahmetaydogmus/TZeroAlgorithm](https://github.com/toprakahmetaydogmus/TZeroAlgorithm)  
**License:** [AGPL-3.0-only](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/LICENSE)
