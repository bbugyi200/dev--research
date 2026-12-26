# Designing Relation-Triggered SASE Agent Blockers

## Executive Summary

Configuring Bob relation labels (starting with `starts after`) to trigger SASE agent waits is a **high-leverage, genuinely worthwhile feature** — provided it is built on Bob's existing config boundaries, SASE's bead-level `%wait` engine, and symmetric Obsidian UX rather than naive agent-name `%wait` injection.

Exploring `sase`, `sase-core`, `bob-cli`, `sase-bob`, `bob-plugins`, and `chezmoi` uncovered **six critical architectural landmines** that would break a straightforward implementation:

1. **`starts after` already lives in `relations.successor_labels`**, and both `bob-cli` and `bob-plugins` strictly enforce one-effect-per-label disjointness and drop unknown mapping keys inside existing label lists.
2. **"The agent that lands the target task" is frequently not a static agent name** — `#plan` spawns a future coder or child epic `.land` agent that does not exist when the source task is armed, and `#research_swarm` finishes in `.final` or `.linker`.
3. **`sase-core`'s bead-wait checker has a silent-unblock bug**: `closed_ids` checks only `status = 'closed'`, ignoring `resolution` (`canceled`, `superseded`) and `return.outcome` (`declined`). Canceling a blocker bead would immediately release downstream agents onto unlanded work.
4. **Mutating `sase_block` breaks both integrity and swarms**: `sase_block_digest` prohibits mutating task-owned `sase` blocks; `work_sase_swarm.py` prepends leading directives to only `pieces[0]` (leaving other swarm researchers unblocked); and storing a private target bead ID on a public source bead leaks private metadata into a public Git repository.
5. **Waiting telemetry is currently blind**: `HostCompletionWire` collapses `waiting.json` into a bare `waiting: true` boolean without blocker IDs or terminal-blocker status, `sase-bob` stops refreshing `observed_at` while `queued`, and research swarms with all-waiting researchers degrade into `◌ Checking` after 25 minutes.
6. **Asymmetric UX hides downstream blast radius**: showing wait state only on the source task leaves a user viewing, approving, or canceling the target task blind to the queued agents behind it.

### Recommended Solution at a Glance

- **Configuration (`chezmoi` + `bob-cli` + `bob-plugins`):** Add an orthogonal sibling key `relations.agent_wait_labels: [starts after]` to `bob/config.yml`. It is backward-compatible with older `bob-cli` and `bob-plugins`, stacks cleanly with `relations.successor_labels`, remains disjoint from closing lists (`cancel_labels`, `complete_labels`, `merge_labels`), and avoids conflating non-blocking `%wait` scheduling with Bob's `[?]` dependency blocker (`⛓️ DEPENDS ON:`).
- **Wait Target (`sase-core` + `sase` + `sase-bob`):** Wait on the target task's **`bob` bead** via `%wait(bead=<target-bead-id>)` — the single host-enforced invariant covering single workers, `#plan`, child epics, `#research_swarm`, cross-project waits, and cross-machine waits. Fix `sase-core` so bead waits release **only** on `done` closure (treating `canceled`, `superseded`, and `declined` as terminal blockers with red `wait_checks` alerts). Fall back to same-host `%wait(<agent>)` (default `for_epic=true`) only for beadless manual binds (`origin: bind`).
- **Injection & Privacy (`sase` + `sase-core` + `sase-bob`):** Extend `sase bead work <task-id> -w/--wait <SPEC>` to standalone tasks and declared swarms (injecting waits onto every root segment without touching `sase_block`). Carry `wait_specs` strictly **host-locally** in `sase-bob`'s `dispatch.sqlite` and `sase-core`'s `approved_launch.sqlite` (`LaunchGrantWire`), guaranteeing zero private-bead leakage onto public beads.
- **Simultaneous Arming & Lifecycle (`bob-cli` + `sase-bob`):** Add additive `agent_wait`, `armed`, and `refused` flags to `bob agents requests` snapshot targets, topologically sort same-tick drafts, detect and refuse wait cycles, and hold source tasks briefly in pre-draft when an armed target has not drafted yet (exempt from `held_revoke_hours` expiry).
- **Obsidian UX (`bob-plugins` + `sase-bob`):** Extend `HostCompletionWire` with `waiting_on` and `wait_blocked`, write sparse additive keys onto existing `state: queued` agent notes (no breaking 13th state enum), and render the relationship symmetrically on **both** source (`S`) and target (`T`): clickable robot pips on relation chips, live active-wait pill accents (`◷ starts after` / `◷ starts before`), blocker-aware Agent Chips (`◷ Waiting on demo-2a`, `◷ Waiting · demo-2a needs you`), bidirectional Agent Card sections (`Waiting on` and `Waiting on this run`), pre-arm previews in Delegate/Tags/relation authoring, and Cancel/Drop blast-radius warnings on `T`.

---

## Critique of the Proposal and Justified Requirement Adjustments

### Is This a Good Idea?

**Yes — with clear boundaries.** Today there is an awkward gap between two existing mechanisms:

- **Bob hard dependencies (`⛓️ DEPENDS ON:`):** Mark the source task `[?]` (Blocked) in GTD workflows, remove it from active plans, and cause `sase-bob` to **refuse** `#agent` delegation (`bob-cli/docs/agents.md`, `sase-bob/docs/dispatch.md`). Once the target finishes, the human has to return and manually arm `#agent` on the follow-up task.
- **Manual `%wait` inside a `sase` code block:** Forces the user to know internal SASE bead or agent IDs, breaks when the target has not drafted yet, does not propagate cleanly across multi-researcher swarms, and leaves **zero** visual clue on the target task that downstream work is parked behind it.

Wiring `starts after` into SASE `%wait` fills that exact gap: you can queue a multi-step sequence of tasks in Obsidian (`T` → `S`), arm both with `#agent` in one sitting, and let SASE hold `S` cleanly until `T` lands — without turning `S` into a human-blocked `[?]` task, and without manually copying bead IDs into code blocks.

### Six Landmines Uncovered in the Codebases

#### Config Disjointness and Backward Compatibility (`bob-cli`, `bob-plugins`, `chezmoi`)

In `chezmoi` (`home/dot_config/bob/config.yml`), `starts after` is already configured under `relations.successor_labels`. In both `bob-cli` (`src/native/config/relations.rs`) and `bob-plugins` (`plugins/bob-navigation-hotkeys/src/022-relations-close-labels.js`), the four existing effect lists (`cancel_labels`, `complete_labels`, `merge_labels`, `successor_labels`) enforce a strict **one-effect-per-label disjointness invariant**: any label appearing in more than one list is warned and dropped from all of them. Furthermore, `parse_effect_labels` rejects unknown mapping keys inside `successor_labels` (skipping the entire entry as link-only).

Trying to overload `successor_labels` with `{label: starts after, agent_blocker: true}` would silently disable `starts after` successor offers on any host running an older `bob-cli` or `bob-plugins` build. By contrast, an unknown sibling key under `relations:` (such as `relations.agent_wait_labels`) is safely ignored by older builds in both Rust and JavaScript.

#### "The Agent That Lands the Target Task" Is Not a Static Agent Name (`sase`, `sase-bob`, `sase-research-artifacts`)

A dispatched Bob task (`bob` bead) does not have a predictable single landing agent name at the moment `S` is armed:

| Target `T` execution shape | Initial agent(s) | Actual landing agent | Exists when `S` is armed? |
| --- | --- | --- | --- |
| Direct single worker (`#agent`) | `<bead_id>` | `<bead_id>` | Yes (once launched) |
| `#plan` → Tale | `<bead_id>` (planner) | `<bead_id>.coder` (follow-up) | No — spawned after plan approval |
| `#plan` → Epic | `<bead_id>` (planner) | `<bead_id>.1.land` (child epic) | No — child epic created after approval |
| `#research_swarm` (`plan=false`) | `research.<slug>.{cdx,cld,gem,grk}` | `research.<slug>.final` or `.linker` | `.final`/`.linker` wait on researchers; no `<bead_id>` agent exists |
| `#research_swarm` (`plan=true`) | `research.<slug>.*` | `.plan` → tale coder or child epic `.land` | No — multi-stage pipeline |

Every one of those shapes shares exactly **one** host-enforced completion invariant in SASE: **the target's `bob` bead closes `done` only when its landing agent records a return** (`close_requires_return` and `close_on_delegated_child` rollup in `sase` and `sase-bob`). Even better, `%wait(bead=<full-id>)` already resolves **cross-project** (`sase/src/sase/bead/wait_status.py`) and **cross-machine** (via synced beads sidecars and `mark_bead_wait_sync_hint`), whereas `%wait:<agent>` inspects only host-local `~/.sase/projects/*/artifacts/`.

#### Silent-Unblock Bug on Canceled or Declined Beads (`sase-core`, `sase`)

Inspecting `sase-core` (`crates/sase_core/src/bead/read.rs::closed_ids` and `crates/sase_core/src/bead/read_model/queries.rs`) revealed a live correctness bug for bead-based waits:

```sql
SELECT id FROM issues WHERE status = 'closed'
```

Neither query inspects `resolution` (`canceled`, `superseded`) nor the recorded return's `outcome` (`declined`). If target task `T` is canceled (`[-]`), dropped via the Agent Card, canceled in SASE, superseded, or returned as `declined`, `%wait(bead=T)` currently treats `T` as **satisfied** and immediately launches `S` on unlanded work! Fixing this in `sase-core` and `sase`'s `wait_checks` chop is a mandatory prerequisite before enabling relation-triggered waits.

#### Swarm Injection Gap, `sase_block` Immutability, and Public/Private Privacy (`sase`, `sase-bob`)

Three separate invariants rule out injecting `%wait` by editing a task's `sase` block or storing target bead IDs on `S`'s bead:

1. **Block immutability (`decisions:task-owned-sase-blocks`):** `sase-bob` binds each drafted bead to an exact SHA-256 `sase_block_digest` of the user's fenced `sase` block. Mutating the block breaks drift checks and mixes bridge-owned scheduling with user-authored recipes.
2. **Swarm fan-out bug (`sase/src/sase/bead/work_sase_swarm.py::_surviving_segments`):** Prepending a `%wait` line before a `#research_swarm` macro only attaches `before` text to `pieces[0]` (the first researcher), leaving sibling researchers unblocked and running immediately. Meanwhile, `sase-research-artifacts`'s `research_swarm.md` xprompt defines `%wait:{{ wait }}` using colon syntax, which accepts positional agent names only and cannot express `bead=<id>`.
3. **Public/private boundary:** If source task `S` targets a 🌐 public project while blocker `T` targets a 🔒 private project (`private_sources` or a private bead store), writing `bead:<T>` into `S`'s public bead fields, `sase bead dep`, or public prompt template would leak a private bead identifier into a public Git history.

Extending `sase bead work <task-id> -w/--wait <SPEC>` (already implemented for plan-files and epics via `_extra_wait_lines`) to standalone tasks and declared swarms — injecting `%wait` onto every root segment at compile time from a **host-local** `wait_specs` field in `dispatch.sqlite` and `approved_launch.sqlite` — solves all three problems cleanly.

#### Waiting Telemetry Blind Spots (`sase-core`, `sase-bob`)

Today, when a SASE agent is parked in `WAITING` (`waiting.json` present):

- `sase_core::agent_scan::host_completion::HostCompletionWire` exposes only `waiting: bool` — not the blocker list (`waiting_on`) and not whether any blocker has entered a terminal failure/cancellation state (`wait_blocked`).
- `sase-bob/src/bob_sase/harvest.py` maps `waiting: true` to bare `state: queued` with `reason: None` and sets `refresh_observation = request.note_state != QUEUED`, causing `observed_at` to freeze for the entire wait duration.
- `map_research_note()` in `harvest.py` has no branch for a research swarm whose root researchers are all still `WAITING`, falling through to `checking = True` and turning the Obsidian chip into `◌ Checking` after 25 minutes.

#### Terminology and Open-Target Semantics (`bob-cli`, `sase-bob`)

Calling this feature "agent blockers" in config risks colliding with Bob's existing `[?]` **Blocked** status (`⛓️ DEPENDS ON:`). In Bob, a `starts after` relation is explicitly **non-blocking** for human GTD workflows (`bob-cli/docs/task-relations.md`). If `T` is open and has **no agent and no `#agent`**, refusing to launch `S` would secretly turn `starts after` into a hard dependency. Conversely, launching `S` silently with zero feedback could surprise a user who forgot to arm `T`.

### Summary of Justified Requirement Adjustments

| Original Requirement | Recommended Adjustment | Why This Is Better |
| --- | --- | --- |
| Configure "relation labels that trigger corresponding sase agent blockers" (implicitly via `starts after`) | Name the `bob/config.yml` key **`relations.agent_wait_labels`** (sibling to `successor_labels`, disjoint from closing lists) rather than adding a flag inside `successor_labels` or calling it `blocker_labels`. | Preserves 100% backward compatibility with older `bob-cli`/`bob-plugins`, avoids breaking one-effect-per-label validation, and cleanly separates non-blocking SASE `%wait` scheduling from Bob `[?]` hard blockers (`⛓️ DEPENDS ON:`). |
| "Waits for the agent that lands the target task" | Wait on **`%wait(bead=<target-bead-id>)`** (with done-only release fixed in `sase-core`), falling back to same-host **`%wait(<agent>)`** only for beadless manual binds (`origin: bind`). | Handles `#plan` follow-up coders, child epic `.land` agents, `#research_swarm` `.final`/`.linker`, cross-project waits, and cross-machine waits with a single host-enforced invariant. |
| "Adding `#agent` to `S` when `T` already has an agent/swarm assigned" | Also support **simultaneous arming** (`T` and `S` both armed with `#agent` in the same edit or across machines) via intake DAG ordering and a bounded pre-draft hold, plus cycle refusal. | Users naturally write a mini-chain of 2–3 tasks and arm all of them at once; requiring a manual wait for `T`'s bead to draft first would feel broken. |
| Implicit expectation that `T` always has an agent | Explicitly define behavior for **every** target state: active/armed → `%wait`; landed/`[x]` Done → launch immediately; failed/declined/canceled → **refuse** with self-clearing `⚠️ AGENT:`; open without agent → launch immediately with a quiet pre-arm heads-up in Obsidian. | Prevents deadlocks on un-delegated tasks, prevents wasted runs after failed/canceled blockers, and eliminates ambiguity. |
| Implicit assumption of `sase_block` or bead-level wait injection | Inject waits **host-locally** via `sase bead work <task-id> -w/--wait <SPEC>` across single workers and all root segments of declared swarms. | Preserves `sase_block_digest`, fixes multi-researcher swarm blocking, works for bare `#agent` tasks, and never leaks private bead IDs onto public beads. |
| Keep `state: queued` vs adding a new Obsidian Agent Note state | Keep `state: queued` and add **sparse additive frontmatter keys** (`waiting_on`, `wait_state`, `wait_blocker_reason`) rather than introducing a 13th state enum. | Follows Bob's established sparse-key convention (`checking`, `progress`, `task_changes_*`) and degrades gracefully to `◌ Queued` on older Obsidian/mobile builds instead of `⚠ Damaged`. |
| "Very clear/intuitive from looking at each of these tasks in Obsidian" | Make wait state **bidirectional and live**: opt relation chips into task-link agent marks, accent `starts after` / `starts before` pills only while actively waiting, show blocker state on both Agent Chips and Agent Cards, and add Cancel/Drop blast-radius warnings on `T`. | Lets you understand the chain from either task without hunting, reveals when `S` is stalled because `T` needs human input, and prevents accidentally stranding downstream agents when canceling `T`. |

---

## Architectural Options Evaluated

| Criterion | Option A: Naive `%wait:<agent>` / `sase_block` mutation | Option B: Pre-launch bridge polling in `sase-bob` (or `sase bead dep`) | Option C (Recommended): Orthogonal `agent_wait_labels` + host-local `-w` `%wait(bead=<id>)` |
| --- | --- | --- | --- |
| Works for `#plan` & child epics | No (landing agent does not exist yet) | Yes (bridge polls `T` closure) | **Yes** (`bob` bead closes `done` on child-epic rollup) |
| Works for `#research_swarm` | Broken (`pieces[0]` only; colon-only `wait`) | Yes | **Yes** (injected onto all root segments by `work_sase_swarm.py`) |
| Works cross-project & cross-machine | No (`%wait:<agent>` is host-local) | Partial (`sase bead dep` breaks cross-project) | **Yes** (`%wait(bead=<id>)` uses synced beads sidecars) |
| Preserves `sase_block_digest` | No (mutates user block) | Yes | **Yes** (block untouched; `-w` compiled at launch) |
| Public `S` waiting on Private `T` safe | Risky if written to prompt/bead | `sase bead dep` leaks private ID | **Yes** (`wait_specs` stays host-local in SQLite) |
| Visible in `sase ace` TUI & `wait_checks` | Yes (local only) | **No** (`S` invisible in SASE until `T` finishes) | **Yes** (real `WAITING` agent with native `wait_checks` alerts) |
| Immune to `held_revoke_hours` (24h) | Yes | Needs special-case exemption for long waits | **Yes** (only brief pre-draft hold needs exemption) |
| Workspace starts post-`T` automatically | Yes | Yes | **Yes** (SASE prepares workspace after `%wait` releases) |

**Why Option B fails as the primary wait engine:** Holding `S` inside `sase-bob` until `T` closes would hide `S` from `sase ace` TUI, bypass SASE's `wait_checks` terminal-blocker alerting, duplicate cross-project bead polling already solved in `sase-core`, and require fighting `sase-bob`'s 24-hour `held_revoke_hours` auto-revoke timer on multi-day blockers. **However**, Option B's pre-draft hold *is* the right narrow complement for the brief seconds/minutes when `S` and `T` are armed together and `T` does not have a bead ID yet.

**Option C** uses each system for what it was designed to own: Bob owns user-authored relations and config; `sase-bob` resolves live target state and holds only until target bead IDs exist; `sase`/`sase-core` owns durable waiting, done-only closure checks, workspace preparation after release, and terminal-blocker alerts.

---

## Target-State Semantics and Decision Routing

**Reader question:** When source task `S` has a configured agent-wait relation to target task `T` and gets `#agent`, how should `sase-bob` handle every state of `T`?

```mermaid
---
title: "When S starts after T and gets #agent, what happens?"
accTitle: "Decision routing by target task state"
accDescr: "A decision tree showing how sase-bob handles every state of target task T when source task S carries a configured agent-wait relation and #agent."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 12
    wrappingWidth: 220
---
flowchart TD
  Q1{{"`**T active or armed?**`"}}
  Q2{{"`**T landed or Done?**`"}}
  Q3{{"`**T failed or canceled?**`"}}
  Q4{{"`**T has a bead?**`"}}
  NOW["`**Launch S now**<br/>No %wait added`"]
  REFUSE["`**Refuse with warning**<br/>Redo T or unlink`"]
  HOLD["`**Pre-draft hold**<br/>Draft T first / sync`"]
  WAIT["`**Launch S with %wait**<br/>bead=T or local agent`"]
  Q1 -->|Yes| Q4
  Q1 -->|No| Q2
  Q2 -->|Yes| NOW
  Q2 -->|No| Q3
  Q3 -->|Yes| REFUSE
  Q3 -->|"No (open)"| NOW
  Q4 -->|"Yes / local<br/>manual bind"| WAIT
  Q4 -->|"Not yet"| HOLD
  HOLD -.->|"T drafts<br/>(no cycle)"| WAIT
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class Q1,Q2,Q3,Q4 decision
  class NOW,WAIT,HOLD outcome
  class REFUSE risk
```

*Caption: When `S` gets `#agent`, `sase-bob` attaches a `%wait` blocker only for active or armed targets (holding briefly if `T` has not drafted yet), launches `S` immediately for landed, completed, or un-delegated targets, and refuses failed or canceled targets; converging arrows represent either matching branch, and cycles refuse at intake. (Rendered with `@mermaid-js/mermaid-cli@12.0.0`: 797.971 × 760 px, 81.8% PDF fit.)*

### Edge-Case and Lifecycle Matrix

| Scenario | Recommended Behavior | Rationale |
| --- | --- | --- |
| **Active dispatched `T`** (`claimed`, `queued`, `held`, `running`, `needs_you`) | Draft `S` and launch with `-w bead=<T-bead-id>`. | Standard path; SASE holds `S` until `T`'s bead closes `done` and only then prepares `S`'s workspace (so `S` automatically sees `T`'s landed commits). |
| **Simultaneous arming** (`T` and `S` both get `#agent` on the same tick or across machines) | Topologically sort same-tick drafts so `T` drafts first and `S` reads `T`'s new bead ID immediately. If `T` is armed for a *different* machine (or still settling), hold `S` in pre-draft (`reason: waiting_for_target_draft`, exempt from 24h `held_revoke_hours`, surfaces a warning note after 5 minutes). | Makes "link `S starts after T`, tag both `#agent`" work effortlessly on the first try without race conditions. |
| **Wait cycle** (`A starts after B` and `B starts after A`, or transitive `A → B → C → A`) | Detect cycles across all active/armed `agent_wait` edges during intake. Refuse every newly armed member in the cycle with a self-clearing `⚠️ AGENT:` row (`Wait cycle: A → B → A — unlink one relation`). | Prevents permanent mutual deadlock and gives an exact, actionable fix. |
| **Multiple blockers** (`S starts after T1, T2`) | Collect one `-w` spec per active target (**AND** semantics: `S` releases when *all* active targets close `done`). If any target is failed/canceled/dropped, refuse until fixed or unlinked. | Directly mirrors SASE's repeatable `%wait` semantics. |
| **Transitive chain** (`C starts after B`, `B starts after A`) | Wait on **direct** active edges only (`C` waits on `B`, `B` waits on `A`). | Avoids redundant blockers and cleanly supports canceling/unlinking `B` without hidden transitive coupling. |
| **`T` already landed** (`review`, `review_thin`, `accepted`) or **`[x]` Done** | Launch `S` immediately without `%wait`. | `T`'s work is already landed or finished; adding a wait would be a no-op or risk confusion. |
| **`T` failed, declined, dropped, or `[-]` canceled** (at arm time) | Refuse arming `S` with a self-clearing `⚠️ AGENT:` row (`Blocker T failed/canceled — redo T or unlink`). | Prevents launching downstream work onto broken prerequisites; warning auto-clears once `T` is redone (fresh bead) or unlinked. |
| **`T` open with no agent and no `#agent`** | Launch `S` immediately without `%wait`. Show a quiet informational hint in Obsidian Delegate/Tags preview (*"`starts after` target has no agent — launches immediately"*). | Preserves `starts after`'s non-blocking GTD contract while catching accidental omission of `#agent` on `T` before arming. |
| **`T` fails, cancels, declines, or drops *after* `S` is waiting** | `sase-core` keeps `S` parked (does **not** release) and fires a red `wait_checks` alert. `sase-bob` harvest moves `S` from `queued` to **`held`** (`◌ Held · demo-2a failed`) when `T` is still open and failed (already surfaced in `]a`), or **`needs_you`** (`? Needs you · demo-2a canceled`) when `T` is closed/canceled. | Avoids double-alerting when `T` is already screaming in Failed, while guaranteeing `S` is never silently orphaned when `T` disappears from open views. |
| **`T` is Redone (`T1 → T2`) while `S` is waiting** | `sase-bob` inspects `T`'s agent note `next` chain. In v1, `S` stays parked behind failed `T1` with a clear card note (`T was redone as demo-2a2 — re-arm S or wait for v2 re-target`). In v2, add live wait re-targeting or a "Start now" gateway action. | Safe, honest v1 without mutating live `waiting.json` files behind SASE's back; clear path to v2 ergonomics. |
| **Manual bind `T`** (`origin: bind`, `bead: null`) | If `T` runs on the **same host**, emit `-w <T-agent-name>` (SASE's default `for_epic=true` follows launched epics). If `T` runs on a **different host**, refuse cleanly (`Target has a manual bind on laptop-b without a bead — claim it with sase bob claim or unlink`). | Supports manual binds cleanly where `%wait:<agent>` works, and fails loudly rather than silently mis-waiting across hosts. |
| **Public `S` waiting on Private `T`** (`private_sources` / private bead store) | Carry `bead=<T>` strictly in host-local `dispatch.sqlite` and `approved_launch.sqlite`; never write `T`'s ID to `S`'s public bead fields, description, or public prompt text. | Enforces zero private-to-public metadata leakage; Obsidian Agent Notes remain strictly inside the private vault. |
| **User unlinks `starts after` while `S` is already waiting** | v1 keeps the already-submitted SASE `WAITING` run intact and marks the blocker `(unlinked)` on `S`'s Agent Card rather than silently killing or mutating a live SASE process. v2 adds an explicit **"Start now"** Agent Card gateway action. | Respects the principle that editing Markdown should not silently mutate running SASE internals without explicit intent. |

---

## Cross-Repo Technical Design

### Layer Ownership Boundaries

| Repository | Owns | Why It Lives Here | Contract Boundary |
| --- | --- | --- | --- |
| **`chezmoi`** | Enabling `relations.agent_wait_labels: [starts after]` in `bob/config.yml` | Single source of truth for user Bob relation semantics across all hosts. | YAML config read by `bob-cli` and `bob-plugins`. |
| **`bob-cli`** | Parsing/validating `agent_wait_labels`; exporting `agent_wait`, `armed`, and `refused` flags on relation targets; `bob relations rename` & `bob capture-complete` support. | Already owns `bob/config.yml` relation parsing and the `bob agents requests` snapshot contract. | Additive schema v3 fields on `bob agents requests` JSON. |
| **`sase-core`** | Done-only bead closure classification; `waiting_on` + `wait_blocked` on `HostCompletionWire`; `wait_specs` on `LaunchGrantWire` (`approved_launch.sqlite`). | Single Rust source of truth for bead DB queries, host completion scans, and launch grants. | Additive JSON/SQLite fields; safe rolling upgrades. |
| **`sase`** | `sase bead work <task-id> -w/--wait` for standalone tasks and declared swarms; `submit_task_launch_for_project(..., wait=...)`; terminal non-done bead checks in `wait_checks`. | Owns prompt/swarm compilation, `%wait` directive resolution, workspace-after-wait launch, and `sase ace` TUI wait display. | Repeatable `-w/--wait <SPEC>` CLI flag and Python API kwarg. |
| **`sase-bob`** | Intake target resolution, cycle detection, DAG sort, pre-draft hold, host-local `wait_specs` storage, preview/gate display, and harvest of `waiting_on` / terminal-blocker escalation. | Owns the Obsidian ↔ SASE bridge, dispatch state machine, and Agent Note frontmatter. | Host-local `dispatch.sqlite` + sparse Agent Note keys on `state: queued`. |
| **`bob-plugins`** | Live relation-chip agent marks, active-wait pills on `S` and `T`, waiting-aware Agent Chips and Agent Cards, authoring/Delegate previews, and Cancel/Drop blast-radius warnings. | Owns synchronous, zero-subprocess Obsidian rendering from vault files + `bob/config.yml`. | Reads `bob/config.yml` and Agent Note frontmatter locally. |

### Configuration (`chezmoi` and `bob-cli`)

Add `agent_wait_labels` as a sibling list under `relations:` in `chezmoi/home/dot_config/bob/config.yml`:

```yaml
relations:
  cancel_labels:
    - label: duplicate of
      dependents: move
    - label: superseded by
      dependents: move
    - label: obsoleted by
      dependents: free
  complete_labels:
    - label: implemented by
      dependents: move
    - label: verified by
      dependents: move
    - label: extended by
      dependents: move
  successor_labels:
    - starts after
  # When S is linked to T with one of these labels and armed with #agent,
  # S's agent waits for T's active agent/bead to land before starting.
  # Stacks cleanly with successor_labels; never makes S [?] Blocked.
  agent_wait_labels:
    - starts after
  merge_labels: [merged into]
```

**Validation rules in `bob-cli` (`src/native/config/relations.rs`) and `bob-plugins` (`022-relations-close-labels.js`):**

- Normalize labels identically to `successor_labels` (case-insensitive, collapsed whitespace, trailing colon stripped).
- **Explicitly allow overlap with `successor_labels`:** `starts after` both offers `S` as a successor when `T` parks/finishes *and* waits `S`'s agent behind `T`'s agent when delegated.
- **Keep disjoint from closing lists (`cancel_labels`, `complete_labels`, `merge_labels`):** A label that immediately cancels, completes, or merges `S` cannot meaningfully trigger an agent wait on `S`. If misconfigured, warn and drop from `agent_wait_labels` (without breaking the closing list).
- **Emit in `bob config get` and `bob relations rename`:** Ensure renaming a label warns/updates cleanly just like `successor_labels`, and expose `agent_wait: true` in `bob capture-complete` label metadata.

### `bob agents requests` Snapshot Contract (`bob-cli`)

Extend each target entry inside `snapshot.relations[].targets[]` (in `bob-cli/src/native/agents/` and `bob-cli/docs/agents.md`) with three optional, backward-compatible booleans (omitted when false, preserving schema version `3`):

```json
{
  "label": "starts after",
  "agent_wait": true,
  "targets": [
    {
      "file": "work.md",
      "block_id": "schema-migration",
      "status": "open",
      "agent_note": "agents/demo-2a.md",
      "armed": true,
      "refused": false
    }
  ]
}
```

- `agent_wait: true` on the relation group tells `sase-bob` which relations enforce waits without duplicating `bob/config.yml` parsing inside `sase-bob`.
- `armed: true` tells `sase-bob` that target `T` currently carries an arming tag (`#agent` / `#agent_plan` / `#agent_research`) even before `T` has an `agent_note` — enabling same-tick DAG sorting and cross-machine pre-draft holds.
- `refused: true` (presence of a `⚠️ AGENT:` refusal row under `T`) prevents `S` from holding indefinitely behind a target whose own dispatch failed validation.

### Done-Only Bead Waits and Telemetry (`sase-core` and `sase`)

#### 1. Fix Bead-Wait Closure Classification (`sase-core` + `sase`)

Replace the bare `closed_ids` check in `sase-core/crates/sase_core/src/bead/read.rs` and `read_model/queries.rs` with a typed classification (or parallel queries) backed by the bead record's `status`, `resolution`, and recorded return outcome:

- **Satisfied (`done`):** `status == 'closed'` AND `resolution IN (NULL, '', 'done')` AND `return.outcome != 'declined'`. Releases `%wait(bead=<id>)`.
- **Terminal non-done (`canceled` / `superseded` / `declined`):** `status == 'closed'` AND (`resolution IN ('canceled', 'superseded')` OR `return.outcome == 'declined'`). **Does NOT release `%wait(bead=<id>)`.**

In `sase/src/sase/scripts/_chop_wait_checks_run_waiters.py` and `_chop_wait_checks_terminal.py`:

- Keep the waiting agent parked when any bead blocker is terminal non-done.
- Write the blocker's terminal state into the waiter's status metadata and emit the same red `wait_checks` notification used for failed agent blockers (e.g., `Wait blocked: bead demo-2a closed as canceled`).
- Update `sase/src/sase/ace/tui/wait_status_presentation.py` so `sase ace` renders the red blocked indicator consistently for both failed agents and canceled/declined beads.

#### 2. Extend `sase bead work <task-id> -w/--wait` to Tasks and Swarms (`sase` + `sase-core`)

`sase/src/sase/bead/work_prompt.py::_extra_wait_lines` already supports injecting extra `%wait` lines for plan-files and epics. Extend the exact same mechanism to standalone tasks:

- **CLI & Python API:** Accept repeatable `-w/--wait <SPEC>` on `sase bead work <task-id>` (`cli_work_entry.py`, `cli_work_handler_entry.py`, `cli_work_task.py`) and `wait: Sequence[str] = ()` on `submit_task_launch_for_project` / `submit_task_launch_task` (`task_launch.py`).
- **Launch Grant Storage (`sase-core/crates/sase_core/src/bead/approved_launch.rs`):** Add `#[serde(default, skip_serializing_if = "Vec::is_empty")] pub wait_specs: Vec<String>` to `LaunchGrantWire` in host-local `approved_launch.sqlite` so gated launches (`LaunchApproval`) preserve their wait directives across approval without touching the bead DB.
- **Single-Worker Compilation (`work_prompt.py`, `work_sase_block.py`):** Prepend formatted `%wait(...)` lines (`_extra_wait_lines`) to the compiled launch prompt — never modifying the stored `sase_block`.
- **Declared-Swarm Compilation (`work_sase_swarm.py::compile_sase_block_swarm`):** Mirror the epic root-wave rule: inject `_extra_wait_lines` onto **every root segment** of the swarm (segments that do not already `%wait` on an earlier internal segment of the same swarm — e.g., all four parallel researchers in `#research_swarm`, while `.final` and `.linker` continue waiting on those researchers). This cleanly bypasses `research_swarm.md`'s colon-only `wait` input and eliminates the `pieces[0]` blind spot.
- **Workspace Freshness:** No extra code needed — per `sase/docs/reference/macros/directive-launch.md`, SASE defers workspace creation and checkout until *after* `%wait` releases and capacity admission succeeds.

#### 3. Expose Blocker Details in `HostCompletionWire` (`sase-core`)

Extend `HostCompletionWire` (`crates/sase_core/src/agent_scan/host_completion.rs`) with two additive fields read directly from the agent's existing `waiting.json` and wait-check state:

```rust
pub struct HostCompletionWire {
    pub verdict: HostCompletionVerdict,
    pub waiting: bool,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub waiting_on: Vec<String>,       // e.g. ["bead:demo-2a", "agent:demo-2b"]
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub wait_blocked: Option<String>,  // e.g. "bead:demo-2a:canceled"
}
```

### Bridge Intake, Dispatch, and Harvest (`sase-bob`)

#### Intake & Draft (`intake.py`, `draft.py`)

1. **Extract `agent_wait` edges** from `bob agents requests` (`relation.agent_wait == true`).
2. **Cycle check:** Run DFS across all open tasks with `agent_wait` edges that are either currently active or armed. Refuse every newly armed task in a cycle with a self-clearing `⚠️ AGENT:` row naming the cycle.
3. **Target validation:** Inspect each target `T`:
   - `T` failed / declined / dropped / canceled / `refused == true` → refuse `S` with self-clearing `⚠️ AGENT:` row (`Blocker T failed/canceled — redo T or unlink`).
   - `T` landed (`review`, `review_thin`, `accepted`) or `[x]` Done, or open without agent and `armed == false` → no wait needed.
   - `T` active with bead → record `bead=<T-bead-id>`.
   - `T` active with beadless manual bind (`origin: bind`) → if same host, record `<T-agent-name>`; if remote host, refuse with actionable message.
   - `T` armed without bead yet → order `T` before `S` in the same-tick topological draft queue; if `T` belongs to another machine or fails to draft this tick, park `S` in pre-draft hold (`pre_draft_wait_target`) without creating `S`'s bead yet. Exempt `pre_draft_wait_target` from `held_revoke_hours` auto-revoke, and write a visible warning if still waiting after 5 minutes.
4. **Persist host-locally:** Store resolved `wait_specs` JSON array in `dispatch.sqlite` alongside the request row (never in public bead metadata).

#### Launch, Preview, and Gate (`launch.py`, `launch_gate.py`, `sase_api.py`)

- Pass `wait_specs` into `submit_task_launch_for_project(..., wait=wait_specs)`.
- Include resolved wait targets (bead ID, target task title, current state) in `sase bob preview --json` and human-readable preview output, as well as in `LaunchApproval` gate prompts so the user confirms *both* the launch recipe and what it waits on.

#### Harvest & Agent Note Frontmatter (`harvest.py`)

Keep `state: queued` and add **three sparse optional frontmatter keys** (omitted whenever not waiting — preserving full backward compatibility with all existing parsers and mobile Obsidian):

```yaml
state: queued
waiting_on:
  - bead: demo-2a
    note: agents/demo-2a.md
    label: starts after
wait_state: waiting            # waiting | blocked
wait_blocker_reason: null      # e.g. "demo-2a canceled" when blocked
```

Fix three specific harvest bugs while wiring this in:

1. **Heartbeat refresh while waiting:** Update `refresh_observation` in `harvest.py` so `state: queued` with active `waiting_on` refreshes `observed_at` on the normal 10-minute heartbeat (preventing long waits from looking stale).
2. **All-waiting research swarms:** In `map_research_note()`, when all launched swarm segments report `waiting: true` (and none has started running or failed), map the note to `state: queued` with aggregated `waiting_on` rather than falling through to `checking = True`.
3. **Terminal-blocker escalation:** When `HostCompletionWire.wait_blocked` is non-null:
   - Check the blocker's vault task/note state: if `T` is still open and in `failed` (already loud in `]a`), move `S` to `state: held` with `wait_state: blocked` and `wait_blocker_reason: "demo-2a failed"`.
   - If `T` is closed/canceled/dropped (no longer visible as an open failure), move `S` to `state: needs_you` with `wait_state: blocked` and `wait_blocker_reason: "demo-2a canceled"` so `S` surfaces immediately for human triage.

---

## Obsidian UX and Visual Craft (`bob-plugins`)

The UX goal is **calm clarity from both ends of the link**: looking at `S` tells you *what it is waiting on and whether that blocker needs your attention*; looking at `T` tells you *who is parked behind it before you approve, ignore, or cancel it*. Everything renders synchronously from vault files and `bob/config.yml` — zero subprocesses on render.

### Design Principles

- **Symmetric visibility:** Both `S` (`🪢 LINKS:`) and `T` (`🪢 LINKED FROM:`) reflect an active wait; neither side hides the dependency.
- **Active-only accenting:** A `starts after` relation carries calm wait styling **only** while `S` is actively waiting or armed behind `T`. Once `T` lands — or when `S` has no agent — the relation pill returns to its normal quiet styling so old links never add visual noise.
- **Calm when healthy, loud when broken:** A healthy wait stays out of `Needs you` and `Failed` buckets; only a broken blocker (or a blocker waiting on human input) draws attention.

### Touchpoint 1: Relation Chips with Clickable Agent Marks on Both `S` and `T`

`bob-plugins/docs/agent-chips.md` already noted that task-link agent marks (`149a-task-link-agent-marks.js`) were deferred for relation chips. Enabling them inside `146-relation-chip-model.js` and `282c-plugin-relation-label-pills.js` immediately unlocks live agent visibility on every linked task, with active-wait accents driven by `bob/config.yml`'s `agent_wait_labels`:

**On source task `S` (while waiting on active `T`):**

```text
- [ ] Build Obsidian wait pills 🤖 ◷ Waiting on demo-2a  ^build-ui
    - 🪢 LINKS: [◷ starts after] → [◐ Implement wait_specs in sase-bob 🤖●]
```

**On target task `T` (mirror row while `S` is waiting behind it):**

```text
- [ ] Implement wait_specs in sase-bob 🤖 ● Running · 12m  ^wait-specs
    - 🪢 LINKED FROM: [◷ starts before] [◐ Build Obsidian wait pills 🤖◷]
```

**Visual state matrix for the relation label pill:**

| Relationship State | Pill on `S` (`LINKS:`) | Mirror Pill on `T` (`LINKED FROM:`) | Tooltip on Hover |
| --- | --- | --- | --- |
| `S` actively waiting or armed behind active `T` | `[◷ starts after]` (soft cool tint) | `[◷ starts before]` (soft cool tint) | *"Waiting for 🤖 demo-2a (Running · 12m) to land · also offers S as successor"* |
| `S` waiting, and `T` is `needs_you` | `[◷ starts after]` (subtle warm edge) | `[◷ starts before]` (soft cool tint) | *"Waiting for 🤖 demo-2a — needs your input before S can start"* |
| `T` failed / canceled / declined while `S` is waiting or refused | `[⚠ starts after]` (amber/red accent) | `[⚠ starts before]` (amber/red accent) | *"Blocker 🤖 demo-2a canceled — redo target or unlink to unblock S"* |
| `T` already landed/`[x]` Done, or `S` has no agent | `[starts after]` (plain neutral) | `[starts before]` (plain neutral) | *"Configured as successor offer and agent wait (inactive)"* |

Clicking the robot pip (`🤖●` or `🤖◷`) inside either chip opens that linked task's Agent Card directly, reusing `149a-task-link-agent-marks.js`'s existing click handler.

### Touchpoint 2: Blocker-Aware Agent Chips (`142m-agent-chips.js`)

Keep task-line chips compact (preserving the 6-word scan budget):

- **On `S` (waiting):**
  - Single active blocker: `◷ Waiting on demo-2a` (cool pending tone; replaces generic `◌ Queued`).
  - Multiple blockers: `◷ Waiting · 2 blockers` (hover lists all blockers and live states).
  - Blocker needs human action (`T` is `needs_you`): `◷ Waiting · demo-2a needs you` (warm hint — tells you immediately why `S` hasn't moved without needing to open `T`).
  - Pre-draft hold (armed simultaneously, awaiting `T`'s bead): `◷ Waiting for target bead`.
  - Blocker failed while `T` is still open: `◌ Held · demo-2a failed`.
  - Blocker canceled/closed without landing: `? Needs you · demo-2a canceled`.
- **On `T` (blocking):**
  - Keep `T`'s chip text unchanged (`● Running · 12m`, `? Needs you`) so the task line never bloats.
  - Append downstream count to `T`'s chip tooltip when non-zero: `demo-2a · running 12m · 1 agent waiting (demo-2b)`.

### Touchpoint 3: Bidirectional Agent Card Sections (`142n-agent-card-model.js`)

**On `S`'s Agent Card (waiting task):**

```text
Agent Card · demo-2b                          ◷ Waiting
───────────────────────────────────────────────────────
Waiting on
  ● demo-2a · Implement wait_specs in sase-bob
    Running on workstation-a · 12m   [Open card →]
  starts after · launches automatically when demo-2a lands
```

If `T` is `needs_you`, the row renders `? demo-2a · Needs your plan approval [Open card →]`, giving a one-click jump straight to the bottleneck.

**On `T`'s Agent Card (blocking task):**

```text
Agent Card · demo-2a                    ? Needs you
───────────────────────────────────────────────────────
Waiting on this run (1)
  ◷ demo-2b · Build Obsidian wait pills
    Queued behind this run (starts after)   [Open card →]
```

Seeing **"Waiting on this run (1)"** right on `T`'s Agent Card while approving `T`'s plan or deciding whether to Drop `T` gives immediate downstream situational awareness.

### Touchpoint 4: Relation Authoring and Label Picker (`428f` + `022-relations-close-labels.js`)

Extend the existing successor-preview architecture (`428b-picker-relation-successor-preview.js`) with a sibling agent-wait preview fragment (`428f-picker-relation-agent-wait-preview.js`):

- **Picker badge:** `starts after` displays `🪢 offers · ◷ waits agent` (replacing bare `🪢 offers`).
- **Live consequence strip** inspects `T`'s current status and agent note synchronously:
  - `T` has an active agent: *"Offers S when T parks/finishes · adding `#agent` to S will wait for 🤖 demo-2a (Running · 12m) to land."*
  - `T` has no agent: *"Offers S when T parks/finishes · waits S's agent only if T also has an active agent."*
  - `T` is failed/canceled: *"Offers S when T parks/finishes · note: T is failed, so arming S will refuse until T is redone or unlinked."*
- **Inverse hint** (`starts before`): Update `relationSuccessorInverseHintCopy` to read: *"Does not offer successors or wait agents — flip direction to `starts after`."*

### Touchpoint 5: Pre-Arming Preview in Delegate (`Space d`), Tags (`Space g`), and `sase bob preview`

In `319-task-card-delegate-model.js` and `sase bob preview`:

- **Before confirming `#agent` on `S`:** Display a dedicated wait line right below the target project/machine preview:
  - Active `T`: `◷ Starts after 🤖 demo-2a (Running · 12m) — waits until it lands`
  - Un-delegated open `T`: `ℹ Linked "starts after" target has no agent — launches immediately`
  - Failed/canceled `T`: `⚠ Linked "starts after" target failed — redo target or unlink before arming`

This catches both accidental omissions (forgetting `#agent` on `T`) and guaranteed refusals *before* writing `#agent` to the vault.

### Touchpoint 6: Cancel (`Space x`) and Drop (`d`) Blast-Radius Warnings on `T`

Extend `142r-agent-stops.js` (`api.agentStops`) and `241b-agent-stops-nav.js` to scan `T`'s `🪢 LINKED FROM:` mirror lines (synchronous, zero subprocesses) for any source task `S` whose Agent Note lists `T`'s bead in `waiting_on`:

- **Before canceling `T` (`Space x`) or dropping `T`'s run (`d`):**
  > *"Canceling stops 🤖 demo-2a (running 12m) and holds 1 waiting agent: 🤖 demo-2b · Build Obsidian wait pills."*

### Touchpoint 7: Agents Dash (`]a`) and Graceful Degradation

- **Agents Dash:** Keep healthy waiting tasks calm under **Running** (grouped cleanly with `◷ Waiting on demo-2a` subtext) so they never inflate `Needs you` or `Failed` counts. Promote them to `Needs you` only when `wait_state: blocked` fires on a closed/canceled blocker.
- **Graceful Degradation:** Because waiting uses sparse optional keys on `state: queued` and a sibling config key `relations.agent_wait_labels`, older desktop builds and Obsidian Mobile continue rendering `◌ Queued` and normal `[starts after]` chips with zero `⚠ Damaged` errors.

---

## Phased Rollout and Verification Plan

Each phase lands independently without breaking any other repository; flipping the single `chezmoi` config line activates the feature end to end.

1. **Phase 1 — `sase-core`:**
   - Implement done-only vs terminal non-done bead closure queries (`bead/read.rs`, `read_model/queries.rs`).
   - Add `waiting_on` and `wait_blocked` to `HostCompletionWire` (`agent_scan/host_completion.rs`).
   - Add `wait_specs` to `LaunchGrantWire` (`bead/approved_launch.rs`).
2. **Phase 2 — `sase`:**
   - Extend `sase bead work <task-id> -w/--wait <SPEC>` and `submit_task_launch_for_project(..., wait=...)` for single workers and all root segments of declared swarms (`cli_work_task.py`, `work_prompt.py`, `work_sase_block.py`, `work_sase_swarm.py`).
   - Update `_chop_wait_checks_run_waiters.py`, `_chop_wait_checks_terminal.py`, and `wait_status_presentation.py` to hold terminal non-done bead blockers and raise red `wait_checks` alerts.
3. **Phase 3 — `bob-cli`:**
   - Parse and validate `relations.agent_wait_labels` (`src/native/config/relations.rs`; orthogonal to `successor_labels`, disjoint from closing lists).
   - Emit additive `agent_wait`, `armed`, and `refused` flags on `bob agents requests` snapshot targets, and update `bob relations rename` and `bob capture-complete`.
4. **Phase 4 — `sase-bob`:**
   - Wire intake wait resolution, cycle refusal, topological same-tick drafting, bounded pre-draft hold (exempt from `held_revoke_hours`), and host-local `wait_specs` persistence in `dispatch.sqlite`.
   - Plumb `wait_specs` through launch, `LaunchApproval`, and `sase bob preview`.
   - Update `harvest.py` to write sparse `waiting_on` / `wait_state` / `wait_blocker_reason` keys, keep `observed_at` fresh while waiting, fix all-waiting research swarms in `map_research_note()`, and escalate terminal blockers (`held` vs `needs_you`).
5. **Phase 5 — `bob-plugins`:**
   - Parse `relations.agent_wait_labels` in `022-relations-close-labels.js`.
   - Enable clickable task-link agent marks on relation chips (`146-relation-chip-model.js`, `149a-task-link-agent-marks.js`, `282c-plugin-relation-label-pills.js`) with active-only `◷`/`⚠` pill styling.
   - Add waiting-aware Agent Chips (`142m-agent-chips.js`), bidirectional Agent Card sections (`142n-agent-card-model.js`), authoring previews (`428f-picker-relation-agent-wait-preview.js`), Delegate previews (`319-task-card-delegate-model.js`), and Cancel/Drop blast-radius warnings (`142r-agent-stops.js`).
6. **Phase 6 — `chezmoi` Activation:**
   - Add `agent_wait_labels: [starts after]` under `relations:` in `home/dot_config/bob/config.yml`.

### Deferred Follow-Ons (Post-v1)

- **Interactive "Start now" Agent Card action:** Allow explicitly clearing a parked agent's `%wait` blocker from Obsidian via the Agent Card gateway (useful after unlinking `starts after` or deciding not to wait on a failed blocker).
- **Automatic re-targeting on Redo (`T1 → T2`):** Allow `sase-bob` to re-point a parked waiter from failed bead `T1` to replacement bead `T2` through a sanctioned SASE wait-update CLI command.

### End-to-End Verification Checklist

- **Happy path (single worker & `#plan` epic):** Link `S starts after T`, arm `T` (`#plan`), arm `S` (`#agent`). Verify `S` enters `WAITING` on `bead=<T>`, displays `◷ Waiting on <T>` and accented pills on both tasks, stays parked through plan approval and child epic execution, and prepares its workspace and runs only after `T`'s bead closes `done`.
- **Swarm blocker & swarm waiter:** Verify `#research_swarm` on `S` injects `%wait(bead=<T>)` onto **all** root researchers (none starts early), stays `queued` (never flips to `◌ Checking` after 25m), and releases cleanly when `T` lands.
- **Cancel-does-not-unblock regression test:** Cancel `T` (`[-]`) while `S` is waiting. Verify `sase-core` does **not** launch `S`, fires a red `wait_checks` alert, and `sase-bob` moves `S` to `? Needs you · <T> canceled`.
- **Simultaneous arming & cycle refusal:** Arm `T` and `S` in the same edit → verify `T` drafts first and `S` launches waiting on `T`. Create `A starts after B` + `B starts after A` and arm both → verify deterministic `⚠️ AGENT:` cycle refusal.
- **Privacy boundary:** Link public-project `S` `starts after` private-project `T`. Verify zero reference to `T`'s bead ID appears in `S`'s public bead store or Git history while `%wait(bead=<T>)` still functions host-locally.
- **Cancel blast-radius UX:** Invoke `Space x` on `T` while `S` is waiting and verify the confirmation dialog names both `T`'s active run and waiting `S`.
