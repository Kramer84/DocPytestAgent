# DocPytestAgent

An autonomous, AST-aware LLM pipeline for generating NumPy-compliant docstrings and self-healing unit tests.

Designed specifically for small, local LLMs, this tool minimizes context window bloat by enforcing a "Doc-First" workflow. It relies on static analysis to map dependencies, generates documentation as an intermediate semantic layer, and then uses that context to build and validate tests in an isolated execution loop.

---

## ⚠️ Security Warning

**This engine executes LLM-generated code locally on your machine.**
During the `autotest run` process, the `TestValidator` spawns your local Python interpreter to run `pytest` over raw, unverified AI outputs. While a strict 10-second subprocess timeout is enforced, **the runtime execution environment is not sandboxed**.

Do not execute this library on production servers or environments with sensitive local credentials.

---

## Core Workflow

### 1. Initialize Configuration
Generate your `autotest.toml` file based on your existing project structure:
`autotest init`

This is expected to migrate into pyproject.toml later but is outside for testing purposes for now.

### 2. Generate Documentation (AST In-Place)
Create or clean your repository's docstrings. The documentation engine uses a Topological Directed Acyclic Graph (`graphlib.TopologicalSorter`) to document leaf-node functions first. As it moves up the execution path, it injects these newly generated docstrings into the prompts of parent functions.
`autotest autodoc`

* The tool enforces Pydantic JSON schemas for data extraction.
* `libcst` is used to safely inject the formatted NumPy docstrings back into the source file without disrupting existing whitespace or inline comments.
* **Dry-Run:** `autotest autodoc --dry-run` to see the generated prompts without making API calls.

### 3. Generate and Self-Heal Tests
Using the docs as context, generate tests into an isolated `.tmp` workspace:
`autotest run`

* **The Critic Loop:** Tests run in a subprocess. If a test fails, the traceback is piped back to the LLM, which must output a structural root-cause analysis before retrying.
* **Temperature Scaling:** Retries incrementally raise the LLM temperature ($0.025 \rightarrow 0.7$) to force creative solutions.

### 4. Analyze Results
Review the generated test suite, success rates, and model struggle logs:
`autotest analyze -vv`

### 5. AST-Aware Merge
Consolidate validated tests from `.tmp` into your permanent `tests/` directory:
`autotest merge`
* The merger parses the AST of existing test files to append new tests safely without duplicating existing fixtures or functions.

### 6. Cleanup
Remove all temporary staging files (`.tmp/`) and dry-run artifacts:
`autotest clean`

---

## Configuration (`autotest.toml`)

```toml
source_root = "src"
import_prefix = "my_package"
global_context = [
    "src/my_package/constants.py",
    "src/my_package/exceptions.py"
]
custom_instructions = "Use pytest.approx for float comparison operations."

[layout]
strategy = "external"   # 'external' or 'adjacent'
structure = "nested"    # 'nested' or 'flat'
test_root = "tests"
granularity = "module"  # 'function', 'class', or 'module'

[discovery]
respect_dunder_all = true
include_classes = true
max_class_lines = 300
exclude_patterns = ["*__init__.py", "build", "tests", "*test_*.py"]

[llm]
provider = "mistral"     # 'ollama' or 'mistral'
model = "codestral-latest"
host = "[https://api.mistral.ai](https://api.mistral.ai)"
structured = false

```

---

## Current State & Known Limitations

The architecture successfully implements deterministic documentation generation and execution-based validation. However, test generation currently faces specific stability challenges that require manual intervention:

1. **Shallow Context Mapping:** The AST parser currently maps dependencies by capturing immediate `ast.Name` nodes. It lacks deep type inference. If a function relies on complex object-oriented structures or external library states, the LLM must guess the mock structure, frequently leading to Exceptions during execution.


2. **JSON Payload Parsing:** Forcing small LLMs to output multi-line Python test code within JSON strings often results in escaping errors and `json.JSONDecodeError`s.


3. **Traceback Noise:** Raw `pytest` tracebacks can overwhelm the context window of small models, causing them to lose track of the original instruction during the critic loop.



### Roadmap

To resolve the context and mocking gaps, upcoming iterations will introduce **manual fixture construction**. By explicitly defining fixtures and providing them as pre-mapped context, the tool will rely less on the LLM's ability to infer complex system states, resulting in cleaner, more deterministic test generation.

### Dogfooding: Self-Documentation Performance

The documentation generating pipeline has been successfully validated by running it recursively against its own engine source modules.