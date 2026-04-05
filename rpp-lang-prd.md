# Product Requirements Document (PRD): RPP — Reproducible Polyglot Pipelines

**Version:** 1.2 (two-phase restructure)  
**Date:** 2026-04-05  
**Status:** Implementation-ready baseline  
**Primary objective:** Deliver reproducible, typed, polyglot data pipelines in two phases: (1) a Python package (`kedro-r`) that validates the R↔Python interop model using Kedro + Narwhals; (2) a compiled DSL (`rpp`) that formalizes that model as a first-class language with Polars, a full LSP, and editor tooling.

> **Two-phase strategy:**
> - **Phase 1 — kedro-r** (ship first): Python package. R nodes as Kedro pipeline nodes. Narwhals for dataframe manipulation. Arrow/Parquet ABI. Schema contracts via Kedro catalog. VSCode R + Python LSPs handle in-editor type checking natively.
> - **Phase 2 — RPP DSL** (after validation): Rust-compiled language. All Phase 1 interop assumptions encoded in the type system. Polars as native engine. Full LSP (`rppd`), VSCode extension, Neovim plugin, Quarto/Jupyter/Typst integration.
>
> Sections 1–5 cover both phases. Sections 6–15 specify Phase 2 (the DSL).

---

## 1. Executive Summary

### 1.1 Phase 1 — kedro-r (Python Package)

**kedro-r** is a Python package that integrates R as first-class nodes in **Kedro** pipelines. It validates the core RPP hypothesis — typed, schema-checked R↔Python interop via Arrow/Parquet — without requiring a custom compiler.

Key design:
- **`KedroRNode`**: executes `.R` scripts as Kedro nodes via subprocess; bidirectional Arrow IPC
- **Narwhals**: dataframe-agnostic manipulation layer; works with Polars, pandas, and Arrow backends
- **Schema contracts**: catalog entries declare input/output schemas; runner validates at every node boundary; mismatch = hard error
- **Kedro-viz**: DAG visualization out of the box; no custom work needed
- **VSCode experience**: R files use the R LSP (formula syntax, `lm()` completion, `tidyverse` hints); Python orchestration uses Pylance; no custom extension required in Phase 1
- **Environment**: `renv` for R deps; `uv`/`pip` for Python; declared in `pyproject.toml`

### 1.2 Phase 2 — RPP DSL (Compiled Language)

**RPP** is a compiled, strongly typed, expression-oriented programming language designed for **data analysis, scientific computing, econometrics, and ML prototyping**. RPP is implemented in **Rust**, uses **Polars** as its native dataframe engine, and standardizes **Arrow/Parquet + metadata** as the canonical interchange and caching format. It formalizes every interop pattern validated in Phase 1 into the type system.

RPP is a full product, not a DSL:
- Entry point: `fn main() -> Result[Unit]`
- Types: Rust-like `struct`, plus anonymous **structural row types** for derived dataframes
- Transform syntax: tidyverse-like verbs with `|>` and `?|>` (recovery pipe)
- Strictly functional: immutable bindings; `:=` for rebind; `rm()` for removal
- `intent {}` blocks: 13-field reproducibility metadata at file scope
- Tooling: package manager, lockfile, formatter, LSP (`rppd`), VSCode extension, Neovim plugin
- Scientific integration: Quarto engine/shim, Jupyter kernel, Typst outputs
- Plotting: backend-agnostic **PlotIR** with defaults:
  - default **static** backend: Rust-native **Plotters**
  - default **interactive** backend: **Plotly via Python**
  - optional backends: ggplot2 (R), matplotlib/seaborn (Python)

---

## 2. Problem Statement

Scientific and data practitioners commonly need:
- **R** for econometrics and advanced statistics
- **Python** for ML/AI ecosystems
- Reproducible reporting (Quarto, Jupyter, Typst)

Current approaches often rely on scripts and notebooks that are:
- weakly typed and fragile (schema mistakes discovered late),
- hard to reproduce (dependency drift),
- difficult to package/share,
- inconsistent across OSes (especially Windows),
- lacking modern editor tooling.

RPP provides:
- a real language experience,
- deterministic pipeline execution and caching,
- typed interoperability across ecosystems,
- first-class scientific publishing workflows.

---

## 3. Goals and Non-Goals

### 3.1 Phase 1 Goals — kedro-r (MUST ship first)

1. **R nodes in Kedro pipelines**
   - `KedroRNode` executes `.R` scripts as Kedro nodes via subprocess
   - bidirectional Arrow IPC; R `arrow` package on both sides
   - R errors surface as structured Python exceptions with stderr included

2. **Schema contracts**
   - Kedro catalog entries declare input/output schemas
   - Narwhals `Schema` annotations enforce types at node boundaries
   - mismatch = hard error at pipeline run time, not silent coercion

3. **Narwhals as the manipulation layer**
   - dataframe-agnostic; supports Polars, pandas, Arrow backends
   - enables type-annotated transformations in Python orchestration code

4. **Reproducible environments**
   - `renv` lockfile for R dependencies
   - `uv`/`pip` + `pyproject.toml` for Python dependencies
   - `kedro run` works end-to-end; no extra commands for the happy path

5. **Kedro-viz DAG visibility**
   - R nodes appear as first-class nodes in kedro-viz
   - no custom visualization work required

6. **VSCode developer experience**
   - R LSP handles `.R` node files (formula syntax, tidyverse completion)
   - Pylance handles `.py` orchestration files
   - no custom extension required in Phase 1

7. **Cross-platform**
   - Windows-friendly; standard Python packaging (no Nix requirement)
   - `pip install kedro-r` as the install path

### 3.2 Phase 2 Goals — RPP DSL (after Phase 1 validation)

1. **Real language ergonomics**
   - `struct`, `type`, `fn`, `fn main()`
   - expression-oriented blocks; block-delimited syntax (not indentation sensitive)

2. **Strong typing**
   - exact schema typing for `DataFrame[T]` (Option A exactness)
   - anonymous structural row types for transform outputs
   - `Formula[R, P]` type for statistical formulas; type-checked against `DataFrame[T]` at compile time

3. **Pipeline capability without “shell glue”**
   - tidyverse-like verbs + `|>` pipe; `?|>` recovery pipe
   - `pipeline {}` provides a compilation boundary for DAG + caching
   - `main` is the default beginner entrypoint

4. **Native performance**
   - Polars as the default dataframe engine
   - transforms compile to Polars expressions/plans

5. **Interop**
   - R/Python via `r {}`, `python {}`, `shell {}` inline node syntax
   - Arrow/Parquet + metadata ABI (same model as Phase 1)
   - strict schema validation at boundaries

6. **Scientific workflow integration**
   - Quarto execution engine/shim
   - Jupyter kernel with rich DataFrame + plot display
   - Typst integration via deterministic artifact generation

7. **Tooling from the beginning**
   - `rpp` CLI with fmt/check/run/build/inspect
   - package manager + lockfile
   - `rppd` LSP daemon; VSCode extension; Neovim plugin

8. **Cross-platform**
   - Windows-friendly, no Nix requirement
   - prebuilt binaries preferred

### 3.3 Non-Goals (both phases)
- in-process R/Python embedding (subprocess model is v1; in-process is a future optimization)
- distributed compute cluster runtime
- full plotting engine/grammar-of-graphics (RPP standardizes an IR; renderers do the heavy lifting)
- replacing R/Python libraries or ecosystems
- building a notebook UI (kernel only)
- Kedro as a runtime dependency of Phase 2 DSL (Phase 1 validates the model; Phase 2 owns the runtime)

---

## 4. Target Users / Personas

- **Econometrician (R-heavy):** tidyverse + fixest, wants typed reproducible pipelines and publication-ready artifacts.
- **ML Engineer (Python-heavy):** wants robust data prep + reproducible runs + artifacts, still using PyTorch/sklearn/LangChain.
- **Scientific writer:** wants reproducible Quarto/Typst documents, tables/figures computed deterministically.

---

## 5. Product Overview (Components)

### 5.1 Phase 1 — kedro-r Package

#### 5.1.1 Python package: `kedro-r`
- `pip install kedro-r`; depends on `kedro`, `narwhals`, `pyarrow`
- `KedroRNode(script, inputs, outputs, schema_in, schema_out)` — Kedro node wrapper
- `KedroRDataset` — Kedro dataset that reads/writes Arrow/Parquet with schema validation
- `NarwhalsTransform` — dataframe-agnostic transform utilities (wraps Narwhals)
- `SchemaContract` — validates input/output schemas at node boundary

#### 5.1.2 R companion package: `rpp.bridge`
- `renv`-compatible; declares Arrow dependency
- Reads Arrow IPC from stdin; writes Arrow IPC to stdout
- `rpp_read_input()` / `rpp_write_output()` helpers for R node scripts
- Structured error output to stderr (JSON format; picked up by `KedroRNode`)

#### 5.1.3 Project layout
```
my_project/
├── pyproject.toml          # Python deps (kedro-r, narwhals, pyarrow)
├── renv.lock               # R deps (arrow, rpp.bridge, tidyverse, fixest, ...)
├── conf/base/catalog.yml   # Dataset catalog with schema contracts
├── src/
│   ├── pipelines/
│   │   └── analysis/
│   │       ├── pipeline.py         # Kedro pipeline definition (Python)
│   │       ├── nodes.py            # Python nodes (Narwhals transforms)
│   │       └── r_nodes/
│   │           ├── fit_model.R     # R node script
│   │           └── diagnostics.R   # R node script
│   └── settings.py
└── kedro-viz               # DAG visualization (built-in)
```

#### 5.1.4 VSCode setup (no custom extension)
- Install: R extension (REditorSupport) + Pylance
- `.R` node files: R LSP provides formula syntax (`y ~ x + z`), `lm()`/`glm()` completion, tidyverse hints
- `.py` orchestration files: Pylance provides type checking, Narwhals type stubs
- Schema mismatch surfaces at `kedro run` time; runtime validation bridges the cross-language gap

### 5.2 Phase 2 — RPP DSL Artifacts and Files
- Source code: `src/**/*.rpp` (code only)
- Manifest: `rpp.toml`
- Lockfile: `rpp.lock`
- Cache: `.rpp/cache/**` (Parquet + metadata)

### 5.3 Phase 2 — Binaries
- `rpp` — CLI tool (package, build, run, inspect)
- `rppd` — LSP server
- `rpp-kernel` — Jupyter kernel (MVP implementation)
- Interop runners:
  - Python: `rpp_bridge_py` (module invoked as subprocess)
  - R: `rpp_bridge_r` (script/package invoked as subprocess; builds on `rpp.bridge` from Phase 1)

### 5.4 Phase 2 — Editor Integrations
- VSCode extension: `rpp-lang`
- Neovim plugin: `rpp.nvim`

---

## 5.5 Phase 1 — Acceptance Criteria (kedro-r)

The following must pass before Phase 2 begins:

1. **End-to-end pipeline**: a Kedro pipeline with at least one R node and one Python node runs to completion via `kedro run` on Windows, macOS, and Linux.
2. **Arrow round-trip**: a `DataFrame` produced in R (via `arrow::write_feather`) is read in Python (via `pyarrow`) with no column type loss; and vice versa.
3. **Schema enforcement**: a catalog entry with a declared schema rejects a node that returns a mismatched type at run time (hard error, not silent coercion).
4. **Narwhals transform**: a Narwhals-annotated transform runs identically against Polars and pandas backends with the same result.
5. **Kedro-viz**: the pipeline DAG (including R nodes) renders correctly in kedro-viz.
6. **R environment isolation**: `renv::restore()` reproduces the R environment deterministically from `renv.lock`.
7. **Error surfacing**: an R script that raises an error produces a structured Python exception with the R stderr captured.
8. **VSCode experience**: opening a `.R` node file in VSCode shows formula completion and tidyverse hints via the R LSP without any custom extension.

---

## 6. Language Requirements *(Phase 2 — RPP DSL)*

### 6.1 Syntax (MUST)
- Block-delimited: `{ ... }`
- Expression-oriented blocks (last expression returned), still allow `return expr;`
- Core constructs:
  - `struct Name { field: Type; ... }`
  - `type Alias = { field: Type, ... };` (structural alias)
  - `fn name(args...) -> Type { ... }`
  - `pipeline name(args...) -> Type { ... }`
  - `let x = expr;` and `let x: Type = expr;`

### 6.2 Entry point (MUST)
- Default executable entry: `fn main() -> Result[Unit]`

### 6.3 Types (MUST)
- Primitive: `bool, i32, i64, u64, f64, String, Unit`
- Core generics:
  - `Result[T, E]`
  - `Option[T]`
  - `DataFrame[T]`
  - `LazyFrame[T]`
  - `List[T]`
  - `Model[T]` — `T` is a structural row type describing the model's **input schema** (columns and types the model expects). The compiler validates that `predict(model, df)` is called with a `DataFrame[T]` that matches. Example: `Model[{age: f64, education: String}]`.
  - `Formula[R, P]` — formula type where `R` is the response column type and `P` is the predictors row type; inferred from `y ~ x + z` expressions against the enclosing `DataFrame[T]`.
  - `Plot[B]` (plot artifact, `B` is the backend tag: `Plotters | PlotlyPy | GGPlot2 | Matplotlib`)

### 6.4 Dataframe typing and schemas (MUST)
- `DataFrame[T]` is exact column names/types (Option A)
- `T` can be:
  - named `struct`
  - anonymous structural row `{...}`
  - `type` alias to structural row
- Derived transforms produce anonymous structural row types by default; users may alias them.

### 6.5 Pipe and verbs (MUST)
- Pipe operator: `|>` — short-circuits on `Err(e)`: if the left side evaluates to an error, the right side is never called and the error propagates.
- Recovery pipe: `?|>` — forwards all values including errors to the next function; used for error recovery:
  ```
  let result = risky_compute()
    ?|> |x| if is_error(x) { default_value } else { x }
    |> transform();
  ```
- Verbs (MVP):
  - `filter(predicate)`
  - `select(cols...)`
  - `mutate(new_col = expr, ...)` (no overwrites)
  - `mutate!(col = expr, ...)` (overwrites allowed)
  - `group_by(keys...)`
  - `summarize(new = agg(expr), ...)`
  - `left_join(rhs, by=[...], suffix=(...))`

### 6.6 Mutate overwrite semantics (MUST)
- `mutate()` fails at compile time if it overwrites an existing column.
- `mutate!()` is required for overwriting.
- LSP behavior:
  - `mutate()` overwrite attempt: diagnostic + quick fix “Change to mutate!”
  - `mutate!()` overwrite with type change: warning (configurable severity)

### 6.7 Join collision semantics (MUST)
- If overlapping non-key columns exist, join requires explicit `suffix=(..., ...)`.
- If suffix missing: compile error + quick fix suggestion to add suffix.

### 6.8 Column expression resolution (MUST)
Within verb arguments, bare identifiers resolve to dataframe columns based on `DataFrame[T]`.
- Unknown column: compile error
- Type mismatch in expressions: compile error where possible
- Supported: arithmetic (`age * 2 + 1`), function calls (`log(wage)`), `if_else(pred, a, b)`
- User-defined functions are callable inside verb expressions

### 6.9 Control flow (MUST)
- `if`/`else`: Rust-style, parentheses optional
  ```
  if age > 18 { ... } else { ... }
  if (cond) { ... }   // parens optional
  ```
- `match`: Rust-exact syntax
  ```
  match result {
    Ok(v)  => v,
    Err(e) => default,
  }
  ```
- No imperative loops — iteration via free functions composed with `|>`:
  - `map(list, |x| expr)`
  - `filter(list, |x| predicate)`
  - `fold(list, init, |acc, x| expr)`
  - These work on `List[T]` and `DataFrame[T]` alike

### 6.10 Error handling (MUST)
- Error type: `Result[T, E]` — `E` is a user-defined `enum` or the standard `rpp::Error`
- `?` propagation operator: unwraps `Ok(v)` or early-returns `Err(e)` from the enclosing function
- Standard `rpp::Error` enum covers:
  - `SchemaError { expected: String, got: String }` — column name/type mismatch
  - `TypeError { message: String }` — type-level incompatibility
  - `ParseError { message: String }` — parse failure in source data or code
  - `NullError { column: String, row: u64 }` — unexpected null/NA in a non-nullable column
  - `ValidationError { message: String }` — assertion or constraint violated (see `assert_()`)
  - `ArityError { fn_name: String, expected: u32, got: u32 }` — wrong number of arguments
  - `PythonError { traceback: String }` — exception from Python subprocess
  - `RError { message: String }` — error from R subprocess
  - `IoError { path: String, message: String }` — filesystem or network IO failure
  - `ModelError { message: String }` — PMML/ONNX scoring failure or schema mismatch
- User-defined error enums are first-class and pattern-matchable via `match`
- `is_error(v) -> bool` and `error_message(e) -> String` are built-in free functions in `rpp::core`

### 6.11 Collections (MUST)
- `List[T]`: homogeneous variable-length collection
  - Literal syntax: `[a, b, c]`
  - Distinct from `DataFrame[T]` (no column schema, no column names)
- Tuples: heterogeneous fixed-length — `(A, B, C)` types, `(a, b, c)` literals
- No `impl` blocks: all operations are free functions composed via `|>`
  - `map(list, |x| expr)` — not `list.map(|x| expr)`

### 6.12 Strictly functional semantics (MUST)
- All bindings are **immutable** by default; no `mut`, no in-place mutation.
- Data transformation always produces new values — verbs return new frames, not modified originals.
- `mutate!()` creates a new derived frame with the column overwritten; does not mutate in place.
- No hidden side effects inside pure `fn` — functions with IO must be typed accordingly or placed at pipeline boundaries.
- This functional constraint makes the DAG deterministic and enables safe caching.

### 6.13 Module system (MUST)
- Import path syntax: `use rpp::io::csv`
- Visibility: `pub` keyword, Rust-like — items are private by default
  - `pub` applies to `fn`, `struct`, `enum`, `type`, `pipeline`
- Entry points:
  - Executable: `main.rpp` (contains `fn main() -> Result[Unit, E]`)
  - Library: `lib.rpp` (declares public API via `pub` items)
- Packages expose only `pub` items; `lib.rpp` is the root of the public API

### 6.14 `intent {}` blocks (MUST)
- `intent {}` is a first-class expression: structured metadata embedded in analysis code.
- Purpose: make implicit assumptions explicit for reproducibility, human readers, and LLM collaboration (inspired by T lang's `intent` blocks, adapted for RPP's static-typed context).
- **Canonical field set** (all optional; unknown fields are preserved but not specially rendered by tooling):
  | Field | Type | Description |
  |---|---|---|
  | `description` | `String` | What this analysis does |
  | `goal` | `String` | Business or scientific goal |
  | `data_source` | `String` | Origin of input data with date/version |
  | `required_columns` | `List[String]` | Columns the analysis depends on |
  | `assumptions` | `List[String]` | Explicit analytical assumptions |
  | `constraints` | `List[String]` | Business/domain constraints |
  | `validation` | `List[String]` | Data quality rules applied |
  | `preprocessing` | `List[String]` | Transformations applied before analysis |
  | `outputs` | `List[String]` | Expected output artifacts |
  | `author` | `String` | Team or individual responsible |
  | `version` | `String` | Analysis version identifier |
  | `created` | `String` | Creation date (ISO-8601) |
  | `llm_assistant` | `String` | LLM used to generate/assist code (audit trail) |
  ```
  let analysis_intent = intent {
    description: "Customer churn model for Q4 2024",
    goal: "Segment customers into churn-risk tiers for targeted marketing",
    data_source: "customers.parquet from CRM export 2024-12-31",
    required_columns: ["customer_id", "total_spend", "purchase_count"],
    assumptions: [
      "Churn defined as no purchase in 90 days",
      "Test accounts excluded (account_type != 'test')"
    ],
    constraints: ["total_spend > 0", "Minimum 50 customers per segment"],
    outputs: ["customer_segments.parquet"],
    author: "analytics-team",
    version: "1.0",
    created: "2024-12-31",
  };
  ```
- Fields accessible via `intent_get(analysis_intent, "description")` → `String`; `intent_fields(v)` → record of all fields.
- `intent {}` values are captured in the compiled artifact and included in `explain_json()` output.
- **Placement**: `intent {}` must appear at file scope or as a standalone `let` binding — **not inside a `pipeline {}` node expression**. This ensures `intent` metadata is excluded from node IR hashes and does not invalidate caches when metadata changes.

### 6.15 Introspection: `explain()` and `inspect()` (MUST)
- `explain(value) -> String` — human-readable summary of any value:
  - `DataFrame[T]`: schema, row count, column types, first 5 rows
  - `LazyFrame[T]`: unresolved plan description
  - `Pipeline`: node list, types, dependency edges
  - `Model[T]`: model family, formula, coefficients, fit statistics
  - Any scalar/collection: type and content summary
- `explain_json(value) -> String` — JSON-serializable representation (for Jupyter rich display, LLM consumption, external tooling).
- `inspect_pipeline(p) -> PipelineInfo` — structured inspection record:
  - Node list with names, types, serializers, hashes
  - Dependency edges (DAG)
  - Build status (cached / needs rebuild)
- `pipeline_dot(p) -> String` — emit a Graphviz `.dot` representation of the pipeline DAG.
- These are free functions in `rpp::inspect`; available in REPL and scripts.

---

## 7. Runtime Requirements (Execution + Caching)

### 7.1 Canonical formats (MUST)
- Caching: **Parquet + metadata JSON**
- Metadata includes:
  - schema hash
  - node hash
  - dependencies
  - env lock hash
  - rendering params for plot outputs

### 7.2 Deterministic hashing (MUST)
Node hash includes:
- canonicalized stage/pipeline IR hash
- stage parameters
- input hashes
- schema hash
- `env.lock_hash` (global lock hash)

Explicitly **excluded** from node hash (metadata only, must not invalidate cache):
- `intent {}` block content (file-scoped metadata)
- `explain_json()` output
- Comments and whitespace
- Build log entries

### 7.3 Pipeline compilation boundary and DAG provenance (MUST)
- `pipeline {}` blocks compile to a DAG where:
  - pure transforms are cacheable
  - IO is explicit (source/sink nodes)
- Normal `fn` may do IO freely (language is general-purpose), but pipeline compilation requires purity constraints.
- **Node-level metadata**: each named binding inside `pipeline {}` is a DAG node with:
  - `name`: binding identifier
  - `command_hash`: deterministic hash of the node expression
  - `serializer`: optional, e.g. `serialize::parquet`, `serialize::pmml`, `serialize::onnx` (see §7.8)
  - `runtime`: native RPP, `r`, or `python` (for interop nodes)
  - `deps`: list of node names this node depends on
- **DAG artifact**: `rpp build` emits `_pipeline/dag.json` (nodes, edges, hashes) and a build log.
- **DAG-aware operations** (free functions on `Pipeline` values):
  - `upstream_of(p, "node")` → sub-pipeline of all transitive dependencies of `node`
  - `downstream_of(p, "node")` → sub-pipeline of all nodes that depend on `node`
  - `subgraph(p, "node")` → full connected component (ancestors + node + descendants)
  - `swap(p, "node", new_node)` → replace a node's implementation, preserve edges
  - `prune(p, "node")` → remove node and all nodes that depend on it
  - `pipeline_nodes(p)` → `List[String]` of node names
  - `pipeline_deps(p)` → `List[(String, String)]` of dependency edges
  - `pipeline_to_frame(p)` → `DataFrame` with one row per node (name, hash, status, runtime)
  - `pipeline_dot(p)` → Graphviz `.dot` string for external rendering
- **Node skipping**: a node can be marked `noop = true` to skip execution (output reused from last build):
  ```
  pipeline MyPipeline {
    data   = source::parquet("data.parquet");
    model  = r { lm(wage ~ age, data = data) } #[serialize(pmml), noop];
    scored = predict(model, data);
  }
  ```
- **Partial re-execution**: `pipeline_run(p, nodes = ["scored"])` — execute only the listed nodes and their required ancestors; skip nodes with valid cached outputs.
- **Pipeline set operations** (DAG composition):
  - `union(p1, p2)` → merge two pipelines; nodes in both retain `p1`'s version
  - `difference(p1, p2)` → remove from `p1` all nodes that exist in `p2`
  - `patch(p1, p2)` → overlay `p2` onto `p1`; nodes in `p2` replace matching nodes in `p1`, new nodes are added
- **Pipeline validation**:
  - `pipeline_validate(p) -> Result[Unit, List[String]]` — structural checks: cycle detection, missing serializers, broken deps; returns list of errors or `Ok(())`
  - `pipeline_assert(p, |info| pred) -> Result[Unit, String]` — user-supplied predicate over `PipelineInfo`; hard error if false
- **Build log and time-travel**: each `rpp run` writes `_pipeline/build_log_{timestamp}_{hash}.json`; `read_log(path)` reads a prior build's node outputs by name for comparison or audit.

### 7.4 Interop model (MUST for v1)
- R/Python stages execute via subprocess.
- ABI: Parquet + metadata in/out.
- Strict schema validation on outputs; mismatch yields error with schema diff.

### 7.5 Environment bootstrap (MUST)
- Python:
  - manager: `uv` (default) or `venv` configurable
  - dependencies pinned in lockfile
- R:
  - manager: `renv`
  - dependencies pinned in lockfile
- Windows-first: avoid Nix; prefer prebuilt binaries; predictable env directories.
- v1: user must have Python and R installed on their machine
- Future: `rpp init` bootstraps Python and R automatically (not v1)

### 7.6 Data sources and sinks (MUST for v1)
- Sources: `source::csv`, `source::parquet`, `source::json`, `source::duckdb`
- Sinks: `sink::csv`, `sink::parquet`, `sink::json`
  - `sink::image` and `sink::html` remain plot-specific (see §10)
- Schema: **infer + annotate** — type annotation on the binding declares the expected schema:
  ```
  let df: DataFrame[{name: String, age: i64}] = source::csv("data.csv");
  ```
  Schema mismatch at read time: hard error with schema diff output.
- `source::`/`sink::` are valid in any `fn` or `pipeline {}` context.
- Inside `pipeline {}`: IO nodes are tracked in the DAG and participate in caching.

### 7.7 Model interchange: PMML and ONNX (MUST)
Inspired by T lang's model serialization registry. RPP standardizes two interchange formats for trained models at subprocess boundaries and `pipeline {}` nodes.

#### Formula syntax
- `y ~ x` is a first-class RPP expression for specifying model formulas (econometric convention):
  - `wage ~ age + education` — additive formula
  - `wage ~ age * education` — with interaction term
  - `wage ~ age + I(age^2)` — with transformation
- Formula type: `Formula[response: type, predictors: row_type]`; validated at compile time against the input `DataFrame[T]`.
- Used as an argument to model-fitting functions: `lm(wage ~ age + education, data = df)`.
- `lm()`, `glm()`, `anova()` accept `Formula[...]` directly in native RPP; R/Python interop nodes pass the formula as a string.

#### Interop node syntax
Interop nodes are pipeline-node expressions that delegate execution to a subprocess runtime:
```
r { <R code block> }       -- runs in R subprocess
python { <Python block> }  -- runs in Python subprocess
shell { <shell script> }   -- runs in shell subprocess
```
Serializer and noop attributes are applied as node attributes:
```
pipeline MyModel {
  data   = source::parquet("train.parquet");
  model  = r { lm(wage ~ age + education, data = data) } #[serialize(pmml)];
  scored = predict(model, data);
}
```

#### PMML (classical models)
- Supported families: linear regression, logistic regression, decision trees, random forests, gradient boosting (XGBoost, LightGBM).
- R export: `r2pmml` / `pmml` package; Python export: `sklearn2pmml`, `lightgbm-pmml`.
- RPP evaluates PMML natively (Rust PMML evaluator) for scoring — no R/Python runtime needed at predict time.

#### ONNX (ML models)
- Supported via ONNX Runtime (Rust binding: `ort` crate).
- Python export: `skl2onnx`, `torch.onnx`, `tf2onnx`; R export: `onnx` package.
- RPP scores ONNX models natively — no Python runtime needed at predict time.
- Example:
  ```
  pipeline PyModel {
    data  = source::parquet("features.parquet");
    model = python { clf = LogisticRegression().fit(X, y); clf } #[serialize(onnx)];
    preds = predict(model, data);
  }
  ```

#### Serializer registry (node attribute syntax)
- Serializers are specified as node attributes: `#[serialize(format)]` — Rust-consistent, unambiguous.
- Built-in formats: `parquet`, `arrow`, `json`, `pmml`, `onnx`, `csv`.
- Multiple attributes allowed: `#[serialize(pmml), noop]`.
- Custom serializers can be registered in `rpp.toml` as packages.
- Serializer annotation on a pipeline node determines how the artifact is written to `_pipeline/` and read back by dependent nodes.

### 7.8 Lazy/eager frames (MUST)
- `source::*` returns `LazyFrame[T]` by default.
- `collect(lazy_frame)` materializes to `DataFrame[T]`.
- Type system enforces the distinction — verbs (`filter`, `mutate`, etc.) work on both;
  `summarize` and aggregation verbs require the chain to end in `collect()`.
- Users decide when to materialize; the compiler does not auto-insert `collect()`.
- Example:
  ```
  let lazy: LazyFrame[PersonRow] = source::parquet("data.parquet");
  let result: DataFrame[PersonRow] = lazy
    |> filter(age > 18)
    |> collect();
  ```

---

## 8. Tooling Requirements

### 8.1 CLI (`rpp`) commands (MUST)
- `rpp init`
- `rpp fmt`
- `rpp check`
- `rpp run`
- `rpp build --release` → **single runnable artifact**
- `rpp add pkg ...`
- `rpp add py ...`
- `rpp add r ...`
- `rpp lock`
- `rpp repl`
- `rpp inspect <pipeline>` → render pipeline DAG (text table by default; `--dot` for Graphviz output)

### 8.2 Formatter (MUST)
- Deterministic and stable formatting
- Used by editors and CI
- Exposed via LSP formatting and `rpp fmt`

### 8.3 LSP (`rppd`) (MUST in initial release)
Minimum features:
- diagnostics (parse/type/schema)
- hover (types and row shapes)
- completion:
  - columns based on `DataFrame[T]`
  - verbs/functions
- goto-definition
- rename:
  - structs, type aliases, functions
  - struct field rename updates column references
- code actions:
  - `mutate` → `mutate!`
  - add join `suffix=(...)`

### 8.4 VSCode extension (MUST in initial release)
- TextMate grammar initially
- LSP wiring to `rppd`
- commands: Run/Build/Check/Format
- settings for `rppd` path, format on save, run target

### 8.5 Neovim plugin (MUST in initial release)

#### Repository structure (draft)
```text
rpp.nvim/
  README.md
  plugin/
    rpp.lua
  lua/
    rpp/
      init.lua
      lsp.lua
      commands.lua
      config.lua
      util.lua
  ftplugin/
    rpp.lua
  syntax/
    rpp.vim          # optional early; treesitter later
```

#### Required features
- start `rppd` with root detection via `rpp.toml`
- formatting via LSP or fallback `rpp fmt`
- commands: `:RppRun`, `:RppBuild`, `:RppCheck`, `:RppFmt`
- default config:
```lua
require("rpp").setup({
  lsp = { cmd = { "rppd" } },
  format_on_save = true,
})
```

### 8.6 REPL (MUST in initial release)
- `rpp repl`: interactive REPL for users
- Supports all language constructs (expressions, `let`, `fn`, `pipeline`, `match`, etc.)
- Rich output:
  - `DataFrame[T]` displays as a formatted table with schema header
  - `LazyFrame[T]` shows plan summary (not materialized until `collect()`)
  - Plots render inline where the terminal supports it; otherwise write to file
- Jupyter kernel wraps the REPL via `rpp repl --json-protocol` (see §9.2)
- REPL respects `rpp.lock` and bootstraps envs on first use (same behaviour as kernel)
- State persists across lines within a session (`let` bindings accumulate)

---

## 9. Scientific Publishing and Interactive Computing

### 9.1 Quarto Integration (MUST)

#### User experience
In `.qmd`:
````
```{rpp}
df |> filter(age >= 18) |> group_by(year) |> summarize(avg_wage = mean(wage))
```
````

#### Engine proposal (concrete)
Ship:
- `share/quarto/rpp-engine.lua`
- `share/quarto/rpp-run-chunk` (+ Windows `.cmd`)
- optional helper prelude: `share/quarto/rpp-chunk-wrapper.rpp`

Engine behavior:
1. Receive chunk code + options.
2. Generate a temporary `.rpp` file wrapping chunk into a generated entrypoint.
3. Execute:
   - `rpp run --quarto --project-root <root> --chunk-id <id> <tempfile>`
4. Collect outputs + artifacts and return Markdown/HTML and figure paths.

Chunk options (minimum):
- `echo`, `warning`, `error`, `cache`
- `fig-width`, `fig-height`, `fig-format` (`png|svg`)
- `tbl-preview` rows
- `rpp-artifacts-dir` override

Artifacts directory:
- `.rpp/quarto/<doc>/<chunk-id>/`
  - `stdout.txt`, `stderr.txt`
  - `data/*.parquet`
  - `tables/*.html` (optional)
  - `figures/*.png|svg`
  - `meta.json`

### 9.2 Jupyter Integration (MUST)

#### Architecture
- Ship `rpp-kernel` implementing Jupyter protocol.
- Kernel delegates evaluation to `rpp repl --json-protocol` (persistent process) via stdin/stdout.

Runner protocol:
- Request: `{ id, method:"eval", params:{ code, cell_id, project_root, display } }`
- Response: `{ id, ok, result:{kind,...}, stderr }`

Display MIME types (minimum):
- `text/plain`
- DataFrames:
  - `text/plain` (schema + head)
  - `text/html` (table preview)
- Plots:
  - `text/html` (Plotly)
  - `image/png` / `image/svg+xml` (static)
- `application/json` (metadata)

Kernel must honor `rpp.lock` and bootstrap envs if needed.

### 9.3 Typst Integration (MUST)
- Support deterministic generation of:
  - images (`svg` preferred, `png` acceptable)
  - tables (`csv` or `json` summary + optional `.typ` fragment)
  - scalar values (`json` or `.typ` fragment)
- Recommended workflow: `rpp run/build` → materialize artifacts → `typst compile`
- Optional helper sink to emit `.typ` fragments referencing artifacts.

---

## 10. Plotting (Final): Backend-Agnostic PlotIR

### 10.1 Goals (MUST)
- Pipeline-style plotting API (Option A):
  - `df |> plot(...) |> sink::image(...)` or `... |> sink::html(...)`
- Backend choice:
  - Plotters (Rust static, default for images)
  - Plotly via Python (default for html / interactive)
  - ggplot2 (R)
  - matplotlib/seaborn (Python)
- “Close enough” visual equivalence accepted.

### 10.2 Default backend policy (MUST)
- `sink::image(...)` default backend: **plotters**
- `sink::html(...)` default backend: **plotly_py** (Plotly via Python)

Configurable in `rpp.toml`:
```toml
[plot]
default_static_backend = "plotters"
default_interactive_backend = "plotly_py"
default_format = "html"
```

### 10.3 PlotIR (internal plot spec; normative)

#### PlotIR (versioned)
- `version: u32` (start at 1)
- `data_ref: DataRef` (points to dataframe node output)
- `spec: PlotSpec`
- `meta: PlotMeta` (provenance)

#### PlotSpec
- `title/subtitle/caption` (optional `String`)
- `width/height/dpi` (optional numeric)
- `coord`: `Cartesian | Polar | Flipped` — flipped swaps x/y axes (e.g. horizontal bar)
- `layers: Vec<LayerSpec>` — multiple layers composited in order; user API exposes `plot(...)` for single layer and `plot_layers([...])` for multi-layer
- `scales`: per-axis scale spec (see AxisSpec)
- `facet`: optional `FacetSpec` — small-multiple panels
- `theme`: `Default | Minimal | Classic | Dark` — visual theme applied across all layers

#### LayerSpec
- `mark`: `Scatter | Line | Bar | Histogram | Boxplot | Ribbon | HLine | VLine | Text`
- `mapping`:
  - `x: ColumnRef`
  - `y: Option<ColumnRef>`
  - `color: Option<ColumnRef>`
  - `group: Option<ColumnRef>`
  - `size: Option<ColumnRef>`
  - `label: Option<ColumnRef>` — for `Text` mark
  - `ymin/ymax: Option<ColumnRef>` — for `Ribbon` (confidence bands)
- `stat`: `Identity | Bin { bins: u32 } | Smooth { method: "lm" | "loess" } | Count`
- `position`: `Identity | Stack | Dodge | Fill` (for `Bar`/`Histogram`)
- `style`:
  - `alpha: f64` (0.0–1.0)
  - `point_size: f64`
  - `stroke_width: f64`
  - `palette: String` (named palette or hex list)
  - `fill: Option<String>` (static fill color)
  - `linetype: Solid | Dashed | Dotted`

#### AxisSpec
- `label: Option<String>` — axis title
- `limits: Option<(f64, f64)>` — clamp range
- `scale: Linear | Log10 | Sqrt` — axis transformation
- `breaks: Option<List<f64>>` — explicit tick positions
- `labels: Option<List<String>>` — custom tick labels

#### FacetSpec
- `row: Option<ColumnRef>` — facet rows by this categorical column
- `col: Option<ColumnRef>` — facet columns by this categorical column
- `scales: Fixed | FreeX | FreeY | Free` — whether axes are shared across panels

#### ColumnRef
- `name: String`
- `dtype: DType` (captured from `DataFrame[T]`)

#### DType
- `Bool | I32 | I64 | U64 | F64 | String | Date | DateTime | Factor`

### 10.4 Typing and validation rules (MUST)
- Column existence resolved from `DataFrame[T]` at compile time.
- Mark constraints enforced:
  - `Scatter/Line`: `y` numeric; `x` orderable
  - `Bar/Histogram`: `x` categorical or numeric; `y` numeric or count
  - `Boxplot`: `x` categorical; `y` numeric (error if otherwise)
  - `Ribbon`: `ymin`/`ymax` required; `y` optional
  - `Text`: `label` required; `x` and `y` required
  - `HLine`/`VLine`: intercept value required (passed as `y` or `x`)
- `FacetSpec` columns must be categorical (`String | Factor | Bool`); error otherwise.
- `AxisSpec.scale = Log10` on a column with non-positive values: compile-time warning, runtime error.
- Runtime validates schema hash matches at render time; mismatch errors include schema diff.

### 10.5 Rendering sinks (MUST)
- `sink::image(path, format="png|svg", width?, height?, dpi?)`
- `sink::html(path)` (Plotly)

Rendering writes metadata:
- `plot_ir_hash`, `data_node_hash`, `schema_hash`, `env.lock_hash`
- backend `{name, version}`
- render params `{format,width,height,dpi}`
- artifact list (optionally checksummed)

---

## 11. Lockfile (`rpp.lock`) — Recommended Format and Hashing

### 11.1 MUST requirements
- Pins:
  - RPP packages (name/version/source/checksum)
  - Python env (exact python version + pinned requirements + platform tags + optional wheels/hashes)
  - R env (exact R version + pinned packages + repos + hashes)
- Provides deterministic hashes:
  - `manifest_hash`
  - `python.env_hash`
  - `r.env_hash`
  - global `env.lock_hash`

### 11.2 Recommended structure (TOML)
```toml
version = 1
generated_at = "..."
rpp_version = "..."

[project]
name = "..."
manifest_hash = "sha256:..."

[env]
lock_hash = "sha256:..."

[rpp]
packages = [
  { name="io", version="0.1.1", source="registry", checksum="sha256:..." }
]

[python]
manager = "uv"
python = "3.12.2"
platform_tag = "win_amd64"
requirements = [ "plotly==5.22.0", "pyarrow==16.1.0" ]
artifacts = [ { name="pyarrow", version="16.1.0", wheel="...", sha256="..." } ]
env_hash = "sha256:..."

[r]
manager = "renv"
r_version = "4.3.3"
repos = [ "https://cran.r-project.org" ]
packages = [ { name="fixest", version="0.12.1", source="CRAN", sha256="..." } ]
env_hash = "sha256:..."
```

### 11.3 Hashing spec (normative)
- `manifest_hash = sha256(canonical(rpp.toml))` (parse → normalize → deterministic serialize)
- `python.env_hash = sha256(canonical_json({python_version, manager, platform_tag, sorted_requirements, artifacts_with_hashes}))`
- `r.env_hash = sha256(canonical_json({r_version, repos, sorted_packages_with_hashes}))`
- `env.lock_hash = sha256(canonical_json({manifest_hash, rpp_pkgs, python.env_hash, r.env_hash}))`

Caches and build artifacts embed `env.lock_hash`.

---

## 12. Minimum Formal Grammar Sketch (EBNF)

> Minimum parser sketch; not exhaustive.

```ebnf
file            = { item } ;

item            = struct_decl | enum_decl | type_alias_decl | fn_decl | pipeline_decl
                | use_decl | stmt ;

use_decl        = "use" path ";" ;
path            = ident { ("::" | ".") ident } ;

struct_decl     = [ "pub" ] "struct" ident "{" { field_decl } "}" ;
field_decl      = ident ":" type ";" ;

enum_decl       = [ "pub" ] "enum" ident "{" { enum_variant } "}" ;
enum_variant    = ident [ "(" [ enum_fields ] ")" ] "," ;
enum_fields     = enum_field { "," enum_field } ;
enum_field      = [ ident ":" ] type ;

type_alias_decl = [ "pub" ] "type" ident "=" row_type ";" ;
row_type        = "{" [ row_field { "," row_field } ] "}" ;
row_field       = ident ":" type ;

fn_decl         = [ "pub" ] "fn" ident "(" [ params ] ")" [ "->" type ] block ;
pipeline_decl   = [ "pub" ] "pipeline" ident "(" [ params ] ")" "->" type block ;

params          = param { "," param } ;
param           = ident ":" type ;

type            = basic_type | ident | row_type | tuple_type
                | "DataFrame"   "[" type "]"
                | "LazyFrame"   "[" type "]"
                | "List"        "[" type "]"
                | "Model"       "[" type "]"
                | "Formula"     "[" type "," type "]"
                | "Plot"        "[" type "]"
                | "Result"      "[" type "," type "]"
                | "Option"      "[" type "]" ;

basic_type      = "bool" | "i32" | "i64" | "u64" | "f64" | "String" | "Unit" ;

tuple_type      = "(" type { "," type } ")" ;

block           = "{" { stmt } [ expr ] "}" ;

stmt            = let_stmt | return_stmt | expr_stmt ;
let_stmt        = "let" ident [ ":" type ] "=" expr ";" ;
return_stmt     = "return" [ expr ] ";" ;
expr_stmt       = expr ";" ;

expr            = pipe_expr ;
pipe_expr       = try_expr { pipe_op call_expr } ;
pipe_op         = "|>" | "?|>" ;
try_expr        = logic_or_expr [ "?" ] ;

call_expr       = (ident | path) "(" [ args ] ")" ;

args            = arg { "," arg } ;
arg             = [ ident "=" ] expr ;

logic_or_expr   = logic_and_expr { "||" logic_and_expr } ;
logic_and_expr  = equality_expr { "&&" equality_expr } ;
equality_expr   = rel_expr { ("==" | "!=") rel_expr } ;
rel_expr        = add_expr { ("<" | "<=" | ">" | ">=") add_expr } ;
add_expr        = mul_expr { ("+" | "-") mul_expr } ;
mul_expr        = unary_expr { ("*" | "/") unary_expr } ;
unary_expr      = [ "!" | "-" ] primary_expr ;

primary_expr    = literal | ident | path | "(" expr ")"
                | block | if_expr | match_expr | closure_expr | list_expr | tuple_expr
                | intent_expr | interop_expr | formula_expr ;

intent_expr     = "intent" "{" { ident ":" expr "," } "}" ;

interop_expr    = runtime block { node_attr } ;
runtime         = "r" | "python" | "shell" ;
node_attr       = "#" "[" node_attr_list "]" ;
node_attr_list  = node_attr_item { "," node_attr_item } ;
node_attr_item  = "serialize" "(" ident ")"
                | "noop" ;

formula_expr    = expr "~" formula_rhs ;
formula_rhs     = formula_term { "+" formula_term } ;
formula_term    = formula_factor [ "*" formula_factor ]
                | "I" "(" expr ")" ;
formula_factor  = ident | number | "." ;

if_expr         = "if" [ "(" ] expr [ ")" ] block [ "else" ( block | if_expr ) ] ;

match_expr      = "match" expr "{" { match_arm } "}" ;
match_arm       = pattern "=>" ( expr | block ) "," ;
pattern         = "_" | literal | ident | path "(" [ pattern_fields ] ")"
                | "Ok" "(" pattern ")" | "Err" "(" pattern ")" ;
pattern_fields  = pattern { "," pattern } ;

closure_expr    = "|" [ closure_params ] "|" expr ;
closure_params  = closure_param { "," closure_param } ;
closure_param   = ident [ ":" type ] ;

list_expr       = "[" [ expr { "," expr } ] "]" ;
tuple_expr      = "(" expr "," expr { "," expr } ")" ;

literal         = number | string | "true" | "false" ;
```

---

## 13. `rpp.toml` Schema Proposal (Complete)

### 13.1 MUST fields
- `[package] name, version, edition`
- `[build] main`
- `[python]` and `[r]` sections for interop dependencies (even if empty)
- `[plot]` defaults
- optional `[pipelines]` named entrypoints

### 13.2 Example
```toml
[package]
name = "panel-econometrics"
version = "0.1.0"
edition = "2026"

[build]
main = "src/main.rpp"

[pipelines]
etable = { path = "src/pipelines/etable.rpp", entry = "etable" }
train  = { path = "src/pipelines/ml.rpp", entry = "train" }

[python]
manager = "uv"
python = ">=3.11,<3.13"
requirements = [
  "pyarrow>=16",
  "plotly>=5.22",
  "kaleido>=0.2",
  "scikit-learn==1.5.0"
]

[r]
manager = "renv"
version = ">=4.3.0"
packages = [
  "arrow",
  "dplyr",
  "fixest",
  "ggplot2",
  "svglite"
]

[cache]
dir = ".rpp/cache"
format = "parquet"
metadata = "json"

[publish.quarto]
enabled = true
engine_name = "rpp"

[publish.typst]
enabled = true
out_dir = "typst_generated"

[plot]
default_static_backend = "plotters"
default_interactive_backend = "plotly_py"
default_format = "html"
```

---

## 14. Acceptance Criteria (Final)

### Language + typing
- `DataFrame[T]` enforces exact schemas.
- `LazyFrame[T]` and `DataFrame[T]` are distinct types; `collect()` required to materialize.
- Derived transforms produce anonymous structural row types.
- `type Alias = {...}` supported and usable in annotations.
- `mutate()` overwrites rejected; `mutate!()` required.
- Join collisions require explicit `suffix=(...)`.
- `if`/`else` (optional parens), `match` (Rust-exact), closures (`|x| expr`) parse and type-check.
- `enum` declarations parse and are usable in `match` arms.
- `Result[T, E]` and `?` operator work end-to-end; errors propagate correctly.
- `?|>` recovery pipe forwards errors to recovery functions; `|>` short-circuits on `Err`.
- `List[T]` with `[a, b, c]` literal parses and type-checks.
- No `impl` blocks — all operations are free functions.
- All bindings are immutable; no in-place mutation.
- Module system: `pub` visibility, `lib.rpp` entry point, `use rpp::io::csv` paths resolve.
- `intent {}` blocks parse, evaluate to inspectable values; canonical fields recognized by LSP hover and `explain_json`.
- `intent_get(v, "field")` returns field value; `intent_fields(v)` returns all fields as a record.
- `intent {}` restricted to file scope / standalone `let` bindings; compiler rejects intent inside pipeline node expressions.
- `explain(value)` returns human-readable summary for DataFrame, LazyFrame, Pipeline, Model.
- `explain_json(value)` returns JSON-serializable representation.
- Formula syntax `y ~ x + z * w` parses and type-checks against the enclosing `DataFrame[T]`.
- `Model[T]` input schema validated at `predict()` call sites — mismatched schema is a compile error.
- `r { }`, `python { }`, `shell { }` interop expressions parse and compile to subprocess nodes.
- `#[serialize(pmml)]`, `#[serialize(onnx)]`, `#[noop]` attributes parse and apply to pipeline nodes.
- `NullError`, `ValidationError`, `ArityError`, `ModelError` variants exist in `rpp::Error` and are pattern-matchable.
- `is_error(v)` and `error_message(e)` work on any `Result` value.

### Runtime + reproducibility
- Parquet+metadata caching works deterministically.
- Node hashes include `env.lock_hash`; `intent {}`, comments, and whitespace are excluded from hashes.
- `pipeline {}` DAG compilation works and respects caching/IO tracking.
- Pipeline DAG emits `_pipeline/dag.json` and a timestamped build log.
- `upstream_of`, `downstream_of`, `subgraph`, `swap`, `prune`, `pipeline_dot` work on `Pipeline` values.
- `pipeline_run(p, nodes=[...])` executes only listed nodes and required ancestors.
- `noop` attribute on a node skips execution and reuses last cached output.
- `union`, `difference`, `patch` set operations work on `Pipeline` values.
- `pipeline_validate(p)` returns errors for cycles, missing serializers, and broken deps.
- `pipeline_assert(p, pred)` enforces user predicates over pipeline structure.
- `read_log(path)` reads prior build artifacts by node name for audit and comparison.
- `source::csv/parquet/json/duckdb` read data with schema validation on annotated bindings.
- `sink::csv/parquet/json` write data correctly.
- Schema mismatch at source: hard error with schema diff.
- PMML: RPP evaluates classical models (lm, glm, trees, forests, boosted) natively; no R/Python needed at score time.
- ONNX: RPP scores ONNX models via `ort`; no Python needed at score time.
- Serializer annotations use `#[serialize(format)]` attribute syntax; `noop` attribute supported.
- Formula syntax `y ~ x + z` parses, type-checks against `DataFrame[T]`, and passes to model functions.

### Interop
- Python/R subprocess stages exchange Parquet+metadata.
- Schema mismatches are hard errors with schema diffs.
- `rpp::Error` variants `PythonError` and `RError` carry traceback/message from subprocess.
- PMML/ONNX models trained in R or Python are loaded and scored natively in RPP.

### Tooling
- `rpp fmt/check/run/build/repl/inspect` exist and work.
- `rpp inspect <pipeline>` renders DAG as text table; `--dot` emits Graphviz format.
- `rpp repl` is interactive; state persists across lines within a session.
- `rppd` provides required LSP features.
- VSCode and Neovim integrations ship in initial release.

### Scientific integrations
- Quarto engine/shim runs `rpp` chunks, captures tables/figures.
- Jupyter kernel executes RPP cells with rich MIME outputs via `rpp repl --json-protocol`.
- Typst workflows can include deterministic artifacts.

### Plotting
- PlotIR is produced by `plot(...)` (single layer) and `plot_layers([...])` (multi-layer).
- All marks supported: `Scatter`, `Line`, `Bar`, `Histogram`, `Boxplot`, `Ribbon`, `HLine`, `VLine`, `Text`.
- `FacetSpec` produces small-multiple panels; row/col columns validated as categorical at compile time.
- `AxisSpec` controls label, limits, scale transformation (`Linear | Log10 | Sqrt`), breaks, and labels.
- `Coord` supports `Cartesian`, `Polar`, and `Flipped`.
- Themes: `Default`, `Minimal`, `Classic`, `Dark`.
- `sink::image` defaults to plotters static backend.
- `sink::html` defaults to plotly (Python) backend.
- Backends selectable per plot.
- Column existence and mark constraints validated at compile time against `DataFrame[T]`.
- Schema hash validated at render time; mismatch is a runtime error with diff.

---

## 15. Implementation Notes (Guidance, not requirements)

### IR layering recommendation
- Keep `layers: Vec<LayerSpec>` in PlotIR now for forward compatibility.
- In v0.1, expose a single-layer user API only (`plot(...)` creates one layer). This keeps docs small and implementation stable.

---

If you want the next step after this PRD, the most practical implementation plan is:
1) `rpp_syntax` + `rpp_fmt` + `rppd` minimal diagnostics  
2) `DataFrame[T]` typing + Polars verbs + Parquet cache  
3) PlotIR + plotters renderer + `sink::image`  
4) Python interop + plotly renderer + `sink::html`  
5) Quarto shim + Jupyter kernel MVP + Neovim + VSCode packaging
