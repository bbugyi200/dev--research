# Snipstop Migration Closing Report

[bbugyi200/snipstop](https://github.com/bbugyi200/snipstop) · 2026-12 · Public research
edition

One shared `~/.config/snipstop/snippets.yml` catalog now drives SASE (`sase-core`,
`sase`, `sase-macro-lsp`, `sase-nvim`) and Neovim `LuaSnip` across all three target
workstations (two Linux workstations and one macOS workstation) with zero snippet
downtime and all five legacy `~/.config/sase/*.md` mirror shims retired. All
`bob-mac-capture` Swift and AppKit integration code is landed and verified green on
macOS 26 CI; only the final macOS code-signing and `~/Applications` bundle install
remains deferred behind a locked macOS login keychain over SSH (tracked in `dev-x`).

## Migration status overview

![Which Snipstop migration phases are built and live vs. deferred?](snipstop_migration_closing_report__status.png)

*Figure 1. All build-track epics, public documentation links, and the Snipstop, SASE, and
Neovim rollouts are complete and live across all three target workstations; only Go live
3 (signed macOS Bob Mac Capture app install) remains deferred behind a locked login
keychain. (Mermaid CLI 12.0.0; 843 × 646 px, fit 77.4%.)*

<details>
<summary>Mermaid source</summary>

```mermaid
---
title: "Which Snipstop migration phases are built and live vs. deferred?"
accTitle: "Snipstop migration phase and rollout status"
accDescr: "Phase 1 contract, all three parallel build epics, public links, and Go live 1, 2, and 4 are complete and live across all three workstations; only Go live 3 (signed macOS Bob Mac Capture app install) remains deferred behind a locked login keychain."
config:
  flowchart:
    rankSpacing: 32
    nodeSpacing: 14
    wrappingWidth: 170
---
flowchart TD
  CON["`**Phase 1 · Contract**<br/>Built · 021c9fcc`"]
  E1["`**Epic 1 · SASE**<br/>Built · 3 repos`"]
  G1["`**Go live 1 · Seed**<br/>Live · 3/3 hosts`"]
  E2["`**Epic 2 · Capture**<br/>Built · CI green`"]
  E3["`**Epic 3 · Neovim**<br/>Built · be532a50`"]
  G2["`**Go live 2 · SASE**<br/>Live · 3/3 hosts`"]
  G3["`**Go live 3 · Capture**<br/>Deferred · keychain`"]
  PUB["`**Phase 6 · Links**<br/>Live · public docs`"]
  G4["`**Go live 4 · Neovim**<br/>Live · 3/3 · 5 shims off`"]

  CON --> E1
  CON --> G1
  CON --> E2
  CON --> E3

  E1 --> G2
  G1 --> G2
  G1 -.-> G3
  E2 -.-> G3

  E1 --> PUB
  E2 --> PUB
  E3 --> PUB

  G2 --> G4
  G3 -.->|"keychain carry"| G4
  PUB --> G4
  E3 --> G4

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef proposed stroke-dasharray:5 3

  class CON,E1,E2,E3 focus
  class G1,G2,PUB,G4 outcome
  class G3 decision
  class G3 proposed
```

</details>

### Phase and child-epic outcomes

| Phase / Child Epic             | Status           | Landed Revisions & Verification                                                                                                                          |
| ------------------------------ | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Phase 1 · Contract (`dev-q.1`) | Built & frozen   | `bbugyi200/snipstop@021c9fcc`; frozen `golden_vectors.json` (`sha256:53274ffaad6297a3`, 13 expansion / 3 session / 3 catalog); MSRV 1.89 clean           |
| Phase 2 · Go live 1 (`dev-q.2`) | Built & live     | `snipstop 0.1.0` installed on 3/3 workstations; additive `~/.config/snipstop/snippets.yml` committed to `bbugyi200/dotfiles` (`sase.yml` untouched)      |
| Phase 3 · Epic 1 (`dev-q.3` / `dev-q.3.1` / `dev-q.3.1.6`) | Built & verified | `sase-core@60dc98f8` (HEAD `6c288c2a`), `sase@35f1bcbb` (incl. snippet-save recovery), `sase-nvim@1d04cc83`; zero legacy engine or dual-engine flags     |
| Phase 4 · Epic 2 (`dev-q.4` / `dev-q.4.1`) | Built & CI green | `bobs-org/bob-mac-capture@f81cf855` (tree `c8f7d131`, `main` now `2571e66a`); 3,564 portable Swift tests green; macOS 26 CI run `50420958564` passed     |
| Phase 5 · Epic 3 (`dev-q.5` / `dev-q.5.1`) | Built & verified | `bbugyi200/snipstop@be532a50` (tree `4c38ef92`, exporter blob `880e889f`, 124 tests); verified `dotfiles` patch applied at `dotfiles@aa360db3` |
| Phase 6 · Public Links (`dev-q.6`) | Built & live     | Published `snipstop_public_design.md`, registered `bbugyi200/snipstop` in `public_repositories.md`, added reciprocal links in `snipstop@f79c852e` & `dev@838d824` |
| Phase 7 · Go live 2 (`dev-q.7`) | Built & live     | Upgraded SASE (`ce16d622` / `sase-core@e53a65a4` / `sase-nvim@1d04cc83`), reconciled 1 post-seed edit, retired `ace.snippets`, rebuilt macOS wheel (`dev-q.9`) |
| Phase 8 · Go live 3 (`dev-q.8`) | Deferred         | Signing preflight returned `keychain_locked` (exit 77) over SSH; zero partial mutation; structured deferral carried into `dev-q.9` and tracked in `dev-x` |
| Phase 9 · Go live 4 (`dev-q.9` + land gate) | Built & live     | `snipstop@be532a50` on 3/3 workstations; `dotfiles@aa360db3` applied on 3/3 workstations (`0` legacy shims, `109` Neovim entries); lifecycle proof green |

## Aggregate parity, export, and latency summary

Pre-migration planning estimated `107` global and `23` SASE-scoped definitions (`261`
SASE / `209` Capture spellings). Running `snipstop migrate --from-sase --add-em-dash`
against the live catalog and reconciling one post-seed edit before retiring
`ace.snippets` produced `113` global and `17` SASE-scoped static definitions (`130`
static definitions, `259` static spellings) plus `1` retained parameterized macro
projection (`2` spellings with its capitalized alias), preserving the exact `261`
effective SASE spellings while expanding Capture eligibility to `221` spellings with
zero diagnostics.

| Dimension                       | Target / Budget                                                                   | Verified Outcome                                                                                                                       | Status          |
| ------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Cross-language golden vectors   | 100% Rust & Swift replay on frozen `golden_vectors.json`                          | `sha256:53274ffaad6297a3` (13 expansion, 3 UTF-16 session, 3 catalog); 124 Rust tests & 3,564 portable Swift tests green               | Verified        |
| SASE catalog parity             | 261 effective spellings, 0 diagnostics, exclusive authority                       | `261` spellings (`259` static + `2` retained macro overlay, digest `sha256:43950e21a11b5232`), `0` diagnostics on 3/3 workstations     | Live (3/3)      |
| Retired config health           | `sase doctor -C config.retired_ace_snippets` OK; `ace.snippets` removed           | `ace.snippets` and 5 promoted prose macros retired (`sase.yml` `sha256:9b483732`); `sase doctor` OK on 3/3 workstations                | Live (3/3)      |
| Capture UTF-16 export parity    | `schema_version: 1`, single-line globals only, 0 diagnostics                      | `221` Capture spellings (`111` single-line globals; 2 multiline globals filtered), `0` diagnostics; macOS 26 CI `50420958564` green    | Code & CLI live |
| Neovim `LuaSnip` scoped export  | Scoped prose filetypes only, 0 code leakage, 0 LSP duplicates                     | `109` entries (`19,555` bytes, `218` markdown prefixes), `0` in `python`/`rust`/`lua`, visual `cb`/`cbb` & `--` preserved on 3/3 hosts | Live (3/3)      |
| Legacy SASE mirror shim removal | 0 of 5 `~/.config/sase/*.md` shims remaining                                      | `0` legacy shims remaining across all 3 workstations (`dotfiles@aa360db3`, `snipstop_checks: ok`)                                      | Live (3/3)      |
| Cross-host lifecycle proof      | Create, expand, edit, conflict check, scope move, rename, delete (`__snipstop_probe`) | Passed on 3/3 workstations; byte-identical catalog (`sha256:86745716`) restored; loud exit-2 apply-failure path verified               | Passed (3/3)    |
| Capture warm `Tab` signpost     | ≤ 16 ms (nonempty post-install sample set)                                        | Not yet measured live — pre-install 4h baseline had `0` Tab samples; deferred with signed macOS `.app` install (`dev-x`)               | Deferred        |
| Capture picker open signpost    | ≤ 100 ms (nonempty post-install sample set)                                       | Not yet measured live — pre-install 4h baseline had `0` picker samples; deferred with signed macOS `.app` install (`dev-x`)            | Deferred        |
| Capture keystroke-to-paint p95  | ≤ 50 ms and ≤ 120% of baseline (nonempty post-install sample set)                 | Pre-install 4h baseline only: `23` paint samples, `p95 = 83.595 ms`; post-install measurement deferred to GUI-unlocked install (`dev-x`) | Deferred        |

## Go live 4 and Go live 3 live status

### Go live 4 — Applied across all three workstations

During umbrella landing, gate `custom-7d1870da-206f-4eb9-b77c-73c2e61a4521` was approved
and executed post-stitch `chezmoi update -a --force` across all three workstations,
advancing every workstation from `dotfiles@80179a98` to `dotfiles@aa360db3`:

- **Deployed state (3/3 workstations):** `chezmoi_head = aa360db3`,
  `legacy_shims_remaining = 0`, `export_entries = 109`, `export_bytes = 19555`,
  `snipstop_checks = ok`, with `snipstop` refreshed to `be532a50` (including the
  numeric-repeat bracing fix `$1${1:2} $2!` → `${1}2 $2!`).
- **Retired Lua-vs-shared content choice (`dev-q` Note #1):** Retiring 30 duplicate
  static prose entries from `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua` makes
  the shared `~/.config/snipstop/snippets.yml` catalog authoritative in Neovim. Comparing
  the 30 retired LuaSnip node sequences against the shared catalog confirmed six
  historical differences: one default became bare, one layout dropped two defaults and
  other stops, and four other prose bodies differed. This content choice was explicitly
  carried in the Go live 4 approval gate; no automatic seed overrides were introduced,
  keeping one single source of truth.

### Go live 3 — Deferred by macOS login keychain lock

Both `dev-q.8` and `dev-q.9` verified that `bobs-org/bob-mac-capture` builds and passes
all 14 macOS 26 SwiftPM CI steps (`f81cf855`, run `50420958564`; repository `main` has
since advanced to `2571e66a`, which includes `f81cf855` plus four unrelated
record-card/rules commits), and that the macOS workstation already runs `snipstop`
`be532a50` with a clean Capture export (`221` spellings). Over non-interactive SSH,
however, `./Scripts/install.sh --check-signing` exits `77` because `login.keychain-db`
is locked, and `swift test` cannot locate `XCTest` in the non-GUI SSH environment. Per
the rollout contract, no partial mutation was attempted and the remaining local macOS
bundle sign, install, isolated missing-binary `--` → `—` fallback test, and post-install
signpost verification are tracked as ready task bead `dev-x`.

## Triaged follow-up tasks

All surviving `PROPOSED FOLLOW-UP:` entries across `dev-q.1`–`dev-q.9` and the four child
epics were audited via `/sase_new_task`:

| Bead    | Type      | Size   | Scope                                                                                                          |
| ------- | --------- | ------ | -------------------------------------------------------------------------------------------------------------- |
| `dev-r` | `bug`     | large  | Align project macro source resolution between `sase-core` editor loader and `sase` Python helper (pre-existing) |
| `dev-s` | `flake`   | small  | Decouple wall-clock 50 ms warn threshold in `sase-core` `seal_watch::probe_measures_a_small_store_as_ok`       |
| `dev-t` | `ci`      | small  | Fix Rich 80-column path wrap in `sase` `test_publication_without_target_warns_but_keeps_primary_successful`    |
| `dev-u` | `ci`      | small  | Scrub `GIT_EDITOR` in `sase` `tests/_conftest_environment.py` and set `GIT_EDITOR=true` in bead-sync rebase    |
| `dev-v` | `bug`     | medium | Support YAML flow-style mappings in `snipstop-core` `yaml_edit.rs` edit planner                                |
| `dev-w` | `flake`   | large  | Stabilize `sase` `test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads` under scoped check  |
| `dev-x` | `feature` | small  | Finish Go live 3 from a GUI-unlocked macOS session: sign/install `Bob Mac Capture.app` and verify signposts    |
| `dev-y` | `memory`  | small  | Add `bbugyi200/snipstop` row to `sase/memory/public_research_links.md` and run `sase memory init`              |

## Optional human post-migration follow-ups

None of the items below block daily Snipstop operation; each is an optional
account-level or GUI-session action:

1. **Complete macOS Capture signing and signpost check (`dev-x`):** From a GUI-unlocked
   macOS session, verify `./Scripts/install.sh --check-signing`, install
   `Bob Mac Capture.app` into `~/Applications`, verify the isolated missing-binary
   `--` → `—` fallback, and run `Scripts/capture-perf-report` on fresh signposts.
2. **Configure crates.io trusted publishing:** Publish `snipstop-core` and `snipstop`
   `0.1.x` to crates.io (OIDC trusted publishing) if you later want `sase-core` to depend
   on `snipstop-core = "0.1"` instead of the pinned public HTTPS git revision.
3. **Optional Homebrew tap:** Create `bbugyi200/homebrew-tap` and configure
   `HOMEBREW_TAP_TOKEN` on `bbugyi200/snipstop` if Homebrew binary installs are desired
   alongside `cargo install --git`.
4. **Optional dedicated SASE sidecars for `snipstop`:** Run
   `sase project add gh:bbugyi200/snipstop --setup` only if you later want dedicated
   plan/bead/research sidecars for `bbugyi200/snipstop`.

## Related reading

- [Snipstop: one composable snippet engine across editors and the terminal](snipstop_shared_snippet_engine/snipstop_public_design.md)
- [All topics](public_repositories.md)
