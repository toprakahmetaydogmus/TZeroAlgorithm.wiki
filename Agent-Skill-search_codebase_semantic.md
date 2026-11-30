> **Repository source:** [`.agents/skills/search_codebase_semantic/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/search_codebase_semantic/SKILL.md)  
> Snapshot of the source document; follow the repository link for the current version.

---

---
name: search_codebase_semantic
description: >-
  Performs local BM25-based code search without requiring a cloud embedding API; connected clients may transmit results to their configured model provider.
  Activate when the user types "/search_codebase_semantic" or asks to run search_codebase_semantic.
---

# /search_codebase_semantic — T-Zero MCP Tool

Performs local BM25-based code search without requiring a cloud embedding API. This describes the search path only; a connected client may transmit returned context to its configured model provider.

## Execution
Invoke the `search_codebase_semantic` MCP tool.
