> **Repository source:** [`.github/copilot-instructions.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.github/copilot-instructions.md)  
> Snapshot of the source document; follow the repository link for the current version. This is agent guidance, not an enforced security control or a guarantee.

---

# GitHub Copilot Instructions for TZeroAlgorithm
# Enforced by T-Zero Algorithm Rules (T-001 to T-004)

## Repository Guidelines
- **Project:** TZeroAlgorithm
- **Rule T-001 (Security):** Never commit secrets; use environment variables or an appropriate secret manager. Scanning is best-effort and cannot guarantee that all credentials are found.
- **Rule T-002 (Architecture):** Respect layer boundaries and avoid circular imports.
- **Rule T-003 (AST Contracts):** PEP 8 for Python. Clean, typed, modular code with complete signatures.
- **Rule T-004 (Testing):** Add unit tests in `tests/` for any new functionality; keep functions concise.
