# RPP Language

## What This Is

RPP is a compiled, strongly typed, expression-oriented programming language for data analysis, scientific computing, econometrics, and ML prototyping. It is implemented in Rust, uses Polars as its native dataframe engine, and standardizes Arrow/Parquet as the canonical interchange format. RPP enables pipeline-driven, reproducible computation while retaining typed, schema-checked access to the R econometrics ecosystem and the Python ML/AI ecosystem.

## Core Value

Reproducible, typed data pipelines that interoperate with R and Python — without shell glue or schema surprises.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Language with real ergonomics: `struct`, `enum`, `fn`, `pipeline`, `if/else`, `match`, closures, `?` operator
- [ ] Strong typing: exact `DataFrame[T]` schemas, `LazyFrame[T]` vs `DataFrame[T]` distinction, anonymous structural row types
- [ ] Pipeline capability: tidyverse-like verbs + `|>`, `pipeline {}` as caching/DAG annotation
- [ ] Native performance: Polars as default dataframe engine, transforms compile to Polars expressions
- [ ] Data I/O: `source::`/`sink::` for csv, parquet, json, duckdb; infer + annotate schema pattern
- [ ] R/Python interop: subprocess model, Arrow/Parquet ABI, strict schema validation at boundaries
- [ ] Module system: `pub` visibility, `lib.rpp`/`main.rpp` entry points, `use rpp::io::csv` paths
- [ ] CLI tooling: `rpp init/fmt/check/run/build/repl/add/lock`
- [ ] LSP (`rppd`): diagnostics, hover, completion, goto-definition, rename, code actions
- [ ] VSCode extension and Neovim plugin ship in initial release
- [ ] Quarto execution engine/shim
- [ ] Jupyter kernel (wraps `rpp repl --json-protocol`)
- [ ] Typst deterministic artifact generation
- [ ] Backend-agnostic PlotIR: plotters (static) + plotly/Python (interactive)

### Out of Scope

- In-process R/Python embedding — subprocess model is v1; in-process is a future optimization
- Distributed compute cluster runtime — not the target use case
- Full grammar-of-graphics plotting engine — RPP standardizes PlotIR; renderers do heavy lifting
- Replacing R/Python libraries — RPP bridges them, doesn't replace them
- Notebook UI — kernel only; Jupyter provides the UI
- Mobile / web deployment targets — scientific desktop workflow
- `rpp init` bootstrapping Python/R automatically — v1 requires user-installed Python and R; future milestone

## Context

- **Language**: Rust implementation; EBNF grammar sketch in PRD §12
- **Dataframe engine**: Polars (Rust-native) — transforms compile to Polars lazy expressions
- **Interop ABI**: Arrow/Parquet + metadata JSON for R and Python subprocess stages
- **PRD**: `rpp-lang-prd.md` — implementation-ready v1.1, covers grammar, typing, runtime, tooling, plotting, lockfile format
- **Target personas**: Econometrician (R-heavy), ML Engineer (Python-heavy), Scientific writer
- **Platform**: Windows-first (no Nix requirement), cross-platform via prebuilt binaries

## Constraints

- **Language**: Rust — the compiler/runtime must be implemented in Rust
- **Dataframe engine**: Polars — not negotiable for v1 performance targets
- **Interop model**: Subprocess only in v1 — Arrow/Parquet in/out; no in-process embedding
- **No impl blocks**: All operations are free functions composed via `|>` — design constraint
- **Python/R**: User must have them installed in v1; `rpp init` bootstrap deferred
- **Windows**: No Nix/Unix-only paths; predictable env directories; prebuilt binaries preferred

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Rust implementation | Native performance, Polars integration, memory safety | — Pending |
| Polars as dataframe engine | Best Rust-native DataFrame, Arrow-compatible | — Pending |
| Subprocess interop (v1) | Simpler than in-process; schema validation at boundary | — Pending |
| `LazyFrame[T]` / `DataFrame[T]` type-level distinction | User controls materialization; easier for compiler | — Pending |
| No `impl` blocks — free functions only | Pipeline-first design; `\|>` is the composition primitive | — Pending |
| Rust-style enums + `match` | Sum types needed for typed error hierarchy | — Pending |
| `[a, b, c]` list literal as `List[T]` | Distinct from 1D DataFrame; lighter syntax for homogeneous collections | — Pending |
| `pipeline {}` as caching annotation | Simpler than restricting IO to pipeline blocks; cache/DAG opt-in | — Pending |
| Schema: infer + annotate | Type annotation on binding declares expected schema; mismatch = hard error | — Pending |
| uv (Python) + renv (R) for env management | Deterministic, lockfile-compatible, Windows-friendly | — Pending |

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
*Last updated: 2026-04-04 after initialization*
