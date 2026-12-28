# Auto-Linking Research Reports to Bob Task Beads

**Verdict:** **Do not build the naive version; build the refined, layered architecture.**
The user need is real and immediate, but the straightforward interpretation—having `sase-bob`
match Bob ref tasks to files across every project's research sidecar at dispatch time and link
them as `research:` artifacts—fails against **six concrete architectural realities** verified
across `sase`, `sase-core`, `bob-cli`, `sase-bob`, and the live Bob vault. Adjusting the
requirements to fix the provenance and cross-project reference layers first yields an
architecture that is **intuitive** (works for both ref tasks and ref notes with zero manual
syntax), **reliable** (exact capture-time identity, fail-closed dual-sided privacy, zero
`sase artifact doctor` drift), and **beautiful** (copy-pastable `sase artifact read` handles
inline, in `Linked Tasks`, in `LINKS`, on GitHub bead pages, and in SASE's TUI).

---

## 1. Hard Critique: Is This a Good Idea?

### 1.1 The Problem Is Real — And Just Happened

Inspecting Bryan's Bob vault and public SASE beads reveals the exact friction behind this request:

- On **`sase-264`** (`sase.md#^release-train`), Bryan referenced
  `[[sase#^ref-pr-only-mode-go-no-go]]` in a note, then added a mid-run note citing the ref note
  `[[ref/chat/nightly_release_agent]]` (*"find the corresponding research files in the research
  sidecar repo"*), and six minutes later added `[[sase#^ref-nightly-release-agent]]` hoping
  *"The corresponding ref task might link better."*
- What `sase-bob`'s existing `linked_tasks` feature (`sase-24k`) actually rendered on `sase-264`:

  ```text
  LINKED TASKS
    Other tasks, for context. They are not part of this one.

    this task — mentions → “PR-only mode for sase and bob-cli: is it a good idea, and where do you start?”
      ready
  ```

- On **`sase-22p`** (`done/sase_done.md#^other-project-memory`), Bryan referenced
  `[[done/sase_done#^ref-opened-project-instruction-loading]]` and had to type a manual note
  telling the agent: *"See the opened_project_instruction_loading.md file in the research sidecar
  repo for context."*

Because Bob reading tasks (`^ref-*`) have **no bead** (`bead_id = None`) and usually **no child
rows or attachments** (`LinkedTask.needs_copy == False`), `sase-bob`'s linked-task machinery
reaches a dead end: it prints a title and a lane (`ready`), leaving the agent with **no report
path, no owning project, no SASE artifact link, and no `sase artifact read` handle**.

### 1.2 Empirical Corpus Check (`decisions:corpus-before-mechanism`)

SASE's governing decision `decisions:corpus-before-mechanism` (*"No Retrieval Mechanism Before Its
Corpus"*) requires checking the real corpus before designing machinery. A read-only audit of the
Bob vault (`bob ref list -R all -A -f json`, `bob agents list -f json`, and
`bob agents requests -t <locator> -f json` across all 187 unique tasks behind 199 agent notes)
shows:

| Metric | Observed Value | Architectural Implication |
| --- | ---: | --- |
| Total Bob reference notes (`ref/`) | 1,716 | 1,021 `agent-report` (`ref/chat/*`), 695 `external` |
| `agent-report` refs with `research:` frontmatter | **1 / 1,021** (0.1%) | Capture currently discards report path & project |
| `agent-report` refs with `source_markdown` saved | **784 / 1,021** (76.8%) | Exact write-once Markdown exists for verified backfill |
| `agent-report` refs with `agent` / `agent_url` | 128 / 103 | Producer attribution is recent and lacks report path |
| Agent tasks linking any `agent-report` ref | 56 / 187 (29.9%) | 62 total edges; **0** links to external refs |
| Self-produced report edges (`bob ref create -R`) | **53 / 62 (85.5%)** | Naive linking would mostly re-link a bead's own output |
| Genuine prior-report context edges | **9 / 62 (14.5%)** | Across 6 tasks; growing after `sase-24k` & `bob-cli-188` |
| Cross-project prior-report tasks | **2 / 6 (33.3%)** | Cross-project (including private→public) already occurs |

The genuine prior-report corpus is still small today (9 edges across 6 tasks), largely because
linked-task mirroring (`sase-24k`) and auto-linked report reading tasks (`bob-cli-188`) landed
only days earlier—and Bryan immediately hit the missing bridge on `sase-264`. That argues against
building a heavyweight distributed sync daemon, and **in favor of small, composable primitives**
in each owning repo that also deliver standalone SASE-wide value.

### 1.3 Six Concrete Ways a Naive Implementation Would Break

1. **SASE cannot currently reference, render, health-check, or audited-read cross-project
   `research:` documents.**
   - **Grammar (`sase-core/crates/sase_core/src/artifact_ref/wire.rs`):**
     `ArtifactRefPayloadWire::Document { path }` has **no `project` field** (unlike
     `Goal { project: Option<String>, id }` and `Stitch { repo: Option<String>, sha }`).
   - **`sase artifact read` (`sase/src/sase/artifact_cli/read.py`, `references.py`):** Has no
     `--project` flag and resolves `research:<path>` only against the caller's current workspace
     (`launch_artifact_ref_context`). Running
     `sase artifact read research:202612/bob_task_link_mirroring/bob_task_link_mirroring.md` from
     a `dev` workspace fails with `status 'missing'`, searching only `dev`'s research sidecar.
   - **Even same-project `sase artifact read` fails in fresh ephemeral workspaces.** Because
     `research` sidecars default to `auto_clone: false`, `resolve_sidecar_clone_root`
     (`sase/src/sase/sdd/_sidecar_init.py`) points to `<workspace>/sase/repos/research`, which
     does not exist until an agent manually runs `sase repo open research`.
   - **Hosted URLs (`sase/src/sase/sdd/hosted_artifact_links.py`):** `_sidecar_document_url`
     always builds URLs against `self._store.remote_url_for_kind("research")`. Storing a bare
     `research:<path>` from `sase--research` on a `bob-cli` bead produces a **dead 404 GitHub
     link into `bobs-org/bob-cli--research`**.
   - **Health checks (`sase/src/sase/artifact_cli/_link_health_refs.py`):** `dangling_refs`
     resolves foreign `bead:` refs via `ForeignBeads`, but checks every `research:` ref only
     against the local project context—so any foreign `research:` link makes
     `sase artifact doctor` exit `1`.
   - **Sidecar table staleness (`sase/src/sase/artifact_cli/_link_health_tables.py`):** Even for
     a **same-project** `research:` link, writing directly to the bead store via
     `project.add_link` (as `sase-bob` does for `bead:→bead:` links in `sase_api.py`) bypasses
     sidecar `## Links` table updates. Because research reports already carry managed `## Links`
     or `## Referenced By` blocks, `sase artifact doctor` will immediately report `stale_tables`.

2. **Bob does not know where 99.9% of captured reports live.**
   - `bob_research_capture` (the `sase-research-artifacts@research-highlights` hook command in
     `chezmoi`) receives both `SASE_FILE_HOOK_PROJECT` and the report's exact path inside the
     research sidecar (`argv[1]` relative to `cwd`), then drops both before calling
     `bob ref create <target> --include-id -N <stem> -P <project>`.
   - `bob-cli` already declares `FIELD_RESEARCH = "research"` (`highlights_ref/mod.rs`) and
     projects it as `RefRow.research_ref` (`ref_library/mod.rs`), but `bob ref create` has no
     flag to populate it.
   - Relying on runtime stem-matching across all enabled research sidecars is unacceptable: it
     breaks after `bob ref rename` (`decisions:reference-ids-follow-file-stems` changes `id`
     along with the filename stem), collides when two months or projects share a stem, and burns
     `sase-bob`'s 30-second ledger-lock budget (`GATHER_SECONDS`).

3. **85.5% of ref-task links on agent tasks are self-produced loops.**
   - When a Bob task runs a research swarm or agent and commits a report, `bob_research_capture`
     calls `bob ref create -R <task>` (`bob-cli-188`), which adds a `LINKS:` entry on the new
     `^ref-*` reading task pointing back to the originating task.
   - Without filtering self-produced reports, `late_links` would treat a bead's own output as a
     "newly linked task" and either spam redundant links/notes or disrupt running planning-swarm
     beads while `.plan` is active.

4. **Restricting to ref tasks misses direct ref-note links.**
   - On `sase-264`, Bryan's first natural instinct was linking `[[ref/chat/nightly_release_agent]]`
     (a `note` target), not `[[sase#^ref-nightly-release-agent]]` (a `task` target). Currently
     `sase-bob`'s `task_links()` discards all inline `target.kind == "note"` links. Requiring
     Bryan to remember *"always link the `^ref-*` task, never the `ref/chat/*` note"* is
     unintuitive.

5. **Cross-project links introduce two opposite privacy-leak vectors.**
   - **Private report → public bead:** A public bead (e.g., in `dev`, `sase`, or `bob-cli`)
     referencing a ref task whose report lives in a private research sidecar would leak the
     private project name and report path into a public GitHub bead store if only the Bob note's
     `parent_chain` were checked. Both the Bob note chain **and** the owning research sidecar
     repo must be proven public (fail-closed).
   - **Private bead → public report:** A private bead referencing a public report (which already
     happened in the vault: a private project's bead linked to a report in `dev--research`) must
     **never** write a backlink event (`bead:<private-id>` + description) into the public
     research sidecar's `link-events/` or `## Links` table.

6. **Copying research reports as bead attachments would be an anti-pattern.**
   - `sase-bob` copies non-bead linked tasks as `linked-<block-id>.md` attachments (capped at
     32 KB per file, 8 files per bead). Research reports routinely exceed 32 KB, already live in
     versioned Git sidecars, and require **audited** `sase artifact read` (which records
     consumption, strips managed tables, and warns on `supersedes`). Links—not copies—are the
     right representation.

---

## 2. Proposed Adjustments to the Requirements

Before committing to implementation, seven adjustments should be made explicit:

| # | Original Requirement / Assumption | Recommended Adjustment | Justification |
| --- | --- | --- | --- |
| 1 | Match ref tasks to *"a known report in any research sidecar repo"* | **Record exact provenance at capture time** (`research: <project>@<relpath>`) in Bob frontmatter/marker; optionally backfill existing refs once via verified content hash. **No fuzzy runtime scanning.** | Survives `bob ref rename`, zero false positives, sub-millisecond read during `sase-bob`'s ledger lock. |
| 2 | Trigger only when a task references a **ref task** (`^ref-*`) | Trigger on **both ref tasks (`^ref-*` / legacy `^ref`) and direct ref-note links (`ref/chat/*`, inline or managed)**, strictly 1-hop. | Matches how Bryan actually links reports (`sase-264`), eliminates syntax guesswork, preserves 1-hop bound. |
| 3 | Make it clear to agents how to run `sase artifact read` | **Add first-class `<kind>:<project>@<path>` document refs and read-only hidden-clone fallback** to `sase-core` + `sase` so `sase artifact read <ref> "<why>"` actually succeeds cross-project and without manual `sase repo open research`. | Telling an agent to run `sase artifact read` on a foreign or uncloned report fails today; fixing `sase` makes the command honest and universal. |
| 4 | Link every referenced ref task with a known report | **Filter out self-produced reports** (`ref.agent` belongs to this bead's own run) on the originating bead, while still surfacing them on redo generations (`N+1`) and other tasks. | Eliminates 85.5% of noise from `bob ref create -R` feedback loops without losing redo context. |
| 5 | Uniform cross-project artifact linking | **Same-project:** bead link + async `artifact-link-outbox` event to hidden `research` clone. **Cross-project:** unilateral bead-store-only link (`research:<project>@<path>`). | Prevents private-bead→public-report leaks, keeps `sase-bob` writing only to the bead's own store, and prevents `stale_tables` in `sase artifact doctor`. |
| 6 | Public/private exposure check inherited from linked tasks | **Dual-sided fail-closed visibility gate:** on a public bead, require *both* the Bob ref task/note chain to pass `_may_show` *and* `VisibilityResolver.for_store(report_project, "research") == "public"`. | A ref task filed in a public Bob note could still point at a private research sidecar; checking only one side leaks. |
| 7 | Relation semantics on the bead link | Use `implements` only for authored incoming `implemented by` (non-self); use `related` for `mentions`, `links to`, `extended by`, and everything else. | Preserves SASE prompt-expansion signal (`(linked: …)` includes `implements` and omits broad `related`). |

---

## 3. Design Options Evaluated

| Option | Description | Reliability | Privacy | UX / Beauty | Maintenance | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| **A. Heuristic `sase-bob` scanner** | `sase-bob` scans all 10 research sidecars by ref stem/title at dispatch time; stores bare `research:<path>` | Poor (breaks on rename, month/stem collisions, `sase artifact doctor` fails on foreign refs) | Fragile | Broken `sase artifact read` cross-project | High (tick latency, git scans under lock) | **Reject** |
| **B. Prose-only pointer (no SASE artifact link)** | Only add `research:<project>@<path>` text to `Linked Tasks` and inline `BOB TASK`; write no bead link | Medium (still needs capture provenance + `sase artifact read` cross-project fix) | Easy | Misses `LINKS`, clickable GitHub bead-page URLs, and SASE TUI `$` jump | Low | **Fallback / MVP subset** |
| **C. Bidirectional cross-project link replication** | Write `link-events/` into foreign project `research` sidecars too | Complex (cross-project locks, partial commits, retry queues) | **Unsafe** (private bead leaks into public research repo) | Marginal gain on foreign reports | Very high | **Reject** |
| **D. Layered Architecture (Recommended)** | Capture provenance in `bob-cli` + `bob_research_capture`; first-class `<kind>:<project>@<path>` & read-only fallback in `sase-core`/`sase`; `LinkedTaskFinder` integration in `sase-bob` (unilateral cross-project, outbox same-project) | **High** (exact provenance, doctor-clean, rename-proof, graceful degradation) | **Fail-closed** on both sides | **Excellent** (inline, `Linked Tasks`, `LINKS`, GitHub URL, TUI `$`, one-command `sase artifact read`) | **Clean** (each repo owns its own domain) | **Recommend** |

---

## 4. Recommended Architecture

### 4.1 Ownership Boundaries Across Repositories

Each repository stays strictly inside its existing architectural boundary (`decisions:rust-core-required`,
`decisions:task-owned-sase-blocks`, `decisions:machine-link-writes-off-primary`):

| Component | Owns | Proposed Change | Boundary Invariant |
| --- | --- | --- | --- |
| **`sase` file hooks + `chezmoi` (`bob_research_capture`)** | Passing canonical report coordinates when a research report commits | Export `SASE_FILE_HOOK_RELPATH` (or derive relpath from `target` relative to `cwd`); pass `--research "<project>@<relpath>"` to `bob ref create` | Capture records coordinates once at birth; never mutates vault outside `bob ref create` |
| **`bob-cli`** | Vault ref frontmatter, PDF marker projection, and `bob agents requests` JSON | Add `--research <VALUE>` to `bob ref create` (preserving `FIELD_RESEARCH` on rename/overwrite); emit optional additive `ref` metadata on `agents requests` link `Target`s | `bob-cli` imports zero SASE code; treats `research` string as opaque validated UTF-8; reads only the target note (no 1,718-note library scan) |
| **`sase-core` + `sase`** | Artifact-ref grammar, audited reads, hosted URLs, doctor health, TUI navigation | Add optional `project: Option<String>` to `ArtifactRefPayloadWire::Document` (`<kind>:<project>@<path>`); add read-only hidden-clone fallback & `-p/--project` to `sase artifact read`; teach `HostedArtifactLinks`, `dangling_refs`, `ownership.rs`, `evidence_resolution`, and `row_resolution` about foreign document refs | Cross-project document refs never write into foreign sidecars; private reads never publish back-edges to public repos |
| **`sase-bob`** | Mirroring Bob tasks onto `bob` beads, exposure gating, `Linked Tasks`, `late_links`, `live_updates` | Extend `LinkedTaskFinder`, `SurgicalLinks`, `linked_section`, `draft`, `sase_api`, `late_links`, and `live_updates` to recognize ref tasks & ref notes with `research_ref` | Writes only to the bead's own store (plus local project outbox for same-project); never copies report bodies as bead attachments; fails soft on older `bob-cli`/`sase` |

### 4.2 Decision & Safety Flow

**Reader question:** When should a Bob task's link to a reference become a bead research link?

```mermaid
---
title: "When does a Bob reference link become a bead research link?"
accTitle: "Decision rules for linking Bob ref tasks and notes to beads"
accDescr: "Four checks gate Bob ref links on recorded provenance, self-production, dual-sided privacy, and project scope."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 14
    wrappingWidth: 190
---
flowchart TD
  Q1{{"`**Ref with<br/>research_ref?**`"}}
  Q2{{"`**Self-produced<br/>by bead?**`"}}
  Q3{{"`**Passes<br/>privacy gate?**`"}}
  Q4{{"`**Same SASE<br/>project?**`"}}
  ORD["`**Ordinary link**<br/>Existing bead / copy`"]
  SKIP["`**Skip self-loop**<br/>In bead return`"]
  HIDE["`**Withhold & count**<br/>Hide private report`"]
  SAME["`**research:path**<br/>Bead link + outbox`"]
  CROSS["`**research:proj@path**<br/>Bead store only`"]
  Q1 -->|No| ORD
  Q1 -->|Yes| Q2
  Q2 -->|Yes| SKIP
  Q2 -->|No| Q3
  Q3 -->|Fail| HIDE
  Q3 -->|Pass| Q4
  Q4 -->|Yes| SAME
  Q4 -->|No| CROSS
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class Q1,Q2,Q3,Q4 decision
  class SAME,CROSS outcome
  class HIDE risk
```

*Caption: Only Bob ref links carrying recorded provenance that clear the self-production and
dual-sided privacy gates become bead research links; same-project links publish asynchronously
to the local research sidecar while cross-project links stay unilateral in the bead store.*

---

## 5. Detailed Specification by Layer

### 5.1 Layer 1: `sase-core` & `sase` — First-Class Cross-Project Document Refs & Reliable Audited Reads

#### A. Canonical Grammar (`sase_core::artifact_ref`)

Extend `ArtifactRefPayloadWire::Document` with an optional project qualifier, matching the exact
`@`-separator convention already used by `goal:<project>@<id>` and `stitch:<repo>@<sha>`:

- **Unqualified (same-project):** `research:202612/bob_task_link_mirroring/bob_task_link_mirroring.md`
- **Project-qualified (cross-project):** `research:sase@202612/bob_task_link_mirroring/bob_task_link_mirroring.md`
- **Parsing rule:** Inside `parse_payload(ArtifactRefKindWire::Document { role }, payload)` (for
  non-`attachment` roles), if `payload.split_once('@')` yields `(prefix, rest)` where
  `!prefix.contains('/')`, validate `validate_project(prefix)` and `validate_path_payload("document", rest)`, producing
  `Document { project: Some(prefix), path: rest }`. Otherwise produce
  `Document { project: None, path: payload }`.
- **Scanning:** `scan_artifact_refs` in `scanner.rs` already accepts `@` inside unquoted ref
  payloads, so `@research:sase@202612/...` tokenizes cleanly with no lexer breakage.
- **Wire versioning:** Per `sase-core/AGENTS.md`, `project: Option<String>` with
  `#[serde(default, skip_serializing_if = "Option::is_none")]` keeps existing unqualified
  serialized payloads unchanged; bump `ARTIFACT_REF_PARSE_WIRE_SCHEMA_VERSION` if strict schema
  negotiation is desired across `sase` and `sase-core-rs`, and update `sase-core-revision.txt`.

#### B. Making `sase artifact read` Work Everywhere (Same-Project & Cross-Project)

Today, `sase artifact read` fails in two common situations: (1) any cross-project `research:` ref,
and (2) a same-project `research:` ref in an ephemeral workspace where `research` (`auto_clone:
false`) was never opened via `sase repo open research`.

Fix `resolve_cli_reference` and `sase artifact read` (plus `show`, `path`, `open`):

1. **Accept both forms:** `sase artifact read research:sase@202612/foo/foo.md "<reason>"` and
   ergonomic `-p / --project sase` sugar with `research:202612/foo/foo.md` (mirroring
   `sase memory read -p <project>`). Refuse conflicting `-p` and inline `<project>@`.
2. **Read-only resolution order for document kinds:**
   - **Same project as cwd:** check `<workspace>/sase/repos/<role>` first (so an agent's own
     uncommitted edits in an opened sidecar remain readable).
   - **Fallback (uncloned same-project OR any foreign `<project>@<path>`):** look up the target
     project's enabled record and resolve its **hidden host-owned clone**
     (`~/.sase/projects/<project_key>/repos/<role>` via `ensure_hidden_sidecar_clone_root` in
     `_artifact_link_machine_store.py`, or read-only `git show origin/HEAD:<path>` if present;
     if missing, lazily materialize the hidden clone read-only, using the primary checkout's
     sidecar only as a `--reference` object pool, never mutating the primary checkout).
   - **Freshness:** If the path is absent at the cached hidden-clone tip, perform one bounded
     `git fetch --no-tags origin` (respecting a short timeout) before returning `missing`, just
     like `sase artifact resolve` does in `evidence_resolution_documents.py`.
3. **Audited-read & privacy semantics:**
   - Always write the audited read row to the **caller's** project read log and the global
     consumption ledger with the exact canonical ref (`research:sase@202612/...`).
   - For the `read` link-graph edge: if same-project, publish normally; if cross-project, record
     the `read` edge only in the caller's project link aggregate/local receipt store so a private
     agent reading a public report never writes a `read-by` row into a public research sidecar.

#### C. Hosted URLs, Doctor Health, Ownership, and TUI

- **`HostedArtifactLinks._document_url` (`sase/src/sase/sdd/hosted_artifact_links.py`):** When
  `parsed.payload.project` is set and differs from the local project, look up that project's
  recorded sidecar remote URL from enabled project records (mirroring `_bead_url`'s
  `recorded_beads_repository_for_prefix`) and render
  `https://github.com/<owner>/<proj>--research/blob/HEAD/<path>`. Unknown/disabled projects stay
  plain text (never a dead local-repo URL).
- **`sase artifact doctor` (`_link_health_refs.py`):** Add `ForeignDocuments` alongside
  `ForeignBeads`: check `research:<project>@<path>` against `<project>`'s research sidecar if
  enabled and readable on this machine; skip unreadable/unknown foreign owners instead of
  emitting false-positive `dangling` errors.
- **Ownership (`sase_core/src/artifact_link/ownership.rs`):** A document ref carrying a foreign
  project qualifier (`project != store.project`) is treated as **foreign / unowned by local
  sidecars**, so bead-side edges targeting `research:<other>@<path>` require only the local bead
  store receipt and never demand a local `research` sidecar root.
- **Same-project sidecar sync (`sase/src/sase/sdd/_artifact_link_store_bead_rows.py` /
  outbox):** Expose one clean helper on `sase`'s machine-writer surface so when `sase-bob` writes
  a **same-project** `bead:<id> → research:<path>` link, it both writes the `LinkAdded` event in
  the bead store immediately *and* appends the matching `edge-put` event to the project's
  `artifact-link-outbox.jsonl` (hinting the `publication` AXE routine). Within ~15 seconds, the
  machine-owned hidden `research` clone commits the event and updates the report's `## Links`
  table (`decisions:machine-link-writes-off-primary`), guaranteeing zero `stale_tables` in
  `sase artifact doctor` and zero added latency in `sase-bob`'s tick.
- **SASE TUI (`row_resolution.rs`):** Parse `project` from `research:<project>@<path>` and probe
  `["ref:research.project.id", project, path]`, which `artifact_row_index_keys` already indexes!
  Pressing `$` on a bead in SASE's TUI jumps straight to the report even across projects.
- **`sase artifact resolve` (`_evidence_resolution_targets.py`):** Honor explicit
  `<project>@<path>` directly without scanning every enabled project.

---

### 5.2 Layer 2: `bob_research_capture` + `bob-cli` — Authoritative Provenance at Birth

#### A. Capture-Time Recording (`sase` file hooks + `chezmoi/home/bin/executable_bob_research_capture`)

1. In `sase/src/sase/file_hooks/runner.py`, export `SASE_FILE_HOOK_RELPATH` alongside
   `SASE_FILE_HOOK_PROJECT`, `SASE_FILE_HOOK_AGENT`, and `SASE_FILE_HOOK_AGENT_URL` (with
   fallback in `bob_research_capture` to `Path(target).relative_to(Path.cwd()).as_posix()` when
   running on an older `sase`).
2. In `bob_research_capture`, validate that `project` matches `^[A-Za-z0-9][A-Za-z0-9._-]*$` and
   `relpath` sits under `20\d{4}/`, then pass `--research f"{project}@{relpath}"` to
   `bob ref create` (feature-detected via `supports_flags(help_text, "--research")`, matching
   how `-g`, `-u`, and `-R` are already feature-detected!).

#### B. `bob-cli` Storage & `bob agents requests` Projection

1. **`bob ref create --research <VALUE>`:**
   - Accepts `<project>@<relpath>` or legacy `<relpath>` (stripping an optional leading
     `research:`, rejecting control chars, `..`, backslashes, and whitespace).
   - Writes `FIELD_RESEARCH` (`research: sase@202612/usage_paced_size_aliases/usage_paced_size_aliases.md`)
     into both the PDF marker and ref note frontmatter at birth and on `-f=overwrite` (reusing
     the existing `FIELD_RESEARCH` synced field in `highlights_ref/mod.rs` and `projection.rs`).
   - `bob ref rename` already preserves `research:` verbatim (`decisions:reference-renames-keep-identity`),
     so renaming a ref note or reading task never breaks its link to the research sidecar.
   - `RefRow.research_ref` in `ref_library/mod.rs` already renders `format!("research:{value}")`
     → `research:sase@202612/usage_paced_size_aliases/usage_paced_size_aliases.md`!
2. **Additive `ref` metadata on `bob agents requests` (`src/native/agents/requests/targets.rs`):**
   - When `Vault::target` resolves a link whose target is either:
     - a **ref note** (path under configured `ref_dir`, frontmatter `type: "[[ref]]"`), OR
     - a **ref task** (a `#task` whose block ID starts with `ref-` or equals `ref`, or whose
       `title_parts` embeds/links a `ref/` note, or whose residence note has `type: "[[ref]]"`),
   - read **only that single ref note's frontmatter** (no full library scan) and attach an
     optional additive `ref` object on `Target` (within `schema_version: 4`, ignored by older
     `sase-bob` versions via `raw`):

     ```json
     "ref": {
       "path": "ref/chat/nightly_release_agent.md",
       "title": "Should a nightly agent release sase, instead of PR-only mode or a dev branch?",
       "origin": "agent-report",
       "research_ref": "research:sase@202612/nightly_release_agent/nightly_release_agent.md",
       "agent": "sase-261"
     }
     ```

   - **Why `agent` is included alongside `research_ref`:** It lets `sase-bob` detect
     self-produced reports (`ref.agent` belongs to the bead's own run) in O(1) without extra
     `bob` calls!
   - **Legacy fallback compatibility:** If `bob ref create` wrote a legacy unqualified `research:`
     value (like the 1 existing note `research:202608/xprompt_role_binding/xprompt_role_binding.md`),
     `research_ref` carries the unqualified form; `sase-bob` resolves it only if unambiguous.

---

### 5.3 Layer 3: `sase-bob` — Intuitive, Safe, Beautiful Bead Integration

#### A. Discovery & Qualification (`bob_sase/linked_tasks.py`)

Extend `LinkedTaskFinder` with a sibling concept `LinkedResearch` (or fields on `LinkedTask` +
a new `LinkedRefNote` for direct `ref/chat/*` links) while keeping the existing 1-hop limit,
`LINKED_TASK_LIMIT = 20`, `GATHER_SECONDS = 30.0`, and `bob_sase.linked_tasks.enabled` kill
switch:

1. **Collect candidates from all link locations:**
   - Managed lines (`Links`, `Linked-from`, `Depends-On`, `Blocks`) targeting a ref task OR a
     ref note (`target.ref is not None`).
   - Inline links in `title_parts` and `rows` targeting a ref task OR a ref note
     (`target.kind in {"task", "note"}` with `target.ref is not None`).
   - Deduplicate by canonical `(report_project, report_path)` (strongest `LinkStrength` wins).
     Notice that in `sase-264`, where Bryan linked *both* `[[ref/chat/nightly_release_agent]]`
     and `[[sase#^ref-nightly-release-agent]]`, deduplicating by resolved report produces **one
     clean link** instead of two duplicates!
2. **Parse & resolve the owning SASE project:**
   - Qualified `research:<project>@<path>`: match `<project>` against enabled `SaseProject`s in
     `self._directory.projects()`. Unknown/disabled project → count as `unreadable`, never guess.
   - Unqualified legacy `research:<path>`: route using the ref task's/note's own Bob route (only
     if unambiguous); otherwise skip.
   - **Verify existence?** Optional fail-soft check or trust capture-time provenance (remember
     `sase-bob` should NOT clone 10 research repos in the tick; if the report was later moved in
     Git, `sase artifact doctor --fix` / `sase artifact read` drift resolution handles it!).
3. **Self-produced loop filter:**
   - Check if `target.ref.agent` belongs to the bead currently being drafted/checked (matching
     `<bead_id>`, `<bead_id>.*`, `<bead_id>--*`, or `research.<bead_id>.*` — same rule as
     `bob_research_capture`).
   - If self-produced: skip adding it as a context link or `late_note` on that same bead. (On a
     redo bead `B2`, `ref.agent` matches `B1 != B2`, so `B2` *does* inherit `B1`'s report!)
4. **Dual-sided fail-closed privacy gate:**
   - **Gate 1 (Bob side):** The ref task / ref note must pass `LinkedTaskFinder._may_show` (no
     `private_sources` ancestor in `chain_stems`; on a public bead, the ref task/note itself must
     route to a public project).
   - **Gate 2 (Research sidecar side):** When the destination bead's visibility is `"public"`
     (or anything other than `"private"`), check
     `VisibilityResolver.for_store(report_project, "research").visibility == "public"`. If
     `"private"` or `"unknown"`, **withhold completely** (increment `private` count; never emit
     the project name, report path, or title).
   - On a `"private"` bead, reports from both private and public research sidecars are allowed.
5. **Normalize stored ref relative to destination bead's project:**
   - If `report_project.key == destination_project.key`: canonical ref is
     `research:<relpath>` (unqualified).
   - If `report_project.key != destination_project.key`: canonical ref is
     `research:<report_project.name>@<relpath>` (project-qualified).

#### B. What Agents Actually See (Before vs. After on `sase-264`)

Consider how `sase-264` (`sase.md#^release-train`) transforms with this design:

**1. Inline in `BOB TASK` (`bob_sase/mirror.py` — `SurgicalLinks`):**
```text
Notes:
- See “PR-only mode for sase and bob-cli: is it a good idea, and where do you start?” (research:202612/pr_only_mode_go_no_go/pr_only_mode_go_no_go.md) for context.
- 2026-12-27 17:48 — Make sure you also keep “Should a nightly agent release sase, instead of PR-only mode or a dev branch?” (research:202612/nightly_release_agent/nightly_release_agent.md) in mind ...
```
- Uses the exact same parenthetical grammar as `(bead:bob-cli-15m)`.
- Kept out of `MirrorRender.plain_text` so `mirror_digest` stays completely unchanged (zero
  spurious live-update triggers).
- When Bryan adds a ref link mid-run (as at 17:48/17:54 on `sase-264`), `live_updates` re-renders
  through `LinkedTaskFinder`, so the running agent sees the exact `(research:...)` handle right
  inside the `Bob task updated` note!

**2. In `LINKED TASKS` (`bob_sase/linked_section.py`):**
```text
Other tasks, for context. They are not part of this one.

this task — mentions → “PR-only mode for sase and bob-cli: is it a good idea, and where do you start?”
  ready · research:202612/pr_only_mode_go_no_go/pr_only_mode_go_no_go.md (in sase)

this task — mentions → “Should a nightly agent release sase, instead of PR-only mode or a dev branch?”
  ready · research:202612/nightly_release_agent/nightly_release_agent.md (in sase)
```
And for a cross-project example (e.g., a `bob-cli` bead referencing a `sase` report):
```text
“Bob SASE Block Launch Latency” — links to → this task
  done · research:sase@202612/bob_sase_block_launch_latency/bob_sase_block_launch_latency.md (in sase)
```
- Never copies the report Markdown as a `linked-*.md` attachment (`needs_copy` stays false for
  reports unless the ref task line itself has authored child notes/rows, in which case `snapshot:`
  appears *alongside* `research:` so personal task notes are still preserved).

**3. In `LINKS` (`sase bead read` & GitHub bead page `## Links` table):**
```text
LINKS (2)
  ↔ related · research:202612/pr_only_mode_go_no_go/pr_only_mode_go_no_go.md
    sase-264 — mentions → research:202612/pr_only_mode_go_no_go/pr_only_mode_go_no_go.md
    derived · added 2026-12-27T22:45:00Z by bob-dispatch
  ↔ related · research:202612/nightly_release_agent/nightly_release_agent.md
    sase-264 — mentions → research:202612/nightly_release_agent/nightly_release_agent.md
    derived · added 2026-12-27T22:55:00Z by bob-dispatch
```
- On the GitHub bead page, the Artifact column renders a clickable GitHub URL pointing straight
  to `<owner>/<project>--research/blob/HEAD/<path>`.
- Relation mapping: incoming authored `implemented by` → `bead:<id> implements research:...`;
  all other labels (`mentions`, `links to`, `extended by`, `depends on`) → `related`.
- Existing curated links (`manual`, `migrated`, `derived`) between the pair are never overwritten.

**4. In `DESCRIPTION` (`bob_sase/draft.py` — `LINKED_LEAD_IN`):**
Appended **only** when the bead has at least one linked research report (zero prompt bloat on
ordinary beads):
```text
For any linked `research:…` report (including cross-project `research:<project>@<path>`
refs), read it with `sase artifact read <ref> "<why>"` so the read is audited; do not
read sidecar files directly.
```

**5. In `late_links` (`bob_sase/late_links.py`) & `relink` / ID-collision repair:**
- A newly linked ref with a known `research_ref` behaves like a linked task with a bead: its
  SASE artifact link is written **immediately** (even while the agent is running), without
  triggering a disruptive `late_note`.
- Track linked research targets in the ledger's `linked_targets` table (storing the canonical
  `research:...` ref alongside/instead of `bead_id`) so checks are idempotent and never write
  twice.
- Include research links in `_repair_moved_links` (`sase_api.py`) if a bead ID is renamed during
  publication due to a multi-machine ID collision.
- Also support the `#bob` local prompt (`prompt.py`) and `sase bob mirror` preview so every
  surface agrees.

---

## 6. Edge Cases & Failure Modes

| Edge Case | Behavior Under Recommended Design |
| --- | --- |
| **Bob ref renamed (`bob ref rename`)** | `research:` frontmatter is preserved verbatim; link continues resolving to the exact sidecar path. |
| **Report recaptured (`-f overwrite` vs `-f reread`)** | Overwrite updates `research:` on the existing note; reread creates a new note/task carrying the new `research:` value. |
| **Report moved or renamed inside research sidecar** | `sase artifact read` drift resolution / `sase artifact doctor --fix` (Git rename tracking) handles same-project moves; foreign moves return actionable `missing` diagnostics without breaking the bead or tick. |
| **Same report linked as both ref note and ref task** | Deduplicated by canonical `(project, path)`, keeping the strongest relation label (`Linked Tasks` and `LINKS` show one row). |
| **Ref task has personal notes written by Bryan under it** | Keeps `research:...` *and* attaches `snapshot: linked-ref-<slug>.md` for the task's child rows (never copying the report itself). |
| **Older `bob-cli` (no `ref` on `Target`) or older `sase` (no `research:<proj>@<path>`)** | Fails soft: older `bob-cli` omits `ref` (behaves identically to today); `sase-bob` capability-checks `sase`'s cross-project document-ref support and skips foreign `research:` links (still rendering same-project or prose fallback) while `sase bob doctor` warns. |
| **Private report linked from a public Bob task** | Withheld by Gate 2 (`VisibilityResolver.for_store(proj, "research") != "public"`), counted in `"N linked tasks are private and not shown"`, zero bytes leaked. |
| **Public report linked from a private Bob task** | Linked unilaterally in the private bead store (`research:<pub>@<path>`); nothing is ever written to the public research sidecar. |
| **Existing 1,020 historical `agent-report` refs lacking `research:`** | Cleanly skipped at runtime (no brittle guessing). Optionally backfilled in one revertable commit by matching `.bob/ref-sources/chat/<stem>--<hash>/source.md` (784 refs already verified!) against research sidecar blobs across enabled projects—writing `research: <project>@<path>` only on a unique content-verified match. |

---

## 7. Phased Rollout Plan

Each phase is independently useful, testable, and reversible:

1. **Phase 1 — `sase-core` + `sase`: Cross-Project Document Refs & Reliable `sase artifact read`**
   - Add optional `project` to `ArtifactRefPayloadWire::Document` (`<kind>:<project>@<path>`) in
     `sase-core`, bind through `sase_core_py`, and ratchet `sase-core-revision.txt` in `sase`.
   - Upgrade `sase artifact read|show|path|open` with `-p/--project`, `<project>@<path>`, and
     read-only hidden-clone fallback (fixing uncloned ephemeral workspaces for same-project too).
   - Update `HostedArtifactLinks`, `dangling_refs` (`ForeignDocuments`), `ownership.rs` (foreign
     document endpoints), `evidence_resolution`, and TUI `row_resolution`.
   - *Standalone value:* Every SASE agent, plan, and bead gains cross-project audited research and
     plan reads immediately.
2. **Phase 2 — `bob-cli` + `sase` file hooks + `chezmoi`: Capture-Time Provenance**
   - Export `SASE_FILE_HOOK_RELPATH` from `sase/file_hooks/runner.py`.
   - Add `--research <VALUE>` to `bob ref create` and additive `ref` metadata on `bob agents
     requests` link targets in `bob-cli`.
   - Update `bob_research_capture` in `chezmoi` to pass `--research "<project>@<relpath>"`.
   - *Standalone value:* Every newly captured research report in Bob carries durable,
     rename-safe SASE provenance visible in `bob ref show` and `bob agents requests`.
3. **Phase 3 — `sase-bob`: Bead Research Linking, Mirroring, and Late Links**
   - Extend `LinkedTaskFinder`, `SurgicalLinks`, `linked_section`, `draft`, `sase_api`,
     `late_links`, `live_updates`, `relink`, and `doctor` under the existing
     `bob_sase.linked_tasks.enabled` switch (plus a dedicated sub-flag
     `linked_tasks.research_reports: true` if desired for staged rollout).
   - Same-project bead links enqueue a local `artifact-link-outbox` event for the hidden
     `research` clone; cross-project links stay unilateral in the bead store.
   - Add end-to-end tests covering same-project, cross-project, private↔public exposure denial,
     self-loop suppression, redo inheritance, mid-run live updates, and `sase artifact doctor`.
4. **Phase 4 (Optional) — One-Time Verified Historical Backfill**
   - Add a dry-run-first backfill command (or extend `bob ref attach-source` / standalone script)
     that matches `.bob/ref-sources/chat/*` hashes against enabled research sidecars and writes
     `research: <project>@<path>` only on unique verified matches. Run once to retroactively
     enrich the existing ~784 source-backed `agent-report` refs.

---

## 8. Final Recommendation

**Move forward with Option D (the Layered Architecture) in Phases 1–3, followed by optional
Phase 4 backfill.** Do *not* ship a `sase-bob`-only heuristic matcher: without capture-time
provenance in `bob-cli` and cross-project `<kind>:<project>@<path>` resolution + read-only
hidden-clone fallback in `sase-core`/`sase`, auto-linked research reports would fail on the
exact cross-project audited reads Bryan wants, break `sase artifact doctor`, and risk
private-to-public metadata leaks. With Phases 1–3 in place, linking either a ref task or a ref
note in Obsidian automatically gives every working agent—and every human reader on GitHub or in
SASE's TUI—a verified, privacy-safe, one-command `sase artifact read` bridge to the exact report.
