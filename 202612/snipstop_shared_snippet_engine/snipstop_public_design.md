# Snipstop: one composable snippet engine across editors and the terminal

[bbugyi200/snipstop](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/lib.rs)
· 2026-12 · Public research edition

Store snippets once in a scoped YAML 1.2 catalog and share one pure-Rust engine across
terminal prompts, language-server completions, quick-capture panels, and editor exports
without duplicating parsers or spawning processes on keystrokes.

## Shared engine and transport split

A shared shorthand vocabulary breaks down quickly when each editor implements its own
template rules. A composition engine, an initial-capital alias synthesizer, and a
nested tabstop state machine belong in one library crate
([`snipstop-core`](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/lib.rs),
MSRV 1.89) paired with a thin binary
([`snipstop`](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop/src/main.rs)),
with each consumer reading the transport that matches its build and latency boundaries.

| Alternative                                    | Where it falls short                                                                                                 | Role in the Snipstop architecture                                                              |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| OS Accessibility text expanders                | Race with editor sigils and completion popups, break single-step Undo, miss remote SSH sessions, and lack tabstops.  | Replaced by editor-native expansion driven by shared catalog rules.                            |
| Separate Python, Swift, or Lua parsers         | Drift on `#[call]` argument quoting, literal underscore rules, alias generation, and exit-stop coalescing.           | Replaced by one Rust core and cross-language test vectors.                                     |
| C-ABI / FFI linkage inside pure-Swift packages | Requires Rust toolchains during portable Swift builds and tests on Linux hosts.                                      | Avoided in favor of a precomputed UTF-16 JSON wire snapshot.                                   |
| Subprocess invocation on every keystroke       | Exceeds interactive typing latency budgets and requires synchronous process I/O on the UI thread.                    | Restricted to background snapshot refresh and offline export.                                  |

Rust hosts embed `snipstop-core` directly in process so interactive TUI panels, shell
completions, and language servers share one reader and writer—preventing a stale second
parser from resurrecting deleted triggers on reload. Non-Rust hosts keep clean build
boundaries by reading precomputed exports: a warm `schema_version: 1` UTF-16 JSON
snapshot refreshed off the main thread for thin native clients such as Bob Mac Capture,
and `.code-snippets` JSON for Neovim `LuaSnip` and VS Code.

## Scoped YAML catalog and host profiles

Snipstop stores configuration in `${XDG_CONFIG_HOME:-~/.config}/snipstop/snippets.yml`
([`config.rs`](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/config.rs))
and enforces structural invariants in
[`catalog.rs`](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/catalog.rs),
[`variables.rs`](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/variables.rs),
and
[`yaml_edit.rs`](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/yaml_edit.rs).

```yaml
version: 1
settings:
  capitalize_aliases: true
  capture:
    tab_mode: all
snippets:
  "--":
    body: "—"
    match: suffix
    capitalize: false
    description: "Em dash"
  deploy: "deploy ${1:service} to ${2:region}"
  fence: |-
    ```$1
    $2
    ```
  greet: "hello $1"
  ship: "ship #[deploy(api, east)] today"
scopes:
  sase:
    report: "#{project} status $1"
    summary: "Review #[report]"
```

- **YAML 1.2 strict booleans and safe key quoting:** Parsing via `serde-saphyr` with
  `strict_booleans: true` and quoting ambiguous keys in `render_yaml_key` (`"--"`,
  `"no"`, `"on"`, numeric strings) stops unquoted short triggers such as `n`, `on`, or
  `no` from silently becoming booleans while keeping multiline `|-` block scalars and
  `# keep-sorted` comments intact.
- **Authoring scope versus surface capability:** `snippets:` holds shared entries while
  `scopes.<name>:` holds host-specific overlays. `compose_catalog` enforces
  downward-only composition (`scope_violation` if any global snippet reaches a scoped
  entry) and propagates `required_vars` transitively across `#[call]` edges
  (`unguarded_variable` if a global entry transitively requires a runtime `#{var}` such
  as `summary` reaching `#{project}` through `report`).
- **Host profile filtering (`--profile capture`):** Separating authoring scope from
  surface rules lets multiline templates such as `fence` remain global for terminal and
  editor reuse while `--profile capture` omits multiline bodies (`Multiline`) and
  unresolved variable consumers (`RequiredVars`), reporting every omitted trigger.
  Single-letter `word` triggers default to `direct_tab: false` (remaining available in
  finder cards unless allowlisted), whereas `match: suffix` triggers such as `--` stay
  direct-Tab eligible.
- **Literal calls, bounded expansion, and atomic writes:** `#[a__b]` resolves trigger
  `a__b` literally without rewriting `__` to `/`; recursive composition caps depth at 32
  and output at 64 KiB; `.snipstop.yml` project overlays load only when `--project-dir`
  is passed explicitly (never auto-discovered from untrusted working directories); and
  `apply_text_atomically` checks a SHA-256 `expected_digest` (exit code `3` on
  concurrent edit conflict) before writing via sibling temp file, fsync, atomic rename,
  and optional plain-file `chezmoi apply` redirection (refusing `.tmpl` sources).

See [Scopes and profiles](https://github.com/bbugyi200/snipstop/blob/main/docs/scopes-and-profiles.md)
for the user-facing rules and diagnostics.

## Cross-language UTF-16 golden vectors

When a pure-Swift host drives selection and tabstop navigation from exported JSON,
offset coordinates and state transitions must match the Rust planner on every edge case
([`session.rs`](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/session.rs),
[Wire contract](https://github.com/bbugyi200/snipstop/blob/main/docs/wire-contract.md)).

- **Explicit coordinate encodings:** `plan_rich_snippet_expansion` parameterizes
  `OffsetEncoding::{Scalar, Utf8, Utf16}`. Supplementary-plane characters and ZWJ emoji
  sequences cause Unicode scalar counts to lag behind `NSString` / `NSTextView` UTF-16
  code units: for `"🧭 $1 → $2."`, scalar offsets are `[2, 5, 6]`, UTF-16 offsets are
  `[3, 6, 7]`, and UTF-8 byte offsets are `[5, 10, 11]`. Exporting `--offsets utf16`
  precomputes native indices once in Rust and emits `stops_utf16` and `exit_utf16` with
  strict bounds guarantees.
- **Visit-order `$0` coalescing:** Checking `stops.values().next_back()` (the last stop
  in numeric visit order) omits a redundant trailing `$0` when the final numbered stop
  already ends at the output boundary (`"$1"`, `"hello ${1:world}"`), preventing a dead
  `Tab` keypress at expansion end while preserving the exit stop on out-of-order
  templates such as `"$2 / $1"` (visiting `2` at `0`, `1` at `3`, and `0` at `3`).
- **Executable contract fixtures:**
  [`fixtures/golden_vectors.json`](https://github.com/bbugyi200/snipstop/blob/main/fixtures/golden_vectors.json)
  (`schema_version: 1`) pins three test suites—`expansion` (including defaults, escapes,
  out-of-order stops, supplementary emoji, and ZWJ sequences), `catalog` (literal
  `#[a__b]`, `scope_violation`, `unguarded_variable`, positional arguments), and
  `session_traces` (`expand_rich`, `apply_edit`, `advance`, `retreat`, `exit`, and
  `cancel` across nested stops and ZWJ emoji)—so Swift and Rust verify identical state
  transitions without sharing a binary.

## VS Code export for LuaSnip

Feeding Neovim `LuaSnip` (`from_vscode.load_standalone`) and VS Code from the same
catalog requires four adjustments in
[`export_vscode_with_options`](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/export.rs)
([Integrations](https://github.com/bbugyi200/snipstop/blob/main/docs/integrations.md)):

- **Per-entry `"scope"` metadata (`--vscode-scope`):** Trims comma-separated language
  names into each entry's `"scope"` field so prose snippets load only in target
  filetypes (for example `markdown,yaml`) rather than leaking globally.
- **Suffix and trigger exclusions (`--exclude`, `--include-suffix`):** Omits
  `match: suffix` triggers such as `--` → `—` by default so editor-native rules stay
  authoritative unless opted in, and filters triggers that rely on editor-specific
  visual selection wrappers or custom priorities.
- **Single-visit repeated tabstops (`to_vscode_snippet_body`):** Keeps the first `$N` /
  `${N:default}` as a VS Code tabstop and turns subsequent occurrences into escaped
  literal text (`"${1:first} / ${1:second} / $1"` becomes `"${1:first} / second / "`),
  bracing a bare stop as `${N}` whenever a flattened repeat starts with an ASCII digit
  (`"$1${1:2}"` → `"${1}2"` rather than `"$12"`).
- **Empty-safe atomic output (`--output`):** Serializes an empty filtered catalog as
  deterministic `{}\n` and writes every `--output` file through a sibling temp file,
  fsync, atomic rename, and parent-directory fsync so live file watchers reload cleanly
  and clear removed snippets without reading partial JSON.

[All topics](../public_repositories.md)
