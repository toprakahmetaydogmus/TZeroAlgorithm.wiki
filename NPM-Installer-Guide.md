> **Repository source:** [`installers/npm/README.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/installers/npm/README.md)  
> This guide was reviewed against the current source and npm registry on 2026-12-05. Registry metadata and advisory status can change; verify before installing.

# Install T-Zero from npm

The npm package is `tzero-mcp`. As of 2026-12-05, npm's `latest` tag is
`12.4.4`. The package launches the Python engine, so Python `>=3.11` must be
available on the machine.

## Run without a global install

Use the current npm release:

```bash
npx -y tzero-mcp@latest
```

For a global CLI installation:

```bash
npm install -g tzero-mcp@latest
```

The package README also documents automatic setup for detected editors:

```bash
npx -y tzero-mcp --init all
```

Review the command's help and intended configuration changes before using it.
Client support and commands can change between releases.

## MCP client configuration

For a client that accepts the standard `mcpServers` shape:

```json
{
  "mcpServers": {
    "tzero": {
      "command": "npx",
      "args": ["-y", "tzero-mcp@latest"]
    }
  }
}
```

Restart or reload the client after editing its configuration, then verify the
server appears in the client's tool list. See [[MCP-and-OpenAPI]] for the
distinction between the local `stdio` server and the separate hosted HTTP API.

## Runtime and data boundaries

- The npm launcher uses an available Python runtime; npm installation alone
  does not install every Python dependency needed by every tool.
- Local AST parsing and lexical search run on the machine hosting T-Zero.
- MCP results are returned to the connected client. A remote model configured
  in that client may receive those results according to its settings.
- Optional remote providers and hosted demos send the data specified in
  [[Privacy-and-Network-Behavior]].

## Security advisory for `12.3.0`

GitHub advisory [GHSA-pm3r-rxg9-cj5j](https://github.com/advisories/GHSA-pm3r-rxg9-cj5j)
identifies exactly `tzero-mcp@12.3.0` and currently lists **no patched version**.
The tagged source had an automatic Pollinations fallback when local Ollama was
unavailable; prompts and system instructions could be sent to the remote service,
and an HTTP-error fallback placed prompt text in a GET URL. Later source releases
removed that integration, and npm currently lists `12.4.4`, but neither fact
changes the official advisory's status. Do not install or run `12.3.0`; if you
did, follow GitHub's remediation guidance.

The npm registry no longer serves the `12.3.0` metadata or tarball. The GitHub
release archive was inspected statically, but cannot prove byte-for-byte
identity with the original npm artifact. Read [[Security-Review]] for the full
evidence and limitations. The advisory review request is
[github/advisory-database#12015](https://github.com/github/advisory-database/issues/12015).

## Current release notes

- [[Release-Notes-12.4.4]]
- [All GitHub releases](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/releases)

For a full feature list and licensing details, see the
[current npm README](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/installers/npm/README.md).
