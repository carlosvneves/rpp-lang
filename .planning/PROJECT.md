# RPP Language

## What This Is

RPP is a two-phase project to build reproducible, typed, polyglot data pipelines that bridge R and Python — starting with a validated Python library, then graduating to a compiled DSL.

**Phase 1 — kedro-r** (validate): A Python package that plugs R as first-class nodes into Kedro pipelines, using Narwhals for dataframe-agnostic manipulation and Arrow/Parquet as the cross-language ABI. Schema contracts enforced at the Kedro catalog + Narwhals type level. VSCode R/Python LSPs provide in-editor type checking within their own file types.

**Phase 2 — RPP DSL** (build): Once the interop model is validated, formalize it as a compiled, strongly-typed, expression-oriented language implemented in Rust, with Polars as the native dataframe engine, a full LSP (`rppd`), and VSCode/Neovim extensions.

## Core Value

Reproducible, typed data pipelines that interoperate with R and Python — without shell glue or schema surprises.

## Requirements

### Validated

(None yet — ship Phase 1 to validate)

### Active — Phase 1: kedro-r (Python package)

- [ ] R node runner: `KedroRNode` that executes `.R` scripts as Kedro pipeline nodes via subprocess
- [ ] Arrow/Parquet ABI: bidirectional Arrow IPC between Python and R (via `arrow` package on both sides)
- [ ] Schema contracts: catalog entry declares input/output schemas; runner validates at node boundary
- [ ] Narwhals integration: dataframe-agnostic manipulation layer; supports Polars, pandas, and Arrow backends
- [ ] Type enforcement: Narwhals `Schema` annotations on catalog datasets; mismatch = hard error at pipeline run time
- [ ] Kedro pipeline composition: R nodes compose naturally with Python nodes via Kedro `pipeline()` API
- [ ] Kedro-viz compatibility: DAG is visible in kedro-viz out of the box (no custom work needed)
- [ ] Environment management: `renv` lockfile for R deps; `uv`/`pip` for Python; declared in `pyproject.toml`
- [ ] Error propagation: R errors surface as structured Python exceptions with R stderr included
- [ ] CLI: `kedro run` works end-to-end with R nodes; no extra commands needed for the happy path
- [ ] Example pipeline: end-to-end example with R econometric model + Python ML model in one DAG
- [ ] VSCode experience: R LSP handles `.R` node files; Pylance handles `.py` orchestration; no custom extension needed for Phase 1

### Active — Phase 2: RPP DSL (after Phase 1 validation)

- [ ] Language with real ergonomics: `struct`, `enum`, `fn`, `pipeline`, `if/else`, `match`, closures, `?` operator
- [ ] Strong typing: exact `DataFrame[T]` schemas, `LazyFrame[T]` vs `DataFrame[T]` distinction, anonymous structural row types
- [ ] Pipeline capability: tidyverse-like verbs + `|>`, `?|>` recovery pipe, `pipeline {}` as caching/DAG annotation
- [ ] Native performance: Polars as default dataframe engine, transforms compile to Polars expressions
- [ ] Data I/O: `source::`/`sink::` for csv, parquet, json, duckdb; infer + annotate schema pattern
- [ ] R/Python interop: `r {}`, `python {}`, `shell {}` inline node syntax; Arrow/Parquet ABI; schema validation at boundaries
- [ ] Module system: `pub` visibility, `lib.rpp`/`main.rpp` entry points, `use rpp::io::csv` paths
- [ ] Strictly functional: immutable bindings; `:=` for rebind; `rm()` for removal
- [ ] `intent {}` blocks: 13-field reproducibility metadata; file-scope only; `intent_fields(v)` accessor
- [ ] `explain()` / `explain_json()` / `inspect_pipeline()` / `pipeline_dot()` introspection
- [ ] `Model[T]` type: T = input schema; `Formula[R, P]` type for statistical formulas; `predict()` validated at compile time
- [ ] PlotIR: backend-agnostic plot spec; marks (Point, Line, Bar, Ribbon, HLine, VLine, Text); FacetSpec, AxisSpec, Coord, Themes
- [ ] PMML + ONNX model interchange: serializer registry; `#[serialize(pmml)]` / `#[serialize(onnx)]` attributes
- [ ] CLI tooling: `rpp init/fmt/check/run/build/repl/add/lock/inspect`
- [ ] LSP (`rppd`): diagnostics, hover, completion, goto-definition, rename, code actions
- [ ] VSCode extension + Neovim plugin ship in initial DSL release
- [ ] Quarto execution engine/shim
- [ ] Jupyter kernel (wraps `rpp repl --json-protocol`)
- [ ] Typst deterministic artifact generation

### Out of Scope

- In-process R/Python embedding — subprocess model is v1; in-process is a future optimization
- Distributed compute cluster runtime — not the target use case
- Full grammar-of-graphics plotting engine — RPP standardizes PlotIR; renderers do heavy lifting
- Replacing R/Python libraries — RPP bridges them, doesn't replace them
- Notebook UI — kernel only; Jupyter provides the UI
- Mobile / web deployment targets — scientific desktop workflow
- `rpp init` bootstrapping Python/R automatically — requires user-installed Python and R; future milestone
- Kedro as a runtime dependency of Phase 2 DSL — Phase 1 validates the model; Phase 2 owns the runtime

## Context

- **Phase 1 stack**: Python (kedro, narwhals, pyarrow), R (arrow, renv); no compiler needed
- **Phase 2 stack**: Rust implementation; EBNF grammar sketch in PRD §12; Polars as dataframe engine
- **Interop ABI**: Arrow/Parquet + metadata JSON for R and Python subprocess stages
- **PRD**: `rpp-lang-prd.md` — implementation-ready v1.1, covers grammar, typing, runtime, tooling, plotting, lockfile format
- **T lang reference**: `tlang-main/` — OCaml implementation; key patterns adopted: `?|>` recovery pipe, strictly functional semantics, `intent {}` blocks, `explain()` introspection, PMML/ONNX registry, DAG provenance ops
- **Target personas**: Econometrician (R-heavy), ML Engineer (Python-heavy), Scientific writer
- **Platform**: Windows-first (no Nix requirement), cross-platform via prebuilt binaries (Phase 2); standard Python packaging (Phase 1)

## Constraints

- **Phase 1**: Pure Python package — no Rust, no compiler, no custom LSP; Kedro + Narwhals + pyarrow only
- **Phase 2 language**: Rust — the compiler/runtime must be implemented in Rust
- **Phase 2 dataframe engine**: Polars — not negotiable for v1 performance targets
- **Interop model**: Subprocess only in v1 — Arrow/Parquet in/out; no in-process embedding
- **No impl blocks (Phase 2)**: All operations are free functions composed via `|>` — design constraint
- **Windows**: No Nix/Unix-only paths; predictable env directories; prebuilt binaries preferred

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Phase 1 as Python package (kedro-r) | Validate interop model without building a compiler; ship faster | Active |
| Narwhals as manipulation layer | Dataframe-agnostic; supports Polars, pandas, Arrow; fits both phases | Active |
| Kedro as Phase 1 orchestrator | Battle-tested DAG + caching + viz; no reinvention needed | Active |
| Arrow/Parquet as cross-language ABI | High-performance, schema-preserving; same model in Phase 2 | Active |
| VSCode R+Python LSPs for Phase 1 | R LSP handles formula syntax in .R files natively; no custom extension needed | Active |
| Rust implementation (Phase 2) | Native performance, Polars integration, memory safety | Pending |
| Polars as dataframe engine (Phase 2) | Best Rust-native DataFrame, Arrow-compatible | Pending |
| `LazyFrame[T]` / `DataFrame[T]` distinction (Phase 2) | User controls materialization; easier for compiler | Pending |
| No `impl` blocks — free functions only (Phase 2) | Pipeline-first design; `\|>` is the composition primitive | Pending |
| `?|>` recovery pipe (adopted from T lang) | Forwards all values including errors; enables recovery handlers | Active |
| Strictly functional semantics (adopted from T lang) | Immutable bindings reduce audit surface; `:=` for rebind | Active |
| `intent {}` blocks (adapted from T lang) | Reproducibility metadata; 13 canonical fields; file-scope only | Active |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-04-05 after Phase 1/2 restructure*
