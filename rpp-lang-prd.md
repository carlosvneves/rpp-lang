# Product Requirements Document (PRD): RPP Programming Language (Final, Implementation-Ready)

**Version:** 1.1 (final consolidated)  
**Date:** 2026-04-04  
**Status:** Implementation-ready baseline  
**Primary objective:** Build a new typed, pipeline-capable programming language + tooling ecosystem for scientific/data work that interoperates with R and Python, integrates with Quarto/Jupyter/Typst, and ships with VSCode + Neovim support from day one.

---

## 1. Executive Summary

**RPP** is a compiled, strongly typed, expression-oriented programming language designed for **data analysis, scientific computing, econometrics, and ML prototyping**. RPP is implemented in **Rust**, uses **Polars** as its native dataframe engine, and standardizes **Arrow/Parquet + metadata** as the canonical interchange and caching format.

RPP’s core differentiator is enabling **pipeline-driven, reproducible computation** while retaining access to the **R econometrics + tidyverse ecosystem** and the **Python ML/AI ecosystem**. RPP achieves this via typed, schema-checked **subprocess interop** (v1), not fragile “stringly-typed” glue.

RPP is a full product, not a DSL:
- Entry point: `fn main() -> Result[Unit]`
- Types: Rust-like `struct`, plus anonymous **structural row types** for derived dataframes
- Transform syntax: tidyverse-like verbs with `|>`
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

### 3.1 Goals (MUST)
1. **Real language ergonomics**
   - `struct`, `type`, `fn`, `fn main()`
   - expression-oriented blocks
   - block-delimited syntax (not indentation sensitive)

2. **Strong typing**
   - exact schema typing for `DataFrame[T]` (Option A exactness)
   - anonymous structural row types for transform outputs
   - optional type aliasing for readability

3. **Pipeline capability without “shell glue”**
   - tidyverse-like verbs + `|>` pipe operator
   - `pipeline {}` provides a compilation boundary for DAG + caching
   - `main` is the default beginner entrypoint

4. **Native performance**
   - Polars as the default dataframe engine
   - transforms compile to Polars expressions/plans

5. **Interop**
   - v1 interop with R and Python via subprocess
   - Arrow/Parquet + metadata ABI
   - strict schema validation at boundaries

6. **Scientific workflow integration**
   - Quarto execution engine/shim
   - Jupyter kernel with rich DataFrame + plot display
   - Typst integration via deterministic artifact generation

7. **Tooling from the beginning**
   - `rpp` CLI with fmt/check/run/build
   - package manager + lockfile
   - `rppd` LSP daemon
   - VSCode extension
   - Neovim plugin

8. **Cross-platform**
   - Windows-friendly, no Nix requirement
   - prebuilt binaries preferred

### 3.2 Non-Goals (initial releases)
- in-process R/Python embedding (future optimization)
- distributed compute cluster runtime
- full plotting engine/grammar-of-graphics (RPP standardizes an IR; renderers do the heavy lifting)
- replacing R/Python libraries or ecosystems
- building a notebook UI (kernel only)

---

## 4. Target Users / Personas

- **Econometrician (R-heavy):** tidyverse + fixest, wants typed reproducible pipelines and publication-ready artifacts.
- **ML Engineer (Python-heavy):** wants robust data prep + reproducible runs + artifacts, still using PyTorch/sklearn/LangChain.
- **Scientific writer:** wants reproducible Quarto/Typst documents, tables/figures computed deterministically.

---

## 5. Product Overview (Components)

### 5.1 Artifacts and files
- Source code: `src/**/*.rpp` (code only)
- Manifest: `rpp.toml`
- Lockfile: `rpp.lock`
- Cache: `.rpp/cache/**` (Parquet + metadata)

### 5.2 Binaries
- `rpp` — CLI tool (package, build, run)
- `rppd` — LSP server
- `rpp-kernel` — Jupyter kernel (MVP implementation)
- Interop runners:
  - Python: `rpp_bridge_py` (module invoked as subprocess)
  - R: `rpp_bridge_r` (script/package invoked as subprocess)

### 5.3 Editor integrations
- VSCode extension: `rpp-lang`
- Neovim plugin: `rpp.nvim`

---

## 6. Language Requirements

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
  - `Result[T]`
  - `DataFrame[T]`
  - `Model[T]`
  - `Plot[B]` (plot artifact)

### 6.4 Dataframe typing and schemas (MUST)
- `DataFrame[T]` is exact column names/types (Option A)
- `T` can be:
  - named `struct`
  - anonymous structural row `{...}`
  - `type` alias to structural row
- Derived transforms produce anonymous structural row types by default; users may alias them.

### 6.5 Pipe and verbs (MUST)
- Pipe operator: `|>`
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

### 7.3 Pipeline compilation boundary (MUST)
- `pipeline {}` blocks compile to a DAG where:
  - pure transforms are cacheable
  - IO is explicit (source/sink nodes)
- Normal `fn` may do IO freely (language is general-purpose), but pipeline compilation requires purity constraints.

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

#### PlotSpec (MVP)
- `title/subtitle/caption` (optional)
- `width/height` (optional)
- `coord`: Cartesian only (MVP)
- `layers: Vec<LayerSpec>` (future-proof)
  - **v0.1 user API exposes one-layer `plot(...)` only**
- `scales`: minimal axis labels + optional limits; optional log10
- `theme`: `Default | Minimal | Classic`

#### LayerSpec
- `mark`: `Scatter | Line | Bar | Histogram | Boxplot`
- `mapping`:
  - `x: ColumnRef`
  - `y: Option<ColumnRef>`
  - `color/group/size`: optional ColumnRef
- `stat`: `Identity` (default) or `Bin{bins}` for histogram
- `position`: `Identity | Stack | Dodge` (bar; Dodge optional)
- `style`: alpha/point_size/stroke_width/palette (minimal)

#### ColumnRef
- `name: String`
- `dtype: DType` (captured from `DataFrame[T]`)
- optional role hints later

#### DType (MVP)
- `Bool | I32 | I64 | U64 | F64 | String | Date | DateTime`

### 10.4 Typing and validation rules (MUST)
- Column existence resolved from `DataFrame[T]` at compile time.
- Mark constraints enforced:
  - scatter/line: `y` numeric; `x` orderable
  - histogram: `x` numeric; no `y`
  - boxplot: `x` categorical; `y` numeric (warn if otherwise)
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

item            = struct_decl | type_alias_decl | fn_decl | pipeline_decl
                | use_decl | stmt ;

use_decl        = "use" path ";" ;
path            = ident { ("::" | ".") ident } ;

struct_decl     = "struct" ident "{" { field_decl } "}" ;
field_decl      = ident ":" type ";" ;

type_alias_decl = "type" ident "=" row_type ";" ;
row_type        = "{" [ row_field { "," row_field } ] "}" ;
row_field       = ident ":" type ;

fn_decl         = "fn" ident "(" [ params ] ")" [ "->" type ] block ;
pipeline_decl   = "pipeline" ident "(" [ params ] ")" "->" type block ;

params          = param { "," param } ;
param           = ident ":" type ;

type            = basic_type | ident | row_type
                | "DataFrame" "[" type "]"
                | "Model" "[" type "]"
                | "Plot" "[" type "]"
                | "Result" "[" type "]" ;

basic_type      = "bool" | "i32" | "i64" | "u64" | "f64" | "String" | "Unit" ;

block           = "{" { stmt } [ expr ] "}" ;

stmt            = let_stmt | return_stmt | expr_stmt ;
let_stmt        = "let" ident [ ":" type ] "=" expr ";" ;
return_stmt     = "return" [ expr ] ";" ;
expr_stmt       = expr ";" ;

expr            = pipe_expr ;
pipe_expr       = logic_or_expr { "|>" call_expr } ;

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

primary_expr    = literal | ident | path | "(" expr ")" | block ;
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
- Derived transforms produce anonymous structural row types.
- `type Alias = {...}` supported and usable in annotations.
- `mutate()` overwrites rejected; `mutate!()` required.
- join collisions require explicit `suffix=(...)`.

### Runtime + reproducibility
- Parquet+metadata caching works deterministically.
- node hashes include `env.lock_hash`.
- pipeline DAG compilation works and respects purity constraints.

### Interop
- Python/R subprocess stages exchange Parquet+metadata.
- schema mismatches are hard errors with schema diffs.

### Tooling
- `rpp fmt/check/run/build` exist and work.
- `rppd` provides required LSP features.
- VSCode and Neovim integrations ship in initial release.

### Scientific integrations
- Quarto engine/shim runs `rpp` chunks, captures tables/figures.
- Jupyter kernel executes RPP cells with rich MIME outputs.
- Typst workflows can include deterministic artifacts.

### Plotting
- PlotIR is produced by `plot(...)`.
- `sink::image` defaults to plotters static backend.
- `sink::html` defaults to plotly (Python) backend.
- Backends selectable per plot.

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
