> **Repository source:** [`.agents/skills/verify_zero_leak_security/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/verify_zero_leak_security/SKILL.md)  
> Snapshot of the source document; follow the repository link for the current version.

---

---
name: verify_zero_leak_security
description: >-
  Best-effort scanner for known hardcoded API-key and secret patterns across workspace files; not a guarantee of complete detection.
  Activate when the user types "/verify_zero_leak_security" or asks to run verify_zero_leak_security.
---

# /verify_zero_leak_security — T-Zero MCP Tool

Best-effort scanner for known hardcoded API-key and secret patterns across workspace files. A clean result does not prove that no secrets exist or can be exposed.

## Execution
Invoke the `verify_zero_leak_security` MCP tool.
