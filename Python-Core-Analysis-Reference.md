# T-Zero Algorithm Python Analysis Reference
**Coverage:** 22 modules | 119 classes | 346 functions | 13822 source lines.


> Generated from the canonical Python package in the T-Zero Algorithm source tree.

**Scope:** Analysis, quality, policy, dependency, security, graph, contract, budget, and measurement modules. Source docstrings are not independent validation of their claims.
**License note:** Copied module-level `License: MIT` strings are source comments, not authoritative package licensing. The repository's current metadata declares `AGPL-3.0-only`; see its [LICENSE](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/LICENSE).

## How to read this reference

- Declarations are extracted from Python AST and linked to source line ranges.
- Signatures show parsed arguments and annotations. Defaults are quoted after personal-identifier, contact, and wallet redaction.
- Docstrings are source text, not independently verified promises; personal identifiers, contact details, and wallet-like values are redacted.
- Missing docstrings are explicitly marked. This catalog does not guess behavior.
- This is a symbol map, not a line-by-line rewrite of every function body; use the linked implementation to inspect control flow and side effects.

## `tzero/tzero_arch_test.py`

**Source:** [tzero/tzero_arch_test.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_arch_test.py#L1)<br>
**Source size:** 463 lines | 1 classes | 8 functions

**Module docstring:**

```text
T-Zero Automated Architecture Test Suite Generator & Validator.

Generates self-contained, zero-dependency `unittest` test suites from `tzero.rules.json`
enforcing layer boundaries, circular import prohibition, and zero-leak security
in standard CI/CD pipelines without external frameworks.

Author: [redacted] (Siber Akademi)
Part of T-Zero Context Architect v10.8.0 Master Edition.

```

### `_should_skip_dir`

**Kind:** Function<br>
**Source:** [tzero/tzero_arch_test.py:27-35](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_arch_test.py#L27-L35)

**Signature:**

```python
def _should_skip_dir(dir_name: str) -> bool:
```

**Source docstring:**

```text
Returns True if the directory should be skipped during AST analysis.
```

### `_extract_ast_imports`

**Kind:** Function<br>
**Source:** [tzero/tzero_arch_test.py:38-73](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_arch_test.py#L38-L73)

**Signature:**

```python
def _extract_ast_imports(filepath: str, rel_p: str, top_level_only: bool = False) -> Set[Tuple[str, int]]:
```

**Source docstring:**

```text
Extracts imported module names and their line numbers from a python file.
```

### `ArchitectureTestSuiteGenerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_arch_test.py:76-463](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_arch_test.py#L76-L463)

**Declaration:**

```python
class ArchitectureTestSuiteGenerator:
```

**Source docstring:**

```text
Generates and executes zero-dependency architectural guard test suites.
```

### `ArchitectureTestSuiteGenerator.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_arch_test.py:79-82](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_arch_test.py#L79-L82)

**Signature:**

```python
def __init__(self, project_dir: str = '.', rules_path: Optional[str] = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ArchitectureTestSuiteGenerator._load_rules`

**Kind:** Method<br>
**Source:** [tzero/tzero_arch_test.py:84-116](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_arch_test.py#L84-L116)

**Signature:**

```python
def _load_rules(self) -> Dict[str, Any]:
```

**Source docstring:**

```text
Loads rules from tzero.rules.json or returns sensible enterprise defaults.
```

### `ArchitectureTestSuiteGenerator.generate_test_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_arch_test.py:118-325](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_arch_test.py#L118-L325)

**Signature:**

```python
def generate_test_code(self) -> str:
```

**Source docstring:**

```text
Generates the full Python source code for the standalone architecture test suite.
```

### `ArchitectureTestSuiteGenerator.write_test_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_arch_test.py:327-338](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_arch_test.py#L327-L338)

**Signature:**

```python
def write_test_file(self, target_path: Optional[str] = None) -> str:
```

**Source docstring:**

```text
Writes the generated architecture test file to disk.
```

### `ArchitectureTestSuiteGenerator.run_live_audit`

**Kind:** Method<br>
**Source:** [tzero/tzero_arch_test.py:340-463](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_arch_test.py#L340-L463)

**Signature:**

```python
def run_live_audit(self) -> Dict[str, Any]:
```

**Source docstring:**

```text
Runs in-memory live validation of layer rules, circular imports, and zero-leak security.
```

### `ArchitectureTestSuiteGenerator.run_live_audit.dfs`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_arch_test.py:414-426](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_arch_test.py#L414-L426)

**Signature:**

```python
def dfs(node: str, path: List[str]):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_benchmark.py`

**Source:** [tzero/tzero_benchmark.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L1)<br>
**Source size:** 477 lines | 5 classes | 6 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Autonomous Benchmark & Performance Optimization Engine.
Developer: [redacted] (Siber Akademi)
Version: 12.3.4
License: MIT

Performs quantitative multi-model benchmarks comparing raw codebase context
against T-Zero AST-compressed representations across Claude 3.5 Sonnet, GPT-4o,
Gemini 1.5 Pro, and DeepSeek V3. Generates ANSI terminal views, JSON metrics,
Markdown summaries, and vector-animated macOS terminal recordings for READMEs.

```

### `TierMetric`

**Kind:** Class<br>
**Source:** [tzero/tzero_benchmark.py:26-32](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L26-L32)

**Declaration:**

```python
class TierMetric:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ModelBenchmarkItem`

**Kind:** Class<br>
**Source:** [tzero/tzero_benchmark.py:36-44](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L36-L44)

**Declaration:**

```python
class ModelBenchmarkItem:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BenchmarkReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_benchmark.py:48-64](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L48-L64)

**Declaration:**

```python
class BenchmarkReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroBenchmarkEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_benchmark.py:67-401](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L67-L401)

**Declaration:**

```python
class TZeroBenchmarkEngine:
```

**Source docstring:**

```text
Enterprise AST Context & Multi-Model Benchmark Engine.
```

### `TZeroBenchmarkEngine.run_benchmark`

**Kind:** Method<br>
**Source:** [tzero/tzero_benchmark.py:80-176](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L80-L176)

**Signature:**

```python
def run_benchmark(cls, workspace_dir: str = '.') -> BenchmarkReport:
```

**Source docstring:**

```text
Executes full multi-tier benchmark on the target workspace.
```

### `TZeroBenchmarkEngine.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_benchmark.py:179-214](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L179-L214)

**Signature:**

```python
def render_cli(cls, rep: BenchmarkReport) -> None:
```

**Source docstring:**

```text
Renders rich ANSI terminal output resembling macOS terminal.
```

### `TZeroBenchmarkEngine.generate_animated_svg`

**Kind:** Method<br>
**Source:** [tzero/tzero_benchmark.py:217-374](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L217-L374)

**Signature:**

```python
def generate_animated_svg(cls, rep: BenchmarkReport, output_file: str = 'assets/tzero_terminal_benchmark.svg') -> str:
```

**Source docstring:**

```text
Generates a stunning, pixel-perfect animated macOS terminal SVG recording.
```

### `TZeroBenchmarkEngine.export_markdown_table`

**Kind:** Method<br>
**Source:** [tzero/tzero_benchmark.py:377-401](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L377-L401)

**Signature:**

```python
def export_markdown_table(cls, rep: BenchmarkReport) -> str:
```

**Source docstring:**

```text
Generates comprehensive markdown table for README.
```

### `JarvisBenchmarkOptimizer`

**Kind:** Class<br>
**Source:** [tzero/tzero_benchmark.py:404-441](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L404-L441)

**Declaration:**

```python
class JarvisBenchmarkOptimizer:
```

**Source docstring:**

```text
Jarvis Autonomous Context Auto-Tuner & Optimization Agent.
```

### `JarvisBenchmarkOptimizer.auto_tune_context`

**Kind:** Method<br>
**Source:** [tzero/tzero_benchmark.py:408-441](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L408-L441)

**Signature:**

```python
def auto_tune_context(cls, workspace_dir: str = '.', target_token_budget: int = 64000) -> Dict[str, Any]:
```

**Source docstring:**

```text
Autonomously analyzes codebase size and tunes compression tiers.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_benchmark.py:444-473](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_benchmark.py#L444-L473)

**Signature:**

```python
def main():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_blackboard.py`

**Source:** [tzero/tzero_blackboard.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L1)<br>
**Source size:** 257 lines | 4 classes | 16 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Multi-Agent Swarm Blackboard & In-Memory Working Memory.
Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only

Provides thread-safe inter-agent blackboard communication, symbol-level reservation locks,
shared architectural invariants, and zero-token AST context caching for multi-agent swarms.
100% Free, Zero External Dependencies, 100% Zero-Leak Certified.

```

### `BlackboardEntry`

**Kind:** Class<br>
**Source:** [tzero/tzero_blackboard.py:23-29](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L23-L29)

**Declaration:**

```python
class BlackboardEntry:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolLock`

**Kind:** Class<br>
**Source:** [tzero/tzero_blackboard.py:33-37](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L33-L37)

**Declaration:**

```python
class SymbolLock:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SharedInvariant`

**Kind:** Class<br>
**Source:** [tzero/tzero_blackboard.py:41-46](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L41-L46)

**Declaration:**

```python
class SharedInvariant:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MultiAgentBlackboard`

**Kind:** Class<br>
**Source:** [tzero/tzero_blackboard.py:49-251](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L49-L251)

**Declaration:**

```python
class MultiAgentBlackboard:
```

**Source docstring:**

```text
Thread-safe, high-speed shared working memory for autonomous agent swarms.
```

### `MultiAgentBlackboard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:55-61](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L55-L61)

**Signature:**

```python
def __init__(self, workspace_root: str = '.'):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MultiAgentBlackboard.get_instance`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:64-68](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L64-L68)

**Signature:**

```python
def get_instance(cls, workspace_root: str = '.') -> 'MultiAgentBlackboard':
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MultiAgentBlackboard.reset_instance`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:71-73](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L71-L73)

**Signature:**

```python
def reset_instance(cls):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MultiAgentBlackboard.claim_symbol`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:78-93](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L78-L93)

**Signature:**

```python
def claim_symbol(self, agent_id: str, file_path: str, symbol_name: str) -> bool:
```

**Source docstring:**

```text
Claims exclusive modification lock for an AST symbol. Returns True if granted.
```

### `MultiAgentBlackboard.release_symbol`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:95-106](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L95-L106)

**Signature:**

```python
def release_symbol(self, agent_id: str, file_path: str, symbol_name: str) -> bool:
```

**Source docstring:**

```text
Releases modification lock for an AST symbol. Returns True if successfully released.
```

### `MultiAgentBlackboard.get_active_locks`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:108-111](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L108-L111)

**Signature:**

```python
def get_active_locks(self) -> List[SymbolLock]:
```

**Source docstring:**

```text
Returns list of currently held symbol locks.
```

### `MultiAgentBlackboard.post_invariant`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:116-127](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L116-L127)

**Signature:**

```python
def post_invariant(self, source_agent: str, description: str, severity: str = 'HIGH') -> str:
```

**Source docstring:**

```text
Publishes an invariant rule that all swarming agents must respect.
```

### `MultiAgentBlackboard.get_invariants`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:129-132](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L129-L132)

**Signature:**

```python
def get_invariants(self) -> List[SharedInvariant]:
```

**Source docstring:**

```text
Retrieves all shared invariants posted on the blackboard.
```

### `MultiAgentBlackboard.post_discovery`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:137-149](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L137-L149)

**Signature:**

```python
def post_discovery(self, author_agent: str, topic: str, payload: Any, tags: Optional[List[str]] = None) -> str:
```

**Source docstring:**

```text
Appends a new discovery or progress update to the shared blackboard.
```

### `MultiAgentBlackboard.query_discoveries`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:151-159](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L151-L159)

**Signature:**

```python
def query_discoveries(self, topic: Optional[str] = None, tag: Optional[str] = None) -> List[BlackboardEntry]:
```

**Source docstring:**

```text
Queries discoveries filtered by topic or tag.
```

### `MultiAgentBlackboard.cache_ast_summary`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:164-168](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L164-L168)

**Signature:**

```python
def cache_ast_summary(self, file_path: str, summary: str):
```

**Source docstring:**

```text
Caches compressed AST signature so other subagents don't re-parse.
```

### `MultiAgentBlackboard.get_ast_summary`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:170-174](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L170-L174)

**Signature:**

```python
def get_ast_summary(self, file_path: str) -> Optional[str]:
```

**Source docstring:**

```text
Retrieves cached AST signature for file if present.
```

### `MultiAgentBlackboard.export_status_markdown`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:179-208](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L179-L208)

**Signature:**

```python
def export_status_markdown(self) -> str:
```

**Source docstring:**

```text
Produces comprehensive Markdown report of blackboard state for LLM context.
```

### `MultiAgentBlackboard.persist_to_disk`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:210-226](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L210-L226)

**Signature:**

```python
def persist_to_disk(self, file_path: Optional[str] = None):
```

**Source docstring:**

```text
Persists state to JSON file.
```

### `MultiAgentBlackboard.load_from_disk`

**Kind:** Method<br>
**Source:** [tzero/tzero_blackboard.py:228-251](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L228-L251)

**Signature:**

```python
def load_from_disk(self, file_path: Optional[str] = None) -> bool:
```

**Source docstring:**

```text
Loads state from JSON file if available.
```

### `get_shared_blackboard`

**Kind:** Function<br>
**Source:** [tzero/tzero_blackboard.py:254-256](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_blackboard.py#L254-L256)

**Signature:**

```python
def get_shared_blackboard(workspace_root: str = '.') -> MultiAgentBlackboard:
```

**Source docstring:**

```text
Convenience accessor for the singleton MultiAgentBlackboard.
```

## `tzero/tzero_bridge.py`

**Source:** [tzero/tzero_bridge.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L1)<br>
**Source size:** 559 lines | 3 classes | 13 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Universal Polyglot Type & Schema Transpiler.
Developer: [redacted] (Siber Akademi)
License: MIT

Transpiles Python @dataclass and Pydantic data models into TypeScript interfaces,
Rust structs, and Go structs deterministically via AST.

```

### `ModelField`

**Kind:** Class<br>
**Source:** [tzero/tzero_bridge.py:20-24](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L20-L24)

**Declaration:**

```python
class ModelField:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TranspiledModel`

**Kind:** Class<br>
**Source:** [tzero/tzero_bridge.py:28-36](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L28-L36)

**Declaration:**

```python
class TranspiledModel:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTypeBridge`

**Kind:** Class<br>
**Source:** [tzero/tzero_bridge.py:39-558](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L39-L558)

**Declaration:**

```python
class PolyglotTypeBridge:
```

**Source docstring:**

```text
Deterministic Polyglot Type & Schema Transpiler.
```

### `PolyglotTypeBridge._parse_py_type`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:120-154](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L120-L154)

**Signature:**

```python
def _parse_py_type(cls, node: ast.AST) -> Tuple[str, bool]:
```

**Source docstring:**

```text
Returns (base_type_str, is_optional).
```

### `PolyglotTypeBridge._to_ts_type`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:157-170](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L157-L170)

**Signature:**

```python
def _to_ts_type(cls, py_type: str, is_optional: bool) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTypeBridge._to_rust_type`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:173-186](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L173-L186)

**Signature:**

```python
def _to_rust_type(cls, py_type: str, is_optional: bool) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTypeBridge._to_go_type`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:189-202](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L189-L202)

**Signature:**

```python
def _to_go_type(cls, py_type: str, is_optional: bool) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTypeBridge._to_kotlin_type`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:205-218](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L205-L218)

**Signature:**

```python
def _to_kotlin_type(cls, py_type: str, is_optional: bool) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTypeBridge._to_swift_type`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:221-234](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L221-L234)

**Signature:**

```python
def _to_swift_type(cls, py_type: str, is_optional: bool) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTypeBridge.parse_python_models`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:237-324](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L237-L324)

**Signature:**

```python
def parse_python_models(cls, py_code: str) -> List[TranspiledModel]:
```

**Source docstring:**

```text
Parses Python classes and generates TypeScript, Rust, and Go interfaces.
```

### `PolyglotTypeBridge.transpile_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:327-351](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L327-L351)

**Signature:**

```python
def transpile_file(cls, py_file_path: str, target_lang: str = 'ts') -> str:
```

**Source docstring:**

```text
Reads Python file and returns transpiled definitions in requested language.
```

### `PolyglotTypeBridge._camel_to_snake`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:354-356](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L354-L356)

**Signature:**

```python
def _camel_to_snake(name: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTypeBridge._map_source_type_to_python`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:359-426](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L359-L426)

**Signature:**

```python
def _map_source_type_to_python(cls, type_str: str, source_lang: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTypeBridge.reverse_transpile`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:429-547](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L429-L547)

**Signature:**

```python
def reverse_transpile(cls, code: str, source_lang: str = 'ts', model_flavor: str = 'dataclass') -> str:
```

**Source docstring:**

```text
Parses TypeScript interfaces, Rust structs, or Go structs and emits idiomatic Python models.
```

### `PolyglotTypeBridge.reverse_transpile._extract_brace_blocks`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_bridge.py:435-452](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L435-L452)

**Signature:**

```python
def _extract_brace_blocks(src: str, header_re: re.Pattern) -> List[Tuple[str, str]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTypeBridge.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_bridge.py:550-558](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_bridge.py#L550-L558)

**Signature:**

```python
def render_cli(cls, py_file: str, lang: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_budget.py`

**Source:** [tzero/tzero_budget.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_budget.py#L1)<br>
**Source size:** 211 lines | 2 classes | 4 functions

**Module docstring:**

```text
T-Zero Autonomous AST Token Budget Enforcer & Compression Certifier.

Calculates exact token density, automatically determines the optimal multi-tier
AST pruning depth (T-1 to T-4) to fit within specified LLM context budgets,
and issues cryptographically verifiable SHA-256 compression certificates.

Capabilities:
- Dynamic context budget optimization across popular LLMs (Claude, GPT, Gemini, DeepSeek).
- Automatic tier selection (T-1 Skeletons -> T-2 Typed Signatures -> T-3 AST Tree -> T-4 Graph).
- Cryptographic SHA-256 context integrity certificate (.tzero/compression_cert.json).
- 100% Offline, $0 cost, zero cloud dependencies (Python standard library only).

Author: [redacted] (Siber Akademi)
Part of T-Zero Context Architect v12.3.4 Master Edition.

```

### `CompressionCertificate`

**Kind:** Class<br>
**Source:** [tzero/tzero_budget.py:34-46](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_budget.py#L34-L46)

**Declaration:**

```python
class CompressionCertificate:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTTokenBudgetOptimizer`

**Kind:** Class<br>
**Source:** [tzero/tzero_budget.py:49-211](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_budget.py#L49-L211)

**Declaration:**

```python
class ASTTokenBudgetOptimizer:
```

**Source docstring:**

```text
Optimizes codebase token payloads to satisfy strict AI context window budgets.
```

### `ASTTokenBudgetOptimizer.estimate_raw_tokens`

**Kind:** Method<br>
**Source:** [tzero/tzero_budget.py:66-121](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_budget.py#L66-L121)

**Signature:**

```python
def estimate_raw_tokens(cls, workspace_root: str, max_files: int = 300) -> Tuple[int, int, str]:
```

**Source docstring:**

```text
Calculates raw token count and aggregated content hash for the workspace.
```

### `ASTTokenBudgetOptimizer.optimize_budget`

**Kind:** Method<br>
**Source:** [tzero/tzero_budget.py:124-178](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_budget.py#L124-L178)

**Signature:**

```python
def optimize_budget(cls, workspace_root: str = '.', target_tokens: Optional[int] = None, model_name: str = 'claude-3-7') -> CompressionCertificate:
```

**Source docstring:**

```text
Determines the optimal AST reduction tier to satisfy target token budget.
```

### `ASTTokenBudgetOptimizer.save_certificate`

**Kind:** Method<br>
**Source:** [tzero/tzero_budget.py:181-189](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_budget.py#L181-L189)

**Signature:**

```python
def save_certificate(cls, cert: CompressionCertificate, output_path: Optional[str] = None) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTTokenBudgetOptimizer.format_markdown_certificate`

**Kind:** Method<br>
**Source:** [tzero/tzero_budget.py:192-211](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_budget.py#L192-L211)

**Signature:**

```python
def format_markdown_certificate(cls, cert: CompressionCertificate) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_contracts.py`

**Source:** [tzero/tzero_contracts.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L1)<br>
**Source size:** 1114 lines | 8 classes | 24 functions

**Module docstring:**

```text
T-Zero Autonomous AST Public API Contract & Semantic Versioning Guardian.

Analyzes AST signature changes between code revisions, determining if modifications
are backward-compatible or introduce breaking changes to public callers.

Capabilities:
- Detects removed public functions, methods, and classes.
- Flags added required parameters without defaults (caller breaking change).
- Detects parameter deletions, reorderings, and return type modifications.
- Recommends exact Semantic Versioning (SemVer) bump: MAJOR, MINOR, or PATCH.
- Computes Git revision contract diffs (HEAD vs uncommitted, or base_ref vs HEAD).
- 100% Offline, $0 cost, zero external dependencies (pure Python standard library).

Author: [redacted] (Siber Akademi)
Part of T-Zero Context Architect v12.3.4 Master Edition.

```

### `SemVerBump`

**Kind:** Class<br>
**Source:** [tzero/tzero_contracts.py:36-39](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L36-L39)

**Declaration:**

```python
class SemVerBump(str, Enum):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ParameterContract`

**Kind:** Class<br>
**Source:** [tzero/tzero_contracts.py:43-49](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L43-L49)

**Declaration:**

```python
class ParameterContract:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `FunctionContract`

**Kind:** Class<br>
**Source:** [tzero/tzero_contracts.py:53-66](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L53-L66)

**Declaration:**

```python
class FunctionContract:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `FunctionContract.required_param_count`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:61-62](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L61-L62)

**Signature:**

```python
def required_param_count(self) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `FunctionContract.param_names`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:65-66](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L65-L66)

**Signature:**

```python
def param_names(self) -> List[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ClassContract`

**Kind:** Class<br>
**Source:** [tzero/tzero_contracts.py:70-74](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L70-L74)

**Declaration:**

```python
class ClassContract:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContractViolation`

**Kind:** Class<br>
**Source:** [tzero/tzero_contracts.py:78-82](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L78-L82)

**Declaration:**

```python
class ContractViolation:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContractDiffReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_contracts.py:86-95](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L86-L95)

**Declaration:**

```python
class ContractDiffReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContractDiffReport.is_breaking`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:94-95](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L94-L95)

**Signature:**

```python
def is_breaking(self) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor`

**Kind:** Class<br>
**Source:** [tzero/tzero_contracts.py:98-774](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L98-L774)

**Declaration:**

```python
class ASTContractExtractor:
```

**Source docstring:**

```text
Extracts public API signatures and contracts from an AST tree.
```

### `ASTContractExtractor.extract_from_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:104-127](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L104-L127)

**Signature:**

```python
def extract_from_code(cls, code: str) -> Tuple[Dict[str, FunctionContract], Dict[str, ClassContract]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor._extract_function`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:130-168](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L130-L168)

**Signature:**

```python
def _extract_function(cls, node: Any) -> FunctionContract:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor._extract_class`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:171-185](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L171-L185)

**Signature:**

```python
def _extract_class(cls, node: ast.ClassDef) -> ClassContract:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor._strip_comments`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:188-229](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L188-L229)

**Signature:**

```python
def _strip_comments(cls, code: str) -> str:
```

**Source docstring:**

```text
Removes single-line (//) and multi-line (/* */) comments preserving strings.
```

### `ASTContractExtractor._split_param_list`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:232-275](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L232-L275)

**Signature:**

```python
def _split_param_list(raw_params: str) -> List[str]:
```

**Source docstring:**

```text
Splits parameter string by commas outside of () [] {} <> quotes.
```

### `ASTContractExtractor._find_matching_paren`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:278-305](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L278-L305)

**Signature:**

```python
def _find_matching_paren(text: str, start_idx: int) -> int:
```

**Source docstring:**

```text
Given start_idx of '(', returns index of matching ')'.
```

### `ASTContractExtractor._find_matching_brace`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:308-335](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L308-L335)

**Signature:**

```python
def _find_matching_brace(text: str, start_idx: int) -> int:
```

**Source docstring:**

```text
Given start_idx of '{', returns index of matching '}'.
```

### `ASTContractExtractor._parse_ts_param`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:338-382](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L338-L382)

**Signature:**

```python
def _parse_ts_param(cls, p: str) -> ParameterContract:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor._parse_go_params`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:385-409](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L385-L409)

**Signature:**

```python
def _parse_go_params(cls, raw: str) -> List[ParameterContract]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor._parse_rust_param`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:412-423](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L412-L423)

**Signature:**

```python
def _parse_rust_param(cls, p: str) -> Optional[ParameterContract]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor._parse_java_param`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:426-456](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L426-L456)

**Signature:**

```python
def _parse_java_param(cls, p: str) -> ParameterContract:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor._extract_ts_contracts`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:459-584](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L459-L584)

**Signature:**

```python
def _extract_ts_contracts(cls, clean_code: str, functions: Dict[str, FunctionContract], classes: Dict[str, ClassContract]) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor._extract_go_contracts`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:587-644](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L587-L644)

**Signature:**

```python
def _extract_go_contracts(cls, clean_code: str, functions: Dict[str, FunctionContract], classes: Dict[str, ClassContract]) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor._extract_rust_contracts`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:647-701](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L647-L701)

**Signature:**

```python
def _extract_rust_contracts(cls, clean_code: str, functions: Dict[str, FunctionContract], classes: Dict[str, ClassContract]) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor._extract_java_cs_contracts`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:704-756](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L704-L756)

**Signature:**

```python
def _extract_java_cs_contracts(cls, clean_code: str, functions: Dict[str, FunctionContract], classes: Dict[str, ClassContract]) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractExtractor.extract_polyglot_contracts`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:759-774](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L759-L774)

**Signature:**

```python
def extract_polyglot_contracts(cls, code: str, file_path: str = 'module.ts') -> Tuple[Dict[str, FunctionContract], Dict[str, ClassContract]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractComparator`

**Kind:** Class<br>
**Source:** [tzero/tzero_contracts.py:777-1113](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L777-L1113)

**Declaration:**

```python
class ASTContractComparator:
```

**Source docstring:**

```text
Compares two versions of public AST contracts and evaluates breaking changes.
```

### `ASTContractComparator.compare_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:781-872](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L781-L872)

**Signature:**

```python
def compare_code(cls, old_code: str, new_code: str, file_path: str = 'code.py') -> ContractDiffReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractComparator._compare_function_signatures`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:875-922](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L875-L922)

**Signature:**

```python
def _compare_function_signatures(cls, old_fn: FunctionContract, new_fn: FunctionContract, symbol_name: str, breaking: List[ContractViolation], additions: List[ContractViolation], modifications: List[ContractViolation]):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTContractComparator.compare_git_revision`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:925-976](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L925-L976)

**Signature:**

```python
def compare_git_revision(cls, repo_dir: str = '.', base_ref: str = 'HEAD~1') -> List[ContractDiffReport]:
```

**Source docstring:**

```text
Compares public API contracts between base_ref and working tree / HEAD.
```

### `ASTContractComparator.format_sarif_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:979-1066](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L979-L1066)

**Signature:**

```python
def format_sarif_report(cls, reports: List[ContractDiffReport]) -> Dict[str, Any]:
```

**Source docstring:**

```text
Formats contract diff reports into an industry-standard SARIF 2.1.0 JSON object.
```

### `ASTContractComparator.format_markdown_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_contracts.py:1069-1113](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_contracts.py#L1069-L1113)

**Signature:**

```python
def format_markdown_report(cls, reports: List[ContractDiffReport]) -> str:
```

**Source docstring:**

```text
Formats the contract diffs into a GitHub PR Shield Markdown document.
```

## `tzero/tzero_cost.py`

**Source:** [tzero/tzero_cost.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_cost.py#L1)<br>
**Source size:** 166 lines | 3 classes | 4 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Real-Time Token Cost & Financial ROI Cockpit.
Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only

Calculates exact token footprints, API cost per query, and team financial ROI
comparing raw full-codebase injection against T-Zero AST-pruned context
across Claude 3.5 Sonnet, Claude 3 Opus, GPT-4o, Gemini 1.5 Pro, and DeepSeek V3.

```

### `ModelCostComparison`

**Kind:** Class<br>
**Source:** [tzero/tzero_cost.py:22-29](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_cost.py#L22-L29)

**Declaration:**

```python
class ModelCostComparison:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CostReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_cost.py:33-40](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_cost.py#L33-L40)

**Declaration:**

```python
class CostReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenCostCalculator`

**Kind:** Class<br>
**Source:** [tzero/tzero_cost.py:43-153](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_cost.py#L43-L153)

**Declaration:**

```python
class TokenCostCalculator:
```

**Source docstring:**

```text
Calculates quantitative financial ROI and token savings across LLM models.
```

### `TokenCostCalculator.calculate_cost`

**Kind:** Method<br>
**Source:** [tzero/tzero_cost.py:61-104](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_cost.py#L61-L104)

**Signature:**

```python
def calculate_cost(cls, workspace_dir: str = '.') -> CostReport:
```

**Source docstring:**

```text
Computes comprehensive cost and token reduction metrics for the workspace.
```

### `TokenCostCalculator.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_cost.py:107-129](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_cost.py#L107-L129)

**Signature:**

```python
def render_cli(cls, report: CostReport) -> None:
```

**Source docstring:**

```text
Renders rich ANSI terminal cost & ROI cockpit.
```

### `TokenCostCalculator.to_json`

**Kind:** Method<br>
**Source:** [tzero/tzero_cost.py:132-153](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_cost.py#L132-L153)

**Signature:**

```python
def to_json(cls, report: CostReport) -> str:
```

**Source docstring:**

```text
Serializes report into JSON.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_cost.py:156-162](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_cost.py#L156-L162)

**Signature:**

```python
def main():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_debt.py`

**Source:** [tzero/tzero_debt.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L1)<br>
**Source size:** 563 lines | 6 classes | 19 functions

**Module docstring:**

```text
T-Zero Autonomous AST Code Health, Cognitive Complexity & Technical Debt Index.

Computes exact AST-based cognitive complexity, standard Maintainability Index (MI 0-100),
Halstead volume approximations, and financial technical debt refactoring estimates ($ / hours).

Capabilities:
- Cognitive Complexity analysis (Sonarqube-style nesting & branching weights).
- Cyclomatic Complexity & Maintainability Index (MI 0-100: Green / Yellow / Red).
- God Class & Long Method code smell detection.
- Debt Marker Tracker (TODO, FIXME, HACK, XXX, TEMP).
- Quantitative Refactoring Hours & Financial Debt ROI computation.
- 100% Offline, $0 cost, zero cloud dependencies (Python standard library only).

Author: [redacted] (Siber Akademi)
Part of T-Zero Context Architect v12.3.4 Master Edition.

```

### `FunctionHealth`

**Kind:** Class<br>
**Source:** [tzero/tzero_debt.py:36-43](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L36-L43)

**Declaration:**

```python
class FunctionHealth:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ClassHealth`

**Kind:** Class<br>
**Source:** [tzero/tzero_debt.py:47-54](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L47-L54)

**Declaration:**

```python
class ClassHealth:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `FileHealthReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_debt.py:58-71](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L58-L71)

**Declaration:**

```python
class FileHealthReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WorkspaceHealthReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_debt.py:75-85](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L75-L85)

**Declaration:**

```python
class WorkspaceHealthReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTCognitiveComplexityVisitor`

**Kind:** Class<br>
**Source:** [tzero/tzero_debt.py:88-159](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L88-L159)

**Declaration:**

```python
class ASTCognitiveComplexityVisitor(ast.NodeVisitor):
```

**Source docstring:**

```text
Calculates cognitive complexity based on nesting penalties and structural breaks.
```

### `ASTCognitiveComplexityVisitor.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:91-93](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L91-L93)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTCognitiveComplexityVisitor.visit_FunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:95-100](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L95-L100)

**Signature:**

```python
def visit_FunctionDef(self, node: ast.FunctionDef):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTCognitiveComplexityVisitor.visit_AsyncFunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:102-106](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L102-L106)

**Signature:**

```python
def visit_AsyncFunctionDef(self, node: ast.AsyncFunctionDef):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTCognitiveComplexityVisitor.visit_If`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:108-125](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L108-L125)

**Signature:**

```python
def visit_If(self, node: ast.If):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTCognitiveComplexityVisitor.visit_For`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:127-132](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L127-L132)

**Signature:**

```python
def visit_For(self, node: ast.For):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTCognitiveComplexityVisitor.visit_AsyncFor`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:134-139](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L134-L139)

**Signature:**

```python
def visit_AsyncFor(self, node: ast.AsyncFor):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTCognitiveComplexityVisitor.visit_While`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:141-146](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L141-L146)

**Signature:**

```python
def visit_While(self, node: ast.While):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTCognitiveComplexityVisitor.visit_ExceptHandler`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:148-153](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L148-L153)

**Signature:**

```python
def visit_ExceptHandler(self, node: ast.ExceptHandler):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTCognitiveComplexityVisitor.visit_BoolOp`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:155-159](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L155-L159)

**Signature:**

```python
def visit_BoolOp(self, node: ast.BoolOp):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CodeHealthAnalyzer`

**Kind:** Class<br>
**Source:** [tzero/tzero_debt.py:162-531](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L162-L531)

**Declaration:**

```python
class CodeHealthAnalyzer:
```

**Source docstring:**

```text
Analyzes AST maintainability index, cognitive complexity, and technical debt.
```

### `CodeHealthAnalyzer.compute_cognitive_complexity`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:168-171](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L168-L171)

**Signature:**

```python
def compute_cognitive_complexity(cls, node: ast.AST) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CodeHealthAnalyzer.compute_cyclomatic_complexity`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:174-182](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L174-L182)

**Signature:**

```python
def compute_cyclomatic_complexity(cls, node: ast.AST) -> int:
```

**Source docstring:**

```text
Computes McCabe cyclomatic complexity: decision points + 1.
```

### `CodeHealthAnalyzer.compute_maintainability_index`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:185-195](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L185-L195)

**Signature:**

```python
def compute_maintainability_index(cls, code: str, cyclomatic: int) -> float:
```

**Source docstring:**

```text
Computes SEI/Microsoft Maintainability Index normalized to 0-100.
```

### `CodeHealthAnalyzer.extract_debt_markers`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:207-222](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L207-L222)

**Signature:**

```python
def extract_debt_markers(cls, code: str) -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Finds TODO, FIXME, HACK, XXX, TEMP debt comments (Python '#' and C-style '//').
```

### `CodeHealthAnalyzer.attach_marker_scopes`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:225-253](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L225-L253)

**Signature:**

```python
def attach_marker_scopes(markers: List[Dict[str, Any]], tree: ast.AST) -> Dict[str, int]:
```

**Source docstring:**

```text
Sets each marker's 'scope' to its innermost enclosing class/function.

        Returns a histogram {scope: marker_count} sorted by count (descending).

```

### `CodeHealthAnalyzer.attach_marker_scopes.walk`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_debt.py:232-240](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L232-L240)

**Signature:**

```python
def walk(node: ast.AST, prefix: str) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CodeHealthAnalyzer.analyze_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:256-392](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L256-L392)

**Signature:**

```python
def analyze_file(cls, file_path: str, code: Optional[str] = None) -> FileHealthReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CodeHealthAnalyzer.analyze_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:395-492](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L395-L492)

**Signature:**

```python
def analyze_workspace(cls, workspace_root: str = '.', max_files: int = 250) -> WorkspaceHealthReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CodeHealthAnalyzer.format_markdown_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_debt.py:495-531](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L495-L531)

**Signature:**

```python
def format_markdown_report(cls, report: WorkspaceHealthReport) -> str:
```

**Source docstring:**

```text
Formats the technical debt index into an executive GitHub Markdown document.
```

### `format_debt_markers_markdown`

**Kind:** Function<br>
**Source:** [tzero/tzero_debt.py:535-563](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_debt.py#L535-L563)

**Signature:**

```python
def format_debt_markers_markdown(report: WorkspaceHealthReport, limit: int = 50) -> str:
```

**Source docstring:**

```text
Renders every debt marker grouped by file and scope, sorted by weight (heaviest first).
```

## `tzero/tzero_deps.py`

**Source:** [tzero/tzero_deps.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L1)<br>
**Source size:** 484 lines | 1 classes | 15 functions

**Module docstring:**

```text
T-Zero dependency bootstrap and environment doctor (standard library only).

* ``ensure_dependencies()`` checks installed package versions and prints a manual
  installation command when something is missing.
* ``run_doctor()`` reports the state of Python, packages, tkinter, Git and keyring.

Developer: [redacted] (Siber Akademi)

```

### `Dependency`

**Kind:** Class<br>
**Source:** [tzero/tzero_deps.py:27-35](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L27-L35)

**Declaration:**

```python
class Dependency(NamedTuple):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `Dependency.spec`

**Kind:** Method<br>
**Source:** [tzero/tzero_deps.py:34-35](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L34-L35)

**Signature:**

```python
def spec(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_version_tuple`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:48-55](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L48-L55)

**Signature:**

```python
def _version_tuple(version: str) -> Tuple[int, ...]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `installed_version`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:58-64](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L58-L64)

**Signature:**

```python
def installed_version(dep: Dependency) -> Optional[str]:
```

**Source docstring:**

```text
Returns the installed version string, or None when the distribution is unknown.
```

### `check_dependency`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:67-78](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L67-L78)

**Signature:**

```python
def check_dependency(dep: Dependency) -> Tuple[str, Optional[str]]:
```

**Source docstring:**

```text
Returns (status, version) where status is 'ok', 'outdated' or 'missing'.
```

### `_err`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:81-87](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L81-L87)

**Signature:**

```python
def _err(message: str) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ensure_dependencies`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:90-140](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L90-L140)

**Signature:**

```python
def ensure_dependencies(include_mcp: bool = False, *, install: bool = False) -> bool:
```

**Source docstring:**

```text
Check dependencies, with installation available to explicit callers.

    Returns True when everything needed is available afterwards.

```

### `_line`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:143-144](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L143-L144)

**Signature:**

```python
def _line(level: str, text: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_tzero_scripts_directory`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:147-153](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L147-L153)

**Signature:**

```python
def _tzero_scripts_directory() -> Path:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_append_windows_user_path`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:156-177](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L156-L177)

**Signature:**

```python
def _append_windows_user_path(scripts: Path) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_append_windows_user_path.normalize`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_deps.py:162-163](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L162-L163)

**Signature:**

```python
def normalize(value: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_append_shell_path`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:180-194](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L180-L194)

**Signature:**

```python
def _append_shell_path(scripts: Path, config: Path) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `add_to_user_path`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:197-227](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L197-L227)

**Signature:**

```python
def add_to_user_path(shell: Optional[str] = None) -> int:
```

**Source docstring:**

```text
Add an installed T-Zero launcher to the user's PATH on explicit request.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:230-243](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L230-L243)

**Signature:**

```python
def main() -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_run_deep_subsystem_check`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:246-407](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L246-L407)

**Signature:**

```python
def _run_deep_subsystem_check() -> int:
```

**Source docstring:**

```text
Exercise all 9 v11 offline subsystems and report pass/fail. Returns failure count.
```

### `run_doctor`

**Kind:** Function<br>
**Source:** [tzero/tzero_deps.py:410-480](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_deps.py#L410-L480)

**Signature:**

```python
def run_doctor(deep: bool = False) -> int:
```

**Source docstring:**

```text
Checks the environment and returns a process exit code.
```

## `tzero/tzero_drift.py`

**Source:** [tzero/tzero_drift.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_drift.py#L1)<br>
**Source size:** 208 lines | 3 classes | 4 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Instruction & Architecture Drift Scorer.
Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only

Quantifies how closely LLM code generations and workspace modifications adhere
to initial system prompt rules, negative constraints, and architectural boundaries.
Directly measures the "Lost in the Middle" attention degradation phenomenon:
proves high SNR via AST pruning prevents instruction decay over long sessions.

```

### `DriftFinding`

**Kind:** Class<br>
**Source:** [tzero/tzero_drift.py:24-30](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_drift.py#L24-L30)

**Declaration:**

```python
class DriftFinding:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DriftReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_drift.py:34-40](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_drift.py#L34-L40)

**Declaration:**

```python
class DriftReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DriftAnalyzer`

**Kind:** Class<br>
**Source:** [tzero/tzero_drift.py:43-195](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_drift.py#L43-L195)

**Declaration:**

```python
class DriftAnalyzer:
```

**Source docstring:**

```text
Measures instruction drift and architectural rule decay across the codebase.
```

### `DriftAnalyzer.analyze_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_drift.py:52-139](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_drift.py#L52-L139)

**Signature:**

```python
def analyze_workspace(cls, workspace_dir: str = '.') -> DriftReport:
```

**Source docstring:**

```text
Analyzes active workspace files for rule drift, security drift, and complexity.
```

### `DriftAnalyzer.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_drift.py:142-172](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_drift.py#L142-L172)

**Signature:**

```python
def render_cli(cls, report: DriftReport) -> None:
```

**Source docstring:**

```text
Renders rich ANSI terminal drift score report.
```

### `DriftAnalyzer.to_json`

**Kind:** Method<br>
**Source:** [tzero/tzero_drift.py:175-195](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_drift.py#L175-L195)

**Signature:**

```python
def to_json(cls, report: DriftReport) -> str:
```

**Source docstring:**

```text
Serializes drift report into JSON.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_drift.py:198-204](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_drift.py#L198-L204)

**Signature:**

```python
def main():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_features.py`

**Source:** [tzero/tzero_features.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1)<br>
**Source size:** 3269 lines | 14 classes | 80 functions

**Module docstring:**

```text
Siber Akademi — T-Zero Advanced Intelligence Suite.

Developer: [redacted] (Siber Akademi)
LinkedIn: [personal link omitted]
Bio & Socials: [personal link omitted]
GitHub: https://github.com/toprakahmetaydogmus/TZeroAlgorithm

Modules Included:
  1. ChangeImpactAnalyzer: Blast radius and change impact dependency tracer.
  2. ArchitectureRuleEngine: T-4 architectural boundary enforcement and CI gate.
  3. AgentRulesGenerator: One-click export for .cursorrules, .cursor/rules/*.mdc, .clinerules, and Copilot.
  4. LocalSemanticCodeSearch: 100% private, local BM25 + TF-IDF hybrid code search & RAG engine.
  5. TokenROICalculator: Token compression ratio, developer ROI, and cost savings telemetry.
  6. DashboardRequestHandler / launch_web_dashboard: Lightweight zero-dependency local web dashboard server (localhost:7300).

```

### `get_ignore_patterns`

**Kind:** Function<br>
**Source:** [tzero/tzero_features.py:38-61](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L38-L61)

**Signature:**

```python
def get_ignore_patterns(base_dir: str) -> List[str]:
```

**Source docstring:**

```text
Reads .gitignore and .tzeroignore patterns from project directory.
```

### `should_skip_dir`

**Kind:** Function<br>
**Source:** [tzero/tzero_features.py:64-76](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L64-L76)

**Signature:**

```python
def should_skip_dir(root: str, base_dir: str) -> bool:
```

**Source docstring:**

```text
Helper to check if a subdirectory should be skipped relative to base project dir.
```

### `should_skip_file`

**Kind:** Function<br>
**Source:** [tzero/tzero_features.py:79-89](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L79-L89)

**Signature:**

```python
def should_skip_file(file_path: str, base_dir: str) -> bool:
```

**Source docstring:**

```text
Helper to check if a file matches .gitignore or .tzeroignore patterns.
```

### `ChangeImpactAnalyzer`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:96-352](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L96-L352)

**Declaration:**

```python
class ChangeImpactAnalyzer:
```

**Source docstring:**

```text
Calculates blast radius and change impact for modified symbols and files.

    Traces AST definitions, call references, and inbound import graphs to compute
    risk scores and affected modules before making code changes.

```

### `ChangeImpactAnalyzer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:103-113](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L103-L113)

**Signature:**

```python
def __init__(self, project_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ChangeImpactAnalyzer._add_symbol_def`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:115-119](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L115-L119)

**Signature:**

```python
def _add_symbol_def(self, symbol: str, rel_path: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ChangeImpactAnalyzer._build_index`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:121-137](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L121-L137)

**Signature:**

```python
def _build_index(self):
```

**Source docstring:**

```text
Scans python files and builds symbol and dependency maps.
```

### `ChangeImpactAnalyzer._index_file_ast`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:139-164](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L139-L164)

**Signature:**

```python
def _index_file_ast(self, rel_path: str, code: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ChangeImpactAnalyzer._get_file_refs`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:166-192](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L166-L192)

**Signature:**

```python
def _get_file_refs(self, rel_path: str, content: str) -> Tuple[Dict[str, Set[int]], Dict[str, Set[int]], Dict[str, Set[int]]]:
```

**Source docstring:**

```text
Builds and caches a per-file AST reference index in a single traversal.
```

### `ChangeImpactAnalyzer.analyze_symbol`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:194-301](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L194-L301)

**Signature:**

```python
def analyze_symbol(self, symbol_name: str) -> Dict[str, Any]:
```

**Source docstring:**

```text
Calculates the blast radius for modifying a specific symbol (class/function).

        Uses AST analysis over workspace code to accurately discover call sites and
        attribute accesses without false positives from comments and string literals.

```

### `ChangeImpactAnalyzer.format_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:303-352](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L303-L352)

**Signature:**

```python
def format_report(self, analysis: Dict[str, Any]) -> str:
```

**Source docstring:**

```text
Formats the analysis into an actionable markdown blast radius report.
```

### `ArchitectureRuleEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:383-538](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L383-L538)

**Declaration:**

```python
class ArchitectureRuleEngine:
```

**Source docstring:**

```text
Enforces active architectural boundary rules (T-4) across modules.

    Prevents spaghetti code, circular imports, and architecture erosion.
    Can be used as a CLI gate in GitHub Actions CI (`--enforce-boundaries`).

```

### `ArchitectureRuleEngine.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:390-393](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L390-L393)

**Signature:**

```python
def __init__(self, project_dir: str, config_path: Optional[str] = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ArchitectureRuleEngine._load_rules`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:395-402](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L395-L402)

**Signature:**

```python
def _load_rules(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ArchitectureRuleEngine.generate_default_rules`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:405-408](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L405-L408)

**Signature:**

```python
def generate_default_rules(target_path: str):
```

**Source docstring:**

```text
Generates a starter tzero.rules.json file.
```

### `ArchitectureRuleEngine._matches_layer`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:410-418](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L410-L418)

**Signature:**

```python
def _matches_layer(self, file_rel: str, patterns: List[str]) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ArchitectureRuleEngine.enforce_boundaries`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:420-518](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L420-L518)

**Signature:**

```python
def enforce_boundaries(self) -> Dict[str, Any]:
```

**Source docstring:**

```text
Scans codebase and verifies all import rules.
```

### `ArchitectureRuleEngine.format_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:520-538](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L520-L538)

**Signature:**

```python
def format_report(self, result: Dict[str, Any]) -> str:
```

**Source docstring:**

```text
Formats the audit results into a terminal or markdown report.
```

### `AgentRulesGenerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:545-761](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L545-L761)

**Declaration:**

```python
class AgentRulesGenerator:
```

**Source docstring:**

```text
Generates production-grade native rule files for AI coding agents.
```

### `AgentRulesGenerator.generate_cursorrules`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:549-576](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L549-L576)

**Signature:**

```python
def generate_cursorrules(project_name: str, tech_stack: str = 'Python / Modern Toolchain') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentRulesGenerator.generate_clinerules`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:579-591](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L579-L591)

**Signature:**

```python
def generate_clinerules(project_name: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentRulesGenerator.generate_copilot_instructions`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:594-604](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L594-L604)

**Signature:**

```python
def generate_copilot_instructions(project_name: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentRulesGenerator.generate_cursor_mdc_rules`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:607-658](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L607-L658)

**Signature:**

```python
def generate_cursor_mdc_rules(project_name: str, project_dir: Optional[str] = None) -> Dict[str, str]:
```

**Source docstring:**

```text
Generates modern modular .cursor/rules/*.mdc format dynamically from tzero.rules.json.
```

### `AgentRulesGenerator.generate_windsurfrules`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:661-670](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L661-L670)

**Signature:**

```python
def generate_windsurfrules(project_name: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentRulesGenerator.generate_claude_instructions`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:673-685](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L673-L685)

**Signature:**

```python
def generate_claude_instructions(project_name: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentRulesGenerator.export_all`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:688-761](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L688-L761)

**Signature:**

```python
def export_all(cls, project_dir: str) -> List[str]:
```

**Source docstring:**

```text
Exports all agent rules into the target repository.
```

### `LocalSemanticCodeSearch`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:768-998](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L768-L998)

**Declaration:**

```python
class LocalSemanticCodeSearch:
```

**Source docstring:**

```text
100% Local, zero-network hybrid BM25 + symbol token code search with Reciprocal Rank Fusion (RRF).

    Indexes functions, classes, docstrings, and signatures into an in-memory
    vector/lexical index with AST-aware chunking, allowing natural language queries
    without sending code to any external embedding API.

```

### `LocalSemanticCodeSearch.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:776-782](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L776-L782)

**Signature:**

```python
def __init__(self, project_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalSemanticCodeSearch._tokenize`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:785-793](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L785-L793)

**Signature:**

```python
def _tokenize(text: str) -> List[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalSemanticCodeSearch._index_codebase`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:795-881](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L795-L881)

**Signature:**

```python
def _index_codebase(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalSemanticCodeSearch.search`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:883-984](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L883-L984)

**Signature:**

```python
def search(self, query: str, top_k: int = 5) -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Performs hybrid BM25 + Symbol Match search with Reciprocal Rank Fusion (RRF).
```

### `LocalSemanticCodeSearch.format_search_results`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:986-998](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L986-L998)

**Signature:**

```python
def format_search_results(self, query: str, results: List[Dict[str, Any]]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenROICalculator`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:1005-1059](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1005-L1059)

**Declaration:**

```python
class TokenROICalculator:
```

**Source docstring:**

```text
Calculates quantitative token reduction savings and economic ROI.
```

### `TokenROICalculator.calculate`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1009-1035](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1009-L1035)

**Signature:**

```python
def calculate(raw_tokens: int, reduced_tokens: int, team_size: int = 5, queries_per_day: int = 30) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenROICalculator.format_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1040-1059](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1040-L1059)

**Signature:**

```python
def format_report(cls, metrics: Dict[str, Any]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GitDiffContextBuilder`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:1066-1220](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1066-L1220)

**Declaration:**

```python
class GitDiffContextBuilder:
```

**Source docstring:**

```text
Computes incremental git diff context and downstream blast radius dependencies.

    Extracts only modified symbol signatures + affected callers/importers,
    achieving 98%+ token savings compared to whole-repository prompt ingestion.

```

### `GitDiffContextBuilder.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1073-1075](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1073-L1075)

**Signature:**

```python
def __init__(self, project_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GitDiffContextBuilder.get_diff_changed_files`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1077-1117](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1077-L1117)

**Signature:**

```python
def get_diff_changed_files(self, base_ref: str = 'HEAD~1') -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Finds changed files using local git diff without external network calls.
```

### `GitDiffContextBuilder.build_diff_context`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1119-1220](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1119-L1220)

**Signature:**

```python
def build_diff_context(self, base_ref: str = 'HEAD~1') -> Dict[str, Any]:
```

**Source docstring:**

```text
Builds hyper-compact diff context payload.
```

### `DashboardRequestHandler`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:1478-1604](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1478-L1604)

**Declaration:**

```python
class DashboardRequestHandler(http.server.BaseHTTPRequestHandler):
```

**Source docstring:**

```text
Zero-dependency secure HTTP handler serving the T-Zero Web Dashboard and REST APIs.
```

### `DashboardRequestHandler._get_project_mtime`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1488-1502](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1488-L1502)

**Signature:**

```python
def _get_project_mtime(cls) -> float:
```

**Source docstring:**

```text
Finds latest modification timestamp across files to detect stale cache.
```

### `DashboardRequestHandler.get_engines`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1505-1518](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1505-L1518)

**Signature:**

```python
def get_engines(cls) -> Tuple[LocalSemanticCodeSearch, ChangeImpactAnalyzer, ArchitectureRuleEngine]:
```

**Source docstring:**

```text
Returns initialized analysis engines, auto-refreshing cache if files changed.
```

### `DashboardRequestHandler.log_message`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1520-1521](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1520-L1521)

**Signature:**

```python
def log_message(self, format, *args):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DashboardRequestHandler._send_security_headers`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1523-1530](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1523-L1530)

**Signature:**

```python
def _send_security_headers(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DashboardRequestHandler.do_OPTIONS`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1532-1535](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1532-L1535)

**Signature:**

```python
def do_OPTIONS(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DashboardRequestHandler.do_GET`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1537-1595](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1537-L1595)

**Signature:**

```python
def do_GET(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DashboardRequestHandler._send_json`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1597-1604](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1597-L1604)

**Signature:**

```python
def _send_json(self, data: Any):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `launch_web_dashboard`

**Kind:** Function<br>
**Source:** [tzero/tzero_features.py:1607-1633](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1607-L1633)

**Signature:**

```python
def launch_web_dashboard(project_dir: str = '.', port: int = 7300, open_browser: bool = True):
```

**Source docstring:**

```text
Starts the zero-dependency local web dashboard server.
```

### `_SelfHealingTransformer`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:1696-1749](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1696-L1749)

**Declaration:**

```python
class _SelfHealingTransformer(ast.NodeTransformer):
```

**Source docstring:**

```text
AST transformer that automatically corrects hallucinated imports, function names, and kwargs.
```

### `_SelfHealingTransformer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1698-1701](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1698-L1701)

**Signature:**

```python
def __init__(self, fixes: Dict[str, Any]):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_SelfHealingTransformer.visit_ImportFrom`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1703-1709](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1703-L1709)

**Signature:**

```python
def visit_ImportFrom(self, node: ast.ImportFrom) -> ast.AST:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_SelfHealingTransformer.visit_Name`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1711-1714](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1711-L1714)

**Signature:**

```python
def visit_Name(self, node: ast.Name) -> ast.AST:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_SelfHealingTransformer.visit_Call`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1716-1749](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1716-L1749)

**Signature:**

```python
def visit_Call(self, node: ast.Call) -> ast.AST:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ZeroHallucinationGuard`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:1752-2476](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1752-L2476)

**Declaration:**

```python
class ZeroHallucinationGuard:
```

**Source docstring:**

```text
Pre-flight validator that eliminates AI coding hallucinations before code is applied.

    5-Tier Zero-Hallucination Architecture:
      1. Ghost Dependency Guard: Blocks imports of non-existent packages (validates against stdlib, requirements.txt, pyproject.toml, and installed packages).
      2. AST Symbol & Module Guard: Verifies imports against workspace modules and declared __all__ / exported symbols.
      3. AST Call & Keyword Argument Guard: Validates positional counts and parameter names against known function signatures.
      4. Schema & Field Contract Guard: Validates class instantiations, dataclasses, and attribute accesses against known fields.
      5. Return Type & Chaining Guard: Detects invalid chaining or iterations on functions returning None or primitive types.
      + Self-Healing AST Patcher: Automatically synthesizes corrected, hallucination-free code via AST node transformation.
      + Grounding Contract Generator: Emits immutable Type & Symbol boundary contracts for prompt pinning.

```

### `ZeroHallucinationGuard.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1765-1778](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1765-L1778)

**Signature:**

```python
def __init__(self, project_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ZeroHallucinationGuard._load_installed_and_stdlib`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1780-1842](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1780-L1842)

**Signature:**

```python
def _load_installed_and_stdlib(self):
```

**Source docstring:**

```text
Loads Python standard library modules, installed environment packages, and alias mappings.
```

### `ZeroHallucinationGuard._load_dependency_manifests`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1844-1881](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1844-L1881)

**Signature:**

```python
def _load_dependency_manifests(self):
```

**Source docstring:**

```text
Scans project directory for requirements.txt, pyproject.toml, and setup.py to find declared dependencies.
```

### `ZeroHallucinationGuard._build_catalog`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1883-1907](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1883-L1907)

**Signature:**

```python
def _build_catalog(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ZeroHallucinationGuard._index_module_ast`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1909-1962](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1909-L1962)

**Signature:**

```python
def _index_module_ast(self, mod_path: str, stem: str, tree: ast.AST):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ZeroHallucinationGuard._extract_func_sig`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:1964-2028](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L1964-L2028)

**Signature:**

```python
def _extract_func_sig(self, node: ast.FunctionDef | ast.AsyncFunctionDef) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ZeroHallucinationGuard.validate_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2030-2421](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2030-L2421)

**Signature:**

```python
def validate_code(self, proposed_code: str, target_file: str = '') -> Dict[str, Any]:
```

**Source docstring:**

```text
Validates proposed code against workspace symbol, dependency manifests, and call contracts.
```

### `ZeroHallucinationGuard.repair_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2423-2428](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2423-L2428)

**Signature:**

```python
def repair_code(self, proposed_code: str, target_file: str = '') -> str:
```

**Source docstring:**

```text
Returns auto-healed code if hallucinations exist and can be safely repaired, or original code.
```

### `ZeroHallucinationGuard.generate_grounding_contract`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2430-2476](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2430-L2476)

**Signature:**

```python
def generate_grounding_contract(self, focus_modules: Optional[List[str]] = None, task_intent: str = '') -> str:
```

**Source docstring:**

```text
Emits an immutable AST Type & Symbol grounding contract for prompt pinning.
```

### `SmartSkeletonContextBuilder`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:2483-2593](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2483-L2593)

**Declaration:**

```python
class SmartSkeletonContextBuilder:
```

**Source docstring:**

```text
Builds focus-aware hybrid context with full implementation for the target
    and ultra-compressed T-3 AST skeletons for surrounding 1st-degree ecosystem.

```

### `SmartSkeletonContextBuilder.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2488-2490](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2488-L2490)

**Signature:**

```python
def __init__(self, project_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SmartSkeletonContextBuilder.build_skeleton`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2492-2593](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2492-L2593)

**Signature:**

```python
def build_skeleton(self, focus_file: str, focus_symbol: str = '', task_intent: str = '') -> str:
```

**Source docstring:**

```text
Returns full target code + 1st-degree AST skeletons and matching reusable helpers.
```

### `RepositoryPageRank`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:2600-2697](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2600-L2697)

**Declaration:**

```python
class RepositoryPageRank:
```

**Source docstring:**

```text
Pure-Python PageRank implementation to identify the architectural backbone of a codebase.
```

### `RepositoryPageRank.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2603-2605](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2603-L2605)

**Signature:**

```python
def __init__(self, project_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RepositoryPageRank.rank`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2607-2681](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2607-L2681)

**Signature:**

```python
def rank(self, top_k: int = 15, damping: float = 0.85, max_iter: int = 40) -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Calculates PageRank centrality for all files in the repository.
```

### `RepositoryPageRank.format_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2683-2697](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2683-L2697)

**Signature:**

```python
def format_report(self, rankings: List[Dict[str, Any]]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolCallChainTracer`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:2704-2834](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2704-L2834)

**Declaration:**

```python
class SymbolCallChainTracer:
```

**Source docstring:**

```text
Traces upstream callers and downstream callees across the workspace AST.
```

### `SymbolCallChainTracer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2707-2711](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2707-L2711)

**Signature:**

```python
def __init__(self, project_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolCallChainTracer._build_call_graph`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2713-2726](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2713-L2726)

**Signature:**

```python
def _build_call_graph(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolCallChainTracer._index_calls`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2728-2741](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2728-L2741)

**Signature:**

```python
def _index_calls(self, tree: ast.AST):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolCallChainTracer.trace`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2743-2781](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2743-L2781)

**Signature:**

```python
def trace(self, symbol_name: str, max_depth: int = 3) -> Dict[str, Any]:
```

**Source docstring:**

```text
Traces upstream callers and downstream callees up to max_depth.
```

### `SymbolCallChainTracer.trace.trace_upstream`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_features.py:2745-2756](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2745-L2756)

**Signature:**

```python
def trace_upstream(sym: str, depth: int, visited: Set[str]) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolCallChainTracer.trace.trace_downstream`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_features.py:2758-2769](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2758-L2769)

**Signature:**

```python
def trace_downstream(sym: str, depth: int, visited: Set[str]) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolCallChainTracer.format_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2783-2834](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2783-L2834)

**Signature:**

```python
def format_report(self, trace_result: Dict[str, Any]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolCallChainTracer.format_report.render_tree`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_features.py:2796-2800](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2796-L2800)

**Signature:**

```python
def render_tree(items: List[Dict[str, Any]], key: str, prefix: str = ''):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `detect_circular_dependencies`

**Kind:** Function<br>
**Source:** [tzero/tzero_features.py:2841-2895](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2841-L2895)

**Signature:**

```python
def detect_circular_dependencies(import_graph: Any) -> List[List[str]]:
```

**Source docstring:**

```text
Detects import cycles (A -> B -> A) using Depth-First Search with recursion stack.
    Accepts either an explicit adjacency graph Dict[str, Set[str]] or a project_dir path.
```

### `detect_circular_dependencies.dfs`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_features.py:2873-2889](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2873-L2889)

**Signature:**

```python
def dfs(node: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DeadCodeFinder`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:2902-2997](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2902-L2997)

**Declaration:**

```python
class DeadCodeFinder:
```

**Source docstring:**

```text
Discovers unused, unreferenced functions and classes across the codebase AST.
```

### `DeadCodeFinder.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2905-2906](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2905-L2906)

**Signature:**

```python
def __init__(self, project_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DeadCodeFinder.find_dead_symbols`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2908-2979](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2908-L2979)

**Signature:**

```python
def find_dead_symbols(self) -> Dict[str, Any]:
```

**Source docstring:**

```text
Scans codebase to detect declared functions/classes never imported or referenced.
```

### `DeadCodeFinder.format_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:2981-2995](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L2981-L2995)

**Signature:**

```python
def format_report(self, res: Dict[str, Any]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ReusableHelperSuggester`

**Kind:** Class<br>
**Source:** [tzero/tzero_features.py:3004-3267](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L3004-L3267)

**Declaration:**

```python
class ReusableHelperSuggester:
```

**Source docstring:**

```text
Discovers, ranks, and surfaces reusable utility and helper functions across repository AST.

    Prevents LLMs and developers from reinventing existing functions that may have been pruned
    from the context window or located in separate utility packages.

```

### `ReusableHelperSuggester.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:3011-3014](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L3011-L3014)

**Signature:**

```python
def __init__(self, project_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ReusableHelperSuggester._ensure_indexed`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:3016-3019](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L3016-L3019)

**Signature:**

```python
def _ensure_indexed(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ReusableHelperSuggester._index_codebase`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:3021-3038](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L3021-L3038)

**Signature:**

```python
def _index_codebase(self):
```

**Source docstring:**

```text
Scans workspace python files and extracts reusable helper functions.
```

### `ReusableHelperSuggester._extract_helpers_from_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:3040-3124](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L3040-L3124)

**Signature:**

```python
def _extract_helpers_from_file(self, rel_path: str, code: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ReusableHelperSuggester.suggest_helpers`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:3126-3180](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L3126-L3180)

**Signature:**

```python
def suggest_helpers(self, query: str = '', target_file: str = '', top_k: int = 5) -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Searches repository helpers matching natural language query, function name, or task.
```

### `ReusableHelperSuggester.check_reinvention_guard`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:3182-3215](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L3182-L3215)

**Signature:**

```python
def check_reinvention_guard(self, code_snippet: str, target_file: str = '', top_k: int = 3) -> Dict[str, Any]:
```

**Source docstring:**

```text
Inspects newly written code snippet to detect if it re-implements existing workspace helpers.
```

### `ReusableHelperSuggester.format_helpers_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:3217-3247](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L3217-L3247)

**Signature:**

```python
def format_helpers_report(self, results: List[Dict[str, Any]], query: str = '', include_body: bool = True) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ReusableHelperSuggester.format_guard_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_features.py:3249-3267](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_features.py#L3249-L3267)

**Signature:**

```python
def format_guard_report(self, report: Dict[str, Any], include_body: bool = True) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_golden.py`

**Source:** [tzero/tzero_golden.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_golden.py#L1)<br>
**Source size:** 352 lines | 3 classes | 6 functions

**Module docstring:**

```text
T-Zero Autonomous Golden Baseline & AST Regression Engine.

Captures a cryptographically signed baseline snapshot of all public AST signatures
across the workspace and verifies against accidental regressions in CI/CD pipelines.

Capabilities:
- Zero-drift public API golden snapshot generation (.tzero/goldens.json).
- Deterministic signature diffing (removed symbols, altered parameters, return type drift).
- Pre-merge regression guard: fails CI if public contract breaks without explicit baseline update.
- 100% Offline, $0 cost, zero cloud dependencies (Python standard library only).

Author: [redacted] (Siber Akademi)
Part of T-Zero Context Architect v12.3.4 Master Edition.

```

### `SymbolSignature`

**Kind:** Class<br>
**Source:** [tzero/tzero_golden.py:34-40](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_golden.py#L34-L40)

**Declaration:**

```python
class SymbolSignature:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GoldenBaseline`

**Kind:** Class<br>
**Source:** [tzero/tzero_golden.py:44-50](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_golden.py#L44-L50)

**Declaration:**

```python
class GoldenBaseline:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTGoldenRegressionEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_golden.py:53-351](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_golden.py#L53-L351)

**Declaration:**

```python
class ASTGoldenRegressionEngine:
```

**Source docstring:**

```text
Extracts and verifies golden AST signature baselines for zero-drift CI pipelines.
```

### `ASTGoldenRegressionEngine.extract_file_signatures`

**Kind:** Method<br>
**Source:** [tzero/tzero_golden.py:57-117](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_golden.py#L57-L117)

**Signature:**

```python
def extract_file_signatures(cls, file_path: str, code: str) -> List[SymbolSignature]:
```

**Source docstring:**

```text
Extracts all public function, class, and method signatures from Python code.
```

### `ASTGoldenRegressionEngine._extract_function_signature`

**Kind:** Method<br>
**Source:** [tzero/tzero_golden.py:120-158](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_golden.py#L120-L158)

**Signature:**

```python
def _extract_function_signature(cls, node: Any) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTGoldenRegressionEngine.generate_baseline`

**Kind:** Method<br>
**Source:** [tzero/tzero_golden.py:161-216](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_golden.py#L161-L216)

**Signature:**

```python
def generate_baseline(cls, workspace_root: str = '.', max_files: int = 300) -> GoldenBaseline:
```

**Source docstring:**

```text
Scans workspace and generates the golden contract baseline.
```

### `ASTGoldenRegressionEngine.save_baseline`

**Kind:** Method<br>
**Source:** [tzero/tzero_golden.py:219-224](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_golden.py#L219-L224)

**Signature:**

```python
def save_baseline(cls, baseline: GoldenBaseline, file_path: Optional[str] = None) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTGoldenRegressionEngine.verify_against_golden`

**Kind:** Method<br>
**Source:** [tzero/tzero_golden.py:227-305](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_golden.py#L227-L305)

**Signature:**

```python
def verify_against_golden(cls, workspace_root: str = '.', golden_path: Optional[str] = None) -> Dict[str, Any]:
```

**Source docstring:**

```text
Compares current working tree AST signatures against the golden baseline.
```

### `ASTGoldenRegressionEngine.format_markdown_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_golden.py:308-351](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_golden.py#L308-L351)

**Signature:**

```python
def format_markdown_report(cls, report: Dict[str, Any]) -> str:
```

**Source docstring:**

```text
Formats the golden regression comparison into a clear Markdown document.
```

## `tzero/tzero_graph_rag.py`

**Source:** [tzero/tzero_graph_rag.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_graph_rag.py#L1)<br>
**Source size:** 263 lines | 2 classes | 6 functions

**Module docstring:**

```text
T-Zero Vectorless Semantic Graph & Local Code-RAG Engine (100% Offline, Zero-Cost).

Combines lexical BM25 token relevance, AST structural symbols, and PageRank
graph centrality into a unified hybrid retrieval pipeline without external embeddings.

```

### `GraphRagChunk`

**Kind:** Class<br>
**Source:** [tzero/tzero_graph_rag.py:19-33](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_graph_rag.py#L19-L33)

**Declaration:**

```python
class GraphRagChunk:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `VectorlessGraphRAG`

**Kind:** Class<br>
**Source:** [tzero/tzero_graph_rag.py:36-262](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_graph_rag.py#L36-L262)

**Declaration:**

```python
class VectorlessGraphRAG:
```

**Source docstring:**

```text
100% Offline, private Graph RAG combining BM25, AST Call Graph, and Centrality.
```

### `VectorlessGraphRAG.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_graph_rag.py:39-47](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_graph_rag.py#L39-L47)

**Signature:**

```python
def __init__(self, workspace_dir: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `VectorlessGraphRAG.tokenize`

**Kind:** Method<br>
**Source:** [tzero/tzero_graph_rag.py:50-71](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_graph_rag.py#L50-L71)

**Signature:**

```python
def tokenize(text: str) -> List[str]:
```

**Source docstring:**

```text
Sub-word aware identifier tokenization.
```

### `VectorlessGraphRAG.index_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_graph_rag.py:73-167](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_graph_rag.py#L73-L167)

**Signature:**

```python
def index_workspace(self, file_limit: int = 500) -> int:
```

**Source docstring:**

```text
Scan workspace and index code structures into graph RAG nodes.
```

### `VectorlessGraphRAG._compute_graph_centrality`

**Kind:** Method<br>
**Source:** [tzero/tzero_graph_rag.py:169-191](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_graph_rag.py#L169-L191)

**Signature:**

```python
def _compute_graph_centrality(self, damping: float = 0.85, iterations: int = 25) -> None:
```

**Source docstring:**

```text
Compute node centrality for connected files.
```

### `VectorlessGraphRAG._score_bm25`

**Kind:** Method<br>
**Source:** [tzero/tzero_graph_rag.py:193-209](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_graph_rag.py#L193-L209)

**Signature:**

```python
def _score_bm25(self, query_tokens: List[str], chunk_tokens: List[str], k1: float = 1.2, b: float = 0.75) -> float:
```

**Source docstring:**

```text
Standard BM25 scoring for query tokens against chunk tokens.
```

### `VectorlessGraphRAG.query`

**Kind:** Method<br>
**Source:** [tzero/tzero_graph_rag.py:211-262](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_graph_rag.py#L211-L262)

**Signature:**

```python
def query(self, query_text: str, top_k: int = 5, graph_weight: float = 0.35, bm25_weight: float = 0.65) -> List[Dict[str, Any]]:
```

**Source docstring:**

```text
Execute hybrid search combining BM25 and graph centrality ranking.
```

## `tzero/tzero_guard.py`

**Source:** [tzero/tzero_guard.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_guard.py#L1)<br>
**Source size:** 352 lines | 1 classes | 6 functions

**Module docstring:**

```text
T-Zero Git Pre-Commit Zero-Leak & Token Security Guard.

Automatically intercepts git commits, scanning staged files for:
1. Zero-Leak Security: Blocks accidental commits of API keys, tokens, private keys, passwords.
2. Token Bloat Alert: Warns when uncompressed staged files exceed recommended token thresholds.
3. Micro-Patch companion suggestion.

Developer: [redacted] (Siber Akademi)
Part of T-Zero Context Architect v7.0.0 Master Edition.

```

### `GitSecurityGuard`

**Kind:** Class<br>
**Source:** [tzero/tzero_guard.py:41-342](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_guard.py#L41-L342)

**Declaration:**

```python
class GitSecurityGuard:
```

**Source docstring:**

```text
Enterprise pre-commit guard ensuring zero secret leaks and optimal prompt tokens.
```

### `GitSecurityGuard.install_hook`

**Kind:** Method<br>
**Source:** [tzero/tzero_guard.py:47-154](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_guard.py#L47-L154)

**Signature:**

```python
def install_hook(cls, repo_dir: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Installs pre-commit hook into target repository while preserving existing hooks.
```

### `GitSecurityGuard.uninstall_hook`

**Kind:** Method<br>
**Source:** [tzero/tzero_guard.py:157-173](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_guard.py#L157-L173)

**Signature:**

```python
def uninstall_hook(cls, repo_dir: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Uninstalls T-Zero pre-commit hook and restores any backed-up user hook cleanly.
```

### `GitSecurityGuard.scan_staged_content`

**Kind:** Method<br>
**Source:** [tzero/tzero_guard.py:176-218](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_guard.py#L176-L218)

**Signature:**

```python
def scan_staged_content(cls, files_map: Dict[str, str], total_input: Optional[int] = None, skipped_files: Optional[List[str]] = None, errored_files: Optional[List[str]] = None) -> Dict[str, Any]:
```

**Source docstring:**

```text
Scans in-memory staged files map {filename: content} for secrets and token bloat.
```

### `GitSecurityGuard.scan_directory`

**Kind:** Method<br>
**Source:** [tzero/tzero_guard.py:221-266](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_guard.py#L221-L266)

**Signature:**

```python
def scan_directory(cls, repo_dir: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Scans all repository files for hardcoded secrets, keys, and credentials.
```

### `GitSecurityGuard.run_cli_check`

**Kind:** Method<br>
**Source:** [tzero/tzero_guard.py:269-342](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_guard.py#L269-L342)

**Signature:**

```python
def run_cli_check(cls, repo_dir: str = '.') -> int:
```

**Source docstring:**

```text
Executes pre-commit check on currently staged git files.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_guard.py:345-347](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_guard.py#L345-L347)

**Signature:**

```python
def main():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_hallucination_proof.py`

**Source:** [tzero/tzero_hallucination_proof.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hallucination_proof.py#L1)<br>
**Source size:** 901 lines | 4 classes | 3 functions

**Module docstring:**

```text
Siber Akademi — T-Zero Empirical Zero-Hallucination Proof & Benchmark Engine.

Developer: [redacted] (Siber Akademi)
License: MIT

Formal Proof & Empirical Benchmark:
Demonstrates with 100.0% mathematical & AST verification that T-Zero's
Pre-Flight Reality-Lock compiler eliminates AI coding hallucinations
(0.0% escape rate) across 60 diverse real-world test scenarios.

```

### `HallucinationBenchmarkCase`

**Kind:** Class<br>
**Source:** [tzero/tzero_hallucination_proof.py:24-31](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hallucination_proof.py#L24-L31)

**Declaration:**

```python
class HallucinationBenchmarkCase:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CaseExecutionResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_hallucination_proof.py:35-46](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hallucination_proof.py#L35-L46)

**Declaration:**

```python
class CaseExecutionResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HallucinationProofResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_hallucination_proof.py:50-68](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hallucination_proof.py#L50-L68)

**Declaration:**

```python
class HallucinationProofResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HallucinationProofEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_hallucination_proof.py:608-894](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hallucination_proof.py#L608-L894)

**Declaration:**

```python
class HallucinationProofEngine:
```

**Source docstring:**

```text
Deterministic AST Reality-Lock Benchmark and Verification Suite.
```

### `HallucinationProofEngine.run_proof_benchmark`

**Kind:** Method<br>
**Source:** [tzero/tzero_hallucination_proof.py:612-703](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hallucination_proof.py#L612-L703)

**Signature:**

```python
def run_proof_benchmark(cls, workspace_dir: str = '.') -> HallucinationProofResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HallucinationProofEngine.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_hallucination_proof.py:706-745](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hallucination_proof.py#L706-L745)

**Signature:**

```python
def render_cli(cls, rep: HallucinationProofResult) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HallucinationProofEngine.export_artifacts`

**Kind:** Method<br>
**Source:** [tzero/tzero_hallucination_proof.py:748-894](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hallucination_proof.py#L748-L894)

**Signature:**

```python
def export_artifacts(cls, rep: HallucinationProofResult, out_dir: str = 'docs') -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_mutation.py`

**Source:** [tzero/tzero_mutation.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L1)<br>
**Source size:** 463 lines | 4 classes | 11 functions

**Module docstring:**

```text
T-Zero Autonomous AST Mutation Testing & Test Quality Engine.

Evaluates test suite robustness and detects phantom/tautological tests
by injecting subtle AST mutations into code and validating if existing tests fail (kill the mutant).

Features:
- Pure AST mutation: Comparison, boolean, arithmetic, and constant operators.
- 100% Offline & Zero-Dependency: Uses Python standard library (ast, unittest, subprocess).
- In-memory & isolated tempfile execution without modifying git working tree.
- Calculates Mutation Score (0-100%) and recommends precise assertion patches.

Author: [redacted] (Siber Akademi)
Part of T-Zero Context Architect v10.8.0 Master Edition.

```

### `Mutant`

**Kind:** Class<br>
**Source:** [tzero/tzero_mutation.py:36-45](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L36-L45)

**Declaration:**

```python
class Mutant:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MutationReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_mutation.py:49-58](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L49-L58)

**Declaration:**

```python
class MutationReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTMutationTransformer`

**Kind:** Class<br>
**Source:** [tzero/tzero_mutation.py:61-162](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L61-L162)

**Declaration:**

```python
class ASTMutationTransformer(ast.NodeTransformer):
```

**Source docstring:**

```text
Generates targeted single-point mutations in an AST tree.
```

### `ASTMutationTransformer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:89-93](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L89-L93)

**Signature:**

```python
def __init__(self, target_mutation_index: int):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTMutationTransformer.visit_Compare`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:95-112](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L95-L112)

**Signature:**

```python
def visit_Compare(self, node: ast.Compare) -> ast.AST:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTMutationTransformer.visit_BoolOp`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:114-130](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L114-L130)

**Signature:**

```python
def visit_BoolOp(self, node: ast.BoolOp) -> ast.AST:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTMutationTransformer.visit_BinOp`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:132-148](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L132-L148)

**Signature:**

```python
def visit_BinOp(self, node: ast.BinOp) -> ast.AST:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTMutationTransformer.visit_Constant`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:150-162](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L150-L162)

**Signature:**

```python
def visit_Constant(self, node: ast.Constant) -> ast.AST:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTMutationEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_mutation.py:165-463](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L165-L463)

**Declaration:**

```python
class ASTMutationEngine:
```

**Source docstring:**

```text
Orchestrates mutation generation, test execution, and mutation score computation.
```

### `ASTMutationEngine.count_mutation_points`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:169-177](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L169-L177)

**Signature:**

```python
def count_mutation_points(cls, code: str) -> int:
```

**Source docstring:**

```text
Counts total possible mutation opportunities in code.
```

### `ASTMutationEngine.generate_mutants`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:180-213](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L180-L213)

**Signature:**

```python
def generate_mutants(cls, code: str, max_mutants: int = 15) -> List[Mutant]:
```

**Source docstring:**

```text
Generates up to max_mutants distinct AST mutations.
```

### `ASTMutationEngine._build_allowed_test_entries`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:221-241](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L221-L241)

**Signature:**

```python
def _build_allowed_test_entries(cls, roots: List[str]) -> Dict[str, str]:
```

**Source docstring:**

```text
Builds an allowlist mapping real filesystem paths to verified on-disk paths.
```

### `ASTMutationEngine._sanitize_target_path`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:244-257](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L244-L257)

**Signature:**

```python
def _sanitize_target_path(target_path: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTMutationEngine.run_mutation_analysis`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:260-433](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L260-L433)

**Signature:**

```python
def run_mutation_analysis(cls, target_file: str, test_command: Optional[str] = None, max_mutants: int = 10, timeout_seconds: float = 6.0) -> MutationReport:
```

**Source docstring:**

```text
Executes full mutation testing on target_file against test_command.
```

### `ASTMutationEngine.format_markdown_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_mutation.py:436-463](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_mutation.py#L436-L463)

**Signature:**

```python
def format_markdown_report(cls, report: MutationReport) -> str:
```

**Source docstring:**

```text
Formats the mutation analysis into clean GitHub-style Markdown.
```

## `tzero/tzero_neural_cortex.py`

**Source:** [tzero/tzero_neural_cortex.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1)<br>
**Source size:** 1425 lines | 40 classes | 62 functions

**Module docstring:**

```text

T-ZERO NEURAL CORTEX & AGENT-OS CORE ENGINE (v9.0.0-OMNI)
---------------------------------------------------------
Developer: [redacted] (Siber Akademi)
Version: 9.0.0-OMNI
License: Zero-Cost Offline Open Architecture

Provides:
- 105 Comprehensive Enterprise AI Capabilities Matrix (7 Pillars)
- 12 Built-in Specialized Autonomous Subagents (T-Zero Fleet)
- Matryoshka Multi-Layer Context Engine (L0, L1, L2, L3)
- Shadow Workspace & CoW Virtual Overlay File System
- AgentForge Dynamic Persona & Subagent Synthesizer
- HallucinationGuard AST Reality-Lock Validator
- NeuralSwarmConflictFree DAG Coordinator

```

### `CapabilityCategory`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:38-53](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L38-L53)

**Declaration:**

```python
class CapabilityCategory(str, Enum):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `Capability`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:57-79](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L57-L79)

**Declaration:**

```python
class Capability:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `Capability.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:68-79](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L68-L79)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CapabilityRegistry`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:82-250](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L82-L250)

**Declaration:**

```python
class CapabilityRegistry:
```

**Source docstring:**

```text
Manages the full 105 T-Zero Enterprise AI Capability Matrix across 7 Pillars.
```

### `CapabilityRegistry.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:85-87](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L85-L87)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CapabilityRegistry.register`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:89-90](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L89-L90)

**Signature:**

```python
def register(self, cap: Capability) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CapabilityRegistry.get`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:92-93](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L92-L93)

**Signature:**

```python
def get(self, cap_id: str) -> Optional[Capability]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CapabilityRegistry.list_all`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:95-96](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L95-L96)

**Signature:**

```python
def list_all(self) -> List[Capability]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CapabilityRegistry.search`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:98-110](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L98-L110)

**Signature:**

```python
def search(self, query: str = '', category: Optional[CapabilityCategory] = None, pillar_num: Optional[int] = None) -> List[Capability]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CapabilityRegistry.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:112-113](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L112-L113)

**Signature:**

```python
def to_dict(self) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CapabilityRegistry._bootstrap_105_capabilities`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:115-250](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L115-L250)

**Signature:**

```python
def _bootstrap_105_capabilities(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MatryoshkaResolutionEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:257-311](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L257-L311)

**Declaration:**

```python
class MatryoshkaResolutionEngine:
```

**Source docstring:**

```text
Provides multi-layer progressive resolution for any file or code snippet:
    L0: 10-token purpose summary
    L1: 50-token exported symbols
    L2: 200-token AST signatures and typed interfaces
    L3: 100% full implementation source code

```

### `MatryoshkaResolutionEngine.resolve_layers`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:266-311](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L266-L311)

**Signature:**

```python
def resolve_layers(cls, source_code: str, filename_hint: str = 'module.py') -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ShadowWorkspaceEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:318-380](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L318-L380)

**Declaration:**

```python
class ShadowWorkspaceEngine:
```

**Source docstring:**

```text
In-memory Copy-on-Write overlay file system with atomic rollback.
```

### `ShadowWorkspaceEngine.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:321-324](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L321-L324)

**Signature:**

```python
def __init__(self, workspace_root: str = '.'):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ShadowWorkspaceEngine.stage`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:326-327](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L326-L327)

**Signature:**

```python
def stage(self, rel_path: str, content: str) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ShadowWorkspaceEngine.checkpoint`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:329-331](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L329-L331)

**Signature:**

```python
def checkpoint(self) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ShadowWorkspaceEngine.rollback`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:333-337](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L333-L337)

**Signature:**

```python
def rollback(self) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ShadowWorkspaceEngine.get_staged`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:339-340](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L339-L340)

**Signature:**

```python
def get_staged(self, rel_path: str) -> Optional[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ShadowWorkspaceEngine.list_staged`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:342-343](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L342-L343)

**Signature:**

```python
def list_staged(self) -> List[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ShadowWorkspaceEngine.dry_run_diff`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:345-364](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L345-L364)

**Signature:**

```python
def dry_run_diff(self) -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ShadowWorkspaceEngine.commit_atomic`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:366-380](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L366-L380)

**Signature:**

```python
def commit_atomic(self) -> Tuple[bool, List[str]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCallGraphEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:389-438](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L389-L438)

**Declaration:**

```python
class StaticCallGraphEngine:
```

**Source docstring:**

```text
Builds callers and callees DAG using AST inspection (CAP-003).
```

### `StaticCallGraphEngine.build_graph`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:392-438](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L392-L438)

**Signature:**

```python
def build_graph(cls, source_code: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCallGraphEngine.build_graph.CallVisitor`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:399-423](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L399-L423)

**Declaration:**

```python
class CallVisitor(ast.NodeVisitor):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCallGraphEngine.build_graph.CallVisitor.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:400-401](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L400-L401)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCallGraphEngine.build_graph.CallVisitor.visit_FunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:403-409](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L403-L409)

**Signature:**

```python
def visit_FunctionDef(self, node):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCallGraphEngine.build_graph.CallVisitor.visit_AsyncFunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:411-412](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L411-L412)

**Signature:**

```python
def visit_AsyncFunctionDef(self, node):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `StaticCallGraphEngine.build_graph.CallVisitor.visit_Call`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:414-423](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L414-L423)

**Signature:**

```python
def visit_Call(self, node):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BackwardProgramSlicer`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:441-481](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L441-L481)

**Declaration:**

```python
class BackwardProgramSlicer:
```

**Source docstring:**

```text
Static backward program slicing on CFG/DFG (CAP-004).
```

### `BackwardProgramSlicer.slice`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:444-481](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L444-L481)

**Signature:**

```python
def slice(cls, source_code: str, target_var: str, target_line: int = -1) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BlastRadiusCalculator`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:484-502](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L484-L502)

**Declaration:**

```python
class BlastRadiusCalculator:
```

**Source docstring:**

```text
Calculates downstream change blast radius (0-100 impact score) (CAP-005).
```

### `BlastRadiusCalculator.calculate_blast_radius`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:487-502](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L487-L502)

**Signature:**

```python
def calculate_blast_radius(cls, symbol: str, code_or_files: Any) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SurgicalASTPatcher`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:505-543](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L505-L543)

**Declaration:**

```python
class SurgicalASTPatcher:
```

**Source docstring:**

```text
Replaces target AST nodes directly without line-drift errors (CAP-006).
```

### `SurgicalASTPatcher.patch_node`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:508-543](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L508-L543)

**Signature:**

```python
def patch_node(cls, source_code: str, target_name: str, replacement_code: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SurgicalASTPatcher.patch_node.Patcher`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:520-534](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L520-L534)

**Declaration:**

```python
class Patcher(ast.NodeTransformer):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SurgicalASTPatcher.patch_node.Patcher.visit_FunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:521-526](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L521-L526)

**Signature:**

```python
def visit_FunctionDef(self, node):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SurgicalASTPatcher.patch_node.Patcher.visit_AsyncFunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:527-528](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L527-L528)

**Signature:**

```python
def visit_AsyncFunctionDef(self, node):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SurgicalASTPatcher.patch_node.Patcher.visit_ClassDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:529-534](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L529-L534)

**Signature:**

```python
def visit_ClassDef(self, node):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `Type3CloneDetector`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:546-599](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L546-L599)

**Declaration:**

```python
class Type3CloneDetector:
```

**Source docstring:**

```text
Detects Type-3/4 semantic code duplicates via normalized AST statement patterns (CAP-007).
```

### `Type3CloneDetector.detect_clones`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:549-599](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L549-L599)

**Signature:**

```python
def detect_clones(cls, source_code: str, min_statements: int = 4) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `Type3CloneDetector.detect_clones.normalize_func`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_neural_cortex.py:558-581](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L558-L581)

**Signature:**

```python
def normalize_func(fn_node: ast.FunctionDef) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `Type3CloneDetector.detect_clones.normalize_func.Normalizer`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:569-578](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L569-L578)

**Declaration:**

```python
class Normalizer(ast.NodeTransformer):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `Type3CloneDetector.detect_clones.normalize_func.Normalizer.visit_Name`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:570-578](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L570-L578)

**Signature:**

```python
def visit_Name(self, node):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CyclomaticComplexityEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:602-637](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L602-L637)

**Declaration:**

```python
class CyclomaticComplexityEngine:
```

**Source docstring:**

```text
Computes McCabe Cyclomatic Complexity for every function and branch in AST (CAP-010).
```

### `CyclomaticComplexityEngine.analyze`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:605-637](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L605-L637)

**Signature:**

```python
def analyze(cls, source_code: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TaintFlowTracker`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:640-687](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L640-L687)

**Declaration:**

```python
class TaintFlowTracker:
```

**Source docstring:**

```text
Traces untrusted user inputs to sensitive execution sinks (CAP-013).
```

### `TaintFlowTracker.scan`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:646-687](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L646-L687)

**Signature:**

```python
def scan(cls, source_code: str) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTranspiler`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:690-730](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L690-L730)

**Declaration:**

```python
class PolyglotTranspiler:
```

**Source docstring:**

```text
Transpiles Python AST dataclasses & signatures to TypeScript interfaces (CAP-012, CAP-027).
```

### `PolyglotTranspiler.to_typescript`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:693-730](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L693-L730)

**Signature:**

```python
def to_typescript(cls, source_code: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PropertyFuzzGenerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:733-742](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L733-L742)

**Declaration:**

```python
class PropertyFuzzGenerator:
```

**Source docstring:**

```text
Synthesizes boundary fuzz vectors for testing code survivability (CAP-039).
```

### `PropertyFuzzGenerator.generate_fuzz_vectors`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:736-742](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L736-L742)

**Signature:**

```python
def generate_fuzz_vectors(cls) -> Dict[str, List[Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `EntropySecretScrubber`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:745-778](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L745-L778)

**Declaration:**

```python
class EntropySecretScrubber:
```

**Source docstring:**

```text
Zero-Leak entropy & regex secret scrubber with bidirectional token masking (CAP-095).
```

### `EntropySecretScrubber.calculate_entropy`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:754-757](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L754-L757)

**Signature:**

```python
def calculate_entropy(cls, text: str) -> float:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `EntropySecretScrubber.scrub`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:760-771](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L760-L771)

**Signature:**

```python
def scrub(cls, text: str) -> Tuple[str, Dict[str, str]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `EntropySecretScrubber.restore`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:774-778](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L774-L778)

**Signature:**

```python
def restore(cls, scrubbed_text: str, redaction_map: Dict[str, str]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DeveloperDNACloner`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:781-816](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L781-L816)

**Declaration:**

```python
class DeveloperDNACloner:
```

**Source docstring:**

```text
Clones developer coding style conventions directly from workspace AST (CAP-078).
```

### `DeveloperDNACloner.analyze_style`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:784-816](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L784-L816)

**Signature:**

```python
def analyze_style(cls, source_code: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:824-842](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L824-L842)

**Declaration:**

```python
class AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentReport.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:833-842](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L833-L842)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BaseFleetAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:845-850](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L845-L850)

**Declaration:**

```python
class BaseFleetAgent:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BaseFleetAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:849-850](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L849-L850)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SecuritySentinelAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:853-881](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L853-L881)

**Declaration:**

```python
class SecuritySentinelAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SecuritySentinelAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:857-881](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L857-L881)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTArchitectAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:884-907](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L884-L907)

**Declaration:**

```python
class ASTArchitectAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTArchitectAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:888-907](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L888-L907)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DeadCodePurgerAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:910-941](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L910-L941)

**Declaration:**

```python
class DeadCodePurgerAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DeadCodePurgerAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:914-941](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L914-L941)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TestSynthesizerAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:944-969](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L944-L969)

**Declaration:**

```python
class TestSynthesizerAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TestSynthesizerAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:948-969](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L948-L969)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTranspilerAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:972-993](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L972-L993)

**Declaration:**

```python
class PolyglotTranspilerAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotTranspilerAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:976-993](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L976-L993)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BugHunterAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:996-1015](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L996-L1015)

**Declaration:**

```python
class BugHunterAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BugHunterAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1000-1015](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1000-L1015)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PerformanceProfilerAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1018-1040](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1018-L1040)

**Declaration:**

```python
class PerformanceProfilerAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PerformanceProfilerAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1022-1040](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1022-L1040)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DocstringGeneratorAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1043-1068](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1043-L1068)

**Declaration:**

```python
class DocstringGeneratorAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DocstringGeneratorAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1047-1068](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1047-L1068)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DependencyAuditorAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1071-1099](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1071-L1099)

**Declaration:**

```python
class DependencyAuditorAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DependencyAuditorAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1075-1099](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1075-L1099)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RefactorModernizerAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1102-1123](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1102-L1123)

**Declaration:**

```python
class RefactorModernizerAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RefactorModernizerAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1106-1123](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1106-L1123)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HallucinationValidatorAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1126-1151](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1126-L1151)

**Declaration:**

```python
class HallucinationValidatorAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HallucinationValidatorAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1130-1151](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1130-L1151)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DevOpsReleaseAgent`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1154-1168](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1154-L1168)

**Declaration:**

```python
class DevOpsReleaseAgent(BaseFleetAgent):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DevOpsReleaseAgent.evaluate`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1158-1168](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1158-L1168)

**Signature:**

```python
def evaluate(self, mission_goal: str, context: str = '') -> AgentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroAgentFleet`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1171-1197](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1171-L1197)

**Declaration:**

```python
class TZeroAgentFleet:
```

**Source docstring:**

```text
Manages the 12 specialized built-in autonomous subagents.
```

### `TZeroAgentFleet.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1174-1188](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1174-L1188)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroAgentFleet.list_agents`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1190-1191](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1190-L1191)

**Signature:**

```python
def list_agents(self) -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroAgentFleet.get_agent`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1193-1194](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1193-L1194)

**Signature:**

```python
def get_agent(self, name: str) -> Optional[BaseFleetAgent]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TZeroAgentFleet.evaluate_all`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1196-1197](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1196-L1197)

**Signature:**

```python
def evaluate_all(self, mission: str, context: str = '') -> List[AgentReport]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AgentForge`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1204-1270](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1204-L1270)

**Declaration:**

```python
class AgentForge:
```

**Source docstring:**

```text
Dynamically synthesizes domain-tailored AI subagents based on workspace AST.
```

### `AgentForge.synthesize_subagent`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1207-1270](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1207-L1270)

**Signature:**

```python
def synthesize_subagent(self, role: str, task: str, workspace_dir: str = '.', tier_level: str = 'T-2') -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HallucinationIssue`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1278-1283](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1278-L1283)

**Declaration:**

```python
class HallucinationIssue:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HallucinationValidationResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1287-1291](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1287-L1291)

**Declaration:**

```python
class HallucinationValidationResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HallucinationGuard`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1294-1365](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1294-L1365)

**Declaration:**

```python
class HallucinationGuard:
```

**Source docstring:**

```text
Pre-flight AST reality-lock validator that detects phantom imports & hallucinated methods.
```

### `HallucinationGuard.validate_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1303-1365](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1303-L1365)

**Signature:**

```python
def validate_code(self, source_code: str) -> HallucinationValidationResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SwarmMissionPlan`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1373-1377](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1373-L1377)

**Declaration:**

```python
class SwarmMissionPlan:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NeuralSwarmCoordinator`

**Kind:** Class<br>
**Source:** [tzero/tzero_neural_cortex.py:1380-1425](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1380-L1425)

**Declaration:**

```python
class NeuralSwarmCoordinator:
```

**Source docstring:**

```text
Coordinates multi-agent execution using blast-radius file locks and DAG pipelines.
```

### `NeuralSwarmCoordinator.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1383-1384](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1383-L1384)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NeuralSwarmCoordinator.create_mission_plan`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1386-1403](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1386-L1403)

**Signature:**

```python
def create_mission_plan(self, mission_title: str, tasks: List[Dict[str, Any]]) -> SwarmMissionPlan:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NeuralSwarmCoordinator.execute_mission`

**Kind:** Method<br>
**Source:** [tzero/tzero_neural_cortex.py:1405-1425](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_neural_cortex.py#L1405-L1425)

**Signature:**

```python
def execute_mission(self, plan: SwarmMissionPlan) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_reachability.py`

**Source:** [tzero/tzero_reachability.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L1)<br>
**Source size:** 272 lines | 3 classes | 11 functions

**Module docstring:**

```text
T-Zero Cross-Module AST Call-Graph Reachability & Dead-Code Pruning Engine.

Performs static AST call-graph reachability analysis across multi-file codebases,
discovering reachable symbols from specified entrypoints and pruning unreferenced
functions and dead classes to assemble ultra-compact, Zero-Waste LLM prompt contexts.

Developer: [redacted] (Siber Akademi)
Part of T-Zero Context Architect v7.0.0 Master Edition.

```

### `SymbolNode`

**Kind:** Class<br>
**Source:** [tzero/tzero_reachability.py:18-42](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L18-L42)

**Declaration:**

```python
class SymbolNode:
```

**Source docstring:**

```text
Represents a callable symbol (function or class) in the codebase AST.
```

### `SymbolNode.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:20-27](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L20-L27)

**Signature:**

```python
def __init__(self, name: str, file_path: str, start_line: int, end_line: int, code: str, is_class: bool = False):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolNode.symbol_id`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:30-31](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L30-L31)

**Signature:**

```python
def symbol_id(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SymbolNode.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:33-42](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L33-L42)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CallExtractorVisitor`

**Kind:** Class<br>
**Source:** [tzero/tzero_reachability.py:45-55](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L45-L55)

**Declaration:**

```python
class CallExtractorVisitor(ast.NodeVisitor):
```

**Source docstring:**

```text
AST Visitor to extract invoked function and class names within a symbol body.
```

### `CallExtractorVisitor.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:47-48](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L47-L48)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CallExtractorVisitor.visit_Call`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:50-55](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L50-L55)

**Signature:**

```python
def visit_Call(self, node: ast.Call):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CallGraphReachabilityEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_reachability.py:58-272](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L58-L272)

**Declaration:**

```python
class CallGraphReachabilityEngine:
```

**Source docstring:**

```text
Enterprise AST graph reachability engine for zero-waste LLM prompt synthesis.
```

### `CallGraphReachabilityEngine.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:66-71](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L66-L71)

**Signature:**

```python
def __init__(self, workspace_root: str = '.'):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CallGraphReachabilityEngine.scan_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:73-92](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L73-L92)

**Signature:**

```python
def scan_workspace(self):
```

**Source docstring:**

```text
Discovers and parses all Python files in the workspace root.
```

### `CallGraphReachabilityEngine._parse_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:94-132](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L94-L132)

**Signature:**

```python
def _parse_file(self, rel_path: str, content: str):
```

**Source docstring:**

```text
Parses a single Python file into AST and indexes classes, functions, and top-level calls.
```

### `CallGraphReachabilityEngine._is_main_guard`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:135-147](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L135-L147)

**Signature:**

```python
def _is_main_guard(node: ast.If) -> bool:
```

**Source docstring:**

```text
Checks if an AST If block represents if __name__ == '__main__':.
```

### `CallGraphReachabilityEngine.build_reachability_graph`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:149-218](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L149-L218)

**Signature:**

```python
def build_reachability_graph(self, entrypoints: Optional[List[str]] = None) -> Dict[str, Any]:
```

**Source docstring:**

```text
Calculates reachable vs dead symbols using BFS graph traversal.
```

### `CallGraphReachabilityEngine.generate_zero_waste_prompt`

**Kind:** Method<br>
**Source:** [tzero/tzero_reachability.py:220-272](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_reachability.py#L220-L272)

**Signature:**

```python
def generate_zero_waste_prompt(self, entrypoints: Optional[List[str]] = None) -> Dict[str, Any]:
```

**Source docstring:**

```text
Assembles a streamlined prompt context containing strictly reachable code.
```

## `tzero/tzero_scip.py`

**Source:** [tzero/tzero_scip.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L1)<br>
**Source size:** 387 lines | 3 classes | 11 functions

**Module docstring:**

```text
T-Zero SCIP / LSIF Cross-Language Index Importer.

Loads compiler-exact SCIP JSON and LSIF NDJSON symbol indexes into a unified
cross-file definition/reference call graph without running external paid services.

100% Free, Local, Offline, Zero-Leak Certified.

```

### `_read_varint`

**Kind:** Function<br>
**Source:** [tzero/tzero_scip.py:19-33](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L19-L33)

**Signature:**

```python
def _read_varint(raw: bytes, offset: int = 0) -> Tuple[int, int]:
```

**Source docstring:**

```text
Reads a varint from raw bytes starting at offset. Returns (value, new_offset).
```

### `_iter_wire_fields`

**Kind:** Function<br>
**Source:** [tzero/tzero_scip.py:36-63](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L36-L63)

**Signature:**

```python
def _iter_wire_fields(raw: bytes) -> Iterator[Tuple[int, int, Any]]:
```

**Source docstring:**

```text
Iterates (tag, wire_type, value) tuples from protobuf binary wire bytes.
```

### `SymbolLocation`

**Kind:** Class<br>
**Source:** [tzero/tzero_scip.py:67-72](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L67-L72)

**Declaration:**

```python
class SymbolLocation:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ScipIndexGraph`

**Kind:** Class<br>
**Source:** [tzero/tzero_scip.py:76-121](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L76-L121)

**Declaration:**

```python
class ScipIndexGraph:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ScipIndexGraph.trace_symbol`

**Kind:** Method<br>
**Source:** [tzero/tzero_scip.py:83-113](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L83-L113)

**Signature:**

```python
def trace_symbol(self, symbol_query: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ScipIndexGraph.export_tzero_graph`

**Kind:** Method<br>
**Source:** [tzero/tzero_scip.py:115-121](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L115-L121)

**Signature:**

```python
def export_tzero_graph(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ScipIndexImporter`

**Kind:** Class<br>
**Source:** [tzero/tzero_scip.py:124-380](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L124-L380)

**Declaration:**

```python
class ScipIndexImporter:
```

**Source docstring:**

```text
Loads SCIP JSON or LSIF NDJSON indexes into ScipIndexGraph.
```

### `ScipIndexImporter._uri_to_rel`

**Kind:** Method<br>
**Source:** [tzero/tzero_scip.py:128-134](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L128-L134)

**Signature:**

```python
def _uri_to_rel(cls, uri: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ScipIndexImporter.from_scip_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_scip.py:137-179](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L137-L179)

**Signature:**

```python
def from_scip_dict(cls, payload: Dict[str, Any]) -> ScipIndexGraph:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ScipIndexImporter.from_lsif_lines`

**Kind:** Method<br>
**Source:** [tzero/tzero_scip.py:182-261](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L182-L261)

**Signature:**

```python
def from_lsif_lines(cls, lines: List[str]) -> ScipIndexGraph:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ScipIndexImporter.from_lsif_lines._range_loc`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_scip.py:230-239](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L230-L239)

**Signature:**

```python
def _range_loc(rv: Any, sym: str, role: str) -> SymbolLocation:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ScipIndexImporter.from_scip_protobuf_bytes`

**Kind:** Method<br>
**Source:** [tzero/tzero_scip.py:264-337](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L264-L337)

**Signature:**

```python
def from_scip_protobuf_bytes(cls, raw: bytes) -> ScipIndexGraph:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ScipIndexImporter.load`

**Kind:** Method<br>
**Source:** [tzero/tzero_scip.py:340-380](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L340-L380)

**Signature:**

```python
def load(cls, path: str) -> ScipIndexGraph:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_scip_import_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_scip.py:383-387](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_scip.py#L383-L387)

**Signature:**

```python
def run_scip_import_cli(path: str, symbol: Optional[str] = None) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_security.py`

**Source:** [tzero/tzero_security.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L1)<br>
**Source size:** 917 lines | 3 classes | 20 functions

**Module docstring:**

```text

Siber Akademi — T-Zero 100% Zero-Leak Security & Shannon Entropy Engine.
Developer: [redacted] (Siber Akademi)
License: MIT

Centralized, high-throughput offline security engine providing:
1. Signature-based secret scanning across 20+ cloud, AI, payment, and VCS providers.
2. Shannon Entropy mathematical anomaly detection for raw un-prefixed cryptographic keys.
3. AST-level and textual Zero-Leak secret redaction ([ZERO_LEAK_MASKED_...]).
4. Git pre-commit, MCP, and CLI verification integrations.

```

### `calculate_shannon_entropy`

**Kind:** Function<br>
**Source:** [tzero/tzero_security.py:27-44](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L27-L44)

**Signature:**

```python
def calculate_shannon_entropy(data: str) -> float:
```

**Source docstring:**

```text
Calculates Shannon entropy (bits per symbol) of a given string.

    Higher entropy indicates higher randomness (e.g. cryptographic keys,
    base64-encoded secrets, high-entropy tokens).
    Standard English text: ~2.5 - 3.5
    Source code identifiers: ~3.0 - 3.8
    Random Base64 / Hex secrets (32+ chars): ~4.5 - 6.0

```

### `SecretRule`

**Kind:** Class<br>
**Source:** [tzero/tzero_security.py:67-73](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L67-L73)

**Declaration:**

```python
class SecretRule:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SecretFinding`

**Kind:** Class<br>
**Source:** [tzero/tzero_security.py:251-260](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L251-L260)

**Declaration:**

```python
class SecretFinding:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ZeroLeakEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_security.py:263-916](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L263-L916)

**Declaration:**

```python
class ZeroLeakEngine:
```

**Source docstring:**

```text
Enterprise 100% Zero-Leak security scanner and sanitizer.
```

### `ZeroLeakEngine._iter_pem_block_spans`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:272-284](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L272-L284)

**Signature:**

```python
def _iter_pem_block_spans(cls, text: str) -> List[Tuple[int, int]]:
```

**Source docstring:**

```text
Linearly locates complete PEM BEGIN..END block byte spans without polynomial regex backtracking.
```

### `ZeroLeakEngine._mask_pem_blocks`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:287-299](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L287-L299)

**Signature:**

```python
def _mask_pem_blocks(cls, text: str, replacement: str = '[ZERO_LEAK_MASKED_PRIVATE_KEY]') -> str:
```

**Source docstring:**

```text
Replaces complete PEM BEGIN..END blocks linearly cleanly.
```

### `ZeroLeakEngine.is_placeholder`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:302-305](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L302-L305)

**Signature:**

```python
def is_placeholder(cls, s: str) -> bool:
```

**Source docstring:**

```text
Determines if a candidate string is an intentional placeholder/mock.
```

### `ZeroLeakEngine.is_natural_or_identifier`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:308-322](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L308-L322)

**Signature:**

```python
def is_natural_or_identifier(cls, s: str) -> bool:
```

**Source docstring:**

```text
Rejects common false positives (all-lowercase slugs, public project/team IDs).
```

### `ZeroLeakEngine.scan_text`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:325-442](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L325-L442)

**Signature:**

```python
def scan_text(cls, text: str, check_entropy: bool = True) -> List[SecretFinding]:
```

**Source docstring:**

```text
Scans in-memory text (including comments and multiline PEM blocks) for secrets.
```

### `ZeroLeakEngine.scan_text._in_pem_block`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_security.py:352-353](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L352-L353)

**Signature:**

```python
def _in_pem_block(ln: int) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ZeroLeakEngine.mask_preview`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:445-450](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L445-L450)

**Signature:**

```python
def mask_preview(cls, line: str, max_len: int = 70) -> str:
```

**Source docstring:**

```text
Sanitizes line for safe terminal output and logging.
```

### `ZeroLeakEngine.sanitize_text`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:453-487](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L453-L487)

**Signature:**

```python
def sanitize_text(cls, text: str, allow_incomplete_pem: bool = False) -> str:
```

**Source docstring:**

```text
Sanitizes text by masking all detected secrets with Zero-Leak tokens.
```

### `ZeroLeakEngine.sanitize_text._replace_match`

**Kind:** Function<br>
**Source:** [tzero/tzero_security.py:472-476](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L472-L476)

**Signature:**

```python
def _replace_match(m):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ZeroLeakEngine.sanitize_text._replace_entropy`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_security.py:480-484](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L480-L484)

**Signature:**

```python
def _replace_entropy(m):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ZeroLeakEngine._sanitize_string_value`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:490-502](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L490-L502)

**Signature:**

```python
def _sanitize_string_value(cls, val: str, allow_incomplete_pem: bool = False) -> str:
```

**Source docstring:**

```text
Sanitize an extracted string value even when unquoted inside an AST literal.
```

### `ZeroLeakEngine.sanitize_ast`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:505-524](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L505-L524)

**Signature:**

```python
def sanitize_ast(cls, tree: ast.AST) -> ast.AST:
```

**Source docstring:**

```text
Walks an AST tree and replaces hardcoded string literals containing secrets.
```

### `ZeroLeakEngine.scan_files_map`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:527-554](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L527-L554)

**Signature:**

```python
def scan_files_map(cls, files_map: Dict[str, str]) -> Dict[str, Any]:
```

**Source docstring:**

```text
Scans in-memory files map {relative_path: file_content}.
```

### `ZeroLeakEngine.scan_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:557-573](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L557-L573)

**Signature:**

```python
def scan_workspace(cls, workspace_dir: str = '.', exclude_tests: bool = True) -> dict:
```

**Source docstring:**

```text
Scans a workspace directory for any hardcoded secrets and returns violations dict.
```

### `ZeroLeakEngine.resolve_project_root`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:576-587](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L576-L587)

**Signature:**

```python
def resolve_project_root(cls, target_path: str) -> str:
```

**Source docstring:**

```text
Resolve nearest project root (.git ancestor) or target directory consistently.
```

### `ZeroLeakEngine.check_env_git_status`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:590-629](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L590-L629)

**Signature:**

```python
def check_env_git_status(cls, env_file_path: str, gitignore_path: Optional[str] = None) -> Dict[str, Any]:
```

**Source docstring:**

```text
Use Git check-ignore/ls-files when available (fallback to real rule parsing).
```

### `ZeroLeakEngine._load_existing_env`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:632-644](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L632-L644)

**Signature:**

```python
def _load_existing_env(cls, env_file_path: Optional[str]) -> Dict[str, str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ZeroLeakEngine.auto_migrate_to_env`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:647-807](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L647-L807)

**Signature:**

```python
def auto_migrate_to_env(cls, code_str: str, env_file_path: Optional[str] = None, gitignore_path: Optional[str] = None, shared_env_registry: Optional[Dict[str, str]] = None, dry_run: bool = False) -> Tuple[str, str, int, str]:
```

**Source docstring:**

```text
Extract hardcoded secrets to .env atomically without variable collisions or partial writes.
```

### `ZeroLeakEngine.migrate_files_atomically`

**Kind:** Method<br>
**Source:** [tzero/tzero_security.py:810-916](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_security.py#L810-L916)

**Signature:**

```python
def migrate_files_atomically(cls, file_paths: List[str], env_file_path: str, gitignore_path: Optional[str] = None) -> Dict[str, Any]:
```

**Source docstring:**

```text
Atomically migrate multiple files using a shared env table with rollback on write errors.
```

## `tzero/tzero_semantic_merge.py`

**Source:** [tzero/tzero_semantic_merge.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_semantic_merge.py#L1)<br>
**Source size:** 213 lines | 2 classes | 7 functions

**Module docstring:**

```text

Siber Akademi — T-Zero AST Semantic 3-Way Merge & Conflict Healer.
Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only

Performs AST-aware 3-way code merging and automated resolution of git conflict blocks.
Safely combines independent function additions, deduplicates polyglot imports,
and eliminates broken syntax markers without relying on external cloud APIs.
100% Free, Zero External Dependencies, 100% Zero-Leak Certified.

```

### `MergeResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_semantic_merge.py:22-29](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_semantic_merge.py#L22-L29)

**Declaration:**

```python
class MergeResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTSemanticMerger`

**Kind:** Class<br>
**Source:** [tzero/tzero_semantic_merge.py:32-208](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_semantic_merge.py#L32-L208)

**Declaration:**

```python
class ASTSemanticMerger:
```

**Source docstring:**

```text
Semantic AST-aware 3-way merger and git conflict block healer.
```

### `ASTSemanticMerger._find_conflict_blocks`

**Kind:** Method<br>
**Source:** [tzero/tzero_semantic_merge.py:38-65](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_semantic_merge.py#L38-L65)

**Signature:**

```python
def _find_conflict_blocks(cls, text: str) -> List[Tuple[str, str, str]]:
```

**Source docstring:**

```text
Scans text linearly O(N) for git conflict blocks without regex backtracking.
```

### `ASTSemanticMerger.has_conflict_markers`

**Kind:** Method<br>
**Source:** [tzero/tzero_semantic_merge.py:68-70](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_semantic_merge.py#L68-L70)

**Signature:**

```python
def has_conflict_markers(cls, text: str) -> bool:
```

**Source docstring:**

```text
Returns True if file contains standard git conflict markers.
```

### `ASTSemanticMerger.extract_ast_symbols`

**Kind:** Method<br>
**Source:** [tzero/tzero_semantic_merge.py:73-95](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_semantic_merge.py#L73-L95)

**Signature:**

```python
def extract_ast_symbols(cls, code: str) -> Dict[str, str]:
```

**Source docstring:**

```text
Extracts top-level functions, classes, and imports as symbol_name -> code string.
```

### `ASTSemanticMerger.heal_conflict_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_semantic_merge.py:98-182](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_semantic_merge.py#L98-L182)

**Signature:**

```python
def heal_conflict_file(cls, content: str) -> MergeResult:
```

**Source docstring:**

```text

        Scans content for git conflict blocks (<<<<<<< ... ======= ... >>>>>>>)
        and attempts semantic AST healing.

```

### `ASTSemanticMerger.heal_file_on_disk`

**Kind:** Method<br>
**Source:** [tzero/tzero_semantic_merge.py:185-195](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_semantic_merge.py#L185-L195)

**Signature:**

```python
def heal_file_on_disk(cls, file_path: str, write_in_place: bool = True) -> MergeResult:
```

**Source docstring:**

```text
Reads a file with git conflict markers, heals it, and optionally overwrites it.
```

### `ASTSemanticMerger.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_semantic_merge.py:198-208](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_semantic_merge.py#L198-L208)

**Signature:**

```python
def render_cli(cls, res: MergeResult, file_hint: str = 'file'):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `heal_conflicts`

**Kind:** Function<br>
**Source:** [tzero/tzero_semantic_merge.py:211-213](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_semantic_merge.py#L211-L213)

**Signature:**

```python
def heal_conflicts(content: str) -> MergeResult:
```

**Source docstring:**

```text
Convenience functional interface.
```

## `tzero/tzero_task_benchmark.py`

**Source:** [tzero/tzero_task_benchmark.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L1)<br>
**Source size:** 506 lines | 4 classes | 10 functions

**Module docstring:**

```text

T-Zero Task-Completion & Real Tokenizer Benchmark Engine
=========================================================
Empirically benchmarks token reduction and task-completion correctness
comparing Raw Codebase Ingestion against T-Zero Tier-2 Smart Skeletons.
Uses official BPE tokenizer (tiktoken cl100k_base / o200k_base) for exact token counts.

Author: Siber Akademi ([redacted])
License: MIT

```

### `count_bpe_tokens`

**Kind:** Function<br>
**Source:** [tzero/tzero_task_benchmark.py:32-40](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L32-L40)

**Signature:**

```python
def count_bpe_tokens(text: str, model_encoding: str = 'cl100k_base') -> int:
```

**Source docstring:**

```text
Calculates exact BPE tokens using tiktoken if available, else standard char/4 fallback.
```

### `detect_installed_ollama_model`

**Kind:** Function<br>
**Source:** [tzero/tzero_task_benchmark.py:43-58](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L43-L58)

**Signature:**

```python
def detect_installed_ollama_model(ollama_url: str = 'http://127.0.0.1:11434') -> Optional[str]:
```

**Source docstring:**

```text
Auto-detects already installed models on local Ollama without triggering any downloads.
```

### `TaskEvaluationResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_task_benchmark.py:62-73](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L62-L73)

**Declaration:**

```python
class TaskEvaluationResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TaskBenchmarkReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_task_benchmark.py:77-86](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L77-L86)

**Declaration:**

```python
class TaskBenchmarkReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TaskCompletionBenchmark`

**Kind:** Class<br>
**Source:** [tzero/tzero_task_benchmark.py:89-481](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L89-L481)

**Declaration:**

```python
class TaskCompletionBenchmark:
```

**Source docstring:**

```text

    Evaluates whether an AI coding agent with signature-only surrounding context
    (T-Zero Tier-2 Smart Skeleton) can successfully synthesize correct, valid,
    and non-hallucinated code compared to raw full-file context ingestion.

```

### `TaskCompletionBenchmark.prune_to_ast_skeleton`

**Kind:** Method<br>
**Source:** [tzero/tzero_task_benchmark.py:246-277](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L246-L277)

**Signature:**

```python
def prune_to_ast_skeleton(cls, python_code: str) -> str:
```

**Source docstring:**

```text
Prunes function/method bodies to docstrings & ellipsis, preserving full signatures & types.
```

### `TaskCompletionBenchmark.prune_to_ast_skeleton.SkeletonPruner`

**Kind:** Class<br>
**Source:** [tzero/tzero_task_benchmark.py:253-273](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L253-L273)

**Declaration:**

```python
class SkeletonPruner(ast.NodeTransformer):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TaskCompletionBenchmark.prune_to_ast_skeleton.SkeletonPruner.visit_FunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_task_benchmark.py:254-263](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L254-L263)

**Signature:**

```python
def visit_FunctionDef(self, node):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TaskCompletionBenchmark.prune_to_ast_skeleton.SkeletonPruner.visit_AsyncFunctionDef`

**Kind:** Method<br>
**Source:** [tzero/tzero_task_benchmark.py:265-273](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L265-L273)

**Signature:**

```python
def visit_AsyncFunctionDef(self, node):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TaskCompletionBenchmark.evaluate_all`

**Kind:** Method<br>
**Source:** [tzero/tzero_task_benchmark.py:280-282](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L280-L282)

**Signature:**

```python
def evaluate_all(cls) -> TaskBenchmarkReport:
```

**Source docstring:**

```text
Executes standard 3-task offline benchmark evaluation.
```

### `TaskCompletionBenchmark._build_adversarial_tasks`

**Kind:** Method<br>
**Source:** [tzero/tzero_task_benchmark.py:285-328](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L285-L328)

**Signature:**

```python
def _build_adversarial_tasks(cls) -> List[Dict[str, str]]:
```

**Source docstring:**

```text
Synthesizes 8 multi-file cross-domain verification tasks for adversarial accuracy audits.
```

### `TaskCompletionBenchmark._query_ollama_implementation`

**Kind:** Method<br>
**Source:** [tzero/tzero_task_benchmark.py:331-361](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L331-L361)

**Signature:**

```python
def _query_ollama_implementation(pruned_dep: str, task_title: str, ollama_model: str, ollama_url: str) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TaskCompletionBenchmark.evaluate_suite`

**Kind:** Method<br>
**Source:** [tzero/tzero_task_benchmark.py:364-461](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L364-L461)

**Signature:**

```python
def evaluate_suite(cls, suite: str = 'core', ollama_model: Optional[str] = None, ollama_url: str = 'http://127.0.0.1:11434/api/generate', limit_tasks: Optional[int] = None) -> TaskBenchmarkReport:
```

**Source docstring:**

```text
Executes benchmark evaluation across 'core' (3 tasks) or 'adversarial' (8 tasks), optionally querying Ollama.
```

### `TaskCompletionBenchmark.format_terminal_summary`

**Kind:** Method<br>
**Source:** [tzero/tzero_task_benchmark.py:464-481](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_task_benchmark.py#L464-L481)

**Signature:**

```python
def format_terminal_summary(cls, report: TaskBenchmarkReport) -> str:
```

**Source docstring:**

```text
Formats ANSI-styled benchmark summary table.
```
