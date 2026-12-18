# Completing the Snipstop Migration: Nested Umbrella Epic Design & Architecture

> **Research query:** Plan the remaining epics required to complete the Snipstop migration (building on `snipstop_shared_snippet_engine.md` and the in-flight `dev-p` epic) as a single `+dev` umbrella epic structured like `sase-1yx`—nesting each child epic inside an `xlarge` phase alongside supporting non-`xlarge` phases. Critique the approach, call out justified requirement adjustments, and recommend an intuitive, reliable, and well-crafted implementation plan.

*Independent research report (`__gem`), verified against live repository heads, active beads, and SASE host tooling on 2026-12-18.*

---

## Executive summary & verdict

**Build it as one two-track `+dev` umbrella epic — modeled on `sase-1yx`, adapted to Snipstop's parallel diamond repo graph and zero-downtime `chezmoi` cutover.**

Using one umbrella epic to nest all remaining Snipstop migration epics is a **strong architectural fit**, provided we do **not** blindly copy `sase-1yx`'s strictly linear build chain. Three structural realities distinguish this migration from `sase-1yx` and govern the recommended design:

1. **The two largest build epics touch completely disjoint repositories.** Once `dev-p` lands `bbugyi200/snipstop` v0.1.0, **`sase-cutover`** (`sase-org/sase-core` + `sase-org/sase`) and **`capture-integration`** (`bobs-org/bob-mac-capture`) share zero writable files. Running them **in parallel** immediately after `prep` nearly halves build-track wall-clock time with zero rebase contention.
2. **Every `chezmoi` commit mutates live `$HOME`, so `chezmoi` writes belong exclusively in the Live Track.** `chezmoi/AGENTS.md` mandates `chezmoi update -a --force` after every commit. If a Build Track epic deleted `ace.snippets` from `chezmoi/home/dot_config/sase/sase.yml` before `athena`, `apollo`, and `mac` updated `sase`, live SASE snippets would break immediately. Seeding `home/dot_config/snipstop/snippets.yml` **additively first** (`rollout-seed`) and deferring destructive `sase.yml` cleanup until host updates verify parity (`rollout-sase`, with a safe sleeping-Mac fallback) guarantees **zero downtime across all three hosts**.
3. **Separate core migration work from optional product polish and honor honest sizing.** Lumping Neovim retirement, public research links, and an optional `ratatui` TUI (`snipstop browse`) into one grab-bag `xlarge` epic entangles required cleanup with discretionary scope. Splitting them into **`neovim-cutover` (`xlarge`)**, **`browse-tui` (`xlarge`, gated by a Plan Decision defaulting to `no`)**, and **`public-links` (`medium`, after all build epics land)** keeps every phase crisp, reviewable, and independently verifiable.

### Recommended umbrella at a glance (10 phases in `+dev`, `@xlarge` land agent)

- **Foundation (1 phase):** `prep` (`S`, `expect_commit: false`) waits for `dev-p` via `/sase_monitor` if still open, verifies v0.1.0 + crates.io status + live `sase.yml` dry-run migration + host inventory, and records a `FOUNDATION MANIFEST`.
- **Build Track — unattended, inert (5 phases: 4 `XL` + 1 `M`):**
  - `sase-cutover` (`XL`) ∥ `capture-integration` (`XL`) → `neovim-cutover` (`XL`) → `browse-tui` (`XL`, optional via `browse_tui` decision) → `public-links` (`M`, sanitized public research edition + two-way repo links).
- **Live Track — cumulative human gates (4 phases, `expect_commit: false`):**
  - `rollout-seed` (`S`: install `snipstop` binary + additive `snippets.yml`) → `rollout-sase` (`M`: upgrade `sase`/`sase-core`/`LSP` + conditional `sase.yml` retirement) ∥ `rollout-capture` (`S`: build/sign/install `Bob Mac Capture.app` on Mac) → `rollout-finish` (`S`: apply Neovim LuaSnip + remove 5 dotfiles shims + reinstall `snipstop` if `browse-tui` landed + sweep any deferred Mac/retirement items).

---

## Verified ground truth

Every constraint below was verified directly against live beads, SASE source code, and opened checkouts (`dev`, `snipstop`, `sase`, `sase-core`, `chezmoi`, `bob-mac-capture`) on 2026-12-18:

| # | Verified ground truth | Architectural implication |
| --- | --- | --- |
| **G1** | **`dev-p` is actively in flight:** `dev-p.1` (workspace scaffold) and `dev-p.2` (core engine + `fixtures/golden_vectors.json`, commit `945becc`) are `CLOSED`; `dev-p.3`, `dev-p.4`, and `dev-p.5` remain `IN_PROGRESS`. | The umbrella cannot assume `v0.1.0` has finished when approved. Because `depends_on` in epic frontmatter accepts sibling phase slugs only (`epic_from_plan.py`), Phase 1 (`prep`) must explicitly check `dev-p` and hand off to `/sase_monitor` (`bead=dev-p`) if it is still open. |
| **G2** | **`bbugyi200/snipstop` has `init_pending: true`:** `sase project show snipstop` confirms sidecar repos (`beads`, `plans`, `research`) are not initialized (`next_argv: sase init -p gh_bbugyi200__snipstop`). Meanwhile `+dev` owns `dev-p`, links `chezmoi`, and resolves `research:` and `plan:` refs natively. | The umbrella epic belongs in **`+dev`**, not `+snipstop` or `+sase` (unlike `sase-1yx`, which moved to `+sase` during `dev`'s rename). |
| **G3** | **`sase-core` does not publish to crates.io:** `sase-core/release-plz.toml` sets `git_only = true` and `publish = false`, and `sase-core` has no `deny.toml` banning git deps. `sase_core_py` builds manylinux wheels via `PyO3/maturin-action` inside Docker. `sase-core` uses `crates/sase_workspace_hack` (`cargo hakari`). | `sase-cutover` does **not** need to block unattended builds on manual crates.io trusted-publisher setup: if `snipstop-core 0.1.0` is not yet live on crates.io, `sase-core` can pin public HTTPS `git = "https://github.com/bbugyi200/snipstop", rev = "<sha>"` (zero SSH auth inside CI Docker) and run `cargo hakari generate && cargo hakari manage-deps`. |
| **G4** | **`bbugyi200/homebrew-tap` does not exist yet:** `gh repo view bbugyi200/homebrew-tap` returns repository not found. On `athena`, Rust binaries like `bob` live in `~/.cargo/bin/bob`, and `sase` runs as an editable uv-tool install (`~/projects/github/sase-org/sase` + `../sase-core`). | `rollout-seed` must install `snipstop` via GitHub Release archives or `cargo install --git ... --rev <sha> snipstop --locked`, never assuming `brew install bbugyi200/tap/snipstop` exists. |
| **G5** | **SASE has ~30 Python snippet files, 2 Rust readers, and 18 doc files referencing `ace.snippets` / `sase snippet`:** Rust readers live in `macro_catalog/loader_sources.rs::load_user_snippets` and `sase_macro_lsp/src/catalog_cache.rs`. `sase` has `src/sase/doctor/checks_config_retired.py` as its established retired-config check pattern, and requires `just ratchet-core-revision` (`sase-core-revision.txt`) after `sase-core` lands. | `sase-cutover` is genuinely `xlarge` work spanning two tightly coupled repos (`sase-core` first, then `sase` after ratcheting `sase-core-revision.txt`) plus `sase tool run check` (~5 min in `sase-core`) and `just docs-check` across 18 `sase/docs/` files. |
| **G6** | **Live SASE fixes two sharp edges observed in `sase-1yx`:** (a) `expect_commit: false` is now a first-class per-phase field (`plan_validate.py`, `commit_expectation_plan.py`) turning commit expectation to `optional`, and `large`/`xlarge` phases are no longer stamped for commits; (b) omitting `gate_timeout_seconds` in `GateSpec.from_mapping` (`model_request.py`, `_reclaim_pending.py`) now leaves `timeout = None` (truly indefinite, fixing `sase-1yx.5` Note #5's 24h timeout bug). | Rollout and prep phases should set `expect_commit: false` cleanly (eliminating spurious `NO COMMIT` warnings when deferred), and rollout gates can safely omit `gate_timeout_seconds` so unattended runs wait indefinitely for Bryan. |
| **G7** | **`big_epic_phase_threshold` is `5` (`default_config.yml` line 2343), and `decisions:` caps at 5 entries (`plan_explain.py`).** `autonomy.roles.epic_phase` and `epic_land` are both `standard` (`sase autonomy list`), so child epics auto-approve with defaults unless `child_plans = review`. | A 10-phase umbrella automatically gets an `@xlarge` land agent, and its Plan Decisions must stay ≤ 5 high-leverage choices. |
| **G8** | **`chezmoi/home/dot_config/sase/` contains FIVE identical manual-mirror shims, not one:** `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `OPENCODE.md`, and `QWEN.md` (189 bytes each) all mandate mirroring `sase.yml` snippets into `_snip_utils.lua`. None sit under `sase/memory/` (verified against `commit_memory_guard.py`), and `sase/AGENTS.md` / `chezmoi/AGENTS.md` contain zero SASE memory entries about snippets. | `neovim-cutover` must delete **all five** shims once `ace.snippets` is retired (missing 4 would leave stale instructions for Claude/Gemini/OpenCode/Qwen). No `sase/memory/` edit is required by this umbrella. |
| **G9** | **Neovim `_snip_utils.lua` has an active `--` collision:** `chezmoi/home/dot_config/nvim/lua/bb_utils/_snip_utils.lua` defines `trig = "--"` (`priority = 1001`, `"Fenced section (---/---)"`), while `snippets.yml` defines `"--"` (`match: suffix`, `"—"` em dash). `_snip_utils.lua` feeds exactly four filetypes (`markdown`, `codecompanion`, `bugged`, `yaml`) and also holds dynamic `${VISUAL}` / autosnippet Lua entries that must stay in Lua. | `snipstop export --format vscode` should exclude `match: suffix` triggers by default (opt-in `--include-suffix`), and Neovim's `from_vscode` bundle should scope to `markdown`, `codecompanion`, `bugged`, `yaml` using global `snippets:` (leaving `scopes.sase` to `sase-nvim` + `sase-macro-lsp` in SASE prompt buffers). |
| **G10** | **`bob-mac-capture` has strict Mac/CI/signing rules (`AGENTS.md`, `Scripts/install.sh`, `ci.yml`):** Linux `just portable-check` tests only `CaptureCore`/`RefsCore`; `Sources/BobMacCapture*` needs a best-effort scratch rsync compile on `mac` (never Bryan's checkout, never `just install`), `Scripts/macos-ci-check` before landing, and exact-SHA `macos-26` CI watch via `/sase_monitor` after push. `Scripts/install.sh` signs with `"Bob Mac Capture Local"` (exits `77`/`78` if the login keychain is locked over non-interactive SSH). `mac` (`kellys_mbp`) sleeps when lid-closed unless a `roost` session is active. | `capture-integration` must enforce `just portable-check` + scratch Mac typecheck + `Scripts/macos-ci-check` + exact-SHA CI green, and `rollout-capture` must be its own Mac-specific gate that probes `install.sh --check-signing` and degrades gracefully (`deferred_mac_offline` / `keychain_locked`) without blocking Linux hosts. |
| **G11** | **`public_research_links.md` forbids linking reports containing personal triggers, local paths, or `research:` refs:** `snipstop_shared_snippet_engine.md` currently names personal triggers (`hi`, `iagree`, `logp`, `rctxp`, `rchat`, `bea`, `beau`), `~/bob/dev.md`, `chezmoi`, and `research:` refs. | The public-links phase cannot simply link `snipstop_shared_snippet_engine.md` from `bbugyi200/snipstop/README.md`; it must publish a clean, synthetic **public research edition** in `dev--research`, add `## [bbugyi200/snipstop]` to `202612/public_repositories.md`, update `dev/README.md`, and run all four checks in `public_research_links.md`. |
| **G12** | **Multi-host SASE topology (`chezmoi/home/dot_config/sase/`):** Three distinct hosts share `sase.yml` plus host overlays `sase_athena.yml`, `sase_apollo.yml`, and `sase_kellys_mbp.yml`. | Retiring `ace.snippets` from shared `sase.yml` affects all three hosts simultaneously on their next `chezmoi update`; gating retirement on host update verification (with an explicit opt-out if `mac` is asleep) prevents breaking a lagging machine. |

---

## Critique of the plan & alternative approaches

### Is a `sase-1yx`-style nested umbrella epic a good idea here?

**Yes — with targeted structural adaptations.** The remaining Snipstop migration is not a single feature; it is a **multi-repository, multi-language, multi-host systems cutover** touching Rust (`snipstop`, `sase-core`, `sase-macro-lsp`), Python (`sase`), Swift/AppKit (`bob-mac-capture`), Lua/YAML (`chezmoi`), and public documentation (`dev`, `dev--research`) across three machines (`athena`, `apollo`, `mac`).

A single nested umbrella epic solves three failure modes that separate standalone epics struggle with:

1. **Zero manual relay friction:** Instead of Bryan watching `dev-p` finish, launching Epic 2, waiting for Epic 2's host rollout, launching Epic 3, and manually remembering Neovim and public links weeks later, one umbrella clan owns the entire lifecycle to a verified closing report.
2. **Hard Build-vs-Live isolation (`sase-1yx`'s best pattern):** Separating unattended `xlarge` child epics (which land tested, inert code and emit structured `ROLLOUT MANIFEST` notes) from cumulative human-gated rollout phases guarantees Bryan can be away for days without stalling builds *and* without anything mutating `~/.config/`, `~/Applications/`, or global installs behind his back.
3. **Cross-epic contract continuity:** A shared `FOUNDATION MANIFEST` (pinned `snipstop` commit SHA, `golden_vectors.json` hash, Capture wire schema) and shared `ROLLOUT MANIFEST` format prevent drift between `sase-cutover`, `capture-integration`, and `neovim-cutover`.

### Alternatives considered (and why they fall short)

| Alternative | Strength | Why rejected / why umbrella wins |
| --- | --- | --- |
| **A. Three separate top-level epics launched manually in sequence** | Lowest nesting depth; easy to pivot between epics. | Forces Bryan to act as human scheduler across `dev-p` → Epic 2 → Epic 3 → Epic 4 → public links; loses unified closing verification and cumulative rollout tracking; `neovim-cutover` and `public-links` routinely get forgotten as "later cleanup." |
| **B. One flat non-nested epic (15–20 medium phases)** | Avoids child-epic planning overhead. | Breaks SASE's planning granularity (`sase_sizes.md`): `sase-core`/`sase` and `bob-mac-capture` each need deep code-verified planning against the actual landed `snipstop v0.1.0` APIs before writing code; a 20-phase flat plan written *before* `dev-p.3–5` finish would carry stale signatures and brittle phase boundaries. |
| **C. Host the umbrella in `+sase` or `+snipstop` (copying `sase-1yx` literally)** | Keeps SASE changes inside `+sase`. | `snipstop` sidecars are uninitialized (`init_pending: true`, G2); `+sase` cannot resolve `dev`'s `research:` refs (`bob_loop_umbrella.md` explicitly documented this pain point) and does not link `chezmoi`. `+dev` already owns `dev-p`, links `chezmoi`, and resolves `research:` and `plan:` refs natively. |
| **D. Strictly linear Build Track (`sase` → `capture` → `neovim` → `browse`)** | Simplest diagram. | Unnecessarily serializes `capture-integration` (`bob-mac-capture`) behind `sase-cutover` (`sase-core` + `sase`) despite 100% disjoint repos, adding hours of avoidable latency and delaying Mac Capture availability. |
| **E. Mutate `chezmoi` inside Build Track epics** | Fewer rollout steps. | Violates `chezmoi/AGENTS.md` (commit → `chezmoi update -a --force`) and risks deleting `ace.snippets` from `sase.yml` before hosts upgrade `sase`, breaking live snippets on `athena`, `apollo`, or a sleeping `mac`. |

### Concrete failure modes and the guards built into this design

| Failure mode | How it happens | Concrete guard in recommended design |
| --- | --- | --- |
| **Umbrella starts before `dev-p` lands** | Planner proposes umbrella while `dev-p.3–5` are still running (G1). | `prep` checks `dev-p`; if not `closed`, stages `/sase_monitor` waiting on `bead=dev-p` before probing `snipstop` `origin/main`. |
| **Build Track blocks on crates.io human setup** | `snipstop-core 0.1.0` isn't on crates.io yet (trusted publishing needs browser setup). | `prep` probes crates.io; if 404, `sase-cutover` pins public HTTPS `git = "https://github.com/bbugyi200/snipstop", rev = "<sha>"` (works in CI manylinux Docker; `sase-core` has `publish = false`, G3). |
| **Live SASE snippets vanish mid-cutover** | `sase.yml` deletes `ace.snippets` before `athena`/`apollo`/`mac` upgrade `sase`. | Additive `snippets.yml` deploys first (`rollout-seed`); `sase.yml` cleanup runs only inside `rollout-sase` after host updates pass parity, with a sleeping-Mac opt-out (G12). |
| **Sleeping Mac or locked keychain aborts rollout** | `mac` is lid-closed or `Scripts/install.sh` exits `77`/`78` over SSH (G10). | `rollout-capture` is decoupled from Linux rollouts, preflights `install.sh --check-signing`, returns structured JSON (`deferred_mac_offline` / `keychain_locked`) without failing partially, and stays retryable. |
| **Neovim `--` fenced section breaks** | `snipstop export --format vscode` emits `"--"` → `"—"`, colliding with `_snip_utils.lua`'s `--` (`---/---`, G9). | `export --format vscode` omits `match: suffix` by default (`--include-suffix` opt-in); Neovim loads global `snippets:` into `markdown`/`codecompanion`/`bugged`/`yaml` only. |
| **Stale provider shims resurrect manual mirroring** | Only `home/dot_config/sase/AGENTS.md` is deleted while `CLAUDE.md`/`GEMINI.md`/`OPENCODE.md`/`QWEN.md` remain (G8). | `neovim-cutover` explicitly audits and removes all five identical 189-byte files together in `rollout-finish`. |
| **Generated Neovim `.code-snippets` drifts** | Static exported JSON checked into `chezmoi` falls behind future `snipstop add` edits. | Never check generated JSON into `chezmoi`; regenerate automatically via `run_onchange_after_export_snipstop_nvim.sh.tmpl` (hashed on `snippets.yml`) + Neovim `BufWritePost` autocmd. |
| **Private triggers leak into public linked research** | Linking `snipstop_shared_snippet_engine.md` directly from `bbugyi200/snipstop` exposes personal triggers/paths (G11). | `public-links` writes a clean, synthetic public edition in `dev--research` and runs all four checks from `public_research_links.md`. |
| **Concurrent `chezmoi` or `snipstop` edits collide** | Parallel child epics write to the same repository simultaneously. | Strict non-overlapping repo fences: `sase-cutover` (`sase-core`, `sase`) ∥ `capture-integration` (`bob-mac-capture`); `neovim-cutover` → `browse-tui` serialize any `snipstop` writes; all live `chezmoi` `home/` commits stay serialized on the Live Track. |

---

## Justified requirement adjustments

| # | Baseline from `dev-p` / prompt | Recommended adjustment | Justification |
| --- | --- | --- | --- |
| **A1** | Implicit sequential ordering of Follow-up Epics 2 → 3 → 4 | **Parallelize `sase-cutover` (`XL`) and `capture-integration` (`XL`)** right after `prep` | Zero shared writable repos (`sase-core`+`sase` vs `bob-mac-capture`). Cuts critical-path build time roughly in half and lets Bryan deploy Mac Capture without waiting for SASE cutover (or vice versa). |
| **A2** | Assume `dev-p` v0.1.0 is tagged and published on crates.io + Homebrew tap | **Add `prep` (`S`, `expect_commit: false`) with `/sase_monitor` wait on `dev-p`, HTTPS git-rev fallback for `snipstop-core`, and non-Homebrew install path** | `dev-p.3–5` are still running (G1), `bbugyi200/homebrew-tap` does not exist (G4), and crates.io trusted publishing is a human browser step. This keeps the entire Build Track 100% unattended. |
| **A3** | Bundle Neovim mirror retirement, public research links, and optional `snipstop browse` TUI into one Epic 4 | **Split into three cleanly scoped phases:** `neovim-cutover` (`XL`), `browse-tui` (`XL`, gated by Plan Decision `browse_tui`, default `no`), and `public-links` (`M`) | Prevents an optional `ratatui` TUI from bloating or blocking mandatory Neovim/dotfiles cleanup, and respects honest SASE sizing (`public-links` is bounded single-agent `medium` work, not a child epic). |
| **A4** | Commit `snippets.yml` and remove `ace.snippets` together inside Epic 2 | **Separate additive seed (`rollout-seed`) from destructive `sase.yml` retirement (`rollout-sase`), keeping ALL live `chezmoi/home/` commits on the Live Track** | `chezmoi` commits apply immediately to live `$HOME`; two-step cutover delivers zero downtime across `athena`, `apollo`, and an occasionally asleep `mac` (G12). |
| **A5** | Remove `chezmoi/home/dot_config/sase/AGENTS.md` under `/sase_memory_write` | **Delete all FIVE shims (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `OPENCODE.md`, `QWEN.md`) in `home/dot_config/sase/`; no SASE memory edit needed** | All 5 files contain identical mirror mandates (G8), and none reside under `sase/memory/` (verified in `commit_memory_guard.py`), so they require no `sase/memory/` ceremony while keeping `sase`'s own memory untouched. |
| **A6** | Load `snipstop export --format vscode` directly into LuaSnip | **Exclude `match: suffix` (`--`) from VS Code export by default, scope to 4 prose filetypes, and auto-regenerate via `chezmoi` `run_onchange_` + Neovim autocmd** | Preserves Neovim's `priority = 1001` `--` fenced-section snippet (G9), prevents polluting code buffers or duplicating `sase-macro-lsp`, and eliminates generated-file drift. |
| **A7** | Link existing research per `public_research_links.md` | **Publish a sanitized synthetic public research edition in `dev--research` before adding two-way links** | `snipstop_shared_snippet_engine.md` contains personal triggers and `~/bob/dev.md` paths that `public_research_links.md` prohibits in public repo docs (G11). |

---

## Recommended solution: umbrella epic blueprint

### Host project, autonomy, and Plan Decisions

- **Host project:** **`+dev`** (`bbugyi200/dev`), creating the next epic bead alongside `dev-p`.
- **Phase count & land agent:** **10 phases** (`4` `xlarge` child-epic phases + `6` right-sized support/rollout phases). Because `10 > big_epic_phase_threshold (5)`, the land agent automatically runs at `@xlarge` (G7).
- **Plan Decisions (4 decisions — within SASE's 5-decision limit, ordered by importance):**

```yaml
decisions:
  child_plans:
    ask: Should each xlarge phase's child epic plan auto-approve with its defaults under standard autonomy?
    choices:
      auto: Child epics auto-approve and land inert without pausing for per-epic plan review
      review: Pause every +dev epic phase's child plan at EpicApproval until this umbrella lands
    default: auto
    why: Matches sase-1yx's unattended build track; human review focuses on the four live rollout gates.
  browse_tui:
    ask: Should this umbrella also build the optional interactive `snipstop browse` (ratatui) TUI?
    choices:
      "no": Defer `snipstop browse` with a recorded design note until daily CLI/SASE/Capture usage proves need
      "yes": Plan and land a dedicated `snipstop browse` ratatui TUI child epic inside bbugyi200/snipstop
    default: "no"
    why: Follows corpus-before-mechanism; sase tui's gT panel, Capture's Ctrl-G S card, and snipstop CLI already cover every host.
  sase_core_dep:
    ask: May sase-core pin snipstop-core by public HTTPS git revision if v0.1.0 is not yet on crates.io?
    choices:
      auto_git_or_crates: Use crates.io "0.1" if published, otherwise pin HTTPS git rev so builds stay unattended
      crates_io_only: Block sase-cutover behind a gate until snipstop-core 0.1.0 is live on crates.io
    default: auto_git_or_crates
    why: sase-core does not publish to crates.io (git_only = true), so HTTPS git pinning unblocks unattended builds and CI wheels cleanly.
  mac_offline_policy:
    ask: If the Mac is asleep during rollout-sase, should ace.snippets stay in sase.yml until Mac updates?
    choices:
      keep_fallback: Keep ace.snippets intact (warning-only in doctor) until Mac updates and retire in rollout-finish
      retire_now: Retire ace.snippets immediately once athena and apollo pass parity
    default: keep_fallback
    why: Prevents a lagging Mac checkout from losing SASE snippets if chezmoi updates before sase updates.
```

### Phase graph & Build Track parallelism

**Reader question:** *Which Snipstop child epics can build in parallel, and which must serialize?*

```mermaid
---
title: "Which Snipstop child epics can build in parallel?"
accTitle: "Build track dependency diamond across disjoint repositories"
accDescr: "After prep waits for dev-p v0.1.0, sase-cutover and capture-integration run in parallel on disjoint repositories. neovim-cutover follows sase-cutover, browse-tui builds or records deferral, and public-links waits for both branches."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 16
    wrappingWidth: 230
---
flowchart TD
  PREP["`**prep · S**<br/>Wait dev-p, pin SHA`"]
  SASE["`**sase-cutover · XL**<br/>sase-core + sase + LSP`"]
  CAP["`**capture-integration · XL**<br/>bob-mac-capture Swift`"]
  NVIM["`**neovim-cutover · XL**<br/>LuaSnip + 5 shims`"]
  TUI["`**browse-tui · XL**<br/>Optional ratatui TUI`"]
  PUB["`**public-links · M**<br/>Sanitized edition + index`"]

  PREP -.-> SASE
  PREP -.-> CAP
  SASE -.-> NVIM
  NVIM -.->|"build or defer"| TUI
  TUI -.-> PUB
  CAP -.-> PUB

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3

  class PREP,PUB outcome
  class SASE,CAP,NVIM focus
  class TUI muted
  class PREP,SASE,CAP,NVIM,TUI,PUB proposed
```

*Figure 1. After `prep` verifies `dev-p` v0.1.0, `sase-cutover` and `capture-integration` build concurrently on disjoint repositories while `neovim-cutover` and optional `browse-tui` serialize `snipstop` edits; converging arrows into `public-links` mean **all** upstream phases complete before public linking runs. (Verified with Mermaid CLI 12.0.0 under PDF config: 521.9 × 654 px, 100.0% fit.)*

### Complete 10-phase manifest (exact `sase plan validate` order)

Notice every `depends_on` references only earlier-listed sibling phase IDs, every non-commit command/gate phase declares `expect_commit: false` (mode `optional`), and every `xlarge` phase owns exactly one nested child epic:

| # | Phase ID | Track | Size | `expect_commit` | `depends_on` | Writable repo fence | Core deliverable |
| ---: | --- | --- | --- | --- | --- | --- | --- |
| 1 | `prep` | Foundation | `small` | `false` | `[]` | Read-only (+ optional `chezmoi` if `child_plans = review`) | Wait for `dev-p` close via `/sase_monitor`, verify v0.1.0 + crates.io + live dry-run + host inventory, post `FOUNDATION MANIFEST`. |
| 2 | `rollout-seed` | Live | `small` | `false` | `[prep]` | `chezmoi` (gated), host installs | **Gate 1:** Install `snipstop` binary on `athena`/`apollo`/`mac` (best-effort) + commit additive `home/dot_config/snipstop/snippets.yml` (`sase.yml` untouched). |
| 3 | `sase-cutover` | Build | `xlarge` | *(planner)* | `[prep]` | `sase-core`, `sase` | **Child Epic 2:** Wire `snipstop-core` into `sase-core`, `sase_core_py`, `sase-macro-lsp`, `sase` TUI (`gt`/`gT`/`gX` Scope toggle) & CLI, `sase doctor` retired-config hint, 18 doc pages; emit `ROLLOUT MANIFEST`. |
| 4 | `capture-integration` | Build | `xlarge` | *(planner)* | `[prep]` | `bob-mac-capture` | **Child Epic 3 (parallel with #3):** Pure-Swift `CaptureCore` store/session/golden vectors + AppKit prose-safe `Tab`/`Shift-Tab`, single-step `⌘Z`, `⇥ 1/N` pill, `Ctrl-G S` card, `Escape` retain, `macos-26` CI green; emit `ROLLOUT MANIFEST`. |
| 5 | `rollout-sase` | Live | `medium` | `false` | `[sase-cutover, rollout-seed]` | `chezmoi` (gated), host installs | **Gate 2 (cumulative):** Upgrade `sase` + `sase-core` + `LSP` across hosts, verify 131-trigger parity, conditionally retire `ace.snippets` & 5 promoted macros from `sase.yml`. |
| 6 | `rollout-capture` | Live | `small` | `false` | `[capture-integration, rollout-seed]` | Mac app install (gated) | **Gate 3 (cumulative, Mac-scoped):** Preflight signing (`install.sh --check-signing`), build/install `Bob Mac Capture.app` on `mac`, verify live Capture export & latency. |
| 7 | `neovim-cutover` | Build | `xlarge` | *(planner)* | `[sase-cutover]` | `snipstop` (if needed), temp-tested `chezmoi` diff | **Child Epic 4:** Exclude `match: suffix` in `export --format vscode` by default, prepare/test `from_vscode` loader + `run_onchange_` hook + `autocmds.lua` + `_snip_utils.lua` prune + 5-shim deletion in temp clone; emit `ROLLOUT MANIFEST`. |
| 8 | `browse-tui` | Build | `xlarge` | *(planner)* | `[neovim-cutover]` | `snipstop` (if `browse_tui = yes`) | **Child Epic 5 (optional):** Build `snipstop browse` (`ratatui`) TUI with headless snapshot tests & docs, or record crisp `DEFERRED:` note and close. |
| 9 | `public-links` | Build | `medium` | `true` | `[capture-integration, browse-tui]` | `dev--research`, `snipstop`, `dev`, `chezmoi/README.md` | Author sanitized public research edition, update `202612/public_repositories.md`, `snipstop/README.md` + `docs/`, `dev/README.md`, and run all 4 `public_research_links.md` checks. |
| 10 | `rollout-finish` | Live | `small` | `false` | `[public-links, rollout-sase, rollout-capture]` | `chezmoi` (gated), host installs | **Gate 4 (cumulative):** Commit & apply Neovim cutover + 5-shim deletion, reinstall `snipstop` if `browse-tui` landed, sweep any deferred `mac`/`sase.yml` items, verify `snipstop doctor` green everywhere. |

### Zero-downtime host cutover choreography

**Reader question:** *Why does seeding `snippets.yml` before cutting over SASE prevent snippet loss across Linux hosts and an occasionally asleep Mac?*

```mermaid
---
title: "Why seed snippets.yml before retiring sase.yml?"
accTitle: "Zero-downtime multi-host Snipstop cutover sequence"
accDescr: "Seeding snippets.yml additively keeps old SASE working while updated hosts and Capture adopt Snipstop. Only after hosts update does a gated step retire ace.snippets, keeping fallback if Mac is offline."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 14
    wrappingWidth: 200
---
flowchart TD
  S0["`**Baseline**<br/>sase.yml owns 130 triggers`"]
  S1["`**Gate 1: Additive seed**<br/>Install snipstop + snippets.yml`"]
  S2["`**Gate 2: Update hosts**<br/>Upgrade sase + core + LSP`"]
  Q1{{"`**All hosts updated?**`"}}
  S3["`**Retire ace.snippets**<br/>Clean sase.yml`"]
  S4["`**Keep fallback**<br/>Warn until Mac updates`"]
  S5["`**Gate 4: Final sweep**<br/>Neovim, 5 shims, Mac`"]

  S0 -.->|"keeps sase.yml"| S1
  S1 -.->|"zero downtime"| S2
  S2 -.-> Q1
  Q1 -.->|"Yes"| S3
  Q1 -.->|"Mac asleep"| S4
  S3 -.-> S5
  S4 -.->|"later"| S5

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3

  class S0,S1,S2,S4 focus
  class Q1 decision
  class S3,S5 outcome
  class S1,S2,Q1,S3,S4,S5 proposed
```

*Figure 2. Seeding `~/.config/snipstop/snippets.yml` additively keeps legacy `sase.yml` working on un-updated hosts while allowing upgraded hosts and Bob Mac Capture to read the shared catalog immediately; converging arrows into Gate 4 mean **either** path reaches the final sweep once remaining hosts update. (Verified with Mermaid CLI 12.0.0 under PDF config: 455.1 × 1100 px, 81.2% fit.)*

---

## Detailed phase & child-epic specifications

### Phase 1 — `prep` (`small`, `expect_commit: false`, `depends_on: []`)

**Goal:** Guarantee the umbrella builds on a verified `dev-p` v0.1.0 foundation and give every downstream child epic one authoritative `FOUNDATION MANIFEST`.

1. **Wait cleanly for `dev-p`:** Run `sase bead read dev-p -r "Check dev-p completion before starting remaining migration"`. If `dev-p` is not `closed`, hand off immediately to `/sase_monitor` waiting on `bead=dev-p` (never poll or sleep).
2. **Verify `bbugyi200/snipstop`:** Open `snipstop` via `/sase_repo`, confirm `origin/main` head, verify `just check` passes, compute SHA-256 of `fixtures/golden_vectors.json`, and verify `snipstop export --profile capture --format json --offsets utf16` conforms to `schema_version: 1`.
3. **Probe crates.io & live corpus:** Check whether `snipstop-core` `0.1.0` is live on crates.io (choosing `version = "0.1"` vs HTTPS `git = "https://github.com/bbugyi200/snipstop", rev = "<sha>"` per `sase_core_dep`). Run a read-only `snipstop migrate --from-sase` dry-run against `chezmoi/home/dot_config/sase/sase.yml` (confirming `105` Capture-eligible global + `2` multiline global `cb`/`cbb` + `23` `scopes.sase` + `1` `prs` macro overlay, zero graph diagnostics, `1,224/1,224` `bob capture-parse` clean).
4. **Probe hosts (read-only):** Record `sase version`, `bob --version`, `which snipstop`, and reachability for `athena`, `apollo`, and `mac` (best-effort via `ssh mac`; never fail if `mac` is asleep).
5. **Apply `child_plans`:** If `child_plans = review`, record prior `autonomy.roles.epic_phase` and apply `tale` for `+dev` (restored by the land agent).
6. **Record `FOUNDATION MANIFEST`** on `prep`'s phase bead (pinned `snipstop` SHA, `golden_vectors.json` SHA-256, crate dep spec, crates.io status, live corpus counts, host inventory) and close `prep`.

### Phase 2 — `rollout-seed` (`small`, `expect_commit: false`, `depends_on: [prep]`)

**Goal:** Deliver immediate standalone value (`snipstop` CLI + `~/.config/snipstop/snippets.yml`) with **zero risk** to live SASE or Capture.

- Prepare the exact migrated `home/dot_config/snipstop/snippets.yml` (with `# yaml-language-server` schema header, `settings.chezmoi: true`, `settings.capture.tab_mode: all`, `# keep-sorted` markers) in a clean temp clone of `chezmoi` and verify `just check` (`keep-sorted`) + `snipstop check --scope sase` + `snipstop check --profile capture`.
- Stage one custom `/sase_gate` (schema v3, `turn.workspace: release`, indefinite timeout, `branches.failed` declared): **"Go live 1: Install `snipstop` & seed `snippets.yml`"** with options `(install_and_seed) OR reject` and repeatable `show_diff` operation.
- On approve: install `snipstop` on `athena`, `apollo`, and `mac` (best-effort; GitHub Release binary or `cargo install --git ... --rev <sha> snipstop --locked`), commit `home/dot_config/snipstop/snippets.yml` to `chezmoi` (leaving `sase.yml` completely untouched!), run `chezmoi update -a --force` on reachable hosts, verify `snipstop --version`, `snipstop check --scope sase`, `snipstop doctor`, and post one ✅ notification ("Try `snipstop list` or `snipstop show repic -s sase` in your terminal").
- On reject: close `rollout-seed` as deferred (carried forward cumulatively by `rollout-sase` and `rollout-capture`).

### Phase 3 — `sase-cutover` (`xlarge`, `depends_on: [prep]`)

**Goal:** Plan and land **Child Epic 2** rewiring `sase-org/sase-core` and `sase-org/sase` onto `snipstop-core` cleanly and inertly (zero `chezmoi` commits during build).

**Fence:** `sase-org/sase-core`, `sase-org/sase` (read-only `snipstop`, `chezmoi`).

**Suggested child-epic structure (5 phases):**
1. **`sase-core-engine` (`medium`):** Add `snipstop-core` dependency (`version = "0.1"` or HTTPS `git` rev per `FOUNDATION MANIFEST` + `sase_core_dep`), run `cargo hakari generate && cargo hakari manage-deps` (`sase_workspace_hack`), delegate `snippet_catalog.rs`, `snippet_session.rs`, `snippet_variables.rs` to `snipstop-core` (fixing `#[a__b]` literal resolution and enabling `${1:default}` + `match: suffix` `--` → `—` in SASE too!).
2. **`sase-core-loaders-lsp-pyo3` (`medium`):** Cut over `macro_catalog::loader_sources::load_user_snippets` and `sase_macro_lsp::catalog_cache` to load `~/.config/snipstop/snippets.yml` with `scopes: ["sase"]` + explicit project `.snipstop.yml` overlay while preserving the read-only `macros:` `snippet:` base layer (`prs/compare -> prs`); expose atomic scoped read/write/move/check bindings in `sase_core_py` (maintaining compatibility for existing bindings per `sase-core/AGENTS.md`); pass `sase tool run check`.
3. **`sase-python-catalog-cli` (`medium`):** Ratchet `sase-core-revision.txt` (`just ratchet-core-revision`), rebuild `.venv` (`just rust-install`), rewire `sase.snippet.catalog`, `sase.snippet.mutation`, `sase.macro.snippet_targets`, `sase.main.snippet_handler` (`sase snippet add/delete/list/show` with `--scope`), remove `ace.snippets` and `ace.snippet_config_path` from `default_config.yml` and `sase.schema.json`, and add a `sase doctor` retired-config check (modeled on `checks_config_retired.py`) + one-time startup migration warning when legacy `ace.snippets` keys remain in `sase.yml` (never silently merging legacy keys back).
4. **`sase-tui-scope-ux` (`medium`):** Update `gt`/`gT`/`gX` snippet authoring panels (`snippets_panel*.py`, `snippet_name_modal.py`, `snippet_save_confirm_modal.py`) to write via `snipstop-core` with a crisp **Scope toggle** (`Global · shared with Capture` vs `SASE only`), smart default (`SASE only` when body has `#{var}`, `%`/`#` directives, or non-fence multiline; `Global` otherwise), and live Capture-eligibility badge (`Capture ready` / `Multiline: SASE & Neovim` / `SASE only`).
5. **`sase-docs-and-parity` (`medium`):** Update all ~18 affected `sase/docs/` pages (`reference/tui/snippets.md`, `reference/cli/snippet.md`, `reference/config/ace-prompts.md`, `reference/config/tui.md`, `reference/integrations/editor.md`, `reference/integrations/completion.md`, etc.), run byte-for-byte parity tests against a temp migrated live catalog (all 131 triggers + capitalized aliases + `sase-macro-lsp` completion parity, zero personal triggers committed), and pass `sase tool run check` + `just docs-check`.

**Child-epic land handoff:** Record `ROLLOUT MANIFEST · sase-cutover` on `sase-cutover` containing landed SHAs (`sase-core`, `sase`), host update steps, exact prepared `chezmoi` diff retiring `ace.snippets`, `ace.snippet_config_path`, and the 5 promoted prose macros (`bea`, `beau`, `nvim`, `perf`, `rchat`) from `sase.yml`, live checks, and rollback.

### Phase 4 — `capture-integration` (`xlarge`, `depends_on: [prep]`) *(parallel with `sase-cutover`!)*

**Goal:** Plan and land **Child Epic 3** integrating Snipstop's warm UTF-16 catalog, prose-safe tabstop sessions, `⇥ 1/N` footer capsule, and `Ctrl-G S` discovery card into `bobs-org/bob-mac-capture` without breaking pure-Swift `just portable-check`.

**Fence:** `bobs-org/bob-mac-capture` ONLY (read-only `snipstop` for `fixtures/golden_vectors.json` and `docs/wire-contract.md`).

**Suggested child-epic structure (5 phases):**
1. **`capture-core-store` (`medium`):** Move `CaptureSnippetResolver` into `Sources/CaptureCore/`; add `SnipstopExecutableResolver` (Settings override → `~/.cargo/bin`, `~/bin`, `/opt/homebrew/bin`, `/usr/local/bin`, zero login shell), `SnipstopCatalogStore` (off-main-thread `snipstop export --profile capture --format json --offsets utf16` on launch, Recheck, and parent-dir FSEvents/kqueue watch; strict UTF-16 bounds validation; last-valid stale retention on syntax error; silent `--` → `—` fallback when missing/timed out), and vendor `golden_vectors.json` into `Tests/CaptureCoreTests/Fixtures/`. Pass Linux `just portable-check`.
2. **`capture-core-session-guard` (`medium`):** Implement pure-Swift `CaptureSnippetSession` (nested stack up to depth 8, `$1`/`${1:default}`/`$0`, coalesced exit stop, `Tab`/`Shift-Tab`, UTF-16 edit remapping) verified against 100% of `golden_vectors.json` (including `🧭 $1 → $2.` UTF-16 `[3, 6, 7]` and ZWJ emoji) plus the synchronous prose-safe lexical + settled-`capture-parse` span boundary guard. Pass Linux `just portable-check`.
3. **`capture-appkit-tabstops` (`medium`):** Wire `CapturePanelController.applyTabEditorAssist` and `Shift-Tab` (modal/lead → suffix `--` → prose word trigger → active tabstops → bullet indent/outdent → AppKit focus), single-step `⌘Z` Undo via `breakUndoCoalescing()`, `Escape` session retention across panel hide, calm `⇥ 1/N` footer capsule alongside `⌃↩ Open`, `AppSettings` executable override + Recheck UI, and `os_signpost` intervals (`Signposts.swift`).
4. **`capture-ctrl-g-s-card` (`medium`):** Extend `CaptureKeyCommandRouter`'s `Ctrl-G` leader (`Ctrl-G U` = line case) with `Ctrl-G S` (`Insert Snippet…`, plus Edit menu entry): calm 5-row searchable card in the auxiliary slot keeping the draft eye line fixed, exact → prefix → body ranking (collapsing capitalized aliases), field count pill (`2 fields`), `Return`/`Tab` insertion at anchored caret (suppressing draft submit while open), `Escape` clean dismiss without losing draft.
5. **`capture-docs-mac-verify` (`medium`):** Update `docs/keyboard.md`, `docs/capture-panel.md`, `docs/settings.md`, and `docs/typing-tips.md`; pass `just docs-check`, `just check-scripts`, `just portable-check`, best-effort scratch Mac rsync typecheck (`bundle.sh` + `just typecheck-tests`, deleting scratch copy; never Bryan's checkout or `just install`), `Scripts/macos-ci-check` before push, and watch the exact-SHA `macos-26` GitHub Actions run to green via `/sase_monitor`.

**Child-epic land handoff:** Record `ROLLOUT MANIFEST · capture-integration` (landed SHA, green `macos-26` CI URL, Mac build/sign/install commands, live latency/acceptance checks, rollback).

### Phase 5 — `rollout-sase` (`medium`, `expect_commit: false`, `depends_on: [sase-cutover, rollout-seed]`)

**Goal:** Upgrade `sase` + `sase-core` + `sase-macro-lsp` across hosts and retire `ace.snippets` safely with zero snippet loss.

- Cumulative with `rollout-seed` (if deferred, installs `snipstop` + seeds `snippets.yml` first).
- Stage one `/sase_gate` with `AND` options: **`(update_sase AND retire_sase_yml) OR reject`** (plus repeatable `show_status` / `show_diff` operations). Default `retire_sase_yml` follows `mac_offline_policy`: `true` when all hosts are reachable, `false` if `mac` is offline (retaining `ace.snippets` as harmless fallback until `rollout-finish`).
- On approve:
  1. Verify `snippets.yml` exists and `snipstop check --scope sase` passes on each reachable host.
  2. Pull and rebuild `sase` + `sase-core` + `sase-macro-lsp` (`SASE_GLOBAL_INSTALL_BYPASS` + non-interactive `just rust-dev-install-uv-tool` / `sase update`) on `athena`, `apollo`, and `mac` (best-effort).
  3. Verify `sase core health`, `sase version`, `sase-macro-lsp` version match, and `sase snippet list` parity (`131` triggers).
  4. If `retire_sase_yml` is selected and host verification passed: commit the prepared `sase.yml` cleanup diff in `chezmoi` (removing `ace.snippets`, `ace.snippet_config_path`, and the 5 promoted prose macros, keeping `prs/compare`) and run `chezmoi update -a --force`, verifying `sase doctor` reports zero retired-key warnings.
  5. Post one ✅ confirmation ("SASE now reads `~/.config/snipstop/snippets.yml`; try `gt` in `sase tui` to test the Scope toggle").

### Phase 6 — `rollout-capture` (`small`, `expect_commit: false`, `depends_on: [capture-integration, rollout-seed]`)

**Goal:** Install `Bob Mac Capture.app` with Snipstop support on `mac` cleanly, respecting Mac sleep and login-keychain signing constraints.

- Cumulative with `rollout-seed` on `mac` (ensures `snipstop` binary and `snippets.yml` are live on `mac` before launching the app).
- Preflight `ssh mac` read-only: check online status (`roost status --json` / SSH reachability) and `./Scripts/install.sh --check-signing` (distinguishing ready vs `exit 77` locked keychain vs offline) so the gate body tells Bryan upfront whether approval can install immediately.
- Stage one `/sase_gate`: **"Go live 3: Install Bob Mac Capture with Snipstop on Mac"**.
- On approve: ensure `snipstop` + `snippets.yml` live on `mac`, update primary `bob-mac-capture` checkout to the landed SHA, run `./Scripts/install.sh --target ~/Applications`, verify `snipstop export --profile capture --format json --offsets utf16` (`105` entries / `209` spellings), and post one ✅ with a 30-second acceptance cue ("Open Capture: try `fe⇥`, `can⇥`, `--⇥`, `Ctrl-G S`, and `⌘Z`"). If `mac` is offline or keychain is locked (`77`/`78`), return clean JSON `{"status": "deferred_mac_offline" | "keychain_locked"}` with the exact local command and keep rollback non-destructive.

### Phase 7 — `neovim-cutover` (`xlarge`, `depends_on: [sase-cutover]`)

**Goal:** Plan and land **Child Epic 4** replacing Neovim's drifted `_snip_utils.lua` manual mirror with automatic `snipstop export --format vscode` generation, fixing the `--` collision, and preparing the 5-shim deletion.

**Fence:** `bbugyi200/snipstop` (exporter polish) + temp-clone-verified `chezmoi` diff (committed only in `rollout-finish`, keeping Build Track 100% inert to live `$HOME`).

**Suggested child-epic structure (3 phases):**
1. **`snipstop-vscode-export-polish` (`small`):** In `bbugyi200/snipstop`, verify/add `--include-suffix` (default `false` for `--format vscode`, preventing `"--"` → `"—"` from colliding with Neovim's `--` fenced-section snippet) and optional `--vscode-bundle <DIR>` (emitting `package.json` scoped to requested languages + `snipstop.code-snippets`); pass `just check`.
2. **`chezmoi-nvim-luasnip` (`medium`):** Prepare and test in an isolated `chezmoi` clone:
   - Guarded `require("luasnip.loaders.from_vscode").lazy_load({ paths = { vim.fn.stdpath("config") .. "/snippets/snipstop" } })` in `home/dot_config/nvim/lua/plugins/luasnip.lua` (silent no-op if dir missing).
   - `home/.chezmoiscripts/run_onchange_after_export_snipstop_nvim.sh.tmpl` hashed on `home/dot_config/snipstop/snippets.yml` running `snipstop export --format vscode` for `markdown,codecompanion,bugged,yaml` (global `snippets:`, gracefully skipping if `snipstop` isn't installed yet).
   - `BufWritePost` autocmd in `home/dot_config/nvim/lua/config/autocmds.lua` regenerating and reloading LuaSnip whenever `snippets.yml` is saved.
   - Prune duplicated static prose triggers from `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua` while keeping ALL dynamic `${VISUAL}`, autosnippet, and non-migrated entries (`-`, `--`, `?`, `@e`/`@u`, `%if`, `%ife`, `sb`, `sbe`, `tags`, `bld`, `tst`, `phase`, `pin`, `rep`, `try`, `tryy`, `yolo`).
   - Delete all 5 obsolete shims: `home/dot_config/sase/{AGENTS,CLAUDE,GEMINI,OPENCODE,QWEN}.md`.
3. **`nvim-headless-verify` (`small`):** Run `chezmoi`'s `just check` (`stylua`, `llscheck`, `luacheck`, `busted`, `ruff`, `prettier`, `keep-sorted`) plus headless Neovim verification (`nvim --headless`) confirming all global prose triggers load via `LuaSnip`, `--` still expands to `---/---`, zero errors when export dir is absent, and zero stale mirror shims remain; emit exact diff in `ROLLOUT MANIFEST · neovim-cutover`.

### Phase 8 — `browse-tui` (`xlarge`, `depends_on: [neovim-cutover]`) *(optional via `browse_tui` decision)*

**Goal:** Follow the `browse_tui` Plan Decision cleanly.
- If `browse_tui = no` (recommended default): record a structured `DEFERRED:` note summarizing the `snipstop browse` (`ratatui`) UX design and close cleanly.
- If `browse_tui = yes`: plan and land **Child Epic 5** in `bbugyi200/snipstop`:
  - Two-pane editorial `ratatui` browser (`snipstop browse [-s SCOPE] [-p PROFILE]`): left pane fuzzy trigger/body list with scope filter tabs (`All · Global · SASE · Capture`) and compact `↵` preview; right pane live composed expansion with warm-amber `$1`/`${1:…}` tabstop highlights, cyan `#[call]` links, magenta `#{var}` tokens, Capture-eligibility pill, and `CALLS` / `CALLED BY` graph.
  - Keyboard-first actions: `/` filter, `Tab` switch scope, `Enter` copy/print, `e` `$EDITOR` scratch edit, `a` quick add, `r` rename with caller preview, `d` guarded delete, `q`/`Esc` clean exit; strict `NO_COLOR` support and deterministic `ratatui::backend::TestBackend` snapshot tests; updated `docs/cli-reference.md` and `README.md`; `just check` green; emit `ROLLOUT MANIFEST · browse-tui`.

### Phase 9 — `public-links` (`medium`, `depends_on: [capture-integration, browse-tui]`)

**Goal:** Satisfy `public_research_links.md` completely once all public code surfaces have landed.

**Fence:** `dev--research`, `bbugyi200/snipstop`, `bbugyi200/dev`, `chezmoi/README.md` (doc-only outside `home/`, inert to `$HOME`).

1. Write a clean, synthetic **public research edition** (`202612/snipstop_shared_snippet_engine/snipstop_public_design.md`) opening with `[bbugyi200/snipstop](https://github.com/bbugyi200/snipstop/blob/main/crates/snipstop-core/src/lib.rs) · 2026-12 · Public research edition`, using zero personal trigger names, zero personal paths, zero hostnames, and zero `research:` references, and ending with `[All topics](../public_repositories.md)`.
2. Add `## [bbugyi200/snipstop](https://github.com/bbugyi200/snipstop)` with its table row to `dev--research/202612/public_repositories.md`.
3. Add a `Public background:` bullet in `bbugyi200/snipstop/README.md` linking `#bbugyi200snipstop` plus contextual links in `docs/scopes-and-profiles.md` and `docs/wire-contract.md`.
4. Add a `bbugyi200/snipstop` bullet to `bbugyi200/dev/README.md` under **Public repository research**.
5. Run all four checks in `public_research_links.md` (`git ls-tree` target verification, heading fragment check, privacy grep, `git diff --check`, and Prettier 88-col on `chezmoi/README.md` if touched).

### Phase 10 — `rollout-finish` (`small`, `expect_commit: false`, `depends_on: [public-links, rollout-sase, rollout-capture]`)

**Goal:** Close the loop across all hosts with one final cumulative gate.

- Gather `ROLLOUT MANIFEST · neovim-cutover`, optional `ROLLOUT MANIFEST · browse-tui`, and any deferred items from `rollout-sase` (e.g. `sase.yml` retirement if `mac` was previously asleep) or `rollout-capture`.
- Stage one `/sase_gate`: **"Go live 4: Finish Neovim cutover, remove 5 shims & verify all hosts"**.
- On approve:
  1. Reinstall `snipstop` binary on reachable hosts if `neovim-cutover` or `browse-tui` landed CLI changes.
  2. Commit & apply `neovim-cutover`'s prepared `chezmoi` diff (LuaSnip `from_vscode` loader, `run_onchange_` hook, `autocmds.lua`, pruned `_snip_utils.lua`, deletion of all 5 `home/dot_config/sase/*.md` shims — plus deferred `sase.yml` retirement if Mac has now updated!).
  3. Run `chezmoi update -a --force` and verify `snipstop doctor`, `sase doctor`, `nvim --headless` snippet check, and `bob-mac-capture` status across reachable hosts.
  4. Post one ✅ final summary notification.

### Land agent (`@xlarge`, automatic since `10 > 5`)

1. Triage every `PROPOSED FOLLOW-UP:` note across all phases/child epics via `/sase_new_task` (deduplicating against existing beads).
2. Restore `autonomy.roles.epic_phase` if `child_plans = review` modified it.
3. Write a concise closing report in `dev--research` (`202612/snipstop_migration_closing_report.md`) with a Mermaid status figure (built & live vs deferred), aggregate parity/latency measures table, and any optional human follow-ups (e.g. crates.io trusted publishing, `bbugyi200/homebrew-tap`, `sase init -p gh_bbugyi200__snipstop`), registered via `sase artifact create`.
4. Close the umbrella epic bead.

---

## Inherited rules & manifest contracts

Every phase and nested child epic inherits these rules (modeled on `sase-1yx`, updated for current SASE):

1. **Stay `+dev`; reach other repos only via `/sase_repo`** (`snipstop`, `sase-core`, `sase`, `bob-mac-capture`, `chezmoi`, `research`).
2. **Public hygiene:** `+dev` beads, plans, research, and agent records are public, as are `snipstop`, `sase`, `sase-core`, and `bob-mac-capture`. Never commit personal triggers (`hi`, `iagree`, `logp`, `rctxp`, `rchat`, `bea`, `beau`), `~/bob` paths, or private plugins into public repos or tests; live-corpus verification uses temp fixtures only.
3. **Build Track lands inert; Live Track commits `chezmoi/home/` and runs installs:** No Build Track phase commits under `chezmoi/home/` or runs global installs. Every `xlarge` phase ends with a `ROLLOUT MANIFEST` note:
   ```text
   ROLLOUT MANIFEST · <phase-id>
   landed:    <repo>@<sha>, …
   install:   ordered per-host steps (athena; apollo; mac best-effort)
   chezmoi:   prepared unified diff (verified in temp clone with just check) or "none"
   live test: commands and exact pass criteria
   rollback:  exact non-destructive revert steps
   ```
4. **Re-verify before planning:** Each `xlarge` child-epic planner first reads `prep`'s `FOUNDATION MANIFEST`, predecessor `ROLLOUT MANIFEST` notes, and live repo HEADs—never trusting stale signatures from earlier documents.
5. **Gates are the only way to involve Bryan:** Never use `/sase_questions` inside phase workers; never end a turn assigning Bryan manual work; omit `gate_timeout_seconds` so rollout gates wait indefinitely (G6); declare `branches.failed`; keep commands non-interactive (`SASE_GLOBAL_INSTALL_BYPASS` where needed) returning typed JSON on stdout.
6. **Honest verification per repo:** `sase-core` and `sase` run `sase tool run check` (`cargo hakari` + `just docs-check`); `bob-mac-capture` runs `just portable-check`, best-effort scratch Mac compile, `Scripts/macos-ci-check`, and watches exact-SHA `macos-26` CI via `/sase_monitor`; `chezmoi` runs `just check`.
7. **No SASE memory edits:** Never modify any `sase/memory/` tree; if code invalidates a memory note, record `PROPOSED FOLLOW-UP: [memory] <note> · <correction>` on the phase bead for land-agent triage.
8. **Clean commit expectations:** Prep and rollout phases declare `expect_commit: false` (`mode=optional`), eliminating spurious `NO COMMIT` warnings when a gate is deferred.

---

## Experience & polish bar ("Intuitive, Reliable, Beautiful")

- **SASE TUI (`gt`/`gT`/`gX`):** One clean Scope toggle (`Global · shared with Capture` vs `SASE only`) with an automatic smart default and a quiet Capture-eligibility badge (`Capture ready` / `Multiline: SASE & Neovim` / `SASE only`). Zero silent fallback to deleted `ace.snippets` keys—just one crisp `sase doctor` hint pointing to `snipstop migrate`.
- **Bob Mac Capture:** Direct `Tab` feels identical to SASE (`< 10 µs` warm in-memory match behind the prose-safe sigil guard, single-step `⌘Z` Undo, `Shift-Tab` retreat, `Escape` preserves active session with retained draft); zero literal `$1` markers ever hit `NSTextView`; one calm footer capsule (`⇥ 1/N`) appears only while stops remain; `Ctrl-G S` opens a quiet 5-row fuzzy card in the existing auxiliary slot keeping the draft eye line fixed; missing `snipstop` falls back seamlessly to built-in `--` → `—`.
- **Neovim (`LuaSnip`):** Auto-generated from `snippets.yml` on `chezmoi apply` and live-reloaded on save, scoped cleanly to prose/prompt filetypes (`markdown`, `codecompanion`, `bugged`, `yaml`) without clobbering `--` (`---/---`) or duplicating `sase-macro-lsp` in SASE buffers.
- **Rollout Gates:** Four calm, cumulative, plainly titled gates (`Go live 1..4`) with repeatable read-only `show_diff` / `show_status` inspection actions, zero gate spam, graceful sleeping-Mac deferral, and one ✅ confirmation per go-live ending with a 30-second "try this now" cue.

---

## Measures & stop conditions

- **Parity:** `131/131` SASE triggers (`105` global single-line + `2` multiline `cb`/`cbb` + `23` `scopes.sase` + `1` `prs` macro overlay) + capitalized aliases match pre-cutover SASE and `sase-macro-lsp` outputs byte-for-byte.
- **Capture latency:** Warm `Tab` expansion ≤ 16 ms (`< 10 µs` lookup target); `keystroke-to-paint` p95 ≤ 50 ms (`< 20%` regression vs baseline via `Scripts/capture-perf-report`); `100%` of `fixtures/golden_vectors.json` passing in Rust, Python, and Swift (`CaptureCore`).
- **Hygiene:** Zero personal trigger names or private paths in `bbugyi200/snipstop`, `sase`, `sase-core`, `bob-mac-capture`, or the published public research edition; all four `public_research_links.md` checks passing; zero remaining manual-mirror shims in `chezmoi/home/dot_config/sase/`.
- **Stop conditions:** Any failed parity check in `rollout-sase`, any `sase core health` failure, or any broken Capture Undo/sigil regression pauses rollout, reverts the non-destructive `chezmoi` diff (keeping `snippets.yml` intact), raises one `sase notify` alert with exact recovery, and leaves the phase open for repair.

---

## Provenance

- **Prior artifacts read via `sase artifact read` / `sase bead read`:**
  - `research:202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine.md` and `snipstop_shared_snippet_engine__final.md`
  - `plan:202612/snipstop_v0_1_0.md` and beads `dev-p`, `dev-p.1..5`
  - `plan:202612/bob_loop_umbrella.md` and beads `sase-1yx`, `sase-1yx.1..11`
- **Reference memories read via `sase memory read`:** `public_research_links.md`, `sase_artifacts.md`, `sase_beads.md`, `sase_sizes.md`.
- **Repositories inspected via `/sase_repo`:**
  - `bbugyi200/snipstop` (`945becc` — verified `dev-p.1..2` landed, `init_pending: true`)
  - `sase-org/sase-core` (`release-plz.toml`, `Cargo.toml`, `crates/sase_core/Cargo.toml`, `crates/sase_macro_lsp/`, `crates/sase_core_py/src/editor_completion/`, `.github/workflows/ci.yml`, `AGENTS.md`)
  - `sase-org/sase` (`src/sase/notification_gates/model_request.py`, `src/sase/gate_turn/`, `src/sase/main/plan_explain.py`, `src/sase/sdd/plan_validate.py`, `src/sase/bead/epic_from_plan.py`, `src/sase/axe/commit_expectation_plan.py`, `src/sase/finalizers/commit_memory_guard.py`, `src/sase/doctor/checks_config_retired.py`, `src/sase/snippet/`, `docs/contribute/rust-backend.md`, `sase-core-revision.txt`)
  - `bbugyi200/dotfiles` (`chezmoi`: `AGENTS.md`, `Justfile`, `home/dot_config/sase/{AGENTS,CLAUDE,GEMINI,OPENCODE,QWEN}.md`, `sase_{apollo,kellys_mbp}.yml`, `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua`, `home/dot_config/nvim/lua/plugins/luasnip.lua`)
  - `bobs-org/bob-mac-capture` (`AGENTS.md`, `Package.swift`, `justfile`, `.github/workflows/ci.yml`, `Scripts/macos-ci-check`, `Scripts/install.sh`, `Sources/BobMacCapture/CaptureSnippetResolver.swift`, `CapturePanelController.swift`, `CaptureKeyCommandRouter.swift`, `Signposts.swift`)
  - `bbugyi200/dev` (`README.md`, `sase/sase.yml`, `sase/repos/research/202612/public_repositories.md`)
- **Live checks:** `sase autonomy list`, `sase project show snipstop --json`, `sase version`, `gh repo view bbugyi200/homebrew-tap` (404), and Mermaid CLI `12.0.0` PDF-config SVG/PNG renders with visual PNG inspection.
