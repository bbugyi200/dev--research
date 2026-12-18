# Designing a Standalone Composable Snippet Engine (`sigla`)

**Date:** 2026-12-18 · **Scope:** Architecture, naming, scoping, CLI/UX design, consumer integrations (`sase`, `bob-mac-capture`, Neovim), CI, docs, and release automation

---

## Executive Summary

**Verdict: Yes — factoring snippets out of `sase` into a dedicated, general-purpose tool is strongly justified**, provided it is built as an **extraction and generalization of the existing Rust snippet engine in `sase-core`** rather than a rewrite in Python or an OS-level keystroke macro app.

Three independent codebases already prove the need:

1. **`sase` / `sase-core`** already contain **2,557 lines of clean, SASE-agnostic Rust** (`snippet_catalog.rs`, `snippet_session.rs`, `snippet_variables.rs`) powering 124 explicit config snippets and 6 macro-derived snippets, complete with `#[trigger(args)]` composition, tabstop renumbering, Unicode-safe capitalized alias generation, call-graph cycle detection, `#{var}` substitution, and nested stateful tabstop sessions.
2. **`bob-mac-capture`** has already started building a second snippet engine (`CaptureSnippetResolver.swift`, currently hardcoding `--` → `—`), and cannot reuse `sase`'s catalog today.
3. **Neovim (`chezmoi` dotfiles)** maintains a manual LuaSnip mirror (`_snip_utils.lua`) governed by an agent rule requiring manual synchronization with `sase.yml` — a mirror that has already drifted (missing 80+ triggers and carrying conflicting definitions for triggers such as `di` and `rep`).

### Core Recommendation at a Glance

| Dimension | Recommended Decision |
| --- | --- |
| **Name & Repo** | Rename from `snippy` to **`sigla`** (`bbugyi200/sigla`) — Latin plural of *siglum* ("shorthand signs"); zero collision on crates.io, PyPI, Homebrew, or CLI snippet tools (unlike `snippy`, which collides on all four). |
| **Language & Layout** | **Rust workspace**: `sigla-core` (reusable library crate) + `sigla` (fast ~2–5 ms native CLI binary). |
| **Config & Scoping** | Single XDG YAML catalog (`~/.config/sigla/snippets.yml`) with **`snippets:` (global)** + **`scopes:` (`sase`, `bob`, `nvim`, …)** plus optional `include:` and project-local `.sigla.yml`. No static snippets remain in `sase.yml`. |
| **Trigger Grammar** | Support `match: word` (default, `[A-Za-z0-9_]+`) and opt-in `match: suffix` so `--` → `—` lives in the shared catalog instead of a hardcoded Swift exception. |
| **`sase` Integration** | `sase-core` depends on `sigla-core` directly (Cargo + existing PyO3 bridge + `sase_macro_lsp`). SASE loads scope `sase`, layers parameterized `macros:` (`snippet:`) read-only underneath, and routes TUI `gt`/`gT` writes to `sigla-core`. |
| **`bob-mac-capture` Integration** | Warm JSON snapshot (`sigla export --scope bob --format json --offsets utf16`) refreshed on launch and config file change + a ~90-line golden-tested `CaptureSnippetSession` in `CaptureCore` + prose-safe `Tab` guard + calm tabstop pill. Zero subprocesses on keystroke; `< 10 µs` `Tab` latency. |
| **Neovim / Editor Bonus** | `sigla export --format vscode` feeds LuaSnip (`from_vscode`), VS Code, and Zed directly, retiring manual `_snip_utils.lua` duplication. |
| **CI, Docs & Releases** | `justfile` + GitHub Actions (`ubuntu-latest` + `macos-latest`) + `release-plz` + `taiki-e/upload-rust-binary-action` + Homebrew tap + Diátaxis docs with CI-verified CLI docs and `schemars` JSON Schema. |

---

## 1. Critique of the Plan & Justified Adjustments

### 1.1 Is Factoring Snippets Out a Good Idea?

**Yes — and the timing is unusually good.** Extracting a library too early creates premature abstraction overhead, while extracting too late causes divergent implementations to ossify. Right now the codebase sits at the exact inflection point:

- **The engine is already decoupled in spirit.** Inside `sase-core`, `snippet_catalog.rs` (1,099 lines), `snippet_session.rs` (1,242 lines), and `snippet_variables.rs` (216 lines) have only two tiny internal imports (`find_matching_bracket_for_args` and `parse_macro_reference_body` from `editor/macro_args.rs`). Everything else is pure Rust with `serde` and `std::collections`.
- **Two other surfaces already need it.** `bob-mac-capture` explicitly wants the shared catalog, and Neovim's `_snip_utils.lua` is already paying the tax of manual duplication.
- **Sase's config (`sase.yml`) is the wrong home for prose snippets.** Over 100 of the 124 entries in `ace.snippets` are general writing, Markdown, GitHub, and developer-workflow shorthands (`fe`, `iow`, `can`, `cmd`, `cb`, `gh`, `ob`, `td`, `dorr`). Anchoring them inside an agent orchestration tool's config forces non-SASE tools to either parse `sase.yml` (tight coupling) or duplicate them.

### 1.2 Why Not Adopt an Existing Tool (Espanso, Raycast, Alfred, `pet`)?

Before building a standalone repo, it is worth asking whether an off-the-shelf tool solves this better. It does not — for four structural reasons:

1. **OS text expanders break explicit `Tab` + stateful tabstop ergonomics.** Espanso, Raycast Snippets, and Alfred inject synthetic backspaces and keystrokes through macOS Accessibility APIs after auto-expanding prefixed triggers (e.g. `:fe`). They cannot provide explicit `Tab`-on-bare-word expansion (`fe<Tab>`), multi-stop `Tab`/`Shift+Tab` jumping, nested tabstop sessions (`can<Tab>` → `cmd<Tab>` inside `$1` → resume outer `$0`), or native single-step Undo coalescing in `NSTextView`.
2. **Headless Linux, SSH, and `tmux` fail.** Alfred and Raycast are macOS-only; Espanso relies on local display-server input hooks that do not work inside remote SSH/tmux sessions where `sase tui` frequently runs.
3. **Blind keystroke injection collides with `bob-mac-capture`'s grammar and latency model.** Bob Mac Capture relies on sigil aliases (`.` → `@`, `;` → `:`, `x` → close), live `capture-parse` spans, and strict Undo boundaries. An external accessibility daemon rewriting characters behind AppKit's back causes race conditions on the `completion` and `rewrite` lanes.
4. **CLI snippet managers (`pet`, `nap`, `the-way`, `snippy-rs`) solve a different problem.** Those tools store shell commands or clipboard blocks for fuzzy lookup; none provide `#[trigger(args)]` composition with tabstop renumbering, runtime-only capitalized aliases, static call-graph diagnostics, or an embeddable Rust session engine.

### 1.3 Seven Justified Requirement Adjustments

While the core goal of `^snippy` is sound, inspecting all four repositories (`sase`, `sase-core`, `bob-cli`, `bob-mac-capture`, plus dotfiles) surfaces seven concrete adjustments that prevent real defects:

| # | Original Assumption | Recommended Adjustment | Why It Is Justified |
| --- | --- | --- | --- |
| **1** | Name the repo/CLI `bbugyi200/snippy` | Rename to **`bbugyi200/sigla`** (see §2) | `snippy` is already taken on crates.io, PyPI, GitHub (`tseemann/snippy`, `BarbUk/snippy`, `nikhil-pandey/snippy`), and Neovim (`nvim-snippy`), causing install and `$PATH` collisions. |
| **2** | Remove all snippets from `sase.yml`, keeping some "SASE-only" | Put **all** user-authored snippets in `sigla`'s config using **`scopes: { sase: ... }`**; keep SASE's **read-only runtime overlay** for parameterized `macros:` with `snippet:` | Satisfies "no snippets defined in `sase` config" without breaking parameterized macros like `#prs/compare` (`snippet: prs`), while pure-text macro snippets (`bea`, `beau`, `nvim`, `perf`) migrate cleanly to `sigla` global scope. |
| **3** | Reuse SASE's `[A-Za-z0-9_]+` trigger validation unchanged | Add explicit **`match: word \| suffix`** trigger modes (default `word`) | `bob-mac-capture` already relies on `--` → `—` (`CaptureSnippetResolver.swift`). Supporting opt-in `match: suffix` unifies `--` into `sigla` instead of preserving a second hardcoded Swift catalog. |
| **4** | Share templates with `bob-mac-capture` (potentially as flat text) | Ship **full tabstop session support** (`$1`, `$2`, `$0`, nested expansion, `Tab`/`Shift+Tab`) in `bob-mac-capture` | **52 of 124 (42%)** real snippets use `$1`–`$3` tabstops (`can`, `cmd`, `fi`, `cb`, `ctx`, `help`, `tdd`). Without tabstop sessions, nearly half the catalog is unusable in Capture Panel. |
| **5** | Expand any matching word on `Tab` in `bob-mac-capture` | Add a **prose-safe guard** (skip after Bob sigils `@`, `#`, `%`, `^`, `:`, `+`, `~` and inside non-prose `capture-parse` spans) | Prevents `@gh<Tab>` → `@GitHub` or close-token `x<Tab>` from corrupting Bob's capture syntax. |
| **6** | Scope integration strictly to `sase` + `bob-mac-capture` + CLI | Include **`sigla export --format vscode`** in v1 | One tiny exporter eliminates the manual LuaSnip mirror (`_snip_utils.lua`) and gives Neovim/VS Code/Zed users first-class support for almost zero extra complexity. |
| **7** | Port SASE's hardcoded `use_chezmoi` write path directly | Generalize to **`settings.post_write_hook`** (e.g. `chezmoi re-add {path}`) plus optional `chezmoi` helper detection | Keeps a public tool clean and dotfiles-manager agnostic, while updating the live config file immediately so running apps see edits without waiting for `chezmoi apply`. |

---

## 2. Naming Analysis

The task explicitly asks to *"think hard about the name (change it if you feel strongly enough)."*

### Why `snippy` Should Be Changed

Registry and ecosystem checks show **`snippy` is heavily collided across every distribution channel a public tool cares about**:

- **crates.io:** `snippy` is already published (an LLM clipboard/code-gen CLI), and `snippy-rs` is already published (a Rust clipboard snippet manager).
- **PyPI:** `snippy` is already published (`heilaaks/snippy`, a Python notes/snippet CLI).
- **GitHub / Homebrew / Bioconda:** `tseemann/snippy` is a widely cited bioinformatics variant-calling tool (1,000+ stars) shipping a `snippy` binary via Homebrew taps and Bioconda; `BarbUk/snippy` (Linux rofi/fzf snippet manager), `Mateusz2734/snippy` (Go snippet CLI), and `nikhil-pandey/snippy` (Rust snippet CLI) also claim the name.
- **Neovim ecosystem:** `dcampos/nvim-snippy` is a well-known Neovim snippet plugin, inviting immediate confusion for editor users.
- **Connotation:** In plain English, *snippy* means curt or irritable — playful for a personal script, but weaker branding for a polished public tool with documentation and releases.

### Candidate Comparison

| Candidate | Length | Meaning / Resonance | Registry Status (crates.io / PyPI / Homebrew CLI) | Fit with Ecosystem (`sase`, `bob`, `roost`) |
| --- | --- | --- | --- | --- |
| **`sigla`** *(Recommended)* | 5 | Latin plural of *siglum* — shorthand signs and abbreviations used by scribes and typographers. Pronounced `SIG-la`. | **Clear** on crates.io, PyPI, and Homebrew; no competing snippet CLI. | Crisp 5-letter English/Latin craft word, directly parallel to `roost`. Distinctive, searchable, memorable. |
| **`snipx`** | 5 | "Snippet expander" — immediately self-explanatory. | **Clear** on crates.io, PyPI, and Homebrew. | Practical and fast to type, though slightly generic / tech-suffix heavy. |
| **`tenon`** | 5 | Mortise-and-tenon joinery — evokes composable `#[...]` snippets locking together. | **Clear** on crates.io; `tenon-python` exists on PyPI. | Strong craft metaphor like `roost`, though less obviously tied to text/shorthand than `sigla`. |
| `brev` | 4 | From *brevity* / abbreviation. | **Taken** on crates.io and Homebrew (`brevdev/brev-cli`, NVIDIA Brev). | Eliminated by collision. |
| `snib` | 4 | Fastener/latch; rhymes with `snip` + pen `nib`. | Free on crates.io/PyPI, but taken by two active GitHub tools (`zelane/snib` and `snib.sh`). | Eliminated by active CLI collisions. |
| `snippy` | 6 | Original working title. | **Collides everywhere** (crates.io, PyPI, Bioconda/brew, GitHub, Neovim). | Keep only if never publishing to crates.io/Homebrew — strongly advise renaming. |

**Recommendation:** Name the repository **`bbugyi200/sigla`**, the library crate **`sigla-core`**, and the CLI binary **`sigla`**. (All examples below use `sigla` as the concrete name.)

---

## 3. Catalog Audit: Shared vs. SASE-Only Snippets

To decide which snippets should remain SASE-only and how to model that split cleanly, every single entry in the current catalog (**124 `ace.snippets` + 6 macro-derived snippets = 130 entries**, plus `bob-mac-capture`'s 1 existing snippet `--` → `—`) was audited.

### 3.1 Empirical Breakdown of the Existing 131 Snippets

| Bucket | Count | Examples (Representative Triggers) | Should Bob Mac Capture Get Them? | Rationale |
| --- | --- | --- | --- | --- |
| **1. Universal writing, dev & Markdown** | **~66** | `fe`, `fex`, `iow`, `im`, `td`, `tdd`, `can`, `help`, `ctx`, `hard`, `jya`, `gh`, `gha`, `ghr`, `ob`, `chez`, `fm`, `ev`, `h`, `cb`, `cbb`, `cbi`, `cmd`, `cmdd`, `di`, `fi`, `key`, `keys`, `pan`, `tab`, `ss`, `st`, `cout`, `dor`, `dorr`, `fix`, `fixx`, `imp`, `res`, `rctx`, `rep`, `hi`, plus `--` → `—` and pure-text macro snippets `bea`, `beau`, `nvim`, `perf` | **Yes (`global`)** | Equally valuable in SASE prompts, Bob task descriptions/sub-bullets, Neovim Markdown notes, and terminal workflows. |
| **2. SASE domain vocabulary (plain prose)** | **~37** | `ac` ("agent clan"), `ace` ("`sase tui`"), `aif`, `al`, `amp`, `artt`, `as`, `atr`, `atrp` (`#[atr] panel`), `awe`, `axe`, `cmt`, `cs`, `gsn`, `gsna`, `gsnn`, `gta`, `gtu`, `ma`, `mf`, `mrp`, `piw`, `prp`, `sa`, `sac`, `sact`, `sat`, `sc`, `scr`, `scrr` (`#[scrt(research)]`), `scrt`, `sctx`, `smo`, `uw`, `xm`, `xs`, `xsw`, `xw`, `dir`, `tx`, `xp`, `sab` | **Yes (`global`)** | Tasks about SASE are captured constantly in Bob Mac Capture (e.g. `Fix #[atrp] refresh @sase`). These expand to ordinary English/Markdown with no SASE syntax or variables. |
| **3a. `#{project}` variable dependents (direct + transitive)** | **5** | `bd` (`the #{project}-$1 bead`), `epic` (`the #{project}-$1 epic bead`), `s` (`#{project}`), `wb` (`%wait(bead=#{project}-$1)`), **`repic`** (calls `#[epic]`, so it **transitively** requires `#{project}`!) | **No (`scopes.sase`)** | Non-SASE consumers have no SASE project context; expanding them yields literal `#{project}` noise. |
| **3b. SASE `%directive` / `#macro` syntax emitters** | **11** *(1 overlaps 3a)* | `n` (`%i:`), `q` (`%q:`), `qp` (`%q(p=$1)`), `r` (`%q:$1`), `w` (`%w`), `wb`, `rs` (`#research_swarm:: $1`), `rsa`, `repr` (`... #research %m:@xlarge ...`), `work` (`... #plan %m:@xlarge $2`), `saf` (`... #if_so_plan`), `sas` (`... #if_so_plan`) | **No (`scopes.sase`)** | `%` is **Bob's own capture directive sigil** (`%c`, `%f`, `%l`, `%n`, `%o`, `%p`, `%s`, `%t`, `%z`). Expanding `n` → `%i:` or `q` → `%q:` injects invalid Bob syntax! |
| **3c. SASE Jinja workflow boilerplate** | **1** | `forw` (`{% for chat in wait_chats -%}...`) | **No (`scopes.sase`)** | Only meaningful inside SASE workflow/macro templates. |
| **3d. Single-letter Bob-colliding & SASE-prompt-only triggers** | **~5** | **`x`** (`macro`), `rchat`, `rctxp`, `iagree`, host/plugin-specific prompt templates | **No (`scopes.sase`)** | **`x` is Bob Mac Capture's Pomodoro close operator (`x`, `x1`, `x!`).** Keeping `x` in `scopes.sase` prevents accidental expansion into `macro` while closing sessions. |
| **4. Parameterized SASE macros with `snippet:`** | **1** | `prs` (derived from `prs/compare` with typed Jinja inputs `pr_a`, `pr_b`, `task_type`) | **No (SASE runtime overlay)** | Tightly coupled to SASE's macro input schema; best kept as a thin read-only runtime projection inside SASE. |

> **Key discovery from the audit:** Static analysis caught **`repic`** as a *transitive* `#{project}` consumer (its raw template is `Make sure you review #[epic]...`, which contains no `#{` token itself!) and caught **`x`** as a silent collision with Bob's Pomodoro close operator. Both findings directly shape the scoping rules below.

### 3.2 How Scoping Should Work (Clean, General, Statically Checked)

Do **not** split user snippets across `sase.yml` and `snippets.yml`. Instead, store **all** user-authored snippets in `sigla`'s own config with **first-class scopes**:

1. **Two-tier composition model:**
   - **`snippets:` (global)** — loaded by every consumer (`sase`, `bob-mac-capture`, Neovim, CLI default).
   - **`scopes.<name>:`** — loaded only when a consumer requests `--scope <name>` (or multiple scopes `--scope sase,work` in precedence order). Scoped entries overlay global entries, so a scope can both add triggers (`n`, `q`, `epic`, `x`) and safely override a global trigger if ever needed.
2. **Strict downward-only dependency invariant:**
   - A `scopes.sase` snippet **may** call a `global` snippet via `#[...]` (e.g. `repr` calling `#[rep]`) or another `scopes.sase` snippet (e.g. `repic` calling `#[epic]`).
   - A `global` snippet **cannot** call a scoped snippet. `sigla check` rejects this as a `scope_violation` error before any write lands.
3. **Transitive variable tracking (`required_vars`):**
   - `sigla-core` propagates `#{var}` references through `#[...]` composition edges so `repic` automatically reports `required_vars: ["project"]`.
   - `sigla check` warns if any `global` snippet references an undeclared host variable (such as `#{project}`) without a scope restriction — catching accidental leaks even when the variable is hidden behind a `#[...]` call.
4. **Consumer capability filtering (defense in depth):**
   - When a consumer exports or loads a catalog, it can optionally pass `--exclude-unresolved-vars` (or declare which runtime variables it provides, e.g. `--provides-var project` for SASE, none for Bob Mac Capture). Even if a user forgets to move a `#{project}` snippet into `scopes.sase`, Bob Mac Capture stays clean.

---

## 4. Architecture & Technology Choice

### 4.1 Language Decision: Rust Workspace (`sigla-core` + `sigla`)

| Criterion | Rust Workspace *(Recommended)* | Python (`uv` / PyPI) | Go |
| --- | --- | --- | --- |
| **Reuse of existing `sase-core` engine** | **Directly extracts 2,557 lines of tested Rust** (`snippet_catalog.rs`, `snippet_session.rs`, `snippet_variables.rs`). Zero semantic rewrite. | Must reimplement composition, aliasing, cycle detection, and session logic in Python (or create a circular dep on `sase-core`). | Full rewrite of all 2,557 lines. |
| **`sase` & `sase_macro_lsp` integration** | `sase-core` adds a Cargo dependency on `sigla-core` → in-process calls for **both** Python `sase` (via existing PyO3 bridge) and Rust `sase_macro_lsp`. | Python `sase` can import it, but Rust `sase_macro_lsp` cannot without spawning Python. | Neither `sase` nor `sase_macro_lsp` can embed Go cleanly. |
| **`bob-mac-capture` integration** | Single native binary (~2–4 MB), **~2–5 ms startup**, zero runtime/venv needed in GUI `LSUIElement` environment (identical to `bob-cli`). Opens future UniFFI/C-ABI option. | GUI apps lack shell `$PATH`/venv activation; ~50–150 ms Python cold start; brittle across `uv`/Python upgrades. | Fast native binary, but no Cargo reuse with `sase-core`. |
| **Shell / CLI / Neovim startup** | **~2–5 ms** — imperceptible in pipelines, completions, and editor startup. | ~40–120 ms per invocation. | ~3–6 ms. |
| **Release & packaging alignment** | Identical to `bob-cli` and `sase-core`: `release-plz`, `taiki-e/upload-rust-binary-action`, crates.io, `cargo binstall`, Homebrew tap. | PyPI + `uv tool install`, no native standalone binary. | GoReleaser + Homebrew. |

**Conclusion:** Rust is the decisive winner. Because `sase-core` already holds the tested Rust core and `bob-cli` already established Bryan's Rust CI/release/macOS-integration playbook, extracting a Rust workspace produces **one single source of truth across every language in the stack (Rust, Python, Swift, Lua)**.

### 4.2 System Topology & Transport Boundaries

```mermaid
---
title: "How do one core and config serve every consumer?"
accTitle: "Shared snippet core and consumer transports"
accDescr: "One scoped YAML catalog feeds sigla-core, which serves SASE in process via Cargo and PyO3 and backs the sigla CLI for Bob Mac Capture, terminals, and Neovim."
config:
  flowchart:
    rankSpacing: 34
    nodeSpacing: 16
    wrappingWidth: 220
    subGraphTitleMargin:
      top: 6
      bottom: 14
---
flowchart TB
  YAML["`**snippets.yml**<br/>Global + scopes`"]

  subgraph ENGINE["sigla Rust workspace"]
    direction TB
    CORE["`**sigla-core**<br/>Compose, session, check`"]
    CLI["`**sigla CLI**<br/>Manage, expand, export`"]
    CORE -->|"backs"| CLI
  end

  SASE["`**sase + LSP**<br/>scope: sase`"]
  MAC["`**Bob Mac Capture**<br/>scope: bob`"]
  SHELL["`**Terminal**<br/>expand, render`"]
  NVIM["`**Neovim**<br/>VS Code export`"]

  YAML -->|"loads"| CORE
  CORE ==>|"Cargo + PyO3"| SASE
  CLI -->|"warm JSON"| MAC
  CLI -->|"direct CLI"| SHELL
  CLI -.->|"proposed"| NVIM

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3

  class YAML muted
  class CORE,CLI focus
  class SASE,MAC,SHELL,NVIM outcome
  class NVIM proposed
  style ENGINE fill:none,stroke:#3B78C2
```

*Figure 1 — One scoped YAML catalog and Rust engine (`sigla-core`) serve SASE and `sase_macro_lsp` directly in-process via Cargo/PyO3, while the `sigla` CLI feeds Bob Mac Capture via warm JSON snapshots, shells directly, and Neovim/editors via VS Code snippet export.*

### 4.3 Workspace Crate Layout & Key Dependencies

```text
sigla/
├── Cargo.toml                  # Workspace root (edition 2024 or 2021, MSRV pinned)
├── rust-toolchain.toml
├── justfile                    # just check | fix | fmt | test | docs-check | schema
├── crates/
│   ├── sigla-core/             # Pure library: zero TTY/CLI deps
│   │   └── src/
│   │       ├── config.rs       # XDG discovery, layered loading, include globs, schema
│   │       ├── yaml_edit.rs    # Comment- and sort-preserving atomic YAML mutator + SHA-256 guard
│   │       ├── catalog.rs      # Composition (#[...]), aliases, call graph, scope invariants, lints
│   │       ├── session.rs      # plan_snippet_expansion (UTF-8/UTF-16/char), nested tabstop state machine
│   │       ├── variables.rs    # #{var} substitution + transitive required_vars analysis
│   │       ├── lookup.rs       # Exact -> alias -> unique-prefix -> fuzzy "did you mean"
│   │       ├── export.rs       # Versioned JSON wire (schema_version: 1), VS Code .code-snippets, Markdown
│   │       └── migrate.rs      # Importer & scope auto-classifier from legacy sase.yml
│   └── sigla-cli/              # Thin binary (`sigla`)
│       └── src/
│           ├── main.rs         # clap v4 derive tree + completions
│           ├── commands/       # list, show, expand, render, add, edit, rm, mv, check, graph, export, migrate, browse, doctor, init
│           └── render.rs       # Editorial tables, template syntax highlighter, unified diffs, NO_COLOR
├── schemas/
│   └── snippets.schema.json    # Auto-generated via `schemars` for yaml-language-server
├── fixtures/
│   └── golden_vectors.json     # Shared cross-language parity suite (Rust + Python + Swift tests)
├── docs/                       # Diátaxis documentation site
└── .github/workflows/          # ci.yml, release.yml, release-binaries.yml, docs.yml
```

**Dependency discipline:**
- **YAML parsing:** Use **`serde-saphyr`** (pure-Rust, actively maintained YAML 1.2 Serde parser — avoiding the archived `serde_yaml` 0.9 and avoiding YAML 1.1 boolean traps where unquoted `n:`, `on:`, `off:`, `yes:`, `no:` silently turn into booleans!).
- **YAML mutation:** Port SASE's proven line-aware, comment-preserving, sort-preserving block-scalar writer (`snippet_config_yaml.py`) into `sigla-core/src/yaml_edit.rs`, adding automatic quoting for YAML 1.1 reserved keys (`"no"`, `"yes"`, `"on"`, `"off"`, `"true"`, `"false"`, `"null"`) and punctuation triggers (`"--"`).
- **CLI & visuals:** `clap` + `clap_complete`, `owo-colors` / `anstyle`, `similar` (colored unified diffs), `schemars` (JSON Schema), `arboard` (optional `--copy` clipboard), and optional `ratatui` (behind a `tui` feature flag, default-on, for `sigla browse`).

---

## 5. Configuration & Template Language Design

### 5.1 Config Path & Layering

Consistent with `sase` (`~/.config/sase/sase.yml`) and `bob` (`~/.config/bob/config.yml`), `sigla` follows XDG on **both Linux and macOS** (so dotfiles managed by chezmoi share identical paths across platforms):

1. Explicit override: `--config <PATH>` or `$SIGLA_CONFIG`
2. Primary user file: `${XDG_CONFIG_HOME:-~/.config}/sigla/snippets.yml`
3. Optional sibling scope files (auto-discovered if present): `${XDG_CONFIG_HOME:-~/.config}/sigla/scopes/<scope>.yml`
4. Optional `include:` globs declared in `snippets.yml` (e.g. `extra/*.yml`)
5. Optional project-local overlay: `.sigla.yml` in the current project root (loaded only when `--project-dir` or `settings.project_config: true` is enabled, so untrusted cloned repos cannot silently hijack global triggers!)

> **Security & reliability detail:** Making project-local `.sigla.yml` opt-in (or requiring a trusted root) ensures a random cloned GitHub repository cannot shadow `fe<Tab>` or `cmd<Tab>` unexpectedly.

### 5.2 Ergonomic YAML Schema (Terse by Default, Rich When Needed)

95% of entries stay single-line or `|-` strings with zero boilerplate. Entries that need metadata (non-word matching, descriptions, alias opt-out, tags) expand smoothly into a mapping:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/bbugyi200/sigla/main/schemas/snippets.schema.json
schema_version: 1

settings:
  capitalize_aliases: true
  # Optional dotfiles sync hook run after atomic writes (omitted by default):
  # post_write_hook: "chezmoi re-add {path}"

# Global snippets — available in every consumer (sase, bob-mac-capture, nvim, CLI)
snippets:
  "--":
    body: "—"
    match: suffix
    capitalize: false
    description: "Em dash"
  can: "Can you $1?"
  cb: |-
    ```$1
    $2
    ```
  cmd: "the `$1` command"
  fe: "for example"
  gh: "GitHub"
  gta: 'the "${1:CLs}" tab in sase''s TUI'
  scrr: "#[scrt(research)]"
  scrt: "the $1 sidecar repo"

# Scoped snippets — loaded only when a consumer requests that scope
scopes:
  sase:
    bd: "the #{project}-$1 bead"
    epic: "the #{project}-$1 epic bead"
    n: "%i:"
    q: "%q:"
    qp: "%q(p=$1)"
    r: "%q:$1"
    repic: |-
      Make sure you review #[epic] for related work first and leave notes on the appropriate epic/phase bead(s) if necessary.
    rs: "#research_swarm:: $1"
    s: "#{project}"
    w: "%w"
    wb: "%wait(bead=#{project}-$1)"
    x: "macro"

  bob:
    # Optional Bob-specific shorthands; automatically inherits all global snippets
```

### 5.3 Template Grammar: Preserving 100% of SASE Semantics + Two High-Leverage Additions

1. **Tabstops (`$1`, `$2`, …, `$0`)** — preserved identically from `snippet_session.rs`: sorted numerically with `$0` last (implicit trailing `$0` if omitted), `\$` literal escape, continuation-line auto-indentation.
2. **Default placeholder text (`${1:default}`)** *(justified addition)* — standard TextMate/VS Code/LSP syntax. When jumping to `${1:CLs}`, the editor pre-fills `CLs` selected so typing overwrites it immediately and pressing `Tab` accepts it. Backwards-compatible with bare `$1`, and maps 1:1 to VS Code/LuaSnip exports!
3. **Snippet composition (`#[trigger]`, `#[trigger(a, b)]`, `#[trigger:a]`)** — preserved identically from `snippet_catalog.rs`, with automatic tabstop renumbering, cycle detection, and backlink indexing.
4. **Runtime-only capitalized aliases** — `foo` → `Foo` (uppercasing only the first Unicode scalar of trigger and resolved template; explicit `Foo` always wins; skipped for `match: suffix`, `capitalize: false`, or non-cased leading characters).
5. **Runtime variables (`#{name}`)** — preserved identically from `snippet_variables.rs`: unknown names pass through verbatim (safe for Ruby/Elixir strings), `$` in substituted values is escaped so values never forge tabstops. Optional lazy built-in variables (`#{date}`, `#{time}`) are only evaluated when a consumer enables them and the expanded snippet actually references them (never touching the system clipboard on catalog load).
6. **Note on mirrored tabstops (repeated `$1`)**: Today `snippet_catalog.rs` preserves repeated `$1` during composition while `snippet_session.rs` creates only one cursor stop at the first occurrence. Keep single-stop semantics in v1 for parity and simplicity; track synchronized multi-range mirrors as a clean v1.1 enhancement once Swift and Textual consumers both support linked edit ranges.

---

## 6. Consumer Integration Designs

### 6.1 Bob Mac Capture (`bobs-org/bob-mac-capture`)

Bob Mac Capture imposes **two non-negotiable architectural invariants** documented in `bob-cli/sase/memory/decisions/`:
- **`mac-capture-is-a-thin-client`**: Never duplicate grammar or catalog composition logic in Swift.
- **`capture-keystrokes-have-latency-budgets`**: Mac p95 budgets are strict (hotkey-to-panel ≤ 60 ms, keystroke ≤ 50 ms, local filter ≤ 16 ms; zero unbounded per-keystroke spawns).

Additionally, **`NSString` / `NSTextView` measures `NSRange` in UTF-16 code units**, whereas Rust `snippet_session.rs` uses Unicode scalar offsets and `bob-cli` uses UTF-8 byte offsets. Ignoring this would silently misplace cursors after any emoji or supplementary-plane character!

#### Transport Trade-off Analysis

| Transport Option | `Tab` / Typing Latency | Thin-Client Fidelity | Build & CI Impact on `bob-mac-capture` | Verdict |
| --- | --- | --- | --- | --- |
| **A. Subprocess per `Tab` & per keystroke** | Poor (5–15 ms × every character during active session; race conditions on fast typing) | 100% | None | **Reject** — violates keystroke latency & lane budgets. |
| **B. Persistent NDJSON stdio worker (`sigla serve`)** | Fast (~0.1–0.5 ms), but risky synchronous main-thread pipe I/O in AppKit `keyDown` | 100% | Low (process lifecycle + crash recovery) | **Avoid for v1** — main-thread pipe stalls risk freezing typing. |
| **C. Warm JSON export (`sigla export --scope bob --format json --offsets utf16`) + ~90-line golden-tested `CaptureSnippetSession` in `CaptureCore`** *(Recommended)* | **`< 10 µs` synchronous in-memory**; zero subprocess on keystroke! | **99%**: `sigla` owns 100% of YAML parsing, scoping, composition, aliases, variable filtering, and UTF-16 offset planning; Swift owns only trivial integer offset arithmetic verified against `sigla`'s shared `golden_vectors.json` | **Zero** — `Package.swift` stays 100% pure Swift; `just portable-check` on Linux works unchanged | **Best v1 choice.** Matches `capture-targets` warm-snapshot pattern already used in `bob-mac-capture`. |
| **D. Linked Rust `staticlib` / XCFramework (UniFFI)** | `< 5 µs` synchronous in-memory | 100% | High — requires cross-compiled `aarch64-apple-darwin` + Linux libraries in `Package.swift` and CI | **Clean v2 upgrade path** if session features grow mirrored ranges or transforms. |

#### Exact `bob-mac-capture` Integration Plan

1. **Binary resolution (`SiglaExecutableResolver.swift`)**: Mirror `BobExecutableResolver.swift` (check explicit Settings override → `~/.cargo/bin/sigla`, `~/bin/sigla`, `/opt/homebrew/bin/sigla`, `/usr/local/bin/sigla` without a login shell). **Graceful degradation:** if `sigla` is absent on a user's Mac, `bob-mac-capture` silently falls back to the built-in `--` → `—` entry with zero error banners.
2. **Warm snapshot & file watching (`SiglaCatalogStore`)**:
   - On app launch, Recheck, and whenever `~/.config/sigla/` changes (via `DispatchSourceFileSystemObject` / FSEvents), run `sigla export --scope bob --format json --offsets utf16` on a dedicated non-cancelling background lane (~3–5 ms, ~20 KB JSON).
   - Wire payload includes `schema_version: 1`, `content_hash`, and per-trigger `{ trigger, match, text, tabstop_offsets, default_ranges, description, scope, alias_of }` — already composed, already aliased, already UTF-16 offset-calculated!
3. **Prose-safe `Tab` dispatch & collision guard:**

```mermaid
---
title: "How should Tab dispatch in Bob Mac Capture?"
accTitle: "Tab key dispatch chain in Bob Mac Capture"
accDescr: "Menus and type leads win first; prose-safe snippets expand next, even nested inside active sessions; remaining tabstops advance before bullet indentation and focus traversal."
config:
  flowchart:
    rankSpacing: 10
    nodeSpacing: 14
    wrappingWidth: 200
---
flowchart TD
  Q1{{"`**Menu open?**`"}}
  Q2{{"`**Type lead?**`"}}
  Q3{{"`**Prose snippet?**`"}}
  Q4{{"`**Active stops?**`"}}
  Q5{{"`**Bullet row?**`"}}

  A1["`**Accept menu**<br/>Picker wins`"]
  A2["`**Apply lead**<br/>Type assist`"]
  A3["`**Expand snippet**<br/>Nests if inside`"]
  A4["`**Next tabstop**<br/>Ends past $0`"]
  A5["`**Indent bullet**<br/>Two spaces`"]
  A6["`**Next control**<br/>AppKit Tab`"]

  Q1 -->|Yes| A1
  Q1 -->|No| Q2
  Q2 -->|Yes| A2
  Q2 -->|No| Q3
  Q3 -->|Yes| A3
  Q3 -->|No| Q4
  Q4 -->|Yes| A4
  Q4 -->|No| Q5
  Q5 -->|Yes| A5
  Q5 -->|No| A6

  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24

  class Q1,Q2,Q3,Q4,Q5 decision
  class A3,A4 focus
  class A1,A2,A5,A6 outcome
```

*Figure 2 — Ordered `Tab` dispatch in Bob Mac Capture preserves completion menus and type leads first, expands prose-guarded snippets ahead of tabstop advancement (supporting nesting), advances active stops before bullet indentation, and leaves AppKit focus traversal as the final fallback.*

   - **`Shift-Tab` order:** Active menu/picker → retreat active snippet tabstop (consuming at stop 0 so focus does not accidentally escape the editor) → outdent continuation bullet → reverse focus traversal.
   - **Prose-safe guard for `match: word` triggers:** Decline expansion if (a) the character immediately before the word is a Bob syntax sigil (`@`, `#`, `%`, `^`, `:`, `+`, `~`, `=`, `[`, `(`) OR (b) the latest matching `capture-parse` places the caret inside a non-prose span (`route`, `task_type`, `directive`, `pomodoro_close`, `pomodoro_start`, `wikilink_*`, `block_id`). `match: suffix` triggers (`--`) keep their existing behavior (expanding `--` → `—` in prose, while `Return` still commits a `--` Pomodoro shift).
   - **Native AppKit polish ("intuitive, reliable, beautiful"):**
     - Wrap every snippet expansion in `textView.breakUndoCoalescing()` around `insertText(_:replacementRange:)` so `⌘Z` cleanly restores the exact typed trigger in one step.
     - Remap active tabstop offsets in `NSTextViewDelegate`'s text-change hook (`shouldChangeTextIn` / `didChangeText`), clearing the session automatically if the caret moves outside the active span, on `Discard`/`Stash`, or on panel hide (so `Escape` keeps its fast hide-panel muscle memory without getting trapped by an invisible tabstop!).
     - **Calm visual cue:** While a snippet session has remaining stops, show a compact, non-reflowing capsule in the capture footer (`⇥ 1/3 · tab next · ⇧tab prev`) matching Bob Mac Capture's existing capsule aesthetic.
     - **Optional in-panel discovery (`Ctrl-G T`):** Bob Mac Capture already uses `Ctrl-G` as a one-key leader (`Ctrl-G U` toggles line case). Adding `Ctrl-G T` (mirroring SASE's `gT`!) opens a fast local fuzzy Snippet Finder card over the warm snapshot — search triggers/bodies in `< 5 ms`, press `Return` to insert and enter the tabstop session, zero conflict with `Ctrl-T` (Saved Templates) or `Ctrl-S` (Stash)!

### 6.2 SASE (`sase-org/sase`, `sase-core`, `sase_macro_lsp`)

Because `sigla-core` is extracted directly from `sase-core`, SASE's migration is remarkably clean:

1. **`sase-core` delegates to `sigla-core`:** Delete the duplicated internal implementations in `snippet_catalog.rs`, `snippet_session.rs`, and `snippet_variables.rs`; re-export and wrap `sigla-core` types behind the existing PyO3 contract (`sase_core_py`) and `sase_macro_lsp`. Zero Python API breakage in `prompt_text_area.py` (`_snippets.py`)!
2. **Catalog loading in SASE:**
   - SASE calls `sigla-core` with `scopes: ["sase"]` (plus optional project-local `.sigla.yml` if present in the project root).
   - SASE layers its own **read-only macro-derived snippets** (`macros:` with `snippet:`) **underneath** the `sigla` catalog — identical to today's precedence where user config beats macro-derived entries!
   - `sase` passes `variables: {"project": resolved_project_name}` at expansion time — identical to today.
3. **Removing snippets from `sase.yml`:**
   - Remove `ace.snippets` and `ace.snippet_config_path` from `sase`'s schema and `default_config.yml`.
   - Ship a short grace check in `sase doctor` (and startup warning): if legacy `ace.snippets` keys are still found in `sase.yml`, print an actionable one-liner: `Run 'sigla migrate --from-sase ~/.config/sase/sase.yml' to move snippets to ~/.config/sigla/snippets.yml`.
4. **SASE TUI (`gt`, `gT`, `gX`) and `sase snippet` CLI:**
   - Keep `sase tui`'s beloved inline authoring UX (`gt` snippet target pane, `gT` Snippets panel, `gX` save panel), simply pointing their read/write destination at `sigla`'s config (`~/.config/sigla/snippets.yml`, with scope selector `global` vs `sase`) via `sigla-core`'s atomic YAML mutator!
   - For `sase snippet` CLI: either deprecate write subcommands (`add`/`delete`) with a redirect message to `sigla` while keeping `sase snippet list/show` as a SASE-contextual inspector (showing `sigla` + SASE macro-derived entries together), or delegate cleanly so muscle memory never breaks abruptly.

### 6.3 Neovim & External Editors (Bonus Win)

Today `dot_config/sase/AGENTS.md` forces manual duplication between `sase.yml` and Neovim's `_snip_utils.lua`. With `sigla export --format vscode`:
- Running `sigla export --format vscode -o ~/.config/nvim/snippets/sigla.code-snippets` (or loading `sigla export --format json` via a ~15-line LuaSnip helper on startup) feeds LuaSnip natively via `require("luasnip.loaders.from_vscode")`.
- Dynamic Lua-only snippets (`dN`, `tN`, `${VISUAL}` wrappers) stay in LuaSnip, while all ~100+ prose/dev snippets come straight from `sigla` with zero drift.
- Meanwhile, `sase_macro_lsp` uses `sigla-core` directly in Rust, so external editors writing SASE prompts stay 100% consistent with `sase tui`.

---

## 7. Standalone CLI & Terminal UX ("Intuitive, Reliable, Beautiful")

### 7.1 Complete Command Surface

Every command supports `--json` (or `-f json`) for scripting, respects `NO_COLOR` / non-TTY pipes, and uses exact → alias → unique-prefix trigger lookup with fuzzy `"did you mean"` recovery.

| Command | Aliases | Purpose & Key Flags |
| --- | --- | --- |
| **`sigla`** *(bare)* | `ls`, `list` | Lists snippets (defaulting to `list`, safe for scripts). |
| **`sigla list [PATTERN]`** | `ls` | Filter triggers/aliases (`-d/--definitions` searches bodies too); `-s/--scope <all\|global\|NAME>`; `--only-scope`; `-f table\|compact\|names\|json\|yaml`. |
| **`sigla show <TRIGGER>`** | `get` | Rich inspector: raw template, composed expansion, optional `--var k=v` preview, aliases, `required_vars`, `CALLS` / `CALLED BY` graph, source stack, diagnostics. `-f rich\|raw\|composed\|markdown\|json`. |
| **`sigla expand <TRIGGER> [ARGS...]`** | `x` | Expand one trigger with positional args (`$1`, `$2`, …), `--var KEY=VAL`, `-s/--scope`, `-i/--interactive` (prompts for missing tabstops in TTY), `-c/--copy` (copies to clipboard), or `--plan --offsets utf8\|utf16\|chars` (structured expansion plan JSON). |
| **`sigla render [FILE]`** | `r` | Read stdin or a file and expand inline `#[trigger]` / `#[trigger(args)]` calls — turns `sigla` into a clean Unix text filter for shell scripts, templates, and commit messages. |
| **`sigla add <TRIGGER> [TEMPLATE]`** | `new`, `set` | Add or update a snippet (`-` / `--stdin` for multi-line; omit `TEMPLATE` to open `$EDITOR`). Flags: `-s/--scope`, `-d/--description`, `--match word\|suffix`, `-F/--force`, `-n/--dry-run` (colored unified diff). |
| **`sigla edit <TRIGGER>`** | `e` | Open the snippet body in `$EDITOR` (or `--in-place` at exact YAML line), validate on exit (re-prompting on error so edits are never lost), preview diff, write atomically. |
| **`sigla rm <TRIGGER>`** | `delete`, `del` | Remove a trigger safely: refuses if other snippets have inbound backlinks unless `--force`, prints a copy-pasteable restore command, shows any revealed lower-layer definition. |
| **`sigla mv <OLD> <NEW>`** | `rename` | **Rename a trigger OR move it across scopes (`--to-scope sase\|global`)**, automatically rewriting all inbound `#[old]` and `#[Old]` call sites with a multi-site `--dry-run` diff preview! |
| **`sigla check`** | `lint` | Static validator (exit 0 clean / 1 errors): invalid triggers, YAML errors, missing targets, cycles, **scope violations**, unguarded `#{var}` in global scope, duplicate/shadowed triggers (`--strict` for duplicate bodies). Ideal for dotfiles pre-commit & CI. |
| **`sigla graph [TRIGGER]`** | — | Visualize the `#[...]` composition DAG as an ASCII tree, `--format mermaid`, `--format dot`, or `--format json`. |
| **`sigla export`** | — | Machine export: `--scope <NAME>`, `--format json\|vscode\|markdown`, `--offsets utf8\|utf16\|chars`, `--exclude-unresolved-vars`, `--output <PATH>`. |
| **`sigla browse`** | `ui` | Interactive fuzzy finder & split preview TUI (`ratatui`): filter triggers/bodies, inspect raw/composed/relations, `Enter` copies expanded text, `e` edits in `$EDITOR`. |
| **`sigla migrate --from-sase <PATH>`** | — | Reads `ace.snippets` (and optional pure-text `macros` with `snippet: true`), auto-classifies `global` vs `scopes.sase` (including transitive `#{project}` callers!), prints a review table & diff, and writes `snippets.yml` atomically. |
| **`sigla init` / `doctor` / `completions`** | — | Starter config bootstrap, environment & integration health check (verifying config, chezmoi hook, `sase`, `bob-mac-capture`, shell completions), and `clap_complete` scripts for bash/zsh/fish. |

### 7.2 Visual Craft: What "Beautiful" Looks Like in the Terminal

Rather than heavy ASCII grid boxes or raw unstyled strings, `sigla` uses an **editorial hairline layout** with **semantic template syntax highlighting** shared across `list`, `show`, `check`, and `browse`:

- **Semantic palette** (adapts cleanly to dark/light terminals via ANSI 16/256 + degrades gracefully under `NO_COLOR`):
  - Triggers (`⇥ repic`): bold accent
  - Scope badges (`global` dim gray, `sase` violet, `bob` teal)
  - Tabstops (`$1`, `${1:CLs}`, `$0`): warm gold/amber
  - Composition calls (`#[epic]`): cyan
  - Runtime variables (`#{project}`): magenta
  - Line breaks inside compact previews: subtle `↵`

```text
$ sigla list --scope sase epic

  TRIGGER   SCOPE   CALLS   REFS   TEMPLATE
  ──────────────────────────────────────────────────────────────────────────────
  epic      sase    —       ← 1    the #{project}-$1 epic bead
  repic     sase    → epic  —      Make sure you review #[epic] for related…

  2 snippets (of 124) · scope: sase · 0 issues
```

```text
$ sigla show repic --scope sase --var project=sase

  ⇥ repic                                            sase · word · writable
  ──────────────────────────────────────────────────────────────────────────
  Aliases    Repic
  Variables  project (via epic)
  Source     ~/.config/sigla/snippets.yml:142

  RAW
    Make sure you review #[epic] for related work first and leave notes on
    the appropriate epic/phase bead(s) if necessary.

  COMPOSED
    Make sure you review the #{project}-$1 epic bead for related work first
    and leave notes on the appropriate epic/phase bead(s) if necessary.$0

  PREVIEW (project=sase)
    Make sure you review the sase-▌ epic bead for related work first and
    leave notes on the appropriate epic/phase bead(s) if necessary.

  CALLS         1  epic   resolved
  CALLED BY     —
```

### 7.3 Reliability Guarantees

Every mutating operation (`add`, `edit`, `rm`, `mv`, `migrate`) enforces five invariants:

1. **Pre-write full-catalog validation** — a write that introduces a cycle, invalid trigger, or scope violation is rejected *before* any file is touched.
2. **Comment- and sort-preserving minimal edits** — hand-written comments, blank-line rhythm, and `# keep-sorted` blocks survive mutations intact; YAML 1.1 reserved keys (`on`, `off`, `yes`, `no`, `n`) and punctuation keys (`--`) are safely quoted.
3. **Atomic file replacement + SHA-256 stale-write guard** — writes go to a sibling temp file, preserve file mode, `fsync` file + parent directory, verify expected SHA-256 digest before `rename`, and abort cleanly on concurrent edits.
4. **Backlink safety** — `rm` refuses to silently orphan callers (`repic` calling `#[epic]`) unless `--force` is passed, and `mv` rewrites every call site atomically in the same transaction.
5. **Cross-language golden vectors** — `fixtures/golden_vectors.json` defines canonical inputs and outputs for composition, Unicode alias generation, UTF-8/UTF-16/char expansion planning, and nested tabstop sessions; Rust (`sigla-core`), Python (`sase`), and Swift (`bob-mac-capture`) CI suites all run against the exact same fixture file.

---

## 8. Repository Craft: Documentation, CI, and Release Automation

### 8.1 Documentation Architecture

Organize `docs/` using the **Diátaxis** framework and publish via GitHub Pages (using Zensical / MkDocs Material, matching modern static docs setups, plus an `llms.txt` index):

1. **Tutorials:** *Quickstart* (install, `sigla init`, first 3 snippets, expand in terminal & apps).
2. **How-To Guides:** *Migrating from `sase`*, *Connecting Bob Mac Capture*, *Connecting Neovim (LuaSnip) & VS Code*, *Organizing Scopes*, *Syncing Across Machines with Chezmoi*.
3. **Reference:** *Template Syntax & Composition*, *Configuration Schema* (linked to auto-generated `schemas/snippets.schema.json`), *CLI Reference* (**auto-generated from `clap`**, with a CI drift check so docs never go stale), *JSON Wire Protocol (`schema_version: 1`)*.
4. **Explanation:** *Why Explicit Tab Expansion Beats OS Keystroke Injectors*, *Scope Invariants & Call-Graph Safety*, *UTF-16 / Char / UTF-8 Offset Contracts*.

Keep the root `README.md` crisp and visual: a 10-second pitch, a clean terminal showcase (generated via `vhs` or deterministic SVG capture), quick install commands (`brew`, `cargo binstall`, GitHub Releases), and direct links into the docs.

### 8.2 CI Pipeline (`justfile` + GitHub Actions)

- **Default branch:** `main` from day 1.
- **Canonical local gate (`just check`):**
  1. `cargo fmt --all -- --check`
  2. `cargo clippy --workspace --all-targets -- -D warnings`
  3. `cargo test --workspace --no-fail-fast` (unit, integration, snapshot tests via `insta`, golden vectors, atomic-write & conflict tests)
  4. `just docs-check` (verifies generated CLI reference and `schemas/snippets.schema.json` have zero uncommitted diff, plus markdown link checks)
- **GitHub Actions (`ci.yml`):** Runs on `push` to `main` and all PRs across **`ubuntu-latest` and `macos-latest`** with pinned action SHAs, `Swatinem/rust-cache`, MSRV verification, and `cargo-deny` (license + advisory audit).

### 8.3 Release Automation

Follow the exact battle-tested release pattern proven in `bob-cli` and `sase-core`:

1. **Conventional Commits + `release-plz` (`release.yml`):** Automatically opens and updates a Release PR bumping workspace crate versions, updating `CHANGELOG.md`, publishing `sigla-core` + `sigla` to **crates.io**, and tagging `vX.Y.Z` + creating the GitHub Release on merge.
2. **Cross-platform prebuilt binaries (`release-binaries.yml`):** Triggered by the release tag via `taiki-e/upload-rust-binary-action` (or `cargo-dist`), building and uploading tarballs + SHA-256 checksums for:
   - `aarch64-apple-darwin` (Apple Silicon Mac)
   - `x86_64-apple-darwin` (Intel Mac)
   - `x86_64-unknown-linux-gnu` (Linux x86_64)
   - `aarch64-unknown-linux-gnu` (Linux ARM64)
3. **One-line installs everywhere:**
   - **Homebrew tap** (`bbugyi200/homebrew-tap` auto-updated by the release workflow): `brew install bbugyi200/tap/sigla`
   - **Cargo / Binstall** (`[package.metadata.binstall]` in `Cargo.toml`): `cargo binstall sigla` or `cargo install sigla`
   - **Shell completions & man pages** bundled directly inside the release tarball and Homebrew formula!

---

## 9. Recommended Solution & Phased Roadmap

### Final Recommendation

Create a public Rust repository **`bbugyi200/sigla`** (default branch `main`) containing **`sigla-core`** and **`sigla`**, extracted directly from `sase-core`'s battle-tested Rust snippet engine, backed by a single scoped XDG YAML catalog (`~/.config/sigla/snippets.yml`) with `global` + named `scopes:` (`sase`, `bob`, …).

This delivers:
- **Zero duplicated semantics** across `sase`, `sase_macro_lsp`, `bob-mac-capture`, Neovim, and the terminal.
- **Full tabstop sessions and prose safety** inside `bob-mac-capture` at `< 10 µs` keystroke latency without breaking `bob-mac-capture`'s pure-Swift Linux `just portable-check`.
- **Clean separation of SASE-only triggers** (~22 entries, including transitive `#{project}` callers and `x`) via statically linted scopes, while sharing the ~103 universal writing and domain-vocabulary snippets across every app.
- **A fast, beautiful standalone CLI** (`list`, `show`, `expand`, `render`, `add`, `edit`, `rm`, `mv`, `check`, `graph`, `export`, `browse`, `migrate`, `doctor`) with first-class CI, docs, JSON Schema, and `release-plz` automation.

### Phased Execution Plan

1. **Phase 1 — Extract & Ship `bbugyi200/sigla` v0.1.0:**
   - Extract `snippet_catalog.rs`, `snippet_session.rs`, `snippet_variables.rs` from `sase-core` into `sigla-core`.
   - Add scoped YAML loading (`serde-saphyr`), `match: word | suffix`, `${1:default}` parsing, UTF-16 offset planning, comment-preserving atomic `yaml_edit.rs`, `check` (including scope & transitive-variable lints), `export` (`json` + `vscode`), and `migrate --from-sase`.
   - Build the `sigla` CLI with syntax-highlighted output, `fixtures/golden_vectors.json`, `schemas/snippets.schema.json`, Diátaxis docs, `justfile`, CI (`ubuntu-latest` + `macos-latest`), and `release-plz` + binary release automation.
2. **Phase 2 — Migrate Catalog & Rewire `sase` / `sase-core`:**
   - Run `sigla migrate --from-sase ~/.config/sase/sase.yml` in dotfiles to produce `~/.config/sigla/snippets.yml` (verifying the ~103 `global` vs ~22 `scopes.sase` split with `sigla check`).
   - Replace `sase-core`'s internal snippet modules with a Cargo dependency on `sigla-core`.
   - Update `sase` to read from `sigla` (`scope: sase`), keep the read-only macro-derived overlay underneath, point `gt`/`gT`/`gX` writes to `sigla-core`, and remove `ace.snippets` / `ace.snippet_config_path` from `sase.yml` (leaving a `sase doctor` migration notice during transition).
3. **Phase 3 — Integrate `bob-mac-capture`:**
   - Add `SiglaExecutableResolver`, `SiglaCatalogStore` (warm `sigla export --scope bob --format json --offsets utf16` + directory watcher + graceful fallback to `--` → `—`), and `CaptureSnippetSession` in `CaptureCore` verified against `golden_vectors.json`.
   - Wire prose-safe `Tab` / `Shift-Tab` dispatch, native single-step Undo, and the calm footer tabstop pill (`⇥ 1/3 · tab next · ⇧tab prev`).
   - Add the optional `Ctrl-G T` local Snippet Finder card.
4. **Phase 4 — Retire Neovim Manual Mirror & Add Interactive Polish:**
   - Wire `sigla export --format vscode` (or JSON loader) into Neovim's LuaSnip config, delete duplicated static entries from `_snip_utils.lua`, and retire the manual sync instruction in `dot_config/sase/AGENTS.md`.
   - Ship `sigla browse` (`ratatui` fuzzy browser) and evaluate mirrored tabstops / optional UniFFI bindings if future native consumers need richer in-session transforms.
