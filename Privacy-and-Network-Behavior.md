> **Repository source:** [`PRIVACY.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/PRIVACY.md)  
> Snapshot of the source document; follow the repository link for the current version.

---

# Privacy and network behavior

AST parsing, AST pruning, and lexical search read workspace data on the machine
running T-Zero. MCP tools can return source excerpts, paths, and diagnostic
results to the connected client. A remote model configured in that client can
receive those results according to the client's settings and privacy policy.

| Operation | Network and data |
| --- | --- |
| AI-assisted architecture or documentation generation | When explicitly enabled (`use_ai=True` or remote provider selected), can send prompts, paths, dependency relationships, and code excerpts only to the user-selected provider (OpenAI, Anthropic, Google Gemini, NVIDIA NIM, OpenRouter, or local Ollama). Missing credentials or provider errors fall back locally to deterministic AST output. |
| Legacy `jarvis_zero_key_query` | Sends the prompt and system instruction to Ollama on the same machine. The Ollama service and selected model determine any further processing. If local inference fails, T-Zero reports that it is unavailable. |
| Web search | Sends the query to DuckDuckGo only when explicitly invoked via the web-search helper. |
| Public project metrics and version lookups | May query GitHub, npm, or PyPI when displaying community counters, running `tzero share`, or loading live badges. |
| Package installation, tokenizer data, hosted demos | Package managers, the tokenizer's first uncached fetch, and hosted demos can contact their respective services. Runtime dependency checks print a manual command if packages are missing and do not install automatically unless requested. |

Current Jarvis, architecture, and desktop generation paths no longer fall back to Pollinations. For sensitive workspaces, use local AST generation and leave AI-assisted generation disabled.

## Historical `tzero-mcp@12.3.0` network behavior

The source tagged `v12.3.0` had an automatic cloud fallback in
`tzero/tzero_jarvis/zero_key_router.py`: when local Ollama was unavailable or
failed, the router sent the user's prompt and system instruction to
`https://text.pollinations.ai/` without a separate consent prompt. Its HTTP-error
fallback placed up to 500 characters of the prompt and 200 characters of the
system instruction in a GET URL. URLs can be recorded by intermediaries and
service logs, so this path could disclose user-provided code or other prompt
content. This is a privacy/network disclosure finding; it is not evidence that
the package harvested stored credentials.

The maintainer removed the Pollinations integration in later releases, and the
current `12.4.4` source does not contain this fallback. However, the official
GitHub advisory [GHSA-pm3r-rxg9-cj5j](https://github.com/advisories/GHSA-pm3r-rxg9-cj5j)
still lists `12.3.0` as affected and **no patched version**. Do not treat later
source changes as an official amendment to the advisory.

The npm registry currently lists `12.4.4` and no longer returns the `12.3.0`
package metadata or tarball. The matching GitHub release archive was inspected,
but it cannot establish byte-for-byte identity with the original npm artifact.
The maintainer's open request for evidence and scope clarification is
[advisory-database#12015](https://github.com/github/advisory-database/issues/12015).
See [[Security-Review]] for the full static-review method and evidence.

## Local state changes

Saving API credentials in the app uses the configured OS keyring. Depending on
the tool, explicitly requested repair and setup actions can write files, run local
system commands, or change configuration. Dependency checks leave shell startup
files and the Windows user PATH unchanged.
The explicit `python -m tzero.tzero_deps --add-to-path` command appends the
installed T-Zero launcher directory to the requesting user's PATH through the
Windows user registry or their Bash or Zsh startup file.

The standard distribution removed the Anti-REA protection modules and webhook
generator in v12.3.5. Earlier release snapshots may describe anti-debugging,
bytecode wrapping, or optional webhook behavior; see [[Anti-REA-Safe-Overview]]
and [[Security-Review]] for the historical scope.

## If you installed or ran `12.3.0`

Follow the remediation guidance in
[GHSA-pm3r-rxg9-cj5j](https://github.com/advisories/GHSA-pm3r-rxg9-cj5j).
GitHub still marks `tzero-mcp@12.3.0` affected and lists no patched version.
Do not infer that the advisory has been cleared because the current source
removed the historical fallback or because npm no longer serves the `12.3.0`
artifact.
