# Post-`beads-2` (`dev-2`) Epic Roadmap & Launch Readiness Audit

> **Scope:** Guidance for Bryan and future planning agents on the four epics planned
> after `beads-2` (soon to be renamed `dev-2`: *Bob → SASE agent loop, epic 1: named
> agents on Bob tasks*), plus a code-verified gap and readiness audit to ensure Epic 2
> can launch cleanly with no surprises.

*Independent research report (`__gem`), 2026-12-15. Verified against live beads
(`beads-1`, `beads-2`, `beads-2.1`–`2.10`), `plan:202612/bob_sase_agent_identity.md`,
`research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md`, and live checkouts
of `sase`, `sase-core`, `bob-cli`, `bob-plugins`, `bob-sase`, `sase-github`, `chezmoi`,
and the personal-area repos. Everything marked **proposed** does not exist yet.*

## Executive summary

`beads-2` (**Epic 1**) closes the manual visibility gap: you add `#bob(<note>:<block-id>)`
to a launch prompt, `bob-cli` links a Bob-owned agent note on the task line, and
Obsidian renders a live state chip. Four follow-up epics build the rest of the loop:

- **Epic 2 (next) — The dispatch loop:** Tagging a task `#agent` triggers a 60-second
  routine on `athena` (`bob-sase`) that creates a `task(bob)` bead, claims the task in
  one guarded write, submits the launch behind bridge-side caps, and harvests the result
  back into the agent note.
- **Epic 3 — Enforcement & Agent Card:** Moves auto-launch policy into SASE core
  (`launch: auto` + triage-tick admission), enforces a typed `return` + evidence
  contract at close gated on host completion, and ships the Obsidian **Agent Card** for
  one-key accept/redo review.
- **Epic 4 — Bryan's real mix:** Adds `#agent_plan` (plan → epic), `#agent_research`
  (swarm → `#ref`), the Task Card **Delegate** action, the **Agents** dash section, and
  opt-in for private personal areas (`body`, `cash`, `job`, `love`).
- **Epic 5 (optional) — Delight:** Answers gates from the Agent Card via SASE's mobile
  gateway, adds a status-bar counter, and binds SASE goals once spawn-time binding
  exists.

**Readiness verdict: do not launch Epic 2 planning immediately when `beads-2` closes.**
Our audit uncovered **4 operational gates** (including a direct collision with `beads-1`
making `dev--beads` public, and why the `beads-` → `dev-` prefix rename must run *before*
Epic 2) and **7 concrete technical gaps** in the Epic 1 → Epic 2 handoff — plus a
verified `sase-core` gap that would leave `#agent_plan` parent beads open in Epic 4.
Every gap has a clear fix documented below.

---

## 1. The five-epic roadmap

```mermaid
---
title: "How do Epics 1 to 5 build the Bob-SASE loop?"
accTitle: "Five-epic progression for the Bob to SASE agent loop"
accDescr: "Epic 1 delivers manual bind, agent notes, and chips. Epic 2 adds autonomous dispatch on athena. Epic 3 moves launch policy and return enforcement into SASE core and adds the Agent Card. Epic 4 adds plan and research modes plus private personal areas. Epic 5 adds gateway gate replies, status bar counts, and goal binding."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 16
    wrappingWidth: 280
---
flowchart TD
  E1["`**Epic 1 (beads-2 / dev-2)**<br/>Manual #bob bind, agent notes, chip`"]
  E2["`**Epic 2: Dispatch loop (next)**<br/>#agent routine, task(bob), bridge caps`"]
  E3["`**Epic 3: Core enforcement & Agent Card**<br/>launch: auto, return contract, review UI`"]
  E4["`**Epic 4: Bryan's real mix**<br/>#agent_plan, #agent_research, private areas`"]
  E5["`**Epic 5: Delight (optional)**<br/>Gateway replies, status bar, goal binding`"]

  E1 ==>|"proves link, note, dry-run"| E2
  E2 -.->|"moves authority into core"| E3
  E3 -.->|"adds return enforcement"| E4
  E4 -.->|"covers full daily mix"| E5

  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3

  class E1 outcome
  class E2 focus
  class E3,E4,E5 muted
  class E3 proposed
  class E4 proposed
  class E5 proposed
```

*Figure 1. Epic 1 (`beads-2`/`dev-2`) establishes identity and rendering, Epic 2 wires
autonomous `#agent` dispatch on athena, Epic 3 moves launch authority and return
enforcement into SASE core alongside the Agent Card, Epic 4 adds plan/research modes and
personal areas, and Epic 5 adds gateway and goal polish. (Mermaid CLI 12.0.0,
PDF-mirroring config; 427.2 × 1038 px, fit 86.0%.)*

| Epic | Core capability | What changes for Bryan | Repos touched | Exit criterion |
| --- | --- | --- | --- | --- |
| **Epic 1** (`beads-2` / `dev-2`, *in progress*) | Manual identity & rendering | `#bob(...)` binds any launch; task line gets `[[agents/2026/<name>\|🤖 <name>]]`, Work Log pickup line, and live chip; `%a` writes `#agent`; `sase bob scan --dry-run` classifies requests | `sase`, `bob-cli`, `bob-sase`, `bob-plugins`, `chezmoi`, `dev` | Live TUI launch & research swarm show named chips; 5-task dry run classifies cleanly |
| **Epic 2** (*next — proposed*) | Autonomous `#agent` dispatch on `athena` | Tagging an open coding task `#agent` (or capturing with `%a`) auto-creates a `task(bob)` bead, swaps the tag for the agent link, launches the worker, and renders results into the agent note; refusals show inline as `⚠️ AGENT:` | `bob-cli`, `bob-sase`, `chezmoi` | Tag-to-link-to-review works end to end from Obsidian; crash after draft converges to one bead, one worker |
| **Epic 3** (*proposed*) | Core `launch: auto`, enforced returns, Agent Card | Launch authority moves from bridge into SASE core (`--launch auto` works generically from CLI/Telegram too); agents cannot close `done` without return + evidence; hover/`⌘↵` **Agent Card** enables accept (`[x]`) and redo (`r`) | `sase-core`, `sase`, `bob-sase`, `bob-plugins`, `bob-cli` | Close without return is refused; finalizer failure never publishes `review`; review runs from Agent Card |
| **Epic 4** (*proposed*) | Plan/research modes, Delegate UX, personal areas | `#agent_plan` tracks plan approval → epic land; `#agent_research` links research reports into `#ref`; Task Card **Delegate** previews route & privacy (🔒/🌐); **Agents** dash; private personal areas opt in | `sase-core`, `sase`, `bob-sase`, `bob-plugins`, `bob-cli`, `chezmoi` | Majority delegation mix (plans + research) and opted-in private areas work without leaking to public stores |
| **Epic 5** (*optional — proposed*) | Gateway & polish | Answer SASE question/plan gates right from the Agent Card; Obsidian status bar shows `🤖 2 · ? 1 · ✓ 3`; optional goal binding | `sase`, `bob-plugins`, `bob-sase` | Gate answers round-trip from Obsidian; status bar reflects agent-note states |

### What each follow-up epic delivers

- **Epic 2 — The dispatch loop (next):** Bridges `#agent` to running workers without
  modifying `sase-core` or `sase`. A 60-second `axe` routine on `athena` (pinned via
  `agents.writer`) reads settled `#agent` tasks, writes managed `⚠️ AGENT:` refusal rows
  for unroutable/unallowed/unsupported tasks, drafts a `task(bob)` bead keyed by
  `external_ref = bob:req:<digest12>`, executes a single guarded vault claim, submits
  the launch via `submit_task_launch_for_project` behind bridge-side caps (12/day,
  burst breaker 5/tick, review backpressure 8), and runs periodic `refresh` + harvest
  (including withdraw / settle-first handling and claimed-digest dedupe). Return format
  is prompt-guided via `task(bob)`'s `body_template`, not yet hard-enforced by core.
- **Epic 3 — Enforcement & generic launch:** Makes auto-launch and evidence enforcement
  first-class SASE primitives rather than bridge-private heuristics. Adds human-only
  `launch: auto` with `launch_approval` provenance to `sase-core`, wires admission into
  `bead_task_triage` (kill switch `bead.auto_launch.enabled`, **all dependencies closed**
  — currently missing across all launch surfaces — and daily per-project cap, degrading
  to a `TaskTriage` gate after 2 failed launches or a 24 h hold), adds the `return`
  field role plus `close.require_evidence` gated on host completion, adds `derives-from`
  redo generations, and builds the **Agent Card** in `bob-plugins`.
- **Epic 4 — Bryan's real mix:** Unlocks the two modes that actually dominate Bryan's
  `[/]` queue (`#agent_plan` via `xlarge`/`#plan` and `#agent_research` flowing into
  `research-highlights` / `#ref`), adds the **Delegate** Task Card action and **Agents**
  Dataview dash section, and opens private personal areas one at a time.
- **Epic 5 — Delight (optional):** Wires Agent Card gate replies through SASE's mobile
  gateway (`mobile_gateway.py`), adds the Obsidian status-bar summary, and adds goal
  binding once `sase` supports binding goals at agent spawn.

---

## 2. How Epic 2 works — and where the seams are

Epic 2 deliberately ships autonomous dispatch **before** `launch: auto` exists in
`sase-core` (Epic 3). Figure 2 shows the exact five-step runtime loop on `athena` and
flags the three seams where Epic 1's contracts must be extended or guarded.

```mermaid
---
title: "How does Epic 2 dispatch #agent without launch: auto?"
accTitle: "Epic 2 autonomous dispatch flow and Epic 1 to 2 gap seams"
accDescr: "The 60-second athena routine reads Bob requests, checks routing, privacy, and settle, writes managed refusals or drafts a task(bob) bead via Python API, claims the task in one guarded write with state claimed, holds over-cap beads open to avoid TaskTriage races, submits launch, and harvests results back into the agent note."
config:
  layout: dagre
  flowchart:
    rankSpacing: 16
    nodeSpacing: 20
    wrappingWidth: 240
---
flowchart TD
  REQ["`**1. Read #agent requests**<br/>bob agents requests (athena, 60 s)`"]
  Q1{{"`**Routed, allowed, settled?**`"}}
  REF["`**Write refusal row (gap)**<br/>New bob agents refuse verb`"]
  DRAFT["`**2. Draft task(bob) bead**<br/>Python API, bob:req:digest12`"]
  CLAIM["`**3. Guarded claim (gap)**<br/>Extend bind: claimed + dispatch`"]
  Q2{{"`**Under caps & backpressure?**`"}}
  HOLD["`**Hold bead open (gap)**<br/>Avoids TaskTriage race; 24h → ready`"]
  RUN["`**4. Submit task launch**<br/>sase bead work, worker = bead ID`"]
  HARV["`**5. Refresh & harvest**<br/>Update agent note; check task closed`"]

  REQ --> Q1
  Q1 -->|No| REF
  Q1 -->|Yes| DRAFT
  DRAFT -->|"unique external_ref"| CLAIM
  CLAIM --> Q2
  Q2 -->|No| HOLD
  Q2 ==>|Yes| RUN
  RUN -->|"procs + live agents"| HARV

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3

  class REQ,DRAFT,RUN,HARV focus
  class Q1,Q2 decision
  class REF,CLAIM,HOLD risk
  class REF proposed
  class CLAIM proposed
  class HOLD proposed
```

*Figure 2. Epic 2's 60-second `athena` routine follows `draft → claim → submit → harvest`
so a crash never leaves an untracked worker; the three dashed red boxes mark seams where
Epic 1 contracts must be extended (`bob agents refuse`, dispatch-mode claim flags, and
keeping held beads `open` to prevent a `TaskTriage` gate race). (Mermaid CLI 12.0.0,
PDF-mirroring config; 708.3 × 926 px, fit 92.2%.)*

### Epic 2 work breakdown by repo (planner blueprint)

| Repo | New work required in Epic 2 | Precedent / verified target |
| --- | --- | --- |
| **`bob-cli`** | 1. Add `agents.writer` host pin (enforced **only** on automated dispatch/refuse/routine writes, never on manual `#bob` binds).<br>2. Extend `bob agents bind` (or add `claim` alias) with `--state claimed`, `--origin dispatch`, `--bead-url`, `--store <public\|private>`.<br>3. Add `bob agents refuse` to write/update/clear managed `⚠️ **AGENT:**` child bullets.<br>4. Add closed-task / link-presence read support (`requests --task --include-closed` or fields on `agents list`) for withdraw & settle-first. | `check_writer` in `src/native/gmail/unarchive.rs:870`; `ROUTE_WARNING_MARKER` in `src/native/gmail/sync/health.rs:45` |
| **`bob-sase`** | 1. Register `sase_task_types: bob` (`agent_creatable: false`, `triage.min_plus_ones: 0`, `fields` + `body_template` carrying snapshot & return-block instructions).<br>2. Register `sase_job_bob_bridge` console script (`[project.scripts]`) and default routine config (`enabled: false` in `default_config.yml`).<br>3. Implement settle tracker (2 ticks ≥60 s), burst breaker (5/tick → one SASE gate), daily cap (12/day), review backpressure (8), `external_mirror` kit reuse (`state.py`, `report.py`, `budget.py`), draft creation via SASE Python API + private screenshot attach, `submit_task_launch_for_project`, `refresh` + harvest + withdraw/settle-first, and `sase bob sync` / `show` / `doctor --repair`. | `sase-github/src/sase_github/task_types.py`; `sase/src/sase/external_mirror/_issue_apply.py`; `sase/src/sase/bead/task_launch.py` |
| **`chezmoi`** | 1. Set `agents.writer = "athena"` in Bob config.<br>2. Enable the `bob_bridge` routine under `axe.routines` in `home/dot_config/sase/sase_athena.yml` (keeping apollo/Mac quiet).<br>3. Configure personal `bob_sase` cap/cutover knobs (`enabled_since`, `public_ok` after `beads-1`). | `home/dot_config/sase/sase_athena.yml` (`run_every`, `refresh_docs`, `ci_watch`) |

---

## 3. Gap audit: 7 code-verified technical seams for Epic 2

Auditing `plan:202612/bob_sase_agent_identity.md` against the live codebases surfaced
seven gaps that the Epic 2 planner must explicitly design around:

| # | Gap / seam | Code reality (verified) | Required fix in Epic 2 |
| --- | --- | --- | --- |
| **G1** | **`bob agents bind` cannot serve Epic 2 dispatch as-is, and a blanket `agents.writer` pin would break Epic 1** | Epic 1's `bob agents bind` hardcodes `state: running`, `origin: bind`, and lacks `--bead-url` and `--store`. Meanwhile manual `#bob(...)` runs on *whichever host launches the agent* (athena, apollo, Mac), whereas automated dispatch runs only on `athena`. | Extend `bind` (or add `claim`) with `--origin dispatch --state claimed --bead-url --store`. Gate `check_writer` (`agents.writer`) **only** on `--origin dispatch`, `refuse`, and routine `--writer-only` updates — never on manual `origin: bind`. |
| **G2** | **Flipping a `task(bob)` bead to `ready` before/instead of launching races with `TaskTriage`** | `sase/src/sase/bead/cli_work_task.py:121` accepts `Status.OPEN`, `Status.READY`, and `Status.IN_PROGRESS`. Meanwhile `_bead_task_triage_tick.py` raises a `TaskTriage` gate on any `ready` bead with `min_plus_ones: 0` unless `work.is_launching(id)` or `work.is_worked(project, id)` is already true. | In Epic 2 (before Epic 3's `launch: auto`), keep cap-held and pre-launch `task(bob)` beads in `Status.OPEN` and call `submit_task_launch_for_project` directly (which checkpoints to `in_progress`). Flip a bead to `Status.READY` **only** when degrading to a `TaskTriage` gate (24 h hold or 2 failed launches). |
| **G3** | **`agent_creatable: false` blocks `sase bead create` for *all* CLI callers, and `body_template` is display-only** | `sase/src/sase/task_types/fields.py:64` rejects `!record.agent_creatable` unconditionally on `sase bead create` (even outside agent runs). And `sase/src/sase/task_types/body.py:17` renders `body_template` at read/display time (`sase bead read`, TUI, bead pages) from `role: [template]` fields — never mutating `issue.description`. | Create `task(bob)` beads through SASE's Python API (`open_bead_project_for_beads_dir` + `bead_store_write_lock`, matching `external_mirror/_issue_apply.py`) — never by shelling out to `sase bead create`. Populate `task_type_fields` (or `description`) so the worker's `sase bead read` displays the snapshot and `bob-return` instructions. |
| **G4** | **No signal exists to skip the 60 s settle window for `%a` captures** | `bob_sase_agent_loop__final.md` (§1, Q9) calls for skipping settle on `%a` and Delegate. Yet Epic 1's `%a` writes a plain `#agent` tag on the task line, and `bob agents requests` JSON has no capture-origin flag. | **Simplest fix:** Let `%a` share the standard 2-tick (≥60 s) settle window in Epic 2 (negligible latency vs vault sync + agent runtime, zero extra syntax). Revisit skip-settle only if Delegate (Epic 4) needs instant pickup. |
| **G5** | **Withdraw / settle-first has no read path for closed tasks or removed links** | `bob agents requests` explicitly excludes closed lanes (`[x]`/`[-]`), and `bob agents list` returns only agent-note frontmatter (`stem, state, state_since, task, project, run`). `--task` behavior on closed tasks is unspecified in Epic 1. | Extend `bob-cli` in Epic 2 so `bob agents list -f json` (or `requests --task --include-closed`) reports the owning task's current `lane` and `link_present: bool`. That drives both "task closed before/during run" and "link deleted by hand → stop projecting." |
| **G6** | **`bob:req:<digest12>` collision edge case & `task_launch` correlation split** | Verified in `sase-core/crates/sase_core/src/bead/mutation/create.rs:179` & `view.rs:979`: `external_ref_owner` queries `SELECT row FROM issues WHERE external_ref = ?1` across **all statuses (including `closed`)**, so `sase-core` already gives permanent per-project claimed-digest dedupe! However, Epic 1's `digest` hashes only the task line + subtree, so two identical short tasks in one project could collide. Also, `task_launch.py` `_active_task_launch` only matches *active* `sase bead work` launcher `Proc`s (`ACTIVE_PROC_STATUSES`); once the launcher exits and spawns the worker, correlation moves to `beads_with_live_agents()` (agent name == `bead_id`). | Seed `bob:req:<digest12>` with `(locator_or_note_path, block_digest)` (confirming whether `beads-2.3` already includes path) and keep a bridge-local claimed-digest set for cross-project moves. For harvest/reconciliation (answering research Q15's `task_launch` spike), inspect all three signals: `active_task_launch_bead_ids()`, `beads_with_live_agents()`, and bead status/notes (`read_procs` history for pre-checkpoint launch crashes). |
| **G7** | **Plugin config schema (`additionalProperties: false`) & multi-host `axe.routines` noise** | `sase/src/sase/config/loading.py:111` (`_deep_merge`) merges nested dicts recursively, so plugin `default_config.yml` can declare a new key under `axe.routines`. However, enabling it globally in `bob-sase/default_config.yml` would run a 60 s job on `apollo` and Mac too. Additionally, `sase/src/sase/config/sase.schema.json:6` sets root `"additionalProperties": false` — confirm during `beads-2.10` that user-level `bob_sase:` in `sase.yml` does not trigger `sase doctor` or `sase validate` warnings. | Ship the routine definition in `bob-sase/default_config.yml` with `enabled: false` (or declare it solely in `chezmoi/home/dot_config/sase/sase_athena.yml`, matching `run_every`, `refresh_docs`, and `ci_watch`). Verify `sase doctor` clean with `bob_sase:` in `sase.yml`. |

---

## 4. Pre-verified findings for Epics 3, 4, and 5

Future planners for Epics 3–5 can treat these code-verified facts as baseline without
re-auditing:

- **Epic 3 (`sase-core` + `sase` + `bob-plugins`):**
  - `sase-core` (`crates/sase_core/src/bead/mutation/close_remove.rs:164`) currently has
    no `launch` field, no `return` field role, and no `close.require_evidence` check.
  - **Host-completion spike (research Q15):** SASE agents normally close their assigned
    bead via `/sase_final` (`bead_action: "close"`), executed by the host finalizer
    *after* the provider turn ends. Epic 3's required-return validation therefore cannot
    rely on interactive CLI retries during host finalization — agents must record return
    fields either **before** `/sase_final` (e.g., `sase bead return <id> ...`) or inside
    the `/sase_final` manifest payload so `sase final submit` validates them while the
    agent can still fix missing evidence.
  - The **Agent Card** is net-new UI in `bob-plugins` (not `MailCloseCardModal`), and
    its actions (`accept`, `redo`) must use `bob-command-mode`'s `bob`-only chip rules.
- **Epic 4 (`#agent_plan` + personal areas — two major verifications):**
  - **`#agent_plan` parent-close gap confirmed!** The Epic 1 plan explicitly told Epic 4
    to *"first verify that the epic's land closes the parent bead."* We verified
    `sase-core/crates/sase_core/src/bead/mutation/close_remove.rs:611-625`
    (`close_one_and_delegated_parent`): it **only** auto-closes a parent whose
    `issue_type == IssueTypeWire::Phase` (nested plans under a phase). It **does not**
    close a parent `IssueTypeWire::Task` bead when a child epic closes. Epic 4 must
    extend `close_one_and_delegated_parent` for `Task` parents (or handle child-epic
    closure in land + harvest).
  - **Personal-area private stores already exist!** Auditing every enabled project's
    `sase/sase.yml` shows `body`, `cash`, `job`, `love` (plus `tailnet` and
    `yogi-interview`) **already** declare `visibility: private` on their `beads`
    sidecars. Only `nut` lacks a `sase/sase.yml` (it is linked under `tailnet` as a
    Rust CLI repo), so it will fail closed as unknown/public until configured.
- **Epic 5 (Delight):**
  - `sase/src/sase/integrations/mobile_gateway.py` already provides gateway lifecycle
    infrastructure for answering gates; `bob-plugins` already uses `addStatusBarItem()`
    (`bob-articles`, `bob-navigation`); `sase/src/sase/goals/` still lacks
    bind-at-spawn.

---

## 5. Post-`beads-2` launch readiness checklist

Before starting the Epic 2 planning agent, **all four** operational tracks below should
be green.

```mermaid
---
title: "What must finish before planning Epic 2?"
accTitle: "Post-beads-2 readiness gates before launching Epic 2"
accDescr: "Four parallel tracks must all pass before Epic 2 launches: Epic 1 shipping and live pilot, beads-1 public flip and dev public_ok decision, renaming the beads prefix to dev, and reconciling bob-sase fixtures plus sase check harness issues."
config:
  layout: dagre
  flowchart:
    rankSpacing: 22
    nodeSpacing: 14
    wrappingWidth: 230
---
flowchart LR
  T1["`**1. Epic 1 ship & pilot**<br/>bob-cli train, plugins sync, #bob test`"]
  T2["`**2. beads-1 & public_ok**<br/>Decide dev policy after public flip`"]
  T3["`**3. Rename beads → dev**<br/>Migrate prefix before new task beads`"]
  T4["`**4. Harness & fixtures**<br/>Re-record bob-sase JSON, fix sase venv`"]

  GATE{{"`**All four gates green?**`"}}
  GO["`**Launch Epic 2**<br/>Clean contracts & IDs`"]
  HOLD["`**Hold Epic 2**<br/>Resolve blockers first`"]

  T1 --> GATE
  T2 --> GATE
  T3 --> GATE
  T4 --> GATE
  GATE ==>|Yes| GO
  GATE -.->|No| HOLD

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3

  class T1,T2,T3,T4 focus
  class GATE decision
  class GO outcome
  class HOLD focus
  class HOLD proposed
```

*Figure 3. Four independent tracks — Epic 1 rollout and live pilot, `beads-1` public-store
policy, the `beads-` → `dev-` prefix rename, and resolving `bob-sase`/`sase` harness
follow-ups — must all settle before launching Epic 2. (Mermaid CLI 12.0.0,
PDF-mirroring config; 828.2 × 492 px, fit 78.8%.)*

### Track 1 — Finish Epic 1 rollout & run the live pilot (Bryan)
- [ ] All 10 phases of `beads-2` (`2.1`–`2.10`) land cleanly (`beads-2.1` is already
  closed; `2.2`–`2.10` are currently in progress).
- [ ] Wait for `bob-cli`'s daily release train to ship `beads-2.2`–`2.5`, then upgrade
  `bob` on `athena`, `apollo`, and the Mac (`decisions:bob-cli-releases-ride-a-daily-train`).
- [ ] Run `bob plugins sync` on the live vault to deploy the `beads-2.9` chip & glyph.
- [ ] Install `bob-sase` on all three hosts via `chezmoi` / `acei` (`install-dev`), and
  register `bobs-org/bob-sase` as a SASE project (`sase project add`) so Epic 2 can
  dispatch `+bob-sase` agents cleanly.
- [ ] Complete the **Phase 0 + 1 live pilot** on the real vault (Epic 1's `beads-2.10`
  touches fixture vaults only):
  1. Tag 5 real tasks with `#agent` (covering routed, unrouted, Gmail, Blocked, and
     `#agent_plan`) and confirm `sase bob scan --dry-run` classifies all 5 accurately.
  2. Bind one manual TUI `work` launch and one research swarm via `#bob(...)`; confirm
     each produces **one** named link + chip after one vault sync and clean plugins-off
     Markdown.

### Track 2 — Reconcile `beads-1` (public `dev` repos) with `bob_sase.public_ok`
- [ ] **Watch this collision:** `beads-1` (`plan:202612/make_dev_repos_public.md`) is
  flipping `bbugyi200/dev` and `dev--beads` from **private → public**. Meanwhile,
  Epic 1 seeds `bob_sase.public_ok` with `[bob-cli, bob-plugins, sase, sase-spotify, tailnet]`
  — **omitting `dev`** (because the research report left `dev` to follow its store's
  visibility).
- [ ] **Consequence:** As soon as `beads-1` completes, `dev--beads` is public, so
  `sase bob scan` and Epic 2 dispatch will **refuse all `~/bob/dev.md` tasks** unless
  Bryan either (a) explicitly adds `dev` to `bob_sase.public_ok` (accepting that
  `#agent` tasks in `dev.md` become public on GitHub) or (b) keeps `dev` refused and
  routes private dev tasks to `tailnet` (note: `tailnet`'s bead store is actually
  `visibility: private`, so listing `tailnet` in `public_ok` is harmlessly redundant).
- [ ] Resolve `dev--attachments` (`beads-1.3` decision: either run interactive
  `sase repo init` in `dev` to create public `dev--attachments`, or commit
  `attachments.disabled: true` in `dev/sase/sase.yml`) — this directly clears `beads-2.1`
  PROPOSED FOLLOW-UP #2, where `sase validate` fails on host state.

### Track 3 — Rename `beads-` prefix to `dev-` *before* Epic 2 mints task beads
- [ ] Do the `beads-2` → `dev-2` store prefix rename **before** Epic 2 begins minting
  `task(bob)` beads in `dev`. Because Epic 2 names agent notes `agents/<YYYY>/<bead-id>.md`
  and writes `[[agents/2026/<bead-id>|🤖 <bead-id>]]` directly onto Bob task lines,
  renaming prefixes *after* Epic 2 starts would orphan existing Bob links and agent-note
  filenames.
- [ ] **Code caveat verified (`sase/src/sase/bead/prefix_policy.py:67-86`):**
  `stale_key_prefix_report` (backing `sase bead doctor --fix-issue-prefix`) **only**
  repairs key-leaked prefixes (`stored == "gh_bbugyi200__dev"`). It explicitly returns
  `None` for `stored == "beads"` ("cannot be distinguished from an intentional choice").
  Migrating `beads-1`/`beads-2` → `dev-1`/`dev-2` therefore requires a deliberate
  prefix migration (config + existing event/bead IDs + plan links), not just running
  `--fix-issue-prefix`.

### Track 4 — Clear Epic 1 carry-over follow-ups & deferred memory records
- [ ] **Reconcile `bob-sase` fake-bob fixtures (`beads-2.6` PROPOSED FOLLOW-UP):**
  `beads-2.6` authored `tests/fixtures/bob/*.json`, `models.py`, and
  `BOB_AGENTS_RELEASE = "0.10.0"` before `bob-cli` phases `2.3`–`2.5` landed. Confirm
  `beads-2.7`/`2.10` re-recorded fixtures against the real `bob` binary and reconciled
  every JSON field name and release floor before Epic 2 builds on `BobClient`.
- [ ] **Fix stale `sase_core_rs` in agent-opened `sase` checkouts (`beads-2.1` PROPOSED
  FOLLOW-UP #1):** `just install-venv` in external `sase` checkouts left `sase_core_rs`
  at `0.44.2`, failing 13 scoped tests on a clean base. Epic 2's integration tests and
  Epic 3's `sase` changes will hit this immediately if unfixed.
- [ ] **Review Epic 1's deferred memory decision records:** Epic 1's memory carve-out
  skipped the four `bob-cli` decision records (`line-borne agent link + agent_run
  species`, `#agent reservation + agent-signature refusal`, `pickup raises lane`,
  `agent note is sole post-bind write target`). Confirm `beads-2.land` files `memory`
  task beads for them so Epic 2 `bob-cli` workers have authoritative decision citations
  (and file the `launch: auto` SASE decision record ahead of Epic 3).

---

## 6. Decisions to confirm when planning Epic 2

Five compact calls for Bryan (suitable as reviewer decisions in the Epic 2 plan):

| # | Decision | Recommended default | Why |
| --- | --- | --- | --- |
| 1 | Add `dev` to `bob_sase.public_ok` after `beads-1` makes `dev--beads` public? | **No (keep `dev` refused by default)** unless `dev.md` is guaranteed public-safe | Protects personal/mixed tasks in `dev.md` from leaking to public `dev--beads`; private dev tasks can route to `tailnet` (private store). |
| 2 | Should `%a` skip the 60 s settle window in Epic 2? | **No — use the uniform 2-tick (≥60 s) settle rule** | `%a` emits plain `#agent` with no side-channel in Epic 1; uniform settle avoids vault-format clutter for ~60 s difference. |
| 3 | Where should the `bob_bridge` 60 s routine be enabled? | **Declared disabled in `bob-sase/default_config.yml`; enabled only in `sase_athena.yml`** | Matches `run_every`/`refresh_docs`/`ci_watch` and avoids noisy 60 s dry-run ticks on `apollo` and Mac. |
| 4 | Extend `bob agents bind` with dispatch flags vs add a `bob agents claim` alias? | **Extend `bob agents bind` (`--origin`, `--state`, `--bead-url`, `--store`)** | Keeps one guarded transaction implementation; `agents.writer` pin activates only when `--origin dispatch` is passed. |
| 5 | Keep bridge-side cap defaults from the research report? | **Yes: 12 launches/day, burst breaker 5/tick, backpressure 8 awaiting review** | Protects review capacity (the binding constraint) before Epic 3 moves caps into SASE core. |

---

## Provenance

- **Primary artifacts read via `sase artifact read`:**
  - `plan:202612/bob_sase_agent_identity.md` (Epic 1 specification, code-vs-report
    corrections, follow-up epics list)
  - `research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md` (lead design,
    requirements R1–R9, open questions 1–15, phasing and reliability contract)
  - `plan:202612/make_dev_repos_public.md` (`beads-1` public visibility plan)
- **Beads audited via `sase bead read`:** `beads-2`, `beads-2.1` through `beads-2.10`
  (including `PROPOSED FOLLOW-UP` notes on `beads-2.1` and `beads-2.6`).
- **Repositories opened via `sase repo open` and inspected:**
  - `sase`: `src/sase/bead/task_launch.py`, `src/sase/bead/cli_work_task.py`,
    `src/sase/bead/prefix_policy.py`, `src/sase/scripts/_bead_task_triage_tick.py`,
    `src/sase/task_types/fields.py`, `src/sase/task_types/body.py`,
    `src/sase/external_mirror/_issue_apply.py`, `src/sase/config/loading.py`,
    `src/sase/config/sase.schema.json`, `src/sase/integrations/mobile_gateway.py`,
    `src/sase/goals/cli.py`.
  - `sase-core`: `crates/sase_core/src/bead/mutation/create.rs`,
    `crates/sase_core/src/bead/mutation/view.rs`,
    `crates/sase_core/src/bead/mutation/close_remove.rs`.
  - `bob-cli`: `src/native/gmail/unarchive.rs`, `src/native/gmail/sync/health.rs`,
    `src/native/clock_tags.rs`.
  - `bob-sase` (`a476533`): `pyproject.toml`, `src/bob_sase/default_config.yml`,
    `src/bob_sase/models.py`, `docs/bob-contracts.md`.
  - `bob-plugins` (`35af5858`), `sase-github` (`cad13bc`), `chezmoi`
    (`home/dot_config/sase/sase.yml`, `sase_athena.yml`, `aliases.sh`), and local
    `sase/sase.yml` files for `body`, `cash`, `job`, `love`, `nut`, `tailnet`, and
    `yogi-interview`.
- **Figures:** Three Mermaid flowcharts rendered and visually inspected with Mermaid CLI
  12.0.0 under the PDF-mirroring config (all passing the ≥75% fit floor: 86.0%, 92.2%,
  78.8%).
