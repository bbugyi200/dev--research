# Linking Beads and Plans to Inspiring Research Reports

## Executive Summary

**Build it — but fix five concrete plumbing blockers first instead of relying on prompt encouragement alone.**

Encouraging agents to link beads directly to inspiring research (`bead:<id> derives-from research:<path> "<why>"`) and to link research in plan frontmatter across tales and epics (not only legends) is a high-value improvement to SASE's lineage graph and developer UX. Across `dev`, `sase`, and `bob-cli`, **777 committed plans** mention `research:` in their Markdown body while only **2** declare `research:` in frontmatter, and only **14 `bead <-> research` links** exist across **139,519 total link rows** (0 in `dev`, 0 in `bob-cli`, 14 `related` rows in `sase`).

However, inspecting `sase-core`, `sase`, `sase-bob`, `bob-cli`, and `sase-research-artifacts` uncovered **five real defects and friction points** that would actively break or degrade agent workflows if we only edited prompts and skills:

1. **`sase-core` actively treats `research:` as inert on tales and epics** (`crates/sase_core/src/plan/validate.rs`), emitting a `[research-inert-field]` warning and discarding the parsed entries (`research: Vec::new()`).
2. **A 50% description-clobbering race in `reduce_edge`** (`crates/sase_core/src/artifact_link/events.rs`) occurs whenever a plan has both `research:` frontmatter and a manual `links:` `derives-from` entry — `derive_plan_research` runs after `links:` is stripped and emits a competing `derived` event whose deterministic operation ID wins lexicographically half the time.
3. **`plan_research_host.py` fails to resolve `research:` refs in fresh workspaces** because it calls `resolve_cli_reference` instead of falling back to `resolve_hidden_document` (the hidden-clone fallback shipped for `sase artifact read`). Because `research` sidecars are not `auto_clone: true`, this forced `dev-z` (`plan:202612/sase_macro_code_blocks.md`) to store a machine-local `file:explicit:` snapshot ID in `research:`.
4. **`sase-bob` breaks redo/previous-run lineage if a Bob bead carries `bead:<id> derives-from research:...`** (`src/bob_sase/sase_api.py`), because `_ensure_derives_from_link` and `_link_previous_run` inspect every outgoing `derives-from` link without filtering to `bead:` targets.
5. **`sase artifact link add` performs no document-existence or remote-visibility check**, so typos, foreign-project `research:` refs, or links from public beads to private research sidecars silently produce dangling 404s or filename leaks.

### Recommended Architecture in One Glance

1. **Unify plan `research:` frontmatter across `tale`, `epic`, and `legend`** (optional on `tale`/`epic`, required on `legend`), extending each entry to accept **either a bare string or `{ref, description}`** so one durable field carries both the locator and the authored rationale — no duplicating paths across `research:` and transient `links:`.
2. **Standardize direct bead-to-research links on `bead:<id> derives-from research:<path> "<why>"`**, updating `sase-core`'s closed relation registry (`recommended_source_kinds` / `recommended_target_kinds`), hardening `sase artifact link add` with local-existence and remote-visibility checks, and fixing `sase-bob`'s `bead:` target filter on outgoing `derives-from` links.
3. **Promote research into a unified, first-class `RESEARCH` section on `sase bead read` / `show`** (styled like `dev-44`'s `APPROVED PLANS`: `∴` glyph, report H1 title loaded locally without network I/O, source badge `direct` vs `from plan:...`, wrapped link description, and copyable `sase artifact read` command), while unlocking the existing tier-agnostic ACE TUI `R=Research` preview, `sase plan show` row, and ACE Beads pane properties.
4. **Encourage at the exact point of action without core-memory bloat**: update `/sase_plan`, `/sase_new_task`, `#research/plan`, `sase_beads.md`, `sase_artifacts.md`, and `sase-bob`'s `REPORT_RULE`/`PLAN_RULE`, paired with two zero-noise CLI nudges (`plan-research-in-body` warning in `sase plan validate` and a stderr hint on `sase bead create --ref research:...`).
5. **No changes to `bob-cli`**, and **no cross-project `research:<project>@<path>` URI scheme in v1** (measured cross-project research reads are 2 of 4,958 = 0.04%; `decisions:corpus-before-mechanism`).

---

## Empirical Baseline

To ground the design in live usage rather than assumptions, I inspected the machine-local artifact-link aggregates (`artifact-links.json`), audited read logs (`artifact_reads.jsonl`), and hidden plan archives across `dev`, `sase`, and `bob-cli` on 2026-12-30.

### 1. Live Artifact Links (`bead <-> research` and `plan <-> research`)

| Project | Total link rows | `bead <-> research` rows | `plan <-> research` rows | `plan -> research` target shape (`__final` / draft / canonical) |
| --- | ---: | ---: | ---: | --- |
| `dev` (`gh_bbugyi200__dev`) | 4,131 | **0** | 12 (12 `derives-from`/manual) | 11 / 0 / 1 |
| `sase` (`gh_sase-org__sase`) | 76,722 | **14** (all 14 `related`/manual) | 70 (65 `derives-from`/manual, 5 `related`/manual) | 44 / 4 / 22 |
| `bob-cli` (`gh_bobs-org__bob-cli`) | 58,666 | **0** | 63 (62 `derives-from`/manual, 1 `related`/manual) | 59 / 0 / 4 |
| **Total** | **139,519** | **14 (0.01%)** | **145 (0.10%)** | **114 / 4 / 27** |

Key observations from the live graph:

- **Every single `bead <-> research` link in existence (14/14, all in `sase`) used `related`, never `derives-from`.** Several were post-hoc audits of already-shipped epics (e.g., `bead:sase-rn related research:202608/finalizer_completion_contracts/...`), while others genuinely diagnosed a bug (`bead:sase-22h related research:202612/athena_update_lock_wait.md`). None participate in launch-prompt one-hop expansion because `LAUNCH_NEIGHBORHOOD_RELATIONS` intentionally excludes `related` (`src/sase/sdd/artifact_link_neighborhood.py:27`).
- **Every single `plan -> research` link in existence (145/145) is `origin: manual`**, predominantly written by `#research/plan` step 8's transient `links:` inlet (`sase-research-artifacts/src/sase_research_artifacts/xprompts/research_plan.md:54-62`). **Zero** `plan -> research` edges in any of the three projects were derived from `research:` frontmatter.
- **79% of `plan -> research` links (114 of 145) point to `<name>__final.md`**, not `<name>.md`, because `#research_swarm(plan=true)` launches `.plan` in parallel with `.linker`, so `<name>.md` does not exist when the plan is written. Any validation or rendering path must treat `<name>__final.md` as a first-class, permanent target.

### 2. Plan Frontmatter vs. Body Mentions

| Project | Plans (`tale` / `epic` / `legend` / other) | Plans with `research:` frontmatter | Plans mentioning `research:` in body |
| --- | --- | ---: | ---: |
| `dev` | 36 / 29 / 1 / 0 (66) | **1** (1 legend) | **26** (12 tales, 13 epics, 1 legend) |
| `sase` | 4,703 / 1,404 / 0 / 0 (6,107) | **1** (1 historical epic from 2026-07) | **352** (117 tales, 235 epics) |
| `bob-cli` | 1,428 / 653 / 0 / 43 (2,124) | **0** | **399** (78 tales, 321 epics) |
| **Total** | **8,297** | **2 (0.02%)** | **777 (9.4%)** |

Even in `dev` — where 39% of all plans (26 of 66) cite research in their body and 12 already emit manual `derives-from` edges via `#research/plan` — **zero tales and zero epics have `research:` frontmatter**, so none of them surface in `sase plan show`, ACE's `R=Research` approval preview, ACE's Beads detail properties, or `sase bead read`'s `RESEARCH` section.

### 3. Cross-Project Research Reads

| Project | Audited `research:` reads | Cross-project (`target_project != null`) | Target projects |
| --- | ---: | ---: | --- |
| `dev` | 127 | 0 | — |
| `sase` | 3,731 | 2 | `gh_bbugyi200__dev` (2) |
| `bob-cli` | 1,100 | 0 | — |
| **Total** | **4,958** | **2 (0.04%)** | — |

This aligns with the earlier study (`research:202612/bob_task_report_links/bob_task_report_links.md`), which found that 7 of 8 useful linked reports on dispatched Bob tasks lived in the bead's own project.

### 4. Real-World Case Studies Inspected

- **`dev-2z` (`bob_task_report_links`):** A completed planning-swarm Bob task. Its `RETURN` lists `research:202612/bob_task_report_links/bob_task_report_links__final.md` as evidence, and its epic plan (`plan:202612/bob_task_report_links.md`) has a manual `derives-from` link to that report, yet **neither `dev-2z` nor `dev-2z.1` renders a `RESEARCH` section** in `sase bead read`, and `dev-2z` has zero `LINKS` entries to the report.
- **`dev-z` (`plan:202612/sase_macro_code_blocks.md`):** The only legend plan in `dev`, `sase`, or `bob-cli`. Its frontmatter contains `research: file:explicit:36a4181de244f1effd8b84b5` (a machine-local snapshot ID that fails on every other host) while its manual `links:` inlet pointed to `research:202612/sase_macro_code_blocks/sase_macro_code_blocks__final.md`. Its `sase bead read` output renders only a bare line (`RESEARCH` / `  file:explicit:36a4181de244f1effd8b84b5`) at the bottom of the output with no title, description, or read command.
- **`dev-44` (`plan:202612/bob_bead_approved_plans.md`):** Established the modern bar for bead-surface UX (`APPROVED PLANS` section with title, tier, timestamp, goal, and copyable `sase artifact read [-p <project>]` command), visibility gating via `resolve_remote_visibility`, manual-link preservation in `PlanLinkPass`, and `bob-cli` non-involvement.

---

## Critique of the Proposal and Hidden Blockers

### Is This a Good Idea?

**Yes — with targeted engineering underneath it.** Two real problems disappear when both halves work together:

1. **Future agents reading a bead see *why* it exists and which research shaped it**, without having to dig through `REFERENCED BY`, guess filenames, or miss a report that was only mentioned in prose.
2. **Reviewers and implementers of tales and epics get the exact research visibility legends already have** — `R=Research` instant preview in ACE's Plan Approval modal, `Research:` in `sase plan show` and ACE's Beads pane, and `RESEARCH` in `sase bead read` — plus durable `derives-from` edges in the graph and on the research report's `## Links` table (`derived-into`).

### Why Prompt-Only Encouragement Would Fail (Five Code Blockers)

1. **`sase-core` blocks `research:` on tales and epics.**
   In `crates/sase_core/src/plan/validate.rs`:
   - `research` belongs only to `LEGEND_FIELDS` (lines 48–55), not `COMMON_FIELDS`.
   - `validate_top_level_keys` (lines 914–926) emits a warning `research-inert-field: legend-only field 'research' is inert when validating a tale/epic`.
   - `Validator::validate` (lines 650–658) sets `research = Vec::new()` for both `PlanTier::Tale` and `PlanTier::Epic`, silently discarding the authored field.
   - `plan_frontmatter_schema` (lines 257–266) omits `research` for `tale` and `epic`, so `sase plan validate --explain` actively teaches agents not to use it.

2. **`derive_plan_research` races with manual `links:` descriptions and clobbers 50% of them.**
   Look at the lifecycle when a plan contains both `research:` and a manual `links:` `derives-from` entry for the same report:
   - `publish_plan_artifact_link_inlet` (`src/sase/sdd/artifact_link_inlet.py:296`) writes an `origin="manual"` `EdgePut` event with `operation_id = uuid4().hex` and **strips `links:` from the archived file**.
   - `_derive_links_for_archived_plan` and later `artifact_link_backfill` run `derive_plan_research` (`src/sase/artifact_links/derive/_plan_research.py`) on the archived file. Because `links:` was already stripped, `explicit_targets` is empty, so `derive_plan_research` emits a competing `origin="derived"` `EdgePut` with `operation_id = sha256(...)[:32]` and boilerplate description `"derived from the plan's 'research:' frontmatter field"`.
   - `reduce_edge` (`crates/sase_core/src/artifact_link/events.rs:922–936`) sorts all active operation IDs and takes `.last()`. Half the time the `sha256` prefix sorts after the random `uuid4`, **silently overwriting the agent's authored description**.
   - This is the exact failure mode `dev-44` had to defend against explicitly in `PlanLinkPass.manual_events` (`src/sase/sdd/approved_plan_tasks.py:90–98`).

3. **`plan_research_host.py` fails to resolve `research:` refs when the workspace lacks a research clone.**
   `src/sase/sdd/plan_research_host.py:191` resolves artifact refs via `resolve_cli_reference(entry)`. Unlike `_resolve_query` in `src/sase/artifact_cli/references.py:129–149` (which `dev-2z.1` upgraded to fall back to `resolve_hidden_document` for missing document sidecars), `resolve_cli_reference` never consults the hidden clone. Since `research` sidecars do not set `auto_clone: true`, a planner in a fresh workspace can read `research:202612/foo/foo__final.md` via `sase artifact read` (succeeds via hidden clone) and then fail `sase plan propose` with `legend-research-unresolved` when citing the exact same ref in `research:`.

4. **`sase-bob` breaks redo and previous-run lineage on any Bob bead with an outgoing `derives-from research:` link.**
   In `sase-bob/src/bob_sase/sase_api.py`:
   - `_ensure_derives_from_link` (lines 1180–1188) checks all `link.relation == "derives-from" and link.direction == "out"` links on the bead without checking `link.target_ref.startswith("bead:")`. Any `bead:<id> derives-from research:...` link raises `SaseApiError("bead_link", ValueError("existing redo lineage points elsewhere"))` on redo or crash-recovery adoption.
   - `_link_previous_run` (lines 1207–1211) returns `False` immediately if *any* outgoing `derives-from` link exists on the bead, silently dropping previous-run bead lineage whenever a bead already links to research.

5. **`sase artifact link add` has no target-existence or visibility guard.**
   `src/sase/artifact_cli/link_ops.py` canonicalizes ref syntax and publishes events into the machine-owned sidecar clones (`resolve_machine_artifact_link_store` materializes hidden `research` clones automatically), but never checks whether `research:<path>` actually exists in this project or whether the `research` sidecar is private while `beads`/`plans` is public. An agent linking a `+sase` bead to a `dev--research` path silently creates a dangling link (`sase artifact doctor` exits 1) and a dead 404 GitHub link on the bead page (`HostedArtifactLinks._sidecar_document_url` resolves strictly against the current project's `research` remote).

### Conceptual Critiques (Where to Refine the Approach)

1. **Distinguish *inspiring* research from *commissioned* research.**
   - When pre-existing research report `R` motivates a new bead `B` (or guides an existing bead `B`), **`bead:B derives-from research:R`** is directionally exact: on `R`'s page it reads `derived-into bead:B` ("this research led to bead B").
   - When a Bob task bead `B` *commissions* a `#research_swarm` (`dev-48`, `dev-2z`), `B` existed before `R`. Writing `bead:B derives-from research:R` would invert causality. Instead, the swarm's plan `P` declares `research: [{ref: R, description: ...}]` (`plan:P derives-from research:R`), and `dev-44`'s `plan:P implements bead:B` connects `P` to `B`. When `sase bead read B` surfaces research from **both** direct `bead -> research` links and linked/approved plans, readers of `dev-2z` or `dev-48` see `R` immediately without backwards graph edges.
   - For a research-only Bob bead (no plan, e.g., `dev-42`), `R` is already the bead's `RETURN` evidence and harvested onto the Obsidian Agent Note; no backwards `derives-from` link is needed.

2. **Do not make agents write the same `research:` ref twice in plan frontmatter.**
   If `research:` stays a bare string (like legends today) while authored descriptions live only in the transient `links:` inlet, every planner must duplicate long paths like `research:202612/bob_task_report_links/bob_task_report_links__final.md` in two frontmatter sections — or skip the description. Extending `research:` to accept `{ref, description}` mappings alongside bare strings solves both goals in one place and lets `#research/plan` drop its fragile `links:`-with-delete-on-failure fallback entirely.

3. **Do not build cross-project `research:<project>@<path>` links ahead of demand.**
   With only 2 cross-project research reads out of 4,958 (0.04%), building cross-project URI parsing, cross-repo event ownership, hosted URL routing, and doctor validation now violates `decisions:corpus-before-mechanism`. Fail-closed local existence validation prevents broken links today, and we can adopt `research:<project>@<path>` (mirroring `goal:<project>@<id>` and `stitch:<repo>@<sha>`) if cross-project citations grow.

4. **Do not cram `research:` suffixes onto `sase-bob`'s `Linked Tasks` rows in v1.**
   `sase-bob` already surfaces linked Obsidian research reports (`linked_reports.py`) and approved plans (`dev-44`), and `PLAN_RULE` already tells workers to run `sase bead read <bead>` before recommending or planning related work. Adding `· research:...` onto `Linked Tasks` rows would add another per-project `VisibilityResolver.for_store(owner, "research", fresh=True)` call during the dispatch tick budget, crowd the row, and drop the link description. Letting `sase bead read <bead>` present the full `RESEARCH` section (and noting linked research in `PLAN_RULE`) delivers better context with zero dispatch latency or privacy risk.

5. **No `bob-cli` changes are justified.**
   Per `bob-cli`'s architecture (`docs/agents.md` and `dev-44`), `bob` intentionally knows nothing about SASE bead links or plan YAML frontmatter. `bob` already exports `snapshot.relations[].targets[].report` (`src/native/agents/links.rs`) with Git remote, path, title, and author for Obsidian report links.

---

## Explicit Requirement Adjustments

| # | Original Request / Implication | Proposed Adjustment | Rationale |
| --- | --- | --- | --- |
| **A1** | Encourage agents to link beads and plans to research (could be read as skill/prompt edits only) | **Fix all 5 underlying plumbing blockers before/alongside skill edits** (`sase-core` schema & registry, `reduce_edge` collision guard, `plan_research_host` hidden-clone lookup, `sase-bob` `derives-from` filter, `link add` validation) | Without plumbing fixes, agent compliance triggers validator warnings, clobbers 50% of authored descriptions, fails in fresh workspaces, and crashes `sase-bob` redo recovery. |
| **A2** | Legend-style `research:` frontmatter (bare strings) + "good link description" | **Allow `{ref, description}` mappings inside `research:` on all tiers (`tale`, `epic`, `legend`)** while keeping bare strings/string lists 100% valid | Eliminates duplicating refs across `research:` and transient `links:`; flows authored descriptions into both the graph (`derive_plan_research`) and UI (`sase bead read`, ACE). |
| **A3** | Unspecified link relation for beads → research | **Standardize on `bead:<id> derives-from research:<path> "<why>"`** (update `derives-from` recommended kinds in `sase-core` to include `bead`); keep `related` for non-causal context | Matches `plan derives-from research`, produces meaningful `derived-into` inverses on research pages, activates automatic one-hop prompt expansion (`LAUNCH_NEIGHBORHOOD_RELATIONS`), and keeps the closed 9-relation registry unchanged. |
| **A4** | Bead-to-research links could stay buried inside `LINKS` | **Unify and promote a `RESEARCH (N)` section in `sase bead read` / `show`** (beside `APPROVED PLANS`, mirroring `dev-44`), covering direct `bead -> research` links and plan `research:` entries across all tiers | Makes link descriptions genuinely discoverable with report titles and copyable `sase artifact read` commands; unifies and elevates the bare, legend-only `RESEARCH` block at the bottom of `cli_detail_render.py`. |
| **A5** | Bob tasks that commission their own research swarm | **Do not require direct `bead derives-from research:` on the commissioning bead**; surface the swarm's report via the plan's `research:` frontmatter + `APPROVED PLANS` / `RESEARCH` | Preserves accurate causal direction (`derived-into` means "beads inspired by this research") while giving readers of the commissioning bead immediate access to the report. |
| **A6** | Cross-project research links | **Keep `research:` artifact links project-local in v1 and fail closed in `link add` when unresolved locally**; defer `research:<project>@<path>` | 0.04% cross-project read rate (`decisions:corpus-before-mechanism`); fail-closed check stops dangling 404 links across repos. |
| **A7** | Privacy boundary (not stated in brief) | **Enforce remote-visibility checks (`resolve_remote_visibility`) before linking a `research:` artifact to a public/unknown bead or plan** | Matches `dev-44` and `bob_task_report_links` guarantees ("even a filename can give a report away"). |
| **A8** | `sase-bob` and `bob-cli` scope | **Zero changes in `bob-cli`; in `sase-bob`, fix the `derives-from` bead-target filter and update `REPORT_RULE`/`PLAN_RULE`** (no `· research:...` row suffix in v1) | Prevents redo crash, guides agents where linked reports appear, avoids extra GitHub visibility calls on the dispatch tick, and keeps `bob-cli` decoupled from SASE internals. |
| **A9** | "Encourage" via instructions alone | **Pair surgical skill/memory edits (no core-memory bloat) with two zero-noise CLI nudges**: `plan-research-in-body` warning in `sase plan validate` and stderr hint on `sase bead create --ref research:...` | Point-of-action warnings catch real missed links right when the agent runs validate/create, without taxing unrelated turns. |

---

## Detailed Design

### 1. Unified Plan Frontmatter (`research:` Across `tale`, `epic`, and `legend`)

#### Authored YAML Shape

`research:` moves from `LEGEND_FIELDS` to `COMMON_FIELDS` in `crates/sase_core/src/plan/validate.rs`. It remains **required** on `legend` and becomes **optional** on `tale` and `epic` (so downgrading an epic or legend to a tale during approval preserves `research:` with zero warnings).

All three forms are valid (1–5 unique locators):

```yaml
# 1. Existing compact scalar form (100% backward compatible)
research: research:202612/foo/foo__final.md

# 2. Existing string list form
research:
  - research:202612/foo/foo__final.md
  - docs/design/background.md

# 3. Rich form with link descriptions (recommended when linking research)
research:
  - ref: research:202612/foo/foo__final.md
    description: Supplies the reducer collision analysis, schema design, and rollout order this epic implements
```

A single mapping (`research: {ref: ..., description: ...}`) or a mixed list of bare strings and `{ref, description}` mappings is also accepted. Key names match the existing `links:` inlet (`ref` and `description`) so YAML plan frontmatter uses one consistent vocabulary.

Validation rules in `sase-core`:

- `ref`: validated by the exact same `validate_research_entry` rules already in `validate.rs` (no `@` prefix, no placeholders, no HTTP(S) URLs, no `plan:` refs, clean repo-relative path or allowed non-plan artifact ref; duplicate normalized `ref` values rejected across strings and mappings alike).
- `description`: optional on a mapping when bare strings are allowed, **required and non-empty** when the mapping form is used (single line, trimmed, max 240 chars — matching `validate_artifact_link_description`). Unknown keys inside a `research` mapping are errors.
- **Wire compatibility (`PLAN_WIRE_SCHEMA_VERSION = 3`):** Keep `ValidatedPlanWire.research: Vec<String>` populated with the normalized `ref` strings in author order so every existing Python/Rust consumer works unchanged, and add an additive `#[serde(default, skip_serializing_if = "Vec::is_empty")] pub research_entries: Vec<PlanResearchEntryWire>` carrying `{ref, description: Option<String>}`. (Follows `decisions:rust-core-required`.)
- **Schema guidance:** Update `plan_frontmatter_schema` so `sase plan validate --explain` documents optional `research` (with the `{ref, description}` example) for `tale` and `epic` as well as required `research` for `legend`.

#### Layer-2 Host Checks (`src/sase/sdd/plan_research_host.py`)

Extend `validate_plan_research` in `_plan_propose_validation.py` and `plan_research_host.py` to run whenever `plan.research` is non-empty on **any** tier (not just `target_tier == "legend"`):

1. **Fix resolution with hidden-clone fallback:** In `_resolve_ref_entry`, when `resolve_cli_reference(entry)` returns `status == "missing"` for a document sidecar kind (`research:`, etc.), fall back to `resolve_hidden_document` (reusing `src/sase/artifact_cli/project_query.py`). This eliminates the `dev-z` bug where `research:` failed in workspaces without a local research clone.
2. **Visibility guard:** For `research:` refs, check `resolve_remote_visibility` on the project's `plans` and `research` remotes. If `plans` is public (or unknown) and `research` is private, emit an error diagnostic (`plan-research-private-target`) so a private research path cannot be archived into a public plans repository.
3. **Tier-appropriate authoring guards:**
   - **Resolution failure / unsafe path / private target:** **Error** on all tiers (never archive a broken or leaking ref).
   - **Self-created / uncommitted in planning turn:** Keep **Error** on `legend` (`legend-research-self-created`); on `tale`/`epic`, **Error** if the path is dirty/untracked in git or a same-turn `file:explicit:` snapshot (uncommitted files vanish when the ephemeral workspace closes).
   - **Unread ref in agent turns:** Keep **Error** on `legend` (`legend-research-unread`); on `tale`/`epic`, emit a **Warning** (or **Error** — surfaced as an Open Question below) and update `_was_read_in_chain` to also credit an audited read of a `file:explicit:` snapshot whose registered label matches the `research:` ref.
   - **Machine-local `file:explicit:` warning:** When an agent writes `file:explicit:<id>` in `research:`, emit a non-blocking warning noting that `file:explicit:` is machine-local and recommending the durable `research:<path>` label when one exists.
4. **Rename diagnostic codes carefully:** Keep existing `legend-research-*` codes for `legend` (to avoid breaking tests/callers), or use `plan-research-*` on `tale`/`epic`.

#### Authoring-Mode Soft Nudge in `sase plan validate`

In `crates/sase_core/src/plan/validate.rs`, when `mode == Authoring`, `tier != Legend`, and `research` is absent from frontmatter:

- Scan the non-fenced Markdown body (reusing fence-aware scanning) for `research:<path>` tokens whose payload passes `is_clean_relative_research_path` and fails `is_research_placeholder`.
- If one or more unique valid `research:` refs appear in the body, emit a single **warning** (`plan-research-in-body`):
  `body cites research:202612/foo.md; add it to frontmatter 'research:' with a description if this report inspired the plan`
- Never blocks validation (`ok: true`), never runs in `launch` or `archived` mode, and stays silent once `research:` is present.

#### Derivation and Manual-Link Collision Safety

1. **`derive_plan_research` (`src/sase/artifact_links/derive/_plan_research.py`):**
   - Parse both string entries and `{ref, description}` mappings from `frontmatter.get("research")`.
   - Use the entry's `description` when present; otherwise keep `"derived from the plan's 'research:' frontmatter field"`.
   - Check remote visibility (`plans` vs `research`) before emitting when `research:` is targeted, matching `PlanLinkPass.visible`.
2. **Prevent clobbering manual `derives-from` edges:**
   - Before queueing a derived candidate in `artifact_link_derivation.py` (or by passing existing manual edges into `derive_candidate_links`, mirroring `PlanLinkPass.manual_events`), skip any `(source_ref, relation, target_ref)` where an active `origin="manual"` edge already exists in the event store.
   - Result: all 145 existing manual `plan derives-from research` edges — and any future plan that still uses `links:` — are 100% protected from lexicographic `operation_id` clobbering in `reduce_edge`.
3. **Link health coverage (`src/sase/artifact_cli/_link_health_coverage.py`):**
   - Add a `"plan research derives-from"` population to `_coverage_population` so `sase artifact doctor` tracks plan-to-research derivation coverage alongside `plan bead_id implements` and `approved plan implements task`.

---

### 2. Direct Bead-to-Research Links

#### Canonical Command and Relation

```bash
sase artifact link add bead:<id> derives-from research:<path> "<why this research inspired or guides this bead>"
```

- **Relation registry update (`crates/sase_core/src/artifact_link/relation.rs`):**
  - Update `derives-from`:
    - `recommended_source_kinds`: `["plan", "research", "bead"]` (was `["plan", "research"]`)
    - `recommended_target_kinds`: `["plan", "research", "bead"]` (was `["plan", "research"]`, bringing `sase-bob`'s existing `bead derives-from bead` redo/next-run edges into compliance too)
    - `direction_note`: `"The derived artifact (plan, bead, or synthesis report) is the source; the artifact it was derived from is the target."`
  - This also allows transient `links:` frontmatter validation (if ever used with `bead` targets) and `sase artifact link relation show derives-from` to teach the exact right usage.
- **No `--link` flag on `sase bead create`:**
  - Avoids fragile delimiter parsing (colons occur inside both `research:` refs and prose descriptions) and keeps `sase bead create` atomic on the beads store alone, while `sase artifact link add` handles dual-sidecar publication cleanly.
  - **Zero-noise CLI hint:** When `sase bead create --ref research:...` or `sase bead ref add <id> research:...` is invoked, still succeed, and print one hint line to stderr:
    `Hint: for research that inspired this bead, prefer a typed link with a description: sase artifact link add bead:<id> derives-from <ref> "<why>"`

#### Hardening `sase artifact link add` (`src/sase/artifact_cli/link_ops.py`)

Before publishing a manual `edge-put` event where either endpoint is a configured document sidecar kind (such as `research:` or `plan:`):

1. **Local document existence check:** Verify the target exists in the machine-owned hidden sidecar clone (`store.sidecar_roots[kind]`, already freshly integrated by `resolve_machine_artifact_link_store` — zero extra clone cost!). If missing, raise a clear error:
   - Include a specific hint when `kind == "research"`: *"research: links are scoped to the current project's research sidecar; check the path or, if the report lives in another project, note `sase artifact read -p <project> <ref>` in the bead or plan text instead."*
   - Note: `sase artifact link rm` does **not** require target existence so users can always remove historical dangling links.
2. **Remote visibility check:** When an edge connects a `bead:` or `plan:` endpoint to a `research:` endpoint, check `resolve_remote_visibility` on both sidecars. Refuse if the bead/plan sidecar is public (or unknown) and the `research` sidecar is private. (Follows `decisions:machine-link-writes-off-primary` and `dev-44`'s privacy boundary.)

#### Required Bug Fix in `sase-bob` (`src/bob_sase/sase_api.py`)

Scope both outgoing `derives-from` checks to bead targets only:

- `_ensure_derives_from_link` (line 1180):
  ```python
  outgoing = [
      link
      for link in issue.links
      if link.relation == DERIVES_FROM_RELATION
      and link.direction == "out"
      and link.target_ref.startswith("bead:")
  ]
  ```
- `_link_previous_run` (line 1207):
  ```python
  if any(
      link.relation == DERIVES_FROM_RELATION
      and link.direction == "out"
      and link.target_ref.startswith("bead:")
      for link in issue.links
  ):
      return False
  ```

Add regression tests in `sase-bob` confirming that a Bob bead carrying `bead:<id> derives-from research:202612/foo.md` survives redo recovery, generation N+1 linking, and next-run lineage cleanly.

---

### 3. Beautiful Rendering Across CLI, Pager, and ACE TUI

#### Unified `RESEARCH` Section in `sase bead read` and `sase bead show`

Create a dedicated module beside `src/sase/bead/cli_detail_approved_plans.py` — e.g., `src/sase/bead/cli_detail_research.py` — following the exact visual and operational contract `dev-44` established for `APPROVED PLANS`:

- **Placement:** Immediately after `APPROVED PLANS` (and after `PARENT` when there are no approved plans), before `CHILDREN` / `LINKS` / `DESCRIPTION`. Replaces the bare legend-only `RESEARCH` block that previously sat at the bottom of `cli_detail_render.py:419`.
- **Sources gathered (in order, deduplicated by canonical ref, direct link winning when both exist):**
  1. **Direct bead links:** Stored `detail.issue.links` rows with `direction == "out"`, `relation == "derives-from"`, and `target_ref.startswith("research:")` (plus `origin in {"manual", "migrated", "derived"}`). Also optionally include direct `related` `research:` rows? **Recommendation: promote `derives-from` only** (keep non-causal `related` audit reports in `LINKS` so `RESEARCH` stays high-signal and strictly means "research that informs this work").
  2. **Plan `research:` frontmatter (all tiers):**
     - For `plan` and `phase` beads: `detail.plan` (the epic or parent epic plan, for `tale`, `epic`, AND `legend` — no longer gated on `authored_tier == "legend"`!).
     - For `task` beads: any `research:` entries declared on the task's `approved_plans` (loaded from the same committed `HEAD:<path>` blob `approved_plans_for_detail` already reads — zero extra git calls!).
- **Local-only title enrichment (never fetches, never fails):**
  - Look up the report's H1 heading (`# ...`) from the project's local or existing hidden `research` clone via `git cat-file blob HEAD:<path>` (using `existing_hidden_sidecar_clone_root` / workspace `research` root, identical to `cli_detail_approved_plans._load_plan`).
  - If the research clone is missing or the file is not synced yet, fall back gracefully to displaying the ref as the title with `research copy unavailable here` and `After sync →` on the read command — while **still showing the authored link description**, which lives directly on `issue.links` or the plan frontmatter.
- **Exact rendering (`sase bead read`, agent audited view):**

```text
RESEARCH (2)
  ∴ Show a Bob task's research reports on its bead
    direct · linked by dev-2z.plan
    Establishes why report links use saved Git addresses and skip own-agent reports;
    this follow-up measures 30-day open rates.
    → sase artifact read research:202612/bob_task_report_links/bob_task_report_links.md "<why>"
  ∴ Link beads and plans to inspiring research
    from plan:202612/bead_research_links.md
    Supplies the unified research frontmatter schema and sase-bob redo filter fix.
    → sase artifact read -p dev research:202612/bead_research_links/bead_research_links__final.md "<why>"
```

- **Cross-project `-p` flag:** Reuse `_local_workspace` from `cli_detail_approved_plans.py` and `project_label` (`decisions:project-labels-never-keys`): include `-p <project_label>` only when reading a bead from another project.
- **`sase bead show` (human view):** Omit the copyable agent command and display the clean `research:...` ref below the description (when a title was resolved), matching `APPROVED PLANS`.
- **Suppression in `LINKS`:** Just like `remaining_links` for `APPROVED PLANS`, suppress promoted direct `derives-from research:` rows from `LINKS` in text output so each entry appears once, while preserving every row untouched in `artifact_links` and `issue.links` in JSON.
- **Additive JSON field:** Add top-level `"research"` on `issue_detail_wire_dict` when non-empty (omitted when empty and omitted under `--no-links` for direct links):
  ```json
  "research": [
    {
      "ref": "research:202612/bob_task_report_links/bob_task_report_links.md",
      "title": "Show a Bob task's research reports on its bead",
      "description": "Establishes why report links use saved Git addresses...",
      "source": "direct",
      "plan_ref": null,
      "linked_by": "dev-2z.plan"
    }
  ]
  ```
- **Decouple the `(legend plan)` header tag:** In `cli_detail_render.py:127`, compute `is_legend_plan` explicitly from `summary.authored_tier == "legend"` rather than `legend_research is not None`, so ordinary epics with `research:` are never mislabeled `(legend plan)`.

#### Unlocking Existing ACE TUI and Plan Display Surfaces

Because `sase` already built rich research display plumbing for legends, un-gating it for tales and epics is small, surgical, and high-leverage:

1. **`sase plan show` / `_plan_display_rendering.py`:** Works automatically once `sase-core` populates `ValidatedPlanWire.research` for tales and epics (`if summary.research: rows.append(("Research: ", _research_value(summary)))`).
2. **ACE Plan Approval Modal (`plan_approval_modal.py`, `_plan_approval_view_verdict.py`, `_plan_approval_view_layout.py`):**
   - `R=Research` (`action_preview_research`) and footer hint ALREADY work for tales and epics via `_has_research()`!
   - Show a compact `∴ Research: <ref> [+N more]` subheader line on **Tale and Epic Review** modals too whenever `_has_research()` is true (without showing the legend-only epic-count/child-autonomy line), so Bryan sees at a glance during approval that `R` opens the backing research.
   - Fix `resolve_research_preview_payload` (`plan_approval_legend.py:249`) to also fall back to `resolve_hidden_document` (via existing hidden clone, off the UI thread) so pressing `R` works even when the primary workspace did not clone `research`.
3. **ACE Beads Pane (`src/sase/ace/tui/widgets/artifacts/beads_data.py:181`):**
   - Remove the `if plan_tier == "legend":` gate so `beads_detail_properties.py` displays `Research:` for any plan bead whose plan has `research:` — and also populate from direct `issue.links` (`derives-from research:`) on task beads!
4. **Plan Gate Notification Metadata (`src/sase/sdd/plan_summary.py:107`):**
   - Encode `plan_research` for tales as well as multi-phase tiers so TUI and mobile/Telegram approval cards can surface research consistently.

---

### 4. Surgical Encouragement Strategy (Skills, Macros, Reference Memory)

Following SASE's instruction-budget discipline (`decisions:rosters-load-on-demand`), **add zero lines to core memory (`sase.md`)**. Place concise, actionable guidance only where agents actually create beads or author plans:

| Surface | Repo | Exact Change |
| --- | --- | --- |
| `/sase_plan` (`src/sase/macros/skills/sase_plan.md`) | `sase` | In step 3, state that `research:` is **required** on `legend` and **encouraged** on `tale` and `epic` whenever pre-existing research inspired or shaped the plan; show the `{ref, description}` form; advise preferring durable `research:` labels over machine-local `file:explicit:` snapshots. Remember `generated_skills.md`: commit template first, then deploy via `sase skill init`. |
| `/sase_new_task` (`src/sase/macros/skills/sase_new_task.md`) | `sase` | In step 7, right beside the `related bead:` link example, add `sase artifact link add bead:<task-id> derives-from research:<path> "<what in this research inspired or guides this task>"`. Clarify that inspiring research uses `derives-from` with a concrete description, while `--ref` is for untyped raw evidence (logs/screenshots) and `related` is for non-causal siblings. |
| `sase/memory/sase_beads.md` | `sase` | Update the `RESEARCH` paragraph (currently legend-only) to cover direct `derives-from research:` links and plan `research:` frontmatter across all tiers; add the `bead:<id> derives-from research:<path>` example in Task Beads. |
| `sase/memory/sase_artifacts.md` | `sase` | Add `sase artifact link add bead:sase-a1 derives-from research:202612/report.md "<why>"` to the Links section, and include a one-sentence standard for a **good link description**: name the concrete finding, decision, measurement, or design choice the bead/plan builds on (never generic filler like `"related research"` or `"background"`). |
| `#research/plan` (`src/sase_research_artifacts/xprompts/research_plan.md`) | `sase-research-artifacts` | Update step 8 (**Lineage**) from transient `links: [{ref, relation: derives-from, description}]` to durable `research: [{ref: <report-label>, description: <why>}]` (once the new `sase` / `sase-core` release lands). Simplifies step 8 and removes the link-store-failure retry workaround. |
| `REPORT_RULE` & `PLAN_RULE` (`src/bob_sase/linked_section.py`) | `sase-bob` | Update `REPORT_RULE` so that when a report in the bead's own project informs the work, agents link the bead (`sase artifact link add bead:<id> derives-from <research ref> "<why>"`) and add `{ref, description}` to `research:` frontmatter if authoring a plan. Update `PLAN_RULE` to say *"check for its approved plans and linked research with `sase bead read <bead> -r "<why>"`"*. |
| `sase plan validate` + `sase bead create --ref` | `sase-core`, `sase` | Add the two non-blocking, zero-noise CLI nudges (`plan-research-in-body` warning and `--ref research:` stderr hint). |

#### What Makes a "Good Link Description"?

Good descriptions observed in the live `dev`/`sase`/`bob-cli` link graph (and what skills should model):

- **Good:** `"Supplies the reducer collision analysis, {ref, description} schema, and sase-bob redo filter fix this epic implements"`
- **Good:** `"Diagnoses the 30s event-load timeout on athena that motivated splitting PlanLinkPass"`
- **Bad (avoid):** `"related research"`, `"background reading"`, `"research report for this task"`

---

## Alternatives Considered

| Alternative | Strengths | Why Not Chosen |
| --- | --- | --- |
| **Prompt/skill edits only (no code changes)** | Fastest diff; zero Rust or `sase-bob` work | Actively broken: `sase-core` warns `[research-inert-field]` and drops `research:` on tales/epics; `reduce_edge` clobbers 50% of manual descriptions; `plan_research_host` fails in fresh workspaces (`dev-z`); `sase-bob` crashes redo recovery on `bead derives-from research:`. |
| **Use `links:` inlet for tales/epics instead of `research:` frontmatter** | Works today with authored descriptions | `links:` is stripped before archiving, so `sase plan show`, ACE `R=Research` preview, ACE Beads pane, and `sase bead read` remain blind to it; link-store hiccups also abort `sase plan propose`. Contradicts Bryan's explicit request for plan frontmatter. |
| **Keep `research:` as bare strings only; require both `research:` and `links:` for descriptions** | No Rust schema change to `research` value type | Forces every planner to duplicate long `research:` paths twice in frontmatter, encouraging agents either to omit `research:` or omit the description. |
| **Add a new `inspired-by` relation slug** | Literally matches the word "inspired" | Violates the closed 9-relation registry's minimalism, requires Rust/Python/TUI/docs churn across frontends, and fragments `plan derives-from research` from `bead inspired-by research`. `derives-from` (`derived-into`) already means this and already participates in prompt neighborhood expansion. |
| **Add `research:<project>@<path>` cross-project refs now** | Allows `+sase` beads to link directly to `dev--research` | Only 0.04% of research reads are cross-project (`decisions:corpus-before-mechanism`); touches ref parser, event ownership across repos, hosted URLs, visibility, and doctor. Better deferred until cross-project volume justifies it. |
| **Auto-derive `bead derives-from research:` from audited `read` logs** | Zero agent effort | Violates PROV/OpenLineage principle already documented in `src/sase/artifact_links/read_candidates.py:3-5` (*"an activity using an entity is not the output being a derivation of it"*); agents read many exploratory reports that do not inspire the final bead, and auto-derivation produces noisy boilerplate instead of a good link description. |
| **Append `· research:...` onto `sase-bob` `Linked Tasks` rows** | Symmetric with `dev-44`'s `· approved plan:...` | Adds another live GitHub visibility check per linked project on the dispatch tick, crowds rows that already show linked Obsidian reports and plans, and omits the link description. `sase bead read` via `PLAN_RULE` already surfaces full `RESEARCH` details. |

---

## Recommended Solution and Implementation Roadmap

Implement in **four clean, independently verifiable phases** (one epic across `sase-core`, `sase`, `sase-bob`, and `sase-research-artifacts`; **no changes in `bob-cli`**):

### Phase 1: Rust Core Contract (`sase-core`)
- Move `research` from `LEGEND_FIELDS` to `COMMON_FIELDS` in `crates/sase_core/src/plan/validate.rs` (optional on `tale`/`epic`, required on `legend`).
- Extend `validate_research` to accept bare strings, `{ref, description}` mappings, or a list of 1–5 strings/mappings; expose additive `research_entries` on `ValidatedPlanWire` while keeping `research: Vec<String>` populated for backward compatibility (`PLAN_WIRE_SCHEMA_VERSION` stays `3`).
- Update `plan_frontmatter_schema` for `tale`, `epic`, and `legend`.
- Add the authoring-mode `plan-research-in-body` non-blocking warning when `research` is omitted on a tale/epic whose non-fenced body cites a non-placeholder `research:` ref.
- Update `derives-from` in `crates/sase_core/src/artifact_link/relation.rs` so `recommended_source_kinds` and `recommended_target_kinds` include `"bead"`, with updated direction note/examples.
- Advance `sase`'s `sase-core-revision.txt` pin once landed.

### Phase 2: SASE Link Guards, Plan Host Validation, and Unified `RESEARCH` Rendering (`sase`)
- **Host plan validation (`plan_research_host.py`, `_plan_propose_validation.py`):** Run on any tier with `research:` entries; add `resolve_hidden_document` fallback in `_resolve_ref_entry`; add remote-visibility check (`plans` vs `research`); keep strict self-creation/unread errors on `legend` and appropriate guards on `tale`/`epic`; warn on machine-local `file:explicit:`.
- **Derivation & collision guard (`_plan_research.py`, `artifact_link_derivation.py`, `_link_health_coverage.py`):** Propagate `research[].description` into `DerivedLinkCandidate.description`; skip derived candidates when an active `origin="manual"` edge already exists on the same `(source, relation, target)` triple; add `plan research derives-from` coverage line.
- **CLI link-add reliability (`link_ops.py`, `bead` ref/create):** Verify local document existence (against machine hidden sidecar roots) and remote visibility (`beads`/`plans` vs `research`) in `add_artifact_link`; add non-blocking stderr hint on `sase bead create --ref research:...` and `sase bead ref add ... research:...`.
- **Unified `RESEARCH` rendering (`cli_detail_research.py`, `cli_detail_render.py`, `cli_detail_json.py`, ACE TUI):**
  - Render `RESEARCH (N)` beside `APPROVED PLANS` for direct `bead derives-from research:` links and linked/approved plan `research:` frontmatter across all tiers (with `∴` glyph, local H1 title lookup, source badge, wrapped description, copyable `sase artifact read [-p <project>]` command, `LINKS` text dedup, and additive JSON `"research"` array).
  - Decouple `(legend plan)` header suffix from `plan_research` presence.
  - Unlock ACE Beads pane (`beads_data.py`), ACE Plan Approval modal subheader + hidden-clone preview fallback (`_plan_approval_view_verdict.py`, `plan_approval_legend.py`), and tale `plan_research` in `plan_summary.py`.
- **Docs & skills (`docs/reference/work-units/plan-format.md`, `bead-cli-inspection.md`, `artifact-links.md`; `sase_plan.md`, `sase_new_task.md`; reference memory `sase_beads.md`, `sase_artifacts.md`):** Update templates and docs; deploy generated skills after landing (`generated_skills.md`).

### Phase 3: `sase-bob` Safety Fix and Prompt Guidance (`sase-bob`)
- Fix `_ensure_derives_from_link` and `_link_previous_run` in `src/bob_sase/sase_api.py` to filter outgoing `derives-from` edges to `target_ref.startswith("bead:")`, with regression tests covering redo recovery and next-run lineage alongside `bead derives-from research:`.
- Update `REPORT_RULE` and `PLAN_RULE` in `src/bob_sase/linked_section.py` (and matching docs in `docs/dispatch.md` and `docs/bob-contracts.md`).

### Phase 4: `#research/plan` Adoption (`sase-research-artifacts`)
- After the `sase` / `sase-core` release containing Phases 1–2 ships (and raising the `sase` floor if required), update `src/sase_research_artifacts/xprompts/research_plan.md` step 8 to write `research: [{ref: <report-label>, description: <why>}]` directly in frontmatter instead of transient `links:`.

### Verification & 30-Day Review
- Unit/integration tests in `sase-core` (`just check` via `sase tool run check`), `sase` (plan validation across all 3 tiers + downgrade, hidden-clone `plan_research_host`, manual-vs-derived reducer preservation, `link add` missing/private refusals, `sase bead read` text/JSON/cross-project/pager snapshots, ACE TUI research preview), `sase-bob` (redo + previous-run with research link), and `sase-research-artifacts`.
- **30-day check:** Compare (a) the share of new plans mentioning `research:` in their body that populate `research:` frontmatter, (b) the count and description quality of manual `bead derives-from research:` links, and (c) how often cross-project `research:` refusals occur (the empirical trigger for revisiting `research:<project>@<path>`).

---

## Open Questions for Plan Decisions

These are local, well-bounded policy choices suitable for `decisions:` frontmatter when planning:

1. **Unread `research:` refs on `tale` and `epic` plans:** Should `plan_research_host.py` treat an unread `research:` ref on a `tale` or `epic` during an agent turn as an **error** (matching `legend`, enforcing that agents always use `sase artifact read` before citing) or a **warning**? *(Recommended default: **error**, with credit for reading either the `research:` ref or a matching `file:explicit:` snapshot — prevents hallucinated citations while staying frictionless for legitimate planners.)*
2. **Task bead `RESEARCH` rollup from approved plans:** Should `sase bead read <task-id>` include `research:` entries declared on the task's `APPROVED PLANS` (tagged `from plan:<ref>`) inside `RESEARCH`, or show only direct `bead derives-from research:` links on task beads? *(Recommended default: **include both**, tagged `direct` vs `from plan:<ref>` — surfaces commissioned research reports like `dev-2z`'s automatically without backwards graph links.)*
3. **Reference memory updates (`sase_beads.md`, `sase_artifacts.md`):** Per `/sase_memory_write`, include the updates to `sase/memory/sase_beads.md` and `sase/memory/sase_artifacts.md` as explicit memory decisions in the implementation plan.

---

## Governing Decisions & Sources Cited

- `sase` `decisions:rust-core-required` — plan frontmatter schema and relation registry live in `sase-core`.
- `sase` `decisions:corpus-before-mechanism` — defer cross-project `research:<project>@<path>` URI machinery until cross-project volume warrants it.
- `sase` `decisions:machine-link-writes-off-primary` — hidden host-owned sidecar clones back machine link publication and local existence checks.
- `sase` `decisions:project-labels-never-keys` — cross-project `sase artifact read -p <project>` commands render `PROJECT_NAME`, never directory keys.
- `sase` `decisions:live-bead-not-snapshot` — bead link writes do not interrupt running agents or rewrite snapshots.
- Prior designs reviewed: `plan:202612/bob_bead_approved_plans.md` (`dev-44`) and `research:202612/bob_task_report_links/bob_task_report_links.md` (`dev-2z`).
