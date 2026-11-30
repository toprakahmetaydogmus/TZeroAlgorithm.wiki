> **Repository source:** [`.github/SECURITY.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.github/SECURITY.md)  
> Snapshot of the repository policy; use the linked file for the current reporting instructions.

# Security Reporting — T-Zero Algorithm

> **Important:** This page is not a security certification. No scanner or local-analysis path can guarantee that software is perfectly secure or that credentials can never leave a machine. Behavior depends on the selected feature, client, provider, and configuration. Review [[Privacy-and-Network-Behavior]] before using remote integrations.

T-Zero includes local code-analysis and secret-detection paths. These controls can help identify known patterns, but scanners can miss secrets and static checks do not prove runtime safety. Optional providers, hosted demos, package services, and connected AI clients may involve network requests.

## Supported versions

Check the current [GitHub Releases](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/releases) and the linked repository security policy. The version table in the source snapshot for this Wiki page is outdated, so this page does not declare which versions are currently supported.

## Security controls and limitations

- AST parsing and some secret checks can run locally for supported workflows.
- Secret-detection rules are best-effort checks; do not treat a clean result as proof that a repository contains no credentials.
- Static symbol, dependency, and architecture checks cover only the inputs and rules they actually inspect. They cannot guarantee that code is free of defects or hallucinated references.
- Network behavior varies by workflow. A local analysis path does not make optional hosted services or AI-provider requests local.

## Reporting a vulnerability

Do not post exploit details or credentials in a public issue. Submit vulnerability reports privately through [GitHub Security Advisories](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/security/advisories/new), following the current repository policy.

Include the affected release and environment, a clear impact description, and minimal reproduction details. Do not include live credentials or unrelated personal data. The maintainers do not publish a guaranteed response or patch timeline on this Wiki page.
