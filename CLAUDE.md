# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Tess.Json (`tess_json`) is the JSON library for the Tess language, delivered as a Tess L2 plugin (`.tlb`). The repository currently contains documentation and collaboration config only; implementation is planned per `doc/Tess项目规范.md`.

## Reference documentation

- `README.md` — positioning, usage, build, host integration and full export API table (expand as APIs land).
- `doc/Tess项目规范.md` — mandatory layout, naming, manifest, build script, test, example, documentation and Git rules for Tess L2 plugin repos.
- `doc/Tess开发手册-v0.6.7.md` — Tess language syntax, type system, stdlib, `tessc` toolchain, plugins and diagnostics. Local toolchain reports `tessc 0.6.15.0`.

## Current state

- Present: `doc/` (the two references above), `README.md`, `LICENSE`, `.gitignore`, `.mcp.json` (ignored; contains EAZY.RAG token), `.claude/skills/` (EAZY.RAG collaboration skills — do not modify for tasks).
- Not yet present: `VERSION`, `tess.toml`, `build.ps1`, `src/json/`, `tests/`, `examples/`, `examples/README.md`. Create them following `doc/Tess项目规范.md` §1.1.

## Commands

Validation loop from `doc/Tess项目规范.md` §1.9 (replace paths/names once sources exist):

```bash
tessc fmt src tests examples/src
tessc check --diagnostics=json src/json tests examples/src
tessc test --format=json tests/json_logic_test.tess
tessc test --format=json tests/json_backend_test.tess
powershell -File build.ps1
powershell -File build.ps1 -Platform posix
tessc run tests/json_plugin_smoke.tess
powershell -File build.ps1 -OutputDir examples/libs && powershell -File examples/build.ps1
examples/dist/tess_json_examples.exe demo
tessc fmt --check src tests examples/src
```

- Exit codes: `0` success, `1` compile error/test failure, `2` argument/IO/toolchain error.
- `tessc build`/`run` accept one file; `check`/`test`/`fmt`/`doc` accept files or directories.
- `tessc check` can fail with `E9007` when `tess.toml` references a `.tlb` that has not been built — build first or use a staged manifest.

## Layout and conventions

- Package `tess_json`; plugin alias `tess_json`; artifact `dist/tess.json.<version>.tlb`; source dir `src/json/`; export symbols `tess_json_<fn>`; root `package_name()` = `tess.json`; `package_version()` matches `VERSION` and `tess.toml`; `package_platform()` = `win-x64` / `posix-x64`.
- Layering (one-way, acyclic): pure logic (`<domain>.tess`, no `extern`) ← handle/control ← wrappers ← root export module `src/json/tess.json.tess`; platform backends (`win.tess` / `posix.tess`) depend only on pure logic and keep identical public API semantics.
- `[lib.exports]` in `tess.toml` must match root `pub fn` one-to-one. Exported functions use only FFI-safe types (`&String`, `&[UInt8]`, `String`, `[UInt8]`, `Int`, `Bool`, `Unit`, `Result<String|Int|Unit|Bool, Error>`); copy `&String`/`&[UInt8]` to locals before passing down; parameter names must differ from the function name.
- Tests: `tests/json_logic_test.tess` (pure logic, `tessc test`), `tests/json_backend_test.tess` (wrapper + backend, `tessc test`), `tests/json_plugin_smoke.tess` (`tessc run`, imports `plugin::tess_json`, covers every export, prints `json plugin smoke: ok`). Helpers named `expect_*` / `expect_err_*`.
- Examples: `examples/` with its own `tess.toml` (`tess_json_examples`, `plugin-mode = "static"`), `build.ps1`, `README.md`, `src/main.tess` subcommands + `demo`.
- Error messages use `{kind}: {detail}` prefix; `is_<kind>` predicates must match. README must carry the full export API table and documented parameter semantics (e.g. timeouts/limits).
- Keep `README.md`, `CLAUDE.md` and `doc/Tess项目规范.md` consistent when sharing conventions change.

## Important constraints

- Tess syntax: statements end with `;` (block statements end with `}`, `unsafe { ... };` needs `;`); conditions always parenthesized; explicit `return`; no implicit conversions (use `as`); no `format!` (use `format`); `where` is a reserved word; empty blocks are illegal; `?` cannot be chained; no truthiness, null, exceptions, overloads, macros or ternary.
- `Map` keys limited to `Int`/`String`; `std::json` nodes follow a leak-safe retention boundary (avoid repeated construction in long loops).
- `extern fn` supports only `Int`/`Float64` params (`Unit`/`Int`/`Float64` returns) and must be called inside `unsafe { ... }`. Cross-module `pub const` used directly in a binary comparison can hit MIR `E4008` — bind to a typed local first; avoid binary ops between two compile-time constants.
- Git: do not create branches or commit unless asked; never commit `.mcp.json`, `dist/`, `output/`, `*.exe`, `*.tlb` copies, `.vs/`; `deploy/debain/packages` spelling is intentional (not `debian`); do not modify `.claude/skills/` or existing `doc/` documents.
