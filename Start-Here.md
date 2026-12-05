# T-Zero Algorithm: Start Here

This page gives a compact, reproducible path from installation to a working T-Zero Algorithm MCP connection. The project is named **T-Zero Algorithm**; `tzero` and `tzero-mcp` are its command and package names. For source-level explanations, see [[Codebase-Internals]] and [[MCP-Tool-Reference]].

> **Security note (reviewed 2026-12-05):** Do not install or run `tzero-mcp@12.3.0`; GitHub advisory [GHSA-pm3r-rxg9-cj5j](https://github.com/advisories/GHSA-pm3r-rxg9-cj5j) marks that exact version affected and lists no patched version. npm's current `latest` tag is `12.4.4`, but the advisory itself has not been amended. See [[NPM-Installer-Guide]] before using an older pinned version.

## 1. Choose an installation route

### Python package

```bash
pip install --upgrade tzero-mcp
```

### npm / npx

```bash
npx -y tzero-mcp@latest
```

To install the CLI globally:

```bash
npm install -g tzero-mcp
```

### Source checkout

```bash
git clone https://github.com/toprakahmetaydogmus/TZeroAlgorithm.git
cd TZeroAlgorithm
python scripts/welcome.py
pip install -e .
```

The repository welcome script does not install Git hooks unless explicitly requested. Read the Git-hooks section in the source README before enabling optional hooks.

## 2. Configure an editor

The project documents an auto-detection command and explicit editor selectors:

```bash
tzero init
tzero init --cursor
tzero init --claude
tzero init --antigravity
tzero init --windsurf
tzero init --cline
tzero init --vscode
tzero init --zed
```

Check `tzero init --help` on the installed version before using a selector: supported clients can change between releases.

### Generic MCP configuration

For clients that accept a standard MCP server configuration, the repository documents this Python launch form:

```json
{
  "mcpServers": {
    "tzero": {
      "command": "python",
      "args": ["-m", "tzero_mcp"]
    }
  }
}
```

The `uvx` alternative is:

```json
{
  "mcpServers": {
    "tzero": {
      "command": "uvx",
      "args": ["tzero-mcp"]
    }
  }
}
```

Do not paste both examples into the same client configuration. Pick the launcher that is installed and available on that client's `PATH`.

## 3. Confirm the local tools

```bash
tzero --help
```

Restart or reload the editor after changing its MCP configuration. Confirm the server appears in the editor's MCP/tool panel before relying on it.

## 4. Try the core workflow

The repository describes `build_project_context` as the hierarchical context-tree builder and `prune_code_snippet` as a focused AST pruning tool. Query the connected server's standard MCP `tools/list` method to discover the runtime catalog rather than assuming every optional tool is exposed by every package build.

Older README and Wiki tool lists may not match the installed version; treat the connected server's `tools/list` result as authoritative.

## 5. Choose the correct interface

| Interface | Transport | Typical use | Data boundary |
| --- | --- | --- | --- |
| Local MCP server | `stdio` | Editor integration | Runs on the configured machine; tool output is returned to the connected client. |
| CLI | Local process | Scripts, inspection, setup | Commands may read or write local files depending on the selected operation. |
| VS Code extension | Extension commands | Editor workflows and status UI | Check the extension settings and command being run. |
| Hosted Gradio Space | HTTP + event stream | Public web demo/API | Submitted code is sent to the hosted service; do not send confidential code. |

See [[MCP-and-OpenAPI]] and [[Privacy-and-Network-Behavior]].

## Platform and package guides

- [Official project README](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/README.md)
- [[Turkish-Guide]]
- [[VSCode-Extension-Guide]]
- [[NPM-Installer-Guide]]
- [[Hugging-Face-Deployment]]
- [Release downloads](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/releases)

## Troubleshooting checklist

1. Verify the executable exists: `python --version`, `uvx --version`, or `node --version`, depending on the chosen route.
2. Verify the T-Zero package was installed in the same environment used by the MCP client.
3. Use absolute paths in client configuration if the client does not inherit the expected `PATH`.
4. Restart the client after editing its MCP configuration.
5. Inspect the client's MCP logs for the exact command and startup error.
6. Avoid sharing logs that contain source excerpts, filesystem paths, or credentials.
7. Compare installed package version with the repository's current manifest before reporting a regression.

## What this guide does not promise

Installation success does not prove that every tool, language parser, model provider, or optional native extension is available. Verify capabilities in the installed environment and consult the current tests and package metadata.
