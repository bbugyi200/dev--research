# Completing the Snipstop Migration in One Umbrella Epic

> **Research query:** How should the remaining epics to complete the snipstop migration be planned—using `snipstop_shared_snippet_engine.md` and the `dev-p` epic bead for context—as a single epic structured like `sase-1yx` that nests each required child epic inside an `xlarge` phase alongside any supporting non-`xlarge` phases, with an intuitive, reliable, and beautiful design? Critique whether this approach is a good idea or warrants a different strategy, clearly call out any justified requirement adjustments, and end with a recommended solution.

![Snipstop migration umbrella epic infographic summarizing the nine-phase Build Track and Live Track rollout across six repositories](snipstop_migration_umbrella_infographic.png)

## Bottom line

**Verdict: Build** — author **one two-track `+dev` umbrella epic** modeled on `sase-1yx`'s separation of unattended inert builds from human-gated live rollouts, adapted to Snipstop's **three-way parallel repository diamond** and **additive-first multi-host `chezmoi` cutover**.

All three researchers independently reached **Build** and converged on five core calls:

1. **Host the umbrella in `+dev`** and **leave `dev-p` (v0.1.0) as the running predecessor**—never re-nest `dev-p`. Phase 1 ([`contract`](#contract-foundation)) checks `dev-p` and waits via `/sase_monitor` if `dev-p.4`/`dev-p.5` are still finishing.
2. **Adopt `sase-1yx`'s Build Track vs. Live Track split:** `xlarge` child epics build and land tested, inert code unattended and publish structured `ROLLOUT MANIFEST` notes; smaller cumulative `/sase_gate` phases own every global binary install, `~/Applications` bundle update, and live `chezmoi` apply.
3. **Never block unattended builds on human registry setup:** If `snipstop-core 0.1.0` is not yet live on crates.io when `contract` runs, `sase-core` (`publish = false`, `git_only = true`) pins `snipstop-core` by public HTTPS git revision (`git = "https://github.com/bbugyi200/snipstop", rev = "<sha>"`), and host gates install `snipstop` from GitHub Release archives or `cargo install --git ... --rev <sha> snipstop --locked` rather than non-existent `bbugyi200/homebrew-tap`.
4. **Enforce exclusive catalog authority (no runtime merging, no engine dispatcher flag):** Once switched to `~/.config/snipstop/snippets.yml`, SASE never merges legacy `ace.snippets` entries (which resurrects deleted triggers) and never keeps a dual-engine feature flag (`decisions:rust-core-required`).
5. **Defer standalone `snipstop browse` (`ratatui` TUI) by default:** `snipstop` CLI (`list`, `show`, `graph`, `check`), SASE's `gT` panel, and Bob Mac Capture's `Ctrl-G S` card cover every active surface without adding a fourth interactive UI to the migration critical path (see [Open questions and recommended Plan Decisions](#open-questions-and-recommended-plan-decisions)).

The reports disagreed sharply on **six architectural questions**: how many `xlarge` child epics belong in the umbrella (`2` vs. `3` vs. `4`), whether the SASE and Capture child epics run sequentially or in parallel, how post-`dev-p` contract gaps in `snipstop` are repaired without repo races, whether zero-downtime `chezmoi` cutover uses a legacy `ace.snippets` runtime importer in `sase-core` or a two-step additive seed, how Neovim `LuaSnip` loads VS Code snippets (`lazy_load` vs. `load_standalone`) without breaking visual code fences or `--`, and whether retiring `chezmoi/home/dot_config/sase/*.md` requires `/sase_memory_write`. [Disagreements and lead resolutions](#disagreements-and-lead-resolutions) resolves each with primary code evidence from `snipstop 2818e27`, `LuaSnip`, `sase-nvim`, and `sase`.

### Recommended umbrella at a glance

This recommended 9-phase `+dev` umbrella runs with an `@xlarge` [land agent](#umbrella-land-agent):

- **Foundation (1 phase):** [`contract`](#contract-foundation) (`medium`, `expect_commit: false`) waits for `dev-p` via `/sase_monitor`, verifies or patches three concrete post-`dev-p.3` contract gaps in `bbugyi200/snipstop` (`$2 / $1` exit coalescing, interactive UTF-16 session + ZWJ golden traces, and scoped/suffix-safe VS Code export), dry-runs live corpus parity (`261` SASE spellings / `209` Capture spellings), and freezes `CONTRACT MANIFEST`.
- **Build Track — unattended, inert (4 phases: 3 parallel `xlarge` child epics + 1 `medium` docs phase):**
  - **[`sase-cutover`](#sase-cutover-child-epic) (`xlarge`)** in `sase-core`, `sase`, and `sase-nvim` **∥** **[`capture-integration`](#capture-integration-child-epic) (`xlarge`)** in `bob-mac-capture` **∥** **[`neovim-cutover`](#neovim-cutover-child-epic) (`xlarge`)** in `snipstop` + isolated-home verified `chezmoi` patch artifact (`file:explicit:<id>`) **→** **[`public-links`](#public-links) (`medium`)** publishing a sanitized synthetic public research edition and reciprocal links across `dev--research`, `snipstop`, and `dev`.
- **Live Track — cumulative human gates (4 phases, `expect_commit: false`):**
  - **[`rollout-seed`](#rollout-seed) (`small`)** installs `snipstop` and commits `snippets.yml` additively (`sase.yml` untouched) **→** **[`rollout-sase`](#rollout-sase) (`medium`)** upgrades SASE across hosts, [reconciles any post-seed `sase.yml` edits by digest](#figure-seed-reconciliation), and retires `ace.snippets` (with sleeping-Mac fallback) **∥** **[`rollout-capture`](#rollout-capture) (`small`)** preflights signing, installs `Bob Mac Capture.app` on Mac, and runs signpost latency checks **→** **[`rollout-finish`](#rollout-finish) (`medium`)** applies `neovim-cutover`'s verified `chezmoi` patch + 5-shim deletion, sweeps any deferred Mac items, and executes the cross-host create/edit/scope/delete proof.

```mermaid
---
title: "Which Snipstop migration phases build concurrently?"
accTitle: "Build-track dependency diamond across disjoint repositories"
accDescr: "After dev-p closes and contract freezes snipstop, sase-cutover, capture-integration, and neovim-cutover build concurrently on disjoint repositories before public-links updates docs and the research index."
config:
  layout: dagre
  flowchart:
    rankSpacing: 22
    nodeSpacing: 14
    wrappingWidth: 190
---
flowchart TD
  DEVP["`**dev-p · v0.1.0**<br/>Running predecessor`"]
  CON["`**contract · M**<br/>Freeze snipstop SHA`"]
  SASE["`**sase-cutover · XL**<br/>sase-core, sase, nvim`"]
  CAP["`**capture-integration · XL**<br/>bob-mac-capture Swift`"]
  NVIM["`**neovim-cutover · XL**<br/>VS Code export & Lua`"]
  PUB["`**public-links · M**<br/>Public edition & index`"]

  DEVP ==>|"wait close"| CON
  CON -.->|"git rev / crate"| SASE
  CON -.->|"golden JSON"| CAP
  CON -.->|"CLI export"| NVIM
  SASE -.-> PUB
  CAP -.-> PUB
  NVIM -.-> PUB

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3

  class DEVP muted
  class CON,PUB outcome
  class CON proposed
  class PUB proposed
  class SASE,CAP,NVIM focus
  class SASE proposed
  class CAP proposed
  class NVIM proposed
```

*Figure 1. Solid boxes exist today and dashed boxes/arrows are proposed by this umbrella; each arrow means the upstream phase must close first, and converging arrows into `public-links` require **all** three parallel child epics to finish before public documentation and index links are finalized. (Mermaid CLI 12.0.0, PDF-mirroring config; 684.0 × 492 px, fit 95.4%.)*

---

## Verified ground truth

Every fact below was verified against live beads and opened repository checkouts on 2026-12-18; items marked **[lead]** were discovered or confirmed during primary consolidation after `dev-p.3` landed (`snipstop 2818e27`).

| # | Verified fact | Planning & architectural implication |
| --- | --- | --- |
| **G1** | **[lead] `dev-p.1`–`dev-p.3` are `CLOSED` (`snipstop 2818e27`); `dev-p.4` (CLI) and `dev-p.5` (docs/CI/release) are `IN_PROGRESS`.** `snipstop-core` now contains `config.rs`, `yaml_edit.rs`, `export.rs`, `migrate.rs`, and `schemas/snippets.schema.json` (80 unit + 12 integration tests green under MSRV `1.89`). | Epic `depends_on` accepts sibling phase slugs only (`sase_core/src/bead/work.rs`). Phase 1 (`contract`) must read `dev-p` and hand off to `/sase_monitor` if `dev-p` is not yet `closed`, never duplicating `dev-p.4`–`dev-p.5`. |
| **G2** | **[lead] Three concrete consumer-contract gaps exist in `snipstop-core` at `2818e27`:** (a) `session.rs:126` uses `stops.values().any(...)` instead of `stops.last_key_value()`, dropping the final `index: 0` exit stop on out-of-order templates like `"$2 / $1"` (`cdx` Note #1 on `dev-p`); (b) `fixtures/golden_vectors.json` (126 lines) has 8 static expansion and 3 catalog cases, but **zero** interactive UTF-16 `session` edit/advance/retreat/nesting traces and **zero** ZWJ emoji vectors; (c) `export.rs:156` (`VsCodeSnippet`) lacks `scope: Option<String>`, exports `MatchMode::Suffix` (`--` → `—`) unconditionally, and emits repeated `$1` stops as mirrored VS Code cursors rather than Snipstop single-visit literals. | Rather than failing passively (`grk`) or letting multiple child epics edit `snipstop` concurrently, `contract` (`medium`, `expect_commit: false`) checks whether `dev-p.4`/`dev-p.5` addressed `(a)` and `(b)`, lands one surgical fix in `snipstop` if needed, and freezes `CONTRACT MANIFEST` before `sase-cutover` and `capture-integration` fan out. `neovim-cutover` is then the sole Build-Track owner of `(c)` in `snipstop`. |
| **G3** | **`bbugyi200/snipstop` has `init_pending: true`, while `+dev` owns `dev-p`, links `chezmoi` and `dev--research`, and resolves `research:` and `plan:` refs.** (`gem`, `grk`) | Host the entire umbrella and its nested child epics (`<phase-id>.1`) in **`+dev`**, opening target repos exclusively via `/sase_repo`. |
| **G4** | **`sase-core` sets `git_only = true` / `publish = false` (`release-plz.toml`), uses `cargo hakari` (`sase_workspace_hack`), and builds manylinux wheels inside Docker; `bbugyi200/homebrew-tap` returns 404.** (`gem`, `cdx`) | Pin `snipstop-core` via crates.io `"0.1"` if published or public HTTPS `git = "https://github.com/bbugyi200/snipstop", rev = "<sha>"` (works inside unauthenticated CI Docker), run `cargo hakari generate && cargo hakari manage-deps`, and install `snipstop` from GitHub Release tarballs or `cargo install --git ... --locked`. |
| **G5** | **[lead] SASE's snippet footprint spans three repos (`sase-core`, `sase`, `sase-nvim`):** ~2,557 lines in `sase-core` (`snippet_*.rs`, `loader_sources.rs`, `sase_macro_lsp/src/{catalog_cache,lsp_convert}.rs`), ~3,187 lines across ~30 Python files + 18 doc pages in `sase`, **plus** `sase-org/sase-nvim` (`README.md`, `tests/lsp_snippet_smoke.lua`, `tests/lsp_placeholder_smoke.lua`), which seeds `ace.snippets` into `sase/sase.yml`! Furthermore, `sase_macro_lsp`'s `catalog_cache.rs` currently unions helper and Rust rows (resurrecting deletions) and `lsp_convert.rs` escapes braced `${1:default}` placeholders (`cdx`). | `sase-cutover` must include **`sase-org/sase-nvim`** alongside `sase-core` and `sase` in its repo fence, switch `catalog_cache.rs` to full atomic snapshot replacement keyed by `(context, revision)`, and share `snipstop_core::export::to_vscode_snippet_body` in `lsp_convert.rs`. |
| **G6** | **Empirical corpus & Bob grammar verification (`cdx`):** Running all 124 authored `sase.yml` snippets + 6 projected macros through `sase_core_rs 0.46.9` vs. `snipstop-core` yields **260/260 byte-identical spellings** (`107` global + `23` `scopes.sase` static entries + `1` read-only parameterized `prs` macro projection + `--` suffix = **261 effective SASE spellings**). Across **2,090 filled/unfilled Capture drafts** piped to `bob capture-parse -f json` (`bob-cli e4fcad51`, grammar 51), all `209` Capture spellings (`105` canonical single-line globals) passed with zero diagnostics. Negative controls proved bare `--` is `pomodoro_shift`, `--3` is a counted shift, `🧭 @demo` shifts UTF-8 `[5,10)` to AppKit UTF-16 offset `3`, `[[My demo]]` embeds `demo` inside a wiki-link despite a leading space, and `14` Capture spellings carry only an exit stop (`index: 0`) with zero positive fields. | Capture's direct-`Tab` guard must combine left **and** right lexical prose boundaries with an exact-current-draft `bob capture-parse` UTF-8→UTF-16 semantic-span veto; `--` converts to `—` only on explicit `Tab` outside counted operators (`--3`); and the `⇥ 1/N` footer pill appears **only when positive numbered stops (`index >= 1`) exist**. |
| **G7** | **[lead] Installed `LuaSnip` (`from_vscode.lua` lines 70–115, 550–646) and `_snip_utils.lua` (440 lines, 61 triggers):** `from_vscode.lazy_load({ paths = ... })` requires a `package.json` manifest and registers **0 rows** on a bare `.code-snippets` directory (`cdx`). Conversely, `load_standalone({ path = ..., lazy = true, fs_event_providers = { autocmd = true, libuv = true } })` accepts a non-existent path at startup, honors per-snippet `"scope"` (`respect_scope = true`), and live-reloads atomic file replacements via libuv without duplicates. In `_snip_utils.lua`, `--` (`priority = 1001`) expands to a `---/---` fenced section, and **both `cb` and `cbb` wrap visual selections via `d(2, M.get_visual())` (`store_selection_keys = "<Tab>"`)** alongside dynamic autosnippets (`@e`, `@u`, `@@u`, `@U`, `@@U`) and 28 local-only helpers. | Use `load_standalone` over an atomically written `.code-snippets` cache carrying `"scope": "markdown,codecompanion,bugged,yaml"`, omit `MatchMode::Suffix` (`--`), and **exclude `cb`, `cbb`, and reserved Lua-dynamic triggers** from VS Code export so visual-selection code fencing and `---/---` remain 100% intact. |
| **G8** | **[lead] `chezmoi/home/dot_config/sase/` contains five identical 189-byte manual-mirror shims (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `OPENCODE.md`, `QWEN.md`) and NO `memory/` directory.** Verified against `sase/src/sase/finalizers/commit_memory_guard.py` (`_classify_changed_path` → `"other"`) and `sase memory list` (home memory lives under `~/sase/memory/`, with zero snippet notes). | Delete **all five** shims together during the final `chezmoi` rollout gate. No `sase/memory/` edit or memory Plan Decision is required. |
| **G9** | **Multi-host `chezmoi` & Mac Capture operational constraints (`gem`, `cdx`):** `chezmoi/AGENTS.md` mandates `chezmoi update -a --force` after every commit, and `sase.yml` is shared across `athena`, `apollo`, and `mac` (`kellys_mbp`, which sleeps lid-closed). `bob-mac-capture` requires Linux `just portable-check`, `Scripts/macos-ci-check`, exact-SHA `macos-26` CI green, and local signing (`Scripts/install.sh` exits `77`/`78` over SSH when the Mac login keychain is locked). | Never commit live `chezmoi/home/` changes on the Build Track. Seed `snippets.yml` additively first (`rollout-seed`), defer `sase.yml` retirement until host upgrades verify parity (retaining `ace.snippets` if `mac` is asleep), and give Mac Capture its own retryable gate (`rollout-capture`). |
| **G10** | **`public_research_links.md` hygiene (`gem` G11) & current SASE host primitives (`gem` G6–G7):** `snipstop_shared_snippet_engine.md` cites personal trigger names, local `~/bob` paths, and `research:` refs forbidden in public repo docs. In current SASE (`plan_validate.py`, `commit_expectation_plan.py`, `model_request.py`), `expect_commit: false` sets commit expectation to `optional`, omitting `gate_timeout_seconds` waits indefinitely (`timeout = None`), `decisions:` caps at `5`, and `> 5` phases routes the land agent to `@xlarge`. | `public-links` must author a clean synthetic **public research edition** before adding two-way links; prep and rollout gates must set `expect_commit: false` and omit `gate_timeout_seconds`. |

---

## Disagreements and lead resolutions

| Question | `cdx` | `grk` | `gem` | Lead resolution & rationale |
| --- | --- | --- | --- | --- |
| **1. Number of `xlarge` child-epic phases** | **3 `xlarge`** (`sase`, `capture`, `editors` including terminal browse choice) + 7 `medium` phases. | **2 `xlarge`** (`engine`, `capture`); demotes `neovim` and `links` to `small`; drops `browse`. | **4 `xlarge`** (`sase-cutover`, `capture-integration`, `neovim-cutover`, plus optional `browse-tui` defaulting to `no`) + 6 `S`/`M` phases. | **3 `xlarge` child epics (`sase-cutover`, `capture-integration`, `neovim-cutover`) + 6 `S`/`M` phases (9 phases total).** `grk`'s `small` sizing for Neovim underestimated the post-`dev-p.3` `export.rs` gaps (`scope`, suffix filtering, repeated `$1`), `lazy_load` failure, visual-selection `cb`/`cbb` preservation, and `sase-macro-lsp` overlap checks. Conversely, `gem`'s default-off `browse-tui` `xlarge` phase spawns an `@xlarge` `#plan` worker just to write `DEFERRED` on a non-migration feature; drop `snipstop browse` from the migration umbrella (`decisions:corpus-before-mechanism`). |
| **2. Parallel vs. serial SASE & Capture builds** | **Parallel** after `baseline` (`sase` also waits on `distribution`). | **Serial** (`engine` → `capture`) so `engine` tests session APIs first and `capture` appends session vectors to `snipstop`. | **Parallel** right after `prep` across 100% disjoint repos. | **Parallel right after `contract` (`sase-cutover` ∥ `capture-integration` ∥ `neovim-cutover`).** Putting `session.rs` exit-coalescing repair and `golden_vectors.json` UTF-16 session traces in Phase 1 (`contract`) freezes `snipstop-core` *once* before fan-out, giving full three-way build parallelism with zero moving APIs or cross-child repo contention. |
| **3. Zero-downtime SASE catalog cutover** | Switch readers before retiring data; reconcile digests; exclusive authority. | Add a **legacy `ace.snippets` + macro runtime importer** inside `sase-core`, then swap `sase.yml` → `snippets.yml` in one `chezmoi` commit and file a follow-up to delete the importer next minor. | **Two-step additive `chezmoi` cutover** (`rollout-seed` adds `snippets.yml` leaving `sase.yml` intact; `rollout-sase` retires `ace.snippets` after hosts upgrade, keeping fallback if Mac is asleep). | **Two-step additive `chezmoi` cutover (`gem`) + pre-retirement `sase.yml` digest reconciliation (`cdx`), with NO legacy runtime importer in `sase-core`.** `grk`'s single-commit `sase.yml` deletion breaks any sleeping Mac or lagging `apollo` checkout that runs `chezmoi update` before upgrading `sase`, and leaves dead importer code behind. Additive seeding gives zero downtime everywhere, lets `sase-core` delete all 2,557 legacy Rust lines cleanly in one pass, and eliminates any post-umbrella cleanup epic. |
| **4. Neovim `LuaSnip` loader & Build-Track `chezmoi` safety** | Use **`load_standalone`** (`lazy_load` loads 0 rows without `package.json`); preserve `cb`/`cbb` visual wrapping and `--` (`1001`); prepare patch in disposable home. | Single `small` phase committing directly to `chezmoi` after `catalog`. | Use `lazy_load` with a generated `--vscode-bundle` `package.json`; paste unified diff in `ROLLOUT MANIFEST` note and commit in `rollout-finish`. | **Use `load_standalone` with per-entry `"scope"` (`cdx`, verified in `from_vscode.lua`), preserve `cb`/`cbb` `get_visual()` + `--` (`1001`), and register the verified `chezmoi` patch via `sase artifact create` (`file:explicit:<id>`) rather than pasting a 400-line diff into a bead note.** Keeps `chezmoi` 100% untouched on the Build Track while giving `rollout-finish` an immutable, `git am --3way`-ready patch artifact tested under `chezmoi`'s `just check` and headless Neovim. |
| **5. `chezmoi/home/dot_config/sase/*.md` retirement** | Found all 5 files; check provenance before invoking `/sase_memory_write`. | Mentioned only `AGENTS.md`; routed through `/sase_memory_write`. | Verified all 5 files are standalone 189-byte shims outside `sase/memory/`; delete all 5 directly. | **Delete all 5 shims (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `OPENCODE.md`, `QWEN.md`) in `rollout-finish` without `/sase_memory_write` (`gem`, verified via `commit_memory_guard.py` and `sase memory list`).** |
| **6. Public research links (`public_research_links.md`)** | Run in `retire` after integrations land; keep synthetic examples. | Run in Phase 2 (`links`) right after `contract`, linking existing design report directly. | Run in `public-links` (`medium`) after build epics land, authoring a **sanitized synthetic public edition** first (`G11`). | **Run `public-links` (`medium`) after all 3 child epics finish, authoring a sanitized synthetic public research edition first (`gem` + `cdx`).** Linking `snipstop_shared_snippet_engine.md` directly would violate `public_research_links.md`'s ban on personal triggers, local `~/bob` paths, and `research:` refs, and running after `neovim-cutover` avoids racing on `bbugyi200/snipstop` and documents final CLI flags accurately. |

---

## Critique of the plan and alternative approaches

### Why one umbrella epic is the right structure

Completing the Snipstop migration is not a single-repository feature—it is a coordinated **six-repository, four-language, three-host cutover** across `bbugyi200/snipstop` (Rust), `sase-org/sase-core` (Rust/PyO3/LSP), `sase-org/sase` (Python/Textual), `sase-org/sase-nvim` (Lua LSP smoke), `bobs-org/bob-mac-capture` (Swift/AppKit), `bbugyi200/dotfiles` (`chezmoi` YAML/Lua), and `bbugyi200/dev--research` across `athena`, `apollo`, and `mac`.

Nesting the remaining child epics inside one `+dev` umbrella modeled on `sase-1yx` (with adaptations) solves three real failure modes:

1. **Eliminates human relay scheduling:** Bryan does not have to watch `dev-p` close, launch SASE cutover, wait to launch Mac Capture, and remember Neovim mirror cleanup and public research links days later.
2. **Decouples unattended engineering from live editor risk:** The dangerous moment is not compiling Rust or Swift—it is changing what `Tab` inserts in the editors Bryan uses all day or deleting `ace.snippets` while a laptop is asleep. Inert `xlarge` child epics let 95% of the work complete unattended while four small, cumulative gates give Bryan explicit control and instant rollback at each host switch.
3. **Guarantees a single frozen contract:** `CONTRACT MANIFEST`, `SEED MANIFEST`, and per-child `ROLLOUT MANIFEST` notes lock exact commit SHAs, `golden_vectors.json` hashes, and catalog digests across all consumers.

Where **blindly copying `sase-1yx` would fail** is copying its linear build chain (`dispatch` → `enforcement` → `real-mix` → `delight`) or hosting in `+sase`. `sase-1yx`'s epics layered sequentially onto the same orchestration pipeline; Snipstop's consumers sit in disjoint repositories that can and should build concurrently once [`contract`](#contract-foundation) freezes `snipstop`.

### Rejected alternatives

| Alternative | Why rejected |
| --- | --- |
| **A. Three peer top-level epics across `+sase`, `+bob`, and `+chezmoi`** | Cross-project bead dependencies fail SASE work-plan builds (`G1`); loses shared `CONTRACT MANIFEST` / `SEED MANIFEST` coordination; forces manual relay; routinely strands Neovim cleanup and public links. |
| **B. One flat 18-phase epic with no `xlarge` children** | Violates `sase_sizes.md`: `dev-p.4`–`dev-p.5` are still landing as this umbrella is planned, so each subsystem planner (`sase-cutover`, `capture-integration`, `neovim-cutover`) needs its own `#plan` pass against the actual frozen `CONTRACT MANIFEST` SHA before splitting coding phases. |
| **C. Host in `+snipstop` or `+sase`** | `snipstop` has `init_pending: true` (`G3`), and `+sase` neither links `chezmoi` nor resolves `+dev` `research:` refs (`bob_loop_umbrella.md`). |
| **D. Long-lived SASE feature flag or runtime legacy `ace.snippets` importer** | Violates `decisions:rust-core-required`, keeps 2,557 lines of legacy code or an extra parser alive just to bridge a transition that additive `snippets.yml` seeding handles cleanly with zero code debt, and still breaks sleeping hosts if `ace.snippets` is deleted prematurely. |
| **E. Mutate `chezmoi/home/` directly inside Build-Track child epics** | `chezmoi/AGENTS.md` mandates `chezmoi update -a --force` on commit (`G9`), which would mutate live `$HOME` unattended and race Live-Track gates on `chezmoi` `master`. |

---

## Justified requirement adjustments

| # | Baseline from `dev-p` follow-ups / brief | Recommended adjustment | Justification |
| --- | --- | --- | --- |
| **A1** | Nest all Snipstop work inside the umbrella | **Keep `dev-p` (v0.1.0) as the un-nested predecessor; wait via `/sase_monitor` and harden post-`dev-p` consumer contracts in Phase 1 (`contract`)** | `dev-p` is already running (`dev-p.1`–`dev-p.3` closed at `2818e27`). Re-nesting v0.1.0 would race active workers, while `contract` cleanly fixes/verifies `$2 / $1` exit coalescing and UTF-16 session golden traces once before fan-out (`G1`, `G2`). |
| **A2** | Sequential Follow-up Epics `2 → 3 → 4` | **Run all three `xlarge` child epics (`sase-cutover`, `capture-integration`, `neovim-cutover`) in parallel right after `contract`** | Once `contract` freezes `snipstop`, their writable repos are 100% disjoint (`sase-core`+`sase`+`sase-nvim` vs. `bob-mac-capture` vs. `snipstop` VS Code exporter + scratch `chezmoi` patch artifact), cutting Build-Track wall-clock time dramatically. |
| **A3** | Rewire SASE and flip `chezmoi` `sase.yml` inside Epic 2 | **Keep `sase-cutover` inert, include `sase-org/sase-nvim`, and split live catalog rollout into additive `rollout-seed` + digest-reconciled `rollout-sase`** | Prevents `sase-nvim` CI breakage (`G5`), avoids losing post-seed snippet edits (`cdx`), and guarantees zero snippet downtime across `athena`, `apollo`, and a sleeping `mac` without a legacy importer (`G9`). |
| **A4** | Bundle Neovim mirror retirement, public links, and optional `snipstop browse` into one Epic 4 | **Dedicate `neovim-cutover` (`xlarge`) to VS Code export + LuaSnip `load_standalone` + 5-shim cleanup, move `public-links` to a post-build `medium` phase, and drop `snipstop browse` from the migration umbrella** | Gives Neovim honest `xlarge` engineering (`scope`, suffix filtering, `cb`/`cbb` visual-wrap preservation, `file:explicit:` patch artifact), keeps `public-links` right-sized (`medium`), and avoids wasting an `@xlarge` `#plan` turn on a default-off TUI (`G7`). |
| **A5** | Remove `chezmoi/home/dot_config/sase/AGENTS.md` via `/sase_memory_write` | **Delete all five identical shims (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `OPENCODE.md`, `QWEN.md`) directly in `rollout-finish`** | Removing only `AGENTS.md` leaves 4 stale provider shims behind, and none of the 5 live under `sase/memory/` (`G8`). |
| **A6** | Link `snipstop_shared_snippet_engine.md` directly per `public_research_links.md` | **Publish a sanitized synthetic public research edition in `dev--research` before adding reciprocal links** | `snipstop_shared_snippet_engine.md` contains personal trigger names, `~/bob` paths, and `research:` refs forbidden in public repository documentation (`G10`). |

---

## Open questions and recommended Plan Decisions

Every open reviewer choice has an explicit recommended default below. The first three belong directly in the umbrella plan's `decisions:` YAML frontmatter (well within SASE's 5-decision limit, as noted in [Verified ground truth](#verified-ground-truth)):

```yaml
decisions:
  child_plans:
    ask: Should each xlarge phase's child epic plan auto-approve with its defaults under standard autonomy?
    choices:
      auto: Child epics start immediately and land inert; human review focuses on the four live rollout gates
      review: Sets autonomy.roles.epic_phase to tale in +dev until land so every child plan pauses for review
    default: auto
    why: No child epic can mutate live $HOME or global installs without a rollout gate, matching sase-1yx.
  sase_core_dep:
    ask: May sase-core pin snipstop-core by public HTTPS git revision if v0.1.0 is not yet on crates.io?
    choices:
      auto_git_or_crates: Use crates.io "0.1" when published, otherwise pin HTTPS git rev at the contract SHA
      crates_io_only: Pause sase-cutover behind a gate until snipstop-core 0.1.0 is published on crates.io
    default: auto_git_or_crates
    why: sase-core does not publish to crates.io (git_only = true), so HTTPS git pinning keeps builds and CI wheels unattended.
  mac_offline_policy:
    ask: If the Mac is asleep during rollout-sase, should ace.snippets remain in sase.yml until Mac updates?
    choices:
      keep_fallback: Retain ace.snippets (ignored by upgraded SASE) until Mac updates and sweep in rollout-finish
      retire_now: Remove ace.snippets from sase.yml as soon as athena and apollo pass 261-spelling parity
    default: keep_fallback
    why: Prevents a sleeping Mac from losing SASE snippets if chezmoi updates before its sase binary upgrades.
```

> [!NOTE]
> **What about `snipstop browse` (`ratatui` TUI)?**
> **Recommended default: Omit from this migration umbrella** and evaluate as a standalone future feature task only if daily use of `snipstop list`/`show`/`graph`, SASE's `gT` panel, and Capture's `Ctrl-G S` card reveals an unmet discovery gap. *Only* if the planner explicitly wishes to expose an opt-in reviewer toggle inside the umbrella, add a 4th decision `browse_tui` (`default: "no"`, choices `"no"` vs. `"yes"`) gating an optional phase after `neovim-cutover`—never default it to `"yes"`.

### Additional settled defaults

These defaults are settled for `research.79.plan` and should not be re-asked as Plan Decisions:

- **Host project:** `+dev` (`bbugyi200/dev`).
- **Frozen `dev-p` product calls (carry forward unchanged):** `snipstop` / `snipstop-core`, YAML 1.2 at `~/.config/snipstop/snippets.yml`, `settings.chezmoi: true` in Bryan's dotfiles (public default `false`), `scopes.sase` for the 23 SASE-only triggers, 5 zero-input prose macros promoted + `prs/compare` retained on SASE's read-only macro overlay, `settings.capture.tab_mode: all` behind the prose-safe guard, `--` → `—` as `match: suffix` + hardcoded zero-install Capture fallback, pure-Swift `CaptureCore` over warm UTF-16 JSON (`schema_version: 1`), `Escape` hiding Capture while preserving the draft's active tabstop session, `${1:default}` placeholders, literal `#[a__b]` calls, and MSRV `1.89`.
- **Neovim VS Code export scope & exclusions:** Scope exported snippets to `markdown,codecompanion,bugged,yaml`; omit `MatchMode::Suffix` (`--`) by default; exclude `cb`, `cbb` (`get_visual()` visual wrapping), and reserved Lua-dynamic triggers so `_snip_utils.lua` retains editor-specific capabilities cleanly.

---

## Experience and polish bar

Design bar for an "Intuitive, Reliable, Beautiful" rollout across every surface:

### SASE TUI and CLI

Surfaces: `gt` / `gT` / `gX` and `sase snippet`.

- One focusable **Scope** field (`Global · shared with Capture` vs. `SASE only`) showing the resolved destination path in details, with an automatic smart default (`SASE only` when the composed template contains `#{var}`, `%`/`#` directives, or non-fence multiline bodies; `Global` otherwise—always preserving explicit user overrides).
- Live capability badge using words as well as color: `Capture ✓ · 1 field`, `Global · Capture skips multiple lines`, `SASE only`, or `Macro · read only` (with jump-to-source on macro projections).
- Stale-digest conflict safety: concurrent edits never silently overwrite; the modal retains the user's body, caret, and scope and offers Reload / Review diff. On partial `chezmoi` failure, report `"Source saved · apply failed"` with safe retry.

### Bob Mac Capture

Surfaces: `Tab`, `Shift-Tab`, `⌘Z`, and `Ctrl-G S`.

- Sub-10 µs warm in-memory lookup off an immutable background-refreshed UTF-16 snapshot—zero per-keystroke subprocesses or disk I/O, zero error chrome inside the draft, and silent `--` → `—` fallback if `snipstop` is absent.
- Strict key-priority rule: IME marked text, armed type leads, record cards, active completions, and reopen chips always win first; then exact prose-guarded trigger or `--` suffix expansion (including nested child triggers inside an active field, up to depth 8); then active field advance; then existing bullet indent and focus traversal. `Shift-Tab` retreats active stops, consumes at field 1, and outdents bullets only when no session is active.
- Single-step `⌘Z` Undo (`breakUndoCoalescing()` on both sides restores the literal trigger and selection in one press), zero literal `$1` markers ever painted, a quiet `⇥ 1/N` footer capsule (and VoiceOver `"Field 1 of N"`) shown **only** when positive numbered fields remain, and **`Ctrl-G S`** (`Edit → Insert Snippet…`) opening a 5-row searchable card in the existing auxiliary slot that preserves panel height and the draft's eye line.

[The Capture Tab-priority diagram](#figure-capture-tab) traces the proposed decision path from higher-priority input controls through prose-guarded expansion and active-field advance to bullet indentation and focus traversal.

<div id="figure-capture-tab">

```mermaid
---
title: "When would Tab expand a snippet in Mac Capture?"
accTitle: "Proposed Mac Capture Tab priority"
accDescr: "Existing input handlers have priority. A safe exact trigger or dash suffix can expand even inside a field. Otherwise Tab advances an active field before falling back to bullet indentation or focus navigation."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 12
    wrappingWidth: 268
---
flowchart TD
  FIRST{{"`**Higher-priority input?**`"}}
  HANDLER["`**Existing handler**<br/>Such as active completion`"]
  GUARD["`**Proposed prose checks**<br/>Caret only, both boundaries,<br/>no protected overlap`"]
  MATCH{{"`**Safe exact match?**`"}}
  EXPAND["`**Expand snippet**<br/>May nest in a field`"]
  FIELD{{"`**Active field?**`"}}
  NEXT["`**Advance**<br/>Next field or exit`"]
  EDITOR["`**Editor navigation**<br/>Indent or move focus`"]
  FIRST -.->|"No"| GUARD
  FIRST -.->|"Yes"| HANDLER
  GUARD -.-> MATCH
  MATCH -.->|"Yes"| EXPAND
  MATCH -.->|"No"| FIELD
  FIELD -.->|"Yes"| NEXT
  FIELD -.->|"No"| EDITOR
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class GUARD,HANDLER,NEXT,EDITOR focus
  class FIRST,MATCH,FIELD decision
  class EXPAND outcome
  class FIRST,HANDLER,GUARD,MATCH,EXPAND,FIELD,NEXT,EDITOR proposed
```

_After existing controls get priority, a safe trigger or double-hyphen suffix can expand inside a field before Tab advances it._

</div>

### Neovim LuaSnip

- `load_standalone` with `lazy = true` and `libuv = true` hot-reloads atomic VS Code export updates in `markdown`, `codecompanion`, `bugged`, and `yaml` without polluting code buffers, clobbering `---/---` (`--`) or visual `cb`/`cbb` wrapping, or duplicating `sase-macro-lsp` completions.

### Live rollout gates

- Four calm, plainly titled, cumulative `/sase_gate` turns (`Go live 1`–`Go live 4`) with indefinite timeout, repeatable read-only `show_diff` / `show_status` inspection actions, graceful sleeping-Mac / locked-keychain deferral, and one ✅ confirmation per gate ending with a 30-second "try this now" check.

```mermaid
---
title: "How does additive seeding prevent snippet loss across hosts?"
accTitle: "Zero-downtime multi-host chezmoi cutover"
accDescr: "Gate 1 adds snippets.yml while leaving ace.snippets intact. Gate 2 upgrades SASE and checks whether all hosts updated before retiring ace.snippets, keeping fallback if Mac is asleep until Gate 4."
config:
  layout: dagre
  flowchart:
    rankSpacing: 16
    nodeSpacing: 18
    wrappingWidth: 230
---
flowchart TD
  BASE["`**Today's baseline**<br/>sase.yml owns 130 triggers`"]
  SEED["`**Gate 1: rollout-seed**<br/>Add snippets.yml only`"]
  UPG["`**Gate 2: rollout-sase**<br/>Upgrade SASE & reconcile`"]
  QHOST{{"`**Every host upgraded?**`"}}
  RET["`**Retire ace.snippets**<br/>Clean sase.yml now`"]
  KEEP["`**Retain fallback**<br/>Old Mac keeps sase.yml`"]
  FIN["`**Gate 4: rollout-finish**<br/>Neovim, 5 shims, sweep`"]

  BASE ==>|"zero deletion"| SEED
  SEED -.->|"Capture & CLI ready"| UPG
  UPG -.->|"261 spellings match"| QHOST
  QHOST -.->|"Yes"| RET
  QHOST -.->|"Mac asleep"| KEEP
  RET -.-> FIN
  KEEP -.->|"sweep on wake"| FIN

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3

  class BASE,SEED,UPG,KEEP focus
  class SEED proposed
  class UPG proposed
  class KEEP proposed
  class QHOST decision
  class QHOST proposed
  class RET,FIN outcome
  class RET proposed
  class FIN proposed
```

*Figure 2. Gate 1 seeds `~/.config/snipstop/snippets.yml` additively so Capture, the CLI, and upgraded SASE hosts work immediately while un-upgraded hosts keep reading `sase.yml`; converging arrows into Gate 4 mean **either** branch completes the final sweep once every host is online. (Mermaid CLI 12.0.0, PDF-mirroring config; 574.1 × 720 px, fit 100.0%.)*

---

## Recommended solution and 9-phase umbrella blueprint

### Phase manifest

In exact `sase plan validate` topological order, every `depends_on` entry names only earlier-listed sibling phase slugs, every non-overlapping writable repo fence prevents concurrent push conflicts, and every command/gate phase sets `expect_commit: false` (`mode=optional`):

| # | Phase ID | Track | Size | `expect_commit` | `depends_on` | Writable repo fence | Accountable deliverable |
| ---: | --- | --- | --- | --- | --- | --- | --- |
| 1 | `contract` | Foundation | `medium` | `false` | `[]` | `snipstop` *(only if contract patch needed)* | Wait for `dev-p` close via `/sase_monitor`; verify/patch `$2 / $1` exit coalescing + UTF-16 session/ZWJ golden traces in `snipstop`; probe crates.io & hosts; verify 261-spelling dry-run; post `CONTRACT MANIFEST`. |
| 2 | `rollout-seed` | Live | `small` | `false` | `[contract]` | `chezmoi` *(gated additive `snippets.yml`)*, host installs | **Gate 1:** Install `snipstop` on `athena`/`apollo`/`mac` (best-effort) + commit additive `home/dot_config/snipstop/snippets.yml` (`sase.yml` untouched); post `SEED MANIFEST`. |
| 3 | `sase-cutover` | Build | `xlarge` | *(planner)* | `[contract]` | `sase-core`, `sase`, `sase-nvim` | **Child Epic 1:** Embed `snipstop-core`, cut over Rust/LSP/Python readers & atomic writers, add TUI Scope toggle + Capture badge, `sase doctor` retired-config check, 18 docs + `sase-nvim` smoke tests; emit `ROLLOUT MANIFEST`. |
| 4 | `capture-integration` | Build | `xlarge` | *(planner)* | `[contract]` | `bob-mac-capture` | **Child Epic 2 (parallel with #3, #5):** Pure-Swift `CaptureCore` store/session/prose guard replaying `golden_vectors.json` + AppKit `Tab`/`Shift-Tab`, 1-step `⌘Z`, `⇥ 1/N` pill, `Ctrl-G S` card, `macos-26` CI green; emit `ROLLOUT MANIFEST`. |
| 5 | `neovim-cutover` | Build | `xlarge` | *(planner)* | `[contract]` | `snipstop` *(VS Code exporter)* + `file:explicit:` patch artifact | **Child Epic 3 (parallel with #3, #4):** Add `--vscode-scope`, `--exclude`, suffix omission & single-visit `$1` to `snipstop export`; verify `load_standalone`, `_snip_utils.lua` prune (`cb`/`cbb`/`--` kept), & 5-shim removal in scratch `$HOME`; register `git format-patch` artifact. |
| 6 | `public-links` | Build | `medium` | `true` | `[sase-cutover, capture-integration, neovim-cutover]` | `dev--research`, `snipstop` *(docs)*, `dev` | Author sanitized synthetic public research edition (`G10`), add `bbugyi200/snipstop` to `202612/public_repositories.md`, `snipstop/README.md` + `docs/`, and `dev/README.md`; pass all 4 `public_research_links.md` checks. |
| 7 | `rollout-sase` | Live | `medium` | `false` | `[sase-cutover, rollout-seed]` | `chezmoi` *(gated `sase.yml`)*, host SASE installs | **Gate 2 (cumulative):** Reconcile any post-seed `sase.yml` edits, upgrade `sase` + `sase-core` + `LSP` + `sase-nvim` across hosts, verify 261-spelling parity, and retire `ace.snippets` + 5 prose macros (or retain fallback if Mac asleep). |
| 8 | `rollout-capture` | Live | `small` | `false` | `[capture-integration, rollout-seed]` | Mac app & binary install *(gated, zero `chezmoi` writes)* | **Gate 3 (cumulative, parallel-safe with #7):** Preflight `install.sh --check-signing`, build/sign/install `Bob Mac Capture.app` on `mac`, verify signpost latency budgets + missing-binary `--` fallback (graceful sleep/keychain deferral). |
| 9 | `rollout-finish` | Live | `medium` | `false` | `[neovim-cutover, public-links, rollout-sase, rollout-capture]` | `chezmoi` *(gated)*, host `snipstop` refresh | **Gate 4 (cumulative):** Upgrade `snipstop` for `--vscode-scope`, apply `neovim-cutover` `file:explicit:` patch + 5-shim deletion (and any deferred Mac/`sase.yml` sweep), and run cross-host create/edit/scope/delete acceptance proof. |

---

### Phase and child-epic specifications

#### Contract foundation

Phase `contract` (`medium`, `expect_commit: false`, `depends_on: []`).

1. **Wait for `dev-p`:** Run `sase bead read dev-p -r "Check v0.1.0 completion"`. If not `closed`, stage `/sase_monitor` waiting on `dev-p`—never poll or reimplement `dev-p`.
2. **Verify & harden `bbugyi200/snipstop`:** Open `snipstop` via `/sase_repo`. Confirm `migrate --from-sase`, `export --profile capture --format json --offsets utf16` (`schema_version: 1`), `export --format vscode`, `snipstop-core` atomic `yaml_edit`, MSRV `1.89`, and `just check`. Inspect `session.rs` and `fixtures/golden_vectors.json`:
   - If `"$2 / $1"` still drops the final `index: 0` exit stop at offset `3`, fix `session.rs` to check `stops.last_key_value()` (last stop in visit order) rather than `stops.values().any(...)`, preserving `"$1"` single-stop coalescing.
   - If `fixtures/golden_vectors.json` still lacks a `session` array or ZWJ emoji cases, append deterministic UTF-16 session event traces (`expand_rich`, `apply_edit`, `advance`, `retreat`, nested child expansion, exit, cancel) plus joined-emoji (`👨‍👩‍👧‍👦`) vectors and assert them in `tests/golden_vectors.rs`.
   - If either fix was needed, run `just check` and commit `snipstop` via `/sase_final` (or push within phase verification); otherwise leave `snipstop` clean (`expect_commit: false`).
3. **Dry-run corpus & probe environment:** Probe crates.io for `snipstop-core 0.1.0` (`sase_core_dep` in [Plan Decisions](#open-questions-and-recommended-plan-decisions)), run an isolated temp-dir `snipstop migrate --from-sase --add-em-dash` against `chezmoi/home/dot_config/sase/sase.yml` verifying `107` global + `23` `scopes.sase` + `1` `prs` overlay (`261` SASE spellings, `209` Capture spellings, zero diagnostics, structural digests only—zero snippet bodies in bead notes), probe `athena`/`apollo`/`mac` reachability, apply `child_plans = review` if selected, and record **`CONTRACT MANIFEST`** (pinned `snipstop` SHA, `golden_vectors.json` SHA-256, Cargo dependency spec, corpus counts & SHA-256 digests, host inventory).

#### Rollout seed

Phase `rollout-seed` (`small`, `expect_commit: false`, `depends_on: [contract]`).

- Generate `home/dot_config/snipstop/snippets.yml` (`# yaml-language-server` schema header, `settings.chezmoi: true`, `settings.capture.tab_mode: all`, `# keep-sorted` blocks) in a scratch `chezmoi` clone and verify `chezmoi`'s `just check` + `snipstop check --scope sase` + `snipstop check --profile capture`.
- Stage `/sase_gate` (**"Go live 1: Install `snipstop` & seed additive `snippets.yml`"**; indefinite timeout, `branches.failed`, repeatable `show_diff`).
- On approve: install `snipstop` at the `CONTRACT MANIFEST` SHA across reachable hosts (`athena`, `apollo`, best-effort `mac`), commit **only** additive `home/dot_config/snipstop/snippets.yml` in `chezmoi` (`sase.yml` untouched), run `chezmoi update -a --force`, record **`SEED MANIFEST`** (`snippets.yml` digest + baseline `sase.yml` `ace.snippets` digest), and send one ✅ confirmation. On reject: mark deferred for cumulative carry-forward.

#### SASE cutover child epic

Phase `sase-cutover` (`xlarge`, `depends_on: [contract]`) — Child Epic 1.

- **Fence:** `sase-org/sase-core`, `sase-org/sase`, `sase-org/sase-nvim` (zero `chezmoi` edits).
- **Required seams for child planner (4–5 `medium` phases):**
  1. **`sase-core` engine delegation:** Add `snipstop-core` (`CONTRACT MANIFEST` spec) + `cargo hakari generate && cargo hakari manage-deps`; replace `snippet_catalog.rs`, `snippet_session.rs`, and `snippet_variables.rs` with `snipstop-core` while keeping existing PyO3 signatures working and exposing rich `PlannedStop` lengths + atomic scoped YAML mutation/check bindings.
  2. **Rust loaders & `sase-macro-lsp`:** Rewire `macro_catalog::loader_sources::load_user_snippets` and `sase_macro_lsp::catalog_cache` to load `snippets.yml` (`scopes: ["sase"]`) + explicit opt-in project `.snipstop.yml` (never walking untrusted working directories without explicit project config) + read-only `macros:` `snippet:` base layer (`prs/compare` → `prs`). Replace full LSP snapshots atomically keyed by `(context, revision)` (fixing union-across-revisions deletion resurrection) and use `snipstop_core::export::to_vscode_snippet_body` in `lsp_convert.rs` so `${1:default}` and suffix `--` → `—` work in LSP completions.
  3. **Python catalog, CLI, TUI & `sase doctor`:** Ratchet `sase-core-revision.txt`, delete `snippet_config_yaml.py` and duplicate Python parsers, watch `snippets.yml`'s parent directory off the UI thread for atomic rename/create/delete, add `--scope` to `sase snippet`, add the **Scope toggle** + smart default + Capture-eligibility badge + stale-digest conflict dialog to `gt`/`gT`/`gX` (preserving macro authoring in `gX` and targeted `chezmoi apply` when `settings.chezmoi: true`), remove `ace.snippets` / `ace.snippet_config_path` from defaults and JSON schema, and add a `checks_config_retired.py` diagnostic in `sase doctor` (migration hint if `snippets.yml` absent; non-fatal ignored-key notice if `snippets.yml` present; zero silent merging).
  4. **Docs, `sase-nvim` smoke fixtures & parity proof:** Update all ~18 `sase/docs/` pages, update `sase-org/sase-nvim` (`README.md`, `tests/lsp_snippet_smoke.lua`, `tests/lsp_placeholder_smoke.lua`) to seed Snipstop config instead of `ace.snippets`, prove 261-spelling byte-for-byte parity on temp fixtures, pass `sase tool run check` + `just docs-check` across all three repos, and post `ROLLOUT MANIFEST · sase-cutover`.

#### Capture integration child epic

Phase `capture-integration` (`xlarge`, `depends_on: [contract]`) — Child Epic 2.

- **Fence:** `bobs-org/bob-mac-capture` ONLY.
- **Required seams for child planner (4–5 `medium` phases):**
  1. **`CaptureCore` resolver & background snapshot store:** Move `CaptureSnippetResolver` into pure-Swift `Sources/CaptureCore/`; add `SnipstopExecutableResolver` (Settings override + `~/.cargo/bin`, `~/bin`, `/opt/homebrew/bin`, `/usr/local/bin`; no login shell) and `SnipstopCatalogStore` running `snipstop export --profile capture --format json --offsets utf16` off the main thread on launch, Recheck, parent-dir watch, and dirty re-show (bounded bytes/timeout, single in-flight generation, strict UTF-16/surrogate validation, last-good stale retention on bad edit, silent `--` → `—` fallback when binary/file absent). Vendor `CONTRACT MANIFEST`'s `golden_vectors.json` into `Tests/CaptureCoreTests/Fixtures/`.
  2. **Pure-Swift `CaptureSnippetSession` & prose-safe guard:** Replay 100% of `golden_vectors.json` expansion + interactive UTF-16 session traces (depth-8 nested stack, `${1:default}`, coalesced last-visited exit, UTF-16 edit delta remapping) under Linux `just portable-check`. Enforce `direct_tab` + collapsed caret + left/right lexical prose boundaries + exact-current-draft `bob capture-parse` UTF-8→UTF-16 semantic-span veto (protecting `--` `pomodoro_shift`, `--3`, `[[My demo]]`, `@routes`, `#tags`, `%directives`, `/paths`, inline code, and unfinished links while parsing settles).
  3. **AppKit key chain, Undo, `⇥ 1/N` pill & `Ctrl-G S` card:** Wire `CaptureKeyCommandRouter` and `CapturePanelController` [priority rules](#figure-capture-tab), single-step `⌘Z` Undo (`breakUndoCoalescing()`), `Escape` hiding panel with retained draft session (clearing on submit, discard, or stash), quiet `⇥ 1/N` footer capsule + `"Field k of N"` accessibility announcement **only** when positive numbered fields remain, and `Ctrl-G S` (`Edit → Insert Snippet…`) 5-row searchable auxiliary card (exact → prefix → body ranking, capitalized-variant preview, fixed draft eye line, `Return`/`Tab` insertion without submitting draft, `Escape` clean dismiss).
  4. **Perf signposts, docs & macOS CI:** Add expansion `os_signpost` intervals (`Signposts.swift`), update `docs/{keyboard,capture-panel,settings,typing-tips}.md`, pass `just portable-check` + `just docs-check` + best-effort scratch Mac compile + `Scripts/macos-ci-check`, monitor exact-SHA `macos-26` GitHub Actions to green via `/sase_monitor`, and post `ROLLOUT MANIFEST · capture-integration`.

#### Neovim cutover child epic

Phase `neovim-cutover` (`xlarge`, `depends_on: [contract]`) — Child Epic 3.

- **Fence:** `bbugyi200/snipstop` (VS Code exporter upgrade) + scratch-verified `chezmoi` `git format-patch` artifact (`file:explicit:<id>`; zero Build-Track commits to `chezmoi`).
- **Required seams for child planner (3 phases):**
  1. **`snipstop` VS Code exporter upgrade (`small`/`medium`):** Extend `VsCodeSnippet` and `snipstop export --format vscode` with `--vscode-scope <LANGS>` (per-entry `"scope"`), `--exclude <TRIGGERS>`, default omission of `MatchMode::Suffix` (`--include-suffix` opt-in), single-visit normalization of repeated `$N` placeholders (first occurrence editable, later defaults literal), and atomic `--output <PATH>` replacement; pass `just check` and commit `snipstop`.
  2. **Scratch `chezmoi` LuaSnip cutover & 5-shim cleanup (`medium`):** In an isolated scratch clone of `chezmoi`, configure `luasnip.loaders.from_vscode.load_standalone({ path = export_path, lazy = true, fs_event_providers = { autocmd = true, libuv = true } })` in `luasnip.lua`, add `run_onchange_after_export_snipstop_nvim.sh.tmpl` + debounced async regeneration on `snippets.yml` save/`FocusGained` (`--vscode-scope markdown,codecompanion,bugged,yaml --exclude cb,cbb,...`, atomic temp-file rename, empty `{}` clearing deleted triggers), prune the ~30 equivalent static prose entries from `_snip_utils.lua` while keeping `cb`/`cbb` (`get_visual()`), `--` (`priority = 1001` fenced section), autosnippets (`@e`, `@u`, `@@u`, `@U`, `@@U`), and local-only entries, and delete all 5 `home/dot_config/sase/{AGENTS,CLAUDE,GEMINI,OPENCODE,QWEN}.md` shims.
  3. **Headless Neovim + LSP non-duplication proof & patch registration (`small`):** Run `chezmoi`'s full `just check` (`stylua`, `llscheck`, `luacheck`, `busted`, `prettier`, `keep-sorted`) plus headless Neovim tests in a disposable `$HOME` proving scoped loading, zero global-filetype leakage, live reload without duplicates, `cb`/`cbb` visual wrapping, `---/---` on `--`, missing-binary safety, and non-duplication with `sase-macro-lsp` in SASE prompt buffers. Export `git format-patch`, register via `sase artifact create` (`file:explicit:<id>`), and record the ref and `snipstop` SHA in `ROLLOUT MANIFEST · neovim-cutover`.

#### Public links

Phase `public-links` (`medium`, `expect_commit: true`, `depends_on: [sase-cutover, capture-integration, neovim-cutover]`).

- Author `202612/snipstop_shared_snippet_engine/snipstop_public_design.md` in `dev--research` opening with `[bbugyi200/snipstop](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/lib.rs) · 2026-12 · Public research edition` and ending with `[All topics](../public_repositories.md)`, using strictly synthetic examples (zero personal trigger names, zero `~/bob` paths, zero hostnames, zero `research:` refs).
- Add `## [bbugyi200/snipstop](https://github.com/bbugyi200/snipstop)` to `dev--research/202612/public_repositories.md`, add `Public background:` + contextual links in `bbugyi200/snipstop/README.md` and `docs/`, add `bbugyi200/snipstop` to `bbugyi200/dev/README.md`, and pass all four `public_research_links.md` checks.

#### Rollout SASE

Phase `rollout-sase` (`medium`, `expect_commit: false`, `depends_on: [sase-cutover, rollout-seed]`).

- Cumulative with `rollout-seed`. Compare current `chezmoi/home/dot_config/sase/sase.yml` `ace.snippets` digest against `SEED MANIFEST`; if post-seed edits occurred in `sase.yml`, reconcile them into `snippets.yml` before staging retirement.
- Stage `/sase_gate` (**"Go live 2: Upgrade SASE onto Snipstop & retire `ace.snippets`"**; `(update_sase AND retire_sase_yml) OR reject`, `show_status`/`show_diff`).
- On approve: upgrade `sase`, `sase-core`, `sase-macro-lsp`, and `sase-nvim` across reachable hosts (`SASE_GLOBAL_INSTALL_BYPASS` non-interactive update), verify `sase core health` + 261-spelling digest parity. If all hosts upgraded (or `mac_offline_policy = retire_now` in [Plan Decisions](#open-questions-and-recommended-plan-decisions)), commit `sase.yml` cleanup (`ace.snippets`, `ace.snippet_config_path`, and 5 promoted prose macros removed; `prs/compare` kept) and `chezmoi update -a --force`; if `mac` is asleep under `keep_fallback`, leave `ace.snippets` for `rollout-finish`.

[The seed-reconciliation diagram](#figure-seed-reconciliation) shows how the proposed SASE rollout pairs the tested build with the seed manifest digest to branch on post-seed edits before Gate 2 approval.

<div id="figure-seed-reconciliation">

```mermaid
---
title: "What if SASE snippets change after seeding?"
accTitle: "Proposed check before the second rollout approval"
accDescr: "Gate 1 records the digest of the old SASE entries. Once both seeding and the SASE build are complete, compare those entries with the baseline and reconcile any edits before requesting approval."
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 26
    wrappingWidth: 255
---
flowchart TD
  SEED["`**Gate 1 · Seed manifest**<br/>Save the ace.snippets digest`"]
  BUILD["`**SASE build**<br/>Verify 261 spellings`"]
  CHECK["`**Proposed rollout**<br/>Compare current and saved<br/>ace.snippets digests`"]
  CHANGE{{"`**Digests differ?**`"}}
  EDIT["`**Reconcile edits**<br/>Update snippets.yml`"]
  GATE["`**Gate 2 · Request approval**<br/>Upgrade SASE and retire<br/>old entries`"]
  SEED -.->|"baseline ready"| CHECK
  BUILD -.->|"build ready"| CHECK
  CHECK -.-> CHANGE
  CHANGE -.->|"Yes"| EDIT
  CHANGE -.->|"No"| GATE
  EDIT -.->|"edits included"| GATE
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class SEED,BUILD,CHECK focus
  class CHANGE decision
  class EDIT,GATE outcome
  class SEED,BUILD,CHECK,CHANGE,EDIT,GATE proposed
```

_Once the seed and build are ready, either matching digests or reconciled edits allow the second approval request._

</div>

#### Rollout Capture

Phase `rollout-capture` (`small`, `expect_commit: false`, `depends_on: [capture-integration, rollout-seed]`).

- Cumulative with `rollout-seed` on `mac`; touches zero `chezmoi` files so it runs independently of `rollout-sase`. Preflight `ssh mac` and `./Scripts/install.sh --check-signing` (reporting ready vs. `exit 77`/`78` locked keychain vs. sleeping Mac upfront in the gate card).
- Stage `/sase_gate` (**"Go live 3: Install Bob Mac Capture with Snipstop on Mac"**). On approve: ensure `snipstop` + `snippets.yml` exist on `mac`, install `Bob Mac Capture.app` (`./Scripts/install.sh --target ~/Applications`), run `Scripts/capture-perf-report` signpost checks (warm `Tab` ≤ 16 ms, keystroke-to-paint p95 ≤ 50 ms and ≤ 20% delta vs. baseline, picker open ≤ 100 ms) plus binary-aside `--` fallback check, or emit structured `deferred_mac_offline` / `keychain_locked` JSON for retry/sweep without partial failure.

#### Rollout finish

Phase `rollout-finish` (`medium`, `expect_commit: false`, `depends_on: [neovim-cutover, public-links, rollout-sase, rollout-capture]`).

- Stage `/sase_gate` (**"Go live 4: Activate Neovim LuaSnip export, remove 5 mirror shims & run end-to-end proof"**; `show_diff` reads `neovim-cutover`'s `file:explicit:` patch).
- On approve:
  1. Refresh installed `snipstop` binary to `neovim-cutover`'s SHA on reachable hosts.
  2. Apply `neovim-cutover`'s `file:explicit:` patch to `chezmoi` (`git am --3way`), fold in any deferred `sase.yml` retirement once `mac` is upgraded, run `chezmoi`'s `just check`, commit, and run `chezmoi update -a --force` (sweeping any deferred `rollout-capture` install if `mac` is now awake).
  3. **Execute the cross-host lifecycle acceptance proof (`cdx`):** Using a disposable scratch trigger (`__snipstop_probe → Hello, ${1:team}!`), verify creation via SASE authoring, alias + default selection + exit across SASE, `sase-macro-lsp`, Capture JSON/session, and headless Neovim prose buffers (`markdown`), edit via `snipstop` CLI while verifying draft/session safety, test stale-digest conflict rejection, move scope `Global` ↔ `SASE` (confirming Capture and ordinary Markdown drop `SASE`-scoped entries), rename via `snipstop mv`, delete via `snipstop rm`, confirm zero ghost resurrection across reloads and zero retired-key/doctor warnings (`snipstop doctor`, `sase doctor`), and post one final ✅ summary.

#### Umbrella land agent

`@xlarge`, automatic for 9 phases > 5.

1. Triage all `PROPOSED FOLLOW-UP:` notes across phases and nested child epics via `/sase_new_task`.
2. Restore `autonomy.roles.epic_phase` if `child_plans = review` modified it.
3. Publish and register (`sase artifact create`) a concise closing report (`202612/snipstop_migration_closing_report.md`) in `dev--research` with a `/mermaid_diagrams` status figure, parity/latency measurements, and optional human post-migration notes (crates.io trusted publishing, `bbugyi200/homebrew-tap`, `sase init -p gh_bbugyi200__snipstop`), then close the umbrella epic.

---

## Inherited rules and manifest contract for all workers

1. **Stay in `+dev`; open every other repository via `/sase_repo`** (`snipstop`, `sase-core`, `sase`, `sase-nvim`, `bob-mac-capture`, `chezmoi`, `research`). Never create beads in external project stores, and treat `dev-p` as strictly read-only.
2. **Public hygiene:** `+dev` plans, beads, gates, commits, and public repositories (`snipstop`, `sase*`, `bob-mac-capture`, `dev--research`) carry structural counts, SHAs, and SHA-256 prefixes—never personal trigger names, snippet bodies, host inventory logs, or private `~/bob` vault paths.
3. **Re-verify before planning:** Each `xlarge` child-epic planner first reads `CONTRACT MANIFEST` and live repository `HEAD`s rather than trusting pre-`dev-p.5` assumptions.
4. **Build Track lands inert; Live Track owns installs and `chezmoi/home/` commits:** Every `xlarge` phase closes with a `ROLLOUT MANIFEST` note recording landed `<repo>@<sha>` pairs, SHA-256 digests, any `file:explicit:` patch ref, ordered per-host activation steps, aggregate live pass rules, and non-destructive rollback steps.
5. **Gates are the only human interface during execution:** Never use `/sase_questions` inside phase workers or assign manual work in prose; omit `gate_timeout_seconds`, declare `branches.failed`, use `SASE_GLOBAL_INSTALL_BYPASS` inside approved non-interactive gate scripts, and return typed JSON on stdout.
6. **Repo-native verification:** `snipstop`, `sase-core`, and `sase` run `sase tool run check` (`cargo hakari` + `just docs-check`); `sase-nvim` runs its headless LSP smoke suite; `bob-mac-capture` runs `just portable-check`, `just docs-check`, `Scripts/macos-ci-check`, and `/sase_monitor` on exact-SHA `macos-26` CI; `chezmoi` runs `just check`.
7. **No `sase/memory/` mutations:** Record any discovered memory drift as `PROPOSED FOLLOW-UP: [memory] <path> · <correction>` on the phase bead for land-agent triage.

---

## Provenance

*Lead consolidation of three independent reports (`__cdx`, `__grk`, `__gem`, in this directory) plus primary verification against live beads, SASE runtime code, and post-`dev-p.3` repository heads (`snipstop 2818e27`, `sase daba74c6`, `sase-core 8203e7cd`, `sase-nvim b0b48f43`, `bob-mac-capture 5b154396`, `chezmoi 33012325`) on 2026-12-18.*

- **Swarm reports consolidated (all read via `sase artifact read`):**
  - `snipstop_migration_umbrella__cdx.md` (`file:explicit:2fdd5ec6abebbc9706aa2358`): 260/260 `sase_core_rs` vs. `snipstop-core` spelling parity probe, 2,090-draft `bob capture-parse` matrix (`--` `pomodoro_shift`, `--3`, `🧭 @demo` UTF-16 offset `3`, `[[My demo]]` link boundary, 14 exit-only stop lists), `$2 / $1` `session.rs` exit-coalescing bug discovery, `sase_macro_lsp` union-resurrection & `${1:default}` escaping analysis, `sase-nvim` `lsp_snippet_smoke.lua` catch, headless Neovim 0.13 `LuaSnip` `lazy_load` (0 rows) vs. `load_standalone` proof, `cb`/`cbb` visual-wrap catch, and cross-host lifecycle acceptance script.
  - `snipstop_migration_umbrella__grk.md` (`file:explicit:81ddf43e8dc4fb3067367f13`): Sharp inert-child + live-gate framing, frozen `dev-p` product calls summary, `golden_vectors.json` interactive session-trace gap identification, rejection of dual-engine SASE feature flags (`decisions:rust-core-required`), and argument for omitting `snipstop browse` from the migration umbrella.
  - `snipstop_migration_umbrella__gem.md` (`file:explicit:2e67fd0adbcd8e20fe27879d`): Disjoint-repo parallel build diamond, zero-downtime two-step additive `chezmoi` cutover with sleeping-Mac fallback (`athena`/`apollo`/`mac`), verification of `sase-core` `git_only = true` + `cargo hakari` + missing `bbugyi200/homebrew-tap`, `expect_commit: false` and indefinite `/sase_gate` timeout verification in live SASE code, 5-shim `chezmoi/home/dot_config/sase/*.md` `commit_memory_guard.py` proof, `bob-mac-capture` `install.sh --check-signing` (`77`/`78`) preflight design, and `public_research_links.md` synthetic public edition requirement (`G11`).
- **Prior artifacts & memories read this turn (`sase artifact read` / `sase bead read` / `sase memory read`):**
  - `research:202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine.md`
  - `plan:202612/snipstop_v0_1_0.md` and beads `dev-p`, `dev-p.3`
  - `sase-1yx`, `sase-1yx.4`, `sase-1yx.10`, and `bob_loop_umbrella.md` (via `sase repo open gh:sase-org/sase--plans`)
  - Reference memories: `public_research_links.md`, `sase_artifacts.md`, `sase_beads.md`, `sase_sizes.md`
- **Primary repository verification this turn (`/sase_repo`):**
  - `bbugyi200/snipstop` (`2818e27`, post-`dev-p.3`): `crates/snipstop-core/src/{export,session}.rs` and `fixtures/golden_vectors.json`
  - `sase-org/sase` (`daba74c6`): `src/sase/finalizers/commit_memory_guard.py`, `src/sase/sdd/plan_validate.py`, `src/sase/axe/commit_expectation_plan.py`
  - `sase-org/sase-nvim` (`b0b48f43`): `README.md`, `tests/lsp_snippet_smoke.lua`, `tests/lsp_placeholder_smoke.lua`
  - `sase-org/sase-core` (`8203e7cd`) and `bobs-org/bob-mac-capture` (`5b154396`)
  - `bbugyi200/dotfiles` (`chezmoi 33012325`): `AGENTS.md`, `home/dot_config/sase/{AGENTS,CLAUDE,GEMINI,OPENCODE,QWEN}.md`, `home/dot_config/nvim/lua/plugins/{luasnip,cmp}.lua`, `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua`, plus local `LuaSnip` `lua/luasnip/loaders/from_vscode.lua` and `sase memory list`.
- **Figures:** Authored and rendered with `@mermaid-js/mermaid-cli@12.0.0` under the `/mermaid_diagrams` PDF-mirroring configuration (`fig1`: `684.0 × 492 px`, `95.4%` fit; `fig2`: `574.1 × 720 px`, `100.0%` fit) and visually verified from the exported PNGs.
