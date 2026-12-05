> **Repository source:** [`docs/releases/v12.4.3.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.4.3.md)
> Snapshot of the tracked release note; check the linked release for the canonical publication.

---

## C# context pruning

- Parse C# with Tree-sitter and preserve properties, accessor declarations, and multi-line method signatures.
- Prune method and accessor bodies, expression bodies, and field and property initializers from the generated context.
- Include C# files in offline CLI workspace context and share the parser with the MCP pruning tool.
- Cover both entry points with synthetic C# tests. Avalonia `.axaml` files are outside this change.
