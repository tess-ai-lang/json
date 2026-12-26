# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

**Tess.Json** — the JSON library for the Tess language. It is a Tess L2 plugin (`tess_json`, package `tess.json`, artifact `dist/tess.json.<version>.tlb`) that provides a self-contained RFC 8259 JSON parser/serializer, RFC 6901 JSON Pointer query/update operations and string escape utilities through a stateless text API. Following the engineering structure of the sibling `../http` (Tess.Http) and `../thread` (Tess.Thread) repositories. Library code is written in Tess (`.tess`); no external `.tlb` dependencies and no platform backends (JSON has no OS calls).

## Reference documentation

- [doc/Tess开发手册-v0.6.7.md](doc/Tess开发手册-v0.6.7.md) — the Tess v0.6.7 usage manual (language syntax, type system, stdlib, toolchain, FFI/plugins). Read it before writing or modifying `.tess` code; Tess deliberately differs from mainstream languages (mandatory `;`, parenthesized conditions, explicit `return`, no exceptions/null/overloading/macros, `Result`/`Option` instead, no function overloading).
- [doc/Tess项目规范.md](doc/Tess项目规范.md) — mandatory layout, naming, manifest, build script, test, example and documentation rules for Tess L2 plugin repos.
- [README.md](README.md) — full usage, build, host integration, complete export API table and semantic notes.

## Current state

Implemented as a self-contained Tess L2 plugin (`tess_json`) with pure-logic layering. Source is at `src/json/`:

- `src/json/json.tess` — pure logic layer: `JsonValue` / `JsonMember` AST (number keeps source token text; objects keep member order and duplicate keys), `MAX_DEPTH = 128`, `MAX_INDENT = 8`, error message construction/predicates (`syntax error`, `invalid argument`, `not found`, `type mismatch`, `depth exceeded`), `line_column` / positioned error helpers, hex/UTF-8/code-point helpers (`code_point_text` / `append_code_point`), linear string-building helpers (`join_parts` balanced merge, `append_escaped`, `append_quoted`), `escape_text` / `unescape_text` / `quote_text` / `unquote_text` (segment slicing + fast paths, no per-character `+`). No `extern`.
- `src/json/parser.tess` — RFC 8259 parser: `ParserState` with `peek`/`advance`/`skip_ws`/`try_word`/`read_hex4`, string escapes including `\uXXXX` surrogate pairs (unescaped segments sliced once, parts joined linearly), strict number grammar (no leading zeros, fraction/exponent validation), nesting depth enforcement, trailing-character rejection, positioned syntax errors.
- `src/json/serializer.tess` — compact output (`to_compact`), pretty output (`to_pretty`, indent validated 0..8, empty containers stay `[]`/`{}`, padding sliced from a 1024-space pool), canonical output (`to_canonical`, recursive stable byte-order key sort); all three emit into a shared `&var [String]` parts writer and finish with `pure::join_parts`.
- `src/json/access.tess` — wrapper/public API layer: validation, root/pointer type, existence, minify/pretty/canonical, RFC 6901 pointer parsing (`~0`/`~1`, no leading-zero array indices, `-` append token only for set; tokens sliced at `/` boundaries and decoded with parts + `join_parts`), typed getters (string/int/number source text/bool/null/array length/object length/object keys/object key exists), `pointer_set`/`pointer_remove` (rebuild AST then compact serialize), escape helpers.
- `src/json/tess.json.tess` — plugin root module and flat FFI export layer (35 exports). Metadata: `package_name` = `tess.json`, `package_version` = `0.1.1`, `package_platform` = `win-x64`/`posix-x64` (literal swapped by the POSIX build staging).

Tests: `tests/json_logic_test.tess` (pure logic: error kinds, positions, hex/code-point helpers, escape/unescape, `join_parts`/large-string linear paths, parse/compact, syntax errors, depth limit, pretty, canonical), `tests/json_backend_test.tess` (`access.tess` public API: validation/types, pointer parsing/existence, typed getters, set/remove, formatting, escape helpers, all error kinds, large-document and long-pointer-token cases), `tests/json_plugin_smoke.tess` (`tessc run`, `import plugin::tess_json;`, covers all 35 exports, prints `json plugin smoke: ok`). Examples: `examples/` with its own `tess.toml`, `build.ps1`, `src/main.tess` (subcommands + `demo`) and `README.md`. Build: root `build.ps1` produces `dist/tess.json.<version>.tlb` (win default; `-Platform posix` stages sources in a temp dir, swaps the platform literal and manifest tlb).

Toolchain: `tessc 0.6.16` on PATH; verified on Windows 11 x64. POSIX variant compiles via `build.ps1 -Platform posix` on this host (only the platform literal differs; no platform-specific source), not run on Linux yet. `tessc 0.6.16` reclaims fresh `String` temporaries (`+`/`format`/`byte_slice`); hosts on older toolchains should upgrade so static plugin builds are leak-free.

## Important constraints

- **FFI-safe export types only**: `&String`, `&[UInt8]`, `String`, `[UInt8]`, `Int`, `Bool`, `Unit`, `Result<String|Int|Unit|Bool, Error>`. `Result<[UInt8], Error>` is rejected (`E9002`); structs/enums are not exported types.
- **Function parameters must not share the function's name**; literals must be bound to locals before taking `&`; `&T` is only valid as a function parameter on a local variable/field. Use `format(...)`, not `format!(...)`; `where` is a reserved keyword.
- **Module dependency graph is strictly acyclic**: `json.tess ← parser.tess / serializer.tess ← access.tess ← tess.json.tess`. Keep `json.tess` free of `extern` and OS dependencies.
- **Cross-module types/enums**: type annotations must be qualified (`pure::JsonValue`, `pure::JsonMember`), constructors are qualified (`pure::JsonValue::JsonNumber(...)`, `pure::member(key, value)`), but `match` patterns use bare variant names (`case JsonNull =>`, `case JsonArray(items) =>`).
- **Tess syntax traps**: statements end with `;`; block statements (`if`/`while`/`for`/`match`) end with `}`; `unsafe { ... };` needs `;`; conditions always parenthesized; explicit `return`; empty `{ }` blocks are illegal; `?` cannot be chained (bind to a local first); no `format!`, ternary, exceptions, null, truthiness or overloading.
- **Unicode escapes in Tess source**: `"\u{...}"` literals evaluate to empty strings on this toolchain — build expected Unicode text with `format("{}", code as Char)` in tests instead. JSON `\uXXXX` handling lives in our own parser/unescape code and works with `format("{}", cp as Char)`.
- **String helpers**: `String.len()` is byte length; use `std::string.byte_at(text, i)` (returns -1 out of range) and `std::string.byte_slice(text, start, end)`; `String` supports `<`/`>` comparison (used for canonical key ordering). For assembling strings from many pieces, slice unescaped segments and collect into `[String]` parts, then merge with `pure::join_parts` (balanced pairwise concat); never accumulate with per-character/per-piece `+` (O(n²) copying and, on `tessc 0.6.15`, leaked intermediates). `&var [String]` can be forwarded directly to callee parameters (`emit_*_into` pattern). `String` consts cannot call `.len()` in MIR — return the literal from a helper fn instead (see `space_pad`).
- **Cross-module consts in `tessc test` / MIR**: bind them to typed locals before comparing (e.g. `let limit: Int = pure::MAX_DEPTH;`).
- **JSON semantics**: numbers keep source tokens (`1e2`, `-0`, `1.0` unchanged); objects preserve order and duplicate keys (lookup/set/remove act on the first matching member; canonical sort is stable); array indices reject leading zeros (`01`) as `invalid argument:`; `-` is only an append target for `json_pointer_set` (lookup/exists/remove treat it as not found); root remove is `invalid argument:`; `json_pointer_get_int` accepts only Int64-parseable integer forms.
- **Errors**: `{kind}: {detail}` prefix; syntax errors carry `at line L column C (byte N)`; depth errors `nesting deeper than 128 at ...`; `is_*` predicates must match prefixes.
- `tessc build --plugin-mode=dynamic` matches inputs against the manifest; the posix build stages sources in a temp dir, swaps `return "win-x64";` to `return "posix-x64";` and rewrites `[plugins.tess_json].tlb`; manifest `.tlb` paths must not contain `..`. Staging never writes into the repo.
- `.mcp.json` is gitignored and holds an auth token — never commit it.
- Build artifacts are ignored: `dist/`, `output/`, `examples/libs/*.tlb`, `examples/dist/`, `*.exe`; clean temporary probes out of `output/`.
- `.claude/skills/eazy-rag-*` are collaboration tooling; do not modify unless the task asks. Do not modify existing `doc/` documents.

## Commands

```bash
# Format
tessc fmt src tests examples/src

# Static check (requires dist/tess.json.0.1.1.tlb to exist; build first)
tessc check --diagnostics=json src/json tests examples/src

# Pure logic unit tests (no plugin build needed)
tessc test --format=json tests/json_logic_test.tess

# Wrapper layer tests (pure access.tess, no plugin build needed)
tessc test --format=json tests/json_backend_test.tess

# Build plugin .tlb (Windows host default)
powershell -File build.ps1
powershell -File build.ps1 -OutputDir examples/libs   # also place tlb for examples

# Build POSIX-variant .tlb (staged platform literal swap)
powershell -File build.ps1 -Platform posix

# Plugin export smoke test (run from repo root; requires dist/tess.json.0.1.1.tlb built for host target)
tessc run tests/json_plugin_smoke.tess

# Examples
powershell -File examples/build.ps1
examples/dist/tess_json_examples.exe demo

# Format check
tessc fmt --check src tests examples/src
```

`build.ps1` (repo root) parameters: `-SourceDir src/json`, `-OutputDir dist`, `-Platform win|posix`.

## Layout and conventions

- Package name `tess_json`, plugin alias `tess_json`, artifact `tess.json.<version>.tlb`, sources under `src/json/`.
- Root `tess.toml`: `[package]`, `[lib]` (`kind="cdylib"`, `root="src/json/tess.json.tess"`), `[lib.exports]` (35 entries, symbols `tess_json_<fn>`), `[build] plugin-mode="static"`, `[plugins.tess_json] tlb = "dist/tess.json.0.1.1.tlb"`. When adding/removing a `pub fn` in the root module, keep `[lib.exports]` in sync.
- Error kinds and predicates: `syntax error` (`is_syntax_error`), `invalid argument` (`is_invalid_argument`), `not found` (`is_not_found`), `type mismatch` (`is_type_mismatch`), `depth exceeded` (`is_depth_exceeded`), generic `is_error_kind(message, kind)`.
- Limits: `max_depth() == 128`, `max_indent() == 8`; pretty indent 0 means newlines without indentation.
- No platform backend files (`win.tess` / `posix.tess`) because JSON has no system calls; `build.ps1 -Platform posix` only swaps the platform literal.
- `.gitignore` spells the packaging dir `deploy/debain/packages` (not `debian`) and ignores `examples/libs/*.tlb`; keep consistent if relying on it.
- EAZY.RAG project **Tess.Json** is project ID 19; current module context lives at `~/.eazyrag/context/19.json`.
