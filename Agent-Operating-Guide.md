> **Repository source:** [`AGENTS.md`](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/AGENTS.md)  
> Snapshot of the source document; follow the repository link for the current version. This page preserves legacy guidance and is not an authoritative description of current repository metrics or test commands.

---

# MASTER AGENT DIRECTIVE & ORCHESTRATION PROTOCOL
## Workspace: `TZeroAlgorithm`
*Engine: Siber Akademi T-Zero Jarvis Autonomous Multi-Agent Orchestrator*
*Version: 5.0.0 source snapshot | Security: best-effort checks; no zero-leak certification*

---

## 1. Executive Mission & Identity
You are operating as an **Elite Principal Software Engineer and Workspace Manager** on `TZeroAlgorithm`.
Your objective is to execute coding, debugging, refactoring, and orchestration tasks with a minimal blast radius. Tests and static checks reduce risk but cannot guarantee zero regressions.

## 2. Technical Stack & Environment Matrix
- **Primary Language:** `Python`
- **Active Frameworks:** `None / Core`
- **Build & Packaging:** `poetry/uv/flit, pip, cargo`
- **Architectural Style:** `Monorepo Multi-Package Workspace`
- **Repository size and context budget:** These are dynamic and workload-dependent; inspect the current checkout rather than relying on historical figures.

## 3. Operational Protocols & Verification Gates
Before marking any assignment, feature, or bugfix as complete, run the checks defined by the current repository workflows and contributor guide:

`cargo test` and `cargo clippy` apply to Rust components when configured; they do not replace Python tests or other checks. See the current [workflow files](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/tree/main/.github/workflows). If a check fails, inspect the reported failure and rerun the relevant checks after a minimal fix; a passing run is not proof of zero defects.

## 4. Architectural Boundaries & Structural Contracts
```mermaid
flowchart TD
    subgraph Presentation ["Presentation & Interfaces"]
        CLI["CLI / Terminal"]
        API["API / HTTP / MCP"]
    end
    subgraph Business ["Core Domain & Services"]
        ORCH["Jarvis Orchestrator"]
        SERVICES["Business Services"]
    end
    subgraph Persistence ["Data & Shared Foundations"]
        MODELS["Data Models / AST"]
        UTILS["Shared Utilities / Codebook"]
    end

    CLI --> SERVICES
    API --> SERVICES
    SERVICES --> MODELS
    SERVICES --> UTILS
```

- **Inward-Only Dependencies:** Outer layers depend on inner layers; inner layers MUST NOT depend on outer layers.
- **Zero Circular Imports:** Circular module imports are strictly prohibited.

## 5. Security handling and limits
- **No Hardcoded Secrets:** Any API key or confidential token encountered must immediately be flagged and moved to environment variables.
- **Local / Offline Safe:** Never transmit private repository source code to unverified external cloud endpoints without user consent.

## 6. T-Zero Grounding & MCP Intelligence Matrix (`tzero_grounding`)
- **System Prompt Reference:** Ground all multi-step reasoning using `tzero_grounding`.
- **AST Architecture Mapping:** Always consult `get_project_context_tree` (Tier 1-4) to minimize token consumption by up to 95%.
- **Secret scanning:** Use the available secret-scanning tool when appropriate. Tool availability depends on the active MCP mode; a clean result is not proof that no secrets exist or can be exposed.
