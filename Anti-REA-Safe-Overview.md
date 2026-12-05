# Anti-REA: Historical Overview and Current Status

## Current status

The Anti-REA package and its Armor entry points were removed from the project in
release [v12.3.5](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/releases/tag/v12.3.5).
They are not part of the current `12.4.4` source or standard distribution. Older
Wiki pages, release notes, or archived README snapshots may describe them; those
descriptions are historical, not instructions for a current release.

## Intended use and historical behavior

The maintainer stated that Anti-REA was intended to protect software they create
or are authorized to protect against unauthorized copying, cracking, and
reverse engineering. In the `v12.3.0` source, its Armor path could generate
anti-debugging and anti-VM checks, an encrypted bytecode envelope using
`marshal`/`exec`, and a synthetic MCP completion marker. These are anti-analysis
behaviors and can trigger malware heuristics. The stated defensive purpose does
not erase the behavior or establish that a specific published artifact was safe.

The source and release archive inspected for `v12.3.0` are documented in
[[Security-Review]]. The npm registry no longer serves that version, so the
original npm tarball cannot be compared byte-for-byte with the inspected GitHub
release archive. GitHub's advisory
[GHSA-pm3r-rxg9-cj5j](https://github.com/advisories/GHSA-pm3r-rxg9-cj5j)
continues to list `12.3.0` as affected and no patched version.

## Reading old Anti-REA documentation

Treat references to “tiers,” “armor,” “shield,” and “audit score” as historical
project terminology, not independent measurements of resistance to every
reverse-engineering tool or security product. Historical security claims are
not guarantees of effectiveness or safety. For the current supported interfaces,
start at [[Home]] and check the exact release notes and repository source.
