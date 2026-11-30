> **Repository source:** [`.agents/skills/tzero-audit/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/tzero-audit/SKILL.md)  
> Snapshot of the source document; follow the repository link for the current version.

---

---
name: tzero-audit
description: >-
  Run AST-based code checks, code-smell and complexity reporting, and best-effort detection of known hardcoded secret patterns.
  Activate when the user types "/tzero-audit" or asks to audit code quality.
---

# /tzero-audit — AST Code Quality & Zero-Leak Security Audit

Perform an AST quality audit and best-effort checks for known secret patterns:
1. **Code Smells:** Functions >50 lines, classes >300 lines, high complexity.
2. **Dead Code:** Unused imports and unreferenced private functions.
3. **Secret detection:** Check for known high-entropy strings, API keys, tokens, and credential patterns; false negatives are possible.

## Execution
Call the `audit_codebase_quality` MCP tool on the target path (default: `.`).
