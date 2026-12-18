# Snipstop: one composable snippet engine for SASE, Bob Mac Capture, and the terminal

> **Research query:** Lead an intuitive, reliable, and beautiful design for the `^snippy` task in `~/bob/dev.md` and determine the best way to implement it. Critique the plan overall—whether it is a good idea and whether a different approach would be better—clearly call out justified requirement adjustments, and recommend a concrete solution.

![Snipstop shared snippet engine architecture, scoping, and rollout overview](snipstop_shared_snippet_engine_infographic.png)

## Bottom line

**Build it** — extracted directly from the existing pure-Rust snippet core in `sase-core`, published in a new public repository **`bbugyi200/snipstop`** (library crate **`snipstop-core`**, CLI binary **`snipstop`**), and backed by a single XDG YAML catalog (`~/.config/snipstop/snippets.yml`) with **`snippets:` (global)** and **`scopes:` (`sase`, `capture`, …)**.

All three researchers independently reached **build** and converged on the central architectural cut: **extract `sase-core`'s 2,557-line Rust engine rather than rewriting in Python or Swift, and never spawn a subprocess on a keystroke**. They disagreed on nine design calls — the public name, YAML vs. TOML, how scoping separates SASE-only triggers from multiline fences, whether macro `snippet:` projections move or stay, direct `Tab` vs. picker-first expansion in Bob Mac Capture, `--` → `—` handling, C-ABI FFI vs. a warm UTF-16 JSON snapshot, `Escape` behavior during an active session, and `${1:default}` placeholder syntax. [§ Disagreements and lead calls](#disagreements-and-the-calls-made) resolves each with primary code and parser evidence.

*Lead consolidation of three independent reports (`__cdx`, `__grk`, `__gem`, in this directory) plus primary verification against the live catalog and target repositories, 2026-12-18. Components marked **proposed** do not exist today.*

### The recommended solution in one paragraph

Create **`bbugyi200/snipstop`** (`main` default branch, MSRV `1.89` matching `sase-core`) as a [two-crate Rust workspace](#rust-workspace-and-crate-boundaries): **`snipstop-core`** (config loading, comment-preserving atomic YAML edits, `#[trigger(args)]` composition, capitalized alias generation, call-graph and scope lints, UTF-8/UTF-16/scalar expansion planning, and the nested tabstop state machine) and **`snipstop`** (a ~3 ms native CLI for `list`, `show`, `expand`, `render`, `add`, `edit`, `rm`, `mv`, `check`, `graph`, `export`, `migrate`, `init`, `doctor`, and `completions`). Move all 124 explicit `ace.snippets` entries, 5 zero-input prose `macros:` (`bea`, `beau`, `nvim`, `perf`, `rchat`), and Capture's `--` → `—` rule into `~/.config/snipstop/snippets.yml`: **[107 global entries](#complete-migration-partition-of-the-live-131-trigger-corpus)** and **23 `scopes.sase` entries**, leaving only parameterized Jinja macros (`prs/compare` → `prs`) in SASE's read-only runtime macro overlay and removing `ace.snippets` / `ace.snippet_config_path` from `sase.yml`. `sase-core` depends on `snipstop-core` directly in Rust so Python `sase`, the native Rust catalog loader, and `sase_macro_lsp` [share one reader and writer](#figure-sase-reader-cutover). `bob-mac-capture` stays 100% pure Swift (`just portable-check` intact on Linux): it refreshes a [warm UTF-16 JSON snapshot](#versioned-warm-snapshot-json) (`snipstop export --profile capture --format json --offsets utf16`, **105 single-line triggers / 209 spellings**) off the main thread at launch and on file change, expands prose-guarded triggers on `Tab` in `< 10 µs` with single-step `⌘Z` Undo and full `$1`/`$2`/`$0` tabstop navigation, shows a calm footer pill (`⇥ 1/2`), offers **`Ctrl-G S`** as a searchable **Insert Snippet…** card, and [degrades gracefully to built-in `--` → `—`](#figure-capture-refresh-fallbacks) when `snipstop` is absent. Finally, [`snipstop export --format vscode`](#standalone-snipstop-cli-and-neovim-integration) feeds Neovim (`LuaSnip`) and VS Code directly, retiring the drifted manual LuaSnip mirror.

![How do one snippet catalog and engine serve every host?](snipstop_shared_snippet_engine__final.architecture.png)

*Figure 1. Solid arrows show runtime data paths; the thick arrow is the primary catalog load, and dashed boxes/arrows mark proposed components or optional layers. `snipstop-core` serves SASE in process while `snipstop export` supplies a precomputed UTF-16 snapshot to Bob Mac Capture and VS Code snippets to Neovim. (Mermaid CLI 12.0.0, PDF-mirroring config; 802.1 × 841 px, fit 81.4%.)*

```mermaid
---
title: "How do one snippet catalog and engine serve every host?"
accTitle: "Snipstop catalog, engine, and host transports"
accDescr: "One scoped YAML catalog loads into snipstop-core. SASE embeds snipstop-core in process with an optional macro overlay, while the snipstop CLI serves Bob Mac Capture via a warm UTF-16 JSON snapshot, terminals directly, and Neovim via VS Code export."
config:
  flowchart:
    rankSpacing: 28
    nodeSpacing: 14
    wrappingWidth: 185
    subGraphTitleMargin:
      top: 6
      bottom: 16
---
flowchart TB
  YAML["`**snippets.yml**<br/>Global + sase scope`"]
  MACRO["`**Macro snippet: bridge**<br/>SASE read-only base`"]

  subgraph WS["Snipstop workspace (proposed)"]
    direction TB
    CORE["`**snipstop-core**<br/>Compose, check, session`"]
    CLI["`**snipstop CLI**<br/>Manage, expand, export`"]
    CORE -->|"backs"| CLI
  end

  SASE["`**SASE + macro LSP**<br/>In-process Tab & panels`"]
  CAP["`**Bob Mac Capture**<br/>Warm UTF-16 snapshot`"]
  NVIM["`**Neovim + shell**<br/>VS Code export & CLI`"]

  YAML ==>|"loads"| CORE
  MACRO -.->|"base layer"| SASE
  CORE -->|"Cargo + PyO3"| SASE
  CLI -->|"export JSON"| CAP
  CLI -.->|"optional export"| NVIM

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3

  class YAML,MACRO muted
  class CORE,CLI focus
  class CORE proposed
  class CLI proposed
  class SASE,CAP,NVIM outcome
  style WS fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```

---

## Ground truth

Every claim below was verified against pinned repository revisions (`chezmoi 33012325`, `sase f3c0e1ad89`, `sase-core 8203e7cd`, `bob-cli e4fcad51`, `bob-mac-capture 25a0677a`, `roost 81ab3c0`); items marked **[lead]** were independently verified or corrected during consolidation.

| # | Verified fact | Architectural implication |
| --- | --- | --- |
| T1 | `sase-core` already isolates **2,557 lines** of SASE-agnostic Rust across `snippet_catalog.rs` (1,099), `snippet_session.rs` (1,242), and `snippet_variables.rs` (216), with `rust-version = "1.89"` (`edition = "2021"`). | Extraction is a clean seam cut, not a greenfield rewrite. `snipstop-core` must keep MSRV `≤ 1.89` so `sase-core` can depend on it directly. |
| T2 | **[lead]** `snippet_catalog.rs` imports two helpers from `editor/macro_args.rs`. `validate_snippet_trigger` allows `a__b`, yet `parse_macro_reference_body` rewrites `__` → `/` (a SASE macro namespace rule), causing `#[a__b]` to fail resolution as `a/b` (cdx). Zero live triggers in `sase.yml` use `__`. | Decouple bracket/argument parsing cleanly in `snipstop-core` and resolve snippet trigger calls literally (`#[a__b]` → `a__b`), leaving `__` → `/` inside SASE's macro parser. |
| T3 | **[lead]** SASE currently has **two independent YAML snippet readers**: Python `sase.snippet.catalog` (feeding the TUI and editor helper) and Rust `sase_core::macro_catalog::loader_sources::load_user_snippets` (feeding shell completions and `sase_macro_lsp`). | Repointing only Python `sase` leaves the Rust loader and LSP reading stale YAML and resurrecting deleted entries. Both paths must delegate to `snipstop-core`. |
| T4 | **[lead]** The checked-in catalog has **124 explicit `ace.snippets`** plus **6 `macros:` with `snippet:`** (`bea`, `beau`, `nvim`, `perf`, `prs`, `rchat`) = **130 triggers** (260 with runtime initial-capital aliases). **36 of 102** portable `ace.snippets` entries use `$1`–`$3` tabstops; **8** place their last numbered stop at the exit offset. | Static string insertion without tabstop navigation would degrade more than a third of the shared catalog, and uncoalesced final stops would cause dead `Tab` presses. |
| T5 | **[lead]** `repic` (`Make sure you review #[epic]...`) contains no `#{` token itself, yet **transitively requires `#{project}`** through `#[epic]` (`the #{project}-$1 epic bead`). | Scope validation cannot just grep raw templates for `#{`; `snipstop-core` must propagate `required_vars` across the `#[...]` call graph. |
| T6 | **[lead]** Piping multiline Markdown code fences (`cb`, `cbb`) to `bob capture-parse -f json` produces **`invalid_child_line` errors in both task mode and `%n` note mode** ("capture line 2 must be a column-zero bullet or a two-space nested bullet… or be left blank"), and an empty fence (` ```\n\n``` `) silently splits into **2 separate capture items**. | `cb` and `cbb` are valid global Markdown snippets (for SASE, CLI, and Neovim), **not** SASE-only vocabulary — yet Bob Capture's line grammar forbids raw unbulleted continuation lines. Surface capability filtering (`--profile capture` → single-line) must be distinct from authoring scope (`scopes.sase`). |
| T7 | **[lead]** Piping `%i:foo` (`n` snippet) to `bob capture-parse` produces `unknown_directive`, while bare `x` (`x: "macro"` in `sase.yml`) parses as `mode: "pomodoro_close"` (`spans: [["pomodoro_close", 0, 1]]`). Mid-line backticked tokens (`dir` → ``the `%$1` directive``, `tx` → ``the `#$1` macro``) produce zero Bob diagnostics or spans. | The 11 SASE directive/`#macro` triggers and `x` belong in `scopes.sase`, while mid-line prose about SASE (`dir`, `tx`, `xp`, `atrp`, `gsnn`) is 100% safe in Capture without escaping. |
| T8 | **[lead]** Tested across 1,224 drafts (102 shared candidates × 2 casing forms × 3 draft positions × empty/filled), **1,224 of 1,224** single-line shared expansions parsed in `bob capture-parse` as ordinary task prose with zero diagnostics, needs, or extra items (cdx). | The 100 single-line shared `ace.snippets` entries (plus 4 prose macros and `--`) compose a clean, closed Capture catalog today. |
| T9 | **[lead]** `bob-mac-capture/Package.swift` is 100% pure Swift with conditional AppKit targets, and `just portable-check` builds and tests `CaptureCore` and `RefsCore` on Linux hosts without Xcode or Rust staticlibs. | Linking `snipstop-core` via C-ABI/UniFFI in v1 would break pure-Swift Linux `just portable-check` and complicate packaging. A warm JSON snapshot decoded in `CaptureCore` keeps `Package.swift` pure Swift. |
| T10 | `bob-cli` freezes two hard decisions for Mac Capture: `mac-capture-is-a-thin-client` (no second grammar or composition parser in Swift) and `capture-keystrokes-have-latency-budgets` (keystroke p95 ≤ 50 ms, local filter ≤ 16 ms, no per-keystroke unbounded process spawns; >20% bench regression blocks landing). | All YAML parsing, composition, aliasing, and UTF-16 offset calculation belong in `snipstop`; Capture must hold an immutable in-memory snapshot and run zero subprocesses on `Tab`. |
| T11 | `NSString` / `NSTextView` indexes `NSRange` in **UTF-16 code units**, whereas `sase-core`'s `snippet_session.rs` uses Unicode scalar offsets. For `🧭 $1 → $2.`, scalar offsets are `[2, 5, 6]` while AppKit requires UTF-16 offsets `[3, 6, 7]` (cdx, gem). | `snipstop export` must emit precomputed UTF-16 code-unit offsets (`--offsets utf16`) so supplementary-plane emoji never shift AppKit cursors by one character. |
| T12 | **[lead]** `CapturePanelController.swift` already routes `applySnippetExpansion` (`CaptureSnippetResolver.swift`, currently `--` → `—`) ahead of `applyBulletIndentation` inside `applyTabEditorAssist`, and already provides a `Ctrl-G` editor leader (`Ctrl-G U` toggles line case) using `breakUndoCoalescing()` around `insertText(_:replacementRange:)`. | Both direct `Tab` expansion and a `Ctrl-G S` picker card plug into existing seams in `CaptureKeyCommandRouter` and `CapturePanelController` without inventing new key paradigms. |
| T13 | **[lead]** `chezmoi/home/dot_config/sase/AGENTS.md` mandates mirroring every `sase.yml` snippet into Neovim's `_snip_utils.lua`, yet **94 of 124** explicit `sase.yml` triggers are currently missing from `_snip_utils.lua` (only 30 overlap). Furthermore, `sase.yml` now enables `bob_sase` (`sase-bob`), turning Bob tasks into a direct authoring surface for SASE agent briefs. | Manual cross-repo snippet mirroring has already failed in practice, and `sase-bob` makes Capture an immediate second prompt composer that needs the exact same shorthand vocabulary. |
| T14 | **[lead]** Live registry and product verification on 2026-12-18: `snippy` is taken on crates.io (`200`), PyPI (`200`), Homebrew/Bioconda (`tseemann/snippy`, 1k+ stars), and Neovim (`nvim-snippy`). `sigla` (gem's pick) is **taken on PyPI (`200`)** and collides with **Sigla Expander** (`siglaexpander.it`), an active macOS text-expansion/snippet product; `snipx` is also taken on PyPI (`200`). **`snipstop`** and **`snipstop-core`** returned **`404` across crates.io, PyPI, and Homebrew** with zero active GitHub snippet collisions. | **`snipstop`** (`bbugyi200/snipstop`) is the clear, verified name across every distribution channel and macOS product category. |

---

## Critique of the plan

**Task scope (`^snippy`):** Factor a general-purpose snippet tool out of SASE snippets (`^snippy`), make most SASE snippets available in `bobs-org/bob-mac-capture` (with a principled split for SASE-only triggers), remove snippet definitions from `sase` config into a dedicated config file, and ship a standalone CLI to manage, view, and expand snippets in a public repository with strong documentation, CI, and release automation. Critique the plan, call out justified requirement adjustments, rethink the name if warranted, and end with a concrete recommended solution.

### Is this a good idea?

**Yes — and the timing is unusually strong.** Three concrete forces justify factoring the engine out now rather than leaving snippets inside `sase`:

1. **Bob Mac Capture is now an agent-briefing editor.** With `sase-bob` (`#agent` delegation) live in `sase.yml` ([T13](#ground-truth)), task descriptions and child bullets written in Bob Mac Capture frequently *are* prompts for SASE agents — the exact prose (`can`, `cmd`, `fi`, `beau`, `perf`, `dorr`, `atrp`, `gsnn`) previously typed only in `sase tui`.
2. **Duplication has already started and already drifted.** `bob-mac-capture` already grew `CaptureSnippetCatalog` (`--` → `—`), and dotfiles' manual LuaSnip mirror (`_snip_utils.lua`) has fallen 94 triggers behind `sase.yml` despite an explicit `AGENTS.md` rule requiring parity (T13).
3. **The hard part is already written and isolated.** `sase-core` already holds 2,557 lines of clean, tested Rust handling `#[trigger(args)]` composition, tabstop renumbering, cycle diagnostics, runtime initial-capital aliases, and nested tabstop sessions (T1).

### Why off-the-shelf tools and shortcut architectures fail

- **OS-level text expanders (Espanso, Raycast Snippets, Alfred):** Rely on Accessibility hooks and synthetic backspace/keystroke injection after auto-triggered prefixes (`:fe`), fail over SSH/Linux `tmux` (`sase tui`), race with Bob Mac Capture's sigil-rewrite and completion lanes, break single-step AppKit Undo, and cannot drive nested multi-stop `Tab`/`Shift-Tab` sessions.
- **CLI snippet managers (`pet`, `nap`, `the-way`, `snipkit`, `BarbUk/snippy`):** Store flat shell commands or clipboard blocks for fuzzy search; none implement composable `#[trigger(args)]` graphs, capitalized alias synthesis, or an embeddable tabstop session engine.
- **Having Bob Mac Capture shell out to `sase snippet` or `bob`:** Couples a lightweight macOS notes app to the full Python/Rust SASE agent runtime (or turns `bob-cli` into a general text-snippet dependency for non-Bob editors) and violates the capture keystroke latency budget if invoked on `Tab`.
- **Reimplementing composition and tabstops in Swift:** Creates two parsers whose alias, escaping, and composition semantics drift on the next syntax addition.

### How this goes wrong and the guard for each

| Failure mode | Concrete guard in the recommended design |
| --- | --- |
| Multiline snippet (`cb`, `cbb`) breaks Bob Capture (`invalid_child_line` or silent split into 2 items, T6) | Keep `cb`/`cbb` in `global` (for SASE, CLI, Neovim), and enforce `single_line: true` in Capture v1's export profile (`snipstop export --profile capture`). `snipstop check --profile capture` explains every filtered entry. |
| `Tab` after a Bob sigil (`@gh⇥`, `:can⇥`, `#gh⇥`) or bare `x⇥` corrupts Bob grammar (T7) | Move `x` and all 11 SASE directive/macro emitters to `scopes.sase`, and enforce a synchronous **[prose-safe lexical guard](#ordered-tab-routing-with-prose-safe-guard-and-ctrl-g-s-discovery-card)** in Capture (word triggers require start-of-line, whitespace, or opening quote/paren before the word — never `@ # % ^ : + ~ = / \ ! & *` or `[[`). |
| Emoji before `$1` shifts AppKit cursor by 1+ characters (T11) | `snipstop export --offsets utf16` computes UTF-16 code-unit offsets in Rust; shared `fixtures/golden_vectors.json` tests supplementary-plane emoji (`🧭`, ZWJ sequences) across Rust, Python, and Swift. |
| Stale Rust YAML reader in `sase-core` resurrects deleted snippets in LSP or shell completion (T3) | Replace **both** `sase.snippet.catalog` (Python) and `sase_core::macro_catalog::loader_sources::load_user_snippets` (Rust) with `snipstop-core` [before retiring `ace.snippets`](#sase-cutover). |
| Linking Rust FFI into `bob-mac-capture` breaks Linux `just portable-check` (T9) | Use a warm UTF-16 JSON snapshot (`SnipstopCatalogStore`) + a ~90-line pure-Swift `CaptureSnippetSession` in `CaptureCore` verified against `golden_vectors.json`. Zero native build deps in `Package.swift`. |
| `Escape` during a filled 1-stop snippet fails to hide the Capture panel | `Escape` closes the `Ctrl-G S` Snippet Finder card when open, and otherwise keeps hiding the panel immediately while retaining the active tabstop session alongside the retained draft. |
| YAML 1.1 turns unquoted `n:`, `no:`, `on:`, `off:` into booleans, or mutations strip `# keep-sorted` comments | Parse with a YAML 1.2 parser (`serde-saphyr`) and mutate via a line-aware, comment- and sort-preserving [atomic YAML editor](#rust-workspace-and-crate-boundaries) with SHA-256 stale-write detection and automatic key quoting (`"--"`, `"no"`, `"on"`). |
| Editing `~/.config/snipstop/snippets.yml` directly gets clobbered by `chezmoi update` | Support `settings.chezmoi: true` (or `source_path`): resolve `~/.local/share/chezmoi/home/dot_config/snipstop/snippets.yml` when that plain file exists, write atomically there, and run scoped `chezmoi apply ~/.config/snipstop/snippets.yml` (refusing `.tmpl` files cleanly). |

---

## Justified requirement adjustments

| # | Original `^snippy` requirement | Recommended adjustment | Why it is justified |
| --- | --- | --- | --- |
| **R1** | Name the public repo and CLI `bbugyi200/snippy` / `snippy` ("change it if you feel strongly enough") | Rename to **`bbugyi200/snipstop`**, library **`snipstop-core`**, CLI **`snipstop`** (optional personal `alias snippy=snipstop` in shell config) | `snippy` collides on crates.io, PyPI, Homebrew/Bioconda (`tseemann/snippy` binary), GitHub, and Neovim; `sigla` collides on PyPI and with macOS *Sigla Expander* (T14). `snipstop` ("snippets + tabstops") is clear everywhere. |
| **R2** | "Snippets should no longer be defined in `sase` config!" | Move **all 124 `ace.snippets`** + **5 zero-input prose `macros:`** (`bea`, `beau`, `nvim`, `perf`, `rchat`) + `--` → `—` into `~/.config/snipstop/snippets.yml` (`snippets:` + `scopes.sase:`); keep SASE's read-only runtime `snippet:` projection **only** for parameterized/plugin macros (`prs/compare` → `prs`), and delete `ace.snippets` + `ace.snippet_config_path` from `sase` config | Removes every static snippet from `sase.yml` without splitting a parameterized Jinja macro (`prs/compare`) across two repositories. |
| **R3** | Make most snippets available to `bob-mac-capture` and keep SASE-only ones in SASE | Separate **authoring scope** (`snippets:` global vs. `scopes.sase:`) from **host surface filtering** ([`--profile capture`](#configuration-schema-and-scoping-semantics) enforcing `single_line` + no unresolved `#{var}`) | `cb` and `cbb` (multiline fences) are global Markdown snippets useful in SASE, CLI, and Neovim, yet illegal as unbulleted lines in `bob capture-parse` (T6). Separating scope from surface capabilities handles both cleanly. |
| **R4** | Share snippets with `bob-mac-capture` (unspecified whether static or interactive) | Ship **full tabstop navigation** (`$1`, `$2`, `${1:default}`, `$0`, `Tab`/`Shift-Tab`, nested expansion), **prose-safe `Tab` guards**, a calm footer pill, and **`Ctrl-G S`** (`Insert Snippet…` fuzzy card) | 36+ shared prose templates have `$1`–`$3` fields (T4). Direct `Tab` preserves SASE muscle memory; `Ctrl-G S` provides visual discovery without cluttering idle chrome. |
| **R5** | Reuse `[A-Za-z0-9_]+` trigger rules | Support **`match: word` (default, `[A-Za-z0-9_]+`)** and opt-in **`match: suffix`** (non-whitespace punctuation such as `--`), plus **`${1:default}`** placeholder defaults | Unifies `bob-mac-capture`'s `--` → `—` (`CaptureSnippetResolver.swift`) into the shared catalog (leaving `--` → `—` as Swift's zero-install fallback) and enables pre-selected defaults compatible with VS Code/LSP. |
| **R6** | Standalone CLI to "manage, view, and expand snippets (think about what other operations we should support)" | Add **`check`** (graph/scope/surface linter), **`mv`** (rename or re-scope with automatic inbound `#[...]` call-site rewriting), **`render`** (Unix stdin/file filter expanding inline `#[...]`), **`graph`**, **`export`** (`json`, `vscode`, `markdown`), **`migrate --from-sase`**, and **`doctor`**; keep `sase tui`'s authoring panels (`gt`, `gT`, `gX`) wired to `snipstop-core` | Covers dotfiles CI linting, safe refactoring across `#[...]` call graphs, shell pipeline templating, automated `sase.yml` migration, and retires [Neovim's drifted `_snip_utils.lua` mirror](#standalone-snipstop-cli-and-neovim-integration) (T13). |

---

## Disagreements and the calls made

| Topic | `cdx` | `grk` | `gem` | Lead decision & rationale |
| --- | --- | --- | --- | --- |
| **Public name** | `snipstop` | Keep `snippy` (GitHub-only, skip crates.io) | `sigla` | **`snipstop`** (`bbugyi200/snipstop`). `snippy` blocks crates.io/Homebrew and collides on `$PATH`; lead verification found `sigla` is taken on PyPI and collides with macOS *Sigla Expander* (T14). |
| **Config format** | TOML (`snippets.toml`) | YAML (`snippets.yaml`) | YAML (`snippets.yml`) | **YAML (`~/.config/snipstop/snippets.yml`)** parsed as YAML 1.2 (`serde-saphyr`). Matches `sase.yml` and `bob/config.yml`, keeps `|-` block scalars and `# keep-sorted` comments intact, and avoids rewriting 124 templates. |
| **Scoping & multiline fences** | Disjoint `[shared]` (102) vs `[sase]` (22); single-line Capture v1 | Flat map + `surfaces: [sase]` opt-out; allow multiline & auto-escape `%`/`#` | `snippets:` (global) + `scopes.sase:`; missed `cb`/`cbb` failing `bob capture-parse` | **`snippets:` (global, 107) + `scopes.sase:` (23) + `--profile capture` single-line filter (105).** Combines `gem`'s downward-only scope lattice with `cdx`'s verified `bob capture-parse` finding on `cb`/`cbb` (T6). Rejects `grk`'s `%` auto-escaping: SASE control directives (`n`, `q`, `w`) have no place expanding in Capture. |
| **Macro `snippet:` entries** | Move all 6 bindings into `[bindings.sase]` in config | Leave all 6 in SASE macros | Promote pure-prose macros to `snipstop`; keep parameterized `prs` as read-only SASE overlay | **Promote the 5 zero-input prose macros** (`bea`, `beau`, `nvim`, `perf` → global; `rchat` → `scopes.sase`) and **keep SASE's read-only runtime overlay for parameterized/plugin macros (`prs`)**. Avoids `[bindings.sase]` cross-repo coupling while making `beau`/`perf` work in Capture. |
| **Capture `Tab` default** | Disabled by default (`tab.capture = []`); `Ctrl-G S` card primary | All admitted triggers active on `Tab` (even 1-letter `x`) | All global triggers active on `Tab` with prose-safe sigil guard; `Ctrl-G` card optional | **Direct `Tab` enabled by default with prose-safe lexical guard + `x` moved to `scopes.sase`, paired with `Ctrl-G S` finder card.** Ordinary prose uses `Space`, never `Tab`; forcing manual per-trigger opt-in breaks SASE muscle memory, while `gem`'s sigil guard + moving `x` eliminates Bob syntax collisions. Include `capture.tab_mode` (`all` \| `allowlist` \| `off`, default `all`) as an escape hatch. |
| **Em dash (`--` → `—`)** | Leave hardcoded in Swift only | Leave hardcoded in Swift only | Unify into catalog via `match: suffix`, keep Swift fallback | **Support `match: suffix` in `snipstop-core` AND keep `--` → `—` as Swift's zero-install fallback.** Costs ~15 lines of Rust, enables `--⇥` in SASE too, and preserves offline Mac behavior. |
| **Mac Capture transport** | Warm UTF-16 JSON snapshot via CLI | Link Rust library via C ABI | Warm UTF-16 JSON snapshot + ~90-line golden-tested Swift session | **[Warm UTF-16 JSON snapshot](#wire-contract-and-bob-mac-capture-integration) + golden-tested `CaptureSnippetSession` in `CaptureCore`.** Preserves pure-Swift Linux `just portable-check` (T9), keeps `< 10 µs` synchronous `Tab` latency (T10), and avoids FFI build coupling. |
| **`Escape` during session** | `Escape` exits tabstop session first (2nd `Escape` hides panel) | `Escape` hides panel immediately; session persists with draft | `Escape` hides panel immediately; session clears on hide | **`Escape` hides panel immediately (unless `Ctrl-G S` card is open), and the active session persists with the retained draft** (`grk`). Preserves fast hide/switch (`Ctrl-Tab` to Bob Refs and back) mid-snippet without hijacking `Escape`. |
| **Call & placeholder syntax** | Literal `#[a__b]` fix; keep bare `$1` only | Keep current syntax | Add `${1:default}`; missed `#[a__b]` bug | **Fix literal `#[a__b]` in `snipstop-core` (`cdx`) AND add `${1:default}` defaults (`gem`).** Both are tiny, backwards-compatible improvements; keep single-visit behavior for repeated `$1` in v1. |

---

## Recommended design

### Rust workspace and crate boundaries

Repository: `bbugyi200/snipstop`.

```text
snipstop/
├── Cargo.toml                  # Workspace root; edition = "2021", rust-version = "1.89"
├── release-plz.toml            # Reviewed release PRs, crates.io + GitHub Release tags
├── justfile                    # just check | fix | fmt | test | docs-check | schema
├── crates/
│   ├── snipstop-core/          # Pure library (zero TTY, clap, or network deps)
│   │   └── src/
│   │       ├── config.rs       # XDG path resolution, layered loading, scopes, profiles
│   │       ├── yaml_edit.rs    # Comment- & keep-sorted-preserving atomic YAML mutator + SHA-256 guard
│   │       ├── catalog.rs      # #[...] literal call parser, composition, aliases, backlinks, scope/var lints
│   │       ├── variables.rs    # #{var} substitution + transitive required_vars propagation
│   │       ├── session.rs      # Expansion planner ($1, ${1:default}, $0; UTF-8, UTF-16, scalar) + nested session
│   │       ├── lookup.rs       # Exact -> alias -> unique-prefix -> edit-distance "did you mean"
│   │       ├── export.rs       # schema_version: 1 JSON wire, VS Code .code-snippets, Markdown table
│   │       └── migrate.rs      # Deterministic importer & classifier for legacy sase.yml
│   └── snipstop/               # Thin CLI binary (`snipstop`)
│       └── src/
│           ├── main.rs         # clap v4 derive + clap_complete shell completions
│           ├── commands/       # list, show, expand, render, add, edit, rm, mv, check, graph, export, migrate, init, doctor
│           └── style.rs        # Editorial hairline tables, template token highlighter, unified diffs, NO_COLOR
├── schemas/
│   └── snippets.schema.json    # Generated via schemars; verified drift-free in CI
├── fixtures/
│   └── golden_vectors.json     # Canonical cross-language test vectors (Rust + Python + Swift)
├── docs/                       # Concise Diátaxis docs + generated CLI reference
└── .github/workflows/          # ci.yml, release.yml, release-binaries.yml
```

**Key dependency choices:**
- **`serde-saphyr`** (pure-Rust YAML 1.2 parser) instead of archived `serde_yaml 0.9` or YAML 1.1 parsers, preventing unquoted `n`, `no`, `on`, `off` triggers from deserializing as booleans.
- **MSRV `1.89`** on `snipstop-core` so `sase-core` (`rust-version = "1.89"`) compiles cleanly without bumping its toolchain floor.

### Configuration schema and scoping semantics

Follow XDG on **both Linux and macOS** (`${XDG_CONFIG_HOME:-~/.config}/snipstop/snippets.yml`, overridable via `--config` or `$SNIPSTOP_CONFIG`) so `chezmoi` deploys one identical path on every machine:

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/bbugyi200/snipstop/main/schemas/snippets.schema.json
version: 1

settings:
  capitalize_aliases: true
  # When true and ~/.local/share/chezmoi/home/dot_config/snipstop/snippets.yml exists as a
  # plain file, mutations write to the chezmoi source and run scoped `chezmoi apply`:
  chezmoi: true
  capture:
    tab_mode: all # all | allowlist | off

# Global snippets — shared across SASE, Bob Mac Capture (when single-line), Neovim, and CLI
snippets:
  # keep-sorted start
  "--":
    body: "—"
    match: suffix
    capitalize: false
    description: "Em dash"
  atrp: "#[atr] panel"
  atr: "agent tribe"
  beau: "I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!"
  can: "Can you $1?"
  cb: |-
    ```$1
    $2
    ```
  cmd: "the `$1` command"
  dir: "the `%$1` directive"
  fe: "for example"
  gh: "GitHub"
  gta: 'the "${1:CLs}" tab in sase''s TUI'
  scrr: "#[scrt(research)]"
  scrt: "the $1 sidecar repo"
  # keep-sorted end

# Scoped snippets — overlaid only when a consumer requests `--scope <name>`
scopes:
  sase:
    # keep-sorted start
    bd: "the #{project}-$1 bead"
    epic: "the #{project}-$1 epic bead"
    forw: |-
      {% for chat in wait_chats -%}

      - @{{ chat }}

      {% endif %}
    n: "%i:"
    q: "%q:"
    qp: "%q(p=$1)"
    r: "%q:$1"
    rchat: "Review recent, related sase agent chats for context."
    repic: "Make sure you review #[epic] for related work first and leave notes on the appropriate epic/phase bead(s) if necessary."
    rs: "#research_swarm:: $1"
    s: "#{project}"
    w: "%w"
    wb: "%wait(bead=#{project}-$1)"
    work: "Can you help me complete the work associated with $1? #plan %m:@xlarge $2"
    x: "macro"
    # keep-sorted end
```

**Static invariants enforced by `snipstop-core` and `snipstop check`:**
1. **Downward-only scope references:** Entries in `scopes.<name>` may call `snippets` (global) or same-scope entries via `#[...]`, whereas `snippets` (global) **may never** call a scoped entry (`scope_violation` error, naming the call chain and canonical alias target).
2. **Transitive variable tracking (`required_vars`):** `snipstop-core` propagates `#{var}` tokens through `#[...]` composition edges (catching `repic` → `#[epic]` → `#{project}`, T5). Any `global` entry with non-empty `required_vars` triggers an `unguarded_variable` diagnostic in `snipstop check`.
3. **Host profiles (`--profile capture`):** Built-in `capture` profile loads `snippets:` + optional `scopes.capture:`, filters to `single_line: true` and `required_vars.is_empty()`, and rejects single-letter direct-`Tab` word triggers by default (`h` remains available in `Ctrl-G S` unless explicitly allowlisted, while `--` is `match: suffix`). `snipstop check --profile capture` reports every omitted global entry (`cb`, `cbb`) with its exact reason.
4. **Opt-in project overlays (`.snipstop.yml`):** Loaded only when `--project-dir <ROOT>` is explicitly passed by a trusted host (such as SASE resolving a registered project workspace). Standalone CLI runs and Bob Mac Capture never auto-load `.snipstop.yml` from arbitrary current directories, preventing untrusted cloned repositories from hijacking triggers, and project overrides never leak into Capture.

[The Capture word-eligibility diagram](#figure-capture-word-eligibility) traces how the proposed Capture profile filters global snippets into the finder and checks trigger length and surrounding prose for Tab expansion.

<div id="figure-capture-word-eligibility">

```mermaid
---
title: "Why can I find a snippet but not expand it with Tab?"
accTitle: "Proposed default for global word triggers in Bob Mac Capture"
accDescr: "The finder includes exported words. Single letters are search-only by default. Other words must also pass the prose guard for Tab."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 14
    wrappingWidth: 220
---
flowchart TD
  WORD["`**Global word trigger**<br/>Proposed Capture defaults`"]
  FILTER{{"`**Single line, no**<br/>**required variables?**`"}}
  OUT["`**Excluded from Capture**<br/>cb and cbb span lines`"]
  FIND["`**Searchable**<br/>Ctrl-G S opens the finder`"]
  SHORT{{"`**Single letter?**`"}}
  PICK["`**Finder only**<br/>h unless allowlisted`"]
  PROSE{{"`**Prose guard passes?**`"}}
  BLOCK["`**No expansion here**<br/>@gh starts with @`"]
  TAB["`**Tab can expand**<br/>fe → for example`"]
  WORD -.-> FILTER
  FILTER -.->|No| OUT
  FILTER -.->|Yes| FIND
  FIND -.-> SHORT
  SHORT -.->|Yes| PICK
  SHORT -.->|No| PROSE
  PROSE -.->|No| BLOCK
  PROSE -.->|Yes| TAB
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class WORD,OUT,PICK,BLOCK focus
  class FILTER,SHORT,PROSE decision
  class FIND,TAB outcome
  class WORD,OUT,PICK,BLOCK,FILTER,SHORT,PROSE,FIND,TAB proposed
```

_Capture would let you find single letters such as `h` while reserving direct Tab for eligible words in prose._

</div>

### Complete migration partition of the live 131-trigger corpus

| Destination | Count | Exact triggers & rationale |
| --- | ---: | --- |
| **`snippets:` (global, single-line)** | **105** | **100** single-line prose/dev/SASE-vocabulary entries from `ace.snippets` (0 unresolved `#{` vars, 0 leading `%` directives; `1,224/1,224` clean in `bob capture-parse`, T8) + **4** promoted zero-input prose macros (`bea`, `beau`, `nvim`, `perf`) + **1** `match: suffix` trigger (`"--"` → `"—"`). **All 105 export to Bob Mac Capture** (209 spellings including capitalized aliases). |
| **`snippets:` (global, multiline)** | **2** | `cb`, `cbb` (Markdown code fences). Shared across SASE, `snipstop` CLI, and Neovim/VS Code; automatically omitted from Capture v1's `--profile capture` export because Bob Capture forbids non-bullet continuation lines (T6). |
| **`scopes.sase:`** | **23** | **5** direct/transitive `#{project}` consumers (`bd`, `epic`, `repic`, `s`, `wb`) + **11** SASE `%directive`/`#macro` emitters (`n`, `q`, `qp`, `r`, `w`, `rs`, `rsa`, `repr`, `work`, `saf`, `sas`) + **1** Jinja template block (`forw`) + **5** prompt-specific / Bob-colliding `ace.snippets` (`x` colliding with Pomodoro close, plus `hi`, `iagree`, `logp`, `rctxp`) + **1** promoted SASE-specific prose macro (`rchat`). |
| **SASE runtime macro overlay** | **1** | `prs` (projected read-only at runtime from parameterized macro `prs/compare` with typed inputs `pr_a`, `pr_b`, `task_type`). Ranked below `snipstop` entries, preserving 100% of today's 130 SASE triggers plus `--`. |

### Wire contract and Bob Mac Capture integration

#### Versioned warm-snapshot JSON

Command: `snipstop export --profile capture --format json --offsets utf16`.

```json
{
  "schema_version": 1,
  "profile": "capture",
  "revision": "sha256:9c4e1b0f...",
  "tab_mode": "all",
  "entries": [
    {
      "trigger": "--",
      "canonical": "--",
      "match": "suffix",
      "text": "—",
      "stops_utf16": [],
      "exit_utf16": 1,
      "direct_tab": true,
      "description": "Em dash"
    },
    {
      "trigger": "gta",
      "canonical": "gta",
      "match": "word",
      "text": "the \"CLs\" tab in sase's TUI",
      "stops_utf16": [
        { "index": 1, "location": 5, "length": 3 }
      ],
      "exit_utf16": 27,
      "direct_tab": true,
      "description": null
    }
  ]
}
```

- **Coalesced exit stop:** When the last numbered stop's end coincides with `$0` (8 entries in the live shared set, e.g. `can` → `Can you $1?` vs `fex` → `for example, $1`), `snipstop-core` omits a redundant duplicate pause: `Tab` from the last stop jumps to `exit_utf16` when distinct, or finishes the session in place without a dead keypress when already at `exit_utf16`.
- **Snapshot lifecycle (`SnipstopCatalogStore` in `CaptureCore`):** Resolves `snipstop` via `SnipstopExecutableResolver` (Settings override → `~/.cargo/bin`, `~/bin`, `/opt/homebrew/bin`, `/usr/local/bin` — no login shell), runs `snipstop export` off the main thread on app launch, explicit Recheck, and parent-directory FSEvents/kqueue changes (handling atomic rename replacements), validates UTF-16 bounds against each entry's `NSString.length`, and swaps an immutable snapshot pointer. If `snipstop` is missing or times out, `CaptureCore` falls back silently to built-in `--` → `—` (or keeps the last valid snapshot marked stale on config syntax error). Zero per-keystroke filesystem or process calls.

[The Capture refresh-fallbacks diagram](#figure-capture-refresh-fallbacks) traces how Bob Mac Capture would check UTF-16 offsets before replacing its snapshot and separate missing or timed-out exports from configuration syntax errors.

<div id="figure-capture-refresh-fallbacks">

```mermaid
---
title: "Which snippets survive a failed refresh?"
accTitle: "Proposed snapshot refresh outcomes in Bob Mac Capture"
accDescr: "A missing executable or timeout leaves the built-in em dash. A configuration syntax error keeps a previous valid snapshot marked stale. A successful export replaces the snapshot after UTF-16 checks."
config:
  flowchart:
    rankSpacing: 22
    nodeSpacing: 14
    wrappingWidth: 210
---
flowchart TD
  STORE["`**Capture refresh**<br/>Proposed Snipstop export`"]
  Q{{"`**Export result?**`"}}
  FALL["`**Built-in fallback**<br/>Em dash only`"]
  KEEP["`**Last valid snapshot**<br/>Keep and mark stale`"]
  TEST["`**UTF-16 offsets**<br/>Check text bounds`"]
  SWAP["`**New snapshot**<br/>Swap into memory`"]
  STORE -.-> Q
  Q -.->|"Missing tool<br/>or timeout"| FALL
  Q -.->|"JSON returned"| TEST
  Q -.->|"Configuration<br/>syntax error"| KEEP
  TEST -.->|"Within bounds"| SWAP
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class STORE,TEST,SWAP focus
  class Q decision
  class FALL,KEEP risk
  class STORE,Q,TEST,SWAP,FALL,KEEP proposed
```

_A syntax error would preserve the last valid snapshot, while a missing or timed-out Snipstop would leave the built-in em dash._

</div>

#### Ordered Tab routing with prose-safe guard and Ctrl-G S discovery card

![When does Tab expand a snippet in Bob Mac Capture?](snipstop_shared_snippet_engine__final.capture_tab.png)

*Figure 2. Hexagons show ordered `Tab` predicates; dashed outlines mark proposed additions to `CapturePanelController.applyTabEditorAssist`. Existing modal pickers, completion menus, record cards, and armed type leads always win before snippet matching runs. (Mermaid CLI 12.0.0, PDF-mirroring config; 770.6 × 808 px, fit 84.7%.)*

```mermaid
---
title: "When does Tab expand a snippet in Bob Mac Capture?"
accTitle: "Bob Mac Capture Tab routing with prose-safe snippets"
accDescr: "Modal UI and armed type leads win first. Next, suffix triggers like -- or prose-guarded word triggers expand, nesting inside active sessions. Otherwise active tabstops advance before bullet indentation and AppKit focus traversal."
config:
  layout: dagre
  flowchart:
    rankSpacing: 16
    nodeSpacing: 14
    wrappingWidth: 190
---
flowchart TD
  Q1{{"`**Modal or type lead?**`"}}
  Q2{{"`**Suffix trigger (--)?**`"}}
  Q3{{"`**Prose word trigger?**`"}}
  Q4{{"`**Active tabstops?**`"}}
  Q5{{"`**Child bullet row?**`"}}

  M1["`**Existing router**<br/>Accept menu or lead`"]
  E1["`**Insert expansion**<br/>Single-step Undo`"]
  N1["`**Advance tabstop**<br/>Finish at $0`"]
  B1["`**Indent bullet**<br/>Add two spaces`"]
  F1["`**Move focus**<br/>AppKit Tab fallback`"]

  Q1 -->|Yes| M1
  Q1 -->|No| Q2
  Q2 -->|Yes| E1
  Q2 -->|No| Q3
  Q3 -->|"Yes (no sigil)"| E1
  Q3 -->|No| Q4
  Q4 -->|Yes| N1
  Q4 -->|No| Q5
  Q5 -->|Yes| B1
  Q5 -->|No| F1

  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3

  class Q1,Q2,Q3,Q4,Q5 decision
  class Q3,Q4 proposed
  class E1,N1 focus
  class N1 proposed
  class M1,B1,F1 outcome
```

- **Prose-safe word boundary rule:** With a collapsed caret and `!textView.hasMarkedText()`, scan backward over `[A-Za-z0-9_]+`. Match **only** if `direct_tab == true`, the caret sits at a word right-boundary (end of draft, whitespace, or closing punctuation), and the character immediately preceding the word is start-of-line, horizontal whitespace, or prose opening punctuation (`"`, `'`, `(` — never `@`, `#`, `%`, `^`, `:`, `+`, `~`, `=`, `/`, `\`, `!`, `&`, `*`, or `[` / `[[`), **and** if the latest settled `capture-parse` matches the current draft prefix, the word range does not overlap a non-prose span (`route`, `task_type`, `directive`, `pomodoro_*`, `wikilink_*`, `block_id`).
- **Nested sessions, `Shift-Tab`, Undo, and session lifetime:**
  - Expanding a snippet wraps `textView.insertText(_:replacementRange:)` in `textView.breakUndoCoalescing()` so `⌘Z` restores the literal trigger in one step and cancels/restores the session state cleanly.
  - Typing a second trigger inside an active stop (e.g., `can⇥` → `cmd⇥` inside `$1`) pushes a nested child stop frame onto `CaptureSnippetSession`, identical to SASE's composer (`golden_vectors.json` parity).
  - `Shift-Tab` retreats to the previous stop in the active session (consuming at the first stop rather than unexpectedly jumping focus out of the editor), falling back to continuation-bullet outdent and reverse focus traversal when no session is active.
  - `NSTextView` storage edits shift downstream stop anchors by the UTF-16 delta; moving the caret outside the active stop range, `Discard`, `Stash`, or successful capture submission clears the session. Hiding the panel (`Escape`, `Ctrl-[`, `Ctrl-Tab`) retains both the draft and the active session.
- **Visual polish & `Ctrl-G S` discovery card:**
  - **Active session chrome:** No literal `$1` markers ever enter `NSTextView`. While stops remain, render one compact capsule in the existing footer bar alongside `⌃↩ Open`: **`⇥ 1/2`** (with subtle accent highlight on any pre-filled `${1:default}` selection).
  - **`Ctrl-G S` (`Insert Snippet…`):** Extends Capture's existing `Ctrl-G` leader (`Ctrl-G U` = line case) with **`S`** for Snippets (also reachable from the Edit menu). Opens a calm 5-row searchable card in the existing auxiliary slot while keeping the draft eye line fixed: ranks exact trigger → trigger prefix → body substring (collapsing capitalized aliases into one row), shows numbered field count (`2 fields`), inserts at the anchored caret on `Return`/`Tab` (suppressing `Return` draft submission while open!), and restores focus untouched on `Escape`.

### SASE cutover

Affected packages: `sase-core`, `sase`, and `sase_macro_lsp`.

1. **Single Rust engine & loader:** `sase-core` adds a Cargo dependency on `snipstop-core`, re-exports wrapper types behind existing `sase_core_py` PyO3 signatures, and updates `sase_core::macro_catalog::loader_sources::load_user_snippets` + `sase_macro_lsp::catalog_cache` to load `~/.config/snipstop/snippets.yml` with `scopes: ["sase"]` (plus explicit project `.snipstop.yml` when present in a registered SASE workspace). This retires the dual Python/Rust YAML reader split (T3).
2. **Macro overlay & `#{project}`:** SASE continues projecting `macros:` with `snippet:` (`prs/compare` → `prs` and any plugin macros) as a read-only base layer underneath `snipstop` entries, and supplies `{"project": project_name}` on expansion — preserving every existing prompt composer, shell completion, and LSP contract.
3. **Authoring UI (`gt`, `gT`, `gX`) & `sase snippet`:** Keep SASE TUI's inline authoring panels and `sase snippet` CLI working, retargeting their mutations to `snipstop-core`'s atomic YAML writer with a **Scope** toggle (`Global (shared with Capture)` vs. `SASE only`, defaulting to `SASE only` when the body contains `#{project}`, multiline non-fence blocks, or `%`/`#` directives, with live Capture-eligibility feedback).
4. **Retiring `ace.snippets`:** Remove `ace.snippets` and `ace.snippet_config_path` from `default_config.yml` and SASE's config schema. During one transition release, if `sase` detects leftover `ace.snippets` keys in `sase.yml`, `sase doctor` and a one-time startup warning print: `Run 'snipstop migrate --from-sase ~/.config/sase/sase.yml' to migrate snippets to ~/.config/snipstop/snippets.yml` (never silently merging deleted keys back from legacy `sase.yml`).

[The SASE reader-cutover diagram](#figure-sase-reader-cutover) contrasts today's split readers with the proposed transition, where the editor and completions would share one reader and leftover `ace.snippets` keys would trigger a warning.

<div id="figure-sase-reader-cutover">

```mermaid
---
title: "Why switch both SASE readers together?"
accTitle: "Where SASE gets static snippets today and after the proposed switch"
accDescr: "Python and Rust read the old catalog independently. Both paths would use snipstop-core. Leftover keys would trigger a migration warning during the transition."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 12
    wrappingWidth: 180
    subGraphTitleMargin:
      top: 6
      bottom: 16
---
flowchart TB
  subgraph NOW["Today"]
    direction LR
    A["`**sase.yml**<br/>ace.snippets`"]
    PY["`**Python**<br/>Snippet reader`"]
    RS["`**Rust**<br/>Snippet reader`"]
    UI["`**Terminal UI**<br/>and editor helper`"]
    LSP["`**Shell completions**<br/>and language server`"]
    A --> PY
    A --> RS
    PY --> UI
    RS --> LSP
  end
  subgraph NEXT["Proposed transition"]
    direction LR
    B["`**snippets.yml**<br/>Global and SASE`"]
    SHARED["`**snipstop-core**<br/>Shared reader`"]
    UI2["`**Terminal UI**<br/>and editor helper`"]
    LSP2["`**Shell completions**<br/>and language server`"]
    OLD["`**sase.yml**<br/>Old snippet keys`"]
    HINT["`**Migration warning**<br/>No automatic merge`"]
    B -.-> SHARED
    SHARED -.-> UI2
    SHARED -.-> LSP2
    OLD -.->|"If present"| HINT
  end
  NOW ~~~ NEXT
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class A,PY,RS,UI,LSP,UI2,LSP2 muted
  class B,SHARED focus
  class OLD,HINT risk
  class B,SHARED,UI2,LSP2,OLD,HINT proposed
  style NOW fill:none,stroke:#6B7280
  style NEXT fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```

_Moving both readers together would keep deleted snippets from reappearing in shell completions or the language server._

</div>

### Standalone snipstop CLI and Neovim integration

```sh
snipstop                              # list triggers in editorial table (safe default)
snipstop list epic -s sase -d         # filter triggers + bodies (-d) in global + sase scope
snipstop show repic -s sase           # raw, composed, preview, aliases, required_vars, CALLS / CALLED BY
snipstop expand cmd "git status"      # writes raw `the `git status` command` (no trailing newline on stdout)
snipstop expand bd 42 -s sase --var project=sase --copy
snipstop render < template.md         # Unix filter: expands inline #[trigger(args)] in stdin/files
snipstop add greet 'Hello ${1:world}' # pre-write graph check + atomic keep-sorted YAML edit
snipstop edit greet                   # edit in $EDITOR on scratch copy; re-prompt on validation error
snipstop mv old_trig new_trig --dry-run          # renames trigger AND rewrites all inbound #[old_trig] callers!
snipstop mv rchat rchat --to-scope global        # moves entry across scopes after checking scope invariants
snipstop rm greet                                # blocks if inbound #[greet] callers exist unless --force
snipstop check --profile capture                 # CI/pre-commit validator + Capture eligibility report
snipstop graph repic -s sase --format ascii      # dependency tree (ascii | mermaid | json)
snipstop export --profile capture --format json --offsets utf16
snipstop export --format vscode -o ~/.config/nvim/snippets/snipstop.code-snippets
snipstop migrate --from-sase ~/.config/sase/sase.yml --dry-run
snipstop doctor                                  # verifies config, chezmoi link, sase, bob-mac-capture
```

- **Terminal craft:** Editorial hairline rules (no heavy ASCII box cages), semantic token coloring (bold triggers, dim/colored scope pills, warm amber `$1`/`${1:…}` tabstops, cyan `#[call]` splices, magenta `#{var}` tokens, `↵` newline glyphs in compact rows), strict `NO_COLOR` and non-TTY compliance, deterministic `--json` output on every verb, and documented exit codes (`0` ok, `1` check/validation failure, `2` usage/not-found, `3` concurrent-write digest conflict).
- **Neovim (`LuaSnip`) cleanup:** Load `snipstop.code-snippets` via `require("luasnip.loaders.from_vscode").lazy_load(...)` (generated on `chezmoi apply` or `snipstop` post-write), delete duplicated static prose snippets from `chezmoi/home/dot_config/nvim/lua/bb_utils/_snip_utils.lua` (keeping only dynamic `${VISUAL}` Lua helpers), and delete the obsolete manual-mirror mandate in `dot_config/sase/AGENTS.md`.

### Documentation, CI, and release automation

- **Documentation:** Crisp 60-second `README.md` walkthrough (install → `add` → terminal `expand` → SASE & Capture `Tab` demo + architecture figure) backed by concise `docs/` pages: *Quickstart*, *Template & Composition Syntax* (including explicit differences from VS Code), *Scopes & Host Profiles*, *CLI Reference* (auto-generated from `clap` and checked for zero diff in CI), *Editor Integrations (SASE, Bob Mac Capture, Neovim/VS Code)*, and *JSON Wire Contract (`schema_version: 1`)*. Ship a synthetic starter file via `snipstop init` with zero personal paths.
- **CI (`just check` + GitHub Actions on `ubuntu-latest` and `macos-latest`):** `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` (golden vectors, Unicode/emoji UTF-16 property tests, fuzzed cyclic/deep call graphs with bounded recursion and output caps, concurrent atomic-write digest conflict tests, packaged clean-HOME binary smoke tests), MSRV `1.89` check, `cargo-deny`, and generated schema/CLI-doc drift checks.
- **Release automation:** Follow the proven `sase-core` / `bob-cli` pattern: Conventional Commits + **`release-plz`** (publishing `snipstop-core` then `snipstop` to crates.io via trusted publishing and tagging `vX.Y.Z`) → **`taiki-e/upload-rust-binary-action`** building verified archives + SHA-256 checksums + shell completions for `aarch64-apple-darwin`, `x86_64-apple-darwin`, `x86_64-unknown-linux-gnu`, and `aarch64-unknown-linux-gnu` → `[package.metadata.binstall]` + automated formula bump in `bbugyi200/homebrew-tap` (`brew install bbugyi200/tap/snipstop`).

### Phased execution roadmap

Each phase ships green and useful on its own.

1. **Phase 1 — Ship `bbugyi200/snipstop` v0.1.0:** Extract and decouple `snipstop-core` (fixing literal `#[a__b]`, adding YAML 1.2 scoped config, `match: suffix`, `${1:default}`, UTF-16 offsets, transitive `required_vars`, atomic comment-preserving `yaml_edit`, `export`, and `migrate --from-sase`) + `snipstop` CLI + `golden_vectors.json` + docs, CI, and release workflows. *Gate:* `just check` green on Linux & macOS; `snipstop migrate --from-sase` dry-run classifies all 130 live SASE snippets + `--` with zero graph diagnostics and `1,224/1,224` single-line Capture parses clean.
2. **Phase 2 — Rewire `sase-core`, `sase`, and dotfiles catalog:** Depend on `snipstop-core` in `sase-core`, update both Python `sase.snippet.catalog` and Rust `macro_catalog` / `sase_macro_lsp` readers plus TUI `gt`/`gT`/`gX` writers, commit `~/.config/snipstop/snippets.yml` in `chezmoi`, and remove `ace.snippets` from `sase.yml` (adding the `sase doctor` migration hint). *Gate:* All 131 effective triggers (and 130 capitalized aliases) match pre-cutover SASE expansion and LSP completion byte-for-byte.
3. **Phase 3 — Integrate `bob-mac-capture`:** Land `SnipstopExecutableResolver`, `SnipstopCatalogStore`, and `CaptureSnippetSession` in `CaptureCore` (verified against `golden_vectors.json` under Linux `just portable-check`), wire prose-safe `Tab`/`Shift-Tab`, single-step Undo, the `⇥ 1/N` footer capsule, and the `Ctrl-G S` (`Insert Snippet…`) card, and run Mac hosted AppKit + `bench_capture` signpost gates. *Gate:* Warm `Tab` expansion ≤ 16 ms, keystroke lane p95 ≤ 50 ms (< 20% regression), exact `⌘Z` undo, and zero regression when `snipstop` binary is absent.
4. **Phase 4 — Retire Neovim manual mirror & optional TUI polish:** Wire `snipstop export --format vscode` into dotfiles LuaSnip, prune duplicated static prose triggers from `_snip_utils.lua`, remove `dot_config/sase/AGENTS.md`'s manual-sync mandate, and evaluate an optional `snipstop browse` (`ratatui`) interactive browser if terminal browsing beyond `Ctrl-G S` and `sase tui`'s `gT` is still desired.

---

## Open questions with recommended defaults

1. **Repository, library, and binary name** → **`bbugyi200/snipstop`**, crates **`snipstop-core`** and **`snipstop`** (verified clear across crates.io, PyPI, Homebrew, and macOS snippet tools; add a personal `alias snippy=snipstop` in shell dotfiles only if desired).
2. **Default Git branch** → **`main`** from initial commit.
3. **Config file path and format** → **`${XDG_CONFIG_HOME:-~/.config}/snipstop/snippets.yml`** (YAML 1.2 via `serde-saphyr`) on both Linux and macOS.
4. **Chezmoi write behavior** → **`settings.chezmoi: true`** enabled in personal dotfiles (writes atomically to `~/.local/share/chezmoi/home/dot_config/snipstop/snippets.yml` when that plain file exists and runs scoped `chezmoi apply ~/.config/snipstop/snippets.yml`; defaults to `false` for general users).
5. **Where SASE-only triggers live** → **`scopes.sase:` inside `snippets.yml`** (23 triggers), so zero static snippets remain in `sase.yml`.
6. **Macro `snippet:` projections** → **Promote the 5 zero-input prose macros** (`bea`, `beau`, `nvim`, `perf` to `snippets:`; `rchat` to `scopes.sase:`), and **keep SASE's read-only runtime macro overlay** for parameterized/plugin macros (`prs/compare` → `prs`).
7. **Multiline code fences (`cb`, `cbb`)** → **Place in `snippets:` (global)** so SASE, CLI, and Neovim share them, and **exclude multiline templates in Bob Mac Capture v1** via `--profile capture` (`single_line: true`) because `bob capture-parse` rejects non-bullet continuation lines (`invalid_child_line`).
8. **Direct `Tab` vs. picker card in Bob Mac Capture** → **Ship both:** direct `Tab` enabled by default (`capture.tab_mode: all`) behind the synchronous prose-safe sigil guard (with [single-letter word triggers excluded from direct `Tab` by default](#figure-capture-word-eligibility)), **plus `Ctrl-G S`** (`Insert Snippet…`) in the auxiliary card slot.
9. **Em dash (`--` → `—`)** → **Define in `snippets.yml` with `match: suffix`**, and **keep `--` → `—` hardcoded in `CaptureCore` as the zero-install fallback** when `snipstop` is not installed.
10. **Mac Capture integration boundary** → **Warm UTF-16 JSON snapshot (`snipstop export --profile capture --format json --offsets utf16`) + golden-tested pure-Swift `CaptureSnippetSession` in `CaptureCore`** (no Rust FFI in `Package.swift` for v1).
11. **`Escape` during an active Capture snippet session** → **Closes `Ctrl-G S` if open; otherwise hides the Capture panel immediately while retaining the active tabstop session with the draft.**
12. **`#{project}` in Bob Mac Capture v1** → **Not inferred from Bob `@route` tokens in v1**; `#{project}` snippets stay in `scopes.sase:` (`--profile capture` filters unresolved variables). Revisit route-to-project injection only if a real Capture template needs it later.
13. **Template syntax additions in v1** → **Include `${1:default}` placeholder defaults and fix literal `#[a__b]` trigger resolution**; keep single-visit semantics for repeated `$1` markers in v1.
14. **Standalone TUI (`snipstop browse`)** → **Defer to [Phase 4](#phased-execution-roadmap)**; ship the rich non-interactive CLI, `sase tui`'s `gT` panel, and Capture's `Ctrl-G S` card first.

---

## Provenance

- **Swarm reports consolidated (all read via `sase artifact read`):**
  - `snipstop_shared_snippet_engine__cdx.md` (`file:explicit:876cf626e197606d63311e9c`): `snipstop` name & crates.io check, 1,224-draft `bob capture-parse` empirical matrix, `cb`/`cbb` multiline item-split discovery, UTF-16 emoji offset discrepancy, `#[a__b]` macro-parser namespace leak, dual Python/Rust YAML reader cutover analysis, and `Ctrl-G S` auxiliary card design.
  - `snipstop_shared_snippet_engine__grk.md` (`file:explicit:bda0601317546136bf6030d6`): Capture keystroke latency & thin-client framing, retaining active tabstop sessions across `Escape` / panel hide, keeping parameterized macro projections in SASE's runtime overlay, and concise host-ownership mental model.
  - `snipstop_shared_snippet_engine__gem.md` (`file:explicit:dbd3b1baa74fb6795cacb2ce`): Two-tier `snippets:` + `scopes:` YAML schema with downward-only call invariants and transitive `required_vars` analysis (`repic` → `#[epic]`), `match: word | suffix` unifying `--` → `—`, `${1:default}` placeholders, prose-safe sigil guard, `golden_vectors.json` pure-Swift `CaptureCore` session design, `snipstop mv` call-site refactoring, and Neovim `_snip_utils.lua` VS Code export.
- **Lead primary verification this turn:**
  - `bob query` against `dev.md` (`^snippy` task text); `bob-cli` (`e4fcad51`) memory strands `glossary:capture panel`, `decisions:mac-capture-is-a-thin-client`, and `decisions:capture-keystrokes-have-latency-budgets`; direct `bob capture-parse -f json` runs confirming `invalid_child_line` on `cb`/`cbb` in both task and `%n` note modes, `unknown_directive` on `%i:`, and `pomodoro_close` on `x`.
  - `chezmoi` (`33012325`): `home/dot_config/sase/sase.yml` (124 `ace.snippets` + 6 `snippet:` macros + `bob_sase` config), `home/dot_config/sase/AGENTS.md`, and `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua` (confirming 94 of 124 explicit triggers missing).
  - `sase` (`f3c0e1ad89`) & `sase-core` (`8203e7cd`): `snippet_catalog.rs`, `snippet_session.rs`, `snippet_variables.rs`, `macro_catalog/entries.rs`, `macro_catalog/loader_sources.rs`, `Cargo.toml` (`rust-version = "1.89"`), `release-plz.toml`, `src/sase/snippet/catalog.py`, `mutation.py`, `snippet_targets.py`, and `write_targets.py`.
  - `bob-mac-capture` (`25a0677a`): `Package.swift`, `justfile` (`portable-check`), `CaptureSnippetResolver.swift`, `CaptureKeyCommandRouter.swift`, `CapturePanelController.swift`, and `docs/keyboard.md`.
  - Live HTTP checks against crates.io, PyPI, Homebrew Formulae API, and web product search verifying `snipstop` / `snipstop-core` availability and catching `sigla`'s PyPI and macOS *Sigla Expander* collisions.
- **Figures:** Authored and rendered with `@mermaid-js/mermaid-cli@12.0.0` under the PDF-mirroring configuration and visually inspected from the generated PNGs (`snipstop_shared_snippet_engine__final.{architecture,capture_tab}.{mmd,svg,png}`).
