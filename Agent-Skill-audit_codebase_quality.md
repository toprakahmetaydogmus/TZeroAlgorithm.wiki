> **Repository source:** [`.agents/skills/audit_codebase_quality/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/audit_codebase_quality/SKILL.md)  
> Snapshot of the source document; follow the repository link for the current version.

---

---
name: audit_codebase_quality
description: >-
  Performs an AST-based code-quality audit and best-effort checks for known hardcoded secret patterns; neither proves complete coverage.
  Activate when the user types "/audit_codebase_quality" or asks to run audit_codebase_quality.
---

# /audit_codebase_quality — T-Zero MCP Tool

Performs an AST-based code-quality audit and best-effort checks for known hardcoded secret patterns. Results depend on the inspected files and rules; a clean result is not proof that the codebase is secure.

## Execution
Invoke the `audit_codebase_quality` MCP tool.
