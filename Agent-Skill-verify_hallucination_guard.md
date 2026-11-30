> **Repository source:** [`.agents/skills/verify_hallucination_guard/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/verify_hallucination_guard/SKILL.md)  
> Snapshot of the source document; follow the repository link for the current version.

---

---
name: verify_hallucination_guard
description: >-
  Eliminates AI coding hallucinations before code is written by validating imports and function call signatures against workspace AST.
  Activate when the user types "/verify_hallucination_guard" or asks to run verify_hallucination_guard.
---

# /verify_hallucination_guard — T-Zero MCP Tool

Eliminates AI coding hallucinations before code is written by validating imports and function call signatures against workspace AST.

## Execution
Invoke the `verify_hallucination_guard` MCP tool with proposed code.
