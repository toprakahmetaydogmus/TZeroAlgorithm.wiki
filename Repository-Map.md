# Repository Map

This map describes the repository's visible top-level layout. It is an entry point, not a guarantee that every optional module is installed or active in every package.

| Path | Role |
| --- | --- |
| `tzero/` | Main Python package, command modules, analysis helpers, Jarvis features, and other current modules. Anti-REA modules were removed in v12.3.5. |
| `tests/` | Python tests, including feature, integration, and end-to-end coverage. |
| `crates/tzero_core/` | Rust core crate with parsing, context, search, and related primitives. |
| `crates/tzero_jarvis_core/` | Rust crate for Jarvis-oriented search and graph utilities. |
| `installers/npm/` | npm package and its bundled T-Zero implementation/launchers. |
| `extensions/vscode/` | VS Code/Cursor extension sources, commands, tests, and packaging metadata. |
| `huggingface-space/` | Gradio app and metadata for the hosted Space. |
| `benchmark-site/` | Static benchmark and demo website assets. |
| `tzero-showcase/` | Remotion-based showcase project. |
| `docs/` | Architecture, product, research, benchmark, release, and workflow documents. |
| `.agents/` | Repository agent rules and reusable agent skills. |
| `.github/workflows/` | CI, security, release, and package publishing workflows. |
| `installers/` | Distribution manifests for package managers. |
| `server.json` | MCP Registry package manifest; declares `stdio` transport. |
| `openapi.yaml` | OpenAPI contract for the hosted Gradio app, not the local MCP server. |
| `pyproject.toml` | Python package metadata, dependencies, entry points, and test configuration. |
| `Cargo.toml` | Rust workspace definition. |

## Runtime and package entry points

The Python project metadata declares these console scripts:

- `tzero` and several feature-specific aliases route through the Python CLI.
- `tzero-mcp` starts the MCP server.
- `tzero-gui` and `tzero-tui` start alternate interfaces.
- Additional entries expose guard, sync, cost, drift, CI, and add-MCP commands.

Consult [`pyproject.toml`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/pyproject.toml) for the exact mapping and installed version. Do not assume that every alias has an independent implementation.

## Test layout

The repository's `tests/` directory contains focused module tests, integration tests, and an `e2e/` suite. The authoritative test configuration is in `pyproject.toml`; CI workflows may choose different subsets depending on platform and package.

## Distribution layout

The source tree contains Python packaging, npm packaging, VS Code marketplace packaging, winget and Scoop manifests, shell installers, a Windows executable build path, and a Hugging Face deployment path. Release workflows define the actual publication conditions.

## Navigation

- [[Architecture]]
- [[MCP-and-OpenAPI]]
- [[Source-Index]]
- [[GitHub-Actions-and-Precommit]]
- [[Start-Here]]
