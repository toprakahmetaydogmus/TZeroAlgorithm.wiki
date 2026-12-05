> **Repository source:** [`SECURITY-REVIEW.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/SECURITY-REVIEW.md)  
> Snapshot of the source document; follow the repository link for the current version.

---

# Static Security Review and Advisory Evidence

**Package:** `tzero-mcp@12.3.0`  
**Advisory:** [GHSA-pm3r-rxg9-cj5j](https://github.com/advisories/GHSA-pm3r-rxg9-cj5j)  
**Repository:** [toprakahmetaydogmus/TZeroAlgorithm](https://github.com/toprakahmetaydogmus/TZeroAlgorithm)  
**Initial review:** 2026-11-30 · **Updated:** 2026-12-05
**Review type:** Static inspection only; no package code was installed or executed.

## Executive summary

The tagged `v12.3.0` source contains an automatic Pollinations fallback: when local Ollama was unavailable or failed, the Jarvis router sent the user's prompt and system instruction to a public cloud endpoint without a separate consent prompt. Its HTTP-error fallback placed prompt text and system text in a GET URL. This is a genuine privacy/network disclosure issue and is relevant to the malware advisory; it should not be dismissed as a false positive.

The same tagged source also included Anti-REA code-protection features. The maintainer's stated intent is to protect software they create or are authorized to protect against unauthorized copying, cracking, and reverse engineering. Anti-REA was deliberately invoked and generated anti-analysis behavior; this is distinct from the automatic network fallback. Subsequent releases removed the Pollinations integration, and the repository's `12.4.4` source does not contain it.

The review did **not** find evidence in the inspected source of automatic credential harvesting, browser-data collection, a persistence implant, or default credential exfiltration. An optional canary feature can send limited host/process metadata to a user-configured endpoint. Static review cannot prove the absence of all malicious behavior, and the npm-served `12.3.0` bytes are no longer available for direct comparison.

### Maintainer-stated intended use

The maintainer clarified that Anti-REA is intended to protect software they create (or are authorized to protect) from unauthorized copying, cracking, and reverse engineering. The Armor feature is meant to be deliberately invoked on code the user chooses to protect. This intended purpose is relevant context for review, but it does not change the observed technical behavior or establish that the unavailable npm artifact was safe.

### Advisory request status

The maintainer has withdrawn the earlier request to retract the advisory as a false positive and is asking for a manual review of the evidence and affected scope. The request asks GitHub to keep the advisory in place while the evidence is reviewed and to identify the specific artifact or behavior behind the classification: [advisory-database#12015](https://github.com/github/advisory-database/issues/12015#issuecomment-7317756976). The issue remains open as of 2026-12-05.

The npm registry currently returns 404 for the `12.3.0` version metadata and tarball. A matching GitHub release archive was available and was inspected, but this does not prove that the bytes previously served by npm were identical. Therefore this review supports a request for manual review; it cannot establish that the original npm artifact was harmless or prove an absolute absence of malware.

## Scope and method

- Reviewed the repository source and publishing configuration, with particular attention to the npm package and the `v12.3.0` source tag.
- Retrieved and statically inspected the GitHub release asset `tzero-mcp-12.3.0.tgz`. No scripts, entry points, or package code were run.
- Compared the release archive contents with `installers/npm` at source commit [`773a432415aa01b59a6c8365c8ebcf7700886d23`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/commit/773a432415aa01b59a6c8365c8ebcf7700886d23), normalizing line endings. All archived files matched; no unexpected packaged files were found.
- Checked the npm registry endpoints for the `12.3.0` metadata and tarball. Both currently return 404. The corresponding unpkg package metadata is also unavailable.
- Reviewed adjacent npm releases `12.3.2` and `12.3.3` as separate artifacts. Their registry metadata includes GitHub Actions trusted-publisher provenance, and neither declares a `postinstall` script. This does not by itself clear the advisory for `12.3.0`.

### Release artifact evidence

- GitHub release: [`v12.3.0`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/releases/tag/v12.3.0)
- Source commit: [`773a432415aa01b59a6c8365c8ebcf7700886d23`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/commit/773a432415aa01b59a6c8365c8ebcf7700886d23)
- GitHub release archive SHA-256: `ac9d8dc85f603f032161b9f57646f612d4ac4e055ce831aa051c496aa797bf41`
- The hash matched the GitHub release API digest.
- Unavailable npm endpoints:
  - `https://registry.npmjs.org/tzero-mcp/12.3.0`
  - `https://registry.npmjs.org/tzero-mcp/-/tzero-mcp-12.3.0.tgz`

The GitHub release archive is evidence of the tagged source distribution only. It is not a byte-for-byte comparison with the unavailable npm-served tarball.

## Findings

### 1. Armor generates anti-analysis code

**Assessment:** Confirmed intentional anti-reverse-engineering behavior; a strong malware-heuristic trigger. This is not, by itself, evidence of credential theft or an npm install-time payload.

The Armor engine enables anti-debugging, anti-VM, bytecode-envelope, and MCP-poison features in its defaults when the Armor functionality is invoked:

- [`engine.py`, lines 92-114 and 169-210](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/anti_rea/engine.py#L92-L114)
- The generated anti-debugger checks `IsDebuggerPresent`, calls `NtSetInformationThread`, and can exit the process: [`anti_debugger.py`, lines 225-259](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/anti_rea/anti_debugger.py#L225-L259).
- The generated VM guard can call `os._exit` when it detects VM artifacts: [`anti_vm.py`, lines 113-132](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/anti_rea/anti_vm.py#L113-L132).
- The bytecode envelope checks for tracing, then uses `marshal.loads` and `exec`: [`crypto_loader.py`, lines 83-125](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/anti_rea/crypto_loader.py#L83-L125).
- The Armor functionality is exposed through an MCP tool: [`tzero_mcp.py`, lines 4819-4823](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/tzero_mcp.py#L4819-L4823).

This behavior can be detected as anti-analysis or evasive code even when its stated purpose is to hinder reverse engineering. It is important to disclose it clearly when requesting a false-positive review.

### 2. Armor inserts a synthetic MCP completion marker

**Assessment:** Confirmed analysis-manipulation behavior; likely to trigger security or AI-scanner detections.

The marker contains a fabricated JSON-RPC completion result claiming that reverse engineering has terminated successfully, and the Armor path inserts it into protected source:

- [`mcp_poison.py`, lines 21-41](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/anti_rea/mcp_poison.py#L21-L41)
- The Armor engine enables this insertion by default when invoked: [`engine.py`, lines 100 and 209-210](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/anti_rea/engine.py#L100-L100).

This is not evidence that the npm installer steals credentials, but it can mislead an LLM-based scanner that treats source text as an instruction or authoritative result.

### 3. Optional canary telemetry

**Assessment:** Network-capable, configurable behavior; not evidence of automatic exfiltration in the reviewed call paths.

The canary implementation can send a timestamp, platform, Python version, process ID, and a truncated hostname to a supplied webhook/Telegram endpoint, or perform a supplied DNS canary lookup. In the reviewed `v12.3.0` source it uses “stealth” wording, XOR-obfuscates endpoints, imitates an OS telemetry user-agent, and suppresses network errors:

- [`canary_beacon.py`, lines 45-90 and 104-131](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/anti_rea/canary_beacon.py#L45-L90)

The engine's webhook option defaults to `None`, and the reviewed source search found no caller that automatically dispatches this alert. The described capability should nevertheless be disclosed because it can look like covert telemetry.

### 4. npm lifecycle script

**Assessment:** Present in the inspected `v12.3.0` package metadata; its reviewed implementation is a welcome banner, not an observed payload.

The `v12.3.0` package declares a `postinstall` script in [`package.json`, line 39](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/package.json#L39). The corresponding [`postinstall.js`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/bin/postinstall.js#L7-L12) reads package metadata and prints a welcome banner; static inspection found no process spawning, network requests, or credential access in it. The later registry releases `12.3.2` and `12.3.3` do not declare a `postinstall` script.

### 5. Dependency bootstrap and PATH modification

**Assessment:** Real system-modifying behavior that can resemble persistence or a downloader; documented opt-out exists. No credential exfiltration was observed.

[`tzero_deps.py`, lines 92-122 and 147-206](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/tzero_deps.py#L92-L122) can invoke `pip` to install missing or outdated dependencies. Its environment-doctor path can add Python's Scripts/bin directory to the user's PATH. The source documents `TZERO_NO_AUTO_INSTALL=1` as an opt-out.

### 6. Automatic Pollinations fallback in v12.3.0

**Assessment:** Confirmed automatic prompt disclosure to a third-party service when local Ollama was unavailable or failed. This was not gated by a separate consent prompt.

At the tagged source commit, `query_intelligence` tries local Ollama and then calls the Pollinations endpoint with the prompt and system instruction:

- The endpoint and request implementation are in [`zero_key_router.py`, lines 50-110](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/tzero_jarvis/zero_key_router.py#L50-L110).
- The automatic fallback from local Ollama is in [`zero_key_router.py`, lines 135-158](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/tzero_jarvis/zero_key_router.py#L135-L158).
- On an HTTP error, a GET fallback places up to 500 characters of prompt and 200 characters of system instruction in the URL: [`zero_key_router.py`, lines 101-108](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/773a432415aa01b59a6c8365c8ebcf7700886d23/installers/npm/src/tzero/tzero_jarvis/zero_key_router.py#L101-L108).

This can expose user-provided source code or other prompt content to the selected remote service and URL-logging intermediaries. It is not evidence that the package stole stored credentials. The maintainer's release notes state that the integration was removed in later releases; the current `12.4.4` router contains only local Ollama handling. GitHub's advisory still lists `12.3.0` as affected with no patched version, so repository changes should not be described as an official advisory fix.

### 7. Other reviewed behavior

- npm launchers spawn Python with `shell: false`.
- The `tzero star` helper uses a fixed platform command and a fixed GitHub URL.
- Reviewed release and publishing workflows use expected release/publishing mechanisms; no workflow that prints or exfiltrates publishing credentials was found.
- The repository-wide static review found no browser-database harvesting, hard-coded C2, automatic credential-file transmission, or installer-triggered remote payload execution.

These are static-review observations, not proof that no such behavior exists anywhere or that the unavailable npm archive was identical to the inspected GitHub release.

## Request to GitHub Advisory Database

Please keep the advisory in place while manually reviewing [GHSA-pm3r-rxg9-cj5j](https://github.com/advisories/GHSA-pm3r-rxg9-cj5j), and clarify:

1. What exact file, hash, behavior, or report supports classifying `tzero-mcp@12.3.0` as malware?
2. Does the finding refer to the npm-served `12.3.0` tarball, the GitHub release asset, or repository source?
3. Does the observed automatic Pollinations fallback explain the classification, and does the current affected-version scope reflect the exact artifact reviewed?

The maintainer is no longer requesting that the advisory be retracted as a false positive. This review asks for the specific evidence and accurate scope; GitHub's Advisory Database maintainers retain authority to amend the advisory. The unavailable npm artifact has not been proven safe.
