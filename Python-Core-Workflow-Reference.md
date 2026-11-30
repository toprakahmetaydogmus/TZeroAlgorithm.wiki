# T-Zero Algorithm Python Workflow and Integration Reference
**Coverage:** 23 modules | 130 classes | 408 functions | 22599 source lines.


> Generated from the canonical Python package in the T-Zero Algorithm source tree.

**Scope:** Workspace workflows, editor setup, maintenance, reporting, automation, and supporting integration modules. Some commands can write or execute; inspect their source before use.
**License note:** Copied module-level `License: MIT` strings are source comments, not authoritative package licensing. The repository's current metadata declares `AGPL-3.0-only`; see its [LICENSE](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/LICENSE).

## How to read this reference

- Declarations are extracted from Python AST and linked to source line ranges.
- Signatures show parsed arguments and annotations. Defaults are quoted after personal-identifier, contact, and wallet redaction.
- Docstrings are source text, not independently verified promises; personal identifiers, contact details, and wallet-like values are redacted.
- Missing docstrings are explicitly marked. This catalog does not guess behavior.
- This is a symbol map, not a line-by-line rewrite of every function body; use the linked implementation to inspect control flow and side effects.

## `tzero/addmcp.py`

**Source:** [tzero/addmcp.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/addmcp.py#L1)<br>
**Source size:** 18 lines | 0 classes | 0 functions

**Module docstring:**

```text
T-Zero MCP Installer Bridge Module.

Exposes addmcp functionality within the tzero package namespace.

```

## `tzero/desktop_updater.py`

**Source:** [tzero/desktop_updater.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/desktop_updater.py#L1)<br>
**Source size:** 169 lines | 0 classes | 9 functions

**Module docstring:**

```text
Optional startup updater for the standalone Windows desktop executable.
```

### `_version`

**Kind:** Function<br>
**Source:** [tzero/desktop_updater.py:24-26](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/desktop_updater.py#L24-L26)

**Signature:**

```python
def _version(value):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_get_release`

**Kind:** Function<br>
**Source:** [tzero/desktop_updater.py:29-51](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/desktop_updater.py#L29-L51)

**Signature:**

```python
def _get_release():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_download`

**Kind:** Function<br>
**Source:** [tzero/desktop_updater.py:54-77](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/desktop_updater.py#L54-L77)

**Signature:**

```python
def _download(asset, destination, cancelled):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_start_replacement`

**Kind:** Function<br>
**Source:** [tzero/desktop_updater.py:80-108](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/desktop_updater.py#L80-L108)

**Signature:**

```python
def _start_replacement(current, staged, digest):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_start_replacement.encoded`

**Kind:** Nested function<br>
**Source:** [tzero/desktop_updater.py:82-83](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/desktop_updater.py#L82-L83)

**Signature:**

```python
def encoded(value):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `check_on_startup`

**Kind:** Function<br>
**Source:** [tzero/desktop_updater.py:111-169](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/desktop_updater.py#L111-L169)

**Signature:**

```python
def check_on_startup():
```

**Source docstring:**

```text
Return True only when a verified update helper was launched.
```

### `check_on_startup.close`

**Kind:** Nested function<br>
**Source:** [tzero/desktop_updater.py:133-135](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/desktop_updater.py#L133-L135)

**Signature:**

```python
def close():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `check_on_startup.worker`

**Kind:** Nested function<br>
**Source:** [tzero/desktop_updater.py:138-156](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/desktop_updater.py#L138-L156)

**Signature:**

```python
def worker():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `check_on_startup.poll`

**Kind:** Nested function<br>
**Source:** [tzero/desktop_updater.py:160-166](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/desktop_updater.py#L160-L166)

**Signature:**

```python
def poll():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/siber_akademi_icon.py`

**Source:** [tzero/siber_akademi_icon.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/siber_akademi_icon.py#L1)<br>
**Source size:** 83 lines | 0 classes | 3 functions

**Module docstring:**

```text
Embedded Siber Akademi Brand Icon and Logo Assets for 100% Reliable Rendering.
```

### `get_icon_file_path`

**Kind:** Function<br>
**Source:** [tzero/siber_akademi_icon.py:16-41](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/siber_akademi_icon.py#L16-L41)

**Signature:**

```python
def get_icon_file_path() -> str:
```

**Source docstring:**

```text
Returns a guaranteed valid file path to siber_akademi.ico.
```

### `get_logo_photo_image`

**Kind:** Function<br>
**Source:** [tzero/siber_akademi_icon.py:43-68](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/siber_akademi_icon.py#L43-L68)

**Signature:**

```python
def get_logo_photo_image(size: Tuple[int, int] = (36, 36), circle: bool = False):
```

**Source docstring:**

```text
Returns an ImageTk.PhotoImage of the official Siber Akademi logo at the requested size.
```

### `apply_window_icon`

**Kind:** Function<br>
**Source:** [tzero/siber_akademi_icon.py:70-83](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/siber_akademi_icon.py#L70-L83)

**Signature:**

```python
def apply_window_icon(root) -> None:
```

**Source docstring:**

```text
Applies Siber Akademi icon to Tk or Toplevel window for taskbar and titlebar.
```

## `tzero/tzero_card.py`

**Source:** [tzero/tzero_card.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_card.py#L1)<br>
**Source size:** 433 lines | 1 classes | 3 functions

**Module docstring:**

```text

T-ZERO GITHUB REPOSITORY SHOWCASE CARD & VIRAL BADGE GENERATOR
--------------------------------------------------------------
Developer: [redacted] (Siber Akademi)
Version: 5.1.0 | License: MIT

Generates shareable high-DPI SVG banner cards, animated SVG badges, and interactive
HTML split-screen comparison sliders for repositories powered by T-Zero.
Designed to create a self-reinforcing viral star loop across GitHub repositories.

```

### `TZeroShowcaseGenerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_card.py:20-426](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_card.py#L20-L426)

**Declaration:**

```python
class TZeroShowcaseGenerator:
```

**Source docstring:**

```text
Generates viral GitHub badges, repository banner cards, and interactive showcase sliders.
```

### `TZeroShowcaseGenerator.generate_svg_banner_card`

**Kind:** Method<br>
**Source:** [tzero/tzero_card.py:24-165](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_card.py#L24-L165)

**Signature:**

```python
def generate_svg_banner_card(cls, repo_name: str = 'TZeroAlgorithm', savings_pct: float = 94.6, raw_tokens: int = 10809938, pruned_tokens: int = 1297192, annual_savings_usd: float = 14280.0, current_stars: int = 32, output_file: str = 'assets/tzero_badge_card.svg') -> str:
```

**Source docstring:**

```text
Generates a futuristic, high-DPI 800x240 SVG banner card for repository READMEs.
```

### `TZeroShowcaseGenerator.generate_readme_markdown_badges`

**Kind:** Method<br>
**Source:** [tzero/tzero_card.py:168-185](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_card.py#L168-L185)

**Signature:**

```python
def generate_readme_markdown_badges(cls, savings_pct: float = 94.6) -> str:
```

**Source docstring:**

```text
Returns ready-to-paste markdown badge block for GitHub READMEs.
```

### `TZeroShowcaseGenerator.generate_interactive_showcase_html`

**Kind:** Method<br>
**Source:** [tzero/tzero_card.py:188-426](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_card.py#L188-L426)

**Signature:**

```python
def generate_interactive_showcase_html(cls, output_file: str = 'tzero_showcase.html', raw_code_sample: Optional[str] = None, pruned_code_sample: Optional[str] = None, current_stars: int = 32) -> str:
```

**Source docstring:**

```text
Generates an interactive standalone split-screen HTML5 comparison slider.
```

## `tzero/tzero_ci.py`

**Source:** [tzero/tzero_ci.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L1)<br>
**Source size:** 802 lines | 4 classes | 19 functions

**Module docstring:**

```text
Siber Akademi — T-Zero Local CI Suite & Pre-Push Verification Engine.

Developer: [redacted] (Siber Akademi)
Repository: https://github.com/toprakahmetaydogmus/TZeroAlgorithm
License: MIT

Features:
  1. Local CI Verification Pipeline:
     - Stage 1: Release Metadata & Manifests Sync Gate
     - Stage 2: 100% Zero-Leak Security & Personal Data Guard
     - Stage 3: AST Syntax Integrity & Architectural Boundaries Guard
     - Stage 4: Static Code Quality & Linter Gate
     - Stage 5: Comprehensive Automated Unit & Regression Tests
     - Stage 6: Cross-Ecosystem Smoke Gate (Node.js & VS Code Extensions)
     - Stage 7: M8ven MCP Compliance Gate
  2. Automated Git Pre-Push Hook:
     - Automatically intercepts `git push` on developer's machine
     - Runs local verification in seconds; blocks push if any check fails
     - Eliminates remote GitHub Actions failures and saves 100% of runner quota
  3. Turnkey CI Template Generator (GitHub Actions, GitLab CI, Pre-commit)

```

### `CIPipelineGenerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_ci.py:158-185](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L158-L185)

**Declaration:**

```python
class CIPipelineGenerator:
```

**Source docstring:**

```text
Turnkey generator for automated enterprise CI/CD verification workflows.
```

### `CIPipelineGenerator.install_github_workflow`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:162-169](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L162-L169)

**Signature:**

```python
def install_github_workflow(cls, repo_dir: str = '.') -> Tuple[bool, str]:
```

**Source docstring:**

```text
Installs GitHub Actions workflow into .github/workflows/tzero_guard.yml.
```

### `CIPipelineGenerator.install_gitlab_ci`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:172-177](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L172-L177)

**Signature:**

```python
def install_gitlab_ci(cls, repo_dir: str = '.') -> Tuple[bool, str]:
```

**Source docstring:**

```text
Installs GitLab CI configuration into .gitlab-ci.yml.
```

### `CIPipelineGenerator.install_pre_commit`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:180-185](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L180-L185)

**Signature:**

```python
def install_pre_commit(cls, repo_dir: str = '.') -> Tuple[bool, str]:
```

**Source docstring:**

```text
Installs pre-commit configuration into .pre-commit-config.yaml.
```

### `LocalCIStepResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_ci.py:223-234](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L223-L234)

**Declaration:**

```python
class LocalCIStepResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIStepResult.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:233-234](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L233-L234)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_ci.py:238-258](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L238-L258)

**Declaration:**

```python
class LocalCIReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIReport.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:248-258](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L248-L258)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `get_python_executable`

**Kind:** Function<br>
**Source:** [tzero/tzero_ci.py:261-268](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L261-L268)

**Signature:**

```python
def get_python_executable() -> str:
```

**Source docstring:**

```text
Returns the real python executable, even when running inside a frozen PyInstaller binary.
```

### `LocalCIRunner`

**Kind:** Class<br>
**Source:** [tzero/tzero_ci.py:271-746](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L271-L746)

**Declaration:**

```python
class LocalCIRunner:
```

**Source docstring:**

```text
Enterprise Local CI Pipeline Runner & Pre-Push Shield.

    Executes complete verification batteries locally on the developer machine:
    - 0 runner minutes consumed
    - 0 remote CI failures & spam emails
    - 100% offline-ready & private

```

### `LocalCIRunner.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:280-283](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L280-L283)

**Signature:**

```python
def __init__(self, repo_dir: str = '.', quick: bool = False, auto_fix: bool = False):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIRunner.check_metadata_sync`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:288-333](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L288-L333)

**Signature:**

```python
def check_metadata_sync(self) -> LocalCIStepResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIRunner.check_zero_leak_security`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:338-387](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L338-L387)

**Signature:**

```python
def check_zero_leak_security(self) -> LocalCIStepResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIRunner.check_ast_and_boundaries`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:392-429](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L392-L429)

**Signature:**

```python
def check_ast_and_boundaries(self) -> LocalCIStepResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIRunner.check_code_quality_lint`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:434-465](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L434-L465)

**Signature:**

```python
def check_code_quality_lint(self) -> LocalCIStepResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIRunner.check_unit_tests`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:470-515](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L470-L515)

**Signature:**

```python
def check_unit_tests(self) -> LocalCIStepResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIRunner.check_node_ecosystem`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:520-576](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L520-L576)

**Signature:**

```python
def check_node_ecosystem(self) -> LocalCIStepResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIRunner.check_m8ven_compliance`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:581-612](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L581-L612)

**Signature:**

```python
def check_m8ven_compliance(self) -> LocalCIStepResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIRunner.run`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:617-645](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L617-L645)

**Signature:**

```python
def run(self) -> LocalCIReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `LocalCIRunner.install_git_pre_push_hook`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:651-693](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L651-L693)

**Signature:**

```python
def install_git_pre_push_hook(cls, repo_dir: str = '.') -> Tuple[bool, str]:
```

**Source docstring:**

```text
Installs pre-push hook into .git/hooks/pre-push to automatically run Local CI.
```

### `LocalCIRunner.uninstall_git_pre_push_hook`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:696-705](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L696-L705)

**Signature:**

```python
def uninstall_git_pre_push_hook(cls, repo_dir: str = '.') -> Tuple[bool, str]:
```

**Source docstring:**

```text
Removes .git/hooks/pre-push.
```

### `LocalCIRunner.render_terminal_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_ci.py:711-746](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L711-L746)

**Signature:**

```python
def render_terminal_report(cls, report: LocalCIReport) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_ci.py:753-798](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_ci.py#L753-L798)

**Signature:**

```python
def main():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_commit.py`

**Source:** [tzero/tzero_commit.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_commit.py#L1)<br>
**Source size:** 192 lines | 2 classes | 4 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Local Semantic Git Commit & Changelog Synthesizer.
Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only

Analyzes staged or unstaged AST git diffs locally (100% offline, $0 cost) to
synthesize Conventional Commit messages and structured CHANGELOG entries
without transmitting code to cloud LLMs.

```

### `DiffSemantics`

**Kind:** Class<br>
**Source:** [tzero/tzero_commit.py:30-38](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_commit.py#L30-L38)

**Declaration:**

```python
class DiffSemantics:
```

**Source docstring:**

```text
Analyzed semantics of a git diff.
```

### `LocalSemanticCommitSynthesizer`

**Kind:** Class<br>
**Source:** [tzero/tzero_commit.py:41-192](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_commit.py#L41-L192)

**Declaration:**

```python
class LocalSemanticCommitSynthesizer:
```

**Source docstring:**

```text
Zero-cost local synthesizer for Conventional Commits and release notes.
```

### `LocalSemanticCommitSynthesizer.get_git_diff`

**Kind:** Method<br>
**Source:** [tzero/tzero_commit.py:45-57](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_commit.py#L45-L57)

**Signature:**

```python
def get_git_diff(cls, repo_dir: str = '.', staged: bool = True) -> str:
```

**Source docstring:**

```text
Retrieves staged or unstaged git diff.
```

### `LocalSemanticCommitSynthesizer.analyze_diff`

**Kind:** Method<br>
**Source:** [tzero/tzero_commit.py:60-165](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_commit.py#L60-L165)

**Signature:**

```python
def analyze_diff(cls, diff_text: str) -> DiffSemantics:
```

**Source docstring:**

```text
Parses diff hunks and infers conventional commit type, scope, and bullets.
```

### `LocalSemanticCommitSynthesizer.generate_commit_message`

**Kind:** Method<br>
**Source:** [tzero/tzero_commit.py:168-178](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_commit.py#L168-L178)

**Signature:**

```python
def generate_commit_message(cls, repo_dir: str = '.', staged: bool = True, diff_override: Optional[str] = None) -> str:
```

**Source docstring:**

```text
Generates a Conventional Commit message from local AST git diff.
```

### `LocalSemanticCommitSynthesizer.generate_changelog_entry`

**Kind:** Method<br>
**Source:** [tzero/tzero_commit.py:181-192](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_commit.py#L181-L192)

**Signature:**

```python
def generate_changelog_entry(cls, version: str = 'v8.1.0', repo_dir: str = '.') -> str:
```

**Source docstring:**

```text
Generates a Markdown release changelog entry from git history.
```

## `tzero/tzero_dashboard.py`

**Source:** [tzero/tzero_dashboard.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1)<br>
**Source size:** 1999 lines | 1 classes | 9 functions

**Module docstring:**

```text
Siber Akademi T-Zero — Modern Developer Console & Control Center.

Runs a zero-dependency local web server on port 8421 serving a modern,
clean developer interface with real-time 4D Causal-Temporal Graph visualization,
PBFT Multi-Agent Swarm Consensus, Superdesign Canvas launcher, and live
Polyglot Token Reducer sandbox.

Developer: [redacted] (Siber Akademi)
License: MIT

```

### `compute_live_dashboard_stats`

**Kind:** Function<br>
**Source:** [tzero/tzero_dashboard.py:1477-1562](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1477-L1562)

**Signature:**

```python
def compute_live_dashboard_stats(workspace_dir: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Computes cached live workspace and MCP telemetry for /api/stats.
```

### `DashboardRequestHandler`

**Kind:** Class<br>
**Source:** [tzero/tzero_dashboard.py:1565-1970](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1565-L1970)

**Declaration:**

```python
class DashboardRequestHandler(http.server.BaseHTTPRequestHandler):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DashboardRequestHandler._resolve_safe_api_path`

**Kind:** Method<br>
**Source:** [tzero/tzero_dashboard.py:1567-1583](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1567-L1583)

**Signature:**

```python
def _resolve_safe_api_path(raw_path: str) -> str:
```

**Source docstring:**

```text
Restricts dashboard API file/workspace paths to CWD or temp directory.
```

### `DashboardRequestHandler.log_message`

**Kind:** Method<br>
**Source:** [tzero/tzero_dashboard.py:1586-1588](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1586-L1588)

**Signature:**

```python
def log_message(self, format, *args):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DashboardRequestHandler._read_json_body`

**Kind:** Method<br>
**Source:** [tzero/tzero_dashboard.py:1590-1597](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1590-L1597)

**Signature:**

```python
def _read_json_body(self) -> Dict[str, Any]:
```

**Source docstring:**

```text
Reads and parses a JSON object request body safely.
```

### `DashboardRequestHandler._send_json`

**Kind:** Method<br>
**Source:** [tzero/tzero_dashboard.py:1599-1604](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1599-L1604)

**Signature:**

```python
def _send_json(self, payload: Dict[str, Any], status: int = 200) -> None:
```

**Source docstring:**

```text
Writes a UTF-8 JSON response with standard headers.
```

### `DashboardRequestHandler.do_GET`

**Kind:** Method<br>
**Source:** [tzero/tzero_dashboard.py:1606-1694](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1606-L1694)

**Signature:**

```python
def do_GET(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DashboardRequestHandler.do_POST`

**Kind:** Method<br>
**Source:** [tzero/tzero_dashboard.py:1696-1970](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1696-L1970)

**Signature:**

```python
def do_POST(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `start_dashboard_server`

**Kind:** Function<br>
**Source:** [tzero/tzero_dashboard.py:1973-1985](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1973-L1985)

**Signature:**

```python
def start_dashboard_server(port: int = DASHBOARD_PORT, open_browser: bool = True) -> http.server.HTTPServer:
```

**Source docstring:**

```text
Starts the T-Zero Control Center dashboard server.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_dashboard.py:1988-1995](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_dashboard.py#L1988-L1995)

**Signature:**

```python
def main():
```

**Source docstring:**

```text
Entry point for python tzero_dashboard.py.
```

## `tzero/tzero_explain.py`

**Source:** [tzero/tzero_explain.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_explain.py#L1)<br>
**Source size:** 306 lines | 3 classes | 5 functions

**Module docstring:**

```text
T-Zero Explain: Ultra-Dense AST Architectural Passport Generator.

Generates high-density, prompt-ready architectural passports for codebases and files,
delivering maximum semantic grounding to LLMs (Claude, GPT, Gemini, DeepSeek) with
up to 95% token savings compared to raw file ingestion.

Author: [redacted] (Siber Akademi)
Version: 12.3.4

```

### `SymbolPassport`

**Kind:** Class<br>
**Source:** [tzero/tzero_explain.py:31-37](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_explain.py#L31-L37)

**Declaration:**

```python
class SymbolPassport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ModulePassport`

**Kind:** Class<br>
**Source:** [tzero/tzero_explain.py:41-53](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_explain.py#L41-L53)

**Declaration:**

```python
class ModulePassport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ArchitecturalPassportGenerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_explain.py:56-297](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_explain.py#L56-L297)

**Declaration:**

```python
class ArchitecturalPassportGenerator:
```

**Source docstring:**

```text
Extracts ultra-dense AST architecture passports for LLM prompts.
```

### `ArchitecturalPassportGenerator._estimate_tokens`

**Kind:** Method<br>
**Source:** [tzero/tzero_explain.py:60-61](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_explain.py#L60-L61)

**Signature:**

```python
def _estimate_tokens(text: str) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ArchitecturalPassportGenerator._compute_complexity`

**Kind:** Method<br>
**Source:** [tzero/tzero_explain.py:64-73](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_explain.py#L64-L73)

**Signature:**

```python
def _compute_complexity(cls, node: ast.AST) -> int:
```

**Source docstring:**

```text
Calculate cyclomatic complexity of an AST node.
```

### `ArchitecturalPassportGenerator._classify_role`

**Kind:** Method<br>
**Source:** [tzero/tzero_explain.py:76-87](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_explain.py#L76-L87)

**Signature:**

```python
def _classify_role(cls, path_str: str, symbols: List[SymbolPassport]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ArchitecturalPassportGenerator.explain_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_explain.py:90-281](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_explain.py#L90-L281)

**Signature:**

```python
def explain_file(cls, file_path: str) -> ModulePassport:
```

**Source docstring:**

```text
Generate high-density AST passport for a single Python file.
```

### `ArchitecturalPassportGenerator.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_explain.py:284-297](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_explain.py#L284-L297)

**Signature:**

```python
def render_cli(cls, passport: ModulePassport):
```

**Source docstring:**

```text
Render passport output to stdout.
```

## `tzero/tzero_federation.py`

**Source:** [tzero/tzero_federation.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_federation.py#L1)<br>
**Source size:** 311 lines | 1 classes | 7 functions

**Module docstring:**

```text
T-Zero Cryptographic Multi-Repo AST Federation Sync (tzero_federation.py).

Exports signed, Zero-Leak sanitized AST interface contracts (no function bodies,
no secrets) for safe peer-repository sharing, verification, and cross-repo impact lookup.

100% Free, Local, Offline, Zero-Leak Certified.

```

### `FederationSyncEngine`

**Kind:** Class<br>
**Source:** [tzero/tzero_federation.py:30-264](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_federation.py#L30-L264)

**Declaration:**

```python
class FederationSyncEngine:
```

**Source docstring:**

```text
Exports, cryptographically verifies, and imports cross-repo AST interface contracts.
```

### `FederationSyncEngine._canonical_digest`

**Kind:** Method<br>
**Source:** [tzero/tzero_federation.py:34-41](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_federation.py#L34-L41)

**Signature:**

```python
def _canonical_digest(payload: Dict[str, Any]) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `FederationSyncEngine.export_manifest`

**Kind:** Method<br>
**Source:** [tzero/tzero_federation.py:44-95](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_federation.py#L44-L95)

**Signature:**

```python
def export_manifest(cls, workspace_dir: str = '.', repo_name: Optional[str] = None, out_file: Optional[str] = None) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `FederationSyncEngine.verify_manifest`

**Kind:** Method<br>
**Source:** [tzero/tzero_federation.py:98-103](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_federation.py#L98-L103)

**Signature:**

```python
def verify_manifest(cls, manifest: Dict[str, Any]) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `FederationSyncEngine.import_manifest`

**Kind:** Method<br>
**Source:** [tzero/tzero_federation.py:106-128](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_federation.py#L106-L128)

**Signature:**

```python
def import_manifest(cls, workspace_dir: str, manifest_path: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `FederationSyncEngine.list_peers`

**Kind:** Method<br>
**Source:** [tzero/tzero_federation.py:131-150](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_federation.py#L131-L150)

**Signature:**

```python
def list_peers(cls, workspace_dir: str = '.') -> List[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `FederationSyncEngine.analyze_cross_repo_impact`

**Kind:** Method<br>
**Source:** [tzero/tzero_federation.py:153-264](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_federation.py#L153-L264)

**Signature:**

```python
def analyze_cross_repo_impact(cls, workspace_dir: str, symbol_name: str, scip_path: Optional[str] = None) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `run_federation_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_federation.py:267-310](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_federation.py#L267-L310)

**Signature:**

```python
def run_federation_cli(action: str = 'list', workspace_dir: str = '.', target_file: Optional[str] = None, repo_name: Optional[str] = None, symbol_name: Optional[str] = None, scip_path: Optional[str] = None) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_fix.py`

**Source:** [tzero/tzero_fix.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L1)<br>
**Source size:** 557 lines | 5 classes | 15 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Self-Healing AST Hallucination Auto-Corrector.
Developer: [redacted] (Siber Akademi)
License: MIT

Statically inspects candidate code against verified workspace AST symbol tables.
Detects phantom imports, misspelled identifiers, and hallucinated method calls,
and automatically rewrites the AST to the correct valid local identifier.

```

### `find_best_symbol_match`

**Kind:** Function<br>
**Source:** [tzero/tzero_fix.py:75-100](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L75-L100)

**Signature:**

```python
def find_best_symbol_match(target: str, candidates: Set[str], cutoff: float = 0.5) -> Tuple[Optional[str], float]:
```

**Source docstring:**

```text
Hybrid symbol matcher combining token-level Jaccard overlap, prefix boost, and SequenceMatcher.
```

### `HealingAction`

**Kind:** Class<br>
**Source:** [tzero/tzero_fix.py:104-110](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L104-L110)

**Declaration:**

```python
class HealingAction:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HealingReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_fix.py:114-120](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L114-L120)

**Declaration:**

```python
class HealingReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_ASTHealerTransformer`

**Kind:** Class<br>
**Source:** [tzero/tzero_fix.py:123-226](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L123-L226)

**Declaration:**

```python
class _ASTHealerTransformer(ast.NodeTransformer):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_ASTHealerTransformer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:124-137](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L124-L137)

**Signature:**

```python
def __init__(self, known_functions: Set[str], known_imports: Set[str], known_methods: Set[str], module_symbol_map: Optional[Dict[str, Set[str]]] = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_ASTHealerTransformer.visit_ImportFrom`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:139-178](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L139-L178)

**Signature:**

```python
def visit_ImportFrom(self, node: ast.ImportFrom) -> ast.AST:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_ASTHealerTransformer.visit_Name`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:180-183](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L180-L183)

**Signature:**

```python
def visit_Name(self, node: ast.Name) -> ast.AST:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_ASTHealerTransformer.visit_Call`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:185-226](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L185-L226)

**Signature:**

```python
def visit_Call(self, node: ast.Call) -> ast.AST:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WorkspaceSymbolsResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_fix.py:229-246](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L229-L246)

**Declaration:**

```python
class WorkspaceSymbolsResult:
```

**Source docstring:**

```text
Container for collected symbols supporting both 3-element unpacking and module map.
```

### `WorkspaceSymbolsResult.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:231-235](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L231-L235)

**Signature:**

```python
def __init__(self, funcs: Set[str], imports: Set[str], methods: Set[str], module_map: Optional[Dict[str, Set[str]]] = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WorkspaceSymbolsResult.__iter__`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:237-240](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L237-L240)

**Signature:**

```python
def __iter__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WorkspaceSymbolsResult.__getitem__`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:242-243](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L242-L243)

**Signature:**

```python
def __getitem__(self, idx):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WorkspaceSymbolsResult.__len__`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:245-246](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L245-L246)

**Signature:**

```python
def __len__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTHallucinationAutoCorrector`

**Kind:** Class<br>
**Source:** [tzero/tzero_fix.py:249-556](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L249-L556)

**Declaration:**

```python
class ASTHallucinationAutoCorrector:
```

**Source docstring:**

```text
Self-healing engine to detect and repair hallucinated AI symbols.
```

### `ASTHallucinationAutoCorrector.collect_workspace_symbols`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:258-303](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L258-L303)

**Signature:**

```python
def collect_workspace_symbols(cls, workspace_dir: str) -> WorkspaceSymbolsResult:
```

**Source docstring:**

```text
Collects all real functions, imports, and methods defined across workspace.
```

### `ASTHallucinationAutoCorrector.heal_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:306-430](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L306-L430)

**Signature:**

```python
def heal_code(cls, code: str, workspace_dir: str = '.', precomputed_symbols: Optional[Any] = None) -> HealingReport:
```

**Source docstring:**

```text
Parses candidate code, fixes hallucinated symbols, and returns report.
```

### `ASTHallucinationAutoCorrector.heal_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:433-449](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L433-L449)

**Signature:**

```python
def heal_file(cls, file_path: str, workspace_dir: str = '.', apply_write: bool = False, precomputed_symbols: Optional[Tuple[Set[str], Set[str], Set[str]]] = None) -> HealingReport:
```

**Source docstring:**

```text
Reads file, applies healing, optionally overwrites if apply_write is True.
```

### `ASTHallucinationAutoCorrector.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:452-476](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L452-L476)

**Signature:**

```python
def render_cli(cls, rep: HealingReport, target_hint: str = ''):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTHallucinationAutoCorrector.heal_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:479-528](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L479-L528)

**Signature:**

```python
def heal_workspace(cls, target_dir: str = '.', workspace_dir: Optional[str] = None, apply_write: bool = False, exclude_dirs: Optional[Set[str]] = None) -> Dict[str, Any]:
```

**Source docstring:**

```text
Recursively scans and self-heals all Python source files across target_dir.
```

### `ASTHallucinationAutoCorrector.render_workspace_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_fix.py:531-556](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_fix.py#L531-L556)

**Signature:**

```python
def render_workspace_cli(cls, summary: Dict[str, Any], target_hint: str = ''):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_growth.py`

**Source:** [tzero/tzero_growth.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L1)<br>
**Source size:** 573 lines | 0 classes | 18 functions

**Module docstring:**

```text

T-ZERO $0.00 BUDGET VIRAL MARKETING & COMMUNITY GROWTH ENGINE
-------------------------------------------------------------
Developer: [redacted] (Siber Akademi)
License: MIT | Version: 12.3.4

Strictly $0.00 budget: Zero paid ads, zero paid APIs, zero cloud tokens.
Pure organic developer-to-developer growth engine engineered to drive 100+ GitHub stars.
Generates tailored, high-converting launch copy for Reddit, Hacker News, Product Hunt,
Twitter/X, LinkedIn, Dev.to, Turkish Tech Hubs, and Awesome-Lists.

```

### `_community_cache_path`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:41-42](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L41-L42)

**Signature:**

```python
def _community_cache_path() -> Path:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `next_star_milestone`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:45-51](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L45-L51)

**Signature:**

```python
def next_star_milestone(stars: int) -> int:
```

**Source docstring:**

```text
Return the next community star milestone strictly above current count.
```

### `format_downloads_label`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:54-59](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L54-L59)

**Signature:**

```python
def format_downloads_label(count: int) -> str:
```

**Source docstring:**

```text
Format package download totals concisely (e.g., 22914 -> '22,900+').
```

### `_read_community_cache`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:62-71](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L62-L71)

**Signature:**

```python
def _read_community_cache() -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_write_community_cache`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:74-85](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L74-L85)

**Signature:**

```python
def _write_community_cache(stars: int, downloads: int) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_build_community_stats`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:88-99](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L88-L99)

**Signature:**

```python
def _build_community_stats(stars: int, downloads: int, source: str) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `get_cached_community_stats`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:102-111](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L102-L111)

**Signature:**

```python
def get_cached_community_stats(max_age_sec: int = COMMUNITY_CACHE_TTL_SEC) -> Dict[str, Any]:
```

**Source docstring:**

```text
Return instantaneous cached (or baseline) community stats without blocking on network.
```

### `_fetch_live_downloads`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:114-140](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L114-L140)

**Signature:**

```python
def _fetch_live_downloads(timeout: float = 2.0) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `get_live_github_stars`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:143-172](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L143-L172)

**Signature:**

```python
def get_live_github_stars(timeout: float = 2.0, force_refresh: bool = False) -> int:
```

**Source docstring:**

```text
Fetch current GitHub stargazers count with local TTL cache and resilient fallback.
```

### `get_live_community_stats`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:175-197](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L175-L197)

**Signature:**

```python
def get_live_community_stats(timeout: float = 2.0, force_refresh: bool = False, include_downloads: bool = False) -> Dict[str, Any]:
```

**Source docstring:**

```text
Fetch live GitHub star count and registry downloads with TTL cache + offline fallback.
```

### `render_progress_bar`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:200-205](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L200-L205)

**Signature:**

```python
def render_progress_bar(current: int, target: int = 100, length: int = 30) -> str:
```

**Source docstring:**

```text
Renders visual ASCII progress bar.
```

### `generate_reddit_posts`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:208-334](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L208-L334)

**Signature:**

```python
def generate_reddit_posts() -> Dict[str, Dict[str, str]]:
```

**Source docstring:**

```text
Generates copy-paste ready Reddit launch posts.
```

### `generate_show_hn`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:337-367](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L337-L367)

**Signature:**

```python
def generate_show_hn() -> Dict[str, str]:
```

**Source docstring:**

```text
Generates Hacker News Show HN submission.
```

### `generate_twitter_thread`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:370-431](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L370-L431)

**Signature:**

```python
def generate_twitter_thread() -> List[str]:
```

**Source docstring:**

```text
Generates 7-tweet viral X/Twitter thread.
```

### `generate_product_hunt`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:434-465](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L434-L465)

**Signature:**

```python
def generate_product_hunt() -> Dict[str, str]:
```

**Source docstring:**

```text
Generates Product Hunt launch kit.
```

### `generate_awesome_lists_prs`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:468-483](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L468-L483)

**Signature:**

```python
def generate_awesome_lists_prs() -> Dict[str, str]:
```

**Source docstring:**

```text
Generates Markdown entries ready to submit as PRs to curated awesome lists.
```

### `export_all_marketing_materials`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:486-552](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L486-L552)

**Signature:**

```python
def export_all_marketing_materials(output_dir: Path) -> None:
```

**Source docstring:**

```text
Exports all marketing copy to markdown files organized by platform.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_growth.py:555-568](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_growth.py#L555-L568)

**Signature:**

```python
def main():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_hooks.py`

**Source:** [tzero/tzero_hooks.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L1)<br>
**Source size:** 565 lines | 0 classes | 13 functions

**Module docstring:**

```text
T-Zero 2026 Lifecycle Hook Runner (PreToolUse / PostToolUse).

Supports Claude Code, Gemini CLI, and Cursor native hook JSON protocols:
  - PreToolUse: Blocks writes/edits/commands containing leaked credentials or layer violations (exit code 2).
  - PostToolUse: Auto-prunes oversized file reads into compact AST skeletons cleanly.

100% Free, Local, Offline, Zero-Leak Certified.

```

### `_extract_write_blobs`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:62-77](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L62-L77)

**Signature:**

```python
def _extract_write_blobs(tool_input: Dict[str, Any]) -> List[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_is_sensitive_file_read`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:80-92](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L80-L92)

**Signature:**

```python
def _is_sensitive_file_read(file_path: str) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_is_shell_exfiltration`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:95-126](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L95-L126)

**Signature:**

```python
def _is_shell_exfiltration(cmd: str) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_matches_layer_pattern`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:129-142](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L129-L142)

**Signature:**

```python
def _matches_layer_pattern(file_rel: str, patterns: List[str]) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_find_file_layer`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:145-164](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L145-L164)

**Signature:**

```python
def _find_file_layer(file_path: str, layers: Dict[str, List[str]], workspace_dir: str) -> Optional[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_extract_imported_modules`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:167-190](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L167-L190)

**Signature:**

```python
def _extract_imported_modules(blob: str, filename: str) -> Set[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_resolve_module_layer`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:193-205](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L193-L205)

**Signature:**

```python
def _resolve_module_layer(mod: str, layers: Dict[str, List[str]]) -> Optional[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_check_architecture_rules`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:208-288](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L208-L288)

**Signature:**

```python
def _check_architecture_rules(file_path: str, blobs: List[str], workspace_dir: str) -> Optional[Dict[str, Any]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `evaluate_pre_tool_use`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:291-385](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L291-L385)

**Signature:**

```python
def evaluate_pre_tool_use(payload: Dict[str, Any], workspace_dir: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Evaluates PreToolUse payload for Zero-Leak credential and architecture violations.
```

### `evaluate_post_tool_use`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:388-442](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L388-L442)

**Signature:**

```python
def evaluate_post_tool_use(payload: Dict[str, Any], workspace_dir: str = '.', max_chars: int = 16000) -> Dict[str, Any]:
```

**Source docstring:**

```text
Auto-prunes oversized PostToolUse file read responses using T-Zero AST reduction.
```

### `build_claude_cursor_hook_config`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:445-462](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L445-L462)

**Signature:**

```python
def build_claude_cursor_hook_config() -> Dict[str, Any]:
```

**Source docstring:**

```text
Generates declarative PreToolUse/PostToolUse configuration snippet for AI coding tools.
```

### `install_hooks`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:465-528](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L465-L528)

**Signature:**

```python
def install_hooks(workspace_dir: str = '.', client: str = 'all') -> Dict[str, Any]:
```

**Source docstring:**

```text
Installs PreToolUse/PostToolUse hooks idempotently into Claude, Cursor, or Gemini settings.
```

### `run_hook_cli`

**Kind:** Function<br>
**Source:** [tzero/tzero_hooks.py:531-561](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_hooks.py#L531-L561)

**Signature:**

```python
def run_hook_cli(event: str = 'PreToolUse', payload_json: Optional[str] = None, workspace_dir: str = '.', max_chars: int = 16000, install_client: Optional[str] = None) -> int:
```

**Source docstring:**

```text
CLI entrypoint parsing hook JSON payload and emitting decision JSON.
```

## `tzero/tzero_patch.py`

**Source:** [tzero/tzero_patch.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L1)<br>
**Source size:** 624 lines | 4 classes | 10 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Smart Micro-Patch & AST-Tolerant Fuzzy Patcher.
Developer: [redacted] (Siber Akademi)
License: MIT

1. SmartMicroPatcher: Compresses standard git diffs and unified diffs into ultra-dense
   semantic AST micro-patches, reducing token payload by 80% to 90% for LLM workflows.
2. ASTFuzzyPatcher: Applies AI/LLM diffs and patches to codebase files with multi-tier
   tolerance against line-drift, whitespace discrepancies, indentation mismatches,
   AST symbol boundary shifts, and sliding-window fuzzy similarity.

```

### `SmartMicroPatcher`

**Kind:** Class<br>
**Source:** [tzero/tzero_patch.py:34-129](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L34-L129)

**Declaration:**

```python
class SmartMicroPatcher:
```

**Source docstring:**

```text
Condenses Git diffs and file deltas into semantic AST micro-patches.
```

### `SmartMicroPatcher.compress_diff`

**Kind:** Method<br>
**Source:** [tzero/tzero_patch.py:38-114](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L38-L114)

**Signature:**

```python
def compress_diff(raw_diff: str, max_context_lines: int = 1) -> Tuple[str, float]:
```

**Source docstring:**

```text
Compresses unified git diff into a compact semantic patch.

        Args:
            raw_diff: Standard output from 'git diff' or unified diff.
            max_context_lines: Maximum surrounding context lines to retain per hunk (default 1).

        Returns:
            (compact_micro_patch, token_savings_percentage)

```

### `SmartMicroPatcher.compress_diff.flush_hunk`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_patch.py:59-66](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L59-L66)

**Signature:**

```python
def flush_hunk():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SmartMicroPatcher.format_micro_patch_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_patch.py:117-129](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L117-L129)

**Signature:**

```python
def format_micro_patch_report(raw_diff: str, max_context_lines: int = 1) -> str:
```

**Source docstring:**

```text
Formats an AI-ready Markdown report containing the micro-patch.
```

### `PatchHunk`

**Kind:** Class<br>
**Source:** [tzero/tzero_patch.py:137-147](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L137-L147)

**Declaration:**

```python
class PatchHunk:
```

**Source docstring:**

```text
Represents a parsed diff hunk with context, removals, and additions.
```

### `FilePatch`

**Kind:** Class<br>
**Source:** [tzero/tzero_patch.py:151-155](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L151-L155)

**Declaration:**

```python
class FilePatch:
```

**Source docstring:**

```text
Represents hunks targeting a specific file path.
```

### `ASTFuzzyPatcher`

**Kind:** Class<br>
**Source:** [tzero/tzero_patch.py:158-618](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L158-L618)

**Declaration:**

```python
class ASTFuzzyPatcher:
```

**Source docstring:**

```text
Multi-tier AST-Tolerant and Whitespace-Agnostic Fuzzy Patcher.

    Tiers of tolerance:
      1. exact: Line-exact match at hunk header coordinates.
      2. line_drift: Content-exact match across entire file regardless of line offset.
      3. whitespace_normalized: Strips leading/trailing spaces and adapts indentation.
      4. ast_symbol_boundary: Bounded search within enclosing function/class/method AST scope.
      5. fuzzy_similarity: Sliding-window Levenshtein / SequenceMatcher match (ratio >= tolerance).

```

### `ASTFuzzyPatcher.parse_patch`

**Kind:** Method<br>
**Source:** [tzero/tzero_patch.py:170-257](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L170-L257)

**Signature:**

```python
def parse_patch(cls, patch_text: str) -> List[FilePatch]:
```

**Source docstring:**

```text
Parses unified diff, git diff, or raw hunks into FilePatch structures.
```

### `ASTFuzzyPatcher.extract_symbol_name`

**Kind:** Method<br>
**Source:** [tzero/tzero_patch.py:260-269](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L260-L269)

**Signature:**

```python
def extract_symbol_name(cls, scope_hint: str) -> Optional[str]:
```

**Source docstring:**

```text
Extracts identifier name from hunk symbol scope header (e.g., 'def charge(x):').
```

### `ASTFuzzyPatcher.find_symbol_range`

**Kind:** Method<br>
**Source:** [tzero/tzero_patch.py:272-307](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L272-L307)

**Signature:**

```python
def find_symbol_range(cls, lines: List[str], symbol_name: str) -> Optional[Tuple[int, int]]:
```

**Source docstring:**

```text
Finds line range [start, end] for a symbol in lines using AST or polyglot indentation.
```

### `ASTFuzzyPatcher.adjust_indentation`

**Kind:** Method<br>
**Source:** [tzero/tzero_patch.py:310-341](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L310-L341)

**Signature:**

```python
def adjust_indentation(cls, target_lines: List[str], match_idx: int, old_lines: List[str], new_lines: List[str]) -> List[str]:
```

**Source docstring:**

```text
Adjusts leading indentation of new_lines to match target_lines at match_idx.
```

### `ASTFuzzyPatcher.match_hunk`

**Kind:** Method<br>
**Source:** [tzero/tzero_patch.py:344-443](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L344-L443)

**Signature:**

```python
def match_hunk(cls, target_lines: List[str], hunk: PatchHunk, fuzzy: bool = True, tolerance: float = 0.75) -> Tuple[bool, int, int, str, float, List[str]]:
```

**Source docstring:**

```text
Finds match slice [start_idx : end_idx] for hunk with multi-tier tolerance.

        Returns:
            (matched, start_idx, end_idx, strategy, confidence, adjusted_new_lines)

```

### `ASTFuzzyPatcher.apply_fuzzy_patch`

**Kind:** Method<br>
**Source:** [tzero/tzero_patch.py:446-553](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L446-L553)

**Signature:**

```python
def apply_fuzzy_patch(cls, source_content: str, patch_content: str, fuzzy: bool = True, tolerance: float = 0.75, dry_run: bool = False, reverse: bool = False) -> Tuple[bool, str, Dict[str, Any]]:
```

**Source docstring:**

```text
Applies patch to source_content with multi-tier tolerance.

        Args:
            source_content: Original file source code.
            patch_content: Unified diff, git diff, or hunk text.
            fuzzy: Enable whitespace, AST, and similarity tolerance (default: True).
            tolerance: Minimum similarity ratio for Tier 5 fuzzy match (default: 0.75).
            dry_run: Validate applicability without returning mutated code.
            reverse: Un-apply patch (swaps old_lines and new_lines).

        Returns:
            (success, patched_content, metadata_report)

```

### `ASTFuzzyPatcher.patch_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_patch.py:556-618](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_patch.py#L556-L618)

**Signature:**

```python
def patch_file(cls, target_file_path: str, patch_text_or_path: str, in_place: bool = True, fuzzy: bool = True, tolerance: float = 0.75, dry_run: bool = False, backup: bool = False) -> Dict[str, Any]:
```

**Source docstring:**

```text
Patches a file on disk using AST-tolerant fuzzy matching.

        Args:
            target_file_path: Absolute or relative path to target file.
            patch_text_or_path: Diff string or path to .diff/.patch file.
            in_place: Write changes directly to target_file_path (default: True).
            fuzzy: Enable fuzzy and AST matching (default: True).
            tolerance: Fuzzy matching threshold (default: 0.75).
            dry_run: Verify patch applicability without writing to disk.
            backup: Create .bak file before modifying (default: False).

        Returns:
            Dictionary with operation status and hunk metrics.

```

## `tzero/tzero_pc_fixer.py`

**Source:** [tzero/tzero_pc_fixer.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1)<br>
**Source size:** 12717 lines | 96 classes | 228 functions

**Module docstring:**

```text

T-Zero PC-Fixer & Codebase Doctor (Master Single-File Edition)
============================================================
Version: 10.5.0 Master Edition | Zero-Leak Certified | 100% Free & Local
Architectural Specification: Monolithic Self-Healing Operating System & Codebase Doctor

Components Integrated:
  1. Operating System, PATH, File Lock, & Registry Diagnostics
  2. Virtual Environment (venv, conda, poetry) Integrity & Recovery
  3. AST Syntax Error & Delimiter Surgical Healer
  4. Import Dependency Graph Analyzer & Tarjan's SCC Cycle Resolver
  5. Code Smells, Anti-Patterns, & Deprecated API Modernizer
  6. PEP 585 / PEP 604 Dynamic Type System Modernizer
  7. 100% Zero-Leak Secret Scanner, Sanitizer, & .env Migrator
  8. Polyglot Configuration Healers (JSON, YAML, Makefile, Dockerfile, TOML, SQL)
  9. Multi-Language Syntax Parsers (JavaScript, TypeScript, Rust, Go, Shell)
 10. Performance & Memory Profiler (O(N^2) quadratic string concats, reduction allocs)
 11. Code Duplicity & AST Clone Refactoring Engine
 12. 120+ Diagnostic Knowledge Base & CWE/OWASP Vulnerability Taxonomy
 13. CI/CD Quality Gate, Hook Integrator, SARIF 2.1.0, & JUnit Exporters
 14. Synthetic Multi-Tier Workspace Generator & Stress Testbed
 15. Transactional Rollback Manifest & Backup Manager
 16. Backward-Compatible PCFixerDoctor API for MCP and CLI

Author: [redacted] & Siber Akademi T-Zero R&D Team
License: MIT License (100% Free, Local Offline, Zero-Leak)

```

### `SeverityLevel`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:85-115](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L85-L115)

**Declaration:**

```python
class SeverityLevel(enum.Enum):
```

**Source docstring:**

```text
Severity classification for diagnostic issues.
```

### `SeverityLevel.ansi_color`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:94-103](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L94-L103)

**Signature:**

```python
def ansi_color(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SeverityLevel.badge`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:106-115](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L106-L115)

**Signature:**

```python
def badge(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DiagnosticCategory`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:118-131](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L118-L131)

**Declaration:**

```python
class DiagnosticCategory(enum.Enum):
```

**Source docstring:**

```text
Category classification for doctor checks.
```

### `SystemPlatform`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:142-157](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L142-L157)

**Declaration:**

```python
class SystemPlatform(enum.Enum):
```

**Source docstring:**

```text
Host operating system platform.
```

### `SystemPlatform.current`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:150-157](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L150-L157)

**Signature:**

```python
def current(cls) -> 'SystemPlatform':
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DiffHunk`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:161-174](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L161-L174)

**Declaration:**

```python
class DiffHunk:
```

**Source docstring:**

```text
Represents a unified diff modification hunk.
```

### `DiffHunk.to_unified_string`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:171-174](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L171-L174)

**Signature:**

```python
def to_unified_string(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DiagnosticIssue`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:178-252](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L178-L252)

**Declaration:**

```python
class DiagnosticIssue:
```

**Source docstring:**

```text
Represents a single detected diagnostic defect in codebase or environment.
```

### `DiagnosticIssue.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:192-226](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L192-L226)

**Signature:**

```python
def __init__(self, category: Union[str, DiagnosticCategory] = 'syntax', severity: Union[str, SeverityLevel] = 'warning', file_path: Optional[str] = None, line: Optional[int] = None, column: Optional[int] = None, error_code: str = '', message: str = '', suggested_fix: str = '', auto_fixable: bool = True, confidence_score: float = 1.0, metadata: Optional[Dict[str, Any]] = None, code: Optional[str] = None, remediation: Optional[str] = None, line_number: Optional[int] = None, suggested_action: Any = None, **extra: Any):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DiagnosticIssue.code`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:229-230](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L229-L230)

**Signature:**

```python
def code(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DiagnosticIssue.remediation`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:233-234](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L233-L234)

**Signature:**

```python
def remediation(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DiagnosticIssue.line_number`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:237-238](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L237-L238)

**Signature:**

```python
def line_number(self) -> Optional[int]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DiagnosticIssue.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:240-241](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L240-L241)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DiagnosticIssue.formatted_location`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:244-252](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L244-L252)

**Signature:**

```python
def formatted_location(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HealAction`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:256-308](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L256-L308)

**Declaration:**

```python
class HealAction:
```

**Source docstring:**

```text
Record of a surgical repair action executed on disk or in memory.
```

### `HealAction.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:268-301](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L268-L301)

**Signature:**

```python
def __init__(self, category: Optional[Any] = None, file_path: Optional[str] = None, description: str = '', success: bool = True, diff: Optional[str] = None, action_type: str = 'patch', backup_path: Optional[str] = None, duration_ms: float = 0.0, metadata: Optional[Dict[str, Any]] = None, issue: Optional[Any] = None, details: Optional[str] = None, **extra: Any):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HealAction.details`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:304-305](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L304-L305)

**Signature:**

```python
def details(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HealAction.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:307-308](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L307-L308)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ToolStatus`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:312-319](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L312-L319)

**Declaration:**

```python
class ToolStatus:
```

**Source docstring:**

```text
Status of an external development tool on system PATH.
```

### `EnvironmentSnapshot`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:323-339](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L323-L339)

**Declaration:**

```python
class EnvironmentSnapshot:
```

**Source docstring:**

```text
Detailed health matrix of the host operating system and execution runtime.
```

### `DiagnosticReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:343-405](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L343-L405)

**Declaration:**

```python
class DiagnosticReport:
```

**Source docstring:**

```text
Complete diagnostic audit result across all categories.
```

### `DiagnosticReport.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:367-368](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L367-L368)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DiagnosticReport.to_sarif`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:370-405](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L370-L405)

**Signature:**

```python
def to_sarif(self) -> Dict[str, Any]:
```

**Source docstring:**

```text
Convert diagnostic issues to standard OASIS SARIF v2.1.0 format.
```

### `RollbackManifest`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:409-425](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L409-L425)

**Declaration:**

```python
class RollbackManifest:
```

**Source docstring:**

```text
Manifest of files backed up before autonomous healing for atomic rollback.
```

### `RollbackManifest.save`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:417-419](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L417-L419)

**Signature:**

```python
def save(self, manifest_file: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RollbackManifest.load`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:422-425](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L422-L425)

**Signature:**

```python
def load(cls, manifest_file: str) -> 'RollbackManifest':
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HealReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:429-448](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L429-L448)

**Declaration:**

```python
class HealReport:
```

**Source docstring:**

```text
Comprehensive outcome report of autonomous self-healing execution.
```

### `HealReport.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:443-444](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L443-L444)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HealReport.is_fully_healthy`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:447-448](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L447-L448)

**Signature:**

```python
def is_fully_healthy(self) -> bool:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `InteractiveFixerTUI`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:457-521](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L457-L521)

**Declaration:**

```python
class InteractiveFixerTUI:
```

**Source docstring:**

```text
Terminal UI renderer for T-Zero Autonomous Doctor.
```

### `InteractiveFixerTUI.render_gauge`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:461-473](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L461-L473)

**Signature:**

```python
def render_gauge(percentage: int, width: int = 30) -> str:
```

**Source docstring:**

```text
Render a colored ASCII health progress bar gauge.
```

### `InteractiveFixerTUI.render_cockpit`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:476-508](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L476-L508)

**Signature:**

```python
def render_cockpit(cls, diag: DiagnosticReport, heal: Optional[HealReport] = None):
```

**Source docstring:**

```text
Render full interactive cockpit view.
```

### `InteractiveFixerTUI.render_diff`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:511-521](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L511-L521)

**Signature:**

```python
def render_diff(cls, diff_text: str):
```

**Source docstring:**

```text
Render a unified diff with ANSI syntax colors.
```

### `CWERuleDefinition`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:531-546](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L531-L546)

**Declaration:**

```python
class CWERuleDefinition:
```

**Source docstring:**

```text
Taxonomy definition for a specific Common Weakness Enumeration.
```

### `CWERuleDefinition.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:545-546](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L545-L546)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CWESecurityDatabase`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:549-946](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L549-L946)

**Declaration:**

```python
class CWESecurityDatabase:
```

**Source docstring:**

```text
Master registry of security weaknesses and automated patch strategies.
```

### `CWESecurityDatabase.get_by_cwe`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:928-929](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L928-L929)

**Signature:**

```python
def get_by_cwe(cls, cwe_id: str) -> Optional[CWERuleDefinition]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CWESecurityDatabase.list_by_owasp`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:932-934](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L932-L934)

**Signature:**

```python
def list_by_owasp(cls, owasp_cat: str) -> List[CWERuleDefinition]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CWESecurityDatabase.search_rules`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:937-942](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L937-L942)

**Signature:**

```python
def search_rules(cls, query: str) -> List[CWERuleDefinition]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CWESecurityDatabase.export_catalog_json`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:945-946](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L945-L946)

**Signature:**

```python
def export_catalog_json(cls) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DetailedSecurityRule`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:954-962](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L954-L962)

**Declaration:**

```python
class DetailedSecurityRule(NamedTuple):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DeepSecurityCatalog`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:1044-1053](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1044-L1053)

**Declaration:**

```python
class DeepSecurityCatalog:
```

**Source docstring:**

```text
Registry engine providing fast rule matching and compliance checks.
```

### `DeepSecurityCatalog.get_rules`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:1048-1049](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1048-L1049)

**Signature:**

```python
def get_rules(cls) -> List[DetailedSecurityRule]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DeepSecurityCatalog.get_count`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:1052-1053](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1052-L1053)

**Signature:**

```python
def get_count(cls) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SecurityRule`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:1061-1068](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1061-L1068)

**Declaration:**

```python
class SecurityRule(NamedTuple):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SecurityRulesCatalog`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:1140-1156](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1140-L1156)

**Declaration:**

```python
class SecurityRulesCatalog:
```

**Source docstring:**

```text
Catalog manager providing indexed lookups and rule evaluation.
```

### `SecurityRulesCatalog.get_all_rules`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:1144-1145](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1144-L1145)

**Signature:**

```python
def get_all_rules(cls) -> List[SecurityRule]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SecurityRulesCatalog.get_rules_by_vendor`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:1148-1149](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1148-L1149)

**Signature:**

```python
def get_rules_by_vendor(cls, vendor: str) -> List[SecurityRule]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SecurityRulesCatalog.get_rule_by_id`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:1152-1156](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1152-L1156)

**Signature:**

```python
def get_rule_by_id(cls, rule_id: str) -> SecurityRule:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ErrorSpecification`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:1164-1173](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1164-L1173)

**Declaration:**

```python
class ErrorSpecification(NamedTuple):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `KnowledgeBaseManager`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:1430-1439](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1430-L1439)

**Declaration:**

```python
class KnowledgeBaseManager:
```

**Source docstring:**

```text
Provides query access and lookup for the diagnostic knowledge base.
```

### `KnowledgeBaseManager.get_spec`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:1434-1435](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1434-L1435)

**Signature:**

```python
def get_spec(cls, error_code: str) -> Optional[ErrorSpecification]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `KnowledgeBaseManager.get_all_codes`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:1438-1439](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1438-L1439)

**Signature:**

```python
def get_all_codes(cls) -> List[str]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedKnowledgeEntry`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:1449-1495](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1449-L1495)

**Declaration:**

```python
class ExtendedKnowledgeEntry:
```

**Source docstring:**

```text
Detailed encyclopedia entry for a specific diagnostic defect.
```

### `ExtendedKnowledgeEntry.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:1464-1465](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1464-L1465)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedKnowledgeEntry.to_markdown`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:1467-1495](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1467-L1495)

**Signature:**

```python
def to_markdown(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedKnowledgeBase`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:1498-2362](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L1498-L2362)

**Declaration:**

```python
class ExtendedKnowledgeBase:
```

**Source docstring:**

```text
Master repository and index for software defects and automated repair knowledge.
```

### `ExtendedKnowledgeBase.get_entry`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2328-2329](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2328-L2329)

**Signature:**

```python
def get_entry(cls, code: str) -> Optional[ExtendedKnowledgeEntry]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedKnowledgeBase.list_by_category`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2332-2334](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2332-L2334)

**Signature:**

```python
def list_by_category(cls, category: str) -> List[ExtendedKnowledgeEntry]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedKnowledgeBase.list_by_severity`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2337-2339](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2337-L2339)

**Signature:**

```python
def list_by_severity(cls, severity: str) -> List[ExtendedKnowledgeEntry]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedKnowledgeBase.search_by_keyword`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2342-2351](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2342-L2351)

**Signature:**

```python
def search_by_keyword(cls, query: str) -> List[ExtendedKnowledgeEntry]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedKnowledgeBase.export_all_markdown`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2354-2358](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2354-L2358)

**Signature:**

```python
def export_all_markdown(cls) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedKnowledgeBase.export_all_json`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2361-2362](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2361-L2362)

**Signature:**

```python
def export_all_json(cls) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SystemRepairRecipe`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:2373-2385](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2373-L2385)

**Declaration:**

```python
class SystemRepairRecipe:
```

**Source docstring:**

```text
Executable repair recipe for a specific operating system or toolchain defect.
```

### `SystemRepairPlaybooks`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:2388-2783](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2388-L2783)

**Declaration:**

```python
class SystemRepairPlaybooks:
```

**Source docstring:**

```text

    Exhaustive catalog and execution engine for cross-platform system repair recipes.

```

### `SystemRepairPlaybooks.get_recipe`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2746-2747](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2746-L2747)

**Signature:**

```python
def get_recipe(cls, recipe_id: str) -> Optional[SystemRepairRecipe]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SystemRepairPlaybooks.find_recipe_for_issue`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2750-2751](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2750-L2751)

**Signature:**

```python
def find_recipe_for_issue(cls, diagnostic_code: str) -> Optional[SystemRepairRecipe]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SystemRepairPlaybooks.list_recipes_for_platform`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2754-2758](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2754-L2758)

**Signature:**

```python
def list_recipes_for_platform(cls, target_platform: SystemPlatform) -> List[SystemRepairRecipe]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SystemRepairPlaybooks.execute_recipe_command`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2761-2783](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2761-L2783)

**Signature:**

```python
def execute_recipe_command(cls, recipe: SystemRepairRecipe, dry_run: bool = False) -> Tuple[bool, str]:
```

**Source docstring:**

```text
Executes the appropriate platform command for a given repair recipe.
```

### `OSDoctor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:2792-3256](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2792-L3256)

**Declaration:**

```python
class OSDoctor:
```

**Source docstring:**

```text
Enterprise-grade diagnostic engine for OS, hardware, filesystem, and CLI tools.
```

### `OSDoctor.get_system_platform`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2821-2822](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2821-L2822)

**Signature:**

```python
def get_system_platform(cls) -> SystemPlatform:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `OSDoctor.get_hardware_metrics`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2825-2878](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2825-L2878)

**Signature:**

```python
def get_hardware_metrics(cls) -> Tuple[float, float, int]:
```

**Source docstring:**

```text
Returns (total_ram_gb, available_ram_gb, cpu_cores).
```

### `OSDoctor.get_hardware_metrics.MEMORYSTATUSEX`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:2846-2857](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2846-L2857)

**Declaration:**

```python
class MEMORYSTATUSEX(ctypes.Structure):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `OSDoctor.probe_tool`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2881-2926](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2881-L2926)

**Signature:**

```python
def probe_tool(cls, name: str, min_version: str = '0.0.0', purpose: str = '') -> ToolStatus:
```

**Source docstring:**

```text
Probe executable existence, PATH location, and version string.
```

### `OSDoctor.probe_all_tools`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2931-2941](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2931-L2941)

**Signature:**

```python
def probe_all_tools(cls, use_cache: bool = True) -> Dict[str, ToolStatus]:
```

**Source docstring:**

```text
Run deep toolchain detection across critical and secondary developer tools.
```

### `OSDoctor.check_windows_registry_settings`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2944-2980](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2944-L2980)

**Signature:**

```python
def check_windows_registry_settings(cls) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Inspect critical Windows registry settings (LongPathsEnabled, Python shims).
```

### `OSDoctor.check_path_environment`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:2983-3029](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L2983-L3029)

**Signature:**

```python
def check_path_environment(cls) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Check system PATH for invalid directories, dead shims, and redundant entries.
```

### `OSDoctor.check_file_locks_and_permissions`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3032-3083](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3032-L3083)

**Signature:**

```python
def check_file_locks_and_permissions(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Inspect workspace files for exclusive file locks, read-only bits, and stale git locks.
```

### `OSDoctor.check_bytecode_and_temp_bloat`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3086-3134](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3086-L3134)

**Signature:**

```python
def check_bytecode_and_temp_bloat(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scan for orphaned .pyc files, corrupted __pycache__, and test cache bloat.
```

### `OSDoctor.capture_snapshot`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3137-3166](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3137-L3166)

**Signature:**

```python
def capture_snapshot(cls, workspace_dir: str = '.') -> EnvironmentSnapshot:
```

**Source docstring:**

```text
Capture comprehensive state snapshot of the active host environment.
```

### `OSDoctor.execute_os_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3169-3256](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3169-L3256)

**Signature:**

```python
def execute_os_heals(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:**

```text
Execute autonomous healing on OS, file lock, and cache issues.
```

### `DiskPartitionHealth`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:3267-3274](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3267-L3274)

**Declaration:**

```python
class DiskPartitionHealth:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `NetworkPortStatus`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:3278-3283](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3278-L3283)

**Declaration:**

```python
class NetworkPortStatus:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedDiagnosticSummary`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:3287-3297](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3287-L3297)

**Declaration:**

```python
class ExtendedDiagnosticSummary:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedSystemDiagnostics`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:3300-3716](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3300-L3716)

**Declaration:**

```python
class ExtendedSystemDiagnostics:
```

**Source docstring:**

```text

    Exhaustive low-overhead system inspection engine for software engineering workstations.
    Strictly reads OS signals without modifying system state or making external API calls.

```

### `ExtendedSystemDiagnostics.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3325-3327](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3325-L3327)

**Signature:**

```python
def __init__(self, workspace_path: Optional[str] = None):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedSystemDiagnostics._detect_platform`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3329-3337](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3329-L3337)

**Signature:**

```python
def _detect_platform(self) -> SystemPlatform:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ExtendedSystemDiagnostics.inspect_disk_health`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3342-3421](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3342-L3421)

**Signature:**

```python
def inspect_disk_health(self) -> Tuple[List[DiskPartitionHealth], List[DiagnosticIssue]]:
```

**Source docstring:**

```text

        Scans mount points and current working drive for disk space thresholds.
        Emits warning (>85% used) and critical (>95% used or <2GB free) issues.

```

### `ExtendedSystemDiagnostics.inspect_temp_directory_exhaustion`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3423-3452](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3423-L3452)

**Signature:**

```python
def inspect_temp_directory_exhaustion(self) -> Tuple[bool, List[DiagnosticIssue]]:
```

**Source docstring:**

```text

        Checks if system temp directory is cluttered with >5,000 stale temp files
        or large abandoned build directories.

```

### `ExtendedSystemDiagnostics.inspect_dev_ports`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3457-3495](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3457-L3495)

**Signature:**

```python
def inspect_dev_ports(self) -> Tuple[List[NetworkPortStatus], List[DiagnosticIssue]]:
```

**Source docstring:**

```text

        Fast local socket scan across standard development server ports.
        Identifies ports already bound which might cause 'EADDRINUSE' errors.

```

### `ExtendedSystemDiagnostics.inspect_windows_registry_policies`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3500-3571](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3500-L3571)

**Signature:**

```python
def inspect_windows_registry_policies(self) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text

        Checks critical Windows developer settings via registry inspection:
          1. LongPathsEnabled (avoids 260 character MAX_PATH failures in node_modules and python venvs)
          2. DeveloperMode (allows symlink creation without UAC elevation)

```

### `ExtendedSystemDiagnostics.inspect_posix_permissions`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3576-3624](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3576-L3624)

**Signature:**

```python
def inspect_posix_permissions(self) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text

        Verifies correct permissions on user SSH keys, git credentials, and tmp directory.

```

### `ExtendedSystemDiagnostics.inspect_stale_build_artifacts`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3629-3676](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3629-L3676)

**Signature:**

```python
def inspect_stale_build_artifacts(self) -> Tuple[List[str], List[DiagnosticIssue]]:
```

**Source docstring:**

```text

        Detects massive accumulations of build artifacts, test caches, and orphaned locks
        in the workspace (`.pytest_cache`, `.mypy_cache`, `.ruff_cache`, `target/`, `dist/`).

```

### `ExtendedSystemDiagnostics.run_all_extended_diagnostics`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3681-3716](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3681-L3716)

**Signature:**

```python
def run_all_extended_diagnostics(self) -> Tuple[ExtendedDiagnosticSummary, List[DiagnosticIssue]]:
```

**Source docstring:**

```text

        Executes all extended diagnostics in parallel-safe, zero-side-effect mode.
        Returns aggregate summary and normalized DiagnosticIssues.

```

### `VenvDoctor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:3726-4002](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3726-L4002)

**Declaration:**

```python
class VenvDoctor:
```

**Source docstring:**

```text
Specialized doctor for Python virtual environments and dependency topologies.
```

### `VenvDoctor.detect_workspace_venvs`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3732-3740](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3732-L3740)

**Signature:**

```python
def detect_workspace_venvs(cls, workspace_dir: str = '.') -> List[Path]:
```

**Source docstring:**

```text
Locate all local virtualenv directories in workspace root.
```

### `VenvDoctor.parse_pyvenv_cfg`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3743-3757](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3743-L3757)

**Signature:**

```python
def parse_pyvenv_cfg(cls, cfg_path: Path) -> Dict[str, str]:
```

**Source docstring:**

```text
Parse key-value pairs from a pyvenv.cfg file.
```

### `VenvDoctor.inspect_virtualenv`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3760-3786](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3760-L3786)

**Signature:**

```python
def inspect_virtualenv(cls, venv_dir: Path) -> Tuple[bool, Optional[str], Dict[str, Any]]:
```

**Source docstring:**

```text
Validate virtualenv structure, pyvenv.cfg, and interpreter binary.
```

### `VenvDoctor.parse_requirements_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3789-3809](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3789-L3809)

**Signature:**

```python
def parse_requirements_file(cls, req_file: Path) -> List[Tuple[str, Optional[str]]]:
```

**Source docstring:**

```text
Extract package names and version specifiers from requirements.txt.
```

### `VenvDoctor.check_dependency_drift`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3812-3844](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3812-L3844)

**Signature:**

```python
def check_dependency_drift(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Cross-reference requirements against currently installed packages.
```

### `VenvDoctor.check_corrupted_site_packages`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3847-3884](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3847-L3884)

**Signature:**

```python
def check_corrupted_site_packages(cls, venv_dir: Path) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scan site-packages for empty or corrupted .dist-info / .egg-info remnants.
```

### `VenvDoctor.diagnose`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3887-3930](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3887-L3930)

**Signature:**

```python
def diagnose(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Run complete virtualenv diagnostic suite.
```

### `VenvDoctor.execute_venv_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:3933-4002](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L3933-L4002)

**Signature:**

```python
def execute_venv_heals(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:**

```text
Execute autonomous healing on virtualenv configurations and corruptions.
```

### `ASTSyntaxHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:4011-4440](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4011-L4440)

**Declaration:**

```python
class ASTSyntaxHealer:
```

**Source docstring:**

```text
Enterprise AST parser and surgical auto-repair engine for source code syntax defects.
```

### `ASTSyntaxHealer.scan_encoding_and_invisible_chars`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4022-4063](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4022-L4063)

**Signature:**

```python
def scan_encoding_and_invisible_chars(cls, file_path: str, raw_bytes: bytes) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect UTF-8 BOM and phantom zero-width spaces that disrupt lexers.
```

### `ASTSyntaxHealer.detect_mixed_indentation`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4066-4112](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4066-L4112)

**Signature:**

```python
def detect_mixed_indentation(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect mixed tabs and spaces causing TabError or inconsistent blocks.
```

### `ASTSyntaxHealer.analyze_syntax_error`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4115-4161](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4115-L4161)

**Signature:**

```python
def analyze_syntax_error(cls, file_path: str, content: str, err: SyntaxError) -> DiagnosticIssue:
```

**Source docstring:**

```text
Analyze Python SyntaxError traceback to determine surgical repair strategy.
```

### `ASTSyntaxHealer.scan_python_idioms_and_regex`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4164-4218](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4164-L4218)

**Signature:**

```python
def scan_python_idioms_and_regex(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect legacy Python 2 idioms and invalid regex escape sequences.
```

### `ASTSyntaxHealer.heal_string`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4221-4251](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4221-L4251)

**Signature:**

```python
def heal_string(cls, content: str, filename: str = 'snippet.py') -> Any:
```

**Source docstring:**

```text
In-memory string healing helper for syntax errors, colons, BOM, and legacy idioms.
```

### `ASTSyntaxHealer.heal_string.StringHealResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:4224-4228](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4224-L4228)

**Declaration:**

```python
class StringHealResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTSyntaxHealer.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4254-4297](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4254-L4297)

**Signature:**

```python
def diagnose_file(cls, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scan a single source file for all syntax, encoding, and idiom defects.
```

### `ASTSyntaxHealer.execute_syntax_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4300-4440](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4300-L4440)

**Signature:**

```python
def execute_syntax_heals(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:**

```text
Execute surgical regex and line-level patches to heal syntax flaws.
```

### `ImportGraphHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:4449-4831](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4449-L4831)

**Declaration:**

```python
class ImportGraphHealer:
```

**Source docstring:**

```text
Graph-theoretic dependency analyzer and surgical import injector.
```

### `ImportGraphHealer.check_stdlib_shadowing`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4546-4568](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4546-L4568)

**Signature:**

```python
def check_stdlib_shadowing(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect workspace files that dangerously shadow Python standard library modules.
```

### `ImportGraphHealer.scan_file_imports_and_references`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4571-4591](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4571-L4591)

**Signature:**

```python
def scan_file_imports_and_references(cls, file_path: str, tree: ast.AST) -> Tuple[Set[str], Set[str], List[ast.AST]]:
```

**Source docstring:**

```text
Extract imported symbols, referenced names, and import AST nodes.
```

### `ImportGraphHealer.detect_missing_stdlib_imports`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4594-4616](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4594-L4616)

**Signature:**

```python
def detect_missing_stdlib_imports(cls, file_path: str, content: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect standard library symbols used in code without being imported.
```

### `ImportGraphHealer.detect_wildcard_imports`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4619-4638](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4619-L4638)

**Signature:**

```python
def detect_wildcard_imports(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect wildcard 'from module import *' anti-patterns.
```

### `ImportGraphHealer.build_workspace_import_graph`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4641-4680](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4641-L4680)

**Signature:**

```python
def build_workspace_import_graph(cls, workspace_dir: str = '.') -> Tuple[Dict[str, Set[str]], Dict[str, str]]:
```

**Source docstring:**

```text
Construct directed import graph (module_name -> set of imported module_names).
```

### `ImportGraphHealer.find_circular_import_cycles`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4683-4722](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4683-L4722)

**Signature:**

```python
def find_circular_import_cycles(cls, graph: Dict[str, Set[str]]) -> List[List[str]]:
```

**Source docstring:**

```text
Find all circular import cycles using Tarjan's Strongly Connected Components algorithm.
```

### `ImportGraphHealer.find_circular_import_cycles.strongconnect`

**Kind:** Nested function<br>
**Source:** [tzero/tzero_pc_fixer.py:4692-4716](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4692-L4716)

**Signature:**

```python
def strongconnect(node: str):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ImportGraphHealer.diagnose_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4725-4768](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4725-L4768)

**Signature:**

```python
def diagnose_workspace(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Diagnose standard library shadowing, wildcard imports, missing imports, and cycles.
```

### `ImportGraphHealer.execute_import_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4771-4831](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4771-L4831)

**Signature:**

```python
def execute_import_heals(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:**

```text
Inject missing standard imports at top of source files.
```

### `CodeSmellsHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:4840-5066](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4840-L5066)

**Declaration:**

```python
class CodeSmellsHealer:
```

**Source docstring:**

```text
AST visitor and transformer for eliminating code smells and anti-patterns.
```

### `CodeSmellsHealer.scan_bare_excepts`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4851-4869](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4851-L4869)

**Signature:**

```python
def scan_bare_excepts(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect bare 'except:' clauses that intercept KeyboardInterrupt and SystemExit.
```

### `CodeSmellsHealer.scan_mutable_defaults`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4872-4892](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4872-L4892)

**Signature:**

```python
def scan_mutable_defaults(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect mutable default arguments in function signatures (def fn(x=[]):).
```

### `CodeSmellsHealer.scan_deprecated_apis`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4895-4920](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4895-L4920)

**Signature:**

```python
def scan_deprecated_apis(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect usage of removed or deprecated Python standard library functions.
```

### `CodeSmellsHealer.scan_quadratic_string_concat`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4923-4944](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4923-L4944)

**Signature:**

```python
def scan_quadratic_string_concat(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect quadratic string concatenation (s += ...) inside loops.
```

### `CodeSmellsHealer.heal_code_smells`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4947-4977](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4947-L4977)

**Signature:**

```python
def heal_code_smells(cls, content: str, filename: str = 'snippet.py') -> Any:
```

**Source docstring:**

```text
In-memory code smell repair helper.
```

### `CodeSmellsHealer.heal_code_smells.StringHealResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:4950-4954](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4950-L4954)

**Declaration:**

```python
class StringHealResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `CodeSmellsHealer.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:4980-4999](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L4980-L4999)

**Signature:**

```python
def diagnose_file(cls, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scan file for code smells, anti-patterns, and deprecated APIs.
```

### `CodeSmellsHealer.execute_smell_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5002-5066](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5002-L5066)

**Signature:**

```python
def execute_smell_heals(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:**

```text
Execute surgical repairs for bare excepts, mutable defaults, and deprecated APIs.
```

### `ASTTypeModernizer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:5075-5330](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5075-L5330)

**Declaration:**

```python
class ASTTypeModernizer:
```

**Source docstring:**

```text
AST visitor and transformer for upgrading type hints to modern Python standards.
```

### `ASTTypeModernizer.scan_legacy_typing_generics`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5088-5117](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5088-L5117)

**Signature:**

```python
def scan_legacy_typing_generics(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect legacy typing module collections (typing.List, typing.Dict) eligible for PEP 585.
```

### `ASTTypeModernizer.scan_legacy_optional_and_union`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5120-5149](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5120-L5149)

**Signature:**

```python
def scan_legacy_optional_and_union(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect Optional[T] and Union[A, B] eligible for PEP 604 pipe syntax (A | B).
```

### `ASTTypeModernizer.scan_dataclass_mutable_fields`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5152-5196](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5152-L5196)

**Signature:**

```python
def scan_dataclass_mutable_fields(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect mutable defaults directly assigned to fields in @dataclass definitions.
```

### `ASTTypeModernizer.modernize_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5199-5229](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5199-L5229)

**Signature:**

```python
def modernize_code(cls, content: str, filename: str = 'snippet.py') -> Any:
```

**Source docstring:**

```text
In-memory type modernization helper.
```

### `ASTTypeModernizer.modernize_code.StringHealResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:5202-5206](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5202-L5206)

**Declaration:**

```python
class StringHealResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTTypeModernizer.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5232-5254](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5232-L5254)

**Signature:**

```python
def diagnose_file(cls, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scan file for all type modernization opportunities and dataclass flaws.
```

### `ASTTypeModernizer.execute_type_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5257-5330](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5257-L5330)

**Signature:**

```python
def execute_type_heals(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:**

```text
Execute surgical regex/AST transforms for PEP 585/604 and dataclass fields.
```

### `PerformanceFinding`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:5341-5349](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5341-L5349)

**Declaration:**

```python
class PerformanceFinding:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PerformanceProfilerHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:5352-5575](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5352-L5575)

**Declaration:**

```python
class PerformanceProfilerHealer:
```

**Source docstring:**

```text

    Analyzes AST syntax trees for algorithmic complexity degradation and memory bloat.
    Provides surgical code repairs for common Python performance pitfalls.

```

### `PerformanceProfilerHealer.scan_quadratic_string_concat`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5361-5386](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5361-L5386)

**Signature:**

```python
def scan_quadratic_string_concat(cls, tree: ast.AST, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detects string concatenation with '+=' inside loops.
```

### `PerformanceProfilerHealer.scan_listcomp_reduction_allocations`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5389-5424](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5389-L5424)

**Signature:**

```python
def scan_listcomp_reduction_allocations(cls, tree: ast.AST, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text

        Detects list comprehensions passed to reduction functions:
        e.g. sum([x * 2 for x in items]) -> allocates intermediate list in memory!
        Better: sum(x * 2 for x in items) -> generator expression, O(1) memory!

```

### `PerformanceProfilerHealer.scan_range_len_antipattern`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5427-5456](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5427-L5456)

**Signature:**

```python
def scan_range_len_antipattern(cls, tree: ast.AST, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text

        Detects 'for i in range(len(items)): ... items[i]' anti-pattern.
        Prefer 'for item in items:' or 'for i, item in enumerate(items):'.

```

### `PerformanceProfilerHealer.scan_unclosed_open_calls`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5459-5493](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5459-L5493)

**Signature:**

```python
def scan_unclosed_open_calls(cls, tree: ast.AST, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text

        Detects raw 'open(...)' calls not inside a 'with' context manager or assigned to a variable
        without guaranteed try/finally closure.

```

### `PerformanceProfilerHealer.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5496-5514](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5496-L5514)

**Signature:**

```python
def diagnose_file(cls, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scans file for all performance anti-patterns and resource leaks.
```

### `PerformanceProfilerHealer.execute_performance_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5517-5575](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5517-L5575)

**Signature:**

```python
def execute_performance_heals(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:**

```text
Applies surgical optimizations such as converting sum([...]) to sum(...).
```

### `ASTStaticAnalyzer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:5585-5859](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5585-L5859)

**Declaration:**

```python
class ASTStaticAnalyzer:
```

**Source docstring:**

```text
Deep AST semantic checker and defect auto-remediator.
```

### `ASTStaticAnalyzer.compute_cyclomatic_complexity`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5594-5604](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5594-L5604)

**Signature:**

```python
def compute_cyclomatic_complexity(cls, node: ast.AST) -> int:
```

**Source docstring:**

```text
Calculate McCabe cyclomatic complexity of an AST block.
```

### `ASTStaticAnalyzer.check_assert_tuples`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5607-5625](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5607-L5625)

**Signature:**

```python
def check_assert_tuples(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect 'assert (cond, msg)' bug which always evaluates to True in Python.
```

### `ASTStaticAnalyzer.check_is_literal_comparisons`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5628-5649](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5628-L5649)

**Signature:**

```python
def check_is_literal_comparisons(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect 'is' comparison with integer, string, or float literals.
```

### `ASTStaticAnalyzer.check_unreachable_code`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5652-5678](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5652-L5678)

**Signature:**

```python
def check_unreachable_code(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect statements directly following unconditional return, raise, break, continue.
```

### `ASTStaticAnalyzer.check_duplicate_dict_keys`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5681-5704](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5681-L5704)

**Signature:**

```python
def check_duplicate_dict_keys(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect duplicate literal keys in dictionary definitions.
```

### `ASTStaticAnalyzer.check_high_complexity_functions`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5707-5726](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5707-L5726)

**Signature:**

```python
def check_high_complexity_functions(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect functions with McCabe cyclomatic complexity > 15.
```

### `ASTStaticAnalyzer.check_redundant_booleans`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5729-5766](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5729-L5766)

**Signature:**

```python
def check_redundant_booleans(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Detect redundant '== True' or '== False' boolean comparisons.
```

### `ASTStaticAnalyzer.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5769-5790](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5769-L5790)

**Signature:**

```python
def diagnose_file(cls, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Run all AST static analysis checks on a source file.
```

### `ASTStaticAnalyzer.execute_linter_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5793-5859](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5793-L5859)

**Signature:**

```python
def execute_linter_heals(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:**

```text
Execute surgical repairs for assert tuples, 'is' literal comparisons, and redundant booleans.
```

### `SecurityZeroLeakDoctor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:5868-6180](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5868-L6180)

**Declaration:**

```python
class SecurityZeroLeakDoctor:
```

**Source docstring:**

```text
Enterprise 100% Zero-Leak scanner and autonomous secret remediation engine.
```

### `SecurityZeroLeakDoctor.sanitize_string`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5905-5937](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5905-L5937)

**Signature:**

```python
def sanitize_string(cls, content: str) -> Any:
```

**Source docstring:**

```text
Sanitizes an in-memory code string by replacing hardcoded secrets with os.environ.get(...).
```

### `SecurityZeroLeakDoctor.sanitize_string.StringSanitizeResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:5908-5912](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5908-L5912)

**Declaration:**

```python
class StringSanitizeResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SecurityZeroLeakDoctor.scan_secrets_in_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5940-5976](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5940-L5976)

**Signature:**

```python
def scan_secrets_in_file(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scan file content against high-entropy secret regular expressions.
```

### `SecurityZeroLeakDoctor.scan_insecure_functions`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:5979-6037](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L5979-L6037)

**Signature:**

```python
def scan_insecure_functions(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scan AST for insecure eval, exec, and dangerous deserialization calls.
```

### `SecurityZeroLeakDoctor.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6040-6063](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6040-L6063)

**Signature:**

```python
def diagnose_file(cls, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scan file for all security flaws and hardcoded credentials.
```

### `SecurityZeroLeakDoctor.execute_security_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6066-6180](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6066-L6180)

**Signature:**

```python
def execute_security_heals(cls, issues: List[DiagnosticIssue], workspace_dir: str = '.', dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:**

```text
Execute autonomous remediation: migrate secrets to .env and patch yaml.load.
```

### `PolyglotConfigHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:6189-6476](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6189-L6476)

**Declaration:**

```python
class PolyglotConfigHealer:
```

**Source docstring:**

```text
Specialized repair engine for JSON, YAML, Gitignore, and Gitattributes files.
```

### `PolyglotConfigHealer.heal_json_string`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6208-6221](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6208-L6221)

**Signature:**

```python
def heal_json_string(cls, content: str) -> Any:
```

**Source docstring:**

```text
Helper to repair trailing commas and single quotes in JSON strings.
```

### `PolyglotConfigHealer.heal_json_string.JsonHealResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:6211-6214](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6211-L6214)

**Declaration:**

```python
class JsonHealResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotConfigHealer.repair_json_text`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6224-6245](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6224-L6245)

**Signature:**

```python
def repair_json_text(cls, text: str) -> Tuple[bool, str]:
```

**Source docstring:**

```text
Surgically repair trailing commas, single quotes, and comments in JSON.
```

### `PolyglotConfigHealer.check_json_files`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6248-6278](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6248-L6278)

**Signature:**

```python
def check_json_files(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Inspect all JSON files in workspace for syntax errors and trailing commas.
```

### `PolyglotConfigHealer.check_gitignore_hygiene`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6284-6331](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6284-L6331)

**Signature:**

```python
def check_gitignore_hygiene(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Verify .gitignore exists and contains critical secret patterns (.env, *.key).
```

### `PolyglotConfigHealer.check_gitattributes`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6337-6357](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6337-L6357)

**Signature:**

```python
def check_gitattributes(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Verify .gitattributes exists to prevent cross-platform CRLF/LF chaos.
```

### `PolyglotConfigHealer.diagnose_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6360-6366](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6360-L6366)

**Signature:**

```python
def diagnose_workspace(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Run all polyglot configuration and git hygiene audits.
```

### `PolyglotConfigHealer.execute_config_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6369-6476](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6369-L6476)

**Signature:**

```python
def execute_config_heals(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:**

```text
Execute repairs for JSON files, .gitignore, and .gitattributes.
```

### `LintFixResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:6487-6492](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6487-L6492)

**Declaration:**

```python
class LintFixResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MarkdownLinterHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:6498-6620](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6498-L6620)

**Declaration:**

```python
class MarkdownLinterHealer:
```

**Source docstring:**

```text

    Scans and surgically repairs Markdown files without destroying code fences or inline formatting.

```

### `MarkdownLinterHealer.lint_and_heal`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6504-6620](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6504-L6620)

**Signature:**

```python
def lint_and_heal(file_path: str, content: str) -> LintFixResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TomlLinterHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:6626-6707](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6626-L6707)

**Declaration:**

```python
class TomlLinterHealer:
```

**Source docstring:**

```text

    Lints and validates pyproject.toml, Cargo.toml, and other TOML files.

```

### `TomlLinterHealer.lint_and_heal`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6632-6707](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6632-L6707)

**Signature:**

```python
def lint_and_heal(file_path: str, content: str) -> LintFixResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `YamlCiCdLinterHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:6713-6823](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6713-L6823)

**Declaration:**

```python
class YamlCiCdLinterHealer:
```

**Source docstring:**

```text

    Validates GitHub Actions workflows and YAML deployment specs.

```

### `YamlCiCdLinterHealer.lint_and_heal`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6738-6823](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6738-L6823)

**Signature:**

```python
def lint_and_heal(cls, file_path: str, content: str) -> LintFixResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DockerfileDeepLinterHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:6829-6938](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6829-L6938)

**Declaration:**

```python
class DockerfileDeepLinterHealer:
```

**Source docstring:**

```text

    Validates Dockerfiles for security, cache optimization, and layer reduction.

```

### `DockerfileDeepLinterHealer.lint_and_heal`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6835-6938](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6835-L6938)

**Signature:**

```python
def lint_and_heal(file_path: str, content: str) -> LintFixResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MakefileLinterHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:6944-7011](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6944-L7011)

**Declaration:**

```python
class MakefileLinterHealer:
```

**Source docstring:**

```text

    Diagnoses and repairs Makefile tab indentation bugs ('missing separator').

```

### `MakefileLinterHealer.lint_and_heal`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:6950-7011](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L6950-L7011)

**Signature:**

```python
def lint_and_heal(file_path: str, content: str) -> LintFixResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SqlMigrationLinter`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7017-7070](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7017-L7070)

**Declaration:**

```python
class SqlMigrationLinter:
```

**Source docstring:**

```text

    Static analyzer for database schema scripts, migrations, and SQL queries.

```

### `SqlMigrationLinter.lint_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7029-7070](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7029-L7070)

**Signature:**

```python
def lint_file(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `TokenMatch`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7081-7085](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7081-L7085)

**Declaration:**

```python
class TokenMatch:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `JavaScriptTypeScriptDoctor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7088-7205](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7088-L7205)

**Declaration:**

```python
class JavaScriptTypeScriptDoctor:
```

**Source docstring:**

```text
Lexical analyzer and anti-pattern healer for JS and TS codebases.
```

### `JavaScriptTypeScriptDoctor.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7098-7159](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7098-L7159)

**Signature:**

```python
def diagnose_file(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `JavaScriptTypeScriptDoctor.execute_heals`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7162-7205](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7162-L7205)

**Signature:**

```python
def execute_heals(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustToolchainDoctor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7208-7279](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7208-L7279)

**Declaration:**

```python
class RustToolchainDoctor:
```

**Source docstring:**

```text
Audits Rust Cargo configurations and source code patterns.
```

### `RustToolchainDoctor.diagnose_cargo_toml`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7215-7252](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7215-L7252)

**Signature:**

```python
def diagnose_cargo_toml(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RustToolchainDoctor.diagnose_source_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7255-7279](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7255-L7279)

**Signature:**

```python
def diagnose_source_file(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GoToolchainDoctor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7282-7313](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7282-L7313)

**Declaration:**

```python
class GoToolchainDoctor:
```

**Source docstring:**

```text
Diagnostics for Go go.mod modules and source code.
```

### `GoToolchainDoctor.diagnose_go_mod`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7286-7313](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7286-L7313)

**Signature:**

```python
def diagnose_go_mod(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ShellScriptDoctor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7316-7359](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7316-L7359)

**Declaration:**

```python
class ShellScriptDoctor:
```

**Source docstring:**

```text
Diagnostics for Bash and POSIX shell scripts (.sh).
```

### `ShellScriptDoctor.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7320-7359](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7320-L7359)

**Signature:**

```python
def diagnose_file(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PolyglotDoctor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7369-7711](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7369-L7711)

**Declaration:**

```python
class PolyglotDoctor:
```

**Source docstring:**

```text
Specialized doctor for polyglot language toolchains and container configurations.
```

### `PolyglotDoctor.check_nodejs_project`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7381-7476](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7381-L7476)

**Signature:**

```python
def check_nodejs_project(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Inspect package.json, package-lock.json, and tsconfig.json for common defects.
```

### `PolyglotDoctor.check_rust_project`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7482-7543](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7482-L7543)

**Signature:**

```python
def check_rust_project(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Inspect Cargo.toml and target directory for Rust projects.
```

### `PolyglotDoctor.check_go_project`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7549-7590](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7549-L7590)

**Signature:**

```python
def check_go_project(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Inspect go.mod and go.sum files in Go workspaces.
```

### `PolyglotDoctor.check_dockerfiles`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7596-7647](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7596-L7647)

**Signature:**

```python
def check_dockerfiles(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Inspect Dockerfile and compose manifests for security and performance smells.
```

### `PolyglotDoctor.check_ci_workflows`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7653-7700](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7653-L7700)

**Signature:**

```python
def check_ci_workflows(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Inspect .github/workflows YAML manifests for syntax flaws and security issues.
```

### `PolyglotDoctor.diagnose_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7703-7711](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7703-L7711)

**Signature:**

```python
def diagnose_workspace(cls, workspace_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Run all polyglot ecosystem diagnostic checks.
```

### `CodeCloneBlock`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7722-7728](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7722-L7728)

**Declaration:**

```python
class CodeCloneBlock:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DuplicateCloneGroup`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7732-7736](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7732-L7736)

**Declaration:**

```python
class DuplicateCloneGroup:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ASTDuplicityRefactorer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7739-7838](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7739-L7838)

**Declaration:**

```python
class ASTDuplicityRefactorer:
```

**Source docstring:**

```text

    Scans workspaces for copy-pasted functions and compound statement blocks (6+ lines).
    Uses normalized AST subtree hashing for language-level clone detection.

```

### `ASTDuplicityRefactorer._normalize_ast_node`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7748-7753](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7748-L7753)

**Signature:**

```python
def _normalize_ast_node(cls, node: ast.AST) -> str:
```

**Source docstring:**

```text
Serializes AST structure discarding line numbers and variable names for Type-2 detection.
```

### `ASTDuplicityRefactorer.scan_file_for_clones`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7756-7784](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7756-L7784)

**Signature:**

```python
def scan_file_for_clones(cls, file_path: str, content: str) -> List[CodeCloneBlock]:
```

**Source docstring:**

```text
Extracts candidate compound statement blocks eligible for clone comparison.
```

### `ASTDuplicityRefactorer.find_duplicate_groups`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7787-7838](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7787-L7838)

**Signature:**

```python
def find_duplicate_groups(cls, workspace_dir: str = '.') -> Tuple[List[DuplicateCloneGroup], List[DiagnosticIssue]]:
```

**Source docstring:**

```text
Scans workspace directory for duplicate clone clusters.
```

### `BenchmarkScenario`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7849-7855](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7849-L7855)

**Declaration:**

```python
class BenchmarkScenario:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `BenchmarkResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7859-7868](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7859-L7868)

**Declaration:**

```python
class BenchmarkResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `FixerBenchmarkSuite`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7871-7988](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7871-L7988)

**Declaration:**

```python
class FixerBenchmarkSuite:
```

**Source docstring:**

```text
Automated benchmark harness for evaluating T-Zero self-healing capabilities.
```

### `FixerBenchmarkSuite.run_benchmark`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7912-7970](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7912-L7970)

**Signature:**

```python
def run_benchmark(cls) -> BenchmarkResult:
```

**Source docstring:**

```text
Run all 27 synthetic defect scenarios in an isolated temp sandbox.
```

### `FixerBenchmarkSuite.render_benchmark_report`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:7973-7988](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7973-L7988)

**Signature:**

```python
def render_benchmark_report(cls, res: BenchmarkResult):
```

**Source docstring:**

```text
Render beautiful ANSI benchmark dashboard.
```

### `RegressionTestCase`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:7999-8006](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L7999-L8006)

**Declaration:**

```python
class RegressionTestCase:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `RegressionResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:8010-8015](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8010-L8015)

**Declaration:**

```python
class RegressionResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutomatedRegressionSuite`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:8018-8547](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8018-L8547)

**Declaration:**

```python
class AutomatedRegressionSuite:
```

**Source docstring:**

```text

    Exhaustive regression test suite containing 100+ diagnostic & repair scenarios.
    Ensures 0 regressions and 100% mathematical fidelity across all T-Zero healers.

```

### `AutomatedRegressionSuite.run_suite`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:8458-8547](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8458-L8547)

**Signature:**

```python
def run_suite(cls) -> RegressionResult:
```

**Source docstring:**

```text

        Executes all scenarios, runs healers, checks assertions, and verifies AST parses.

```

### `GitHookIntegrator`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:8557-8605](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8557-L8605)

**Declaration:**

```python
class GitHookIntegrator:
```

**Source docstring:**

```text
Installs and manages git pre-commit and pre-push hooks.
```

### `GitHookIntegrator.install_hooks`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:8582-8605](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8582-L8605)

**Signature:**

```python
def install_hooks(cls, workspace_dir: str = '.') -> Tuple[bool, str]:
```

**Source docstring:**

```text
Installs pre-commit hook script into .git/hooks/pre-commit.
```

### `CiCdWorkflowGenerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:8608-8658](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8608-L8658)

**Declaration:**

```python
class CiCdWorkflowGenerator:
```

**Source docstring:**

```text
Generates CI/CD quality gate workflow configurations.
```

### `CiCdWorkflowGenerator.generate_github_workflow`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:8612-8658](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8612-L8658)

**Signature:**

```python
def generate_github_workflow(cls, workspace_dir: str = '.') -> Tuple[bool, str]:
```

**Source docstring:**

```text
Generates .github/workflows/tzero_gate.yml.
```

### `SarifReportExporter`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:8661-8734](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8661-L8734)

**Declaration:**

```python
class SarifReportExporter:
```

**Source docstring:**

```text
Converts T-Zero diagnostic reports into SARIF 2.1.0 standard schema.
```

### `SarifReportExporter.export_sarif`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:8665-8734](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8665-L8734)

**Signature:**

```python
def export_sarif(cls, issues: List[DiagnosticIssue], workspace_dir: str = '.') -> str:
```

**Source docstring:**

```text
Serializes issues into official OASIS SARIF v2.1.0 JSON.
```

### `JUnitXmlExporter`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:8737-8767](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8737-L8767)

**Declaration:**

```python
class JUnitXmlExporter:
```

**Source docstring:**

```text
Exports diagnostic issues to JUnit XML for dashboard reporting.
```

### `JUnitXmlExporter.export_junit_xml`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:8741-8767](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8741-L8767)

**Signature:**

```python
def export_junit_xml(cls, issues: List[DiagnosticIssue]) -> str:
```

**Source docstring:**

```text
Generates standard JUnit XML testsuite element.
```

### `E2EVerificationReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:8778-8788](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8778-L8788)

**Declaration:**

```python
class E2EVerificationReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SyntheticWorkspaceGenerator`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:8791-8963](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8791-L8963)

**Declaration:**

```python
class SyntheticWorkspaceGenerator:
```

**Source docstring:**

```text

    Constructs high-fidelity synthetic repositories with deliberate defects for automated verification.

```

### `SyntheticWorkspaceGenerator.create_synthetic_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:8797-8900](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8797-L8900)

**Signature:**

```python
def create_synthetic_workspace(cls, target_dir: Optional[str] = None) -> str:
```

**Source docstring:**

```text

        Creates a temporary directory populated with realistic project files containing
        deliberate defects across syntax, imports, secrets, configs, and environment.

```

### `SyntheticWorkspaceGenerator.run_e2e_self_healing_verification`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:8903-8963](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8903-L8963)

**Signature:**

```python
def run_e2e_self_healing_verification(cls, workspace_dir: Optional[str] = None) -> E2EVerificationReport:
```

**Source docstring:**

```text

        Executes end-to-end diagnosis, auto-healing, re-diagnosis, and atomic rollback verification.

```

### `VulnerabilityAdvisory`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:8975-8983](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8975-L8983)

**Declaration:**

```python
class VulnerabilityAdvisory:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DependencyVulnerabilityAuditor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:8986-9246](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L8986-L9246)

**Declaration:**

```python
class DependencyVulnerabilityAuditor:
```

**Source docstring:**

```text

    Scans project dependency files offline against known CVE security advisories.

```

### `DependencyVulnerabilityAuditor._parse_version_tuple`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9148-9153](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9148-L9153)

**Signature:**

```python
def _parse_version_tuple(cls, ver_str: str) -> Tuple[int, ...]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DependencyVulnerabilityAuditor.scan_requirements_txt`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9156-9195](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9156-L9195)

**Signature:**

```python
def scan_requirements_txt(cls, file_path: str, content: str) -> List[DiagnosticIssue]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DependencyVulnerabilityAuditor.execute_upgrades`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9198-9246](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9198-L9246)

**Signature:**

```python
def execute_upgrades(cls, issues: List[DiagnosticIssue], dry_run: bool = False) -> List[HealAction]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `EditorConfigHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:9257-9322](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9257-L9322)

**Declaration:**

```python
class EditorConfigHealer:
```

**Source docstring:**

```text
Standardizes project .editorconfig files for uniform line endings and indentations.
```

### `EditorConfigHealer.diagnose_and_heal`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9279-9322](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9279-L9322)

**Signature:**

```python
def diagnose_and_heal(cls, workspace_dir: str = '.', dry_run: bool = False) -> Tuple[List[DiagnosticIssue], List[HealAction]]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `OpenApiSpecLinter`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:9325-9425](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9325-L9425)

**Declaration:**

```python
class OpenApiSpecLinter:
```

**Source docstring:**

```text
Validates OpenAPI 3.0 / 3.1 REST API specification definitions.
```

### `OpenApiSpecLinter.lint_openapi_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9329-9425](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9329-L9425)

**Signature:**

```python
def lint_openapi_dict(cls, spec: Dict[str, Any], file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PureJsonSchemaValidator`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:9428-9528](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9428-L9528)

**Declaration:**

```python
class PureJsonSchemaValidator:
```

**Source docstring:**

```text

    Zero-dependency, offline JSON Schema Draft-07 / 2020-12 validator.
    Validates types, required fields, numeric bounds, enums, and regular expressions.

```

### `PureJsonSchemaValidator.validate_instance`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9445-9528](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9445-L9528)

**Signature:**

```python
def validate_instance(cls, instance: Any, schema: Dict[str, Any], path: str = '$') -> List[str]:
```

**Source docstring:**

```text
Validates a JSON-like object against schema specifications without external libs.
```

### `MicroPatch`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:9539-9558](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9539-L9558)

**Declaration:**

```python
class MicroPatch:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `MicroPatch.to_markdown`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9550-9558](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9550-L9558)

**Signature:**

```python
def to_markdown(self) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SmartPatchRecommender`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:9561-9724](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9561-L9724)

**Declaration:**

```python
class SmartPatchRecommender:
```

**Source docstring:**

```text

    Constructs surgical, atomic patch diffs from DiagnosticIssue instances.

```

### `SmartPatchRecommender.calculate_blast_radius`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9567-9597](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9567-L9597)

**Signature:**

```python
def calculate_blast_radius(cls, file_path: str, line_number: Optional[int], issue: DiagnosticIssue) -> int:
```

**Source docstring:**

```text

        Computes blast radius score (0-100) based on issue category and scope:
          - Line-level syntax / smell fix: Low blast radius (5 - 15)
          - Function signature / mutable default: Moderate blast radius (20 - 40)
          - Type annotations: Low blast radius (5 - 10)
          - Security secret removal: Moderate blast radius (25 - 45)
          - Global environment / config: High blast radius (50 - 80)

```

### `SmartPatchRecommender.generate_patch_from_hunk`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9600-9639](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9600-L9639)

**Signature:**

```python
def generate_patch_from_hunk(cls, file_path: str, original_line: str, repaired_line: str, line_number: int, summary: str, issue: DiagnosticIssue) -> MicroPatch:
```

**Source docstring:**

```text
Constructs a MicroPatch object with standard unified diff header.
```

### `SmartPatchRecommender.generate_pr_review_comment`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9642-9663](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9642-L9663)

**Signature:**

```python
def generate_pr_review_comment(cls, patches: List[MicroPatch]) -> str:
```

**Source docstring:**

```text
Formats a list of micro-patches into a professional GitHub PR review comment.
```

### `SmartPatchRecommender.apply_patch_in_memory`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9666-9710](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9666-L9710)

**Signature:**

```python
def apply_patch_in_memory(cls, original_content: str, patch: MicroPatch) -> Tuple[bool, str, str]:
```

**Source docstring:**

```text

        Applies unified diff in-memory to verify patch safety and test idempotency.
        Returns: (success: bool, patched_content: str, error_message: str)

```

### `SmartPatchRecommender.verify_patch_idempotency`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9713-9724](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9713-L9724)

**Signature:**

```python
def verify_patch_idempotency(cls, original_content: str, patch: MicroPatch) -> bool:
```

**Source docstring:**

```text

        Verifies that applying the patch once transforms the content,
        and applying it a second time is a clean no-op.

```

### `PortConflictInfo`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:9735-9740](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9735-L9740)

**Declaration:**

```python
class PortConflictInfo:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DiskPartitionHealth`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:9744-9749](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9744-L9749)

**Declaration:**

```python
class DiskPartitionHealth:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HardwareAndDiskSurgeon`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:9752-10018](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9752-L10018)

**Declaration:**

```python
class HardwareAndDiskSurgeon:
```

**Source docstring:**

```text
Diagnostic and surgical engine for hardware, storage partitions, and developer ports.
```

### `HardwareAndDiskSurgeon.check_dev_port_status`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9758-9778](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9758-L9778)

**Signature:**

```python
def check_dev_port_status(cls, ports: Optional[List[int]] = None) -> List[PortConflictInfo]:
```

**Source docstring:**

```text
Scan common development ports for active listeners and identifying processes.
```

### `HardwareAndDiskSurgeon._identify_process_on_port`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9781-9839](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9781-L9839)

**Signature:**

```python
def _identify_process_on_port(cls, port: int) -> Tuple[Optional[int], Optional[str], Optional[str]]:
```

**Source docstring:**

```text
Identify the PID and process name bound to a specific local TCP port.
```

### `HardwareAndDiskSurgeon.diagnose_port_conflicts`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9842-9865](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9842-L9865)

**Signature:**

```python
def diagnose_port_conflicts(cls) -> Tuple[List[DiagnosticIssue], List[HealAction]]:
```

**Source docstring:**

```text
Detect development port collisions blocking application startup.
```

### `HardwareAndDiskSurgeon.kill_process_on_port`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9868-9909](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9868-L9909)

**Signature:**

```python
def kill_process_on_port(cls, port: int, dry_run: bool = False) -> HealAction:
```

**Source docstring:**

```text
Safely terminate a rogue process occupying a required development port.
```

### `HardwareAndDiskSurgeon.check_disk_partitions_health`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9912-9953](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9912-L9953)

**Signature:**

```python
def check_disk_partitions_health(cls) -> List[DiskPartitionHealth]:
```

**Source docstring:**

```text
Inspect all available storage volumes for low disk space conditions.
```

### `HardwareAndDiskSurgeon.terminate_process`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9958-9968](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9958-L9968)

**Signature:**

```python
def terminate_process(cls, pid: int) -> bool:
```

**Source docstring:**

```text
Terminate process by PID across platforms.
```

### `HardwareAndDiskSurgeon.diagnose_disk_and_memory`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:9971-10018](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L9971-L10018)

**Signature:**

```python
def diagnose_disk_and_memory(cls) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit storage and RAM boundaries across host machine.
```

### `DistInfoMetadata`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:10029-10033](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10029-L10033)

**Declaration:**

```python
class DistInfoMetadata:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AbiBinaryIssue`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:10037-10041](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10037-L10041)

**Declaration:**

```python
class AbiBinaryIssue:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PackagingAbiSurgeon`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:10044-10311](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10044-L10311)

**Declaration:**

```python
class PackagingAbiSurgeon:
```

**Source docstring:**

```text
Specialist engine for Python packaging standards, build systems, and binary ABI alignment.
```

### `PackagingAbiSurgeon.diagnose_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10067-10109](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10067-L10109)

**Signature:**

```python
def diagnose_workspace(cls, workspace_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Diagnose packaging and ABI issues across the workspace root and virtual environments.
```

### `PackagingAbiSurgeon._audit_pyproject`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10112-10158](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10112-L10158)

**Signature:**

```python
def _audit_pyproject(cls, pyproject_path: Path) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit pyproject.toml for missing build-system, invalid backends, or broken syntax.
```

### `PackagingAbiSurgeon._audit_pyvenv_cfg`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10161-10190](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10161-L10190)

**Signature:**

```python
def _audit_pyvenv_cfg(cls, cfg_path: Path) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit pyvenv.cfg for broken home directory pointers.
```

### `PackagingAbiSurgeon._locate_site_packages`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10193-10210](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10193-L10210)

**Signature:**

```python
def _locate_site_packages(cls, venv_dir: Path) -> List[Path]:
```

**Source docstring:**

```text
Locate site-packages directories inside a virtual environment across platforms.
```

### `PackagingAbiSurgeon._audit_site_packages`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10213-10241](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10213-L10241)

**Signature:**

```python
def _audit_site_packages(cls, sp_dir: Path) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Check for duplicate .dist-info versions and leftover installation locks.
```

### `PackagingAbiSurgeon.heal_issue`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10244-10311](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10244-L10311)

**Signature:**

```python
def heal_issue(cls, issue: DiagnosticIssue, dry_run: bool = False) -> HealAction:
```

**Source docstring:**

```text
Autonomously heal packaging and virtual environment ABI issues.
```

### `GitLockInfo`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:10323-10326](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10323-L10326)

**Declaration:**

```python
class GitLockInfo:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GitRebaseState`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:10330-10334](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10330-L10334)

**Declaration:**

```python
class GitRebaseState:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `GitAdvancedSurgeon`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:10337-10560](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10337-L10560)

**Declaration:**

```python
class GitAdvancedSurgeon:
```

**Source docstring:**

```text
Diagnostic and surgical engine for Git repositories and VCS integrity.
```

### `GitAdvancedSurgeon.diagnose_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10343-10425](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10343-L10425)

**Signature:**

```python
def diagnose_workspace(cls, workspace_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Diagnose all Git VCS issues in the workspace.
```

### `GitAdvancedSurgeon._find_git_locks`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10428-10446](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10428-L10446)

**Signature:**

```python
def _find_git_locks(cls, git_dir: Path) -> List[GitLockInfo]:
```

**Source docstring:**

```text
Find any lock files in .git directory and compute their age.
```

### `GitAdvancedSurgeon._check_rebase_state`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10449-10458](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10449-L10458)

**Signature:**

```python
def _check_rebase_state(cls, git_dir: Path) -> GitRebaseState:
```

**Source docstring:**

```text
Check if Git is currently in rebase, merge, or cherry-pick states.
```

### `GitAdvancedSurgeon._is_detached_head`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10461-10470](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10461-L10470)

**Signature:**

```python
def _is_detached_head(cls, repo_root: Path) -> bool:
```

**Source docstring:**

```text
Determine if HEAD is currently detached.
```

### `GitAdvancedSurgeon._audit_submodules`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10473-10495](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10473-L10495)

**Signature:**

```python
def _audit_submodules(cls, repo_root: Path) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit submodules listed in .gitmodules.
```

### `GitAdvancedSurgeon.heal_issue`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10498-10560](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10498-L10560)

**Signature:**

```python
def heal_issue(cls, issue: DiagnosticIssue, dry_run: bool = False) -> HealAction:
```

**Source docstring:**

```text
Autonomously heal Git repository issues.
```

### `PolyglotBuildHealer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:10571-10899](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10571-L10899)

**Declaration:**

```python
class PolyglotBuildHealer:
```

**Source docstring:**

```text
Surgeon for polyglot build scripts, container files, and infrastructure recipes.
```

### `PolyglotBuildHealer.diagnose_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10575-10605](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10575-L10605)

**Signature:**

```python
def diagnose_workspace(cls, workspace_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit build and container files across the workspace.
```

### `PolyglotBuildHealer._is_ignored`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10608-10612](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10608-L10612)

**Signature:**

```python
def _is_ignored(cls, p: Path) -> bool:
```

**Source docstring:**

```text
Check if path is inside ignored VCS, venv, or build folders.
```

### `PolyglotBuildHealer._audit_dockerfile`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10615-10675](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10615-L10675)

**Signature:**

```python
def _audit_dockerfile(cls, dockerfile: Path, root: Path) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit Dockerfile for best practices and check for .dockerignore.
```

### `PolyglotBuildHealer._audit_makefile`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10678-10730](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10678-L10730)

**Signature:**

```python
def _audit_makefile(cls, makefile: Path) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit Makefile for space vs tab indentation and missing .PHONY declarations.
```

### `PolyglotBuildHealer._audit_webserver_conf`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10733-10761](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10733-L10761)

**Signature:**

```python
def _audit_webserver_conf(cls, conf_file: Path) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit Nginx / reverse proxy config files for missing semicolons.
```

### `PolyglotBuildHealer._audit_cargo_toml`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10764-10782](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10764-L10782)

**Signature:**

```python
def _audit_cargo_toml(cls, cargo_file: Path) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit Rust Cargo.toml for basic sections.
```

### `PolyglotBuildHealer._audit_go_mod`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10785-10803](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10785-L10803)

**Signature:**

```python
def _audit_go_mod(cls, go_mod_file: Path) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit Go go.mod for module declaration.
```

### `PolyglotBuildHealer.heal_issue`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10806-10899](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10806-L10899)

**Signature:**

```python
def heal_issue(cls, issue: DiagnosticIssue, dry_run: bool = False) -> HealAction:
```

**Source docstring:**

```text
Autonomously heal polyglot build and container issues.
```

### `SecurityCweRemediator`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:10910-11039](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10910-L11039)

**Declaration:**

```python
class SecurityCweRemediator:
```

**Source docstring:**

```text
AST surgical patcher for CWE vulnerabilities and OWASP Top 10 weaknesses.
```

### `SecurityCweRemediator.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10914-10980](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10914-L10980)

**Signature:**

```python
def diagnose_file(cls, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit Python file for automatable CWE vulnerabilities.
```

### `SecurityCweRemediator._is_subprocess_call`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10983-10989](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10983-L10989)

**Signature:**

```python
def _is_subprocess_call(cls, node: ast.Call) -> bool:
```

**Source docstring:**

```text
Check if call is subprocess.run, Popen, call, or check_output.
```

### `SecurityCweRemediator._is_sql_execute`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:10992-10997](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L10992-L10997)

**Signature:**

```python
def _is_sql_execute(cls, node: ast.Call) -> bool:
```

**Source docstring:**

```text
Check if call is cursor.execute or conn.execute.
```

### `SecurityCweRemediator.heal_issue`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11000-11039](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11000-L11039)

**Signature:**

```python
def heal_issue(cls, issue: DiagnosticIssue, dry_run: bool = False) -> HealAction:
```

**Source docstring:**

```text
Autonomously remediate CWE vulnerabilities.
```

### `DeadCodeEliminator`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:11049-11164](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11049-L11164)

**Declaration:**

```python
class DeadCodeEliminator:
```

**Source docstring:**

```text
AST surgical engine for discovering and pruning unreachable or unused code.
```

### `DeadCodeEliminator.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11053-11068](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11053-L11068)

**Signature:**

```python
def diagnose_file(cls, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit Python file for dead code, unreferenced private helpers, and unreachable lines.
```

### `DeadCodeEliminator._find_unreachable_statements`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11071-11101](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11071-L11101)

**Signature:**

```python
def _find_unreachable_statements(cls, file_path: str, tree: ast.AST) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Find statements following return, raise, break, or continue in the same body block.
```

### `DeadCodeEliminator._find_unused_private_functions`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11104-11138](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11104-L11138)

**Signature:**

```python
def _find_unused_private_functions(cls, file_path: str, tree: ast.Module) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Discover module-level private functions (_func) that are never referenced in the module.
```

### `DeadCodeEliminator.heal_issue`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11141-11164](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11141-L11164)

**Signature:**

```python
def heal_issue(cls, issue: DiagnosticIssue, dry_run: bool = False) -> HealAction:
```

**Source docstring:**

```text
Autonomously comment-out or prune dead unreachable blocks.
```

### `AsyncIoModernizer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:11174-11265](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11174-L11265)

**Declaration:**

```python
class AsyncIoModernizer:
```

**Source docstring:**

```text
Specialist healer for async/await event loop hygiene and blocking I/O prevention.
```

### `AsyncIoModernizer.diagnose_file`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11178-11226](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11178-L11226)

**Signature:**

```python
def diagnose_file(cls, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Audit Python file for blocking calls inside async coroutines.
```

### `AsyncIoModernizer.heal_issue`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11229-11265](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11229-L11265)

**Signature:**

```python
def heal_issue(cls, issue: DiagnosticIssue, dry_run: bool = False) -> HealAction:
```

**Source docstring:**

```text
Autonomously heal async event loop blocking issues.
```

### `PCFixerMcpServer`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:11276-11714](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11276-L11714)

**Declaration:**

```python
class PCFixerMcpServer:
```

**Source docstring:**

```text
Production-grade MCP stdio server for PC-Fixer & Codebase Doctor.
```

### `PCFixerMcpServer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11465-11466](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11465-L11466)

**Signature:**

```python
def __init__(self):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `PCFixerMcpServer.run`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11468-11503](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11468-L11503)

**Signature:**

```python
def run(self):
```

**Source docstring:**

```text
Run the MCP server over stdio reading JSON-RPC 2.0 lines.
```

### `PCFixerMcpServer.handle_request`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11505-11548](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11505-L11548)

**Signature:**

```python
def handle_request(self, req: Dict[str, Any]) -> Optional[Dict[str, Any]]:
```

**Source docstring:**

```text
Dispatch JSON-RPC request to appropriate handler.
```

### `PCFixerMcpServer.execute_tool`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11550-11699](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11550-L11699)

**Signature:**

```python
def execute_tool(self, req_id: Any, name: str, args: Dict[str, Any]) -> Dict[str, Any]:
```

**Source docstring:**

```text
Execute MCP tool by name.
```

### `PCFixerMcpServer._tool_success`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11701-11714](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11701-L11714)

**Signature:**

```python
def _tool_success(self, req_id: Any, result_data: Dict[str, Any]) -> Dict[str, Any]:
```

**Source docstring:**

```text
Wrap result in standard MCP tool response.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_pc_fixer.py:11717-11720](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11717-L11720)

**Signature:**

```python
def main():
```

**Source docstring:**

```text
Main CLI entrypoint for PC-Fixer MCP Server.
```

### `PCFixerDoctor`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:11733-12302](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11733-L12302)

**Declaration:**

```python
class PCFixerDoctor:
```

**Source docstring:**

```text
Enterprise-grade self-healing PC, runtime environment, and codebase doctor.
```

### `PCFixerDoctor.check_tools_on_path`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11765-11771](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11765-L11771)

**Signature:**

```python
def check_tools_on_path(cls) -> Dict[str, bool]:
```

**Source docstring:**

```text
Check availability of essential development CLI tools on system PATH.
```

### `PCFixerDoctor.inspect_virtualenv`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11774-11812](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11774-L11812)

**Signature:**

```python
def inspect_virtualenv(cls, target_dir: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Check integrity of local virtual environments (.venv, venv, env).
```

### `PCFixerDoctor.scan_syntax_and_imports`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11815-11945](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11815-L11945)

**Signature:**

```python
def scan_syntax_and_imports(cls, file_path: str) -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scan a single Python file for syntax flaws, BOM artifacts, and missing imports.
```

### `PCFixerDoctor.scan_cache_and_bloat`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11948-11992](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11948-L11992)

**Signature:**

```python
def scan_cache_and_bloat(cls, target_dir: str = '.') -> List[DiagnosticIssue]:
```

**Source docstring:**

```text
Scan for orphaned .pyc files, stale git locks, and bloated caches.
```

### `PCFixerDoctor.diagnose`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:11995-12063](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L11995-L12063)

**Signature:**

```python
def diagnose(cls, target_dir: str = '.') -> DiagnosticReport:
```

**Source docstring:**

```text
Run comprehensive diagnostic inspection across environment, workspace, and files.
```

### `PCFixerDoctor.auto_heal`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:12066-12251](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L12066-L12251)

**Signature:**

```python
def auto_heal(cls, target_dir: str = '.', dry_run: bool = False, fix_syntax: bool = True, add_imports: bool = True, clean_caches: bool = True, repair_venv: bool = True) -> HealReport:
```

**Source docstring:**

```text
Execute autonomous self-healing for detected codebase and environment issues.
```

### `PCFixerDoctor.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:12254-12302](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L12254-L12302)

**Signature:**

```python
def render_cli(cls, report: DiagnosticReport, heal_report: Optional[HealReport] = None):
```

**Source docstring:**

```text
Render beautiful, ANSI-colored doctor report to terminal.
```

### `FixerOrchestrator`

**Kind:** Class<br>
**Source:** [tzero/tzero_pc_fixer.py:12321-12630](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L12321-L12630)

**Declaration:**

```python
class FixerOrchestrator:
```

**Source docstring:**

```text
Master orchestrator for all diagnosis and autonomous self-healing operations.
```

### `FixerOrchestrator.create_transaction_backup`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:12327-12350](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L12327-L12350)

**Signature:**

```python
def create_transaction_backup(cls, workspace_dir: str, files_to_backup: Set[str]) -> RollbackManifest:
```

**Source docstring:**

```text
Create timestamped transactional backup directory for atomic rollback.
```

### `FixerOrchestrator.rollback_transaction`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:12353-12369](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L12353-L12369)

**Signature:**

```python
def rollback_transaction(cls, workspace_dir: str, transaction_id: str) -> bool:
```

**Source docstring:**

```text
Restore all original files from a previous transactional backup.
```

### `FixerOrchestrator.calculate_health_score`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:12372-12383](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L12372-L12383)

**Signature:**

```python
def calculate_health_score(cls, issues: List[DiagnosticIssue]) -> float:
```

**Source docstring:**

```text
Compute 0.0-100.0 overall health score based on issue counts and severity weights.
```

### `FixerOrchestrator.diagnose_workspace`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:12386-12470](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L12386-L12470)

**Signature:**

```python
def diagnose_workspace(cls, workspace_dir: str = '.') -> DiagnosticReport:
```

**Source docstring:**

```text
Run complete, multi-category diagnostic sweep across the entire workspace.
```

### `FixerOrchestrator.auto_heal`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:12473-12564](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L12473-L12564)

**Signature:**

```python
def auto_heal(cls, workspace_dir: str = '.', dry_run: bool = False, max_iterations: int = 3) -> HealReport:
```

**Source docstring:**

```text
Execute autonomous self-healing convergence loop across all categories.
```

### `FixerOrchestrator.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_pc_fixer.py:12567-12630](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L12567-L12630)

**Signature:**

```python
def render_cli(cls, diag: DiagnosticReport, heal: Optional[HealReport] = None):
```

**Source docstring:**

```text
Render high-contrast, beautiful ANSI terminal cockpit report.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_pc_fixer.py:12632-12713](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_pc_fixer.py#L12632-L12713)

**Signature:**

```python
def main():
```

**Source docstring:**

```text
Command-line interface entrypoint for T-Zero PC-Fixer.
```

## `tzero/tzero_promo.py`

**Source:** [tzero/tzero_promo.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L1)<br>
**Source size:** 664 lines | 0 classes | 11 functions

**Module docstring:**

```text
Siber Akademi — T-Zero Zero-Cost Organic Promotion & Launch Generator.

Generates high-signal, authentic, unslop developer launch materials for:
- Hacker News (Show HN)
- Reddit r/LocalLLaMA (strictly following unslop guidelines with affiliation disclosure)
- Twitter / X (Technical launch thread)
- Product Hunt (Listing metadata & Maker comment)
- Discord (MCP Server showcase listing)

Zero paid ads, zero cloud tokens, 100% reproducible developer artifacts.

```

### `get_current_version`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:43-50](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L43-L50)

**Signature:**

```python
def get_current_version() -> str:
```

**Source docstring:**

```text
Reads project version from pyproject.toml.
```

### `build_show_hn`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:53-95](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L53-L95)

**Signature:**

```python
def build_show_hn(version: str) -> Dict[str, str]:
```

**Source docstring:**

```text
Generates authentic, high-signal Show HN submission copy.
```

### `build_reddit_localllama`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:98-148](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L98-L148)

**Signature:**

```python
def build_reddit_localllama(version: str) -> Dict[str, str]:
```

**Source docstring:**

```text
Generates unslop Reddit r/LocalLLaMA post with clear affiliation disclosure.
```

### `build_reddit_cursor`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:151-200](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L151-L200)

**Signature:**

```python
def build_reddit_cursor(version: str) -> Dict[str, str]:
```

**Source docstring:**

```text
Generates unslop Reddit r/Cursor post with clear affiliation disclosure.
```

### `build_twitter_thread`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:203-261](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L203-L261)

**Signature:**

```python
def build_twitter_thread(version: str) -> List[str]:
```

**Source docstring:**

```text
Generates 7-tweet technical X/Twitter launch thread (each <= 280 chars).
```

### `build_product_hunt`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:264-306](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L264-L306)

**Signature:**

```python
def build_product_hunt(version: str) -> Dict[str, str]:
```

**Source docstring:**

```text
Generates Product Hunt launch listing and maker comment.
```

### `build_discord_showcase`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:309-363](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L309-L363)

**Signature:**

```python
def build_discord_showcase(version: str) -> Dict[str, str]:
```

**Source docstring:**

```text
Generates copy-paste ready Discord MCP server showcase entry.
```

### `build_readme_index`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:366-415](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L366-L415)

**Signature:**

```python
def build_readme_index(version: str) -> str:
```

**Source docstring:**

```text
Generates the master README index for docs/launch/.
```

### `generate_all_launch_files`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:418-482](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L418-L482)

**Signature:**

```python
def generate_all_launch_files(output_dir: pathlib.Path) -> Dict[str, pathlib.Path]:
```

**Source docstring:**

```text
Generates all launch files in the target directory.
```

### `launch_interactive_browser_hub`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:485-536](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L485-L536)

**Signature:**

```python
def launch_interactive_browser_hub(channel: Optional[str] = None, open_all: bool = False, open_browser: bool = True) -> Dict[str, Any]:
```

**Source docstring:**

```text
1-Click launch hub that opens pre-filled submission URLs or prints them.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_promo.py:539-660](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_promo.py#L539-L660)

**Signature:**

```python
def main(argv: Optional[List[str]] = None) -> int:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_proxy.py`

**Source:** [tzero/tzero_proxy.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L1)<br>
**Source size:** 220 lines | 3 classes | 9 functions

**Module docstring:**

```text
T-Zero Live Context Proxy (Zero-Config Transparent Token Reducer).

Acts as a local reverse proxy for OpenAI / Anthropic / Gemini compatible APIs.
Intercepts outbound code blocks or context payloads, compresses them via AST,
and transparently forwards to the upstream provider, slashing prompt tokens on the fly.

```

### `LiveContextPruner`

**Kind:** Class<br>
**Source:** [tzero/tzero_proxy.py:24-84](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L24-L84)

**Declaration:**

```python
class LiveContextPruner:
```

**Source docstring:**

```text
Detects and prunes source code in message payloads.
```

### `LiveContextPruner.prune_payload`

**Kind:** Method<br>
**Source:** [tzero/tzero_proxy.py:28-84](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L28-L84)

**Signature:**

```python
def prune_payload(payload: Dict[str, Any], threshold_lines: int = 15) -> Tuple[Dict[str, Any], int]:
```

**Source docstring:**

```text
Prunes large code blocks in payload messages. Returns (pruned_payload, tokens_saved_estimate).
```

### `LiveContextPruner.prune_payload._replace_block`

**Kind:** Function<br>
**Source:** [tzero/tzero_proxy.py:52-75](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L52-L75)

**Signature:**

```python
def _replace_block(match: re.Match) -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContextProxyHandler`

**Kind:** Class<br>
**Source:** [tzero/tzero_proxy.py:87-203](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L87-L203)

**Declaration:**

```python
class ContextProxyHandler(http.server.BaseHTTPRequestHandler):
```

**Source docstring:**

```text
HTTP handler that intercepts /v1/chat/completions with strict request bounds.
```

### `ContextProxyHandler.setup`

**Kind:** Method<br>
**Source:** [tzero/tzero_proxy.py:94-99](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L94-L99)

**Signature:**

```python
def setup(self) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContextProxyHandler.log_message`

**Kind:** Method<br>
**Source:** [tzero/tzero_proxy.py:101-102](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L101-L102)

**Signature:**

```python
def log_message(self, format: str, *args: Any) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContextProxyHandler._drain_rejected_body`

**Kind:** Method<br>
**Source:** [tzero/tzero_proxy.py:104-119](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L104-L119)

**Signature:**

```python
def _drain_rejected_body(self, content_length: int) -> None:
```

**Source docstring:**

```text
Briefly drain bounded unread bytes so TCP close sends FIN instead of RST.
```

### `ContextProxyHandler._send_json_error`

**Kind:** Method<br>
**Source:** [tzero/tzero_proxy.py:121-132](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L121-L132)

**Signature:**

```python
def _send_json_error(self, code: int, msg: str, drain_bytes: int = 0) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ContextProxyHandler.do_POST`

**Kind:** Method<br>
**Source:** [tzero/tzero_proxy.py:134-203](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L134-L203)

**Signature:**

```python
def do_POST(self) -> None:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_BoundedThreadingHTTPServer`

**Kind:** Class<br>
**Source:** [tzero/tzero_proxy.py:206-212](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L206-L212)

**Declaration:**

```python
class _BoundedThreadingHTTPServer(socketserver.ThreadingMixIn, http.server.HTTPServer):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_BoundedThreadingHTTPServer.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_proxy.py:210-212](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L210-L212)

**Signature:**

```python
def __init__(self, server_address: Tuple[str, int], handler_cls: Any, max_concurrent: int = 16):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `start_context_proxy`

**Kind:** Function<br>
**Source:** [tzero/tzero_proxy.py:215-220](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_proxy.py#L215-L220)

**Signature:**

```python
def start_context_proxy(host: str = '127.0.0.1', port: int = 7350, max_concurrent: int = 16) -> socketserver.TCPServer:
```

**Source docstring:**

```text
Start local transparent context optimizer proxy with timeout and concurrency limits.
```

## `tzero/tzero_replay.py`

**Source:** [tzero/tzero_replay.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_replay.py#L1)<br>
**Source size:** 141 lines | 3 classes | 2 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Historical Token ROI & Savings Replay.
Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only

Replays git commit history to compute cumulative historical token reduction
and dollar savings across Claude 3.5 Sonnet, GPT-4o, and Gemini models.

```

### `CommitReplayPoint`

**Kind:** Class<br>
**Source:** [tzero/tzero_replay.py:19-28](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_replay.py#L19-L28)

**Declaration:**

```python
class CommitReplayPoint:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `ReplaySummary`

**Kind:** Class<br>
**Source:** [tzero/tzero_replay.py:32-42](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_replay.py#L32-L42)

**Declaration:**

```python
class ReplaySummary:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `HistoricalTokenReplay`

**Kind:** Class<br>
**Source:** [tzero/tzero_replay.py:45-140](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_replay.py#L45-L140)

**Declaration:**

```python
class HistoricalTokenReplay:
```

**Source docstring:**

```text
Computes historical token reduction and team financial savings from Git history.
```

### `HistoricalTokenReplay.replay_history`

**Kind:** Method<br>
**Source:** [tzero/tzero_replay.py:53-121](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_replay.py#L53-L121)

**Signature:**

```python
def replay_history(cls, repo_dir: str = '.', max_commits: int = 15) -> ReplaySummary:
```

**Source docstring:**

```text
Analyzes recent git commits and computes cumulative token economics.
```

### `HistoricalTokenReplay.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_replay.py:124-140](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_replay.py#L124-L140)

**Signature:**

```python
def render_cli(cls, rep: ReplaySummary):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_subagent_engine.py`

**Source:** [tzero/tzero_subagent_engine.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L1)<br>
**Source size:** 459 lines | 5 classes | 7 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Autonomous Dynamic Subagent Decomposer & Swarm Orchestrator.
Developer: [redacted] (Siber Akademi)
License: MIT

Dynamically analyzes composite missions and incoming goals.
When multiple simultaneous or dependent tasks are needed:
  1. Decomposes the mission into fine-grained atomic subtasks.
  2. Dynamically maps subtasks to specialized built-in fleet agents or
     synthesizes new ad-hoc subagents on-the-fly via AgentForge.
  3. Dispatches independent subagents concurrently across multi-core CPU threads.
  4. Enforces conflict-free file locks and PBFT Byzantine consensus.
  5. Produces a unified Executive Master Dossier with interactive Mermaid topology.

```

### `SubtaskSpec`

**Kind:** Class<br>
**Source:** [tzero/tzero_subagent_engine.py:40-50](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L40-L50)

**Declaration:**

```python
class SubtaskSpec:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DynamicSubagentReport`

**Kind:** Class<br>
**Source:** [tzero/tzero_subagent_engine.py:54-64](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L54-L64)

**Declaration:**

```python
class DynamicSubagentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SwarmExecutiveDossier`

**Kind:** Class<br>
**Source:** [tzero/tzero_subagent_engine.py:68-92](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L68-L92)

**Declaration:**

```python
class SwarmExecutiveDossier:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `SwarmExecutiveDossier.to_dict`

**Kind:** Method<br>
**Source:** [tzero/tzero_subagent_engine.py:80-92](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L80-L92)

**Signature:**

```python
def to_dict(self) -> Dict[str, Any]:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `DynamicSubagentDecomposer`

**Kind:** Class<br>
**Source:** [tzero/tzero_subagent_engine.py:95-254](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L95-L254)

**Declaration:**

```python
class DynamicSubagentDecomposer:
```

**Source docstring:**

```text
Analyzes composite mission prompts and extracts atomic subtasks.
```

### `DynamicSubagentDecomposer.decompose`

**Kind:** Method<br>
**Source:** [tzero/tzero_subagent_engine.py:167-254](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L167-L254)

**Signature:**

```python
def decompose(self, mission_goal: str, workspace_root: str = '.') -> List[SubtaskSpec]:
```

**Source docstring:**

```text

        Decomposes mission_goal into specific subtasks.
        If a requirement matches an existing specialist, assigns it.
        If custom requirements are detected, creates ad-hoc dynamic subagents.

```

### `AutonomousSwarmCoordinator`

**Kind:** Class<br>
**Source:** [tzero/tzero_subagent_engine.py:257-453](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L257-L453)

**Declaration:**

```python
class AutonomousSwarmCoordinator:
```

**Source docstring:**

```text

    Coordinates dynamic multi-agent task execution.
    Spawns custom subagents on-demand, dispatches concurrent workers,
    and produces an audited Executive Master Dossier.

```

### `AutonomousSwarmCoordinator.__init__`

**Kind:** Method<br>
**Source:** [tzero/tzero_subagent_engine.py:264-270](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L264-L270)

**Signature:**

```python
def __init__(self, workspace_root: str = '.'):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutonomousSwarmCoordinator._execute_subtask`

**Kind:** Method<br>
**Source:** [tzero/tzero_subagent_engine.py:272-331](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L272-L331)

**Signature:**

```python
def _execute_subtask(self, task: SubtaskSpec, mission_goal: str, workspace_context: str) -> DynamicSubagentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `AutonomousSwarmCoordinator.execute_mission`

**Kind:** Method<br>
**Source:** [tzero/tzero_subagent_engine.py:333-453](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L333-L453)

**Signature:**

```python
def execute_mission(self, mission_goal: str, workspace_context: str = '') -> SwarmExecutiveDossier:
```

**Source docstring:**

```text

        Full autonomous lifecycle:
        1. Decomposes composite goal into subtasks.
        2. Spawns custom subagents when required.
        3. Executes group 1 concurrently across CPU workers.
        4. Executes group 2 (consensus / aggregation).
        5. Returns structured SwarmExecutiveDossier.

```

### `AutonomousSwarmCoordinator.execute_mission._run_worker`

**Kind:** Function<br>
**Source:** [tzero/tzero_subagent_engine.py:364-365](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L364-L365)

**Signature:**

```python
def _run_worker(t: SubtaskSpec) -> DynamicSubagentReport:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `get_autonomous_swarm_coordinator`

**Kind:** Function<br>
**Source:** [tzero/tzero_subagent_engine.py:456-458](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_subagent_engine.py#L456-L458)

**Signature:**

```python
def get_autonomous_swarm_coordinator(workspace_root: str = '.') -> AutonomousSwarmCoordinator:
```

**Source docstring:**

```text
Factory helper to obtain an AutonomousSwarmCoordinator instance.
```

## `tzero/tzero_superdesign.py`

**Source:** [tzero/tzero_superdesign.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_superdesign.py#L1)<br>
**Source size:** 774 lines | 0 classes | 7 functions

**Module docstring:**

```text
Siber Akademi T-Zero — Superdesign MCP Orchestrator Module.

Brings the open-source Superdesign AI design orchestrator capabilities natively to
MCP clients (Claude Code, Cursor, Antigravity IDE, Windsurf).

Operates as a design orchestrator providing structured specifications, design system
extraction, iterative refinement, and interactive HTML galleries without requiring
external API keys or cloud dependencies.

Developer: [redacted] (Siber Akademi)
License: MIT

```

### `_slugify`

**Kind:** Function<br>
**Source:** [tzero/tzero_superdesign.py:107-112](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_superdesign.py#L107-L112)

**Signature:**

```python
def _slugify(text: str) -> str:
```

**Source docstring:**

```text
Converts a descriptive string to a filesystem-friendly slug.
```

### `_ensure_superdesign_dirs`

**Kind:** Function<br>
**Source:** [tzero/tzero_superdesign.py:115-122](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_superdesign.py#L115-L122)

**Signature:**

```python
def _ensure_superdesign_dirs(workspace_path: str = '.') -> Tuple[str, str]:
```

**Source docstring:**

```text
Ensures that superdesign/design_iterations and superdesign/design_system exist.
```

### `superdesign_generate`

**Kind:** Function<br>
**Source:** [tzero/tzero_superdesign.py:125-202](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_superdesign.py#L125-L202)

**Signature:**

```python
def superdesign_generate(prompt: str, design_type: str = 'ui', variations: int = 3, framework: str = 'html', workspace_path: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Generates structured specifications and guidelines for the LLM to create designs.
```

### `superdesign_iterate`

**Kind:** Function<br>
**Source:** [tzero/tzero_superdesign.py:205-265](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_superdesign.py#L205-L265)

**Signature:**

```python
def superdesign_iterate(design_file: str, feedback: str, variations: int = 1, workspace_path: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Generates structured iteration instructions to refine an existing design file.
```

### `superdesign_extract_system`

**Kind:** Function<br>
**Source:** [tzero/tzero_superdesign.py:268-295](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_superdesign.py#L268-L295)

**Signature:**

```python
def superdesign_extract_system(input_path_or_description: str, system_name: str = 'custom', workspace_path: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Extracts or initializes a structured JSON design system with modern tokens.
```

### `superdesign_list`

**Kind:** Function<br>
**Source:** [tzero/tzero_superdesign.py:298-344](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_superdesign.py#L298-L344)

**Signature:**

```python
def superdesign_list(workspace_path: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Enumerates all Superdesign creations and extracted design systems.
```

### `superdesign_gallery`

**Kind:** Function<br>
**Source:** [tzero/tzero_superdesign.py:347-774](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_superdesign.py#L347-L774)

**Signature:**

```python
def superdesign_gallery(workspace_path: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Builds a responsive, interactive HTML gallery previewing all designs in superdesign/.
```

## `tzero/tzero_sync.py`

**Source:** [tzero/tzero_sync.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_sync.py#L1)<br>
**Source size:** 241 lines | 2 classes | 7 functions

**Module docstring:**

```text

Siber Akademi — T-Zero Autonomous Multi-IDE Rules & Context Synchronizer.
Developer: [redacted] (Siber Akademi)
License: MIT

Synchronizes current codebase AST topologies, helper catalogs, architecture layers,
and Zero-Leak security rules into:
1. .cursorrules & .cursor/rules/*.mdc (Cursor IDE)
2. CLAUDE.md (Claude Code & Claude Desktop)
3. .windsurfrules (Windsurf Cascade)
4. .agents/rules/tzero-context.md (Antigravity IDE & Autonomous Agents)
5. .git/hooks/pre-commit (Git Zero-Leak Security Guard)

```

### `SyncResult`

**Kind:** Class<br>
**Source:** [tzero/tzero_sync.py:28-35](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_sync.py#L28-L35)

**Declaration:**

```python
class SyncResult:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `WorkspaceSyncManager`

**Kind:** Class<br>
**Source:** [tzero/tzero_sync.py:38-231](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_sync.py#L38-L231)

**Declaration:**

```python
class WorkspaceSyncManager:
```

**Source docstring:**

```text
Synchronizes active codebase AST signatures and constraints across all AI environments.
```

### `WorkspaceSyncManager.scan_symbols`

**Kind:** Method<br>
**Source:** [tzero/tzero_sync.py:47-82](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_sync.py#L47-L82)

**Signature:**

```python
def scan_symbols(cls, workspace_dir: str) -> Dict[str, Any]:
```

**Source docstring:**

```text
Extracts top classes, functions, and architecture layers across workspace.
```

### `WorkspaceSyncManager.generate_cursorrules`

**Kind:** Method<br>
**Source:** [tzero/tzero_sync.py:85-106](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_sync.py#L85-L106)

**Signature:**

```python
def generate_cursorrules(cls, workspace_name: str, symbols: Dict[str, Any]) -> str:
```

**Source docstring:**

```text
Generates tailored .cursorrules file.
```

### `WorkspaceSyncManager.generate_claudemd`

**Kind:** Method<br>
**Source:** [tzero/tzero_sync.py:109-139](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_sync.py#L109-L139)

**Signature:**

```python
def generate_claudemd(cls, workspace_name: str, symbols: Dict[str, Any]) -> str:
```

**Source docstring:**

```text
Generates tailored CLAUDE.md file for Claude Code.
```

### `WorkspaceSyncManager.generate_windsurfrules`

**Kind:** Method<br>
**Source:** [tzero/tzero_sync.py:142-149](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_sync.py#L142-L149)

**Signature:**

```python
def generate_windsurfrules(cls, workspace_name: str, symbols: Dict[str, Any]) -> str:
```

**Source docstring:**

```text
Generates tailored .windsurfrules file for Windsurf Cascade.
```

### `WorkspaceSyncManager.sync`

**Kind:** Method<br>
**Source:** [tzero/tzero_sync.py:152-215](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_sync.py#L152-L215)

**Signature:**

```python
def sync(cls, workspace_dir: str = '.') -> SyncResult:
```

**Source docstring:**

```text
Executes full autonomous synchronization across IDEs and Git hooks.
```

### `WorkspaceSyncManager.render_cli`

**Kind:** Method<br>
**Source:** [tzero/tzero_sync.py:218-231](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_sync.py#L218-L231)

**Signature:**

```python
def render_cli(cls, result: SyncResult) -> None:
```

**Source docstring:**

```text
Renders rich ANSI terminal output.
```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_sync.py:234-237](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_sync.py#L234-L237)

**Signature:**

```python
def main():
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

## `tzero/tzero_telemetry.py`

**Source:** [tzero/tzero_telemetry.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_telemetry.py#L1)<br>
**Source size:** 146 lines | 0 classes | 5 functions

**Module docstring:**

```text
Local SQLite Token Savings & ROI Telemetry Engine for T-Zero.

100% offline, zero-network telemetry store persisted under `.tzero/telemetry.db`
(or `TZERO_TELEMETRY_DB` env override) so developers can measure cumulative
raw vs. pruned tokens, reduction ratio, and USD savings across local runs.

```

### `_resolve_db_path`

**Kind:** Function<br>
**Source:** [tzero/tzero_telemetry.py:20-29](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_telemetry.py#L20-L29)

**Signature:**

```python
def _resolve_db_path(workspace_dir: str = '.') -> str:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `_connect`

**Kind:** Function<br>
**Source:** [tzero/tzero_telemetry.py:32-48](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_telemetry.py#L32-L48)

**Signature:**

```python
def _connect(db_path: str) -> sqlite3.Connection:
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `record_event`

**Kind:** Function<br>
**Source:** [tzero/tzero_telemetry.py:51-80](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_telemetry.py#L51-L80)

**Signature:**

```python
def record_event(command: str, raw_tokens: int, pruned_tokens: int, workspace_dir: str = '.', price_per_million: float = DEFAULT_PRICE_PER_M_TOKENS) -> Dict[str, Any]:
```

**Source docstring:**

```text
Records a local compression/telemetry event into SQLite.
```

### `get_summary`

**Kind:** Function<br>
**Source:** [tzero/tzero_telemetry.py:83-125](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_telemetry.py#L83-L125)

**Signature:**

```python
def get_summary(workspace_dir: str = '.', days: int = 30) -> Dict[str, Any]:
```

**Source docstring:**

```text
Returns aggregated local telemetry stats over the trailing `days` window.
```

### `render_report`

**Kind:** Function<br>
**Source:** [tzero/tzero_telemetry.py:128-146](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_telemetry.py#L128-L146)

**Signature:**

```python
def render_report(workspace_dir: str = '.', days: int = 30) -> str:
```

**Source docstring:**

```text
Formats a human-readable ASCII/Markdown telemetry summary.
```

## `tzero/tzero_traffic.py`

**Source:** [tzero/tzero_traffic.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_traffic.py#L1)<br>
**Source size:** 375 lines | 0 classes | 8 functions

**Module docstring:**

```text
Siber Akademi T-Zero — Traffic, Update & Crypto Support Engine (v12.2.1).

Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only
Repository: https://github.com/toprakahmetaydogmus/TZeroAlgorithm
Bio: [personal link omitted]

```

### `fetch_latest_pypi_version`

**Kind:** Function<br>
**Source:** [tzero/tzero_traffic.py:43-52](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_traffic.py#L43-L52)

**Signature:**

```python
def fetch_latest_pypi_version() -> Optional[str]:
```

**Source docstring:**

```text
Fetches the latest published release version from PyPI JSON API.
```

### `fetch_latest_github_version`

**Kind:** Function<br>
**Source:** [tzero/tzero_traffic.py:55-65](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_traffic.py#L55-L65)

**Signature:**

```python
def fetch_latest_github_version() -> Optional[str]:
```

**Source docstring:**

```text
Fetches the latest release tag from GitHub API.
```

### `check_version_and_updates`

**Kind:** Function<br>
**Source:** [tzero/tzero_traffic.py:68-114](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_traffic.py#L68-L114)

**Signature:**

```python
def check_version_and_updates(open_browser: bool = False) -> Dict[str, Any]:
```

**Source docstring:**

```text
Checks local version against PyPI and GitHub, returning comparison stats.
```

### `print_crypto_support_card`

**Kind:** Function<br>
**Source:** [tzero/tzero_traffic.py:117-152](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_traffic.py#L117-L152)

**Signature:**

```python
def print_crypto_support_card() -> Dict[str, str]:
```

**Source docstring:**

```text
Displays the official crypto donation and community support card.
```

### `run_live_roi_dashboard`

**Kind:** Function<br>
**Source:** [tzero/tzero_traffic.py:155-250](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_traffic.py#L155-L250)

**Signature:**

```python
def run_live_roi_dashboard(workspace_dir: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Computes exact real-time token reduction and financial dollars ($) saved for workspace.
```

### `run_system_disk_doctor`

**Kind:** Function<br>
**Source:** [tzero/tzero_traffic.py:253-315](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_traffic.py#L253-L315)

**Signature:**

```python
def run_system_disk_doctor(clean: bool = False, workspace_dir: str = '.') -> Dict[str, Any]:
```

**Source docstring:**

```text
Inspects temporary build artifacts, __pycache__, and cleans safely.
```

### `_resolve_community_stats`

**Kind:** Function<br>
**Source:** [tzero/tzero_traffic.py:318-334](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_traffic.py#L318-L334)

**Signature:**

```python
def _resolve_community_stats() -> Dict[str, Any]:
```

**Source docstring:**

```text
Retrieve live (with fast cache/offline fallback) star and download stats.
```

### `open_github_star_page`

**Kind:** Function<br>
**Source:** [tzero/tzero_traffic.py:337-374](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_traffic.py#L337-L374)

**Signature:**

```python
def open_github_star_page(open_browser: bool = True) -> Dict[str, Any]:
```

**Source docstring:**

```text
Displays live star milestone progress and opens GitHub repository in browser.
```

## `tzero/tzero_welcome.py`

**Source:** [tzero/tzero_welcome.py](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_welcome.py#L1)<br>
**Source size:** 230 lines | 0 classes | 9 functions

**Module docstring:**

```text
T-Zero Community Welcome & GitHub Star Prompt Module.

Developer: [redacted] (Siber Akademi)
License: AGPL-3.0-only
Repository: https://github.com/toprakahmetaydogmus/TZeroAlgorithm

```

### `init_terminal`

**Kind:** Function<br>
**Source:** [tzero/tzero_welcome.py:31-32](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_welcome.py#L31-L32)

**Signature:**

```python
def init_terminal(*args, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `sanitize_terminal_text`

**Kind:** Function<br>
**Source:** [tzero/tzero_welcome.py:34-35](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_welcome.py#L34-L35)

**Signature:**

```python
def sanitize_terminal_text(text, *args, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `supports_ansi`

**Kind:** Function<br>
**Source:** [tzero/tzero_welcome.py:37-38](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_welcome.py#L37-L38)

**Signature:**

```python
def supports_ansi(*args, **kwargs):
```

**Source docstring:** none; consult the linked implementation instead of inferring behavior.

### `find_git_root`

**Kind:** Function<br>
**Source:** [tzero/tzero_welcome.py:45-51](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_welcome.py#L45-L51)

**Signature:**

```python
def find_git_root(start_dir: Optional[Path] = None) -> Optional[Path]:
```

**Source docstring:**

```text
Recursively locates .git root directory starting from start_dir or cwd.
```

### `get_welcome_banner`

**Kind:** Function<br>
**Source:** [tzero/tzero_welcome.py:54-87](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_welcome.py#L54-L87)

**Signature:**

```python
def get_welcome_banner(version: str = VERSION) -> str:
```

**Source docstring:**

```text
Returns the ANSI styled welcome banner asking developers to star the project.
```

### `print_star_banner`

**Kind:** Function<br>
**Source:** [tzero/tzero_welcome.py:90-123](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_welcome.py#L90-L123)

**Signature:**

```python
def print_star_banner(force: bool = False) -> None:
```

**Source docstring:**

```text
Prints the welcome star banner if running interactively in terminal.
```

### `check_first_launch_repo_open`

**Kind:** Function<br>
**Source:** [tzero/tzero_welcome.py:126-150](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_welcome.py#L126-L150)

**Signature:**

```python
def check_first_launch_repo_open(force_open: bool = False, state_path: Optional[Path] = None) -> bool:
```

**Source docstring:**

```text
On first interactive launch, opens the GitHub repository in browser and prompts to star.
```

### `install_git_star_hooks`

**Kind:** Function<br>
**Source:** [tzero/tzero_welcome.py:153-207](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_welcome.py#L153-L207)

**Signature:**

```python
def install_git_star_hooks(repo_dir: Optional[Path] = None) -> bool:
```

**Source docstring:**

```text
Install reminders only when explicitly called; never change Git configuration.

    Refuse configured hook managers and existing active hooks. The default Git
    hooks directory also works for linked worktrees; no core.hooksPath is needed.

```

### `main`

**Kind:** Function<br>
**Source:** [tzero/tzero_welcome.py:210-226](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/tzero/tzero_welcome.py#L210-L226)

**Signature:**

```python
def main(argv = None) -> int:
```

**Source docstring:**

```text
CLI entrypoint for scripts/welcome.py.
```
