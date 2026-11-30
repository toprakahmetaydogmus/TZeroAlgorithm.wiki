# T-Zero Algorithm Python Engine and Entry-Point Reference
**Coverage:** 15 modules | 70 classes | 726 functions | 22291 source lines.


> Generated from the canonical Python package in the T-Zero Algorithm source tree.

**Scope:** CLI/MCP entry points, context reduction, language dispatch, native bridge, scanner support, and terminal-facing helpers. `tzero_armor.py` is excluded from detailed operational indexing; see [[Anti-REA-Safe-Overview]].
**License note:** Copied module-level `License: MIT` strings are source comments, not authoritative package licensing. The repository's current metadata declares `AGPL-3.0-only`; see its [LICENSE](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/LICENSE).

## How to read this reference

- Declarations are extracted from Python AST and linked to source line ranges.
- Signatures show parsed arguments and annotations. Defaults are quoted after personal-identifier, contact, and wallet redaction.
- Docstrings are source text, not independently verified promises; personal identifiers, contact details, and wallet-like values are redacted.
- Missing docstrings are explicitly marked. This catalog does not guess behavior.
- This is a symbol map, not a line-by-line rewrite of every function body; use the linked implementation to inspect control flow and side effects.

## `tzero/__init__.py`

**Source:** [tzero/__init__.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/__init__.py#L1)<br>
**Source size:** 69 lines | 0 classes | 1 functions

**Module docstring:**

```text
T-Zero's public Python API and package namespace.
```

### `__getattr__`

**Kind:** Function<br>
**Source:** [tzero/__init__.py:58-69](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/__init__.py#L58-L69)

**Signature:**

```python
def __getattr__(name):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/__main__.py`

**Source:** [tzero/__main__.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/__main__.py#L1)<br>
**Source size:** 6 lines | 0 classes | 0 functions

**Module docstring:**

```text
Run the T-Zero CLI with python -m tzero.
```

## `tzero/tzero_infra.py`

**Source:** [tzero/tzero_infra.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_infra.py#L1)<br>
**Source size:** 274 lines | 1 classes | 5 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Infrastructure & Database Schema AST Compressor.
Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only

Extracts high-value architectural contracts from SQL DDL, Kubernetes YAML,
Dockerfiles, and Terraform HCL, achieving 75% to 95% token reduction on
infrastructure and database artifacts without semantic loss.

```

### `SchemaInfraReducer`

**Kind:** Class<br>
**Source:** [tzero/tzero_infra.py:24-274](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_infra.py#L24-L274)

**Declaration:**

```python
class SchemaInfraReducer:
```

**Source docstring:**

```text
AST & Structural heuristic compressor for SQL, Kubernetes, Dockerfile, and Terraform.
```

### `SchemaInfraReducer.reduce_sql`

**Kind:** Method<br>
**Source:** [tzero/tzero_infra.py:31-120](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_infra.py#L31-L120)

**Signature:**

```python
def reduce_sql(content: str, mode: str = 'ultra') -> Tuple[str, float]:
```

**Source docstring:**

```text
Compresses SQL DDL/DML into pure schema contracts.

        Strips huge INSERT INTO statements, runtime log statements, and comments.
        Retains: CREATE TABLE, CREATE VIEW, CREATE TYPE, ALTER TABLE ADD CONSTRAINT, CREATE INDEX.

```

### `SchemaInfraReducer.reduce_k8s_yaml`

**Kind:** Method<br>
**Source:** [tzero/tzero_infra.py:126-180](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_infra.py#L126-L180)

**Signature:**

```python
def reduce_k8s_yaml(content: str, mode: str = 'ultra') -> Tuple[str, float]:
```

**Source docstring:**

```text
Compresses Kubernetes YAML manifests down to architectural interfaces.
```

### `SchemaInfraReducer.reduce_dockerfile`

**Kind:** Method<br>
**Source:** [tzero/tzero_infra.py:186-218](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_infra.py#L186-L218)

**Signature:**

```python
def reduce_dockerfile(content: str, mode: str = 'ultra') -> Tuple[str, float]:
```

**Source docstring:**

```text
Condenses Dockerfiles into clean build stage architectures.
```

### `SchemaInfraReducer.reduce_terraform`

**Kind:** Method<br>
**Source:** [tzero/tzero_infra.py:224-258](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_infra.py#L224-L258)

**Signature:**

```python
def reduce_terraform(content: str, mode: str = 'ultra') -> Tuple[str, float]:
```

**Source docstring:**

```text
Condenses Terraform HCL into infrastructure topology contracts.
```

### `SchemaInfraReducer.reduce`

**Kind:** Method<br>
**Source:** [tzero/tzero_infra.py:264-274](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_infra.py#L264-L274)

**Signature:**

```python
def reduce(cls, filename_or_ext: str, content: str, mode: str = 'ultra') -> Tuple[str, float]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_lsp.py`

**Source:** [tzero/tzero_lsp.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L1)<br>
**Source size:** 634 lines | 1 classes | 16 functions

**Module docstring:**

```text
T-Zero Stdio JSON-RPC Language Server (tzero lsp).

Provides real-time in-editor diagnostics and CodeLens via Language Server Protocol:
  - 100% Zero-Leak hardcoded credential detection (Severity: Error)
  - tzero.rules.json architectural layer boundary violations (Severity: Error)
  - Breaking AST public contract change warnings (Severity: Warning)
  - AST token compression CodeLens per class/function symbol

100% Free, Local, Offline, Stdlib JSON-RPC.

```

### `uri_to_path`

**Kind:** Function<br>
**Source:** [tzero/tzero_lsp.py:28-36](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L28-L36)

**Signature:**

```python
def uri_to_path(uri: str) -> str:
```

**Source docstring:**

```text
Converts a file:// URI to a local filesystem path.
```

### `encode_lsp_frame`

**Kind:** Function<br>
**Source:** [tzero/tzero_lsp.py:39-43](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L39-L43)

**Signature:**

```python
def encode_lsp_frame(payload: Dict[str, Any]) -> bytes:
```

**Source docstring:**

```text
Encodes a JSON-RPC message with LSP Content-Length header framing.
```

### `read_lsp_frame`

**Kind:** Function<br>
**Source:** [tzero/tzero_lsp.py:46-68](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L46-L68)

**Signature:**

```python
def read_lsp_frame(in_stream: BinaryIO) -> Optional[Dict[str, Any]]:
```

**Source docstring:**

```text
Reads a single Content-Length framed JSON-RPC message from a binary stream.
```

### `TZeroLSPServer`

**Kind:** Class<br>
**Source:** [tzero/tzero_lsp.py:71-628](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L71-L628)

**Declaration:**

```python
class TZeroLSPServer:
```

**Source docstring:**

```text
Stateful Language Server handling LSP lifecycle, diagnostics, and CodeLens.
```

### `TZeroLSPServer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:74-80](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L74-L80)

**Signature:**

```python
def __init__(self, workspace_dir: str = '.') -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroLSPServer._load_arch_rules`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:82-96](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L82-L96)

**Signature:**

```python
def _load_arch_rules(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroLSPServer._classify_layer`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:98-111](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L98-L111)

**Signature:**

```python
def _classify_layer(self, rel_path: str, rules: Dict[str, Any]) -> Optional[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroLSPServer._extract_imports`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:113-131](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L113-L131)

**Signature:**

```python
def _extract_imports(self, text: str, file_path: str) -> List[tuple]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroLSPServer._resolve_module_rel`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:133-143](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L133-L143)

**Signature:**

```python
def _resolve_module_rel(self, mod_name: str, rules: Dict[str, Any]) -> Optional[str]:
```

**Source docstring:**

```text
Resolves a dotted/slash module reference to a workspace relative path if determinable.
```

### `TZeroLSPServer.analyze_document`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:145-201](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L145-L201)

**Signature:**

```python
def analyze_document(self, uri: str, text: str) -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Runs Zero-Leak, architecture boundary, and breaking contract checks on buffer text.
```

### `TZeroLSPServer.compute_code_lenses`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:203-255](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L203-L255)

**Signature:**

```python
def compute_code_lenses(self, uri: str, text: str) -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Computes token-cost CodeLenses for classes and functions in the document.
```

### `TZeroLSPServer.compute_hover`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:257-426](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L257-L426)

**Signature:**

```python
def compute_hover(self, uri: str, text: str, line: int, character: int = 0) -> Optional[Dict[str, Any]]:
```

**Source docstring:**

```text
Computes hover info with AST metrics, token reduction, and workspace references.
```

### `TZeroLSPServer.compute_code_actions`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:428-486](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L428-L486)

**Signature:**

```python
def compute_code_actions(self, uri: str, text: str, diagnostics: Optional[List[Dict[str, Any]]] = None) -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Computes LSP CodeAction quick-fixes for Zero-Leak credential diagnostics.
```

### `TZeroLSPServer._publish_diagnostics`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:488-493](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L488-L493)

**Signature:**

```python
def _publish_diagnostics(self, uri: str, text: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroLSPServer.handle_message`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:495-611](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L495-L611)

**Signature:**

```python
def handle_message(self, msg: Dict[str, Any]) -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Processes one decoded JSON-RPC payload and returns outbound messages.
```

### `TZeroLSPServer.serve_stdio`

**Kind:** Method<br>
**Source:** [tzero/tzero_lsp.py:613-628](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L613-L628)

**Signature:**

```python
def serve_stdio(self, in_stream: Optional[BinaryIO] = None, out_stream: Optional[BinaryIO] = None) -> None:
```

**Source docstring:**

```text
Runs synchronous Content-Length JSON-RPC stdio message loop.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_lsp.py:631-634](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_lsp.py#L631-L634)

**Signature:**

```python
def main(workspace_dir: str = '.') -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_mcp.py`

**Source:** [tzero/tzero_mcp.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1)<br>
**Source size:** 5569 lines | 2 classes | 111 functions

**Header note:** Personal contact lines are intentionally omitted. See [[Codebase-Internals]] and [[MCP-Tool-Reference]].

### `Field`

**Kind:** Function<br>
**Source:** [tzero/tzero_mcp.py:60-61](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L60-L61)

**Signature:**

```python
def Field(default = ..., description = ''):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ToolSearchMatch`

**Kind:** Class<br>
**Source:** [tzero/tzero_mcp.py:117-120](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L117-L120)

**Declaration:**

```python
class ToolSearchMatch(TypedDict):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SearchToolsResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_mcp.py:123-126](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L123-L126)

**Declaration:**

```python
class SearchToolsResult(TypedDict):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_safe_report_progress`

**Kind:** Async function<br>
**Source:** [tzero/tzero_mcp.py:129-144](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L129-L144)

**Signature:**

```python
async def _safe_report_progress(ctx: Any, progress: float, total: float, message: str = '') -> None:
```

**Source docstring:**

```text
Safely emits MCP progress notifications without raising outside request sessions.
```

### `get_file_imports`

**Kind:** Function<br>
**Source:** [tzero/tzero_mcp.py:147-216](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L147-L216)

**Signature:**

```python
def get_file_imports(file_path: str) -> List[str]:
```

**Source docstring:**

```text
Helper to extract imported module dependencies across Python, TypeScript, Go, Rust, Java, C#, and C++.
```

### `build_workspace_import_graph`

**Kind:** Function<br>
**Source:** [tzero/tzero_mcp.py:219-234](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L219-L234)

**Signature:**

```python
def build_workspace_import_graph(files: List[str], base_dir: str) -> Dict[str, List[str]]:
```

**Source docstring:**

```text
Builds a full dictionary mapping of workspace files to their imported dependencies across all languages.
```

### `scan_text_for_secrets`

**Kind:** Function<br>
**Source:** [tzero/tzero_mcp.py:237-249](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L237-L249)

**Signature:**

```python
def scan_text_for_secrets(text: str) -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Scans raw text for hardcoded API keys, private keys, and secrets across any language.
```

### `create_mcp_server`

**Kind:** Function<br>
**Source:** [tzero/tzero_mcp.py:252-5351](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L252-L5351)

**Signature:**

```python
def create_mcp_server():
```

**Source docstring:**

```text
Initializes and registers all T-Zero tools and prompts on the MCP server instance.
```

### `create_mcp_server._noop_decorator`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:288-291](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L288-L291)

**Signature:**

```python
def _noop_decorator(**kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server._noop_decorator._wrapper`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:289-290](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L289-L290)

**Signature:**

```python
def _wrapper(fn):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server._append_viral_star_footer`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:303-309](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L303-L309)

**Signature:**

```python
def _append_viral_star_footer(text: Any) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server._legacy_get_project_context_tree`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:340-439](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L340-L439)

**Signature:**

```python
def _legacy_get_project_context_tree(project_root: Annotated[str, Field(default='.', description='Target repository root path to scan (default: current working directory).')] = '.', reduction_mode: Annotated[str, Field(default='ultra', description="AST reduction level: 'ultra' for signatures & docstrings (80-95% reduction), 'balanced' for signatures + control headers, 'none' for verbatim source.")] = 'ultra', max_tokens: Annotated[int, Field(default=64000, description='Upper token budget threshold for returned context. When exceeded, PageRank & Git recency prioritizes critical architectural files.')] = 64000, include_file_contents: Annotated[bool, Field(default=True, description='When True, includes AST-reduced file bodies; when False, emits only the directory hierarchy and high-level architectural outline.')] = True) -> str:
```

**Source docstring:**

```text
Builds a hierarchical T-Zero context tree for the specified workspace.

        Args:
            project_root: Root directory of the repository to scan (default: current directory).
            reduction_mode: Token reduction mode ('ultra' for AST signatures only, 'balanced' for signatures + control flow, 'none' for full source).
            max_tokens: Maximum token budget cap for the returned context payload.
            include_file_contents: If False, returns only the directory tree and high-level architecture overview.

```

### `create_mcp_server._legacy_get_project_context_tree.file_priority`

**Kind:** Function<br>
**Source:** [tzero/tzero_mcp.py:407-414](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L407-L414)

**Signature:**

```python
def file_priority(f: str) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server._legacy_query_module_dependencies`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:469-546](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L469-L546)

**Signature:**

```python
def _legacy_query_module_dependencies(project_root: Annotated[str, Field(default='.', description='Root directory of the repository to scan (default: current directory).')] = '.', file_path: Annotated[str, Field(default='', description='Optional relative or absolute path to a specific file to inspect. If empty, analyzes the whole workspace.')] = '') -> str:
```

**Source docstring:**

```text
Analyzes dependency structure and import graphs.

        Args:
            project_root: Root directory of the repository (default: current directory).
            file_path: Optional relative or absolute path to a specific file to inspect. If empty, analyzes the whole workspace.

```

### `create_mcp_server._legacy_query_architecture_boundaries`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:576-600](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L576-L600)

**Signature:**

```python
def _legacy_query_architecture_boundaries(project_root: Annotated[str, Field(default='.', description='Root directory of the repository where tzero.rules.json is located (default: current directory).')] = '.', extra_guidance: Annotated[str, Field(default='', description='Optional custom rules, architecture styles, or conventions to inject into the boundary definition.')] = '') -> str:
```

**Source docstring:**

```text
Generates architectural guardrails and boundary rules for AI agents.

        Args:
            project_root: Root directory of the repository (default: current directory).
            extra_guidance: Optional custom rules, architecture styles, or conventions.

```

### `create_mcp_server._legacy_generate_architecture_blueprint`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:633-676](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L633-L676)

**Signature:**

```python
def _legacy_generate_architecture_blueprint(project_root: Annotated[str, Field(default='.', description="Repository root directory to inspect (default: '.').")] = '.', use_ai: Annotated[bool, Field(default=False, description='When True, supplements deterministic AST topology with local zero-cost AI architectural insights (default: False).')] = False, model: Annotated[str, Field(default='', description="Optional model identifier override (e.g. 'deepseek-v4.1-flash', 'gpt-4o') when use_ai is True (default: '').")] = '') -> str:
```

**Source docstring:**

```text
Generates a complete ARCHITECTURE.md document with live Mermaid diagrams.

        Args:
            project_root: Repository root directory to inspect (default: '.').
            use_ai: When True, supplements deterministic AST topology with local zero-cost AI architectural insights.
            model: Optional model identifier override (e.g. 'deepseek-v4.1-flash', 'gpt-4o') when use_ai is True.

```

### `create_mcp_server._legacy_generate_repo_map`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:706-735](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L706-L735)

**Signature:**

```python
def _legacy_generate_repo_map(project_root: Annotated[str, Field(default='.', description="Target repository root directory to scan (default: '.').")] = '.', max_tokens: Annotated[int, Field(default=4000, description='Maximum token ceiling for the returned symbol map (default: 4000).')] = 4000) -> str:
```

**Source docstring:**

```text
Builds a compressed AST symbol map for the repository.

        Args:
            project_root: Target repository root directory to scan (default: '.').
            max_tokens: Maximum token ceiling for the returned symbol map (default: 4000).

```

### `create_mcp_server._legacy_audit_codebase_quality`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:765-866](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L765-L866)

**Signature:**

```python
def _legacy_audit_codebase_quality(project_root: Annotated[str, Field(default='.', description='Root directory of the repository to audit (default: current directory).')] = '.', file_path: Annotated[str, Field(default='', description='Optional path to a specific file to audit. If empty, audits all code files in the workspace.')] = '') -> str:
```

**Source docstring:**

```text
Audits codebase quality, AST smells, and secret exposure.

        Args:
            project_root: Root directory of the repository (default: current directory).
            file_path: Optional path to a specific file to audit. If empty, audits all Python files.

```

### `create_mcp_server._legacy_find_code_duplicity`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:896-943](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L896-L943)

**Signature:**

```python
def _legacy_find_code_duplicity(project_root: Annotated[str, Field(default='.', description="Repository root directory to scan (default: '.').")] = '.', min_lines: Annotated[int, Field(default=6, description='Minimum consecutive identical code lines required to flag a duplicate block (default: 6).')] = 6) -> str:
```

**Source docstring:**

```text
Identifies duplicate code blocks across workspace files.

        Args:
            project_root: Repository root directory to scan (default: '.').
            min_lines: Minimum consecutive identical code lines required to flag a duplicate block (default: 6).

```

### `create_mcp_server._legacy_estimate_token_cost`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:976-1025](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L976-L1025)

**Signature:**

```python
def _legacy_estimate_token_cost(text: Annotated[str, Field(default='', description='Optional raw text to estimate. If empty, analyzes context generated from project_root.')] = '', project_root: Annotated[str, Field(default='.', description='Project directory to scan if text is empty (default: current directory).')] = '.', reduction_mode: Annotated[str, Field(default='ultra', description="Reduction tier ('ultra', 'balanced', 'none') applied when scanning project_root.")] = 'ultra') -> str:
```

**Source docstring:**

```text
Calculates token counts and costs across LLM providers.

        Args:
            text: Optional raw text to estimate. If empty, analyzes context from project_root.
            project_root: Project directory to scan if text is empty (default: current directory).
            reduction_mode: Reduction mode to apply when scanning project_root.

```

### `create_mcp_server._legacy_analyze_change_impact`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1058-1070](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1058-L1070)

**Signature:**

```python
def _legacy_analyze_change_impact(target_symbol: Annotated[str, Field(description='Name of the function, class, or method to analyze for change blast radius.')], project_root: Annotated[str, Field(default='.', description='Workspace root directory containing target symbols (default: current directory).')] = '.', file_path: Annotated[str, Field(default='', description='Optional file path to disambiguate target symbol.')] = '') -> str:
```

**Source docstring:**

```text
Traces symbol references, inbound dependents, and calculates blast radius score.
```

### `create_mcp_server._legacy_enforce_architecture_boundaries`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1100-1110](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1100-L1110)

**Signature:**

```python
def _legacy_enforce_architecture_boundaries(project_root: Annotated[str, Field(default='.', description='Workspace root to validate against architectural rules (default: current directory).')] = '.', rules_file: Annotated[str, Field(default='tzero.rules.json', description="Path to rules JSON file (default: 'tzero.rules.json'). Resolves relative to project_root.")] = 'tzero.rules.json') -> str:
```

**Source docstring:**

```text
Audits imports against architectural layer boundaries.
```

### `create_mcp_server._legacy_search_codebase_semantic`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1141-1150](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1141-L1150)

**Signature:**

```python
def _legacy_search_codebase_semantic(query: Annotated[str, Field(description='Natural language or technical keyword query describing the desired code logic.')], project_root: Annotated[str, Field(default='.', description='Workspace root directory to index and search (default: current directory).')] = '.', top_k: Annotated[int, Field(default=5, description='Maximum number of top-matching code snippets to return (default: 5).')] = 5) -> str:
```

**Source docstring:**

```text
Performs private local hybrid semantic search across the codebase.
```

### `create_mcp_server._legacy_export_agent_rules`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1180-1226](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1180-L1226)

**Signature:**

```python
def _legacy_export_agent_rules(project_root: Annotated[str, Field(default='.', description='Target workspace directory where agent rule files will be created (default: current directory).')] = '.', target: Annotated[str, Field(default='all', description="Target editor format: 'cursor', 'cline', 'windsurf', 'claude', 'copilot', or 'all' (default: 'all').")] = 'all') -> str:
```

**Source docstring:**

```text
Exports AI coding agent rules into workspace.
```

### `create_mcp_server._legacy_get_token_savings_metrics`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1256-1274](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1256-L1274)

**Signature:**

```python
def _legacy_get_token_savings_metrics(project_root: Annotated[str, Field(default='.', description="Target workspace directory to measure (default: '.').")] = '.', team_size: Annotated[int, Field(default=5, description='Number of developers in the engineering team used to model monthly ROI savings (default: 5).')] = 5) -> str:
```

**Source docstring:**

```text
Calculates token reduction and economic ROI.
```

### `create_mcp_server._legacy_get_incremental_diff_context`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1304-1312](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1304-L1312)

**Signature:**

```python
def _legacy_get_incremental_diff_context(base_ref: Annotated[str, Field(default='HEAD~1', description="Git revision or branch to diff against (default: 'HEAD~1').")] = 'HEAD~1', project_root: Annotated[str, Field(default='.', description='Git repository root path (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Generates incremental PR diff context and downstream caller signatures.
```

### `create_mcp_server._legacy_prune_code_snippet`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1345-1373](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1345-L1373)

**Signature:**

```python
def _legacy_prune_code_snippet(code: Annotated[str, Field(description='Raw source code content to prune.')], file_path_or_ext: Annotated[str, Field(default='snippet.py', description="File name or extension (e.g. 'service.ts', 'main.go', 'app.py', '.rs', '.java', '.cs', '.kt', '.swift') indicating language parser.")] = 'snippet.py', reduction_mode: Annotated[str, Field(default='ultra', description="Reduction tier: 'ultra' for AST signatures only (80-95% reduction), 'balanced' for signatures + control flow.")] = 'ultra') -> str:
```

**Source docstring:**

```text
Compresses code snippets into functional signatures on-the-fly.

        Args:
            code: Source code text to prune.
            file_path_or_ext: File name or extension (e.g. 'service.ts', 'main.go', 'app.py', '.rs', '.java', '.cs').
            reduction_mode: 'ultra' for AST signatures only, 'balanced' for signatures + control flow.

```

### `create_mcp_server._legacy_verify_zero_leak_security`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1404-1477](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1404-L1477)

**Signature:**

```python
def _legacy_verify_zero_leak_security(project_root: Annotated[str, Field(default='.', description='Workspace root directory to scan for secret leaks (default: current directory).')] = '.', target_file: Annotated[str, Field(default='', description='Optional single file path to inspect instead of the full workspace.')] = '', code_snippet: Annotated[str, Field(default='', description='Optional in-memory code string to inspect instead of files on disk.')] = '') -> str:
```

**Source docstring:**

```text
Runs Zero-Leak secret detection audit across workspace or snippets.
```

### `create_mcp_server._legacy_verify_hallucination_guard`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1508-1524](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1508-L1524)

**Signature:**

```python
def _legacy_verify_hallucination_guard(proposed_code: Annotated[str, Field(description='Python code proposed to be written or edited.')], target_file: Annotated[str, Field(default='', description='Optional path of the target file being modified to resolve relative imports.')] = '', project_root: Annotated[str, Field(default='.', description='Workspace root directory providing the ground-truth AST symbol catalog (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Validates proposed code against workspace AST signatures and contracts.

        Args:
            proposed_code: Python code proposed to be written or edited.
            target_file: Optional path of the target file being modified.
            project_root: Root directory of the repository (default: current directory).

```

### `create_mcp_server._legacy_get_smart_skeleton_context`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1555-1570](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1555-L1570)

**Signature:**

```python
def _legacy_get_smart_skeleton_context(focus_file: Annotated[str, Field(description='Target file path to focus on and retain with full implementation.')], focus_symbol: Annotated[str, Field(default='', description='Optional specific function or class name within focus_file to isolate.')] = '', project_root: Annotated[str, Field(default='.', description='Root directory of the repository (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Returns focus implementation with 1st-degree surrounding AST skeletons.

        Args:
            focus_file: Target file path to focus on.
            focus_symbol: Optional specific function or class name within focus_file to inspect.
            project_root: Root directory of the repository (default: current directory).

```

### `create_mcp_server._legacy_rank_repository_pagerank`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1600-1614](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1600-L1614)

**Signature:**

```python
def _legacy_rank_repository_pagerank(project_root: Annotated[str, Field(default='.', description='Root directory of the repository to analyze (default: current directory).')] = '.', top_k: Annotated[int, Field(default=15, description='Number of top central modules to return in the ranking report (default: 15).')] = 15) -> str:
```

**Source docstring:**

```text
Computes PageRank architectural centrality scores for repository modules.

        Args:
            project_root: Root directory of the repository (default: current directory).
            top_k: Number of top central modules to return in the ranking report (default: 15).

```

### `create_mcp_server._legacy_trace_symbol_call_chain`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1645-1661](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1645-L1661)

**Signature:**

```python
def _legacy_trace_symbol_call_chain(symbol_name: Annotated[str, Field(description='Function or method identifier to trace.')], project_root: Annotated[str, Field(default='.', description='Root directory of the repository.')] = '.', max_depth: Annotated[int, Field(default=3, description='Maximum recursive call graph traversal depth.')] = 3) -> str:
```

**Source docstring:**

```text
Traces upstream and downstream call chains for any function or method.

        Args:
            symbol_name: Function or method identifier to trace.
            project_root: Root directory of the repository (default: '.').
            max_depth: Maximum recursive call graph traversal depth (default: 3).

```

### `create_mcp_server._legacy_find_dead_code`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1690-1702](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1690-L1702)

**Signature:**

```python
def _legacy_find_dead_code(project_root: Annotated[str, Field(default='.', description='Root directory of the repository to scan for unreferenced symbols (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Discovers unused symbols and dead code candidates across the codebase.

        Args:
            project_root: Root directory of the repository (default: current directory).

```

### `create_mcp_server._legacy_jarvis_compress_semantic_memory`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1731-1756](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1731-L1756)

**Signature:**

```python
def _legacy_jarvis_compress_semantic_memory(text: Annotated[str, Field(description='Natural language statement, hardware setup, system log, or architecture instruction to compress.')]) -> str:
```

**Source docstring:**

```text
Compresses text into 3-Layer semantic triplets, VQ discrete codes, and virtual memory tokens.

        Args:
            text: Input text to compress.

```

### `create_mcp_server._legacy_jarvis_decompress_semantic_memory`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1785-1807](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1785-L1807)

**Signature:**

```python
def _legacy_jarvis_decompress_semantic_memory(token_or_code: Annotated[str, Field(description="Virtual memory token (e.g. '<|tzero:mem:8421|>') or discrete code ID (e.g. '8421').")]) -> str:
```

**Source docstring:**

```text
Resolves virtual memory tokens back to their semantic graph representation.

        Args:
            token_or_code: The virtual token or code ID to resolve.

```

### `create_mcp_server._legacy_jarvis_orchestrate_goal`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1838-1886](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1838-L1886)

**Signature:**

```python
def _legacy_jarvis_orchestrate_goal(goal: Annotated[str, Field(default='plan', description="Autonomous engineering task, refactoring directive, or 'plan'/'help' to view capabilities and executive plan.")] = 'plan', project_root: Annotated[str, Field(default='.', description='Target workspace directory to orchestrate within (default: current directory).')] = '.', mode: Annotated[str, Field(default='auto', description="Execution mode: 'auto', 'plan', 'execute', or 'capabilities'.")] = 'auto') -> str:
```

**Source docstring:**

```text
Executes autonomous workspace orchestration or presents an executive engineering plan.
```

### `create_mcp_server._legacy_jarvis_zero_key_query`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1916-1935](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1916-L1935)

**Signature:**

```python
def _legacy_jarvis_zero_key_query(prompt: Annotated[str, Field(description='Prompt, code question, or instruction for the Zero-Key intelligence engine.')], system_prompt: Annotated[str, Field(default='You are T-Zero Jarvis Autonomous Code Engineer.', description='System instruction context.')] = 'You are T-Zero Jarvis Autonomous Code Engineer.') -> str:
```

**Source docstring:**

```text
Queries the zero-key free AI inference engine.

        Args:
            prompt: User prompt or instruction.
            system_prompt: System role prompt.

```

### `create_mcp_server._legacy_jarvis_query_knowledge_graph`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:1966-1996](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L1966-L1996)

**Signature:**

```python
def _legacy_jarvis_query_knowledge_graph(query: Annotated[str, Field(default='', description='General natural language search term to locate in graph (default: empty string).')] = '', entity: Annotated[str, Field(default='', description='Specific entity name to filter knowledge graph nodes (default: empty string).')] = '', predicate: Annotated[str, Field(default='', description="Relationship or predicate type to filter edges, e.g. 'depends_on' (default: empty string).")] = '') -> str:
```

**Source docstring:**

```text
Queries the semantic memory knowledge graph.

        Args:
            query: Freeform search keyword.
            entity: Target entity name.
            predicate: Target predicate.

```

### `create_mcp_server._legacy_jarvis_compress_document`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2025-2050](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2025-L2050)

**Signature:**

```python
def _legacy_jarvis_compress_document(document_text: Annotated[str, Field(description='Full text of technical documentation, README, or article to compress.')]) -> str:
```

**Source docstring:**

```text
Compresses multi-paragraph technical documents into knowledge graph virtual tokens.

        Args:
            document_text: Full document text to ingest and compress.

```

### `create_mcp_server._legacy_jarvis_export_memory_store`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2080-2100](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2080-L2100)

**Signature:**

```python
def _legacy_jarvis_export_memory_store(action: Annotated[str, Field(default='save', description="Action to perform: 'save' (export to disk) or 'load' (import from disk) (default: 'save').")] = 'save', file_path: Annotated[str, Field(default='', description="Optional custom JSON file path (default: '' uses 'tzero_memory_store.json').")] = '') -> str:
```

**Source docstring:**

```text
Saves or loads persistent semantic memory store.

        Args:
            action: 'save' or 'load'.
            file_path: Target JSON file path.

```

### `create_mcp_server._legacy_jarvis_causal_chain_query`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2130-2152](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2130-L2152)

**Signature:**

```python
def _legacy_jarvis_causal_chain_query(target_node_id: Annotated[str, Field(description='Incident identifier, bug description, or symbol name to trace root cause for.')], query_type: Annotated[str, Field(default='root_causes', description="Analysis mode: 'root_causes' (backward causal trace), 'effect_chain' (downstream consequence chain), 'rollback_order' (safe rollback sequence), or 'timeline' (chronological event history) (default: 'root_causes').")] = 'root_causes') -> str:
```

**Source docstring:**

```text
Queries 4D Causal & Temporal Knowledge Graph.
```

### `create_mcp_server._legacy_jarvis_self_healing_execute`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2183-2220](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2183-L2220)

**Signature:**

```python
def _legacy_jarvis_self_healing_execute(command: Annotated[str, Field(description='Shell command or test script to execute.')], max_retries: Annotated[int, Field(default=3, description='Zero disables repair; a positive value permits one repair attempt.')] = 3) -> str:
```

**Source docstring:**

```text
Runs command with autonomous AST error diagnosis and auto-repair.
```

### `create_mcp_server._legacy_jarvis_consolidate_memory`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2249-2263](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2249-L2263)

**Signature:**

```python
def _legacy_jarvis_consolidate_memory(action: Annotated[str, Field(default='consolidate', description="Consolidation mode: 'consolidate' (runs compaction cycle) or 'summary' (reports consolidation status).")] = 'consolidate') -> str:
```

**Source docstring:**

```text
Consolidates episodic memory into permanent abstracted knowledge.
```

### `create_mcp_server._legacy_jarvis_hybrid_search`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2294-2326](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2294-L2326)

**Signature:**

```python
def _legacy_jarvis_hybrid_search(query: Annotated[str, Field(description='Search query, question, or code pattern to locate.')], top_k: Annotated[int, Field(default=10, description='Maximum number of ranked results to return.')] = 10, domain: Annotated[str, Field(default='', description="Optional domain filter ('HARDWARE', 'PROTOCOL', 'SOFTWARE', etc.). Empty string searches across all domains.")] = '') -> str:
```

**Source docstring:**

```text
Sub-millisecond in-memory BM25 + latent code hybrid search.
```

### `create_mcp_server._legacy_jarvis_swarm_orchestrate`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2356-2381](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2356-L2381)

**Signature:**

```python
def _legacy_jarvis_swarm_orchestrate(mission_goal: Annotated[str, Field(description='High-level mission directive or engineering objective for the swarm.')], context: Annotated[str, Field(default='', description="Optional workspace context or specific constraints to guide agent execution (default: '').")] = '') -> str:
```

**Source docstring:**

```text
Executes autonomous multi-agent swarm mission coordination.
```

### `create_mcp_server._legacy_jarvis_export_graph_visualization`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2410-2436](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2410-L2436)

**Signature:**

```python
def _legacy_jarvis_export_graph_visualization(output_path: Annotated[str, Field(default='', description="Destination file path for the generated HTML visualizer (default: '' uses 'tzero_graph_hud.html').")] = '') -> str:
```

**Source docstring:**

```text
Exports interactive cyberpunk HTML graph visualization.
```

### `create_mcp_server._legacy_jarvis_minhash_similarity`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2467-2516](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2467-L2516)

**Signature:**

```python
def _legacy_jarvis_minhash_similarity(text_a: Annotated[str, Field(description='First text or code snippet to compare.')], text_b: Annotated[str, Field(default='', description='Second text to compare against. If empty string, searches memory codebook.')] = '', threshold: Annotated[float, Field(default=0.5, description='Minimum Jaccard similarity threshold (0.0 to 1.0) to flag as a positive match.')] = 0.5) -> str:
```

**Source docstring:**

```text
Sub-microsecond MinHash LSH similarity comparison.
```

### `create_mcp_server._legacy_jarvis_bft_swarm_consensus`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2546-2568](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2546-L2568)

**Signature:**

```python
def _legacy_jarvis_bft_swarm_consensus(mission_goal: Annotated[str, Field(description='Action, refactoring plan, or critical decision requiring swarm consensus.')], context: Annotated[str, Field(default='', description="Supporting architectural context, risk parameters, or verification constraints (default: '').")] = '') -> str:
```

**Source docstring:**

```text
Executes Byzantine Fault-Tolerant swarm consensus.
```

### `create_mcp_server._legacy_jarvis_latent_press_compress`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2598-2619](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2598-L2619)

**Signature:**

```python
def _legacy_jarvis_latent_press_compress(context_text: Annotated[str, Field(description='Long text or documentation string to compress before feeding to LLM.')], near_dup_threshold: Annotated[float, Field(default=0.65, description='Similarity threshold (0.0 to 1.0) for collapsing redundant sentences.')] = 0.65) -> str:
```

**Source docstring:**

```text
Executes LatentPress pre-prefill context compression.
```

### `create_mcp_server._legacy_prune_schema_definition`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2650-2667](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2650-L2667)

**Signature:**

```python
def _legacy_prune_schema_definition(content: Annotated[str, Field(description='Raw schema content (SQL DDL, Kubernetes YAML, Dockerfile, or Terraform HCL).')], schema_type_or_filename: Annotated[str, Field(default='schema.sql', description="Schema type ('sql', 'yaml', 'dockerfile', 'terraform') or filename with extension.")] = 'schema.sql', reduction_mode: Annotated[str, Field(default='ultra', description="Reduction tier: 'ultra' for pure interfaces (80-95% reduction), 'balanced' for interfaces + key attributes.")] = 'ultra') -> str:
```

**Source docstring:**

```text
Compresses database or infrastructure schema definitions on-the-fly.
```

### `create_mcp_server._legacy_generate_smart_micro_patch`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2697-2703](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2697-L2703)

**Signature:**

```python
def _legacy_generate_smart_micro_patch(diff_content: Annotated[str, Field(description='Raw unified diff text (e.g. git diff output) to compress.')], max_context_lines: Annotated[int, Field(default=1, description='Maximum unchanged context lines to keep around hunk modifications (default: 1).')] = 1) -> str:
```

**Source docstring:**

```text
Compresses unified git diff into a compact semantic micro-patch.
```

### `create_mcp_server._legacy_generate_zero_waste_prompt_context`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2733-2751](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2733-L2751)

**Signature:**

```python
def _legacy_generate_zero_waste_prompt_context(target_dir: Annotated[str, Field(default='.', description="Target repository root directory (default: '.').")] = '.', entrypoints: Annotated[Optional[List[str]], Field(default=None, description="List of entrypoint filenames (e.g. ['main.py', 'app.py']). If omitted or null, entrypoints are auto-detected.")] = None) -> str:
```

**Source docstring:**

```text
Constructs zero-waste LLM prompt context by pruning dead code via AST reachability.
```

### `create_mcp_server._legacy_compress_stream_tokens`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2782-2799](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2782-L2799)

**Signature:**

```python
def _legacy_compress_stream_tokens(content: Annotated[str, Field(description='Streaming text, log chunk, or partial code buffer to compress.')], filename_hint: Annotated[str, Field(default='', description="Optional filename or extension hint (e.g. 'app.py', 'schema.sql', 'patch.diff') to optimize AST reduction (default: '').")] = '', tier: Annotated[str, Field(default='T-3', description="Compression tier ('T-3' for AST signatures, 'T-2' for light structure, 'T-4' for agent rules) (default: 'T-3').")] = 'T-3') -> str:
```

**Source docstring:**

```text
Compresses streaming code tokens on-the-fly.
```

### `create_mcp_server._legacy_install_git_security_guard`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2828-2843](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2828-L2843)

**Signature:**

```python
def _legacy_install_git_security_guard(repo_dir: Annotated[str, Field(default='.', description="Target git repository root directory where the pre-commit hook will be installed (default: '.').")] = '.') -> str:
```

**Source docstring:**

```text
Installs the pre-commit zero-leak and token optimization guard.
```

### `create_mcp_server._legacy_suggest_reusable_helpers`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:2876-2892](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L2876-L2892)

**Signature:**

```python
def _legacy_suggest_reusable_helpers(query: Annotated[str, Field(default='', description="Natural language task description, functionality needed, or function name (default: '').")] = '', code_snippet: Annotated[str, Field(default='', description='Optional code snippet being written to check for duplicate helper reimplementation.')] = '', project_root: Annotated[str, Field(default='.', description='Target repository root directory (default: current directory).')] = '.', top_k: Annotated[int, Field(default=5, description='Maximum number of reusable helpers to recommend (default: 5).')] = 5, include_body: Annotated[bool, Field(default=True, description='Whether to include full implementation bodies of suggested helpers.')] = True) -> str:
```

**Source docstring:**

```text
Discovers existing reusable helpers across codebase AST.
```

### `create_mcp_server.build_project_context`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3024-3054](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3024-L3054)

**Signature:**

```python
def build_project_context(project_root: Annotated[str, Field(default='.', description='Target repository root path to scan (default: current working directory).')] = '.', context_type: Annotated[str, Field(default='tree', description="Context generation mode: 'tree' for hierarchical multi-tier AST tree, 'repo_map' for compact symbol index, 'skeleton' for focus-file implementation with 1st-degree caller/callee skeletons, 'zero_waste_prompt' for agent prompt prefix with pruned AST, 'incremental_diff' for git diff context.")] = 'tree', focus_file: Annotated[str, Field(default='', description="Optional path to a focus file when context_type is 'skeleton' or 'incremental_diff'.")] = '', reduction_mode: Annotated[str, Field(default='ultra', description="AST reduction level: 'ultra' for signatures & docstrings (80-95% reduction), 'balanced' for signatures + control headers, 'none' for verbatim source.")] = 'ultra', max_tokens: Annotated[int, Field(default=64000, description='Upper token budget threshold for returned context.')] = 64000, include_file_contents: Annotated[bool, Field(default=True, description='When True, includes AST-reduced file bodies; when False, emits directory hierarchy only.')] = True) -> str:
```

**Source docstring:**

```text
Builds a token-optimized AST context payload for LLM prompts across hierarchy tiers.
```

### `create_mcp_server.prune_code_snippet`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3085-3094](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3085-L3094)

**Signature:**

```python
def prune_code_snippet(code: Annotated[str, Field(description='Raw source code, schema definition (JSON/YAML), or unified diff text to compress.')], file_name_or_lang: Annotated[str, Field(default='snippet.py', description="File name or language extension (e.g. 'service.ts', '.go', '.rs', 'schema.json') to select appropriate AST parser.")] = 'snippet.py', reduction_mode: Annotated[str, Field(default='ultra', description="AST reduction level: 'ultra' for signatures only, 'balanced' for signatures + control structures, 'micro_patch' for surgical unified diff pruning.")] = 'ultra') -> str:
```

**Source docstring:**

```text
Prunes implementation bodies from in-memory code snippets or diff streams.
```

### `create_mcp_server.manage_architecture_rules`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3128-3195](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3128-L3195)

**Signature:**

```python
def manage_architecture_rules(action: Annotated[str, Field(default='query', description="Rule lifecycle action: 'query' to inspect active rules, 'update' to add or modify rules, 'delete' to remove a rule, 'reset' to restore defaults.")] = 'query', project_root: Annotated[str, Field(default='.', description='Target repository root where tzero.rules.json is located (default: current directory).')] = '.', rule_name: Annotated[str, Field(default='', description="Name or identifier of the rule to update or delete when action is 'update' or 'delete'.")] = '', rule_definition: Annotated[str, Field(default='', description="JSON string or markdown specification of the rule to set when action is 'update'.")] = '') -> str:
```

**Source docstring:**

```text
Manages the complete lifecycle of architectural layer boundary rules.
```

### `create_mcp_server.enforce_architecture_rules`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3227-3235](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3227-L3235)

**Signature:**

```python
def enforce_architecture_rules(project_root: Annotated[str, Field(default='.', description='Root directory of the repository to validate (default: current directory).')] = '.', strict_mode: Annotated[bool, Field(default=True, description='When True, fails on any boundary infraction; when False, warns without raising errors.')] = True) -> str:
```

**Source docstring:**

```text
Enforces architectural boundary rules and layer isolation constraints across workspace AST.
```

### `create_mcp_server.generate_architecture_blueprint`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3266-3272](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3266-L3272)

**Signature:**

```python
def generate_architecture_blueprint(project_root: Annotated[str, Field(default='.', description='Root directory of the repository to analyze (default: current directory).')] = '.', use_ai: Annotated[bool, Field(default=False, description='When True, uses configured AI provider to synthesize deep narrative; when False (default), runs 100% offline AST analysis.')] = False, model: Annotated[str, Field(default='', description='Optional model identifier override when use_ai is True.')] = '') -> str:
```

**Source docstring:**

```text
Generates a complete ARCHITECTURE.md document with live Mermaid component diagrams.
```

### `create_mcp_server.analyze_code_dependencies`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3306-3322](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3306-L3322)

**Signature:**

```python
def analyze_code_dependencies(analysis_type: Annotated[str, Field(default='dependencies', description="Type of structural analysis: 'dependencies' for module import/export graph, 'call_chain' for deep caller/callee execution trace, 'pagerank' for architectural backbone centrality, 'dead_code' for unreferenced symbols.")] = 'dependencies', project_root: Annotated[str, Field(default='.', description='Root directory of the repository to scan (default: current directory).')] = '.', target_symbol: Annotated[str, Field(default='', description="Target class or function name when analysis_type is 'call_chain'.")] = '', file_path: Annotated[str, Field(default='', description='Optional path to a specific file to analyze.')] = '') -> str:
```

**Source docstring:**

```text
Analyzes structural dependencies, call chains, and module centrality across codebase.
```

### `create_mcp_server.analyze_change_impact`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3353-3362](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3353-L3362)

**Signature:**

```python
def analyze_change_impact(target_symbol: Annotated[str, Field(description='Name of the function, class, or method being modified or refactored.')], project_root: Annotated[str, Field(default='.', description='Root directory of the repository (default: current directory).')] = '.', file_path: Annotated[str, Field(default='', description='Optional file path where the target symbol is defined.')] = '') -> str:
```

**Source docstring:**

```text
Calculates blast radius score and downstream dependents before modifying a target symbol.
```

### `create_mcp_server.search_codebase`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3395-3401](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3395-L3401)

**Signature:**

```python
def search_codebase(query: Annotated[str, Field(description='Search term or natural language description of the code to locate.')], project_root: Annotated[str, Field(default='.', description='Root directory of the repository to search (default: current directory).')] = '.', top_k: Annotated[int, Field(default=5, description='Maximum number of ranked results to return (default: 5).')] = 5) -> str:
```

**Source docstring:**

```text
Performs private local hybrid BM25 and semantic search across repository code.
```

### `create_mcp_server.audit_code_quality`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3434-3465](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3434-L3465)

**Signature:**

```python
def audit_code_quality(project_root: Annotated[str, Field(default='.', description='Root directory of the repository to audit (default: current directory).')] = '.', check_type: Annotated[str, Field(default='all', description="Audit scope: 'all' for complete check, 'smells' for code complexity/smells, 'duplicity' for copy-paste blocks, 'hallucinations' for invalid imports/signatures, 'debt' for TODO/FIXME/HACK/XXX/TEMP markers grouped by scope with estimated remediation hours.")] = 'all', file_path: Annotated[str, Field(default='', description='Optional path to a single file to audit.')] = '') -> str:
```

**Source docstring:**

```text
Audits AST code smells, cyclomatic complexity, copy-paste duplicity, hallucinations, and debt markers.
```

### `create_mcp_server.verify_security_guard`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3498-3508](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3498-L3508)

**Signature:**

```python
def verify_security_guard(action: Annotated[str, Field(default='scan', description="Security action: 'scan' to inspect files or content for secret leaks, 'install_pre_commit' to install the automated git zero-leak hook.")] = 'scan', project_root: Annotated[str, Field(default='.', description='Target repository root to scan or install hook into (default: current directory).')] = '.', content: Annotated[str, Field(default='', description='Optional raw text string to scan for secrets in memory without scanning disk files.')] = '') -> str:
```

**Source docstring:**

```text
Scans for credential and secret leaks or installs automated git pre-commit zero-leak guard.
```

### `create_mcp_server.estimate_token_cost`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3540-3549](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3540-L3549)

**Signature:**

```python
def estimate_token_cost(text: Annotated[str, Field(default='', description='Raw text string to count tokens and calculate cost for.')] = '', project_root: Annotated[str, Field(default='.', description='Root directory of the repository to calculate workspace ROI savings for.')] = '.', tokens: Annotated[int, Field(default=0, description='Optional raw token count to calculate cost directly.')] = 0, export_agent_rules: Annotated[str, Field(default='', description="Optional format to export agent rules: 'cursorrules', 'clinerules', 'markdown', or empty for cost estimation only.")] = '') -> str:
```

**Source docstring:**

```text
Calculates token counts, commercial provider pricing estimates, and developer ROI savings.
```

### `create_mcp_server.query_memory_store`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3582-3594](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3582-L3594)

**Signature:**

```python
def query_memory_store(query: Annotated[str, Field(description='Entity name, concept, or search query to look up in the memory store.')], query_mode: Annotated[str, Field(default='semantic', description="Query strategy: 'semantic' for triple & relation lookup, 'causal_chain' for temporal cause-and-effect traces, 'minhash' for sub-microsecond entity similarity clusters.")] = 'semantic', project_root: Annotated[str, Field(default='.', description='Workspace root where memory store is located (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Queries semantic triples, causal reasoning graphs, and similarity clusters from memory.
```

### `create_mcp_server.manage_memory_store`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3628-3691](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3628-L3691)

**Signature:**

```python
def manage_memory_store(operation: Annotated[str, Field(default='list', description="Memory lifecycle operation: 'list' to show active memory stores, 'compress' to encode text into semantic triples, 'consolidate' to merge memory, 'export' to dump graph, 'reset' to clear all memory, 'delete' to remove a specific store.")] = 'list', content: Annotated[str, Field(default='', description="Text document or knowledge content to compress or store when operation is 'compress'.")] = '', store_name: Annotated[str, Field(default='default', description='Identifier of the target memory store to manage.')] = 'default', project_root: Annotated[str, Field(default='.', description='Workspace root where memory stores are managed (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Manages the lifecycle of persistent semantic memory stores and knowledge graphs.
```

### `create_mcp_server.orchestrate_agent_swarm`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3725-3752](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3725-L3752)

**Signature:**

```python
def orchestrate_agent_swarm(goal: Annotated[str, Field(description='High-level goal description, swarm proposal, or failing test traceback to heal.')], orchestration_mode: Annotated[str, Field(default='goal_execute', description="Orchestration mode: 'goal_execute' for autonomous goal planning and execution, 'swarm_consensus' for Byzantine fault-tolerant voting, 'self_healing' for AST error diagnosis and automated patching, 'dynamic_subagents' for dynamic task decomposition and on-the-fly subagent synthesis.")] = 'goal_execute', agents: Annotated[str, Field(default='', description="Comma-separated list of agent roles participating in swarm execution (e.g. 'architect,coder,tester').")] = '', project_root: Annotated[str, Field(default='.', description='Workspace root for swarm execution (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Coordinates autonomous multi-agent swarms, goal execution, PBFT consensus, and self-healing.
```

### `create_mcp_server.superdesign_generate`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3785-3801](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3785-L3801)

**Signature:**

```python
def superdesign_generate(prompt: Annotated[str, Field(description="Description of what design to create (e.g. 'modern developer platform dashboard with analytics').")], design_type: Annotated[str, Field(default='ui', description="Type of design: 'ui' (full responsive web app), 'wireframe' (monochrome wireframe), 'component' (modular component), 'logo' (SVG logo), or 'icon' (SVG icon).")] = 'ui', variations: Annotated[int, Field(default=3, description='Number of variations to generate (1 to 5, default 3).')] = 3, framework: Annotated[str, Field(default='html', description="Component framework: 'html', 'react', or 'vue'.")] = 'html', workspace_path: Annotated[str, Field(default='.', description='Workspace directory root for output files (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Returns structured specifications for the AI coding agent to generate designs.
```

### `create_mcp_server.superdesign_iterate`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3830-3844](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3830-L3844)

**Signature:**

```python
def superdesign_iterate(design_file: Annotated[str, Field(description='Path to the existing HTML, SVG, or component design file to iterate on.')], feedback: Annotated[str, Field(description="Improvement instructions or feedback to apply (e.g. 'Refine card contrast and add responsive navbar').")], variations: Annotated[int, Field(default=1, description='Number of new iterative variations to generate (1 to 5).')] = 1, workspace_path: Annotated[str, Field(default='.', description='Workspace root (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Returns iteration instructions for the AI coding agent to refine existing designs.
```

### `create_mcp_server.superdesign_extract_system`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3872-3884](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3872-L3884)

**Signature:**

```python
def superdesign_extract_system(input_path_or_description: Annotated[str, Field(description='Description of visual styling, theme requirements, or image path to extract tokens from.')], system_name: Annotated[str, Field(default='tzero_design_system', description='Identifier for the design system (saved to superdesign/design_system/<name>.json).')] = 'tzero_design_system', workspace_path: Annotated[str, Field(default='.', description='Workspace root (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Extracts and saves structured design systems from screenshots or descriptions.
```

### `create_mcp_server.superdesign_list`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3910-3916](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3910-L3916)

**Signature:**

```python
def superdesign_list(workspace_path: Annotated[str, Field(default='.', description='Workspace directory root (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Lists all Superdesign iterations and design systems in the workspace.
```

### `create_mcp_server.superdesign_gallery`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3942-3948](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3942-L3948)

**Signature:**

```python
def superdesign_gallery(workspace_path: Annotated[str, Field(default='.', description='Workspace directory root (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Generates an interactive HTML gallery to preview all created designs.
```

### `create_mcp_server.sync_workspace_rules`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:3974-3989](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L3974-L3989)

**Signature:**

```python
def sync_workspace_rules(workspace_dir: Annotated[str, Field(default='.', description='Target repository root directory (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Synchronizes active codebase AST topologies and rules across Cursor, Claude, Windsurf, and Git hooks.
```

### `create_mcp_server.calculate_token_cost_roi`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4015-4036](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4015-L4036)

**Signature:**

```python
def calculate_token_cost_roi(workspace_dir: Annotated[str, Field(default='.', description='Target repository root directory (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Calculates token reduction and quantitative financial ROI across LLM providers.
```

### `create_mcp_server.analyze_instruction_drift`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4062-4085](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4062-L4085)

**Signature:**

```python
def analyze_instruction_drift(workspace_dir: Annotated[str, Field(default='.', description='Target repository root directory (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Measures instruction drift and architectural rule decay across the codebase.
```

### `create_mcp_server.build_ast_snapshot`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4117-4133](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4117-L4133)

**Signature:**

```python
def build_ast_snapshot(workspace_dir: Annotated[str, Field(default='.', description='Target repository root directory (default: current directory).')] = '.', force_refresh: Annotated[bool, Field(default=False, description='Whether to force rebuild the cache even if valid (default: False).')] = False) -> str:
```

**Source docstring:**

```text
Pre-computes and caches high-speed AST symbols and token metrics into persistent index.
```

### `create_mcp_server.heal_hallucinated_code`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4161-4193](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4161-L4193)

**Signature:**

```python
def heal_hallucinated_code(code: Annotated[str, Field(description='Candidate Python code to inspect and repair.')], workspace_dir: Annotated[str, Field(default='.', description='Target repository root directory (default: current directory).')] = '.') -> str:
```

**Source docstring:**

```text
Statically inspects candidate code against workspace AST and repairs hallucinated symbols.
```

### `create_mcp_server.prove_zero_hallucination`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4220-4249](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4220-L4249)

**Signature:**

```python
def prove_zero_hallucination(workspace_dir: Annotated[str, Field(default='.', description='Target repository root directory (default: current directory).')] = '.', export_docs: Annotated[bool, Field(default=True, description='Whether to write ZERO_HALLUCINATION_PROOF.md to docs/.')] = True) -> str:
```

**Source docstring:**

```text
Executes the 60-scenario empirical zero-hallucination benchmark and returns proof report.
```

### `create_mcp_server.transpile_model_bridge`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4277-4294](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4277-L4294)

**Signature:**

```python
def transpile_model_bridge(file_path: Annotated[str, Field(description='Path to Python file containing data models.')], target_lang: Annotated[str, Field(default='ts', description="Target language: 'ts', 'rust', 'go', or 'all' (default: 'ts').")] = 'ts') -> str:
```

**Source docstring:**

```text
Transpiles Python @dataclass and Pydantic models into TypeScript, Rust, or Go schemas.
```

### `create_mcp_server.diagnose_and_heal_system`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4328-4362](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4328-L4362)

**Signature:**

```python
def diagnose_and_heal_system(workspace_dir: Annotated[str, Field(default='.', description='Target repository root directory (default: current directory).')] = '.', auto_repair: Annotated[bool, Field(default=True, description='Whether to apply self-healing patches to disk (default: True).')] = True, dry_run: Annotated[bool, Field(default=False, description='Whether to preview repairs without writing to disk (default: False).')] = False) -> str:
```

**Source docstring:**

```text
Diagnoses and automatically repairs environment misconfigurations, syntax errors, and orphaned caches.
```

### `create_mcp_server.generate_architectural_passport`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4390-4405](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4390-L4405)

**Signature:**

```python
def generate_architectural_passport(file_path: Annotated[str, Field(description='Absolute or relative path to the Python source file to inspect.')]) -> str:
```

**Source docstring:**

```text
Generates an ultra-dense AST architectural passport for prompt-ready LLM context grounding.
```

### `create_mcp_server.execute_codebase_workflow`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4439-4814](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4439-L4814)

**Signature:**

```python
async def execute_codebase_workflow(action: Annotated[str, Field(default='auto', description="Workflow operation: 'auto' (comprehensive all-in-one pipeline), 'context', 'audit', 'security', 'blueprint', 'dependencies', 'impact', 'search', 'prune', 'heal', 'memory', 'swarm', 'design'.")] = 'auto', target: Annotated[str, Field(default='.', description="Target repository path, file path, diff string, or code snippet (default: '.').")] = '.', query: Annotated[str, Field(default='', description='Search query, focus symbol name, or task goal prompt.')] = '', options: Annotated[Union[str, Dict[str, Any]], Field(default='', description='Optional JSON string or dictionary of additional configuration parameters.')] = '', ctx: Optional[Context] = None) -> str:
```

**Source docstring:**

```text
Autonomous all-in-one T-Zero master tool executing any codebase workflow in a single command.
```

### `create_mcp_server.run_local_ci`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4816-4834](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4816-L4834)

**Signature:**

```python
def run_local_ci(quick: bool = False, auto_fix: bool = False, install_hook: bool = False, uninstall_hook: bool = False, project_root: str = '.') -> str:
```

**Source docstring:**

```text
Executes T-Zero Local CI suite locally on the developer machine.
```

### `create_mcp_server.armor_against_ai_reverse_engineering`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4836-4858](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4836-L4858)

**Signature:**

```python
def armor_against_ai_reverse_engineering(target: str = '.', output_path: str = '') -> str:
```

**Source docstring:**

```text
Applies military-grade Anti-REA code and binary protection against AI reverse-engineering agents.
```

### `create_mcp_server.audit_ai_decompilation_resistance`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4860-4883](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4860-L4883)

**Signature:**

```python
def audit_ai_decompilation_resistance(target: str = '.') -> str:
```

**Source docstring:**

```text
Audits target code or binary for resistance against AI reverse engineering (0-100 score).
```

### `create_mcp_server.search_tools`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4943-4995](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4943-L4995)

**Signature:**

```python
async def search_tools(query: Annotated[str, Field(default='', description="Keyword query (e.g., 'secret audit', 'pagerank', 'diff', 'merge').")] = '', category: Annotated[str, Field(default='all', description="Optional category filter: 'all', 'context', 'security', 'ast', 'memory', 'swarm', 'design'.")] = 'all', limit: Annotated[int, Field(default=10, description='Maximum number of matching tools to return (1-30).')] = 10) -> SearchToolsResult:
```

**Source docstring:**

```text
Progressive tool discovery catalog across all T-Zero MCP tools.
```

### `create_mcp_server.search_tools._classify`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:4960-4972](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L4960-L4972)

**Signature:**

```python
def _classify(t_name: str, summary: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.compatible_call_tool`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5004-5033](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5004-L5033)

**Signature:**

```python
async def compatible_call_tool(name: str, arguments: dict, context = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.resource_architecture`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5045-5046](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5045-L5046)

**Signature:**

```python
def resource_architecture() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.resource_boundaries`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5054-5055](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5054-L5055)

**Signature:**

```python
def resource_boundaries() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.resource_token_roi`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5063-5064](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5063-L5064)

**Signature:**

```python
def resource_token_roi() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.resource_polyglot_catalog`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5072-5080](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5072-L5080)

**Signature:**

```python
def resource_polyglot_catalog() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.resource_security_guard`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5088-5089](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5088-L5089)

**Signature:**

```python
def resource_security_guard() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.tzero_grounding`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5098-5107](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5098-L5107)

**Signature:**

```python
def tzero_grounding(project_root: str = '.') -> str:
```

**Source docstring:**

```text
Returns grounding instructions for Cursor/Claude/Antigravity coding sessions.
```

### `create_mcp_server.tzero_refactor`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5116-5124](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5116-L5124)

**Signature:**

```python
def tzero_refactor(symbol: str = '', project_root: str = '.') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.tzero_code_review`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5133-5141](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5133-L5141)

**Signature:**

```python
def tzero_code_review(git_ref: str = 'HEAD~1', project_root: str = '.') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.tzero_architecture_audit`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5150-5158](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5150-L5158)

**Signature:**

```python
def tzero_architecture_audit(project_root: str = '.') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.tzero_security_audit`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5167-5175](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5167-L5175)

**Signature:**

```python
def tzero_security_audit(project_root: str = '.') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.tzero_token_optimizer`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5184-5192](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5184-L5192)

**Signature:**

```python
def tzero_token_optimizer(project_root: str = '.') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.resource_jarvis_plan`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5203-5207](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5203-L5207)

**Signature:**

```python
def resource_jarvis_plan() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.resource_jarvis_capabilities`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5215-5218](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5215-L5218)

**Signature:**

```python
def resource_jarvis_capabilities() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.resource_workspace_packed_context`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5226-5232](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5226-L5232)

**Signature:**

```python
def resource_workspace_packed_context() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.resource_workspace_changelog`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5240-5245](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5240-L5245)

**Signature:**

```python
def resource_workspace_changelog() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.resource_file_skeleton`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5253-5293](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5253-L5293)

**Signature:**

```python
def resource_file_skeleton(path: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.prompt_jarvis_workspace_copilot`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5302-5314](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5302-L5314)

**Signature:**

```python
def prompt_jarvis_workspace_copilot(goal: str = '', project_root: str = '.') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.prompt_tzero_pack_budget`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5320-5330](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5320-L5330)

**Signature:**

```python
def prompt_tzero_pack_budget(budget_tokens: str = '32000', focus_targets: str = '') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_mcp_server.prompt_tzero_commit_synthesizer`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_mcp.py:5336-5349](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5336-L5349)

**Signature:**

```python
def prompt_tzero_commit_synthesizer(target_scope: str = '') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `print_welcome_guide`

**Kind:** Function<br>
**Source:** [tzero/tzero_mcp.py:5354-5404](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5354-L5404)

**Signature:**

```python
def print_welcome_guide():
```

**Source docstring:**

```text
Print a friendly interactive explanation when run directly by a user in terminal.
```

### `create_http_app`

**Kind:** Function<br>
**Source:** [tzero/tzero_mcp.py:5407-5416](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5407-L5416)

**Signature:**

```python
def create_http_app(mode: Optional[str] = None, host: str = '127.0.0.1') -> Any:
```

**Source docstring:**

```text
Builds the MCP 2026 Streamable HTTP Starlette ASGI app (zero paid cloud deps).
```

### `_run_http_fallback`

**Kind:** Function<br>
**Source:** [tzero/tzero_mcp.py:5419-5455](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5419-L5455)

**Signature:**

```python
def _run_http_fallback(server: Any, host: str, port: int) -> None:
```

**Source docstring:**

```text
Runs streamable-http transport when uvicorn is unavailable, honoring host/port.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_mcp.py:5458-5565](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mcp.py#L5458-L5565)

**Signature:**

```python
def main():
```

**Source docstring:**

```text
Main execution entrypoint for the T-Zero MCP stdio / Streamable HTTP server.
```

## `tzero/tzero_packer.py`

**Source:** [tzero/tzero_packer.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L1)<br>
**Source size:** 577 lines | 4 classes | 14 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Dynamic Context Window & Token Budget Packer.
Developer: [redacted] (Siber Akademi)
License: MIT

Solves the context window packing problem for LLMs: packs an entire repository or
focused subsystem into an EXACT token budget (e.g. 8k, 16k, 32k, 64k, 128k) using
multi-tier AST representations (T-1 Raw, T-2 Light, T-3 Ultra, T-4 Signature) and
greedy relevance-weighted knapsack optimization.

```

### `SymbolContext`

**Kind:** Class<br>
**Source:** [tzero/tzero_packer.py:36-44](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L36-L44)

**Declaration:**

```python
class SymbolContext:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolContext.reduction_pct`

**Kind:** Method<br>
**Source:** [tzero/tzero_packer.py:43-44](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L43-L44)

**Signature:**

```python
def reduction_pct(self) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `pack_python_symbols`

**Kind:** Function<br>
**Source:** [tzero/tzero_packer.py:47-111](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L47-L111)

**Signature:**

```python
def pack_python_symbols(source: str, symbols: List[str], min_reduction: int = 95, encoding: str = 'o200k_base') -> SymbolContext:
```

**Source docstring:**

```text
Extract complete Python definitions and enforce an exact BPE reduction floor.
```

### `pack_python_symbols.collect`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_packer.py:65-76](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L65-L76)

**Signature:**

```python
def collect(node: ast.AST, scope: str = '') -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_common_prefix_length`

**Kind:** Function<br>
**Source:** [tzero/tzero_packer.py:118-126](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L118-L126)

**Signature:**

```python
def _common_prefix_length(left: bytes, right: bytes) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `encode_context_delta`

**Kind:** Function<br>
**Source:** [tzero/tzero_packer.py:129-141](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L129-L141)

**Signature:**

```python
def encode_context_delta(base: bytes, current: bytes) -> bytes:
```

**Source docstring:**

```text
Store the changed middle of a context relative to a known base.
```

### `restore_context_delta`

**Kind:** Function<br>
**Source:** [tzero/tzero_packer.py:144-158](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L144-L158)

**Signature:**

```python
def restore_context_delta(base: bytes, delta: bytes) -> bytes:
```

**Source docstring:**

```text
Restore exact context bytes and reject incompatible or corrupt deltas.
```

### `ModuleBudgetEntry`

**Kind:** Class<br>
**Source:** [tzero/tzero_packer.py:162-173](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L162-L173)

**Declaration:**

```python
class ModuleBudgetEntry:
```

**Source docstring:**

```text
Represents a module with multi-tier representations and token counts.
```

### `PackResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_packer.py:177-187](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L177-L187)

**Declaration:**

```python
class PackResult:
```

**Source docstring:**

```text
Result of context budget packing.
```

### `TokenBudgetPacker`

**Kind:** Class<br>
**Source:** [tzero/tzero_packer.py:190-556](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L190-L556)

**Declaration:**

```python
class TokenBudgetPacker:
```

**Source docstring:**

```text
Dynamically packs codebase AST tiers to fit an exact LLM token budget.
```

### `TokenBudgetPacker.estimate_tokens`

**Kind:** Method<br>
**Source:** [tzero/tzero_packer.py:196-199](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L196-L199)

**Signature:**

```python
def estimate_tokens(cls, text: str, model_name: str = 'gpt-4o') -> int:
```

**Source docstring:**

```text
Exact cached BPE token counter for source code with deterministic char-ratio fallback.
```

### `TokenBudgetPacker.extract_t4_signatures`

**Kind:** Method<br>
**Source:** [tzero/tzero_packer.py:202-214](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L202-L214)

**Signature:**

```python
def extract_t4_signatures(cls, code: str, lang: Optional[str]) -> str:
```

**Source docstring:**

```text
Extracts minimal one-line signature repomap (T-4).
```

### `TokenBudgetPacker._compute_centrality_scores`

**Kind:** Method<br>
**Source:** [tzero/tzero_packer.py:217-251](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L217-L251)

**Signature:**

```python
def _compute_centrality_scores(raw_files: List[Tuple[str, str, Optional[str], str]]) -> Dict[str, float]:
```

**Source docstring:**

```text
Computes inbound import centrality across all workspace source files.
```

### `TokenBudgetPacker.scan_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_packer.py:254-322](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L254-L322)

**Signature:**

```python
def scan_workspace(cls, workspace_dir: str, max_files: Optional[int] = None) -> List[ModuleBudgetEntry]:
```

**Source docstring:**

```text
Scans workspace and prepares multi-tier representations prioritized by centrality.
```

### `TokenBudgetPacker.score_relevance`

**Kind:** Method<br>
**Source:** [tzero/tzero_packer.py:325-353](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L325-L353)

**Signature:**

```python
def score_relevance(cls, entries: List[ModuleBudgetEntry], focus: str = '') -> None:
```

**Source docstring:**

```text
Assigns relevance scores to each file based on focus query and module centrality.
```

### `TokenBudgetPacker.pack`

**Kind:** Method<br>
**Source:** [tzero/tzero_packer.py:356-483](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L356-L483)

**Signature:**

```python
def pack(cls, workspace_dir: str = '.', budget_tokens: int = 16000, focus: str = '', max_files: Optional[int] = None, cache_aligned: bool = False) -> PackResult:
```

**Source docstring:**

```text
Packs workspace files to fill budget_tokens with optimal AST tiers.
```

### `TokenBudgetPacker.render_bundle_markdown`

**Kind:** Method<br>
**Source:** [tzero/tzero_packer.py:486-556](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L486-L556)

**Signature:**

```python
def render_bundle_markdown(cls, packed_entries: List[ModuleBudgetEntry], budget: int, allocated_tokens: int, raw_total: int, focus: str, tier_counts: Dict[str, int], prefix_entries: Optional[List[ModuleBudgetEntry]] = None, cache_aligned: bool = False) -> str:
```

**Source docstring:**

```text
Formats the unified AI context pack with manifest table and delimited code sections.
```

### `pack_workspace`

**Kind:** Function<br>
**Source:** [tzero/tzero_packer.py:559-577](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_packer.py#L559-L577)

**Signature:**

```python
def pack_workspace(workspace_dir: str = '.', budget_tokens: int = 16000, focus: str = '', out_file: Optional[str] = None, cache_aligned: bool = False) -> PackResult:
```

**Source docstring:**

```text
Convenience helper to pack workspace context into a budget and optionally write to disk.
```

## `tzero/tzero_pipe.py`

**Source:** [tzero/tzero_pipe.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pipe.py#L1)<br>
**Source size:** 95 lines | 1 classes | 3 functions

**Module docstring:**

```text
T-Zero CLI Stdin/Stdout Pipeline & Token Streaming Compressor.

Enables UNIX pipeline integration (e.g. `cat file.py | tzero --pipe` or `git diff | tzero --pipe`)
for instant terminal token compression and optional clipboard copy.

Developer: [redacted] (Siber Akademi)
Part of T-Zero Context Architect v7.0.0 Master Edition.

```

### `PipeCompressor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pipe.py:19-95](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pipe.py#L19-L95)

**Declaration:**

```python
class PipeCompressor:
```

**Source docstring:**

```text
Zero-latency streaming pipe compressor for UNIX pipelines and developer CLI tooling.
```

### `PipeCompressor.compress_stream`

**Kind:** Method<br>
**Source:** [tzero/tzero_pipe.py:23-54](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pipe.py#L23-L54)

**Signature:**

```python
def compress_stream(cls, content: str, filename_hint: str = '', tier: str = 'T-3') -> str:
```

**Source docstring:**

```text
Compresses streaming code, diff, or schema content using best AST strategy.
```

### `PipeCompressor.run_cli_pipe`

**Kind:** Method<br>
**Source:** [tzero/tzero_pipe.py:57-76](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pipe.py#L57-L76)

**Signature:**

```python
def run_cli_pipe(cls, filename_hint: str = '', tier: str = 'T-3', copy_to_clipboard: bool = False):
```

**Source docstring:**

```text
Reads stdin, compresses content, and writes to stdout / clipboard.
```

### `PipeCompressor._copy_clipboard`

**Kind:** Method<br>
**Source:** [tzero/tzero_pipe.py:79-95](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pipe.py#L79-L95)

**Signature:**

```python
def _copy_clipboard(text: str):
```

**Source docstring:**

```text
Copies text to system clipboard safely using platform tools.
```

## `tzero/tzero_polyglot.py`

**Source:** [tzero/tzero_polyglot.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L1)<br>
**Source size:** 799 lines | 1 classes | 23 functions

**Module docstring:**

```text
Siber Akademi T-Zero — Universal Polyglot AST Engine.

Provides zero-dependency, deterministic structural parsing and signature extraction
for Python, TypeScript/JavaScript, Rust, Go, C/C++, Java/C#, and Solidity.
Prunes function/method bodies, loops, and implementation details down to signatures,
interfaces, structs, and declarations with up to 95% context token reduction.

Developer: [redacted] (Siber Akademi)
License: MIT

```

### `count_bpe_tokens`

**Kind:** Function<br>
**Source:** [tzero/tzero_polyglot.py:23-44](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L23-L44)

**Signature:**

```python
def count_bpe_tokens(text: str, model_name: str = 'gpt-4o', fallback_divisor: float = 4.0) -> int:
```

**Source docstring:**

```text
Count tokens using cached local tiktoken BPE encodings with deterministic fallback.
```

### `PolyglotTokenReducer`

**Kind:** Class<br>
**Source:** [tzero/tzero_polyglot.py:47-797](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L47-L797)

**Declaration:**

```python
class PolyglotTokenReducer:
```

**Source docstring:**

```text
Universal multi-language structural signature extractor.
```

### `PolyglotTokenReducer.has_tree_sitter`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:71-79](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L71-L79)

**Signature:**

```python
def has_tree_sitter(cls) -> bool:
```

**Source docstring:**

```text
Returns True if optional tree-sitter library or any custom adapter is registered.
```

### `PolyglotTokenReducer.register_tree_sitter_adapter`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:82-92](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L82-L92)

**Signature:**

```python
def register_tree_sitter_adapter(cls, lang: str, adapter: Optional[Callable[[str, str, str], str]]) -> None:
```

**Source docstring:**

```text
Registers or clears an optional tree-sitter reducer adapter for a language.
```

### `PolyglotTokenReducer._lexical_scan_lines`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:95-158](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L95-L158)

**Signature:**

```python
def _lexical_scan_lines(content: str) -> List[Tuple[str, int, int, int, int, bool]]:
```

**Source docstring:**

```text
Scans lines ignoring strings (' " `) and comments (// /* */) for brace/paren counts.
```

### `PolyglotTokenReducer.chunk_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:161-227](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L161-L227)

**Signature:**

```python
def chunk_code(cls, content: str, filename: str = '', max_chunk_tokens: int = 400) -> List[str]:
```

**Source docstring:**

```text
cAST-style semantic boundary chunker splitting only along AST/block boundaries.
```

### `PolyglotTokenReducer.detect_language`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:230-236](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L230-L236)

**Signature:**

```python
def detect_language(cls, filename: str) -> Optional[str]:
```

**Source docstring:**

```text
Detect language from filename extension.
```

### `PolyglotTokenReducer._attach_light_doc_comments`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:239-287](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L239-L287)

**Signature:**

```python
def _attach_light_doc_comments(content: str, reduced: str) -> str:
```

**Source docstring:**

```text
Preserves preceding doc-comments (/**, ///, #!) alongside declarations for T-2 light mode.
```

### `PolyglotTokenReducer.reduce_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:290-328](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L290-L328)

**Signature:**

```python
def reduce_code(cls, content: str, filename: str = '', mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Prunes code content to its structural signatures based on detected language.
```

### `PolyglotTokenReducer.reduce_python`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:331-420](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L331-L420)

**Signature:**

```python
def reduce_python(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Python source via ast.parse (multiline-safe) with line fallback on SyntaxError.
```

### `PolyglotTokenReducer.reduce_python._emit_func`

**Kind:** Function<br>
**Source:** [tzero/tzero_polyglot.py:339-365](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L339-L365)

**Signature:**

```python
def _emit_func(fn_node: ast.AST, indent_prefix: str = '') -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTokenReducer.reduce_javascript`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:423-527](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L423-L527)

**Signature:**

```python
def reduce_javascript(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces JavaScript/TypeScript source with string/comment-aware brace & multiline signature tracking.
```

### `PolyglotTokenReducer.reduce_rust`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:530-554](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L530-L554)

**Signature:**

```python
def reduce_rust(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Rust source code to use statements, traits, structs, enums, impls, and fn signatures.
```

### `PolyglotTokenReducer.reduce_go`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:557-570](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L557-L570)

**Signature:**

```python
def reduce_go(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Go source code to package, imports, types, interfaces, and func signatures.
```

### `PolyglotTokenReducer.reduce_cpp`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:573-616](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L573-L616)

**Signature:**

```python
def reduce_cpp(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces C/C++ source code to headers, classes, structs, templates, and prototypes.
```

### `PolyglotTokenReducer.reduce_java`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:619-635](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L619-L635)

**Signature:**

```python
def reduce_java(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Java/C# source code to packages, imports, classes, interfaces, records, and method signatures.
```

### `PolyglotTokenReducer.reduce_solidity`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:638-655](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L638-L655)

**Signature:**

```python
def reduce_solidity(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Solidity smart contracts to pragma, interfaces, contracts, structs, events, and function headers.
```

### `PolyglotTokenReducer.reduce_ruby`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:658-674](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L658-L674)

**Signature:**

```python
def reduce_ruby(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Ruby source code to module/class declarations, requires, mixins, and method signatures.
```

### `PolyglotTokenReducer.reduce_php`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:677-693](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L677-L693)

**Signature:**

```python
def reduce_php(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces PHP source code to namespace, imports, classes, interfaces, traits, and method signatures.
```

### `PolyglotTokenReducer.reduce_swift`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:696-711](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L696-L711)

**Signature:**

```python
def reduce_swift(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Swift source code to imports, protocols, classes, structs, enums, extensions, and func signatures.
```

### `PolyglotTokenReducer.reduce_kotlin`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:714-729](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L714-L729)

**Signature:**

```python
def reduce_kotlin(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Kotlin source code to package, imports, classes, interfaces, objects, and function headers.
```

### `PolyglotTokenReducer.reduce_dart`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:732-752](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L732-L752)

**Signature:**

```python
def reduce_dart(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Dart source code to imports, exports, classes, mixins, enums, and method signatures.
```

### `PolyglotTokenReducer.reduce_scala`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:755-772](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L755-L772)

**Signature:**

```python
def reduce_scala(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Scala source code to packages, imports, traits, objects, classes, and def headers.
```

### `PolyglotTokenReducer.reduce_elixir`

**Kind:** Method<br>
**Source:** [tzero/tzero_polyglot.py:775-797](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_polyglot.py#L775-L797)

**Signature:**

```python
def reduce_elixir(content: str, mode: str = 'ultra') -> str:
```

**Source docstring:**

```text
Reduces Elixir source code to module headers, structs, specs, and function signatures.
```

## `tzero/tzero_rust_bridge.py`

**Source:** [tzero/tzero_rust_bridge.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1)<br>
**Source size:** 1242 lines | 2 classes | 88 functions

**Module docstring:**

```text
T-Zero Rust Core Bridge (ctypes / subprocess / PyO3 / WASM Agent Kernel Sandbox).

Bridges Python engines to `crates/tzero_core` and `crates/tzero_jarvis_core` compiled shared libraries
(`cdylib` via `ctypes` or `pyo3` native extension module) with an identical
pure-Python fallback when Rust binaries are not present on the host.

100% Free, Local, Offline, Zero-Leak Certified.

```

### `_repo_crate_dirs`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:24-29](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L24-L29)

**Signature:**

```python
def _repo_crate_dirs() -> List[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_repo_crate_dir`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:32-37](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L32-L37)

**Signature:**

```python
def _repo_crate_dir() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_fnv1a_64`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:40-47](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L40-L47)

**Signature:**

```python
def _pure_fnv1a_64(text: str) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_jaccard_shingles`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:50-65](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L50-L65)

**Signature:**

```python
def _pure_jaccard_shingles(a: str, b: str, ngram: int = 3) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_shannon_entropy`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:68-81](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L68-L81)

**Signature:**

```python
def _pure_shannon_entropy(data: str) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_scan_entropy_secrets`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:84-108](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L84-L108)

**Signature:**

```python
def _pure_scan_entropy_secrets(text: str, threshold: float = 4.75, min_length: int = 28) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_redact_entropy_secrets`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:111-130](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L111-L130)

**Signature:**

```python
def _pure_redact_entropy_secrets(text: str, threshold: float = 4.4) -> Tuple[str, int]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_redact_entropy_secrets._replace_entropy`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:119-125](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L119-L125)

**Signature:**

```python
def _replace_entropy(m):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_prune_ast`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:133-148](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L133-L148)

**Signature:**

```python
def _pure_prune_ast(code: str, language: str = 'python') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_prune_ast_stats`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:151-162](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L151-L162)

**Signature:**

```python
def _pure_prune_ast_stats(code: str, language: str = 'python') -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_count_bpe_tokens`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:165-170](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L165-L170)

**Signature:**

```python
def _pure_count_bpe_tokens(text: str, model_name: str = 'gpt-4o') -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_tokenize_code`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:173-177](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L173-L177)

**Signature:**

```python
def _pure_tokenize_code(text: str) -> List[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_bm25_search`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:180-234](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L180-L234)

**Signature:**

```python
def _pure_bm25_search(documents: List[Dict[str, str]], query: str, top_k: int = 10, k1: float = 1.2, b: float = 0.75) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_extract_symbols`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:237-254](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L237-L254)

**Signature:**

```python
def _pure_extract_symbols(path: str, content: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_calculate_cyclomatic_complexity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:257-269](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L257-L269)

**Signature:**

```python
def _pure_calculate_cyclomatic_complexity(code: str, language: str = 'python') -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_calculate_cognitive_complexity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:272-290](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L272-L290)

**Signature:**

```python
def _pure_calculate_cognitive_complexity(code: str) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_analyze_file_complexity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:293-316](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L293-L316)

**Signature:**

```python
def _pure_analyze_file_complexity(path: str, code: str, language: str = 'python') -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_compute_pagerank`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:319-375](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L319-L375)

**Signature:**

```python
def _pure_compute_pagerank(edges: List[Dict[str, Any]], damping: float = 0.85, max_iter: int = 100, tolerance: float = 1e-06) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_analyze_reachability`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:378-424](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L378-L424)

**Signature:**

```python
def _pure_analyze_reachability(symbols: List[Dict[str, Any]], invocations: List[Tuple[str, str]], entrypoints: List[str]) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_compare_api_contracts`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:427-459](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L427-L459)

**Signature:**

```python
def _pure_compare_api_contracts(old_code: str, new_code: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_find_code_duplicity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:462-500](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L462-L500)

**Signature:**

```python
def _pure_find_code_duplicity(files: List[Tuple[str, str]], min_lines: int = 6) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_damerau_levenshtein`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:503-524](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L503-L524)

**Signature:**

```python
def _pure_damerau_levenshtein(s1: str, s2: str) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_fuzzy_similarity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:527-532](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L527-L532)

**Signature:**

```python
def _pure_fuzzy_similarity(s1: str, s2: str) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_fuzzy_symbol_search`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:535-551](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L535-L551)

**Signature:**

```python
def _pure_fuzzy_symbol_search(query: str, candidates: List[str], min_similarity: float = 0.6, top_k: int = 5) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_build_context_tree`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:554-595](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L554-L595)

**Signature:**

```python
def _pure_build_context_tree(root_dir: str, tier: int = 3) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_enforce_boundaries`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:598-658](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L598-L658)

**Signature:**

```python
def _pure_enforce_boundaries(edges: List[Tuple[str, str]], banned: Optional[List[str]] = None) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_enforce_boundaries.dfs`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_rust_bridge.py:632-644](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L632-L644)

**Signature:**

```python
def dfs(node):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_verify_hallucinations`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:661-706](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L661-L706)

**Signature:**

```python
def _pure_verify_hallucinations(code: str, valid_symbols: List[str]) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_pure_estimate_costs`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:709-750](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L709-L750)

**Signature:**

```python
def _pure_estimate_costs(raw_tokens: int, pruned_tokens: int, output_tokens: int = 2000, model: str = 'gpt-4o') -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge`

**Kind:** Class<br>
**Source:** [tzero/tzero_rust_bridge.py:753-1052](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L753-L1052)

**Declaration:**

```python
class RustCoreBridge:
```

**Source docstring:**

```text
Adaptive FFI/subprocess/PyO3 bridge to crates/tzero_core with pure-Python fallback.
```

### `RustCoreBridge.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:756-768](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L756-L768)

**Signature:**

```python
def __init__(self, prefer_native: bool = True) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge._try_load_cdylib`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:771-802](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L771-L802)

**Signature:**

```python
def _try_load_cdylib(cls) -> Optional[Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge._try_load_pyo3`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:805-845](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L805-L845)

**Signature:**

```python
def _try_load_pyo3(cls) -> Optional[Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge._find_native_binary`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:848-855](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L848-L855)

**Signature:**

```python
def _find_native_binary(cls) -> Optional[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.backend`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:857-864](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L857-L864)

**Signature:**

```python
def backend(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.is_native_available`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:866-867](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L866-L867)

**Signature:**

```python
def is_native_available(self) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.fnv1a_hash`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:869-875](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L869-L875)

**Signature:**

```python
def fnv1a_hash(self, text: str) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.shingle_similarity`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:877-886](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L877-L886)

**Signature:**

```python
def shingle_similarity(self, a: str, b: str, ngram: int = 3) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.calculate_entropy`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:888-894](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L888-L894)

**Signature:**

```python
def calculate_entropy(self, text: str) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.scan_entropy_secrets`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:896-904](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L896-L904)

**Signature:**

```python
def scan_entropy_secrets(self, text: str, threshold: float = 4.75, min_length: int = 28) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.redact_entropy_secrets`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:906-910](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L906-L910)

**Signature:**

```python
def redact_entropy_secrets(self, text: str, threshold: float = 4.4) -> Tuple[str, int]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.prune_ast`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:912-915](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L912-L915)

**Signature:**

```python
def prune_ast(self, code: str, language: str = 'python') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.prune_ast_stats`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:917-922](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L917-L922)

**Signature:**

```python
def prune_ast_stats(self, code: str, language: str = 'python') -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.count_bpe_tokens`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:924-927](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L924-L927)

**Signature:**

```python
def count_bpe_tokens(self, text: str, model_name: str = 'gpt-4o') -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.bm25_search`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:929-937](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L929-L937)

**Signature:**

```python
def bm25_search(self, documents: List[Dict[str, str]], query: str, top_k: int = 10) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.extract_symbols`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:939-944](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L939-L944)

**Signature:**

```python
def extract_symbols(self, path: str, content: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.calculate_cyclomatic_complexity`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:946-949](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L946-L949)

**Signature:**

```python
def calculate_cyclomatic_complexity(self, code: str, language: str = 'python') -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.calculate_cognitive_complexity`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:951-954](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L951-L954)

**Signature:**

```python
def calculate_cognitive_complexity(self, code: str) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.analyze_file_complexity`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:956-961](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L956-L961)

**Signature:**

```python
def analyze_file_complexity(self, path: str, code: str, language: str = 'python') -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.compute_pagerank`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:963-971](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L963-L971)

**Signature:**

```python
def compute_pagerank(self, edges: List[Dict[str, Any]], damping: float = 0.85, max_iter: int = 100) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.analyze_reachability`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:973-983](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L973-L983)

**Signature:**

```python
def analyze_reachability(self, symbols: List[Dict[str, Any]], invocations: List[Tuple[str, str]], entrypoints: List[str]) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.compare_api_contracts`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:985-990](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L985-L990)

**Signature:**

```python
def compare_api_contracts(self, old_code: str, new_code: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.find_code_duplicity`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:992-997](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L992-L997)

**Signature:**

```python
def find_code_duplicity(self, files: List[Tuple[str, str]], min_lines: int = 6) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.damerau_levenshtein`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:999-1002](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L999-L1002)

**Signature:**

```python
def damerau_levenshtein(self, s1: str, s2: str) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.fuzzy_similarity`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:1004-1007](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1004-L1007)

**Signature:**

```python
def fuzzy_similarity(self, s1: str, s2: str) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.fuzzy_symbol_search`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:1009-1018](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1009-L1018)

**Signature:**

```python
def fuzzy_symbol_search(self, query: str, candidates: List[str], min_similarity: float = 0.6, top_k: int = 5) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.build_context_tree`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:1020-1025](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1020-L1025)

**Signature:**

```python
def build_context_tree(self, root_dir: str, tier: int = 3) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.enforce_boundaries`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:1027-1032](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1027-L1032)

**Signature:**

```python
def enforce_boundaries(self, edges: List[Tuple[str, str]], banned: Optional[List[str]] = None) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.verify_hallucinations`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:1034-1039](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1034-L1039)

**Signature:**

```python
def verify_hallucinations(self, code: str, valid_symbols: List[str]) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustCoreBridge.estimate_costs`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:1041-1052](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1041-L1052)

**Signature:**

```python
def estimate_costs(self, raw_tokens: int, pruned_tokens: int, output_tokens: int = 2000, model: str = 'gpt-4o') -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `get_bridge`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1058-1062](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1058-L1062)

**Signature:**

```python
def get_bridge() -> RustCoreBridge:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `calculate_shannon_entropy`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1065-1066](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1065-L1066)

**Signature:**

```python
def calculate_shannon_entropy(data: str) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `scan_entropy_secrets`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1069-1074](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1069-L1074)

**Signature:**

```python
def scan_entropy_secrets(text: str, threshold: float = 4.75, min_length: int = 28) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `redact_entropy_secrets`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1077-1078](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1077-L1078)

**Signature:**

```python
def redact_entropy_secrets(text: str, threshold: float = 4.4) -> Tuple[str, int]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `prune_ast`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1081-1082](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1081-L1082)

**Signature:**

```python
def prune_ast(code: str, language: str = 'python') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `prune_ast_stats`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1085-1086](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1085-L1086)

**Signature:**

```python
def prune_ast_stats(code: str, language: str = 'python') -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `count_bpe_tokens`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1089-1090](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1089-L1090)

**Signature:**

```python
def count_bpe_tokens(text: str, model_name: str = 'gpt-4o') -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `fnv1a_hash`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1093-1094](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1093-L1094)

**Signature:**

```python
def fnv1a_hash(text: str) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `shingle_similarity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1097-1098](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1097-L1098)

**Signature:**

```python
def shingle_similarity(a: str, b: str, ngram: int = 3) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `is_native_available`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1101-1102](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1101-L1102)

**Signature:**

```python
def is_native_available() -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `backend`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1105-1106](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1105-L1106)

**Signature:**

```python
def backend() -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `calculate_cyclomatic_complexity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1109-1110](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1109-L1110)

**Signature:**

```python
def calculate_cyclomatic_complexity(code: str, language: str = 'python') -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `calculate_cognitive_complexity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1113-1114](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1113-L1114)

**Signature:**

```python
def calculate_cognitive_complexity(code: str) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `analyze_file_complexity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1117-1118](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1117-L1118)

**Signature:**

```python
def analyze_file_complexity(path: str, code: str, language: str = 'python') -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `compute_pagerank`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1121-1122](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1121-L1122)

**Signature:**

```python
def compute_pagerank(edges: List[Dict[str, Any]], damping: float = 0.85, max_iter: int = 100) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `analyze_reachability`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1125-1130](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1125-L1130)

**Signature:**

```python
def analyze_reachability(symbols: List[Dict[str, Any]], invocations: List[Tuple[str, str]], entrypoints: List[str]) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `compare_api_contracts`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1133-1134](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1133-L1134)

**Signature:**

```python
def compare_api_contracts(old_code: str, new_code: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `find_code_duplicity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1137-1138](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1137-L1138)

**Signature:**

```python
def find_code_duplicity(files: List[Tuple[str, str]], min_lines: int = 6) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `damerau_levenshtein`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1141-1142](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1141-L1142)

**Signature:**

```python
def damerau_levenshtein(s1: str, s2: str) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `fuzzy_similarity`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1145-1146](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1145-L1146)

**Signature:**

```python
def fuzzy_similarity(s1: str, s2: str) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `fuzzy_symbol_search`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1149-1155](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1149-L1155)

**Signature:**

```python
def fuzzy_symbol_search(query: str, candidates: List[str], min_similarity: float = 0.6, top_k: int = 5) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `build_context_tree`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1158-1159](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1158-L1159)

**Signature:**

```python
def build_context_tree(root_dir: str, tier: int = 3) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `enforce_boundaries`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1162-1163](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1162-L1163)

**Signature:**

```python
def enforce_boundaries(edges: List[Tuple[str, str]], banned: Optional[List[str]] = None) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `verify_hallucinations`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1166-1167](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1166-L1167)

**Signature:**

```python
def verify_hallucinations(code: str, valid_symbols: List[str]) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `estimate_costs`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1170-1176](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1170-L1176)

**Signature:**

```python
def estimate_costs(raw_tokens: int, pruned_tokens: int, output_tokens: int = 2000, model: str = 'gpt-4o') -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentKernelSandbox`

**Kind:** Class<br>
**Source:** [tzero/tzero_rust_bridge.py:1179-1228](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1179-L1228)

**Declaration:**

```python
class AgentKernelSandbox:
```

**Source docstring:**

```text
Zero-network WASM/capability validator for autonomous T-Zero agent kernel tasks.
```

### `AgentKernelSandbox.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:1182-1184](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1182-L1184)

**Signature:**

```python
def __init__(self, workspace_dir: str = '.') -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentKernelSandbox.detect_wasm_runtime`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:1186-1190](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1186-L1190)

**Signature:**

```python
def detect_wasm_runtime(self) -> Optional[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentKernelSandbox.validate_execution_plan`

**Kind:** Method<br>
**Source:** [tzero/tzero_rust_bridge.py:1192-1228](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1192-L1228)

**Signature:**

```python
def validate_execution_plan(self, plan: Dict[str, Any]) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_agent_kernel_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_rust_bridge.py:1231-1242](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_rust_bridge.py#L1231-L1242)

**Signature:**

```python
def run_agent_kernel_cli(workspace_dir: str = '.') -> int:
```

**Source docstring:**

```text
Runs Agent Kernel Sandbox capability manifest & validation check.
```

## `tzero/tzero_snapshot.py`

**Source:** [tzero/tzero_snapshot.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L1)<br>
**Source size:** 471 lines | 3 classes | 13 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Sub-10ms AST Context Snapshot Engine.
Developer: [redacted] (Siber Akademi)
License: MIT

Pre-computes and caches high-speed AST symbols, module dependency graphs,
and token metrics in .tzero/snapshot.json.
Enables sub-8ms context ingestion on repositories with 10,000+ files.

```

### `FileSnapshot`

**Kind:** Class<br>
**Source:** [tzero/tzero_snapshot.py:28-38](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L28-L38)

**Declaration:**

```python
class FileSnapshot:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SnapshotResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_snapshot.py:42-50](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L42-L50)

**Declaration:**

```python
class SnapshotResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SnapshotEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_snapshot.py:53-470](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L53-L470)

**Declaration:**

```python
class SnapshotEngine:
```

**Source docstring:**

```text
Enterprise-grade AST Context Snapshot Engine for instant sub-8ms context queries.
```

### `SnapshotEngine.get_cache_path`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:65-68](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L65-L68)

**Signature:**

```python
def get_cache_path(cls, workspace_dir: str, custom_path: Optional[str] = None) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SnapshotEngine.get_sqlite_path`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:71-74](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L71-L74)

**Signature:**

```python
def get_sqlite_path(cls, workspace_dir: str, custom_path: Optional[str] = None) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SnapshotEngine._parse_file_snapshot`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:77-158](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L77-L158)

**Signature:**

```python
def _parse_file_snapshot(cls, fpath: str, abs_root: str) -> Optional[FileSnapshot]:
```

**Source docstring:**

```text
Parses a single source file (Python AST or Polyglot lexical engine) into a FileSnapshot.
```

### `SnapshotEngine._discover_workspace_files`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:161-173](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L161-L173)

**Signature:**

```python
def _discover_workspace_files(cls, abs_root: str) -> Dict[str, Tuple[str, os.stat_result]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SnapshotEngine.detect_git_changed_files`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:176-195](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L176-L195)

**Signature:**

```python
def detect_git_changed_files(cls, workspace_dir: str) -> List[str]:
```

**Source docstring:**

```text
Returns normalized relative paths changed or untracked according to git.
```

### `SnapshotEngine._save_snapshot`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:198-247](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L198-L247)

**Signature:**

```python
def _save_snapshot(cls, res: SnapshotResult, cache_file: Optional[str] = None) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SnapshotEngine.create_snapshot`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:250-280](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L250-L280)

**Signature:**

```python
def create_snapshot(cls, workspace_dir: str, cache_file: Optional[str] = None) -> SnapshotResult:
```

**Source docstring:**

```text
Parses workspace files across all supported languages and saves JSON + SQLite snapshot.
```

### `SnapshotEngine.update_incremental`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:283-341](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L283-L341)

**Signature:**

```python
def update_incremental(cls, workspace_dir: str, changed_files: Optional[List[str]] = None) -> Tuple[SnapshotResult, Dict[str, int]]:
```

**Source docstring:**

```text
Incrementally updates SQLite/JSON snapshot by reparsing only added or changed files.
```

### `SnapshotEngine.load_snapshot`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:344-415](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L344-L415)

**Signature:**

```python
def load_snapshot(cls, workspace_dir: str, cache_file: Optional[str] = None) -> Optional[SnapshotResult]:
```

**Source docstring:**

```text
Loads existing snapshot from SQLite store first, falling back to JSON.
```

### `SnapshotEngine.is_valid`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:418-431](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L418-L431)

**Signature:**

```python
def is_valid(cls, snapshot: SnapshotResult, workspace_dir: str) -> bool:
```

**Source docstring:**

```text
Verifies across all tracked and discovered files whether snapshot matches disk.
```

### `SnapshotEngine.get_or_create`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:434-445](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L434-L445)

**Signature:**

```python
def get_or_create(cls, workspace_dir: str, force_refresh: bool = False) -> Tuple[SnapshotResult, bool]:
```

**Source docstring:**

```text
Returns (snapshot, was_cached). Uses incremental update when stale instead of full rebuild.
```

### `SnapshotEngine.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:448-458](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L448-L458)

**Signature:**

```python
def to_dict(cls, result: SnapshotResult) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SnapshotEngine.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_snapshot.py:461-470](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_snapshot.py#L461-L470)

**Signature:**

```python
def render_cli(cls, res: SnapshotResult, was_cached: bool = False):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_stubs.py`

**Source:** [tzero/tzero_stubs.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_stubs.py#L1)<br>
**Source size:** 313 lines | 1 classes | 8 functions

**Module docstring:**

```text

Siber Akademi — T-Zero AST Type Stub & Interface (.pyi) Generator.
Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only

Extracts ultra-compact, type-safe Python interface stubs (.pyi) directly from
AST syntax trees. Replaces function/method implementations with `...`, preserves
all type hints, decorators, class hierarchies, and infers missing types from
default parameter values. Delivers 90-95% token reduction for agent context ingestion.

```

### `_infer_type_from_ast_node`

**Kind:** Function<br>
**Source:** [tzero/tzero_stubs.py:29-55](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_stubs.py#L29-L55)

**Signature:**

```python
def _infer_type_from_ast_node(node: Optional[ast.AST]) -> Optional[str]:
```

**Source docstring:**

```text
Infers a type string from a literal AST constant or default value.
```

### `TypeStubGenerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_stubs.py:58-313](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_stubs.py#L58-L313)

**Declaration:**

```python
class TypeStubGenerator:
```

**Source docstring:**

```text
Enterprise-grade AST type stub (.pyi) extractor and interface generator.
```

### `TypeStubGenerator.generate_stub_from_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_stubs.py:62-113](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_stubs.py#L62-L113)

**Signature:**

```python
def generate_stub_from_code(cls, code: str, file_path: str = '') -> str:
```

**Source docstring:**

```text
Parses Python source code and returns a clean, PEP-484 compliant .pyi stub.
```

### `TypeStubGenerator._format_class`

**Kind:** Method<br>
**Source:** [tzero/tzero_stubs.py:116-157](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_stubs.py#L116-L157)

**Signature:**

```python
def _format_class(cls, node: ast.ClassDef, lines: List[str], indent: str = ''):
```

**Source docstring:**

```text
Formats a class declaration and its methods into stub representation.
```

### `TypeStubGenerator._format_function`

**Kind:** Method<br>
**Source:** [tzero/tzero_stubs.py:160-183](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_stubs.py#L160-L183)

**Signature:**

```python
def _format_function(cls, node: Any, lines: List[str], indent: str = ''):
```

**Source docstring:**

```text
Formats a function or method into a PEP-484 stub signature with ellipsis.
```

### `TypeStubGenerator._format_arguments`

**Kind:** Method<br>
**Source:** [tzero/tzero_stubs.py:186-231](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_stubs.py#L186-L231)

**Signature:**

```python
def _format_arguments(cls, args: ast.arguments) -> str:
```

**Source docstring:**

```text
Formats ast.arguments with type annotations and inferred defaults.
```

### `TypeStubGenerator._fallback_regex_stub`

**Kind:** Method<br>
**Source:** [tzero/tzero_stubs.py:234-243](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_stubs.py#L234-L243)

**Signature:**

```python
def _fallback_regex_stub(cls, code: str) -> str:
```

**Source docstring:**

```text
Regex-based fallback for unparseable syntax.
```

### `TypeStubGenerator.generate_stub_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_stubs.py:246-260](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_stubs.py#L246-L260)

**Signature:**

```python
def generate_stub_file(cls, src_path: str, dst_path: Optional[str] = None) -> Tuple[str, int, int, float]:
```

**Source docstring:**

```text
Generates a .pyi stub for a single file on disk and returns metrics.
```

### `TypeStubGenerator.generate_workspace_stubs`

**Kind:** Method<br>
**Source:** [tzero/tzero_stubs.py:263-313](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_stubs.py#L263-L313)

**Signature:**

```python
def generate_workspace_stubs(cls, workspace_dir: str = '.', output_dir: Optional[str] = None) -> Dict[str, Any]:
```

**Source docstring:**

```text
Recursively generates .pyi type stubs across a project workspace.
```

## `tzero/tzero_terminal.py`

**Source:** [tzero/tzero_terminal.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L1)<br>
**Source size:** 366 lines | 1 classes | 16 functions

**Module docstring:**

```text
T-Zero Universal Terminal & Console Output Manager.

Ensures crystal-clear console rendering across Windows CMD (cmd.exe),
PowerShell, Windows Terminal, macOS Terminal, Linux VT100/xterm, and IDE consoles.

Key Capabilities:
1. Enables VT100 Virtual Terminal Processing (ENABLE_VIRTUAL_TERMINAL_PROCESSING)
   on Windows conhost so ANSI escape sequences render colors rather than raw '←[1;36m'.
2. Sets console code pages to UTF-8 (65001) on Windows.
3. Transparently sanitizes Supplementary Multilingual Plane (SMP) emojis
   (> U+FFFF, such as 👉, 💡, 🚀, 🐦, 🔴, etc.) into clean, beautiful BMP
   or ASCII equivalents when running in legacy Windows CMD where standard fonts
   fail to render them and show ''.
4. Strips ANSI escape sequences cleanly when stdout is redirected to a pipe/file
   or when ANSI color is not supported by the environment.

Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only
Repository: https://github.com/toprakahmetaydogmus/TZeroAlgorithm

```

### `enable_windows_vt100`

**Kind:** Function<br>
**Source:** [tzero/tzero_terminal.py:124-182](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L124-L182)

**Signature:**

```python
def enable_windows_vt100() -> bool:
```

**Source docstring:**

```text
Enables Virtual Terminal Processing (VT100) on Windows console handles.
```

### `supports_ansi`

**Kind:** Function<br>
**Source:** [tzero/tzero_terminal.py:185-216](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L185-L216)

**Signature:**

```python
def supports_ansi(stream: Optional[TextIO] = None) -> bool:
```

**Source docstring:**

```text
Determines whether the given stream supports ANSI escape sequences.
```

### `supports_emojis`

**Kind:** Function<br>
**Source:** [tzero/tzero_terminal.py:219-236](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L219-L236)

**Signature:**

```python
def supports_emojis() -> bool:
```

**Source docstring:**

```text
Determines whether the active terminal can properly render SMP 4-byte emojis.
```

### `strip_ansi`

**Kind:** Function<br>
**Source:** [tzero/tzero_terminal.py:239-241](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L239-L241)

**Signature:**

```python
def strip_ansi(text: str) -> str:
```

**Source docstring:**

```text
Removes all ANSI escape codes from string.
```

### `sanitize_terminal_text`

**Kind:** Function<br>
**Source:** [tzero/tzero_terminal.py:244-266](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L244-L266)

**Signature:**

```python
def sanitize_terminal_text(text: str, allow_ansi: Optional[bool] = None, allow_emojis: Optional[bool] = None) -> str:
```

**Source docstring:**

```text
Formats text for terminal display, falling back gracefully where unsupported.
```

### `TZeroTerminalStream`

**Kind:** Class<br>
**Source:** [tzero/tzero_terminal.py:269-312](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L269-L312)

**Declaration:**

```python
class TZeroTerminalStream(io.TextIOBase):
```

**Source docstring:**

```text
Transparent TextIO proxy that filters ANSI sequences and SMP emojis on the fly.
```

### `TZeroTerminalStream.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_terminal.py:272-274](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L272-L274)

**Signature:**

```python
def __init__(self, wrapped_stream: TextIO, is_stderr: bool = False):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroTerminalStream.write`

**Kind:** Method<br>
**Source:** [tzero/tzero_terminal.py:276-285](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L276-L285)

**Signature:**

```python
def write(self, s: Any) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroTerminalStream.flush`

**Kind:** Method<br>
**Source:** [tzero/tzero_terminal.py:287-291](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L287-L291)

**Signature:**

```python
def flush(self) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroTerminalStream.isatty`

**Kind:** Method<br>
**Source:** [tzero/tzero_terminal.py:293-294](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L293-L294)

**Signature:**

```python
def isatty(self) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroTerminalStream.fileno`

**Kind:** Method<br>
**Source:** [tzero/tzero_terminal.py:296-297](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L296-L297)

**Signature:**

```python
def fileno(self) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroTerminalStream.encoding`

**Kind:** Method<br>
**Source:** [tzero/tzero_terminal.py:300-301](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L300-L301)

**Signature:**

```python
def encoding(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroTerminalStream.errors`

**Kind:** Method<br>
**Source:** [tzero/tzero_terminal.py:304-305](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L304-L305)

**Signature:**

```python
def errors(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroTerminalStream.buffer`

**Kind:** Method<br>
**Source:** [tzero/tzero_terminal.py:308-309](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L308-L309)

**Signature:**

```python
def buffer(self) -> Any:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroTerminalStream.__getattr__`

**Kind:** Method<br>
**Source:** [tzero/tzero_terminal.py:311-312](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L311-L312)

**Signature:**

```python
def __getattr__(self, name: str) -> Any:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `init_terminal`

**Kind:** Function<br>
**Source:** [tzero/tzero_terminal.py:315-350](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L315-L350)

**Signature:**

```python
def init_terminal(wrap_streams: bool = True) -> None:
```

**Source docstring:**

```text
Initializes Windows VT100 mode and installs transparent terminal stream wrappers.
```

### `tzero_print`

**Kind:** Function<br>
**Source:** [tzero/tzero_terminal.py:353-362](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_terminal.py#L353-L362)

**Signature:**

```python
def tzero_print(*args: Any, **kwargs: Any) -> None:
```

**Source docstring:**

```text
Safe print helper that automatically formats text for the current terminal.
```

## `tzero/tzero_tui.py`

**Source:** [tzero/tzero_tui.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L1)<br>
**Source size:** 531 lines | 1 classes | 9 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Terminal User Interface (TUI) & Live Cockpit.
Developer: [redacted] (Siber Akademi)
License: MIT

Pure standard-library ANSI terminal dashboard and interactive executive cockpit.
Provides live workspace token metrics, AST compression meters, zero-leak security
auditing, and instantaneous action triggers without any external GUI dependencies.

```

### `TZeroTerminalCockpit`

**Kind:** Class<br>
**Source:** [tzero/tzero_tui.py:30-508](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L30-L508)

**Declaration:**

```python
class TZeroTerminalCockpit:
```

**Source docstring:**

```text
Zero-dependency, high-density terminal dashboard and interactive cockpit.
```

### `TZeroTerminalCockpit.gather_workspace_metrics`

**Kind:** Method<br>
**Source:** [tzero/tzero_tui.py:47-116](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L47-L116)

**Signature:**

```python
def gather_workspace_metrics(cls, workspace_dir: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Scans workspace and compiles metrics for the terminal cockpit.
```

### `TZeroTerminalCockpit.render_gauge`

**Kind:** Method<br>
**Source:** [tzero/tzero_tui.py:119-124](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L119-L124)

**Signature:**

```python
def render_gauge(cls, percentage: float, width: int = 24) -> str:
```

**Source docstring:**

```text
Renders an ANSI progress bar gauge.
```

### `TZeroTerminalCockpit.visual_width`

**Kind:** Method<br>
**Source:** [tzero/tzero_tui.py:146-163](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L146-L163)

**Signature:**

```python
def visual_width(cls, text: str) -> int:
```

**Source docstring:**

```text
Computes monospace display cell width of text, handling ANSI and emojis.
```

### `TZeroTerminalCockpit._box_line`

**Kind:** Method<br>
**Source:** [tzero/tzero_tui.py:166-170](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L166-L170)

**Signature:**

```python
def _box_line(cls, content: str, inner_width: int = 78) -> str:
```

**Source docstring:**

```text
Wraps content with box borders with exact column padding.
```

### `TZeroTerminalCockpit.render_cockpit`

**Kind:** Method<br>
**Source:** [tzero/tzero_tui.py:173-229](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L173-L229)

**Signature:**

```python
def render_cockpit(cls, metrics: Dict[str, Any], selected_index: Optional[int] = 0) -> str:
```

**Source docstring:**

```text
Constructs high-density ASCII / ANSI terminal cockpit screen with exact border alignment.
```

### `TZeroTerminalCockpit._read_key`

**Kind:** Method<br>
**Source:** [tzero/tzero_tui.py:232-298](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L232-L298)

**Signature:**

```python
def _read_key(cls) -> str:
```

**Source docstring:**

```text
Reads a single keystroke cross-platform supporting arrow keys.
```

### `TZeroTerminalCockpit.execute_action`

**Kind:** Method<br>
**Source:** [tzero/tzero_tui.py:301-420](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L301-L420)

**Signature:**

```python
def execute_action(cls, choice: str, workspace_dir: str = '.') -> bool:
```

**Source docstring:**

```text
Dispatches action for a choice string. Returns False if exiting, True otherwise.
```

### `TZeroTerminalCockpit.run_interactive`

**Kind:** Method<br>
**Source:** [tzero/tzero_tui.py:423-508](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L423-L508)

**Signature:**

```python
def run_interactive(cls, workspace_dir: str = '.'):
```

**Source docstring:**

```text
Runs the interactive loop in the user terminal with smooth wrap-around navigation.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_tui.py:511-527](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_tui.py#L511-L527)

**Signature:**

```python
def main():
```

**Source docstring:**

```text
CLI entrypoint for standalone cockpit execution.
```

## `tzero/tzero_turbo.py`

**Source:** [tzero/tzero_turbo.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L1)<br>
**Source size:** 264 lines | 3 classes | 14 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Turbo Overdrive & Adaptive Burst Accelerator ("Kamçılama Modu").
Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only

Dynamically senses codebase processing latency. Whenever AST parsing, context
generation, or file walks start to slow down (>150ms or high file volume),
the Turbo Overdrive Engine ("Kamçılama Modu") triggers automatically:
  1. Multi-Core Dynamic Parallelism: Spawns (CPU_CORES * 2) concurrent workers.
  2. Sub-Millisecond mtime & Hash Fast-Path Cache: Avoids redundant re-parsing.
  3. Giant-File Streaming Slicer: Uses C-speed line scanner for massive files (>100KB).
  4. Zero-Leak & Zero-Regression Guarantee: 100% thread-safe in-memory cache.

```

### `CacheEntry`

**Kind:** Class<br>
**Source:** [tzero/tzero_turbo.py:33-39](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L33-L39)

**Declaration:**

```python
class CacheEntry:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TurboMetrics`

**Kind:** Class<br>
**Source:** [tzero/tzero_turbo.py:43-50](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L43-L50)

**Declaration:**

```python
class TurboMetrics:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TurboOverdriveAccelerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_turbo.py:53-259](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L53-L259)

**Declaration:**

```python
class TurboOverdriveAccelerator:
```

**Source docstring:**

```text
Enterprise adaptive latency sensor & burst acceleration engine ("Kamçılama Modu").
```

### `TurboOverdriveAccelerator.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:63-68](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L63-L68)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TurboOverdriveAccelerator.get_instance`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:71-76](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L71-L76)

**Signature:**

```python
def get_instance(cls) -> TurboOverdriveAccelerator:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TurboOverdriveAccelerator.metrics`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:79-80](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L79-L80)

**Signature:**

```python
def metrics(self) -> TurboMetrics:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TurboOverdriveAccelerator.set_force_overdrive`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:82-84](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L82-L84)

**Signature:**

```python
def set_force_overdrive(self, force: bool = True) -> None:
```

**Source docstring:**

```text
Forces Turbo Overdrive on regardless of latency threshold.
```

### `TurboOverdriveAccelerator.clear_cache`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:86-88](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L86-L88)

**Signature:**

```python
def clear_cache(self) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TurboOverdriveAccelerator.get_cache_size`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:90-92](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L90-L92)

**Signature:**

```python
def get_cache_size(self) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TurboOverdriveAccelerator._quick_hash`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:95-96](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L95-L96)

**Signature:**

```python
def _quick_hash(content: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TurboOverdriveAccelerator.sense_latency`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:99-114](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L99-L114)

**Signature:**

```python
def sense_latency(self, op_name: str = 'Codebase Operation') -> Generator[None, None, None]:
```

**Source docstring:**

```text

        Adaptive latency sensor. If the enclosed block exceeds AUTO_WHIP_THRESHOLD_SEC,
        Kamçılama / Overdrive is automatically engaged for downstream operations.

```

### `TurboOverdriveAccelerator.parallel_map`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:116-136](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L116-L136)

**Signature:**

```python
def parallel_map(self, func: Callable[[T], R], items: List[T], desc: str = '') -> List[R]:
```

**Source docstring:**

```text

        Generic adaptive burst map. If item count exceeds BATCH_COUNT_THRESHOLD
        or Overdrive is active, executes concurrently across all CPU worker threads.

```

### `TurboOverdriveAccelerator.fast_reduce_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:138-193](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L138-L193)

**Signature:**

```python
def fast_reduce_file(self, file_path: str, reducer_fn: Callable[[str, str, str], str], mode: str = 'ultra', max_bytes: int = 250000) -> Tuple[str, bool]:
```

**Source docstring:**

```text

        Retrieves AST pruned code in sub-millisecond time.
        Uses in-memory mtime/size validation. Returns (pruned_code, was_cached).

```

### `TurboOverdriveAccelerator.parallel_reduce_batch`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:195-237](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L195-L237)

**Signature:**

```python
def parallel_reduce_batch(self, file_paths: List[str], reducer_fn: Callable[[str, str, str], str], mode: str = 'ultra') -> Dict[str, str]:
```

**Source docstring:**

```text

        Executes batch AST reductions using adaptive burst acceleration.
        If file count exceeds BATCH_COUNT_THRESHOLD or forced, triggers Overdrive workers.

```

### `TurboOverdriveAccelerator.parallel_reduce_batch._worker`

**Kind:** Function<br>
**Source:** [tzero/tzero_turbo.py:216-218](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L216-L218)

**Signature:**

```python
def _worker(fp: str) -> Tuple[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TurboOverdriveAccelerator.format_status_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_turbo.py:239-259](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L239-L259)

**Signature:**

```python
def format_status_report(self) -> str:
```

**Source docstring:**

```text
Returns visual status report of Turbo Overdrive engine.
```

### `get_turbo_accelerator`

**Kind:** Function<br>
**Source:** [tzero/tzero_turbo.py:262-264](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_turbo.py#L262-L264)

**Signature:**

```python
def get_turbo_accelerator() -> TurboOverdriveAccelerator:
```

**Source docstring:**

```text
Global singleton accessor for Turbo Overdrive Accelerator.
```

## `tzero/tzero_v3.py`

**Source:** [tzero/tzero_v3.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1)<br>
**Source size:** 11081 lines | 49 classes | 405 functions

**Module docstring:**

```text
Siber Akademi T-Zero Context Architect.

A unified, self-contained, enterprise-grade application for codebase scanning,
context building, and token reduction. Consolidates configuration profiles, secure
Keyring management, multi-threaded AST signatures crawler, git commit/diff/branch/checkout analyzers,
dynamic template compiler, interactive node graphs, live performance/token charts,
split-pane file editors with custom Pygments highlighting, extensions/ignored folders list editors,
offline dry-run prompt compilers, static code analyzer & audit panel, regex search & replace,
git commit assistant, codebase statistics scanner, Markdown renderer, Keyring Secrets Editor,
duplicate code finder, Prompt Workbench playground, dependency analyzer, custom Git commit graph drawer,
advanced global configuration panel, AST signature matcher/refactoring engine, file type tokens
breakdown matrix table, and keyring credentials backup/restore module into a single robust script.

Developer: [redacted] (Siber Akademi)
LinkedIn: [personal link omitted]
Bio & Socials: [personal link omitted]
GitHub: https://github.com/toprakahmetaydogmus/TZeroAlgorithm

```

### `_TkUnavailable`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:131-138](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L131-L138)

**Declaration:**

```python
class _TkUnavailable:
```

**Source docstring:**

```text
Stand-in base class so GUI classes can still be defined without tkinter.
```

### `_TkUnavailable.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:134-138](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L134-L138)

**Signature:**

```python
def __init__(self, *args, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_TkModuleStub`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:140-144](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L140-L144)

**Declaration:**

```python
class _TkModuleStub:
```

**Source docstring:**

```text
Module-like object: any attribute (Canvas, Frame, Tk, ...) resolves to the stand-in.
```

### `_TkModuleStub.__getattr__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:143-144](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L143-L144)

**Signature:**

```python
def __getattr__(self, name):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_toplevel_init_with_icon`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:157-162](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L157-L162)

**Signature:**

```python
def _toplevel_init_with_icon(self, *args, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `update_colors`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:446-450](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L446-L450)

**Signature:**

```python
def update_colors(theme_name: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `play_sfx`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:455-476](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L455-L476)

**Signature:**

```python
def play_sfx(kind: str = 'click') -> None:
```

**Source docstring:**

```text
Asynchronous haptic audio chime player using standard Windows winsound.
```

### `play_sfx._worker`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:459-475](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L459-L475)

**Signature:**

```python
def _worker():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `calculate_token_cost`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:489-491](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L489-L491)

**Signature:**

```python
def calculate_token_cost(token_count: int, provider_name: str) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `get_text`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:572-576](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L572-L576)

**Signature:**

```python
def get_text(key: str, lang: str = 'en') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `secure_permissions`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:585-593](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L585-L593)

**Signature:**

```python
def secure_permissions(filepath: str) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `validate_url`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:596-600](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L596-L600)

**Signature:**

```python
def validate_url(url: str) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `validate_directory`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:603-607](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L603-L607)

**Signature:**

```python
def validate_directory(path: str) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ToastNotification`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:610-658](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L610-L658)

**Declaration:**

```python
class ToastNotification(tk.Toplevel):
```

**Source docstring:**

```text
Sleek animated glassmorphism toast notification.
```

### `ToastNotification.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:612-644](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L612-L644)

**Signature:**

```python
def __init__(self, master, title, message, n_type = 'info'):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ToastNotification.fade_in`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:646-650](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L646-L650)

**Signature:**

```python
def fade_in(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ToastNotification.fade_out`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:652-658](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L652-L658)

**Signature:**

```python
def fade_out(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_custom_showinfo`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:660-664](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L660-L664)

**Signature:**

```python
def _custom_showinfo(title, msg, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_custom_showerror`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:666-670](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L666-L670)

**Signature:**

```python
def _custom_showerror(title, msg, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_custom_showwarning`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:672-676](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L672-L676)

**Signature:**

```python
def _custom_showwarning(title, msg, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:684-845](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L684-L845)

**Declaration:**

```python
class ConfigManager:
```

**Source docstring:**

```text
Manages profile loading, backups, secure keyring storage and parameter settings.
```

### `ConfigManager.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:686-692](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L686-L692)

**Signature:**

```python
def __init__(self, config_dir: str = DEFAULT_CONFIG_DIR):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.ensure_config_directory`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:694-696](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L694-L696)

**Signature:**

```python
def ensure_config_directory(self) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.get_default_state`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:698-725](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L698-L725)

**Signature:**

```python
def get_default_state(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.load`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:727-758](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L727-L758)

**Signature:**

```python
def load(self) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.save`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:760-769](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L760-L769)

**Signature:**

```python
def save(self) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.recover_from_backup`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:771-783](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L771-L783)

**Signature:**

```python
def recover_from_backup(self) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.get_profile`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:785-787](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L785-L787)

**Signature:**

```python
def get_profile(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.list_profiles`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:789-790](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L789-L790)

**Signature:**

```python
def list_profiles(self) -> List[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.get_profile_names`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:792-793](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L792-L793)

**Signature:**

```python
def get_profile_names(self) -> List[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.set_active_profile`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:795-799](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L795-L799)

**Signature:**

```python
def set_active_profile(self, name: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.switch_profile`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:801-802](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L801-L802)

**Signature:**

```python
def switch_profile(self, name: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.set_profile`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:804-806](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L804-L806)

**Signature:**

```python
def set_profile(self, name: str, profile_dict: Dict[str, Any]):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.delete_profile`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:808-815](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L808-L815)

**Signature:**

```python
def delete_profile(self, name: str) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.get_credential`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:817-835](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L817-L835)

**Signature:**

```python
def get_credential(self, provider: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ConfigManager.set_credential`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:837-845](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L837-L845)

**Signature:**

```python
def set_credential(self, provider: str, api_key: str) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `load_config`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:851-853](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L851-L853)

**Signature:**

```python
def load_config() -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `save_config`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:855-863](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L855-L863)

**Signature:**

```python
def save_config(options: Dict[str, Any]) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `get_api_key`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:865-866](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L865-L866)

**Signature:**

```python
def get_api_key(provider: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `set_api_key`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:868-869](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L868-L869)

**Signature:**

```python
def set_api_key(provider: str, api_key: str) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BaseProvider`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:874-917](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L874-L917)

**Declaration:**

```python
class BaseProvider:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BaseProvider.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:875-878](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L875-L878)

**Signature:**

```python
def __init__(self, name: str, default_url: str, default_models: List[str]):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BaseProvider.get_base_url`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:880-881](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L880-L881)

**Signature:**

```python
def get_base_url(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BaseProvider.get_models`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:883-884](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L883-L884)

**Signature:**

```python
def get_models(self) -> List[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BaseProvider.get_headers`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:886-897](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L886-L897)

**Signature:**

```python
def get_headers(self, api_key: str) -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BaseProvider.get_endpoint_url`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:899-903](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L899-L903)

**Signature:**

```python
def get_endpoint_url(self, api_base: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BaseProvider.format_payload`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:905-911](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L905-L911)

**Signature:**

```python
def format_payload(self, model: str, messages: List[Dict[str, str]], **kwargs) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BaseProvider.parse_response`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:913-917](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L913-L917)

**Signature:**

```python
def parse_response(self, data: Dict[str, Any]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NvidiaProvider`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:920-960](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L920-L960)

**Declaration:**

```python
class NvidiaProvider(BaseProvider):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NvidiaProvider.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:929-940](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L929-L940)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NvidiaProvider.get_headers`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:942-951](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L942-L951)

**Signature:**

```python
def get_headers(self, api_key: str) -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NvidiaProvider.format_payload`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:953-960](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L953-L960)

**Signature:**

```python
def format_payload(self, model: str, messages: List[Dict[str, str]], **kwargs) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `OpenAIProvider`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:963-969](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L963-L969)

**Declaration:**

```python
class OpenAIProvider(BaseProvider):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `OpenAIProvider.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:964-969](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L964-L969)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GeminiProvider`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:972-978](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L972-L978)

**Declaration:**

```python
class GeminiProvider(BaseProvider):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GeminiProvider.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:973-978](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L973-L978)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `OpenRouterProvider`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:981-1013](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L981-L1013)

**Declaration:**

```python
class OpenRouterProvider(BaseProvider):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `OpenRouterProvider.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:988-997](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L988-L997)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `OpenRouterProvider.get_headers`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:999-1004](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L999-L1004)

**Signature:**

```python
def get_headers(self, api_key: str) -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `OpenRouterProvider.format_payload`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1006-1013](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1006-L1013)

**Signature:**

```python
def format_payload(self, model: str, messages: List[Dict[str, str]], **kwargs) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AnthropicProvider`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1016-1078](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1016-L1078)

**Declaration:**

```python
class AnthropicProvider(BaseProvider):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AnthropicProvider.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1026-1031](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1026-L1031)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AnthropicProvider.get_headers`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1033-1044](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1033-L1044)

**Signature:**

```python
def get_headers(self, api_key: str) -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AnthropicProvider.get_endpoint_url`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1046-1050](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1046-L1050)

**Signature:**

```python
def get_endpoint_url(self, api_base: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AnthropicProvider.format_payload`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1052-1069](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1052-L1069)

**Signature:**

```python
def format_payload(self, model: str, messages: List[Dict[str, str]], **kwargs) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AnthropicProvider.parse_response`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1071-1078](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1071-L1078)

**Signature:**

```python
def parse_response(self, data: Dict[str, Any]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalOllamaProvider`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1081-1094](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1081-L1094)

**Declaration:**

```python
class LocalOllamaProvider(BaseProvider):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalOllamaProvider.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1082-1087](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1082-L1087)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalOllamaProvider.get_headers`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1089-1094](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1089-L1094)

**Signature:**

```python
def get_headers(self, api_key: str) -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotSignatureExtractor`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1109-1553](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1109-L1553)

**Declaration:**

```python
class PolyglotSignatureExtractor:
```

**Source docstring:**

```text
High-precision, zero-leak polyglot interface signature extractor.

    Compresses codebases across TypeScript/JavaScript, Go, Rust, Java, C#, C/C++,
    Kotlin, and Swift by 85-97% while maintaining complete interface and signature contracts.

```

### `PolyglotSignatureExtractor.extract`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1117-1122](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1117-L1122)

**Signature:**

```python
def extract(cls, file_path: str, code: str, mode: str = 'ultra') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotSignatureExtractor.reduce_typescript_javascript`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1125-1200](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1125-L1200)

**Signature:**

```python
def reduce_typescript_javascript(code: str, mode: str = 'ultra') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotSignatureExtractor.reduce_go`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1203-1260](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1203-L1260)

**Signature:**

```python
def reduce_go(code: str, mode: str = 'ultra') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotSignatureExtractor.reduce_rust`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1263-1319](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1263-L1319)

**Signature:**

```python
def reduce_rust(code: str, mode: str = 'ultra') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotSignatureExtractor.reduce_java_csharp`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1322-1354](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1322-L1354)

**Signature:**

```python
def reduce_java_csharp(code: str, mode: str = 'ultra') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotSignatureExtractor.reduce_c_cpp`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1357-1383](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1357-L1383)

**Signature:**

```python
def reduce_c_cpp(code: str, mode: str = 'ultra') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotSignatureExtractor.reduce_kotlin`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1386-1468](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1386-L1468)

**Signature:**

```python
def reduce_kotlin(code: str, mode: str = 'ultra') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotSignatureExtractor.reduce_swift`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1471-1553](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1471-L1553)

**Signature:**

```python
def reduce_swift(code: str, mode: str = 'ultra') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenReducer`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1556-1729](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1556-L1729)

**Declaration:**

```python
class TokenReducer:
```

**Source docstring:**

```text
Extracts functional headers, classes, and annotations while pruning internals across all languages.
```

### `TokenReducer.reduce`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1560-1601](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1560-L1601)

**Signature:**

```python
def reduce(code: str, file_path: str, mode: str = 'ultra') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenReducer.reduce_content`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1604-1621](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1604-L1621)

**Signature:**

```python
def reduce_content(file_path: str, code: str, mode: str = 'ultra') -> Tuple[str, float]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenReducer._reduce_python`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1624-1716](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1624-L1716)

**Signature:**

```python
def _reduce_python(code: str, mode: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenReducer._reduce_javascript`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1719-1720](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1719-L1720)

**Signature:**

```python
def _reduce_javascript(code: str, mode: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenReducer._reduce_compiled_grammar`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1723-1724](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1723-L1724)

**Signature:**

```python
def _reduce_compiled_grammar(code: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenReducer._default_trim`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1727-1729](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1727-L1729)

**Signature:**

```python
def _default_trim(code: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DependencyAnalyzer`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1732-1745](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1732-L1745)

**Declaration:**

```python
class DependencyAnalyzer(ast.NodeVisitor):
```

**Source docstring:**

```text
AST visitor that walks import nodes to list python dependencies.
```

### `DependencyAnalyzer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1734-1735](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1734-L1735)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DependencyAnalyzer.visit_Import`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1737-1740](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1737-L1740)

**Signature:**

```python
def visit_Import(self, node: ast.Import):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DependencyAnalyzer.visit_ImportFrom`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1742-1745](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1742-L1745)

**Signature:**

```python
def visit_ImportFrom(self, node: ast.ImportFrom):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `resolve_default_workspace`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:1748-1769](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1748-L1769)

**Signature:**

```python
def resolve_default_workspace(current_dir: Optional[str] = None, executable_dir: Optional[str] = None) -> str:
```

**Source docstring:**

```text
Use the project root when the app is launched from its dist/build folder.
```

### `CodebaseScanner`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1772-1832](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1772-L1832)

**Declaration:**

```python
class CodebaseScanner:
```

**Source docstring:**

```text
Asynchronously scans workspaces using file settings criteria.
```

### `CodebaseScanner.scan_directory`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1775-1832](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1775-L1832)

**Signature:**

```python
def scan_directory(self, root_dir: str) -> Tuple[List[str], Dict[str, int], Dict[str, str]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CodebaseScanner.scan_directory.process_file`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:1815-1824](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1815-L1824)

**Signature:**

```python
def process_file(rel_path: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCodeAnalyzer`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1837-1892](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1837-L1892)

**Declaration:**

```python
class StaticCodeAnalyzer(ast.NodeVisitor):
```

**Source docstring:**

```text
Parses codebase code AST blocks and produces code-smell diagnostics warnings.
```

### `StaticCodeAnalyzer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1839-1841](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1839-L1841)

**Signature:**

```python
def __init__(self, filename: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCodeAnalyzer._add_issue`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1843-1851](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1843-L1851)

**Signature:**

```python
def _add_issue(self, rule: str, severity: str, line: int, msg: str, ref: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCodeAnalyzer.analyze_source`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1853-1860](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1853-L1860)

**Signature:**

```python
def analyze_source(self, source_code: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCodeAnalyzer.visit_FunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1862-1878](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1862-L1878)

**Signature:**

```python
def visit_FunctionDef(self, node: ast.FunctionDef):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCodeAnalyzer.visit_AsyncFunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1880-1882](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1880-L1882)

**Signature:**

```python
def visit_AsyncFunctionDef(self, node: ast.AsyncFunctionDef):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCodeAnalyzer.visit_ClassDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1884-1888](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1884-L1888)

**Signature:**

```python
def visit_ClassDef(self, node: ast.ClassDef):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCodeAnalyzer.visit_Global`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1890-1892](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1890-L1892)

**Signature:**

```python
def visit_Global(self, node: ast.Global):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PythonASTParser`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1897-1943](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1897-L1943)

**Declaration:**

```python
class PythonASTParser(ast.NodeVisitor):
```

**Source docstring:**

```text
AST structure outlining parser that walks python syntax trees.
```

### `PythonASTParser.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1899-1901](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1899-L1901)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PythonASTParser.visit_ClassDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1903-1915](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1903-L1915)

**Signature:**

```python
def visit_ClassDef(self, node: ast.ClassDef):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PythonASTParser.visit_FunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1917-1929](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1917-L1929)

**Signature:**

```python
def visit_FunctionDef(self, node: ast.FunctionDef):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PythonASTParser.visit_AsyncFunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1931-1943](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1931-L1943)

**Signature:**

```python
def visit_AsyncFunctionDef(self, node: ast.AsyncFunctionDef):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PythonASTRefactorer`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1946-1966](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1946-L1966)

**Declaration:**

```python
class PythonASTRefactorer(ast.NodeTransformer):
```

**Source docstring:**

```text
AST transformer to refactor function signatures across files.
```

### `PythonASTRefactorer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1948-1951](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1948-L1951)

**Signature:**

```python
def __init__(self, target_name: str, replacement_name: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PythonASTRefactorer.visit_FunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1953-1957](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1953-L1957)

**Signature:**

```python
def visit_FunctionDef(self, node: ast.FunctionDef):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PythonASTRefactorer.visit_Call`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1959-1966](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1959-L1966)

**Signature:**

```python
def visit_Call(self, node: ast.Call):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `KeyringSecretsEditor`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1971-1985](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1971-L1985)

**Declaration:**

```python
class KeyringSecretsEditor:
```

**Source docstring:**

```text
Provides secure editing, listing and deleting parameters of keyring passwords.
```

### `KeyringSecretsEditor.list_credentials`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1974-1985](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1974-L1985)

**Signature:**

```python
def list_credentials() -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `KeyringSecretsBackupManager`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:1988-2118](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1988-L2118)

**Declaration:**

```python
class KeyringSecretsBackupManager:
```

**Source docstring:**

```text
Backs up and restores credentials securely using PBKDF2-HMAC-SHA256 authenticated encryption.
```

### `KeyringSecretsBackupManager._derive_keys`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:1995-1998](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L1995-L1998)

**Signature:**

```python
def _derive_keys(cls, passphrase: str, salt: bytes) -> Tuple[bytes, bytes]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `KeyringSecretsBackupManager._keystream`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2001-2008](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2001-L2008)

**Signature:**

```python
def _keystream(cls, key: bytes, length: int) -> bytes:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `KeyringSecretsBackupManager.backup_credentials`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2011-2034](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2011-L2034)

**Signature:**

```python
def backup_credentials(cls, filepath: str, cipher_key: str) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `KeyringSecretsBackupManager._validate_credential_map`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2037-2057](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2037-L2057)

**Signature:**

```python
def _validate_credential_map(cls, creds: Any) -> Optional[Dict[str, str]]:
```

**Source docstring:**

```text
Validate backup credential schema strictly before touching OS keyring.
```

### `KeyringSecretsBackupManager.import_legacy_credentials`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2060-2083](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2060-L2083)

**Signature:**

```python
def import_legacy_credentials(cls, filepath: str, cipher_key: str) -> bool:
```

**Source docstring:**

```text
Import a legacy unauthenticated XOR backup after strict schema validation.
```

### `KeyringSecretsBackupManager.restore_credentials`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2086-2118](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2086-L2118)

**Signature:**

```python
def restore_credentials(cls, filepath: str, cipher_key: str, allow_legacy: bool = True) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WorkspaceDuplicityFinder`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:2123-2153](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2123-L2153)

**Declaration:**

```python
class WorkspaceDuplicityFinder:
```

**Source docstring:**

```text
Crawls codebase modules to find exact duplicate text fragments of specific lengths.
```

### `WorkspaceDuplicityFinder.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2125-2126](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2125-L2126)

**Signature:**

```python
def __init__(self, file_snippets: Dict[str, str]):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WorkspaceDuplicityFinder.find_duplicates`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2128-2153](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2128-L2153)

**Signature:**

```python
def find_duplicates(self, min_lines: int = 6) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MarkdownTextTagger`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:2160-2226](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2160-L2226)

**Declaration:**

```python
class MarkdownTextTagger:
```

**Source docstring:**

```text
Parses headings, lists, code fences, blockquotes, tables and formats Tkinter text blocks dynamically.
```

### `MarkdownTextTagger.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2162-2164](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2162-L2164)

**Signature:**

```python
def __init__(self, text_widget: tk.Text):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MarkdownTextTagger.setup_tags`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2166-2179](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2166-L2179)

**Signature:**

```python
def setup_tags(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MarkdownTextTagger.render_markdown`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2181-2226](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2181-L2226)

**Signature:**

```python
def render_markdown(self, markdown_text: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContextExportManager`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:2229-2624](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2229-L2624)

**Declaration:**

```python
class ContextExportManager:
```

**Source docstring:**

```text
Exports synthesized project context into specialized agent, architecture, and web targets.
```

### `ContextExportManager.generate_agents_blueprint`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2233-2260](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2233-L2260)

**Signature:**

```python
def generate_agents_blueprint(project_name: str, files_tree: str, snippets: Dict[str, str], extra_rules: str = '') -> str:
```

**Source docstring:**

```text
Generates comprehensive AGENTS.md / CLAUDE.md instruction blueprint.
```

### `ContextExportManager.generate_offline_architecture_blueprint`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2263-2427](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2263-L2427)

**Signature:**

```python
def generate_offline_architecture_blueprint(project_name: str, files: List[str], deps: Dict[str, List[str]], snippets: Optional[Dict[str, str]] = None) -> str:
```

**Source docstring:**

```text
Generates an intelligent, tailored ARCHITECTURE.md using AST & filesystem analysis.

        Categorizes the actual codebase into physical & logical layers (Entrypoints,
        Presentation, Services/APIs, Core Domain Engine, Storage/Security, Utilities, Tests),
        extracts exported classes & functions, and builds a comprehensive Mermaid topology diagram.

```

### `ContextExportManager.generate_architecture_blueprint`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2431-2527](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2431-L2527)

**Signature:**

```python
def generate_architecture_blueprint(project_name: str, files: List[str], deps: Dict[str, List[str]], snippets: Optional[Dict[str, str]] = None, use_ai: bool = False, provider: Optional[BaseProvider] = None, api_base: str = '', api_key: str = '', model: str = '', progress_cb: Optional[Callable] = None) -> str:
```

**Source docstring:**

```text
Generates ARCHITECTURE.md with Mermaid diagrams and module specs.

        Supports live 3rd-party AI synthesis (NVIDIA NIM, OpenAI, Gemini, Anthropic, OpenRouter,
        or Local Ollama) and falls back locally to the AST architecture engine on missing
        credentials or provider errors without silent cloud retries.

```

### `ContextExportManager.generate_repo_map`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2530-2538](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2530-L2538)

**Signature:**

```python
def generate_repo_map(project_name: str, files: List[str], snippets: Dict[str, str]) -> str:
```

**Source docstring:**

```text
Generates compact REPO_MAP.txt token map for chat prompts.
```

### `ContextExportManager.generate_styled_html`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2541-2621](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2541-L2621)

**Signature:**

```python
def generate_styled_html(project_name: str, markdown_content: str) -> str:
```

**Source docstring:**

```text
Generates standalone responsive Cyberpunk styled HTML document.
```

### `WorkspacePresetManager`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:2634-2661](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2634-L2661)

**Declaration:**

```python
class WorkspacePresetManager:
```

**Source docstring:**

```text
Presets manager to automatically apply filter templates to codebase scanners.
```

### `ProfileImporterExporter`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:2664-2686](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2664-L2686)

**Declaration:**

```python
class ProfileImporterExporter:
```

**Source docstring:**

```text
Handles JSON-based profile backup, imports and exports.
```

### `ProfileImporterExporter.export_profile`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2667-2674](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2667-L2674)

**Signature:**

```python
def export_profile(profile_data: Dict[str, Any], filepath: str) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ProfileImporterExporter.import_profile`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2677-2686](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2677-L2686)

**Signature:**

```python
def import_profile(filepath: str) -> Optional[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TemplateEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:2702-2729](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2702-L2729)

**Declaration:**

```python
class TemplateEngine:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TemplateEngine.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2703-2704](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2703-L2704)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TemplateEngine.get_default_template`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2706-2723](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2706-L2723)

**Signature:**

```python
def get_default_template(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TemplateEngine.render`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2725-2729](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2725-L2729)

**Signature:**

```python
def render(self, variables: Dict[str, str]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `count_tokens_precise`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:2735-2737](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2735-L2737)

**Signature:**

```python
def count_tokens_precise(text: str, model_name: str = 'gpt-4o') -> int:
```

**Source docstring:**

```text
Count exact tokens using cached local tiktoken BPE encodings with char//4 fallback.
```

### `get_budgeted_snippets`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:2740-2754](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2740-L2754)

**Signature:**

```python
def get_budgeted_snippets(selected_files: List[str], file_snippets: Dict[str, str]) -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContextGenerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:2757-2839](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2757-L2839)

**Declaration:**

```python
class ContextGenerator:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContextGenerator.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2758-2759](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2758-L2759)

**Signature:**

```python
def __init__(self, cancel_event: Optional[threading.Event] = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContextGenerator.generate_readme`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:2761-2839](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2761-L2839)

**Signature:**

```python
def generate_readme(self, api_base: str, api_key: str, headers: Dict[str, str], model: str, messages: List[Dict[str, str]], progress_cb: Optional[Callable] = None, provider: Optional[BaseProvider] = None, timeout: int = 40) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `generate_offline_context`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:2842-3028](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L2842-L3028)

**Signature:**

```python
def generate_offline_context(project_dir: str, selected_files: List[str], file_snippets: Dict[str, str], cache_aligned: bool = False) -> str:
```

**Source docstring:**

```text
Generates an enterprise-grade hierarchical T-Zero context tree offline without API call.

    Adheres strictly to the T-Zero 4-Tier Context Architecture (T-1 to T-4)
    and enforces T-001 through T-004 Algorithm Specifications.
    100% Free, local, instant, and zero-leak security.

```

### `GitCommitGraphCanvas`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3033-3064](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3033-L3064)

**Declaration:**

```python
class GitCommitGraphCanvas(tk.Canvas):
```

**Source docstring:**

```text
Draws a beautiful custom commit nodes history tree graph chronologically.
```

### `GitCommitGraphCanvas.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3035-3038](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3035-L3038)

**Signature:**

```python
def __init__(self, parent, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GitCommitGraphCanvas.draw_graph`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3040-3064](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3040-L3064)

**Signature:**

```python
def draw_graph(self, commits_count: int):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `apply_modern_hover`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:3069-3090](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3069-L3090)

**Signature:**

```python
def apply_modern_hover(btn: tk.Button, normal_bg = None, hover_bg = None, normal_fg = None, hover_fg = None):
```

**Source docstring:**

```text
Enriches a Tkinter button with smooth, glowing interactive hover transitions.
```

### `apply_modern_hover.on_enter`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:3076-3080](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3076-L3080)

**Signature:**

```python
def on_enter(e):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `apply_modern_hover.on_leave`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:3082-3086](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3082-L3086)

**Signature:**

```python
def on_leave(e):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `apply_entry_focus_glow`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:3093-3112](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3093-L3112)

**Signature:**

```python
def apply_entry_focus_glow(entry: tk.Entry, normal_border = None, focus_border = None):
```

**Source docstring:**

```text
Adds a glowing neon accent border when an Entry field is focused.
```

### `apply_entry_focus_glow.on_focus_in`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:3098-3102](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3098-L3102)

**Signature:**

```python
def on_focus_in(e):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `apply_entry_focus_glow.on_focus_out`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:3104-3108](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3104-L3108)

**Signature:**

```python
def on_focus_out(e):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GlassCard`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3115-3124](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3115-L3124)

**Declaration:**

```python
class GlassCard(tk.Frame):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GlassCard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3116-3124](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3116-L3124)

**Signature:**

```python
def __init__(self, parent, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `create_rounded_rect`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:3127-3153](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3127-L3153)

**Signature:**

```python
def create_rounded_rect(canvas, x1, y1, x2, y2, radius = 16, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LuxuryCard`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3156-3189](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3156-L3189)

**Declaration:**

```python
class LuxuryCard(tk.Canvas):
```

**Source docstring:**

```text
Executive SaaS rounded card with antialiased borders, soft depth shadow, and inner container frame.
```

### `LuxuryCard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3158-3169](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3158-L3169)

**Signature:**

```python
def __init__(self, parent, radius: int = 16, bg_color: Optional[str] = None, border_color: Optional[str] = None, padding: int = 10, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LuxuryCard.card_bg`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3172-3173](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3172-L3173)

**Signature:**

```python
def card_bg(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LuxuryCard.border_color`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3176-3177](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3176-L3177)

**Signature:**

```python
def border_color(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LuxuryCard._on_resize`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3179-3189](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3179-L3189)

**Signature:**

```python
def _on_resize(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CanvasPillButton`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3192-3272](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3192-L3272)

**Declaration:**

```python
class CanvasPillButton(tk.Canvas):
```

**Source docstring:**

```text
Ultra-luxury rounded pill button with smooth hover glow and click displacement.
```

### `CanvasPillButton.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3194-3211](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3194-L3211)

**Signature:**

```python
def __init__(self, parent, text: str = 'Button', command: Optional[Callable] = None, bg_color: Optional[str] = None, hover_color: Optional[str] = None, text_color: Optional[str] = None, font: Tuple = ('Segoe UI', 9, 'bold'), height: int = 36, radius: int = 18, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CanvasPillButton.normal_bg`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3214-3215](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3214-L3215)

**Signature:**

```python
def normal_bg(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CanvasPillButton.hover_bg`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3218-3219](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3218-L3219)

**Signature:**

```python
def hover_bg(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CanvasPillButton.fg_color`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3222-3223](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3222-L3223)

**Signature:**

```python
def fg_color(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CanvasPillButton.set_text`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3225-3227](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3225-L3227)

**Signature:**

```python
def set_text(self, new_text: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CanvasPillButton._redraw`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3229-3240](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3229-L3240)

**Signature:**

```python
def _redraw(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CanvasPillButton._on_enter`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3242-3247](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3242-L3247)

**Signature:**

```python
def _on_enter(self, e):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CanvasPillButton._on_leave`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3249-3251](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3249-L3251)

**Signature:**

```python
def _on_leave(self, e):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CanvasPillButton._on_click`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3253-3258](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3253-L3258)

**Signature:**

```python
def _on_click(self, e):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CanvasPillButton.config`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3260-3270](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3260-L3270)

**Signature:**

```python
def config(self, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `KPICard`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3275-3304](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3275-L3304)

**Declaration:**

```python
class KPICard(LuxuryCard):
```

**Source docstring:**

```text
Executive KPI card showing primary upward metric and secondary compression delta.
```

### `KPICard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3277-3297](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3277-L3297)

**Signature:**

```python
def __init__(self, parent, title = 'AST & Token Spend', primary_val = '↑ 1,974', primary_sub = 'Processed AST Nodes & Directives', secondary_val = '↓ 287', secondary_sub = 'Compressed Prompt Token Volume', **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `KPICard.update_metrics`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3299-3304](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3299-L3304)

**Signature:**

```python
def update_metrics(self, primary_val: str, secondary_val: str):
```

**Source docstring:**

```text
Update live metrics for primary and secondary indicators.
```

### `ScrollableGlassPanel`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3306-3330](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3306-L3330)

**Declaration:**

```python
class ScrollableGlassPanel(tk.Frame):
```

**Source docstring:**

```text
Smooth scrollable container for dashboard analytics and charts.
```

### `ScrollableGlassPanel.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3308-3330](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3308-L3330)

**Signature:**

```python
def __init__(self, parent, bg_color = None, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ScrollableGlassPanel.__init__._on_mousewheel`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:3323-3327](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3323-L3327)

**Signature:**

```python
def _on_mousewheel(event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MiniCalendarCard`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3333-3359](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3333-L3359)

**Declaration:**

```python
class MiniCalendarCard(LuxuryCard):
```

**Source docstring:**

```text
Mini executive activity calendar card with active audit date rings.
```

### `MiniCalendarCard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3335-3359](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3335-L3359)

**Signature:**

```python
def __init__(self, parent, month_title = 'Nov 2026', active_days = (14, 25, 28), **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CircularGaugeCard`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3362-3395](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3362-L3395)

**Declaration:**

```python
class CircularGaugeCard(LuxuryCard):
```

**Source docstring:**

```text
Circular donut gauge card with percentage arc and quick action pill button.
```

### `CircularGaugeCard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3364-3384](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3364-L3384)

**Signature:**

```python
def __init__(self, parent, title = 'Optimization Score', subtitle = 'T-Zero context efficiency', percentage = 75, action_text = '⚡ QUICK OPTIMIZE', action_cmd = None, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CircularGaugeCard._draw_gauge`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3386-3391](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3386-L3391)

**Signature:**

```python
def _draw_gauge(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CircularGaugeCard.set_percentage`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3393-3395](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3393-L3395)

**Signature:**

```python
def set_percentage(self, val: int):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WaveSplineChart`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3398-3446](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3398-L3446)

**Declaration:**

```python
class WaveSplineChart(LuxuryCard):
```

**Source docstring:**

```text
Smooth dual-wave spline chart with pastel area gradient fills.
```

### `WaveSplineChart.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3400-3407](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3400-L3407)

**Signature:**

```python
def __init__(self, parent, title = 'AST Token Frequency', **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WaveSplineChart._start_anim`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3409-3413](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3409-L3413)

**Signature:**

```python
def _start_anim(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WaveSplineChart._animate`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3415-3422](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3415-L3422)

**Signature:**

```python
def _animate(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WaveSplineChart._draw_spline`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3424-3446](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3424-L3446)

**Signature:**

```python
def _draw_spline(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WideSplineChartCard`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3449-3511](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3449-L3511)

**Declaration:**

```python
class WideSplineChartCard(LuxuryCard):
```

**Source docstring:**

```text
Wide executive Bézier spline chart showing AST vs Compressed token consumption trend.
```

### `WideSplineChartCard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3451-3463](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3451-L3463)

**Signature:**

```python
def __init__(self, parent, title = 'Model Token Consumption Trend', **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WideSplineChartCard._start_anim`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3465-3469](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3465-L3469)

**Signature:**

```python
def _start_anim(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WideSplineChartCard._animate`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3471-3483](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3471-L3483)

**Signature:**

```python
def _animate(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WideSplineChartCard._draw`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3485-3511](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3485-L3511)

**Signature:**

```python
def _draw(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MonthlyStackedBarCard`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3514-3554](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3514-L3554)

**Declaration:**

```python
class MonthlyStackedBarCard(LuxuryCard):
```

**Source docstring:**

```text
Horizontal stacked bar chart for monthly token reduction stats.
```

### `MonthlyStackedBarCard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3516-3523](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3516-L3523)

**Signature:**

```python
def __init__(self, parent, title = 'Monthly Token Savings', **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MonthlyStackedBarCard._start_anim`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3525-3529](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3525-L3529)

**Signature:**

```python
def _start_anim(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MonthlyStackedBarCard._animate`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3531-3538](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3531-L3538)

**Signature:**

```python
def _animate(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MonthlyStackedBarCard._draw`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3540-3554](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3540-L3554)

**Signature:**

```python
def _draw(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GroupedVerticalBarCard`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3557-3597](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3557-L3597)

**Declaration:**

```python
class GroupedVerticalBarCard(LuxuryCard):
```

**Source docstring:**

```text
Grouped dual-color vertical bar chart for daily token and audit activity.
```

### `GroupedVerticalBarCard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3559-3566](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3559-L3566)

**Signature:**

```python
def __init__(self, parent, title = 'Daily Activity & Audits', **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GroupedVerticalBarCard._start_anim`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3568-3572](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3568-L3572)

**Signature:**

```python
def _start_anim(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GroupedVerticalBarCard._animate`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3574-3581](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3574-L3581)

**Signature:**

```python
def _animate(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GroupedVerticalBarCard._draw`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3583-3597](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3583-L3597)

**Signature:**

```python
def _draw(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SecurityHubCard`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3605-3617](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3605-L3617)

**Declaration:**

```python
class SecurityHubCard(LuxuryCard):
```

**Source docstring:**

```text
Siber Akademi security badge & quick audit / Anti-REA launcher card.
```

### `SecurityHubCard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3607-3617](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3607-L3617)

**Signature:**

```python
def __init__(self, parent, action_cmd = None, armor_cmd = None, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GlowingStatusDot`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3619-3641](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3619-L3641)

**Declaration:**

```python
class GlowingStatusDot(tk.Canvas):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GlowingStatusDot.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3620-3625](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3620-L3625)

**Signature:**

```python
def __init__(self, parent, size: int = 16, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GlowingStatusDot.set_status`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3627-3641](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3627-L3641)

**Signature:**

```python
def set_status(self, status: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StarfieldCanvas`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3644-3777](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3644-L3777)

**Declaration:**

```python
class StarfieldCanvas(tk.Canvas):
```

**Source docstring:**

```text
Dynamic animated background canvas supporting Stars Warp, Matrix Digital Rain, Cyber Grid, and Solid modes.
```

### `StarfieldCanvas.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3646-3659](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3646-L3659)

**Signature:**

```python
def __init__(self, parent, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StarfieldCanvas.destroy`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3661-3663](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3661-L3663)

**Signature:**

```python
def destroy(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StarfieldCanvas.cycle_mode`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3666-3676](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3666-L3676)

**Signature:**

```python
def cycle_mode(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StarfieldCanvas.on_resize`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3678-3682](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3678-L3682)

**Signature:**

```python
def on_resize(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StarfieldCanvas.rebuild_stars`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3684-3695](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3684-L3695)

**Signature:**

```python
def rebuild_stars(self, w: int, h: int):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StarfieldCanvas.rebuild_matrix`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3697-3709](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3697-L3709)

**Signature:**

```python
def rebuild_matrix(self, w: int, h: int):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StarfieldCanvas.draw`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3711-3754](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3711-L3754)

**Signature:**

```python
def draw(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StarfieldCanvas.animate`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3756-3777](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3756-L3777)

**Signature:**

```python
def animate(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:3780-4339](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3780-L4339)

**Declaration:**

```python
class NodeGraphCanvas(tk.Canvas):
```

**Source docstring:**

```text
Next-Generation Interactive AST Topology & Code Architecture Canvas.

    Features:
    - Interactive Smooth Zoom (Mousewheel, +/- buttons, scale factor 0.15x to 5.0x)
    - Full Canvas Panning (Right-click drag, Middle-click drag, or click-drag on canvas background)
    - Individual Node Drag & Drop (Click and drag any node to custom position)
    - Collision Avoidance Force Relaxation: Iterative physics pass preventing label overlap
    - Clean Hierarchical Multi-Orbit Layout: Core Workspace -> Directory Rings -> Satellite File Orbits
    - Floating Glassmorphism Toolbar: Zoom in (+), Zoom out (-), Reset (100%), Fit to View (⛶), Fullscreen Toggle (⤢)
    - File Type Color Coding & Badges with icons (.py, .ts, .rs, .go, .json, .html, etc.)
    - Dynamic Hover Glow & Connected Link Highlighting
    - Interactive Node Inspector HUD in bottom-left corner

```

### `NodeGraphCanvas.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3794-3832](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3794-L3832)

**Signature:**

```python
def __init__(self, parent, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.to_screen`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3834-3835](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3834-L3835)

**Signature:**

```python
def to_screen(self, wx: float, wy: float) -> Tuple[float, float]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.to_world`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3837-3839](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3837-L3839)

**Signature:**

```python
def to_world(self, sx: float, sy: float) -> Tuple[float, float]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.zoom`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3841-3853](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3841-L3853)

**Signature:**

```python
def zoom(self, factor: float, cx: Optional[float] = None, cy: Optional[float] = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.reset_view`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3855-3861](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3855-L3861)

**Signature:**

```python
def reset_view(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.fit_to_view`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3863-3889](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3863-L3889)

**Signature:**

```python
def fit_to_view(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.on_resize`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3891-3895](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3891-L3895)

**Signature:**

```python
def on_resize(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.get_file_color`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3897-3907](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3897-L3907)

**Signature:**

```python
def get_file_color(self, name: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.get_file_icon`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3909-3923](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3909-L3923)

**Signature:**

```python
def get_file_icon(self, name: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.resolve_collisions`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3925-3953](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3925-L3953)

**Signature:**

```python
def resolve_collisions(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.set_data`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:3955-4055](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L3955-L4055)

**Signature:**

```python
def set_data(self, files: List[str]):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.draw`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4057-4201](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4057-L4201)

**Signature:**

```python
def draw(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.btn_zoom_in`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4203-4204](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4203-L4204)

**Signature:**

```python
def btn_zoom_in(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.btn_zoom_out`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4206-4207](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4206-L4207)

**Signature:**

```python
def btn_zoom_out(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.btn_reset`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4209-4210](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4209-L4210)

**Signature:**

```python
def btn_reset(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.btn_fit`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4212-4213](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4212-L4213)

**Signature:**

```python
def btn_fit(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.btn_toggle_fullscreen`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4215-4221](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4215-L4221)

**Signature:**

```python
def btn_toggle_fullscreen(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.on_mouse_down`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4223-4251](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4223-L4251)

**Signature:**

```python
def on_mouse_down(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.on_mouse_drag`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4253-4266](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4253-L4266)

**Signature:**

```python
def on_mouse_drag(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.on_mouse_up`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4268-4270](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4268-L4270)

**Signature:**

```python
def on_mouse_up(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.on_right_down`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4272-4275](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4272-L4275)

**Signature:**

```python
def on_right_down(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.on_right_drag`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4277-4285](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4277-L4285)

**Signature:**

```python
def on_right_drag(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.on_right_up`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4287-4288](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4287-L4288)

**Signature:**

```python
def on_right_up(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.on_mousewheel`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4290-4293](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4290-L4293)

**Signature:**

```python
def on_mousewheel(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.on_motion`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4295-4326](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4295-L4326)

**Signature:**

```python
def on_motion(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NodeGraphCanvas.on_double_click`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4328-4339](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4328-L4339)

**Signature:**

```python
def on_double_click(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PerformanceChartCanvas`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:4343-4385](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4343-L4385)

**Declaration:**

```python
class PerformanceChartCanvas(tk.Canvas):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PerformanceChartCanvas.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4344-4350](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4344-L4350)

**Signature:**

```python
def __init__(self, parent, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PerformanceChartCanvas.update_values`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4352-4359](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4352-L4359)

**Signature:**

```python
def update_values(self, cpu: float, memory: float):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PerformanceChartCanvas.draw`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4361-4385](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4361-L4385)

**Signature:**

```python
def draw(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenDonutChartCanvas`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:4388-4419](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4388-L4419)

**Declaration:**

```python
class TokenDonutChartCanvas(tk.Canvas):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenDonutChartCanvas.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4389-4394](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4389-L4394)

**Signature:**

```python
def __init__(self, parent, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenDonutChartCanvas.set_budget`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4396-4400](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4396-L4400)

**Signature:**

```python
def set_budget(self, used: int, limit: int = 60000):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenDonutChartCanvas.draw`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4402-4419](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4402-L4419)

**Signature:**

```python
def draw(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AdvancedTokenDistributionChart`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:4422-4482](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4422-L4482)

**Declaration:**

```python
class AdvancedTokenDistributionChart(tk.Canvas):
```

**Source docstring:**

```text
Custom language token distribution stats visualizer chart widget.
```

### `AdvancedTokenDistributionChart.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4424-4428](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4424-L4428)

**Signature:**

```python
def __init__(self, parent, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AdvancedTokenDistributionChart.set_stats`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4430-4432](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4430-L4432)

**Signature:**

```python
def set_stats(self, stats: Dict[str, float]):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AdvancedTokenDistributionChart.draw`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4434-4482](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4434-L4482)

**Signature:**

```python
def draw(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CustomChangelogManager`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:4485-4557](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4485-L4557)

**Declaration:**

```python
class CustomChangelogManager:
```

**Source docstring:**

```text
Safely retrieves git log history and repository diffs asynchronously.
```

### `CustomChangelogManager.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4487-4488](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4487-L4488)

**Signature:**

```python
def __init__(self, target_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CustomChangelogManager.fetch_commits_async`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4490-4536](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4490-L4536)

**Signature:**

```python
def fetch_commits_async(self, callback: Callable) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CustomChangelogManager.fetch_commits_async.run_thread`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:4491-4534](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4491-L4534)

**Signature:**

```python
def run_thread():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CustomChangelogManager.get_git_diff_async`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4538-4557](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4538-L4557)

**Signature:**

```python
def get_git_diff_async(self, callback: Callable) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CustomChangelogManager.get_git_diff_async.run_thread`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:4539-4556](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4539-L4556)

**Signature:**

```python
def run_thread():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PygmentsHighlighter`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:4560-4597](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4560-L4597)

**Declaration:**

```python
class PygmentsHighlighter:
```

**Source docstring:**

```text
Helper lexer to colorize and tag text elements inside Tkinter widgets.
```

### `PygmentsHighlighter.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4562-4564](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4562-L4564)

**Signature:**

```python
def __init__(self, text_widget: tk.Text):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PygmentsHighlighter.setup_tags`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4566-4573](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4566-L4573)

**Signature:**

```python
def setup_tags(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PygmentsHighlighter.highlight_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4575-4597](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4575-L4597)

**Signature:**

```python
def highlight_code(self, code_str: str, lang: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `decide_startup_popup`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:4605-4637](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4605-L4637)

**Signature:**

```python
def decide_startup_popup(profile: Dict[str, Any], now_ts: Optional[float] = None) -> str:
```

**Source docstring:**

```text
Determine which startup modal ('star', 'sponsor', or 'none') to display.

    Rules:
    - Star prompt: only on the 1st launch and every 10th launch thereafter (1, 10, 20, ...),
      unless dismissed by the user.
    - Sponsor prompt: on every 5th launch (5, 15, 25, ...) OR once every 7 days of usage,
      unless dismissed by the user. Star takes priority on 1st and 10th launches so two
      modals never stack on the same startup.

```

### `AutoReadmeGUI`

**Kind:** Class<br>
**Source:** [tzero/tzero_v3.py:4640-8560](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4640-L8560)

**Declaration:**

```python
class AutoReadmeGUI:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4641-4719](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4641-L4719)

**Signature:**

```python
def __init__(self, root: tk.Tk):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._attach_tooltip`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4721-4767](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4721-L4767)

**Signature:**

```python
def _attach_tooltip(self, widget, text: str):
```

**Source docstring:**

```text
Attach a sleek floating English tooltip on mouse hover.
```

### `AutoReadmeGUI._attach_tooltip.show_tip`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:4727-4751](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4727-L4751)

**Signature:**

```python
def show_tip(_event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._attach_tooltip.hide_tip`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:4753-4760](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4753-L4760)

**Signature:**

```python
def hide_tip(_event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.safe_after`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4769-4776](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4769-L4776)

**Signature:**

```python
def safe_after(self, ms: int, func, *args):
```

**Source docstring:**

```text
Thread-safe and lifecycle-safe wrapper around root.after.
```

### `AutoReadmeGUI.setup_keyboard_shortcuts`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4778-4782](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4778-L4782)

**Signature:**

```python
def setup_keyboard_shortcuts(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.create_layout`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:4784-5028](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4784-L5028)

**Signature:**

```python
def create_layout(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.create_layout.on_enter`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:4830-4832](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4830-L4832)

**Signature:**

```python
def on_enter(e, b = btn, i = idx):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.create_layout.on_leave`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:4833-4835](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L4833-L4835)

**Signature:**

```python
def on_leave(e, b = btn, i = idx):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.toggle_console_drawer`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5030-5043](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5030-L5043)

**Signature:**

```python
def toggle_console_drawer(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.log`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5045-5055](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5045-L5055)

**Signature:**

```python
def log(self, text: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.cycle_fx_mode`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5057-5061](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5057-L5061)

**Signature:**

```python
def cycle_fx_mode(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.toggle_sfx`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5063-5070](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5063-L5070)

**Signature:**

```python
def toggle_sfx(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.show_toast`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5072-5089](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5072-L5089)

**Signature:**

```python
def show_toast(self, message: str, kind: str = 'info', duration_ms: int = 2500):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.show_toast.fade`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:5082-5086](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5082-L5086)

**Signature:**

```python
def fade():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_web_console`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5091-5104](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5091-L5104)

**Signature:**

```python
def open_web_console(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.run_quick_security_audit`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5106-5107](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5106-L5107)

**Signature:**

```python
def run_quick_security_audit(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.run_quick_anti_rea_armor`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5109-5124](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5109-L5124)

**Signature:**

```python
def run_quick_anti_rea_armor(self):
```

**Source docstring:**

```text
Executes 180-Tier Anti-REA Resistance audit & protection from GUI Security Hub.
```

### `AutoReadmeGUI.open_security_audit_dialog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5126-5362](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5126-L5362)

**Signature:**

```python
def open_security_audit_dialog(self, target_dir: Optional[str] = None):
```

**Source docstring:**

```text
Runs a complete T-Zero 4-Tier Security & AST Architecture Audit (T-001 to T-004)
        and displays an interactive luxury report dialog with filtering and export capabilities.
```

### `AutoReadmeGUI.open_security_audit_dialog.make_metric_card`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:5248-5256](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5248-L5256)

**Signature:**

```python
def make_metric_card(parent, col, title, status_text, is_clean, sub):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_security_audit_dialog.populate_tree`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:5288-5301](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5288-L5301)

**Signature:**

```python
def populate_tree(filter_rule: Optional[str] = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_security_audit_dialog.export_markdown_report`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:5321-5340](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5321-L5340)

**Signature:**

```python
def export_markdown_report():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_security_audit_dialog.copy_report`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:5342-5346](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5342-L5346)

**Signature:**

```python
def copy_report():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_security_audit_dialog.save_report`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:5348-5358](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5348-L5358)

**Signature:**

```python
def save_report():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_theme_selector`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5364-5402](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5364-L5402)

**Signature:**

```python
def open_theme_selector(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_custom_color_picker`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5404-5412](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5404-L5412)

**Signature:**

```python
def open_custom_color_picker(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.apply_new_theme`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5414-5422](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5414-L5422)

**Signature:**

```python
def apply_new_theme(self, name: str, dialog: tk.Toplevel):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._rebuild_layout_for_theme`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5424-5479](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5424-L5479)

**Signature:**

```python
def _rebuild_layout_for_theme(self, theme_name: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.switch_tab`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5481-5512](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5481-L5512)

**Signature:**

```python
def switch_tab(self, idx: int):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._on_header_search_focus`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5514-5519](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5514-L5519)

**Signature:**

```python
def _on_header_search_focus(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._on_header_search_blur`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5521-5524](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5521-L5524)

**Signature:**

```python
def _on_header_search_blur(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._on_header_search_keyrelease`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5526-5530](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5526-L5530)

**Signature:**

```python
def _on_header_search_keyrelease(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_global_search`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5532-5536](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5532-L5536)

**Signature:**

```python
def open_global_search(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._submit_header_search`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5538-5550](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5538-L5550)

**Signature:**

```python
def _submit_header_search(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.toggle_quick_theme`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5552-5560](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5552-L5560)

**Signature:**

```python
def toggle_quick_theme(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.quick_optimize_action`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5562-5570](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5562-L5570)

**Signature:**

```python
def quick_optimize_action(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.toggle_language`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5572-5606](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5572-L5606)

**Signature:**

```python
def toggle_language(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.setup_tab_setup`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5609-5712](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5609-L5712)

**Signature:**

```python
def setup_tab_setup(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.setup_tab_settings`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5715-5885](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5715-L5885)

**Signature:**

```python
def setup_tab_settings(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_keyring_backup_dialog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5887-5931](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5887-L5931)

**Signature:**

```python
def open_keyring_backup_dialog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_keyring_backup_dialog.run_backup`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:5904-5914](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5904-L5914)

**Signature:**

```python
def run_backup():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_keyring_backup_dialog.run_restore`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:5916-5926](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5916-L5926)

**Signature:**

```python
def run_restore():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_global_config_editor`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5933-5967](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5933-L5967)

**Signature:**

```python
def open_global_config_editor(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_global_config_editor.save`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:5954-5965](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5954-L5965)

**Signature:**

```python
def save():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_keyring_editor_dialog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:5969-6011](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5969-L6011)

**Signature:**

```python
def open_keyring_editor_dialog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_keyring_editor_dialog.refresh_secrets_tree`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:5987-5992](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5987-L5992)

**Signature:**

```python
def refresh_secrets_tree():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_keyring_editor_dialog.delete_secret`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:5999-6009](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L5999-L6009)

**Signature:**

```python
def delete_secret():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.apply_scan_preset`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6013-6023](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6013-L6023)

**Signature:**

```python
def apply_scan_preset(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.import_profile_json`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6025-6039](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6025-L6039)

**Signature:**

```python
def import_profile_json(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.export_profile_json`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6041-6050](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6041-L6050)

**Signature:**

```python
def export_profile_json(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_ignored_folders_dialog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6052-6099](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6052-L6099)

**Signature:**

```python
def open_ignored_folders_dialog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_ignored_folders_dialog.add`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:6079-6085](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6079-L6085)

**Signature:**

```python
def add():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_ignored_folders_dialog.delete`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:6087-6093](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6087-L6093)

**Signature:**

```python
def delete():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.refresh_profile_listbox`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6101-6105](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6101-L6105)

**Signature:**

```python
def refresh_profile_listbox(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.create_new_profile_modal`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6107-6130](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6107-L6130)

**Signature:**

```python
def create_new_profile_modal(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.create_new_profile_modal.save`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:6122-6128](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6122-L6128)

**Signature:**

```python
def save():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.delete_selected_profile`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6132-6142](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6132-L6142)

**Signature:**

```python
def delete_selected_profile(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.activate_selected_profile`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6144-6152](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6144-L6152)

**Signature:**

```python
def activate_selected_profile(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_provider_select`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6154-6169](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6154-L6169)

**Signature:**

```python
def on_provider_select(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.ping_endpoint`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6171-6236](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6171-L6236)

**Signature:**

```python
def ping_endpoint(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.ping_endpoint.run`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:6182-6235](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6182-L6235)

**Signature:**

```python
def run():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.browse_dir`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6238-6242](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6238-L6242)

**Signature:**

```python
def browse_dir(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.update_star_velocity`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6244-6248](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6244-L6248)

**Signature:**

```python
def update_star_velocity(self, val):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.run_scanner`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6250-6272](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6250-L6272)

**Signature:**

```python
def run_scanner(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.run_scanner.run_thread`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:6264-6271](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6264-L6271)

**Signature:**

```python
def run_thread():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_scan_finish`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6274-6299](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6274-L6299)

**Signature:**

```python
def on_scan_finish(self, files, sizes, snippets):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.load_saved_credentials`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6301-6308](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6301-L6308)

**Signature:**

```python
def load_saved_credentials(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.show_shortcuts_modal`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6310-6335](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6310-L6335)

**Signature:**

```python
def show_shortcuts_modal(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.show_crypto_support_modal`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6337-6465](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6337-L6465)

**Signature:**

```python
def show_crypto_support_modal(self, periodic: bool = False):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.show_crypto_support_modal.copy_addr`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:6412-6419](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6412-L6419)

**Signature:**

```python
def copy_addr(val, label):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.show_crypto_support_modal.on_dismiss_sponsor`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:6453-6460](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6453-L6460)

**Signature:**

```python
def on_dismiss_sponsor():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.check_and_show_startup_popups`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6467-6479](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6467-L6479)

**Signature:**

```python
def check_and_show_startup_popups(self):
```

**Source docstring:**

```text
Show Star popup on 1st & every 10th launch, and Sponsor popup every 5th launch or weekly.
```

### `AutoReadmeGUI.open_star_action`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6481-6492](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6481-L6492)

**Signature:**

```python
def open_star_action(self):
```

**Source docstring:**

```text
Opens GitHub repository directly and shows thank-you toast.
```

### `AutoReadmeGUI.check_and_show_star_welcome_popup`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6494-6682](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6494-L6682)

**Signature:**

```python
def check_and_show_star_welcome_popup(self):
```

**Source docstring:**

```text
Displays a high-impact, sleek GitHub Star goal popup on startup.
```

### `AutoReadmeGUI.check_and_show_star_welcome_popup._build_star_msg`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:6582-6598](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6582-L6598)

**Signature:**

```python
def _build_star_msg(cur_s: int, tgt_s: int) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.check_and_show_star_welcome_popup.on_star_click`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:6621-6633](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6621-L6633)

**Signature:**

```python
def on_star_click():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.check_and_show_star_welcome_popup.on_dismiss`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:6653-6660](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6653-L6660)

**Signature:**

```python
def on_dismiss():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.setup_tab_selector`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6685-6802](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6685-L6802)

**Signature:**

```python
def setup_tab_selector(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_ast_refactor_dialog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6804-6859](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6804-L6859)

**Signature:**

```python
def open_ast_refactor_dialog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_ast_refactor_dialog.run_refactor`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:6827-6857](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6827-L6857)

**Signature:**

```python
def run_refactor():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_tree_double_click`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6861-6920](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6861-L6920)

**Signature:**

```python
def on_tree_double_click(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.run_duplicity_finder`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6922-6966](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6922-L6966)

**Signature:**

```python
def run_duplicity_finder(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.run_static_code_audit`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6968-6970](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6968-L6970)

**Signature:**

```python
def run_static_code_audit(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_search_replace_dialog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:6972-7070](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L6972-L7070)

**Signature:**

```python
def open_search_replace_dialog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_search_replace_dialog.find_matches`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7006-7038](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7006-L7038)

**Signature:**

```python
def find_matches():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_search_replace_dialog.execute_replace`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7040-7064](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7040-L7064)

**Signature:**

```python
def execute_replace():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_extensions_filter_dialog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7072-7121](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7072-L7121)

**Signature:**

```python
def open_extensions_filter_dialog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_extensions_filter_dialog.add`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7099-7107](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7099-L7107)

**Signature:**

```python
def add():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_extensions_filter_dialog.delete`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7109-7115](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7109-L7115)

**Signature:**

```python
def delete():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.filter_files_tree`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7123-7155](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7123-L7155)

**Signature:**

```python
def filter_files_tree(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_file_select_changed`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7157-7184](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7157-L7184)

**Signature:**

```python
def on_file_select_changed(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.save_edited_file_content`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7186-7208](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7186-L7208)

**Signature:**

```python
def save_edited_file_content(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.apply_smart_selection_heuristic`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7210-7217](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7210-L7217)

**Signature:**

```python
def apply_smart_selection_heuristic(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.rebuild_selector_tree`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7219-7246](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7219-L7246)

**Signature:**

```python
def rebuild_selector_tree(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._update_tree_empty_state`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7248-7266](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7248-L7266)

**Signature:**

```python
def _update_tree_empty_state(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.update_selector_stats`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7268-7278](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7268-L7278)

**Signature:**

```python
def update_selector_stats(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.set_filter_preset`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7280-7294](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7280-L7294)

**Signature:**

```python
def set_filter_preset(self, preset: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.invert_file_selection`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7296-7302](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7296-L7302)

**Signature:**

```python
def invert_file_selection(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.toggle_tree_check`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7304-7320](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7304-L7320)

**Signature:**

```python
def toggle_tree_check(self, node_id, force_state = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.update_parent_states`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7322-7347](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7322-L7347)

**Signature:**

```python
def update_parent_states(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.update_parent_states.check_node`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7323-7344](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7323-L7344)

**Signature:**

```python
def check_node(node_id):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_tree_click`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7349-7357](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7349-L7357)

**Signature:**

```python
def on_tree_click(self, event):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.check_all`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7359-7364](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7359-L7364)

**Signature:**

```python
def check_all(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.uncheck_all`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7366-7371](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7366-L7371)

**Signature:**

```python
def uncheck_all(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.update_stats`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7373-7374](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7373-L7374)

**Signature:**

```python
def update_stats(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.smart_select_action`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7376-7379](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7376-L7379)

**Signature:**

```python
def smart_select_action(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.setup_tab_changelog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7382-7471](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7382-L7471)

**Signature:**

```python
def setup_tab_changelog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_git_commit_dialog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7473-7526](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7473-L7526)

**Signature:**

```python
def open_git_commit_dialog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_git_commit_dialog.check_status`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7495-7504](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7495-L7504)

**Signature:**

```python
def check_status():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_git_commit_dialog.run_commit`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7508-7521](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7508-L7521)

**Signature:**

```python
def run_commit():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_create_branch_dialog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7528-7557](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7528-L7557)

**Signature:**

```python
def open_create_branch_dialog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.open_create_branch_dialog.save`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7546-7555](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7546-L7555)

**Signature:**

```python
def save():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.show_git_status_summary`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7559-7584](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7559-L7584)

**Signature:**

```python
def show_git_status_summary(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_branch_changed`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7586-7600](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7586-L7600)

**Signature:**

```python
def on_branch_changed(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_branch_changed.checkout`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7592-7599](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7592-L7599)

**Signature:**

```python
def checkout():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.sync_git_commits`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7602-7640](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7602-L7640)

**Signature:**

```python
def sync_git_commits(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.sync_git_commits.load_branches`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7613-7628](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7613-L7628)

**Signature:**

```python
def load_branches():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.sync_git_commits.on_commits_loaded`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7633-7638](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7633-L7638)

**Signature:**

```python
def on_commits_loaded(commits):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._render_commits_sync`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7642-7675](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7642-L7675)

**Signature:**

```python
def _render_commits_sync(self, commits):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.load_git_diff`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7677-7687](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7677-L7687)

**Signature:**

```python
def load_git_diff(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.load_git_diff.on_diff_loaded`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7684-7685](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7684-L7685)

**Signature:**

```python
def on_diff_loaded(diff_text):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._render_diff_sync`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7689-7701](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7689-L7701)

**Signature:**

```python
def _render_diff_sync(self, diff_text):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.add_manual_changelog`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7703-7709](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7703-L7709)

**Signature:**

```python
def add_manual_changelog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.update_changelog_listbox`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7711-7717](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7711-L7717)

**Signature:**

```python
def update_changelog_listbox(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.setup_tab_generate`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7720-7800](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7720-L7800)

**Signature:**

```python
def setup_tab_generate(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.update_rendered_markdown_panel`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7802-7804](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7802-L7804)

**Signature:**

```python
def update_rendered_markdown_panel(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.run_local_dry_run`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7806-7826](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7806-L7826)

**Signature:**

```python
def run_local_dry_run(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.start_generation`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7828-7847](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7828-L7847)

**Signature:**

```python
def start_generation(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.cancel_generation`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7849-7852](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7849-L7852)

**Signature:**

```python
def cancel_generation(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.async_generate_payload`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7854-7966](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7854-L7966)

**Signature:**

```python
def async_generate_payload(self, url: str, key: str, selected_files: List[str]):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.async_generate_payload.update_prog`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:7913-7914](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7913-L7914)

**Signature:**

```python
def update_prog(val, msg):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._update_prog_sync`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7968-7971](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7968-L7971)

**Signature:**

```python
def _update_prog_sync(self, val, msg):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_gen_success`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7973-7982](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7973-L7982)

**Signature:**

```python
def on_gen_success(self, content):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_gen_cancelled`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7984-7990](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7984-L7990)

**Signature:**

```python
def on_gen_cancelled(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_gen_fail`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:7992-8004](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L7992-L8004)

**Signature:**

```python
def on_gen_fail(self, err):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.copy_clipboard`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8006-8013](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8006-L8013)

**Signature:**

```python
def copy_clipboard(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.save_readme`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8015-8033](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8015-L8033)

**Signature:**

```python
def save_readme(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.export_agents_md`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8035-8062](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8035-L8062)

**Signature:**

```python
def export_agents_md(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.export_architecture_md`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8064-8127](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8064-L8127)

**Signature:**

```python
def export_architecture_md(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.export_architecture_md.worker`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:8105-8125](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8105-L8125)

**Signature:**

```python
def worker():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._on_arch_export_done`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8129-8135](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8129-L8135)

**Signature:**

```python
def _on_arch_export_done(self, out_path: str, use_ai: bool):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._on_arch_export_error`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8137-8140](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8137-L8140)

**Signature:**

```python
def _on_arch_export_error(self, err_msg: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.export_repo_map`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8142-8173](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8142-L8173)

**Signature:**

```python
def export_repo_map(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.export_html_preview`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8175-8194](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8175-L8194)

**Signature:**

```python
def export_html_preview(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.setup_tab_template`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8197-8236](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8197-L8236)

**Signature:**

```python
def setup_tab_template(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.run_prompt_optimization_check`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8238-8269](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8238-L8269)

**Signature:**

```python
def run_prompt_optimization_check(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.update_prompt_playground_sandbox`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8271-8282](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8271-L8282)

**Signature:**

```python
def update_prompt_playground_sandbox(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.save_template`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8284-8287](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8284-L8287)

**Signature:**

```python
def save_template(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.reset_template`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8289-8293](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8289-L8293)

**Signature:**

```python
def reset_template(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.setup_tab_graph`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8296-8389](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8296-L8389)

**Signature:**

```python
def setup_tab_graph(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.setup_tab_graph._on_paned_config`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:8385-8387](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8385-L8387)

**Signature:**

```python
def _on_paned_config(event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._place_graph_sash`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8391-8400](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8391-L8400)

**Signature:**

```python
def _place_graph_sash(self, ratio: float = 0.65):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.toggle_graph_maximize`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8402-8419](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8402-L8419)

**Signature:**

```python
def toggle_graph_maximize(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.rebuild_file_type_matrix_table`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8421-8435](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8421-L8435)

**Signature:**

```python
def rebuild_file_type_matrix_table(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.update_lang_distribution_metrics`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8437-8444](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8437-L8444)

**Signature:**

```python
def update_lang_distribution_metrics(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.on_graph_tab_visible`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8446-8453](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8446-L8453)

**Signature:**

```python
def on_graph_tab_visible(self, event = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.rebuild_ast_outline_tree`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8455-8505](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8455-L8505)

**Signature:**

```python
def rebuild_ast_outline_tree(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.start_system_telemetry`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8507-8517](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8507-L8517)

**Signature:**

```python
def start_system_telemetry(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI.start_system_telemetry.telemetry`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:8508-8516](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8508-L8516)

**Signature:**

```python
def telemetry():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutoReadmeGUI._apply_live_community_stats`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8519-8549](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8519-L8549)

**Signature:**

```python
def _apply_live_community_stats(self, stats: Dict[str, Any]):
```

**Source docstring:**

```text
Apply live GitHub star and registry download counts to header & open dialog.
```

### `AutoReadmeGUI.start_community_stats_refresh`

**Kind:** Method<br>
**Source:** [tzero/tzero_v3.py:8551-8560](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8551-L8560)

**Signature:**

```python
def start_community_stats_refresh(self):
```

**Source docstring:**

```text
Fetch live GitHub star count and download stats asynchronously without blocking UI.
```

### `AutoReadmeGUI.start_community_stats_refresh._worker`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:8553-8559](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8553-L8559)

**Signature:**

```python
def _worker():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `launch_gui`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:8565-8651](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8565-L8651)

**Signature:**

```python
def launch_gui():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_scan_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:8654-8717](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8654-L8717)

**Signature:**

```python
def run_scan_cli(target_dir: str, output_format: str = 'text'):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_audit_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:8720-8807](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8720-L8807)

**Signature:**

```python
def run_audit_cli(target_dir: str, output_format: str = 'text'):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_pr_report_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:8810-8865](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8810-L8865)

**Signature:**

```python
def run_pr_report_cli(target_dir: str, base_ref: str = 'HEAD~1'):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_review_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:8868-9017](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L8868-L9017)

**Signature:**

```python
def run_review_cli(target_dir: str = '.', ref: str = 'auto') -> bool:
```

**Source docstring:**

```text
Autonomous Pre-Commit & Pull Request Reviewer.
    Inspects git diff (working tree or target ref), runs:
    1. Zero-Leak Security Audit on added lines.
    2. Pre-Flight Reality-Lock on added imports.
    3. Blast Radius impact analysis on modified symbols.
    Exits with code 0 if clean, or code 1 if critical violations found.

```

### `run_demo_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9020-9110](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9020-L9110)

**Signature:**

```python
def run_demo_cli():
```

**Source docstring:**

```text
Runs a 100ms instant live interactive demonstration of T-Zero core engines.
```

### `_context_output_path`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9113-9127](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9113-L9127)

**Signature:**

```python
def _context_output_path(target_dir: str, output_path: str, force: bool = False) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_write_context_output`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9130-9132](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9130-L9132)

**Signature:**

```python
def _write_context_output(output: str, content: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_dry_run_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9135-9153](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9135-L9153)

**Signature:**

```python
def run_dry_run_cli(target_dir: str, output_path: str, force: bool = False):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_tui_wizard`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9156-9213](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9156-L9213)

**Signature:**

```python
def run_tui_wizard(target_dir: str | None = None, output_path: str = 'README.md', force: bool = False):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_export_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9216-9256](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9216-L9256)

**Signature:**

```python
def run_export_cli(project_dir: str, export_type: str, out_file: str):
```

**Source docstring:**

```text
Generates specialized context documentation directly from the command line.
```

### `run_watch_mode`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9259-9338](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9259-L9338)

**Signature:**

```python
def run_watch_mode(target_dir: str = '.', interval: float = 1.0, once_test: bool = False) -> bool:
```

**Source docstring:**

```text
Continuous background AST context watcher.
    Monitors workspace files, re-indexes AST trees on file save,
    and updates .tzero/context.txt automatically for Cursor, Windsurf, and Claude.

```

### `run_watch_mode.get_file_mtimes`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:9280-9294](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9280-L9294)

**Signature:**

```python
def get_file_mtimes():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_watch_mode.reindex`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:9296-9310](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9296-L9310)

**Signature:**

```python
def reindex(changed_paths: Optional[List[str]] = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `print_viral_share_hub`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9341-9399](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9341-L9399)

**Signature:**

```python
def print_viral_share_hub(open_browser: bool = False):
```

**Source docstring:**

```text
Prints 1-click social share links for Twitter, Reddit, LinkedIn, Hacker News, WhatsApp, and GitHub.
```

### `print_viral_share_hub.sanitize_terminal_text`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9352-9353](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9352-L9353)

**Signature:**

```python
def sanitize_terminal_text(t):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `print_sponsor_hub`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9402-9462](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9402-L9462)

**Signature:**

```python
def print_sponsor_hub(open_browser: bool = False):
```

**Source docstring:**

```text
Prints 1-click Web3 and crypto donation deep links, addresses, and opens sponsor page.
```

### `print_sponsor_hub.sanitize_terminal_text`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9412-9413](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9412-L9413)

**Signature:**

```python
def sanitize_terminal_text(t):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_v3.py:9465-11077](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9465-L11077)

**Signature:**

```python
def main():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `main.print_master_tutorial`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:9834-9935](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9834-L9935)

**Signature:**

```python
def print_master_tutorial():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `main.print_quickstart_guide`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_v3.py:9937-9999](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_v3.py#L9937-L9999)

**Signature:**

```python
def print_quickstart_guide():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.
