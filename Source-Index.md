# T-Zero Algorithm Source Index

This index links repository-derived snapshots and Wiki-specific guides. Source files are linked directly so readers can compare them with the current `main` branch. Source-line counts describe the source at the last export; pages marked as expanded or rewritten also contain Wiki editorial updates.

## Source-code reference guides

The following pages were generated or written from a historical source snapshot and link back to implementation files. Several references identify themselves as version `12.3.4`; the repository package is now `12.4.4`, and Anti-REA was removed in `12.3.5`. Use these as navigation aids, not as a current feature inventory; the linked `main` source and installed server's `tools/list` are authoritative.

- [[Codebase-Internals]] — execution paths, architecture boundaries, metric caveats, and system interfaces.
- [[Python-Core-Symbol-Reference]] — index to three detailed Python core reference volumes.
- [[Python-Core-Engine-Reference]] — CLI/MCP entry points, scanners, reducers, and context code.
- [[Python-Core-Analysis-Reference]] — analysis, security, graph, architecture, and token-related modules.
- [[Python-Core-Workflow-Reference]] — workspace, integration, and maintenance modules.
- [[Python-Fixer-Symbol-Reference]] — Fixer package declarations and source docstrings.
- [[Python-Jarvis-Symbol-Reference]] — Jarvis package declarations and source docstrings.
- [[Rust-Source-Reference]] — public Rust declarations and adjacent Rust docs.
- [[MCP-Tool-Reference]] — source-extracted MCP registrations and signatures.
- [[Tests-Source-Reference]] — test names and source locations; not a substitute for running tests.
- [[Extension-and-Packaging-Internals]] — VS Code extension and distribution boundaries.
- [[Anti-REA-Safe-Overview]] — high-level safety-scoped overview.

The symbol references quote source docstrings rather than treating them as proof. Personal contact and wallet-like values are redacted; detailed Anti-REA implementation recipes are intentionally not reproduced.

## Agent rules and skills

| Wiki page | Repository source | Source lines / Wiki note |
| --- | --- | ---: |
| [[Agent-Rule-tzero-context]] | [`.agents/rules/tzero-context.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/rules/tzero-context.md) | 66 |
| [[Agent-Rule-tzero-rules]] | [`.agents/rules/tzero-rules.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/rules/tzero-rules.md) | 15 |
| [[Agent-Skill-analyze_change_impact]] | [`.agents/skills/analyze_change_impact/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/analyze_change_impact/SKILL.md) | 18 |
| [[Agent-Skill-audit_codebase_quality]] | [`.agents/skills/audit_codebase_quality/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/audit_codebase_quality/SKILL.md) | 18 |
| [[Agent-Skill-enforce_architecture_boundaries]] | [`.agents/skills/enforce_architecture_boundaries/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/enforce_architecture_boundaries/SKILL.md) | 18 |
| [[Agent-Skill-estimate_token_cost]] | [`.agents/skills/estimate_token_cost/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/estimate_token_cost/SKILL.md) | 18 |
| [[Agent-Skill-export_agent_rules]] | [`.agents/skills/export_agent_rules/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/export_agent_rules/SKILL.md) | 18 |
| [[Agent-Skill-find_code_duplicity]] | [`.agents/skills/find_code_duplicity/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/find_code_duplicity/SKILL.md) | 18 |
| [[Agent-Skill-find_dead_code]] | [`.agents/skills/find_dead_code/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/find_dead_code/SKILL.md) | 18 |
| [[Agent-Skill-generate_architecture_blueprint]] | [`.agents/skills/generate_architecture_blueprint/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/generate_architecture_blueprint/SKILL.md) | 18 |
| [[Agent-Skill-generate_repo_map]] | [`.agents/skills/generate_repo_map/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/generate_repo_map/SKILL.md) | 18 |
| [[Agent-Skill-get_incremental_diff_context]] | [`.agents/skills/get_incremental_diff_context/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/get_incremental_diff_context/SKILL.md) | 18 |
| [[Agent-Skill-get_project_context_tree]] | [`.agents/skills/get_project_context_tree/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/get_project_context_tree/SKILL.md) | 18 |
| [[Agent-Skill-get_smart_skeleton_context]] | [`.agents/skills/get_smart_skeleton_context/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/get_smart_skeleton_context/SKILL.md) | 18 |
| [[Agent-Skill-get_token_savings_metrics]] | [`.agents/skills/get_token_savings_metrics/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/get_token_savings_metrics/SKILL.md) | 18 |
| [[Agent-Skill-jarvis_creative_director]] | [`.agents/skills/jarvis_creative_director/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/jarvis_creative_director/SKILL.md) | 63 |
| [[Agent-Skill-prune_code_snippet]] | [`.agents/skills/prune_code_snippet/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/prune_code_snippet/SKILL.md) | 18 |
| [[Agent-Skill-query_architecture_boundaries]] | [`.agents/skills/query_architecture_boundaries/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/query_architecture_boundaries/SKILL.md) | 18 |
| [[Agent-Skill-query_module_dependencies]] | [`.agents/skills/query_module_dependencies/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/query_module_dependencies/SKILL.md) | 18 |
| [[Agent-Skill-rank_repository_pagerank]] | [`.agents/skills/rank_repository_pagerank/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/rank_repository_pagerank/SKILL.md) | 18 |
| [[Agent-Skill-search_codebase_semantic]] | [`.agents/skills/search_codebase_semantic/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/search_codebase_semantic/SKILL.md) | 18 |
| [[Agent-Skill-suggest_reusable_helpers]] | [`.agents/skills/suggest_reusable_helpers/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/suggest_reusable_helpers/SKILL.md) | 18 |
| [[Agent-Skill-trace_symbol_call_chain]] | [`.agents/skills/trace_symbol_call_chain/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/trace_symbol_call_chain/SKILL.md) | 18 |
| [[Agent-Skill-tzero]] | [`.agents/skills/tzero/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/tzero/SKILL.md) | 47 |
| [[Agent-Skill-tzero-arch]] | [`.agents/skills/tzero-arch/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/tzero-arch/SKILL.md) | 22 |
| [[Agent-Skill-tzero-audit]] | [`.agents/skills/tzero-audit/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/tzero-audit/SKILL.md) | 21 |
| [[Agent-Skill-tzero-tree]] | [`.agents/skills/tzero-tree/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/tzero-tree/SKILL.md) | 24 |
| [[Agent-Skill-verify_hallucination_guard]] | [`.agents/skills/verify_hallucination_guard/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/verify_hallucination_guard/SKILL.md) | 18 |
| [[Agent-Skill-verify_zero_leak_security]] | [`.agents/skills/verify_zero_leak_security/SKILL.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.agents/skills/verify_zero_leak_security/SKILL.md) | 18 |

## GitHub governance and contribution

| Wiki page | Repository source | Source lines / Wiki note |
| --- | --- | ---: |
| [[Code-of-Conduct]] | [`.github/CODE_OF_CONDUCT.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.github/CODE_OF_CONDUCT.md) | 61 |
| [[Contributing-Guidelines]] | [`.github/CONTRIBUTING.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.github/CONTRIBUTING.md) | 76 |
| [[GitHub-copilot-instructions]] | [`.github/copilot-instructions.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.github/copilot-instructions.md) | 14 |
| [[Pull-Request-Template]] | [`.github/pull_request_template.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.github/pull_request_template.md) | 18 |
| [[Security-Reporting]] | [`.github/SECURITY.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.github/SECURITY.md) | 67 |
| [[Support]] | [`.github/SUPPORT.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/.github/SUPPORT.md) | 61 |

## Root and miscellaneous project documents

| Wiki page | Repository source | Lines in exported page |
| --- | --- | ---: |
| [[Agent-Operating-Guide]] | [`AGENTS.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/AGENTS.md) | 70 |
| [[AI-Agent-Inspection]] | [`AI_INSPECTION.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/AI_INSPECTION.md) | 197 |
| [[Video-Assets]] | [`assets/video/README.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/assets/video/README.md) | 28 |
| [[Claude-Agent-Instructions]] | [`CLAUDE.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/CLAUDE.md) | 66 |
| [[Gemini-Agent-Instructions]] | [`GEMINI.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/GEMINI.md) | 59 |
| [[Privacy-and-Network-Behavior]] | [`PRIVACY.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/PRIVACY.md) | Expanded; source linked |
| [[Project-Overview]] | [`README.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/README.md) | 780 |
| [[Security-Review]] | [`SECURITY-REVIEW.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/SECURITY-REVIEW.md) | Expanded; source linked |

## Project documentation and release history

| Wiki page | Repository source | Source lines / Wiki note |
| --- | --- | ---: |
| [[Architecture]] | [`docs/ARCHITECTURE.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/ARCHITECTURE.md) | 42 |
| [[Changelog]] | [`docs/CHANGELOG.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/CHANGELOG.md) | 759 |
| [[GitHub-Actions-and-Precommit]] | [`docs/github_action_guide.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/github_action_guide.md) | 100 |
| [[Guarded-Self-Healing]] | [`docs/guarded-self-healing.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/guarded-self-healing.md) | 86 |
| [[Anti-REA-Launch-Kit]] | [`docs/LAUNCH_KIT_ANTI_REA.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/LAUNCH_KIT_ANTI_REA.md) | 120 |
| [[Japanese-Guide]] | [`docs/README.ja.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/README.ja.md) | 188 |
| [[Turkish-Guide]] | [`docs/README.tr.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/README.tr.md) | 204 |
| [[Chinese-Guide]] | [`docs/README.zh.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/README.zh.md) | 188 |
| [[Local-Benchmark-Report]] | [`docs/REAL_PC_BENCHMARK_REPORT.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/REAL_PC_BENCHMARK_REPORT.md) | 51 |
| [[Release-Notes-v10.0.0]] | [`docs/release_notes_v10.0.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/release_notes_v10.0.0.md) | 48 |
| [[Release-Notes-v10.1.0]] | [`docs/release_notes_v10.1.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/release_notes_v10.1.0.md) | 59 |
| [[Release-Notes-v10.2.0]] | [`docs/release_notes_v10.2.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/release_notes_v10.2.0.md) | 73 |
| [[Release-Notes-v10.3.0]] | [`docs/release_notes_v10.3.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/release_notes_v10.3.0.md) | 71 |
| [[Release-Notes-v10.4.0]] | [`docs/release_notes_v10.4.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/release_notes_v10.4.0.md) | 89 |
| [[Release-Notes-v10.5.0]] | [`docs/release_notes_v10.5.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/release_notes_v10.5.0.md) | 90 |
| [[Release-Notes-v10.6.0]] | [`docs/release_notes_v10.6.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/release_notes_v10.6.0.md) | 109 |
| [[Release-Notes-v10.7.0]] | [`docs/release_notes_v10.7.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/release_notes_v10.7.0.md) | 82 |
| [[Release-Notes-v11.11.0]] | [`docs/release_notes_v11.11.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/release_notes_v11.11.0.md) | 44 |
| [[Release-Notes-12.2.1]] | [`docs/releases/v12.2.1.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.2.1.md) | 34 |
| [[Release-Notes-12.2.2]] | [`docs/releases/v12.2.2.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.2.2.md) | 38 |
| [[Release-Notes-12.3.0]] | [`docs/releases/v12.3.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.3.0.md) | 15 |
| [[Release-Notes-12.3.1]] | [`docs/releases/v12.3.1.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.3.1.md) | 12 |
| [[Release-Notes-12.3.2]] | [`docs/releases/v12.3.2.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.3.2.md) | 12 |
| [[Release-Notes-12.3.3]] | [`docs/releases/v12.3.3.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.3.3.md) | 12 |
| [[Release-Notes-12.3.5]] | [`docs/releases/v12.3.5.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.3.5.md) | Current source |
| [[Release-Notes-12.3.6]] | [`docs/releases/v12.3.6.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.3.6.md) | Current source |
| [[Release-Notes-12.3.7]] | [`docs/releases/v12.3.7.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.3.7.md) | Current source |
| [[Release-Notes-12.3.8]] | [`docs/releases/v12.3.8.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.3.8.md) | Current source |
| [[Release-Notes-12.3.9]] | [`docs/releases/v12.3.9.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.3.9.md) | Current source |
| [[Release-Notes-12.4.0]] | [`docs/releases/v12.4.0.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.4.0.md) | Current source |
| [[Release-Notes-12.4.1]] | [`docs/releases/v12.4.1.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.4.1.md) | Current source |
| [[Release-Notes-12.4.2]] | [`docs/releases/v12.4.2.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.4.2.md) | Current source |
| [[Release-Notes-12.4.3]] | [`docs/releases/v12.4.3.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.4.3.md) | Current source |
| [[Release-Notes-12.4.4]] | [`docs/releases/v12.4.4.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/releases/v12.4.4.md) | Current source |
| [[Roadmap]] | [`docs/ROADMAP.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/ROADMAP.md) | 109 |
| [[Developer-Walkthrough]] | [`docs/WALKTHROUGH.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/WALKTHROUGH.md) | 177 |
| [[Whitepaper]] | [`docs/WHITE_PAPER_TZERO_V10.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/WHITE_PAPER_TZERO_V10.md) | 248 |
| [[Workspace-Orchestration]] | [`docs/WORKSPACE_ORCHESTRATION.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/WORKSPACE_ORCHESTRATION.md) | 57 |
| [[AI-and-TZero-Manifesto]] | [`docs/YAPAY_ZEKA_GELISTIRME_VE_T_ZERO_ALGORITMASI.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/YAPAY_ZEKA_GELISTIRME_VE_T_ZERO_ALGORITMASI.md) | 926 |
| [[Hallucination-Guard-Report]] | [`docs/ZERO_HALLUCINATION_PROOF.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/ZERO_HALLUCINATION_PROOF.md) | 135 |

## Packages, clients, and hosted surfaces

| Wiki page | Repository source | Source lines / Wiki note |
| --- | --- | ---: |
| [[VSCode-Extension-Guide]] | [`extensions/vscode/README.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/extensions/vscode/README.md) | 85 |
| [[Hugging-Face-Deployment]] | [`huggingface-space/README.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/huggingface-space/README.md) | 34 |
| [[Installer-npm-CHANGELOG]] | [`installers/npm/CHANGELOG.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/installers/npm/CHANGELOG.md) | 75 |
| [[NPM-Package-Contributing]] | [`installers/npm/CONTRIBUTING.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/installers/npm/CONTRIBUTING.md) | 76 |
| [[NPM-Installer-Guide]] | [`installers/npm/README.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/installers/npm/README.md) | Updated guide; source linked |
| [[Showcase-Project]] | [`tzero-showcase/README.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero-showcase/README.md) | 59 |
