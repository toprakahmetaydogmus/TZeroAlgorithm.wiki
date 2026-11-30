# T-Zero Algorithm Rust Source Reference

> Public declaration and documentation index for both tracked Rust crates.

This catalog reports public item names and adjacent Rust documentation comments. It does not duplicate function bodies or claim that a declaration is available in every Python wheel. Read the linked source for exact behavior.

## `crates/tzero_core/src/ast_pruner.rs`

**Source size:** 505 lines<br>
**Source:** [crates/tzero_core/src/ast_pruner.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/ast_pruner.rs#L1)

**Module docs from source:**

```text
T-Zero Deterministic Multi-Language AST Pruning Engine.
Leverages `tree-sitter` for Python, TypeScript, Rust, and Go to prune function
and method bodies down to `...` while preserving complete type annotations,
signatures, classes, interfaces, structs, and docstrings.
```

### `enum SupportedLanguage`

**Source:** [crates/tzero_core/src/ast_pruner.rs:13](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/ast_pruner.rs#L13)

**Rust doc comments:** none immediately precede this declaration.

### `struct PruneResult`

**Source:** [crates/tzero_core/src/ast_pruner.rs:24](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/ast_pruner.rs#L24)

**Rust doc comments:** none immediately precede this declaration.

### `fn detect_language`

**Source:** [crates/tzero_core/src/ast_pruner.rs:33](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/ast_pruner.rs#L33)

**Rust doc comments:**

```text
Detects the target language from a file extension or language identifier string.
```

### `fn prune_code`

**Source:** [crates/tzero_core/src/ast_pruner.rs:55](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/ast_pruner.rs#L55)

**Rust doc comments:**

```text
Prunes source code using tree-sitter AST parsing for the detected language,
falling back to robust lexical skeletonization if tree-sitter is unavailable or fails.
```

### `fn prune_code_with_stats`

**Source:** [crates/tzero_core/src/ast_pruner.rs:70](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/ast_pruner.rs#L70)

**Rust doc comments:**

```text
Prunes source code and returns detailed metrics including line reduction ratio.
```

### `fn compute_sum`

**Source:** [crates/tzero_core/src/ast_pruner.rs:464](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/ast_pruner.rs#L464)

**Rust doc comments:** none immediately precede this declaration.

**Indexed public declarations:** 6

## `crates/tzero_core/src/bm25_search.rs`

**Source size:** 241 lines<br>
**Source:** [crates/tzero_core/src/bm25_search.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/bm25_search.rs#L1)

**Module docs from source:**

```text
High-Performance Local BM25 Hybrid Code Search Engine in Rust.
Tokenizes code identifiers (camelCase, snake_case), builds an in-memory inverted index,
and scores documents/snippets using Okapi BM25 ($k_1=1.2, b=0.75$) with zero cloud APIs.
```

### `struct SearchDocument`

**Source:** [crates/tzero_core/src/bm25_search.rs:13](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/bm25_search.rs#L13)

**Rust doc comments:** none immediately precede this declaration.

### `struct SearchResult`

**Source:** [crates/tzero_core/src/bm25_search.rs:21](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/bm25_search.rs#L21)

**Rust doc comments:** none immediately precede this declaration.

### `fn tokenize_code`

**Source:** [crates/tzero_core/src/bm25_search.rs:29](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/bm25_search.rs#L29)

**Rust doc comments:**

```text
Splits camelCase, PascalCase, snake_case, and kebab-case tokens into normalized lowercase terms.
```

### `struct Bm25Index`

**Source:** [crates/tzero_core/src/bm25_search.rs:66](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/bm25_search.rs#L66)

**Rust doc comments:**

```text
In-Memory Okapi BM25 Index.
```

### `fn new`

**Source:** [crates/tzero_core/src/bm25_search.rs:78](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/bm25_search.rs#L78)

**Rust doc comments:**

```text
Creates a new BM25 index with default Okapi parameters ($k_1=1.2, b=0.75$).
```

### `fn index_documents`

**Source:** [crates/tzero_core/src/bm25_search.rs:91](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/bm25_search.rs#L91)

**Rust doc comments:**

```text
Indexes a collection of documents in one pass.
```

### `fn idf`

**Source:** [crates/tzero_core/src/bm25_search.rs:126](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/bm25_search.rs#L126)

**Rust doc comments:**

```text
Computes Inverse Document Frequency (IDF) with Robertson-Sparck-Jones smoothing.
```

### `fn search`

**Source:** [crates/tzero_core/src/bm25_search.rs:136](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/bm25_search.rs#L136)

**Rust doc comments:**

```text
Searches the index with a query and returns top-K ranked results.
```

**Indexed public declarations:** 8

## `crates/tzero_core/src/boundary_guard.rs`

**Source size:** 215 lines<br>
**Source:** [crates/tzero_core/src/boundary_guard.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/boundary_guard.rs#L1)

**Module docs from source:**

```text
T-Zero Architectural Boundary Guard & Rules Enforcer.
Enforces strict inward-only layered architecture, detects circular dependencies,
and guards against banned imports and architectural erosion.
```

### `enum ArchLayer`

**Source:** [crates/tzero_core/src/boundary_guard.rs:12](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/boundary_guard.rs#L12)

**Rust doc comments:** none immediately precede this declaration.

### `fn from_str`

**Source:** [crates/tzero_core/src/boundary_guard.rs:22](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/boundary_guard.rs#L22)

**Rust doc comments:** none immediately precede this declaration.

### `fn can_depend_on`

**Source:** [crates/tzero_core/src/boundary_guard.rs:38](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/boundary_guard.rs#L38)

**Rust doc comments:**

```text
Allowed inward dependencies: Presentation -> Business -> Persistence / Utils.
```

### `struct BoundaryViolation`

**Source:** [crates/tzero_core/src/boundary_guard.rs:50](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/boundary_guard.rs#L50)

**Rust doc comments:** none immediately precede this declaration.

### `struct CircularDependency`

**Source:** [crates/tzero_core/src/boundary_guard.rs:60](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/boundary_guard.rs#L60)

**Rust doc comments:** none immediately precede this declaration.

### `struct BoundaryReport`

**Source:** [crates/tzero_core/src/boundary_guard.rs:66](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/boundary_guard.rs#L66)

**Rust doc comments:** none immediately precede this declaration.

### `fn enforce_boundaries`

**Source:** [crates/tzero_core/src/boundary_guard.rs:76](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/boundary_guard.rs#L76)

**Rust doc comments:**

```text
Enforces architectural boundary rules across an edge list (source -> target).
```

**Indexed public declarations:** 7

## `crates/tzero_core/src/complexity.rs`

**Source size:** 204 lines<br>
**Source:** [crates/tzero_core/src/complexity.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/complexity.rs#L1)

**Module docs from source:**

```text
High-Performance AST Cyclomatic & Cognitive Complexity Engine in Rust.
Calculates McCabe cyclomatic complexity, Sonar-style cognitive complexity,
Halstead volume approximations, and Maintainability Index (MI 0-100).
```

### `struct FunctionComplexity`

**Source:** [crates/tzero_core/src/complexity.rs:13](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/complexity.rs#L13)

**Rust doc comments:** none immediately precede this declaration.

### `struct ClassComplexity`

**Source:** [crates/tzero_core/src/complexity.rs:25](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/complexity.rs#L25)

**Rust doc comments:** none immediately precede this declaration.

### `struct FileComplexityReport`

**Source:** [crates/tzero_core/src/complexity.rs:37](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/complexity.rs#L37)

**Rust doc comments:** none immediately precede this declaration.

### `fn calculate_cyclomatic_complexity`

**Source:** [crates/tzero_core/src/complexity.rs:52](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/complexity.rs#L52)

**Rust doc comments:**

```text
Calculates cyclomatic complexity by identifying decision branching points.
```

### `fn calculate_cognitive_complexity`

**Source:** [crates/tzero_core/src/complexity.rs:79](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/complexity.rs#L79)

**Rust doc comments:**

```text
Calculates cognitive complexity with nesting penalties.
```

### `fn calculate_maintainability_index`

**Source:** [crates/tzero_core/src/complexity.rs:114](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/complexity.rs#L114)

**Rust doc comments:**

```text
Computes Maintainability Index (MI 0-100) using SEI standard formula:
MI = max(0, (171 - 5.2 * ln(V) - 0.23 * CC - 16.2 * ln(LOC)) / 171 * 100)
```

### `fn mi_to_rating`

**Source:** [crates/tzero_core/src/complexity.rs:126](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/complexity.rs#L126)

**Rust doc comments:**

```text
Assigns health rating based on Maintainability Index:
A >= 85 (Good), B >= 65 (Fair), C >= 50 (Warning), D < 50 (Critical).
```

### `fn analyze_file_complexity`

**Source:** [crates/tzero_core/src/complexity.rs:139](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/complexity.rs#L139)

**Rust doc comments:**

```text
Evaluates complete file health and technical debt.
```

**Indexed public declarations:** 8

## `crates/tzero_core/src/context_tree.rs`

**Source size:** 295 lines<br>
**Source:** [crates/tzero_core/src/context_tree.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/context_tree.rs#L1)

**Module docs from source:**

```text
T-Zero Multi-Tier Hierarchical AST Context Tree Engine.
Scans codebases recursively and builds compact Tier 1-4 representations
delivering up to 95% token reduction for LLM context windows.
```

### `enum ContextTier`

**Source:** [crates/tzero_core/src/context_tree.rs:18](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/context_tree.rs#L18)

**Rust doc comments:** none immediately precede this declaration.

### `fn from_u32`

**Source:** [crates/tzero_core/src/context_tree.rs:30](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/context_tree.rs#L30)

**Rust doc comments:** none immediately precede this declaration.

### `struct FileContextNode`

**Source:** [crates/tzero_core/src/context_tree.rs:42](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/context_tree.rs#L42)

**Rust doc comments:** none immediately precede this declaration.

### `struct ContextTreeResult`

**Source:** [crates/tzero_core/src/context_tree.rs:55](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/context_tree.rs#L55)

**Rust doc comments:** none immediately precede this declaration.

### `fn build_context_tree`

**Source:** [crates/tzero_core/src/context_tree.rs:78](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/context_tree.rs#L78)

**Rust doc comments:**

```text
Recursively scans directory and builds multi-tier AST context tree.
```

**Indexed public declarations:** 5

## `crates/tzero_core/src/contracts.rs`

**Source size:** 225 lines<br>
**Source:** [crates/tzero_core/src/contracts.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/contracts.rs#L1)

**Module docs from source:**

```text
Autonomous AST Public API Contract & Semantic Versioning Guardian in Rust.
Inspects function signatures and public symbols between revisions, identifying breaking
changes (removed symbols, non-default parameters) and recommending SemVer bumps.
```

### `enum SemVerBump`

**Source:** [crates/tzero_core/src/contracts.rs:13](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/contracts.rs#L13)

**Rust doc comments:** none immediately precede this declaration.

### `fn as_str`

**Source:** [crates/tzero_core/src/contracts.rs:20](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/contracts.rs#L20)

**Rust doc comments:** none immediately precede this declaration.

### `struct ContractDiff`

**Source:** [crates/tzero_core/src/contracts.rs:31](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/contracts.rs#L31)

**Rust doc comments:** none immediately precede this declaration.

### `struct ContractReport`

**Source:** [crates/tzero_core/src/contracts.rs:40](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/contracts.rs#L40)

**Rust doc comments:** none immediately precede this declaration.

### `struct ParameterSignature`

**Source:** [crates/tzero_core/src/contracts.rs:50](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/contracts.rs#L50)

**Rust doc comments:** none immediately precede this declaration.

### `fn compare_api_contracts`

**Source:** [crates/tzero_core/src/contracts.rs:56](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/contracts.rs#L56)

**Rust doc comments:**

```text
Compares public function signatures between two source code snapshots.
```

**Indexed public declarations:** 6

## `crates/tzero_core/src/duplicity.rs`

**Source size:** 117 lines<br>
**Source:** [crates/tzero_core/src/duplicity.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/duplicity.rs#L1)

**Module docs from source:**

```text
High-Performance Code Duplication & Clone Scanner in Rust.
Scans files with a sliding window across normalized lines/tokens to detect
copy-pasted code blocks (>= 6 lines) with 100% deterministic hashing.
```

### `struct DuplicateBlock`

**Source:** [crates/tzero_core/src/duplicity.rs:14](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/duplicity.rs#L14)

**Rust doc comments:** none immediately precede this declaration.

### `struct DuplicityReport`

**Source:** [crates/tzero_core/src/duplicity.rs:25](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/duplicity.rs#L25)

**Rust doc comments:** none immediately precede this declaration.

### `fn find_code_duplicity`

**Source:** [crates/tzero_core/src/duplicity.rs:34](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/duplicity.rs#L34)

**Rust doc comments:**

```text
Scans multiple files for identical code blocks of length >= min_lines (default 6).
```

**Indexed public declarations:** 3

## `crates/tzero_core/src/entropy_guard.rs`

**Source size:** 320 lines<br>
**Source:** [crates/tzero_core/src/entropy_guard.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L1)

**Module docs from source:**

```text
T-Zero Zero-Leak Shannon Entropy Mathematical Security Guard.
Computes mathematical information entropy H(S) to detect un-prefixed cryptographic
keys, raw tokens, and credentials in sub-50ms latency with 100% Zero-Leak compliance.
```

### `const MIN_ENTROPY_THRESHOLD`

**Source:** [crates/tzero_core/src/entropy_guard.rs:12](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L12)

**Rust doc comments:**

```text
Canonical Shannon entropy threshold for secret detection ($H \ge 4.75$).
```

### `const MIN_ENTROPY_LENGTH`

**Source:** [crates/tzero_core/src/entropy_guard.rs:15](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L15)

**Rust doc comments:**

```text
Minimum string length for entropy-based anomaly evaluation (28 chars).
```

### `const COMMON_ENTROPY_WHITELIST`

**Source:** [crates/tzero_core/src/entropy_guard.rs:18](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L18)

**Rust doc comments:**

```text
Common identifiers and MIME strings that exhibit high character variety but are benign.
```

### `const PLACEHOLDER_SUBSTRINGS`

**Source:** [crates/tzero_core/src/entropy_guard.rs:25](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L25)

**Rust doc comments:**

```text
Known placeholder substrings that indicate mock or documentation credentials.
```

### `struct EntropyFinding`

**Source:** [crates/tzero_core/src/entropy_guard.rs:34](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L34)

**Rust doc comments:** none immediately precede this declaration.

### `fn calculate_shannon_entropy`

**Source:** [crates/tzero_core/src/entropy_guard.rs:47](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L47)

**Rust doc comments:**

```text
Calculates Shannon entropy $H = -\sum p_i \log_2(p_i)$ over character frequencies.
Exactly matches Python `calculate_shannon_entropy` in `tzero_security.py`.
```

### `fn calculate_shannon_entropy_bytes`

**Source:** [crates/tzero_core/src/entropy_guard.rs:76](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L76)

**Rust doc comments:**

```text
Fast bitwise/byte frequency Shannon entropy calculation for raw byte slices.
```

### `fn is_placeholder`

**Source:** [crates/tzero_core/src/entropy_guard.rs:100](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L100)

**Rust doc comments:**

```text
Checks whether a given string is a benign template placeholder.
```

### `fn is_whitelisted`

**Source:** [crates/tzero_core/src/entropy_guard.rs:106](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L106)

**Rust doc comments:**

```text
Checks whether a given string is on the benign entropy whitelist.
```

### `fn scan_entropy_secrets`

**Source:** [crates/tzero_core/src/entropy_guard.rs:112](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L112)

**Rust doc comments:**

```text
High-speed mathematical scanner that analyzes text for candidate high-entropy secrets.
```

### `fn redact_entropy_secrets`

**Source:** [crates/tzero_core/src/entropy_guard.rs:210](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/entropy_guard.rs#L210)

**Rust doc comments:**

```text
Redacts in-memory quoted high-entropy secrets without corrupting UTF-8 multibyte characters.
```

**Indexed public declarations:** 11

## `crates/tzero_core/src/fuzzy_matcher.rs`

**Source size:** 112 lines<br>
**Source:** [crates/tzero_core/src/fuzzy_matcher.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/fuzzy_matcher.rs#L1)

**Module docs from source:**

```text
Ultra-Fast Damerau-Levenshtein Fuzzy Matcher & String Distance in Rust.
Computes string distance and similarity metrics with transposition handling
for symbol typo correction, fuzzy patching, and AST alignment.
```

### `struct FuzzyMatch`

**Source:** [crates/tzero_core/src/fuzzy_matcher.rs:12](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/fuzzy_matcher.rs#L12)

**Rust doc comments:** none immediately precede this declaration.

### `fn damerau_levenshtein_distance`

**Source:** [crates/tzero_core/src/fuzzy_matcher.rs:19](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/fuzzy_matcher.rs#L19)

**Rust doc comments:**

```text
Computes Damerau-Levenshtein distance with adjacent transposition support.
```

### `fn fuzzy_similarity`

**Source:** [crates/tzero_core/src/fuzzy_matcher.rs:61](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/fuzzy_matcher.rs#L61)

**Rust doc comments:**

```text
Calculates normalized similarity ratio in range [0.0, 1.0].
```

### `fn fuzzy_symbol_search`

**Source:** [crates/tzero_core/src/fuzzy_matcher.rs:72](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/fuzzy_matcher.rs#L72)

**Rust doc comments:**

```text
Searches a list of candidates and returns matches above threshold, sorted by similarity.
```

**Indexed public declarations:** 4

## `crates/tzero_core/src/hallucination_guard.rs`

**Source size:** 211 lines<br>
**Source:** [crates/tzero_core/src/hallucination_guard.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/hallucination_guard.rs#L1)

**Module docs from source:**

```text
T-Zero AST Hallucination Guard & Proof Engine.
Eliminates AI coding hallucinations before code is committed by validating
imported modules, class names, and function call signatures against the workspace AST symbol map.
```

### `struct HallucinatedSymbol`

**Source:** [crates/tzero_core/src/hallucination_guard.rs:15](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/hallucination_guard.rs#L15)

**Rust doc comments:** none immediately precede this declaration.

### `struct HallucinationReport`

**Source:** [crates/tzero_core/src/hallucination_guard.rs:24](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/hallucination_guard.rs#L24)

**Rust doc comments:** none immediately precede this declaration.

### `fn verify_hallucinations`

**Source:** [crates/tzero_core/src/hallucination_guard.rs:44](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/hallucination_guard.rs#L44)

**Rust doc comments:**

```text
Validates proposed code against a slice of known valid repository symbols.
```

**Indexed public declarations:** 3

## `crates/tzero_core/src/lib.rs`

**Source size:** 211 lines<br>
**Source:** [crates/tzero_core/src/lib.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L1)

**Module docs from source:**

```text
T-Zero Turbo Rust Hybrid Core Engine (v12.3.4)
Ultra-High Performance Multi-Language AST Pruning, Shannon Entropy Zero-Leak Guard & BPE Tokenizer.
Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only
```

### `mod ast_pruner`

**Source:** [crates/tzero_core/src/lib.rs:15](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L15)

**Rust doc comments:** none immediately precede this declaration.

### `mod bm25_search`

**Source:** [crates/tzero_core/src/lib.rs:16](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L16)

**Rust doc comments:** none immediately precede this declaration.

### `mod boundary_guard`

**Source:** [crates/tzero_core/src/lib.rs:17](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L17)

**Rust doc comments:** none immediately precede this declaration.

### `mod complexity`

**Source:** [crates/tzero_core/src/lib.rs:18](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L18)

**Rust doc comments:** none immediately precede this declaration.

### `mod context_tree`

**Source:** [crates/tzero_core/src/lib.rs:19](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L19)

**Rust doc comments:** none immediately precede this declaration.

### `mod contracts`

**Source:** [crates/tzero_core/src/lib.rs:20](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L20)

**Rust doc comments:** none immediately precede this declaration.

### `mod duplicity`

**Source:** [crates/tzero_core/src/lib.rs:21](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L21)

**Rust doc comments:** none immediately precede this declaration.

### `mod entropy_guard`

**Source:** [crates/tzero_core/src/lib.rs:22](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L22)

**Rust doc comments:** none immediately precede this declaration.

### `mod fuzzy_matcher`

**Source:** [crates/tzero_core/src/lib.rs:23](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L23)

**Rust doc comments:** none immediately precede this declaration.

### `mod hallucination_guard`

**Source:** [crates/tzero_core/src/lib.rs:24](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L24)

**Rust doc comments:** none immediately precede this declaration.

### `mod mcp_server`

**Source:** [crates/tzero_core/src/lib.rs:25](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L25)

**Rust doc comments:** none immediately precede this declaration.

### `mod pagerank`

**Source:** [crates/tzero_core/src/lib.rs:26](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L26)

**Rust doc comments:** none immediately precede this declaration.

### `mod python_bindings`

**Source:** [crates/tzero_core/src/lib.rs:27](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L27)

**Rust doc comments:** none immediately precede this declaration.

### `mod reachability`

**Source:** [crates/tzero_core/src/lib.rs:28](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L28)

**Rust doc comments:** none immediately precede this declaration.

### `mod symbol_graph`

**Source:** [crates/tzero_core/src/lib.rs:29](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L29)

**Rust doc comments:** none immediately precede this declaration.

### `mod token_cost`

**Source:** [crates/tzero_core/src/lib.rs:30](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L30)

**Rust doc comments:** none immediately precede this declaration.

### `mod tokenizer`

**Source:** [crates/tzero_core/src/lib.rs:31](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L31)

**Rust doc comments:** none immediately precede this declaration.

### `fn fnv1a_hash64_bytes`

**Source:** [crates/tzero_core/src/lib.rs:66](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L66)

**Rust doc comments:**

```text
Deterministic 64-bit FNV-1a hash matching Python `RustCoreBridge.fnv1a_hash`.
```

### `fn jaccard_shingles_bytes`

**Source:** [crates/tzero_core/src/lib.rs:76](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L76)

**Rust doc comments:**

```text
Deterministic byte n-gram Jaccard similarity in [0.0, 1.0].
```

### `fn tzero_fnv1a_hash64`

**Source:** [crates/tzero_core/src/lib.rs:113](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L113)

**Rust doc comments:** none immediately precede this declaration.

### `fn tzero_jaccard_shingles_f64`

**Source:** [crates/tzero_core/src/lib.rs:128](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L128)

**Rust doc comments:** none immediately precede this declaration.

### `fn tzero_shannon_entropy`

**Source:** [crates/tzero_core/src/lib.rs:150](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L150)

**Rust doc comments:** none immediately precede this declaration.

### `fn tzero_damerau_levenshtein`

**Source:** [crates/tzero_core/src/lib.rs:168](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L168)

**Rust doc comments:** none immediately precede this declaration.

### `fn tzero_fuzzy_similarity_f64`

**Source:** [crates/tzero_core/src/lib.rs:189](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/lib.rs#L189)

**Rust doc comments:** none immediately precede this declaration.

**Indexed public declarations:** 24

## `crates/tzero_core/src/main.rs`

**Source size:** 275 lines<br>
**Source:** [crates/tzero_core/src/main.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/main.rs#L1)

**Module docs from source:**

```text
T-Zero Turbo Rust Native CLI (`tzero-core`).
Standalone high-performance binary for deterministic AST pruning, Shannon entropy auditing,
cyclomatic complexity computation, API contract guarding, context tree generation,
architectural boundaries enforcement, and native stdio MCP server daemon.
```

No matching `pub` declarations were found by the lightweight indexer.

## `crates/tzero_core/src/mcp_server.rs`

**Source size:** 404 lines<br>
**Source:** [crates/tzero_core/src/mcp_server.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/mcp_server.rs#L1)

**Module docs from source:**

```text
T-Zero Native JSON-RPC 2.0 Model Context Protocol (MCP) Server.
Embedded lightweight stdio MCP daemon exposing all AST context engineering,
Shannon entropy zero-leak auditing, and code complexity tools natively without Python.
```

### `fn run_mcp_stdio_server`

**Source:** [crates/tzero_core/src/mcp_server.rs:24](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/mcp_server.rs#L24)

**Rust doc comments:** none immediately precede this declaration.

**Indexed public declarations:** 1

## `crates/tzero_core/src/pagerank.rs`

**Source size:** 152 lines<br>
**Source:** [crates/tzero_core/src/pagerank.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/pagerank.rs#L1)

**Module docs from source:**

```text
High-Performance Graph PageRank & Architectural Backbone Analyzer in Rust.
Implements power-iteration PageRank ($d=0.85, \epsilon=10^{-6}$) over extracted
dependency and call edges to discover module centrality and architectural cores.
```

### `struct PageRankResult`

**Source:** [crates/tzero_core/src/pagerank.rs:14](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/pagerank.rs#L14)

**Rust doc comments:** none immediately precede this declaration.

### `fn compute_pagerank`

**Source:** [crates/tzero_core/src/pagerank.rs:25](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/pagerank.rs#L25)

**Rust doc comments:**

```text
Power-iteration PageRank algorithm:
PR(u) = (1 - d) / N + d * sum_{v in In(u)} (PR(v) / Out(v))
Handles dangling nodes (teleportation) and guarantees convergence.
```

**Indexed public declarations:** 2

## `crates/tzero_core/src/python_bindings.rs`

**Source size:** 621 lines<br>
**Source:** [crates/tzero_core/src/python_bindings.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L1)

**Module docs from source:**

```text
PyO3 Native Python Bindings for T-Zero Turbo Rust Core.
Exposes tree-sitter AST pruner, Shannon entropy scanner, BPE tokenizer,
cyclomatic & cognitive complexity, PageRank centrality, reachability,
API contract guardian, and code duplicity detection to Python.
```

### `fn py_calculate_shannon_entropy`

**Source:** [crates/tzero_core/src/python_bindings.rs:41](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L41)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_scan_entropy_secrets`

**Source:** [crates/tzero_core/src/python_bindings.rs:48](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L48)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_redact_entropy_secrets`

**Source:** [crates/tzero_core/src/python_bindings.rs:77](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L77)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_prune_ast`

**Source:** [crates/tzero_core/src/python_bindings.rs:84](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L84)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_prune_ast_stats`

**Source:** [crates/tzero_core/src/python_bindings.rs:92](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L92)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_count_bpe_tokens`

**Source:** [crates/tzero_core/src/python_bindings.rs:111](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L111)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_fnv1a_hash`

**Source:** [crates/tzero_core/src/python_bindings.rs:119](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L119)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_shingle_similarity`

**Source:** [crates/tzero_core/src/python_bindings.rs:126](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L126)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_bm25_search`

**Source:** [crates/tzero_core/src/python_bindings.rs:134](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L134)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_extract_symbols`

**Source:** [crates/tzero_core/src/python_bindings.rs:169](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L169)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_calculate_cyclomatic_complexity`

**Source:** [crates/tzero_core/src/python_bindings.rs:205](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L205)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_calculate_cognitive_complexity`

**Source:** [crates/tzero_core/src/python_bindings.rs:213](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L213)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_analyze_file_complexity`

**Source:** [crates/tzero_core/src/python_bindings.rs:220](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L220)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_compute_pagerank`

**Source:** [crates/tzero_core/src/python_bindings.rs:244](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L244)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_analyze_reachability`

**Source:** [crates/tzero_core/src/python_bindings.rs:278](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L278)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_compare_api_contracts`

**Source:** [crates/tzero_core/src/python_bindings.rs:324](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L324)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_find_code_duplicity`

**Source:** [crates/tzero_core/src/python_bindings.rs:350](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L350)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_damerau_levenshtein`

**Source:** [crates/tzero_core/src/python_bindings.rs:393](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L393)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_fuzzy_similarity`

**Source:** [crates/tzero_core/src/python_bindings.rs:400](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L400)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_fuzzy_symbol_search`

**Source:** [crates/tzero_core/src/python_bindings.rs:407](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L407)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_build_context_tree`

**Source:** [crates/tzero_core/src/python_bindings.rs:437](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L437)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_enforce_boundaries`

**Source:** [crates/tzero_core/src/python_bindings.rs:459](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L459)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_verify_hallucinations`

**Source:** [crates/tzero_core/src/python_bindings.rs:517](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L517)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_estimate_costs`

**Source:** [crates/tzero_core/src/python_bindings.rs:554](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L554)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_is_native`

**Source:** [crates/tzero_core/src/python_bindings.rs:579](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L579)

**Rust doc comments:** none immediately precede this declaration.

### `fn py_core_version`

**Source:** [crates/tzero_core/src/python_bindings.rs:586](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L586)

**Rust doc comments:** none immediately precede this declaration.

### `fn register_python_bindings`

**Source:** [crates/tzero_core/src/python_bindings.rs:591](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/python_bindings.rs#L591)

**Rust doc comments:**

```text
Registers all Python functions onto the target PyModule bound handle.
```

**Indexed public declarations:** 27

## `crates/tzero_core/src/reachability.rs`

**Source size:** 141 lines<br>
**Source:** [crates/tzero_core/src/reachability.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/reachability.rs#L1)

**Module docs from source:**

```text
Multi-Module AST Call-Graph Reachability & Dead Code Pruner in Rust.
Traverses symbol call-trees from root entrypoints using BFS/DFS, discovering reachable
call paths and pruning unused, orphan functions to produce zero-waste LLM contexts.
```

### `struct ReachabilityReport`

**Source:** [crates/tzero_core/src/reachability.rs:14](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/reachability.rs#L14)

**Rust doc comments:** none immediately precede this declaration.

### `fn analyze_reachability`

**Source:** [crates/tzero_core/src/reachability.rs:24](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/reachability.rs#L24)

**Rust doc comments:**

```text
Identifies reachable and dead symbols starting from specified entrypoints.
```

**Indexed public declarations:** 2

## `crates/tzero_core/src/symbol_graph.rs`

**Source size:** 203 lines<br>
**Source:** [crates/tzero_core/src/symbol_graph.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/symbol_graph.rs#L1)

**Module docs from source:**

```text
High-Performance AST Symbol & Dependency Graph Extractor in Rust.
Extracts top-level classes, functions, interfaces, and module imports
across Python, TypeScript, Rust, and Go codebases.
```

### `struct SymbolRecord`

**Source:** [crates/tzero_core/src/symbol_graph.rs:13](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/symbol_graph.rs#L13)

**Rust doc comments:** none immediately precede this declaration.

### `struct DependencyEdge`

**Source:** [crates/tzero_core/src/symbol_graph.rs:23](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/symbol_graph.rs#L23)

**Rust doc comments:** none immediately precede this declaration.

### `struct GraphAnalysisResult`

**Source:** [crates/tzero_core/src/symbol_graph.rs:31](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/symbol_graph.rs#L31)

**Rust doc comments:** none immediately precede this declaration.

### `fn extract_symbols_from_source`

**Source:** [crates/tzero_core/src/symbol_graph.rs:40](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/symbol_graph.rs#L40)

**Rust doc comments:**

```text
Simple regex-free line-based fast symbol scanner for multi-language files.
```

### `fn compute_centrality`

**Source:** [crates/tzero_core/src/symbol_graph.rs:168](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/symbol_graph.rs#L168)

**Rust doc comments:**

```text
Computes in-degree centrality for nodes in the dependency graph.
```

**Indexed public declarations:** 5

## `crates/tzero_core/src/token_cost.rs`

**Source size:** 151 lines<br>
**Source:** [crates/tzero_core/src/token_cost.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/token_cost.rs#L1)

**Module docs from source:**

```text
T-Zero Token Cost & Multi-Model Financial ROI Engine.
Computes exact API dollar costs and team ROI savings across OpenAI,
Anthropic, Google Gemini, and DeepSeek model architectures.
```

### `struct ModelPricing`

**Source:** [crates/tzero_core/src/token_cost.rs:11](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/token_cost.rs#L11)

**Rust doc comments:** none immediately precede this declaration.

### `struct TokenCostEstimate`

**Source:** [crates/tzero_core/src/token_cost.rs:19](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/token_cost.rs#L19)

**Rust doc comments:** none immediately precede this declaration.

### `struct ModelComparisonReport`

**Source:** [crates/tzero_core/src/token_cost.rs:31](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/token_cost.rs#L31)

**Rust doc comments:** none immediately precede this declaration.

### `fn get_standard_pricing`

**Source:** [crates/tzero_core/src/token_cost.rs:44](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/token_cost.rs#L44)

**Rust doc comments:** none immediately precede this declaration.

### `fn estimate_cost_for_model`

**Source:** [crates/tzero_core/src/token_cost.rs:59](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/token_cost.rs#L59)

**Rust doc comments:** none immediately precede this declaration.

### `fn compare_all_models`

**Source:** [crates/tzero_core/src/token_cost.rs:80](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/token_cost.rs#L80)

**Rust doc comments:** none immediately precede this declaration.

**Indexed public declarations:** 6

## `crates/tzero_core/src/tokenizer.rs`

**Source size:** 114 lines<br>
**Source:** [crates/tzero_core/src/tokenizer.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/tokenizer.rs#L1)

**Module docs from source:**

```text
T-Zero High-Performance BPE Tokenizer Module.
Integrates `tiktoken-rs` for deterministic, sub-millisecond Byte-Pair Encoding
token counting across OpenAI, Anthropic, Gemini, DeepSeek, and open-weight models.
```

### `fn resolve_encoding_name`

**Source:** [crates/tzero_core/src/tokenizer.rs:23](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/tokenizer.rs#L23)

**Rust doc comments:**

```text
Resolves the canonical BPE encoding name matching Python `count_bpe_tokens`.
```

### `fn fallback_token_estimate`

**Source:** [crates/tzero_core/src/tokenizer.rs:49](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/tokenizer.rs#L49)

**Rust doc comments:** none immediately precede this declaration.

### `fn count_tokens`

**Source:** [crates/tzero_core/src/tokenizer.rs:58](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/tokenizer.rs#L58)

**Rust doc comments:**

```text
Counts BPE tokens for the given text using the resolved model encoding.
```

### `fn count_tokens_by_encoding`

**Source:** [crates/tzero_core/src/tokenizer.rs:68](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_core/src/tokenizer.rs#L68)

**Rust doc comments:**

```text
Counts BPE tokens directly given an encoding name ("o200k_base", "cl100k_base", etc.).
```

**Indexed public declarations:** 4

## `crates/tzero_jarvis_core/src/causal.rs`

**Source size:** 163 lines<br>
**Source:** [crates/tzero_jarvis_core/src/causal.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L1)

**Module docs from source:**

```text
T-ZERO RUST NATIVE CAUSAL & TEMPORAL GRAPH (4D GRAPH)
Developer: [redacted] (Siber Akademi)
Version: 4.4.0
```

### `enum CausalRelation`

**Source:** [crates/tzero_jarvis_core/src/causal.rs:11](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L11)

**Rust doc comments:** none immediately precede this declaration.

### `fn as_str`

**Source:** [crates/tzero_jarvis_core/src/causal.rs:23](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L23)

**Rust doc comments:** none immediately precede this declaration.

### `struct CausalEdge`

**Source:** [crates/tzero_jarvis_core/src/causal.rs:38](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L38)

**Rust doc comments:** none immediately precede this declaration.

### `struct CausalNode`

**Source:** [crates/tzero_jarvis_core/src/causal.rs:47](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L47)

**Rust doc comments:** none immediately precede this declaration.

### `struct CausalTemporalGraph`

**Source:** [crates/tzero_jarvis_core/src/causal.rs:56](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L56)

**Rust doc comments:** none immediately precede this declaration.

### `fn new`

**Source:** [crates/tzero_jarvis_core/src/causal.rs:64](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L64)

**Rust doc comments:** none immediately precede this declaration.

### `fn add_node`

**Source:** [crates/tzero_jarvis_core/src/causal.rs:75](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L75)

**Rust doc comments:** none immediately precede this declaration.

### `fn add_edge`

**Source:** [crates/tzero_jarvis_core/src/causal.rs:90](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L90)

**Rust doc comments:** none immediately precede this declaration.

### `fn get_root_causes`

**Source:** [crates/tzero_jarvis_core/src/causal.rs:110](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L110)

**Rust doc comments:** none immediately precede this declaration.

### `fn compute_rollback_order`

**Source:** [crates/tzero_jarvis_core/src/causal.rs:140](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/causal.rs#L140)

**Rust doc comments:** none immediately precede this declaration.

**Indexed public declarations:** 10

## `crates/tzero_jarvis_core/src/codebook.rs`

**Source size:** 173 lines<br>
**Source:** [crates/tzero_jarvis_core/src/codebook.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/codebook.rs#L1)

**Module docs from source:**

```text
Katman B: Vektör Hashing ve Kuantizasyon Sözlüğü (VQ Codebook)
Developer: [redacted] (Siber Akademi)
Version: 4.2.0
```

### `struct VectorQuantizedCodebook`

**Source:** [crates/tzero_jarvis_core/src/codebook.rs:12](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/codebook.rs#L12)

**Rust doc comments:**

```text
Latent VQ Sözlük Motoru
```

### `fn new`

**Source:** [crates/tzero_jarvis_core/src/codebook.rs:18](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/codebook.rs#L18)

**Rust doc comments:** none immediately precede this declaration.

### `fn register`

**Source:** [crates/tzero_jarvis_core/src/codebook.rs:124](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/codebook.rs#L124)

**Rust doc comments:**

```text
Çizgeyi sözlüğe kaydeder ve tamsayı kodunu (#CODE) döner
```

### `fn register_with_code`

**Source:** [crates/tzero_jarvis_core/src/codebook.rs:156](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/codebook.rs#L156)

**Rust doc comments:** none immediately precede this declaration.

### `fn lookup`

**Source:** [crates/tzero_jarvis_core/src/codebook.rs:164](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/codebook.rs#L164)

**Rust doc comments:** none immediately precede this declaration.

### `fn size`

**Source:** [crates/tzero_jarvis_core/src/codebook.rs:169](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/codebook.rs#L169)

**Rust doc comments:** none immediately precede this declaration.

**Indexed public declarations:** 6

## `crates/tzero_jarvis_core/src/lib.rs`

**Source size:** 87 lines<br>
**Source:** [crates/tzero_jarvis_core/src/lib.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L1)

**Module docs from source:**

```text
T-Zero Jarvis Autonomous Core Engine (Rust Native)
Developer: [redacted] (Siber Akademi)
Version: 6.0.0
```

### `mod triplet`

**Source:** [crates/tzero_jarvis_core/src/lib.rs:11](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L11)

**Rust doc comments:** none immediately precede this declaration.

### `mod codebook`

**Source:** [crates/tzero_jarvis_core/src/lib.rs:12](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L12)

**Rust doc comments:** none immediately precede this declaration.

### `mod reinjection`

**Source:** [crates/tzero_jarvis_core/src/lib.rs:13](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L13)

**Rust doc comments:** none immediately precede this declaration.

### `mod causal`

**Source:** [crates/tzero_jarvis_core/src/lib.rs:14](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L14)

**Rust doc comments:** none immediately precede this declaration.

### `mod search`

**Source:** [crates/tzero_jarvis_core/src/lib.rs:15](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L15)

**Rust doc comments:** none immediately precede this declaration.

### `mod lsh`

**Source:** [crates/tzero_jarvis_core/src/lib.rs:16](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L16)

**Rust doc comments:** none immediately precede this declaration.

### `fn fnv1a_hash64_bytes`

**Source:** [crates/tzero_jarvis_core/src/lib.rs:29](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L29)

**Rust doc comments:**

```text
Deterministic 64-bit FNV-1a hash matching Python `tzero_rust_bridge`.
```

### `fn jaccard_shingles_bytes`

**Source:** [crates/tzero_jarvis_core/src/lib.rs:39](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L39)

**Rust doc comments:**

```text
Deterministic byte n-gram Jaccard similarity in `[0.0, 1.0]`.
```

### `fn tzero_fnv1a_hash64`

**Source:** [crates/tzero_jarvis_core/src/lib.rs:64](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L64)

**Rust doc comments:** none immediately precede this declaration.

### `fn tzero_jaccard_shingles_f64`

**Source:** [crates/tzero_jarvis_core/src/lib.rs:74](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lib.rs#L74)

**Rust doc comments:** none immediately precede this declaration.

**Indexed public declarations:** 10

## `crates/tzero_jarvis_core/src/lsh.rs`

**Source size:** 142 lines<br>
**Source:** [crates/tzero_jarvis_core/src/lsh.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lsh.rs#L1)

**Module docs from source:**

```text
T-ZERO RUST NATIVE SUB-MICROSECOND MINHASH LSH ENGINE
Developer: [redacted] (Siber Akademi)
Version: 4.5.0
```

### `struct RustMinHashSignature`

**Source:** [crates/tzero_jarvis_core/src/lsh.rs:15](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lsh.rs#L15)

**Rust doc comments:** none immediately precede this declaration.

### `fn jaccard_similarity`

**Source:** [crates/tzero_jarvis_core/src/lsh.rs:22](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lsh.rs#L22)

**Rust doc comments:** none immediately precede this declaration.

### `struct RustMinHashLSH`

**Source:** [crates/tzero_jarvis_core/src/lsh.rs:33](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lsh.rs#L33)

**Rust doc comments:** none immediately precede this declaration.

### `fn new`

**Source:** [crates/tzero_jarvis_core/src/lsh.rs:40](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lsh.rs#L40)

**Rust doc comments:** none immediately precede this declaration.

### `fn compute_signature`

**Source:** [crates/tzero_jarvis_core/src/lsh.rs:78](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lsh.rs#L78)

**Rust doc comments:** none immediately precede this declaration.

### `fn insert`

**Source:** [crates/tzero_jarvis_core/src/lsh.rs:99](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lsh.rs#L99)

**Rust doc comments:** none immediately precede this declaration.

### `fn query_near_duplicates`

**Source:** [crates/tzero_jarvis_core/src/lsh.rs:114](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/lsh.rs#L114)

**Rust doc comments:** none immediately precede this declaration.

**Indexed public declarations:** 7

## `crates/tzero_jarvis_core/src/main.rs`

**Source size:** 70 lines<br>
**Source:** [crates/tzero_jarvis_core/src/main.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/main.rs#L1)

**Module docs from source:**

```text
T-Zero Jarvis Autonomous Engine - Standalone Rust Executable
Developer: [redacted] (Siber Akademi)
Version: 4.2.0
```

No matching `pub` declarations were found by the lightweight indexer.

## `crates/tzero_jarvis_core/src/reinjection.rs`

**Source size:** 92 lines<br>
**Source:** [crates/tzero_jarvis_core/src/reinjection.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/reinjection.rs#L1)

**Module docs from source:**

```text
Katman C: Dinamik Çözücü & Soft-Prompt / Virtual KV-Cache Enjeksiyonu
Developer: [redacted] (Siber Akademi)
Version: 4.2.0
```

### `struct CompressionResult`

**Source:** [crates/tzero_jarvis_core/src/reinjection.rs:11](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/reinjection.rs#L11)

**Rust doc comments:** none immediately precede this declaration.

### `struct DynamicVirtualMemoryInjector`

**Source:** [crates/tzero_jarvis_core/src/reinjection.rs:24](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/reinjection.rs#L24)

**Rust doc comments:** none immediately precede this declaration.

### `fn new`

**Source:** [crates/tzero_jarvis_core/src/reinjection.rs:29](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/reinjection.rs#L29)

**Rust doc comments:** none immediately precede this declaration.

### `fn compress_text`

**Source:** [crates/tzero_jarvis_core/src/reinjection.rs:36](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/reinjection.rs#L36)

**Rust doc comments:**

```text
Doğal dili alır; A, B ve C katmanlarından geçirip sanal token üretir
```

### `fn decode_code`

**Source:** [crates/tzero_jarvis_core/src/reinjection.rs:81](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/reinjection.rs#L81)

**Rust doc comments:**

```text
Sanal token kodunu çözüp anlamsal özete dönüştürür
```

**Indexed public declarations:** 5

## `crates/tzero_jarvis_core/src/search.rs`

**Source size:** 127 lines<br>
**Source:** [crates/tzero_jarvis_core/src/search.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/search.rs#L1)

**Module docs from source:**

```text
T-ZERO RUST NATIVE ZERO-VECTOR-DB HYBRID IN-MEMORY SEARCH
Developer: [redacted] (Siber Akademi)
Version: 4.4.0
```

### `struct IndexedDoc`

**Source:** [crates/tzero_jarvis_core/src/search.rs:9](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/search.rs#L9)

**Rust doc comments:** none immediately precede this declaration.

### `struct SearchHit`

**Source:** [crates/tzero_jarvis_core/src/search.rs:19](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/search.rs#L19)

**Rust doc comments:** none immediately precede this declaration.

### `struct InvertedSearchEngine`

**Source:** [crates/tzero_jarvis_core/src/search.rs:28](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/search.rs#L28)

**Rust doc comments:** none immediately precede this declaration.

### `fn new`

**Source:** [crates/tzero_jarvis_core/src/search.rs:39](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/search.rs#L39)

**Rust doc comments:** none immediately precede this declaration.

### `fn tokenize`

**Source:** [crates/tzero_jarvis_core/src/search.rs:51](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/search.rs#L51)

**Rust doc comments:** none immediately precede this declaration.

### `fn add_document`

**Source:** [crates/tzero_jarvis_core/src/search.rs:59](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/search.rs#L59)

**Rust doc comments:** none immediately precede this declaration.

### `fn search`

**Source:** [crates/tzero_jarvis_core/src/search.rs:88](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/search.rs#L88)

**Rust doc comments:** none immediately precede this declaration.

**Indexed public declarations:** 7

## `crates/tzero_jarvis_core/src/triplet.rs`

**Source size:** 577 lines<br>
**Source:** [crates/tzero_jarvis_core/src/triplet.rs](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L1)

**Module docs from source:**

```text
T-ZERO HIGH-PERFORMANCE SEMANTIC TRIPLET & NER EXTRACTION ENGINE
Developer: [redacted] (Siber Akademi)
Version: 4.2.0

Bu modül, aşağıdaki 5 kritik optimizasyon ile donatılmış ultra-hızlı NLP çekirdeğidir:
1. Zero-Allocation Stopwords (std::sync::LazyLock)
2. Türkçe Bileşik Eylemler (Light Verbs) n-gram Dedektörü
3. İsim Çekim Ekleri Temizleyici (Stemmer / Lemmatizer)
4. Varlık Tipi Tespiti (NER Tagging: Hardware, IP, Protocol, Crypto, Vuln, Software)
5. Ultra-Kompakt Anlamsal Kodlama (&S:Özne#P:Eylem#O:Nesne#C:Bağlam)
```

### `enum EntityType`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:20](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L20)

**Rust doc comments:** none immediately precede this declaration.

### `fn as_tag`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:37](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L37)

**Rust doc comments:** none immediately precede this declaration.

### `struct TypedEntity`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:58](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L58)

**Rust doc comments:** none immediately precede this declaration.

### `fn new`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:64](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L64)

**Rust doc comments:** none immediately precede this declaration.

### `fn to_tagged_string`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:71](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L71)

**Rust doc comments:** none immediately precede this declaration.

### `struct SemanticTriplet`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:82](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L82)

**Rust doc comments:** none immediately precede this declaration.

### `fn new`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:90](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L90)

**Rust doc comments:** none immediately precede this declaration.

### `fn to_graph_string`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:105](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L105)

**Rust doc comments:**

```text
Çizge metin formatı: (Özne)->[Yüklem]->(Nesne:TIP + Nesne:TIP | Bağlam:TIP)
```

### `fn to_compact_code`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:132](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L132)

**Rust doc comments:**

```text
4. Kompakt Kodlama (Binary Token Serialization / Anlamsal ID)
Token tasarrufu sağlayan ultra sıkışık format: &S:Özne#P:Eylem#O:Nesneler#C:Bağlamlar
```

### `struct SemanticTripletExtractor`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:270](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L270)

**Rust doc comments:** none immediately precede this declaration.

### `fn strip_turkish_suffixes`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:276](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L276)

**Rust doc comments:** none immediately precede this declaration.

### `fn classify_entity`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:312](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L312)

**Rust doc comments:** none immediately precede this declaration.

### `fn detect_compound_predicate`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:381](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L381)

**Rust doc comments:** none immediately precede this declaration.

### `fn extract_triplets`

**Source:** [crates/tzero_jarvis_core/src/triplet.rs:445](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/crates/tzero_jarvis_core/src/triplet.rs#L445)

**Rust doc comments:**

```text
Evrensel Metin Çözümleme Pipeline
```

**Indexed public declarations:** 14
