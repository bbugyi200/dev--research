# Migrating SASE Area GitHub Repositories from `bbugyi200/` to `bugyi-life/`

2026-12-29 · Bead `dev-3w` (supersedes `dev-3b`) · Independent Research Report (`gem`)

> **Executive Verdict:** Moving the 7 active SASE area repositories and their 36 active
> sidecars (43 repositories total) from `bbugyi200/` to `bugyi-life/` is **a sound
> organizational move, but executing it on today's SASE would immediately break 6 of the
> 7 projects across 3 machines**. Do **not** start transferring repositories until one
> focused prerequisite epic lands in SASE (fixing agent-page publication, artifact-link
> validation, and workspace cleanup on project-key changes, proved first on already
> affected `fleet`) and `sase-260.1` finishes landing configured `projects:` in chezmoi.
> Meanwhile, Stage 0 (`bugyi-life` org hardening, `github_orgs`, and the public
> `bugyi-life/life` README) can ship immediately with zero fleet disruption.

---

## 1. Critique of the Plan

### 1.1 Is this a good idea?

**Yes, structurally — with zero GitHub feature gain and meaningful SASE migration cost.**

- **Why it is worth doing:**
  - **Namespace hygiene:** The 7 area repos and 36 active sidecars (43 repos, or 45
    including two private pre-purge archives) represent **25% of `bbugyi200`'s 172
    repositories**, currently mixed with coursework, archived experiments, forks, and
    standalone open-source tools. Grouping them under `bugyi-life/` mirrors the
    established `sase-org/` and `bobs-org/` separation.
  - **Architectural coherence:** It gives the newly created root repository
    `bugyi-life/life` (modeled on Bob's `life.md` vault root from `bob-cli-19o`) a
    dedicated namespace that aligns with the Bob area hierarchy and prepares for any
    optional future SASE parent-project tree (`bob-cli-19u`).
  - **Centralized access boundary:** All life-area repositories share one organization
    administration surface rather than relying on per-repo settings under a personal
    account.
- **What it does _not_ give you:**
  - **No GitHub tier upgrade:** Both `bbugyi200` and `bugyi-life` are on GitHub's Free
    plan (`plan.name: "free"`, `filled_seats: 1`). Private repositories do not gain
    protected branches or Enterprise features (and lose nothing either).
  - **No automatic SASE benefit today:** SASE does not yet have parent-project
    inheritance (`bob-cli-19u`); all organizational benefits come from GitHub/checkout
    clarity and future readiness.

### 1.2 Why executing the plan as written right now would backfire

The Dec 25 `bbugyi200/tailnet` → `bbugyi200/fleet` rename (`bob-cli-15w`) proved
empirically what happens whenever a GitHub project's `owner/repo` changes. Because
`sase-github` derives the canonical project key as `gh_<owner>__<repo>`
(`sase_github/workspace/projects.py`), moving `bbugyi200/<area>` to `bugyi-life/<area>`
forces a **project-key change** (`gh_bbugyi200__<area>` → `gh_bugyi-life__<area>`) on
every machine — hitting the exact same failure modes as the `tailnet` → `fleet` rename,
multiplied across 7 projects at once.

```mermaid
---
title: "What survives an org transfer, and what breaks in SASE?"
accTitle: "Effects of transferring area repos from bbugyi200 to bugyi-life"
accDescr: "Transferring 43 repos on GitHub preserves repo IDs, web and Git redirects, and sase-bob routing and privacy. Inside SASE, the new owner changes the project key, breaking 14 agent manifests, 1,825 artifact link events, 7 epic recovery records, and 35 apollo numbered workspaces plus configured project matching."
config:
  layout: dagre
  flowchart:
    rankSpacing: 24
    nodeSpacing: 20
    wrappingWidth: 240
    subGraphTitleMargin:
      top: 10
      bottom: 18
---
flowchart TD
  XFER["`**Transfer 43 GitHub repos**<br/>7 areas + 36 sidecars to bugyi-life/`"]
  subgraph SURV["Survives (GitHub & sase-bob)"]
    direction TB
    G1["`**Web and Git redirects**<br/>Active while old names stay unused`"]
    G2["`**sase-bob routing & privacy**<br/>Resolves nameWithOwner; stem guardrails`"]
    G1 ~~~ G2
  end
  subgraph BREAK["Breaks in SASE (new project key)"]
    direction TB
    S1["`**Agents sidecar blocked**<br/>14 manifests / 252 hoods (bob-cli-16j)`"]
    S2["`**Artifact links rejected**<br/>1,825 link-events (fleet-4f)`"]
    S3["`**Epic recovery paused**<br/>7 activations, 5 claims (fix exists)`"]
    S4["`**Workspaces & projects: clash**<br/>35 apollo clones (fleet-4j), sase-260.1`"]
    S1 ~~~ S2 ~~~ S3 ~~~ S4
  end
  XFER -->|"same repo IDs"| SURV
  XFER -->|"gh_bugyi-life__area"| BREAK
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class XFER focus
  class G1,G2 outcome
  class S1,S2,S3,S4 risk
  style SURV fill:none,stroke:#2E7D4F
  style BREAK fill:none,stroke:#C0392B
```

_GitHub transfers preserve immutable repository IDs and redirect old URLs, while SASE's
owner-derived project key breaks four independent subsystems across 6 of the 7 area
projects unless repaired first._

Six concrete blockers and traps make a naive immediate migration unsafe:

1. **Agent-page publication stops immediately across 6 of 7 projects (`bob-cli-16j`,
   `sase-26m`):** `read_owner_manifest` (`src/sase/agents_sync/v2_manifest_io.py`)
   raises `AgentsSyncFormatError("owner manifest project identity does not match")`
   whenever a machine's published `manifest.json` records a different `project.key`.
   Direct inspection of the local sidecar clones shows **14 owner manifests covering 252
   hoods** across 3 machines are affected. Worse, `fleet--agents` is **already split
   across two keys**: `apollo` (42 hoods) and `athena` (71 hoods) remain stuck on
   `gh_bbugyi200__tailnet`, while `kellys_mbp` published 4 hoods under
   `gh_bbugyi200__fleet`. Moving `fleet` again before fixing `bob-cli-16j` / `sase-26m`
   would stack a _third_ project key onto the same agents sidecar.
2. **Artifact-link stores lock up across 6 of 7 projects (`fleet-4f`, `bob-cli-16j`):**
   Every durable event under `link-events/v1/<xx>/<sha256>.json` in `plans` and
   `research` sidecars stores `project_key`, and `ArtifactLinkEventStoreAdapter`
   (`src/sase/sdd/_artifact_link_event_store.py`) rejects any event whose `project_key`
   differs from the active project key — causing `assert_healthy()`,
   `sase artifact link add|list`, and `sase doctor -C project.artifact_links_aggregate`
   to fail. Crucially, inspection of `sase-core` (`crates/sase_core/src/artifact_link/events.rs`)
   confirms that `project_key` is **hashed directly into the content-addressed SHA-256
   filename**, and quarantine records (`_artifact_link_event_quarantine.py`) enforce the
   same check. Live counts show **1,825 durable link events** (368 in `plans`, 1,457 in
   `research`) across 6 area projects would immediately fail validation.
3. **Epic recovery pauses on all 7 projects (`bob-cli-17k`):** All 7 area bead stores
   have `recovery/activation.json` bound to `gh_bbugyi200__<area>` (`dev` also carries 3
   claims; `fleet` carries 2 claims). Fortunately, `sase-24x` already shipped
   `sase bead doctor --fix-recovery-identity` (`src/sase/bead/recovery_rekey.py`), which
   safely moves activation and claim records once the old key is disabled.
4. **Orphaned numbered workspaces and disk pressure (`fleet-4j`):** Apollo currently
   sits at **90–91% disk utilization (~19.2–20.2 GiB free)**, straddling SASE's 20 GiB
   clone admission floor (`workspace.repo_clone_min_free_bytes = 21474836480` in
   `crates/sase_core/src/git_object_sharing/admission.rs`). The 7 area projects currently
   hold **35 numbered workspaces** under `~/.local/state/sase/workspaces/bbugyi200/<area>/`
   on apollo alone, plus hidden sidecar clones under `~/.sase/projects/gh_bbugyi200__<area>/repos/`.
   Because `fleet-4j` is open, disabling a project leaves its old workspace registry
   invisible to `sase workspace list -a` and `sase workspace cleanup`, while new
   `gh_bugyi-life__<area>` registrations clone fresh hidden sidecars. Migrating without
   first draining/pruning old workspaces and retiring old hidden clones will stall clones
   across the entire host.
5. **Active concurrency collisions right now (2026-12-29):**
   - `sase-260.1` (_Configured projects that set themselves up on first launch_) has
     landed phases 1–6 and currently has its final phase `sase-260.1.7` (_Add athena's
     projects to chezmoi and update the glossary_) `in_progress`. Under Rule 6 of
     `plan:202612/configured_projects.md`, if chezmoi's `projects:` table is changed to
     `gh:bugyi-life/<area>` while `gh_bbugyi200__<area>` is still registered under name
     `<area>`, every `+<area>` launch immediately fails with `status: conflict`.
   - `fleet-4p` (_Fix fleet-4f!_) is currently `in_progress` planning the artifact-link
     post-rename fix.
   - Active `sase-bob` dispatches persist `Destination.key` (`gh_bbugyi200__<area>`) and
     refuse mid-flight key changes with `destination_changed` (`src/bob_sase/scan.py`),
     so each area must drain active Bob requests before cutover.
6. **"Create all the repos" vs. GitHub Transfer — and the Ghost Sidecar Hazard:**
   The task note says _"you should create all the repos"_. Creating fresh repos under
   `bugyi-life/` and force-pushing would **destroy** GitHub's automatic web/Git
   redirects, lose immutable repo IDs and `fleet`'s GitHub Actions run history, and break
   public links in 6 external repositories plus `sase-bob`'s `nameWithOwner` redirect
   resolution (`src/bob_sase/visibility.py:report_repo`). **GitHub repository transfer**
   (`POST /repos/bbugyi200/{repo}/transfer`) must be used instead. Equally important,
   four public repos (`bbugyi200/bob-cli--{agents,beads,plans,research}`) were
   accidentally recreated on 2026-09-02 months after `bob-cli` moved to `bobs-org/`,
   permanently severing their redirects because an unmigrated checkout still referenced
   the old owner. Every machine's primary checkout, `.git/config`, and
   `.sase/sdd-store.json` (which hardcodes `bbugyi200/<area>--<role>` in all 7 areas)
   must be repointed or retired so SASE can never recreate an old sidecar name.

### 1.3 Additional Findings Missed by Earlier Research

- **`github_orgs` in chezmoi must add `bugyi-life`:** `home/dot_config/sase/sase.yml`
  currently declares `github_orgs: [bbugyi200, sase-org, bobs-org]`. `sase-github`
  reads this list for namespace completions, `sase project suggest` discovery, and PR
  submission preconditions (`sase_github/workspace/{completion,submit}.py`).
- **`bugyi-life` org permission hardening:** GitHub API inspection confirms `bugyi-life`
  currently has `default_repository_permission: "read"` (safe only while `filled_seats`
  is `1`). Hardening it to `"none"` before migrating private health, finance, and
  family repositories eliminates accidental future exposure.
- **`gh` CLI token scopes:** `gh auth status` reports scopes
  `'admin:public_key', 'gist', 'read:org', 'repo'`. GitHub's REST API transfer endpoint
  (`POST /repos/{owner}/{repo}/transfer`) requires `repo` scope plus repository-creation
  rights in the target org (`members_can_create_repositories: true` is confirmed on
  `bugyi-life`), returning `202 Accepted` asynchronously. Still, the first transfer
  should be verified on the `gtd` pilot (and wrapped in an explicit `/sase_gate` batch
  where SASE policy requires approval for remote repo mutations).
- **Local per-machine SQLite/JSON state is historical, not blocking — with one caveat:**
  On apollo, `agent_artifact_index.sqlite` (1,193 rows across area projects + `tailnet`),
  `chats_catalog.sqlite`, `dismissed_agents.json` (973 mentions), `approved_launch.sqlite`,
  and `vcs_macro_mru.json` reference `gh_bbugyi200__*`. Leaving disabled `gh_bbugyi200__*`
  project specs in place preserves local history cleanly (as `tailnet` → `fleet` did),
  while `vcs_macro_mru.json` naturally refreshes on the next `+<area>` launch or
  `sase project set-current`.
- **`job` uses `master`, not `main`:** Unlike the other 6 areas (all `main`),
  `bbugyi200/job` has `default_branch: "master"`. Any migration script must read the
  branch dynamically rather than assuming `main`.
- **What stays unaffected (`sase-bob`):** `bob_sase.private_sources: [body, cash, gtd_daily, job, love]`
  in chezmoi `sase.yml` matches Bob note stems, not GitHub owners — so privacy
  guardrails stay intact throughout the move. Likewise, `sase-bob`'s
  `VisibilityResolver.report_repo` already handles moved research sidecars by querying
  `gh repo view <old-slug> --json visibility,nameWithOwner` when a saved link misses
  local remotes, provided GitHub redirects remain unbroken.
- **Public research back-links (`public_research_links.md`):** Moving
  `bbugyi200/dev--research` affects published links in **6 public repositories**
  (`roost`, `nut`, `dotfiles`/chezmoi, `snipstop`, `bob-cli`, `sase-bob`) plus
  `dev/README.md`, `fleet/README.md`, and `dev/sase/memory/public_research_links.md`.
  GitHub redirects keep all links live immediately, allowing doc updates to land cleanly
  as a post-cutover follow-up wave without blocking the transfer.

---

## 2. Exact Inventory & Live Blast Radius

### 2.1 In-Scope Repositories (7 Area Repos + 36 Active Sidecars = 43 Transfers)

All counts below were measured directly from the GitHub API and apollo's local primary
and hidden sidecar clones on 2026-12-29:

| Area | Visibility | Branch | Machines Registered | Active Sidecars | Apollo Workspaces | Durable Link Events (plans / research) | Agent Manifests (hoods) | Epic Recovery (`activation` / claims) | Operational Extras |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- | --- |
| `gtd` | private | `main` | athena, apollo | 5 | 3 | 0 / 0 (**0**) | 0 manifests (**0**) | `gh_bbugyi200__gtd` / 0 | Ideal pilot |
| `cash` | private | `main` | athena, apollo | 5 | 1 | 0 / 13 (**13**) | apollo (4), athena (2) | `gh_bbugyi200__cash` / 0 | No README |
| `body` | private | `main` | athena, apollo | 5 | 4 | 3 / 23 (**26**) | apollo (3), athena (1) | `gh_bbugyi200__body` / 0 | README still mentions `+tailnet` |
| `love` | private | `main` | athena, apollo | 5 | 5 | 6 / 402 (**408**) | apollo (7), athena (5) | `gh_bbugyi200__love` / 0 | No README |
| `job` | private | `master` | athena, apollo | 5 | 5 | 5 / 532 (**537**) | apollo (47), athena (7) | `gh_bbugyi200__job` / 0 | Links `CV`; 0-byte README |
| `dev` | **public** | `main` | athena, apollo, mac | **6** | 8 | 200 / 311 (**511**) | apollo (23), athena (32), mac (4) | `gh_bbugyi200__dev` / **3** | Public `dev--attachments` + 6 external repos link `dev--research` |
| `fleet` | private | `main` | athena, apollo, mac | 5 | 9 | 154 / 176 (**330**) | apollo `tailnet` (42), athena `tailnet` (71), mac `fleet` (4) | `gh_bbugyi200__fleet` / **2** | 1 Actions workflow; links `nut` & `roost`; `alertctl` shim; `fleet.toml` + 6 systemd `Documentation=` URLs; sidecar descriptions still say `tailnet` |
| **Total** | **1 pub, 6 priv** | — | **16 host registrations** | **36** | **35** | **368 / 1,457 (1,825)** | **14 manifests (252 hoods)** | **7 activations, 5 claims** | **0 webhooks, 0 deploy keys, 0 open PRs/issues** |

Sidecar breakdown: every area has `agents`, `beads`, `plans`, `research`, and
`attachments-private` (35); `dev` also has public `attachments` (+1 = 36).

### 2.2 Explicit Out-of-Scope / Edge-Case Repositories

| Repository(ies) | Current State | Recommended Disposition |
| --- | --- | --- |
| `bugyi-life/life` | Already exists (`PUBLIC`, empty, created 2026-12-29) | Populate with public-safe `README.md` in Stage 0 (Requirement #3); do **not** register as `+life` SASE project yet (see §4). |
| `bbugyi200/dev--agents-prepurge`, `bbugyi200/dev--research-prepurge` | `PRIVATE` pre-purge history backups (2026-12 Spotify purge) | **Keep in `bbugyi200/`** (or archive there). They are not active SASE sidecars; leaving them avoids touching sensitive pre-purge archives unnecessarily. |
| `mind` (Bob top-level area in `life.md`) | Bob area note exists; **no GitHub repo exists** | **Do not create `bugyi-life/mind` in this migration.** Document it in `bugyi-life/life/README.md` as an area without a dedicated SASE project yet. |
| `nut`, `roost`, `snipstop`, `actstat`, `dotfiles`, `yogi-interview`, `CV`, `bugyi-chops` | Standalone software projects / personal tools / CV | **Stay in `bbugyi200/`** (or `sase-org/` separately if ever moved). Linked paths (`nut`, `roost` in `fleet/sase/sase.yml`; `CV` in `job/sase/sase.yml`) keep working untouched. |
| `bbugyi200/bob-cli--{agents,beads,plans,research}` | 4 accidental public orphan sidecars created 2026-09-02 | **Out of scope** for `dev-3w`; file a separate cleanup check after verifying no stale `bbugyi200/bob-cli` checkout exists on any host. |

---

## 3. Architectural Comparison: How to Fix SASE Before Moving

Because every problem stems from SASE coupling durable records to `gh_<owner>__<repo>`,
there are four realistic implementation strategies:

| Option | Core Mechanism | Timeline & Effort | Durability Against Future Moves | Churn / Risk | Verdict |
| --- | --- | --- | --- | --- | --- |
| **1. Move now without SASE fix** | Transfer 43 repos and re-register using `tailnet_to_fleet.md` | ~2–3 days | None | **Unacceptable:** immediately breaks agent publishing (252 hoods) and artifact links (1,825 events) across 6 projects | **Reject** |
| **2. Full opaque stable `project_id` rewrite first** | Replace `gh_<owner>__<repo>` with repo-resident UUID/ID across `sase-core`, `sase`, `sase-github`, `sase-bob`, SQLite stores, and `~/.sase/projects/` | Multi-epic (weeks) | **Best** (future moves become metadata-only) | High cross-cutting refactor risk; misses Bryan's "next week" goal | **Defer** (right long-term vision from `bob-cli-19u`, wrong blocker for `dev-3w`) |
| **3. Targeted SASE rekey + historical key lineage (Recommended)** | (a) Verified `former_project_keys` lineage for immutable `link-events/v1/` (or `fleet-4p`'s chosen fix) + (b) `sase agent sync --rekey-project` for mutable `agents` manifests/hoods + (c) `sase bead doctor --fix-recovery-identity` (exists) + (d) workspace cleanup for disabled keys (`fleet-4j`); then staged transfers + `sase-260.1` `projects:` | **1 focused SASE epic** (builds directly on in-progress `fleet-4p`) + **staged migration epic** | Good (supports chained moves like `tailnet → fleet → bugyi-life/fleet`, compatible with future stable IDs) | **Low:** validated on already-broken `fleet` and zero-risk `gtd` pilot before touching active projects | **Recommend** |
| **4. Dual-write / symlink compatibility shim** | Keep `gh_bbugyi200__<area>` keys on disk while repointing git remotes to `bugyi-life/` | Fast initially | Fragile | **High hidden hazard:** `_project_workspace_ref` (`src/sase/axe/_config_targets.py`) reconstructs `gh:bbugyi200/<area>` from the key, breaking scheduled chops and `sase-260.1` configured matching | **Reject** |

### Why historical key lineage beats rewriting `link-events/v1/`

In `sase-core/crates/sase_core/src/artifact_link/events.rs`, `project_key` is part of the
canonical JSON hashed into each event's filename `link-events/v1/<xx>/<sha256>.json`.
Rewriting all 1,825 events across 6 projects deletes and recreates 1,825 files under new
SHA-256 digests, rewriting immutable audit history and creating merge hazards against any
unflushed outbox.

By contrast, declaring verified `former_project_keys` (e.g., in `sase/sase.yml` or a
validated sidecar lineage file, guarded by the same `_require_retired_key` invariant that
`recovery_rekey.py` already enforces so an enabled unrelated project's events are never
accepted):

- Keeps all 1,825 historical `link-events/v1/` objects **byte-for-byte immutable**
  (directly matching `fleet-4f`'s goal of _"preserving attribution, immutable history and
  unrelated project isolation"_).
- Handles **chained moves** (`gh_bbugyi200__tailnet` → `gh_bbugyi200__fleet` →
  `gh_bugyi-life__fleet`) naturally without repeated 330-file rewrites.
- Writes all new link events under the current `project_key`.

Meanwhile, `agents` sidecar `manifest.json` + `hoods/*/snapshot.json` are already mutable
owner-sharded snapshots (only 14 manifests / 252 hoods across all 7 areas), so a
report-then-apply `sase agent sync --rekey-project <old-key> [--apply]` (covering
multi-key histories like `fleet`, recomputing digests while preserving run content
byte-for-byte, and fixing `sase-26m`'s doctor check) is clean, bounded, and verifiable.
*(Note: coordinate directly with in-progress `fleet-4p` so `dev-3w` adopts whichever
artifact-link design lands there rather than duplicating work.)*

---

## 4. Blueprint for `bugyi-life/life` README (Requirement #3)

`bob-cli-19o` (landed 2026-12-29) established the exact semantics of `life.md`:

- **Untyped, parentless, taskless:** `life.md` is the top-level vault root
  (`vault.root_file: life`) where every note's `parent:` chain terminates. It is **not**
  an area note and holds **no tasks** (`@life` refuses with `root_holds_no_tasks`).
- **One-line summary:** _"Every note's parent chain ends here — life in areas, time in
  periods, kinds in types."_
- **Structure:** Direct children are 7 top-level areas (`body`, `cash`, `dev`, `gtd`,
  `job`, `love`, `mind`), 3 root albums (`podcasts`, `question`, `quotes`), and 3
  structural/time roots (`all_time`, `type`, `legacy_org`), with sub-areas hanging below
  (notably `fleet` under `dev`).

Because **`bugyi-life/life` is PUBLIC** (confirmed on GitHub and by Bryan in
`bob-cli-19x`), its README must translate `life.md`'s **architecture** while enforcing
strict public-privacy hygiene (matching `dev/README.md` and `public_research_links.md`):

1. **Title & opening paragraph:** Mirror `life.md`'s concept — explain that
   `bugyi-life/life` is the conceptual root of the `bugyi-life` GitHub organization,
   paralleling `~/bob/life.md` (the untyped, parentless, taskless vault root where every
   area's `parent:` chain ends). State clearly that work lives in the child area
   repositories, not in `life`.
2. **Architecture diagram:** A clean Mermaid figure showing the 3-layer bridge
   (`~/bob/life.md` → area notes → `+area` SASE projects → `bugyi-life/<area>` repos),
   marking public vs. private repos cleanly.
3. **Area directory table (public-safe descriptions):** List all 7 top-level areas plus
   `fleet` under `dev`:
   - `dev` (`bugyi-life/dev`, **public**) — software projects, tooling, and public
     research (links to `sase-org/sase` and `bobs-org/bob-cli`).
   - `fleet` (`bugyi-life/fleet`, _private_, under `dev`) — machine configuration,
     monitoring, and private operational work.
   - `body`, `cash`, `gtd`, `job`, `love` (`bugyi-life/<area>`, _private_) — generic
     one-line scope descriptions **without** personal family names, salary/medical
     details, or hostnames/IPs.
   - `mind` (_vault area, no dedicated SASE repo yet_) — reading, learning, and ideas.
   - Include a GitHub `[!NOTE]` access callout explaining that private repositories
     return `404` to readers without access (matching `dev/README.md`).
4. **How Bob, SASE, and `bugyi-life` fit together:** Briefly explain the
   "vault holds intent; SASE repos hold the agent record" contract, sidecar convention
   (`<area>--{agents,beads,plans,research,attachments-private}`), and link to
   [sase.sh](https://sase.sh/) and [bobs-org.github.io](https://bobs-org.github.io/).
5. **No `+life` SASE project registration in this task:** Do **not** run `sase init` on
   `bugyi-life/life` during `dev-3w`. Because `bugyi-life/life` is public, default
   `sase init` would create public sidecars; if Bryan later wants `+life` as a catch-all
   project (e.g., for `mind`), it should explicitly configure `visibility: private` on
   all sidecars in its own decision.

---

## 5. Proposed Adjustments to the Requirements

The following adjustments to the requirements in `dev-3b` / `dev-3w` are justified by
the evidence above and should be confirmed before planning begins:

| # | Original Requirement / Note | Proposed Adjustment | Justification |
| --- | --- | --- | --- |
| **A1** | _"you should create all the repos"_ | **Transfer** all 43 existing repositories via `POST /repos/bbugyi200/{repo}/transfer` instead of creating new repos. | Preserves immutable repo IDs, git/Actions history, and GitHub's automatic web/Git redirects (critical for 6 public repos linking `dev--research` and `sase-bob` `nameWithOwner` resolution). |
| **A2** | Req #2: _"every repo and every sidecar repo has been moved over"_ | Scope explicitly to **7 area repos + 36 active sidecars = 43 repos**. Exclude the 2 `*-prepurge` private backup repos, the 4 orphan `bbugyi200/bob-cli--*` repos, non-area software repos (`nut`, `roost`, `snipstop`, `actstat`, `dotfiles`, `yogi-interview`, `CV`), and `mind` (no repo exists). | Prevents accidental migration of sensitive pre-purge archives, standalone tools, or creating an unrequested `mind` repo. |
| **A3** | Implicit immediate execution (_"in the next week"_) | Gate transfers behind **Stage 1 SASE prerequisites** (converging `fleet-4p` / `bob-cli-16j` / `sase-26m` / `fleet-4j`) and **completion of `sase-260.1.7`**. | Moving 7 projects before Stage 1 breaks agent publishing (252 hoods) and artifact links (1,825 events) across 6 projects and risks exhausting apollo's 20 GiB disk margin. |
| **A4** | Req #1: _"all sase repos across my fleet still work (`+<area>` on any machine)"_ | Add `bugyi-life` to `github_orgs` in chezmoi, and use **`sase-260.1`'s `projects:` config** in chezmoi so `kellys_mbp` (currently hosting only `dev` and `fleet`) gains zero-touch first-launch setup for all 5 remaining areas (`body`, `cash`, `gtd`, `job`, `love`). | Directly satisfies _"launch `+<area>` on any of these machines"_ without wasting RAM/disk pre-cloning 5 idle repos onto an 8 GB MacBook. |
| **A5** | Req #3: _`bugyi-life/life` README modeled on `bob-cli-19o`_ | Keep `bugyi-life/life` **public-safe** (strip family names, personal finance/health specifics, and hostnames) and **documentation-only for now** (no `sase init` / `+life` sidecars yet). | `bugyi-life/life` is public and `life.md` is taskless (`root_holds_no_tasks`); public `+life` sidecars would risk leaking private tasks. |
| **A6** | _"minimal human intervention"_ | Batch human-only boundaries into **a small number of structured `/sase_gate` approvals** (org permission hardening, per-wave GitHub transfers, `fleet` `alertctl` `/sase_sudo` URL deploy, and optional Bob vault link edits) rather than aiming for zero gates. | Respects SASE's safety boundaries (no unapproved remote repo mutations, `sudo`, or vault edits) while keeping human effort to a handful of quick approvals. |
| **A7** | Implicit doc & metadata sync | Add explicit **post-cutover hygiene**: update `chezmoi/home/bin/executable_alertctl` + `fleet/fleet.toml` + systemd `Documentation=` URLs, update `dev/README.md` + `public_research_links.md` + 6 public repos' `dev--research` links, and refresh all 36 sidecar descriptions (fixing `fleet--*` still saying `tailnet`). | Keeps `alertctl` working after `fleet` moves, satisfies `public_research_links.md`, and removes stale `tailnet`/`bbugyi200` drift. |

---

## 6. Recommended Solution

Execute the migration as a **staged epic with a strict pilot gate**, draining only **one
project at a time** so the other 6 projects remain fully operational throughout your busy
week.

```mermaid
---
title: "In what order should fixes, repos, and machines roll out?"
accTitle: "Staged rollout plan for migrating area repos to bugyi-life"
accDescr: "Stage 0 hardens bugyi-life, adds github_orgs, and writes life README. Stage 1 lands SASE rekey and lineage fixes and proves them on fleet. Stage 2 pilots gtd with a verification gate. Passing unlocks Stage 3 private areas, then Stage 4 dev and fleet plus Mac catch-up."
config:
  layout: dagre
  flowchart:
    rankSpacing: 18
    nodeSpacing: 18
    wrappingWidth: 250
---
flowchart TD
  S0["`**Stage 0: Zero-risk prep**<br/>Org perms, github_orgs, life README`"]
  S1["`**Stage 1: Fix SASE first**<br/>Agents, links, workspaces; prove on fleet`"]
  S2["`**Stage 2: Pilot gtd**<br/>1 repo + 5 sidecars, 0 manifests/links`"]
  G{{"`**Pilot passes all checks?**`"}}
  FIX["`**Stop and fix playbook**<br/>Leave other 6 areas untouched`"]
  S3["`**Stage 3: Quiet private areas**<br/>cash → body → love → job (24 repos)`"]
  S4["`**Stage 4: Multi-host areas**<br/>dev (public + 6 docs), then fleet`"]
  S5["`**Stage 5: Fleet convergence**<br/>chezmoi projects:, Mac, sidecar cleanups`"]
  S0 --> S1
  S1 --> S2
  S2 --> G
  G -->|"No"| FIX
  FIX -.->|"re-verify"| G
  G ==>|"Yes"| S3
  S3 --> S4
  S4 --> S5
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class S0,S1,S2,S3,S4,S5 focus
  class G decision
  class FIX risk
```

_Prepare `bugyi-life/life` and fix SASE project-key handling on already-affected `fleet`
first, prove the transfer playbook on zero-manifest `gtd`, then migrate the remaining
private areas before high-traffic `dev` and `fleet`._

### Stage 0 — Zero-Risk Prep (Can Start Immediately)

1. **Harden `bugyi-life` org:** Set `default_repository_permission` from `"read"` to
   `"none"` via `gh api -X PATCH orgs/bugyi-life -f default_repository_permission=none`.
2. **Add `bugyi-life` to `github_orgs`** in chezmoi `home/dot_config/sase/sase.yml` and
   apply across `athena`, `apollo`, and `kellys_mbp`.
3. **Author and push `bugyi-life/life/README.md`** on `main` following §4 (delivers
   Requirement #3 immediately).
4. **Let `sase-260.1.7` finish landing** and confirm apollo has comfortable disk headroom
   (target ≥ 25 GiB free, well above the 20 GiB clone floor) before migrating projects.

### Stage 1 — SASE Prerequisite Epic (Unblock Key Changes Once, Prove on `fleet`)

Consolidate `fleet-4p` / `fleet-4f`, `bob-cli-16j`, `sase-26m`, and `fleet-4j` into one
prerequisite deliverable in `sase` / `sase-core` (and reinstall across all 3 machines):

1. **Artifact links (`fleet-4f` / `bob-cli-16j`):** Accept explicitly declared,
   retired-key-verified `former_project_keys` in `_durable_candidates` and quarantine
   loading (or adopt `fleet-4p`'s landed mechanism) so historical `link-events/v1/` stay
   valid and immutable across chained moves.
2. **Agents sidecar (`bob-cli-16j` / `sase-26m`):** Add a report-then-apply
   `sase agent sync --rekey-project <old-key> [--apply]` command that moves owner
   manifests and hood snapshots to the active `V2ProjectIdentity`, recomputes digests,
   preserves run payloads byte-for-byte, and handles multi-key histories. Fix
   `checks_agent_publication_digest.py` to separate skipped projects from errors.
3. **Workspace retirement (`fleet-4j`):** Teach `sase workspace cleanup` (or a dedicated
   reaper flag) to inspect and remove clean stale workspaces belonging to disabled
   projects so old `workspaces/bbugyi200/<area>/` trees do not leak disk forever.
4. **Live proof on `fleet`:** Run the new repairs on `bbugyi200/fleet` right where it
   sits today. Require green `sase doctor -C project.artifact_links_aggregate`,
   `sase doctor -C state.agent_publication_digest`, `sase artifact link list`, and a
   clean `fleet` agent page publication on both `athena` and `apollo` before proceeding.

### Stage 2 — Pilot Migration: `gtd` (1 Area + 5 Sidecars)

Build one idempotent, resumable per-area cutover playbook (adapted from
`plan:202612/tailnet_to_fleet.md`) and run it end-to-end on `gtd` (0 manifests, 0 link
events, private, `athena` + `apollo` only):

1. **Preflight & freeze:** Record immutable GitHub repo IDs, visibility, default branch,
   and branch heads for `<area>` and all sidecars. Drain active agents, monitors, and
   in-flight `sase-bob` dispatches for `<area>` on every host that registers it.
2. **Sync & clean before disable:** Run `sase agent sync -p gh_bbugyi200__<area>` while
   still enabled. Preview and remove clean stale workspaces under
   `workspaces/bbugyi200/<area>/`; dissociate any retained SASE-owned Git alternates.
   Run `sase project disable gh_bbugyi200__<area>` on every host (never `--force`).
3. **Transfer on GitHub (single gated batch per area):** Call
   `POST /repos/bbugyi200/{repo}/transfer` with `{"new_owner": "bugyi-life"}` for the
   primary and all 5 (or 6) sidecars together. Poll `gh repo view bugyi-life/{repo}`
   until every repo matches its recorded immutable ID, visibility, and default-branch
   HEAD. Update each sidecar's description to `for bugyi-life/<area>`.
4. **Move local checkouts & re-register on each host:**
   - Move `~/projects/github/bbugyi200/<area>` → `~/projects/github/bugyi-life/<area>`.
   - Update `origin` (fetch and push URLs, preserving SSH transport) on the primary and
     nested `beads`, `plans`, and `research` sidecar clones.
   - Update `.sase/sdd-store.json` via `read_sdd_store_record` / `write_sdd_store_record`
     so every sidecar `repo` and `remote_url` names `bugyi-life/<area>--<role>`.
   - Release the display name on the disabled record (`gh_bbugyi200__<area>` →
     `<area>-old` via `ensure_project_name_locked`).
   - Register `gh:bugyi-life/<area>` with `sase project add gh:bugyi-life/<area> --check`
     then `--yes` (preserving aliases such as `tailnet` on `fleet`).
   - Verify no stale clone or hidden sidecar clone remains under
     `~/.sase/projects/gh_bbugyi200__<area>/repos/` once clean/pushed, preventing ghost
     sidecar recreation and reclaiming disk space.
5. **Run project-key repairs once per moved project:**
   - `sase bead doctor --fix-recovery-identity` (beads sidecar).
   - Stage 1 artifact-link lineage / rekey (plans + research sidecars).
   - Stage 1 `sase agent sync --rekey-project` (agents sidecar, per publishing host).
6. **Update chezmoi `projects:` entry** for `<area>` to `gh:bugyi-life/<area>` and apply
   across hosts (never before step 4 retires the old key, avoiding `sase-260.1`
   conflicts).
7. **Pilot Gate:** Run a read-only `+<area>` smoke agent on `athena` and `apollo` (and
   verify `+gtd` resolves via configured projects on `kellys_mbp`). Require green
   `sase project show`, `sase repo list --json`, `sase bead doctor`, `sase doctor`,
   agent-page publication, and `sase artifact link list`. If anything fails, halt and
   fix the playbook while the other 6 areas remain untouched.

### Stage 3 — Quiet Private Areas (4 Areas + 20 Sidecars)

Execute the proven Stage 2 playbook **sequentially, one project at a time**, in
increasing blast-radius order:

1. `cash` (5 sidecars, 13 link events, 6 hoods)
2. `body` (5 sidecars, 26 link events, 4 hoods; also fix stale `+tailnet` line in
   `body/README.md`)
3. `love` (5 sidecars, 408 link events, 12 hoods)
4. `job` (5 sidecars, 537 link events, 54 hoods; default branch `master`; verify linked
   `CV` stays intact)

### Stage 4 — High-Traffic & Multi-Host Areas (2 Areas + 11 Sidecars)

1. **`dev` (public, 6 sidecars, 511 link events, 59 hoods, 3 recovery claims, 3 hosts):**
   - Run during a quiet window when no `dev` swarms/epics are active. Handle an offline
     `kellys_mbp` cleanly by pausing Mac-targeted `dev` work until Mac runs the host
     cutover step and `chezmoi update -a --force`.
   - Post-cutover doc sweep (can follow immediately after cutover because GitHub
     redirects bridge the gap): update `dev/README.md`, `dev/sase/memory/public_research_links.md`,
     and `dev--research` links in `roost`, `nut`, `dotfiles`, `snipstop`, `bob-cli`,
     `sase-bob`, and `fleet/README.md`.
2. **`fleet` (private, 5 sidecars, 330 link events, 117 hoods, 2 recovery claims, 3 hosts):**
   - Preserve `--alias tailnet` on registration.
   - Update `chezmoi/home/bin/executable_alertctl` (and `tests/bash/alertctl_shim_test.sh`),
     `fleet/fleet/fleet.toml` (`runbook`), 6 systemd unit `Documentation=` URLs,
     `fleet/tests/{test_render,test_sentinel}.py`, and `fleet/README.md`.
   - Deploy `alertctl` URL updates on `athena` and `apollo` via reviewed
     `alertctl plan` + `/sase_sudo --expect-plan <hash>`, verifying only URL lines
     change.

### Stage 5 — Fleet Convergence & Final Verification

- On `athena`, `apollo`, and `kellys_mbp`, verify:
  - `sase project list --json` shows all migrated projects enabled under
    `gh_bugyi-life__*` (and `sase project list -s not-set-up` on `kellys_mbp` shows the
    5 uncloned areas ready for automatic first-launch setup via `sase-260.1`, or
    smoke-test `+<area>` across machines).
  - `sase doctor` has zero project/key/publication/link/workspace errors.
  - Zero active checkouts or `.sase/sdd-store.json` files reference `bbugyi200/<area>`.
  - `gh repo view bugyi-life/<repo>` succeeds for all 43 transferred repos + `life`, and
    GitHub redirects from `https://github.com/bbugyi200/dev` and `dev--research` resolve
    to `bugyi-life/`.
- Optionally offer one gated update for `Repo:` URLs in the Obsidian area notes
  (`body.md`, `fleet.md`, etc.); redirects keep them functional either way.

### Rollback Boundaries

- **Before new work lands in a transferred project:** disable `gh_bugyi-life__<area>`,
  transfer the 6 (or 7) repos back to `bbugyi200/` by recorded ID, move the checkout
  back, restore `.sase/sdd-store.json` and remotes from backup, and re-enable
  `gh_bbugyi200__<area>`.
- **After new commits/beads/pages land:** never roll back backward across a split
  history — resolve forward on `bugyi-life/`.

---

## 7. Verification Scope & Limits

- **Directly verified on 2026-12-29:** GitHub API metadata for `bbugyi200` (172 repos),
  `bugyi-life` org settings and `bugyi-life/life`, `gh auth status` scopes, all 7 area
  repos' `.sase/sdd-store.json`, default branches, hooks/keys/workflows/PRs, local
  sidecar counts on apollo (manifests, hoods, link events, recovery activations/claims,
  numbered workspaces, SQLite/JSON stores), Bob vault hierarchy via read-only `bob areas list`,
  `bob props show`, and `bob query`, plus source inspection of `sase`, `sase-core`,
  `sase-github`, `sase-bob`, `bob-cli`, `fleet`, `chezmoi`, and `nut`.
- **Diagrams:** Both Mermaid figures were rendered with `@mermaid-js/mermaid-cli@12.0.0`
  under the Highlights PDF config (`fig1`: 660 × 832 px, 98.9% fit; `fig2`: 598 × 892 px,
  100.0% fit) and visually inspected from their PNGs.
- **Not verified directly:** No GitHub transfers or host mutations were executed. `athena`
  and `kellys_mbp` registrations were corroborated from shared `agents` sidecar
  manifests, `chezmoi` host configs, `plan:202612/tailnet_to_fleet.md`, and
  `bob-cli-19s` rather than live SSH queries. `bbugyi200/roost` could not be cloned
  locally because apollo hovered just under SASE's 20 GiB free-space guard, so its
  `dev--research` links were accounted for via `dev/sase/memory/public_research_links.md`
  and `research:202612/public_repositories.md`.

## Sources

- Beads: `dev-3w`, `dev-3b`, `bob-cli-19o`, `bob-cli-19o.1`, `bob-cli-19s`, `bob-cli-19u`,
  `bob-cli-19x`, `bob-cli-15w`, `bob-cli-16j`, `bob-cli-16t`, `bob-cli-17k`, `fleet-4f`,
  `fleet-4j`, `fleet-4p`, `sase-260`, `sase-260.1`, `sase-26m`
- Prior research & plans: `bob-cli` `research:202612/bugyi_life_org_move.md`,
  `research:202612/sase_project_family_tree.md`, `plan:202612/tailnet_to_fleet.md`,
  `plan:202612/vault_root_named_life.md`; `sase` `plan:202612/configured_projects.md`;
  `dev` `research:202612/public_repositories.md`
- Code & config: `sase` (`src/sase/agents_sync/v2_manifest_io.py`,
  `src/sase/sdd/_artifact_link_event_store.py`, `src/sase/bead/recovery_rekey.py`,
  `src/sase/axe/_config_targets.py`, `src/sase/project_onboarding/{configured,setup}.py`),
  `sase-core` (`crates/sase_core/src/artifact_link/events.rs`,
  `crates/sase_core/src/git_object_sharing/admission.rs`), `sase-github`
  (`src/sase_github/workspace/{projects,onboarding,sdd_sidecar,sdd_repo,submit}.py`),
  `sase-bob` (`src/bob_sase/{scan,visibility,linked_reports}.py`), `chezmoi`
  (`home/dot_config/sase/sase*.yml`, `home/bin/executable_alertctl`), `fleet`
  (`fleet/fleet.toml`, `README.md`)
- Decisions: `sase` `decisions:project-labels-never-keys`,
  `decisions:machine-link-writes-off-primary`; `bob-cli`
  `decisions:vault-root-file-is-configured`, `decisions:areas-hang-from-the-vault-root`
- External: [GitHub REST API — Transfer a repository](https://docs.github.com/en/rest/repos/repos#transfer-a-repository)
