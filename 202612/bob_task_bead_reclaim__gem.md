# Automatic Re-Claiming of Bob Task Beads

**Date:** 2026-12-29
**Scope:** Cross-repository design analysis covering `sase`, `sase-core`, `sase-bob`, and `bob-cli`
**Question:** How should SASE and Bob allow a replacement agent to automatically re-claim a Bob task bead—when asked to work the bead or implement a corresponding plan—so the replacement can complete and return the bead cleanly after an earlier agent or swarm fails?

---

## Executive Summary & Verdict

The goal is sound and closes a real operational dead-end. Today, when a Bob-dispatched agent or planning swarm fails and the user launches a replacement session (for example, `#coder:<approved-plan.md>` in `sase tui`, a manual retry, or a fresh free-form session), **six separate breaks** across `sase`, `sase-bob`, and `bob-cli` prevent the replacement run from owning the bead, leave the replacement unaware of the Bob return contract, and leave the Obsidian Agent Card permanently stuck on `Failed`—even after the replacement finishes the work, records `sase bead return`, and closes the bead.

However, **two parts of the naive framing should be adjusted before building**:

1. **Never auto-kill or auto-dismiss a live previous agent.** Directly answering the open question in the task notes: if the prior owner is still alive (running process, active monitor, pending human gate, queued launch, or open child epic), automatic re-claim must **fail closed and refuse/abort** with an actionable message naming the live owner and explicit human takeover/stop paths. Auto-killing violates `sase`'s `decisions:canceled-bead-stops-agents` policy, risks destroying uncommitted work or hijacked sessions, and turns accidental bead/plan references into live-agent assassinations.
2. **Make re-claim host-deterministic first, not prompt-obedience first.** Relying primarily on an LLM to notice a Bob bead and invoke a re-claim command is fragile, triggers false positives during read-only inspection, and happens too late to bind workspace/runner metadata before execution starts. Instead, make structured launch paths (`#coder:<plan>`, `sase bead work`, TUI retry/restart) deterministically bind and reassign dead-owner beads at launch time, make `sase-bob harvest` follow the verified `bead.assignee` and reopen recoverable failed runs in place via an explicit `bob agents update --origin dispatch --reclaim` flag, and provide `sase bob reclaim` as a guarded **Tier-2 fallback** for free-form prompts that bypass structured entry points.

**Recommended approach:** **Two-Tier Host-First In-Place Re-Claim + Assignee-Driven Harvest (Option D)** across three repositories, phased so same-host/same-project recovery lands cleanly first and cross-machine or cross-project handoff follows only where ownership and privacy contracts permit.

---

## 1. Anatomy of Today's Failure

### 1.1 The Observed Recovery Incident

A typical failure-and-recovery workflow (illustrated by the attached incident recording) unfolds as follows:

1. A Bob `#plan` task is dispatched to a project bead (say `task-4l`). The initial planner produces and archives an approved tale plan, then its run fails. The Obsidian Agent Card transitions to `Failed · <host> · run failed`.
2. To recover without redoing planning, the user launches a fresh coder session in `sase tui` via `#dev #coder:~/.sase/plans/202612/<plan>.md` on the same dispatch host.
3. The replacement coder runs for over an hour, reads the archived plan and bead, implements the work, and intends to record `sase bead return` and close the bead.
4. **Everything appears to work locally, yet the Bob lifecycle stays permanently broken**:
   - The replacement coder session has **no `Bead:` binding at all** (`agent_meta.json["bead_id"]` is unset).
   - Because the user prefixed `#dev` rather than the bead's own private project, the coder runs under a different project than the bead's project store.
   - While the replacement runs, Obsidian stays `Failed` (no `Running`, `Needs you`, or live status updates).
   - Even after the replacement finishes, records a `done` return, and closes `task-4l`, Obsidian **still stays `Failed`**.

### 1.2 Six Code-Verified Structural Gaps

Inspection across `sase`, `sase-core`, `sase-bob`, and `bob-cli` shows why recovery breaks at every boundary:

| # | Repository & Location | Structural Gap | Effect on Recovery |
|---|---|---|---|
| **1** | `sase/src/sase/macros/coder.md` (`L1–11`) vs. `sase/src/sase/main/_plan_propose_archive.py` (`L65–95`) & `sase-core/crates/sase_core/src/plan/validate.rs` (`L34–57`) | Archived plans **already stamp** `project:`, `bead:` (for tales), and `parent_bead:` (for epics/legends) in frontmatter. Yet `#coder:<plan>` is an 11-line plain-text macro that never parses frontmatter, never binds `agent_meta.json["bead_id"]` or `launch_bead_id`, and never updates `bead.assignee`. | Launching `#coder:<plan>` produces a completely unbound agent with no bead ownership and no finalizer bead awareness. |
| **2** | `sase/src/sase/axe/run_agent_runner_bead.py` (`L106–119`) | `claim_bead_for_agent_launch()` refuses any `in_progress` bead assigned to a different agent (`issue_is_in_progress_for_another_agent`) unless `force_reuse_prior_owner`, `session_owner`, or a recorded strand-escalation incident matches. It has **no general "prior owner is dead" takeover check**. | Even if a replacement launch passes `bead_id`, the runner rejects the claim because the failed prior agent left the bead `in_progress` with its own assignee. |
| **3** | `sase/src/sase/axe/run_agent_runner_bead.py` (`L22–40`), `sase/src/sase/agent/bead_stop/discovery.py` (`L66`), `sase/src/sase/agent/bead_cancel.py` (`L102`), `sase/src/sase/finalizers/commit_expectation_facts.py` (`L225–237`), `sase-bob/src/bob_sase/claim.py` | SASE turn-level bead binding, stop discovery, cancel propagation, and finalizer commit checks assume the bound bead lives in the launch workspace's own project store. `sase-bob` further enforces project match and exposure rules (`private_sources`, `public_store`, `gmail_private_required`). | Launching `#dev #coder:<private-project-plan>` cannot safely bind a private bead onto a public-store agent without risking metadata leakage and broken cancel/stop discovery. |
| **4** | `sase-bob/src/bob_sase/harvest.py` (`L3500–3512`, `L1878–1888`, `L2237–2246`) vs. `sase-bob/src/bob_sase/swarm_owner.py` (`L36–55`) | For `research` mode, `research_owner_name()` already lets `bead.assignee` override the originally recorded lead. For `direct` and `plan` modes, `_worker_agent_for()` ignores `bead.assignee` and looks up only `request.worker_agent or request.bead_id`. | Any recovery under a new agent name (manual `#coder`, TUI Retry `<bead>.r1`, or fresh session) is invisible to harvest. Even if the bead closes with a `done` return, harvest inspects the *dead original agent*, sees `verdict != "settled"`, and trips `TRIP_FALSE_REVIEW` instead of moving to `Review`. |
| **5** | `sase-bob/src/bob_sase/ledger/states.py` (`L95–108`) & `sase-bob/src/bob_sase/harvest.py` (`L183–185`, `L405–412`, `L3485–3497`) | `REQUEST_FLOW` maps `S.FAILED -> {REVIEW, REVIEW_THIN, DECLINED, DROPPED}`—there is **no edge back to `S.LAUNCHED`**. While `S.FAILED`, harvest skips live tracking unless the bead is *already closed* with a return, and `CORRECTABLE_REASONS` only allows `{no_return, run_failed, no_answer}` within 7 days (omitting `finalizer_failed`, `followup_failed`, `plan_rejected`, `plan_cancelled`, `plan_timed_out`, `epic_canceled`, `report_not_registered`). | Even `sase bead work <bob-bead>` or a new child epic running after a failure never returns the Agent Card to `Running`, `Needs you`, or `Epic · k/n`, and non-listed failure reasons can never recover to `Review`. |
| **6** | `bob-cli/src/native/agents/model.rs` (`L225–236`), `note.rs` (`L1035–1045`), `ownership.rs` (`L230–245`) & `sase-bob/src/bob_sase/claim.py` (`L1078–1158`) | `bob agents update` rejects any transition from a terminal state (`Failed`, `Unknown`, `Declined`, `Review`, `ReviewThin`, `Accepted`, `Dropped`) back to an active state (`Running`, `NeedsYou`, `Queued`) with `UpdateError::Regression` (`state_regression`). Meanwhile, `bob agents update --origin dispatch` pins writes to `dispatch_host`, and `sase bob claim` handles terminal runs by minting generation `N+1` + a **brand-new `bob` bead** rather than re-claiming the existing bead. | Even if `sase-bob` noticed the replacement agent, `bob-cli` refuses to move the existing Agent Note from `Failed` back to `Running`; and minting a new bead breaks existing plan frontmatter and `sase bead return <old-id>` steps. |

---

## 2. Critique of the Plan & Core Design Questions

### 2.1 Is This a Good Idea?

**Yes—the resilience goal is strongly justified.** Failure mid-way through a multi-stage Bob task (after research or plan approval, or during a long coding turn) is the exact moment when re-running the entire Bob task from scratch via Obsidian `Redo` is most wasteful. Making an existing Bob bead cleanly recoverable by a replacement agent closes the loop between `sase`'s bead/plan machinery and Obsidian's Agent Cards.

**However, treating this purely as an "agents automatically re-claim" prompt behavior is brittle.** An agent-only design suffers from four structural problems:

1. **Late binding:** By the time an LLM reads its prompt and runs a CLI command, the runner has already finished launch preparation (`agent_meta.json`, workspace/session metadata, bead-launch hooks, and closed-bead notices).
2. **False-positive hijacking:** Agents frequently read other beads or plans for reference, review, or comparison. A broad prompt rule saying *"automatically re-claim any Bob bead or plan you are asked about"* risks accidentally taking ownership of a bead that the user only wanted inspected or discussed.
3. **LLM non-determinism:** When the user runs `#coder:<plan>` or `sase bead work <id>`, the host already has deterministic structured inputs (`plan_file` frontmatter or `task_id`). Delegating deterministic bookkeeping to LLM compliance adds failure modes for zero benefit.
4. **Silent mismatch on cross-project launches:** As seen in the incident recording, users naturally type `#dev #coder:<plan>` without remembering which project originally created the plan. Only launch-time inspection of the plan's `project:` and `bead:` frontmatter can catch or handle that mismatch before the agent executes.

### 2.2 Answering the Open Question: Kill/Dismiss Live Previous Agent vs. Abort?

> *"We should kill/dismiss the previously assigned agent, if it is still alive? Or maybe we should just tell the agent to abort in this case?"*

**Verdict: Always refuse/abort when the previous owner is still alive. Never automatically kill or dismiss a live agent.**

This conclusion rests on five independent engineering and policy grounds:

1. **Governing SASE decision (`decisions:canceled-bead-stops-agents`):** SASE intentionally separates human-initiated stops from agent-initiated actions. Agent-side cancellation does not kill live peer processes because agents lack visibility into whether the user is actively interacting with, debugging, or hijacking that peer. Automatically killing a live owner during an automatic re-claim would invert that safety invariant.
2. **Existing `sase bead work` precedent:** `sase/src/sase/bead/cli_work_task.py` (`L422–432`) explicitly checks `live_former_delivery(...)` and returns `launch_state="already_running"` rather than killing a live owner. Destructive reuse of a dead/parked workspace already requires explicit confirmation or `--yes-to-all`.
3. **Data-loss and race hazards:** A "still alive" prior owner may be:
   - mid-finalizer or seconds away from committing work and recording `sase bead return`;
   - paused on a human `PlanApproval`, `EpicApproval`, or question gate that the user is about to answer;
   - running a live `sase monitor` verification pass or an active child epic (`<bead>.1`, `<bead>.2`, ...);
   - hijacked interactively by the user in another terminal.
   Auto-killing in any of these states destroys real work or creates split-brain writes on the same bead and Obsidian note.
4. **Blast radius of false positives:** Under a fail-closed abort rule, if an agent misinterprets a prompt and attempts to re-claim an active bead, the worst outcome is a clean refusal explaining who owns it. Under an auto-kill rule, one overeager prompt triggers fratricide of a live multi-hour run.
5. **Clear human escape hatch already exists:** When the user *genuinely* wants to replace a live or wedged agent, the human has explicit, intentional controls (`sase agent kill` / `sase agent restart`, `sase bead cancel`, or Obsidian's "Stop and log" card action), after which automatic re-claim sees a dead owner and proceeds safely. If desired later, an explicit human-only launch flag (e.g., `--takeover` on CLI launch—never invoked autonomously by an LLM) can combine stop + re-claim under explicit user intent.

**What counts as "alive" vs. "dead" for the prior owner?**

| Prior Owner State | Classification | Automatic Re-Claim Action |
|---|---|---|
| Active process (`running`, `waiting` on monitor/subagent, `queued`, pending `needs_you` gate) | **Alive** | **Refuse / Abort** with owner name, state, host, and human override instructions. |
| Active non-terminal child epic / phase worker under `parent_id == <bob-bead>` | **Alive** | **Refuse / Abort** (a child epic is actively delivering the Bob bead). |
| `failed`, `finalizer_failed`, `stopped`, `killed`, `lost`, `timeout`, `dismissed`, or `settled` with bead still open and no return | **Dead / Recoverable** | **Allow automatic in-place re-claim.** |
| Process status unreadable / RPC or store unavailable | **Indeterminate** | **Fail closed (Refuse / Abort)**—never assume dead when liveness cannot be verified. |

### 2.3 In-Place Re-Claim vs. Minting a New Generation & Bead

A tempting alternative is to reuse `sase bob claim`'s existing terminal-recovery path (`sase-bob/src/bob_sase/claim.py`), which creates generation `N+1` and mints a **new** `bob` bead superseding the old one, then updates the Bob task line in Obsidian.

**Why in-place re-claim of the existing `bob` bead is decisively better here:**

1. **Preserves plan & epic linkage:** Archived tale plans carry `bead: <id>` and prose steps referencing `sase bead return <id>`; epic plans carry `parent_bead: <id>`. Minting a new bead breaks every existing reference in the approved plan and forces the replacement agent to reconcile two bead IDs.
2. **Avoids the Mac vault write queue (`decisions:servers-queue-note-writes`):** Minting a new generation requires modifying the source task line's `sase` metadata block in the Bob vault (`decisions:task-owned-sase-blocks`), which routes through the Mac note-write queue and risks edit conflicts with the user's vault. Updating an existing Agent Note (`Agents/<bead_id>.md`) is a direct dispatch-owned note update with no task-line rewrite.
3. **Matches Bob's semantic boundary (`decisions:agent-log-keeps-earlier-runs`):** Minting a new generation + logging the old run is what **Obsidian `Redo`** does when the user asks to start a fresh attempt on a logged or reviewed card. Re-claiming an unlogged `Failed` bead is a **recovery continuation of the same generation**, not a fresh generation after review.
4. **Keeps the 1:1 `bead_id == Agent Note stem` invariant intact** across `dispatch.sqlite`, `Agents/<bead_id>.md`, and `sase bead` history.

---

## 3. Adjustments to the Requirements

Before committing to an implementation plan, six adjustments to the original task framing are justified and should be explicitly adopted:

| # | Original Framing / Implication | Recommended Adjustment | Rationale |
|---|---|---|---|
| **1** | Open question: auto-kill/dismiss live previous agent vs. abort | **Always abort/refuse when the prior owner (or a child epic) is alive.** Never auto-kill or auto-dismiss. | Preserves `decisions:canceled-bead-stops-agents`, prevents work loss on active/gated/hijacked runs, and bounds false-positive risk. |
| **2** | "Make it so agents automatically re-claim..." (implies agent-driven action) | **Two-tier design: host-deterministic binding first** (`#coder:<plan>`, `sase bead work`, TUI retry/restart + assignee-driven harvest), **plus `sase bob reclaim` CLI/skill as Tier-2 fallback** for free-form prompts. | Eliminates LLM non-determinism on structured launches, binds `agent_meta.json` before execution starts, and still covers free-form prompts like *"finish bead `task-4l`"*. |
| **3** | Implicitly silent on bead identity across retries | **Re-claim the existing `bob` bead and Agent Note in place** (do not mint generation `N+1` / a new bead). | Keeps archived plan `bead:`/`parent_bead:` fields and `sase bead return <id>` instructions valid and avoids touching the vault task line. |
| **4** | Unbounded recovery of any failed/old bead | **Restrict in-place re-claim to open beads in recoverable terminal states** (`failed`, `unknown`, `declined`) whose Agent Note is **not logged** (`logged_at` unset). Never reopen `accepted`, `dropped`, `review`, `review_thin`, or closed beads. | Preserves terminal immutability once a human has accepted, dropped, or logged a run, and prevents reopening completed work. |
| **5** | Unspecified behavior for cross-project launches (e.g., `#dev #coder:<private-plan>`) and cross-machine launches | **Phase 1 enforces same-host and same-project** (with `#coder` auto-detecting `project:` mismatch to warn/route, and hard fail-closed across private→public boundaries). Defer cross-machine host transfer and private-to-private `bead_project` binding to **Phase 2**. | Honors `decisions:machine-owns-agent-request` and prevents leaking private Bob bead metadata into public SASE stores or commit footers. |
| **6** | Scoped to Bob task beads only | **Split Bob-agnostic SASE primitives from Bob-specific bridge logic.** `#coder` frontmatter binding, dead-owner bead takeover, and TUI retry assignee handoff belong in `sase` for *all* task beads; ledger/card reopening and delivery-contract injection belong in `sase-bob` + `bob-cli`. | Avoids Bob-only special cases in `sase` core and makes non-Bob SASE plan/bead recovery equally resilient. |

---

## 4. Architectural Options Compared

Four candidate designs were evaluated against the `sase`, `sase-bob`, and `bob-cli` architectures and decision records:

| Dimension | Option A: Skill / CLI Only (`sase bob reclaim` invoked by LLM) | Option B: Mint New Generation & Bead (extend `sase bob claim`) | Option C: Pure Harvest Pull (harvest discovers replacement automatically) | **Option D (Recommended): Two-Tier Host-First + In-Place Re-Claim + Assignee-Driven Harvest** |
|---|---|---|---|---|
| **Structured launch (`#coder:<plan>`, `sase bead work`)** | Relies on LLM remembering to run CLI; `agent_meta.json` unbound at startup | Works only after LLM runs CLI; mints a new bead that breaks plan's `bead:` reference | Works only *if* launch already updated `bead.assignee` (`#coder` does not today) | **Deterministic at launch:** `#coder` reads `bead:`/`parent_bead:`/`project:`, checks liveness, binds turn & reassigns bead before Turn 1. |
| **Free-form prompt (*"finish task-4l"*)** | Covered if agent follows skill | Covered, but spawns a duplicate bead & queues vault edits | Invisible unless agent updates `bead.assignee` manually | **Covered via Tier-2 `sase bob reclaim`** CLI + compact skill rule, which binds turn, reassigns bead, and prints the Bob return contract. |
| **Obsidian Agent Card during recovery** | Stuck unless `bob-cli` also adds `--reclaim` | Creates a new note & edits vault task line via Mac queue | Updates only on harvest poll; still blocked by `bob-cli` `state_regression` | **Reopens in place** (`Failed -> Running -> Needs you / Epic -> Review`) via guarded `bob agents update --origin dispatch --reclaim`. |
| **Return contract fidelity (`sase bead return`, answer/mail/TODO rules)** | Good if CLI prints contract | Good, but targets a newly minted bead ID | **Weak:** `#coder` replacement never receives Bob's return/answer instructions | **Strong:** `#coder` & `sase bob reclaim` both inject the bead's Bob delivery/return contract when `task_type == "bob"`. |
| **`TRIP_FALSE_REVIEW` & state safety** | High risk if bypassing harvest checks | Safe, at high complexity cost | Preserves harvest checks if `worker` switches to `bead.assignee` | **Preserved:** harvest verifies the *new* verified assignee settled (`verdict == "settled"`) + closed bead with return before `Review`. |
| **Cross-repo footprint** | Medium (`sase-bob`, `bob-cli`) | High (vault queue, superseding, plan rewrite) | Medium (`sase-bob`, `bob-cli`)—still misses `#coder` & free-form | **Cleanly layered** across `bob-cli` (tiny), `sase` (general primitives), and `sase-bob` (harvest + `reclaim`). |

**Why Option D wins:** Options A, B, and C each leave at least one critical hole open—Option A leaves `#coder` non-deterministic and late-bound; Option B breaks existing approved plans and adds vault-queue fragility; Option C never teaches `#coder` to bind the bead or gives replacement agents the Bob return contract. Option D combines the strengths of A and C while keeping every repository faithful to its existing architectural boundaries.

---

## 5. Recommended Solution

### 5.1 Decision Flow & Closed Recovery Loop

**Figure 1 — Re-Claim Eligibility & Safety Gate**

```mermaid
---
title: "When should a new agent re-claim an existing Bob bead?"
accTitle: "Bob bead re-claim decision flow"
accDescr: "Four checks gate automatic re-claim of an existing Bob task bead: eligibility, prior agent liveness, host and privacy safety, and atomic in-place takeover."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 16
    wrappingWidth: 240
---
flowchart TD
  START["`**Target resolved**<br/>Bead ID or plan frontmatter`"]
  Q1{{"`**Bead recoverable?**`"}}
  Q2{{"`**Prior owner alive?**`"}}
  Q3{{"`**Same host & safe?**`"}}
  SKIP["`**Refuse re-claim**<br/>Closed, accepted, or logged`"]
  ABORT["`**Abort & warn**<br/>Never auto-kill live owner`"]
  GATE["`**Manual handoff**<br/>Wrong host or privacy cross`"]
  TAKE["`**Re-claim in place**<br/>Bind turn, reassign bead,<br/>reopen ledger & Bob note`"]
  START --> Q1
  Q1 -->|"No"| SKIP
  Q1 -->|"Open / failed"| Q2
  Q2 -->|"Yes (live)"| ABORT
  Q2 -->|"No (dead)"| Q3
  Q3 -->|"No"| GATE
  Q3 ==>|"Yes"| TAKE
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class Q1,Q2,Q3 decision
  class START,TAKE outcome
  class TAKE proposed
  class SKIP,ABORT,GATE risk
```

*Caption: Every automatic re-claim—whether triggered at launch time (`#coder`, `sase bead work`) or via the Tier-2 `sase bob reclaim` CLI—passes through three fail-closed gates before modifying bead assignment, dispatch ledger state, or the Obsidian Agent Note.*

**Figure 2 — Today's Broken Recovery vs. Recommended Closed Loop**

```mermaid
---
title: "Why does recovery stay stuck on Failed today, and how does re-claim close the loop?"
accTitle: "Today versus recommended Bob bead recovery loop"
accDescr: "Side-by-side comparison showing Today on the left where a manual coder run leaves the Obsidian Agent Card stuck on Failed, and Recommended on the right where host binding, assignee-driven harvest, and explicit Bob note reopen close the loop."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 16
    wrappingWidth: 260
---
flowchart TD
  subgraph REC["Recommended (closed loop)"]
    direction TB
    R_LAUNCH["`**#coder / work / reclaim**<br/>Reads bead:, binds turn`"]
    R_BEAD["`**Bob bead (task-4l)**<br/>Reassigned to new worker`"]
    R_HARV["`**sase-bob harvest**<br/>Tracks live assignee & epic`"]
    R_NOTE["`**Bob Agent Card**<br/>Reopens Running to Review`"]
    R_LAUNCH -.->|"reclaims dead owner"| R_BEAD
    R_BEAD ==>|"assignee + return"| R_HARV
    R_HARV -.->|"update --reclaim"| R_NOTE
  end
  subgraph TODAY["Today (broken recovery)"]
    direction TB
    T_LAUNCH["`**Manual #coder run**<br/>Unbound turn (no bead_id)`"]
    T_BEAD["`**Bob bead (task-4l)**<br/>Old assignee stays set`"]
    T_HARV["`**sase-bob harvest**<br/>Checks dead original agent`"]
    T_NOTE["`**Bob Agent Card**<br/>Stuck Failed (regression block)`"]
    T_LAUNCH -->|"reads plan only"| T_BEAD
    T_BEAD -->|"fixed worker lookup"| T_HARV
    T_HARV -->|"verdict != settled"| T_NOTE
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class T_LAUNCH,T_BEAD focus
  class T_HARV,T_NOTE risk
  class R_LAUNCH,R_BEAD,R_HARV,R_NOTE outcome
  class R_LAUNCH,R_HARV,R_NOTE proposed
  style TODAY fill:none,stroke:#C0392B
  style REC fill:none,stroke:#2E7D4F
```

*Caption: Left: today's recovery loop leaves the replacement turn unbound, keeps harvest pointed at the dead original agent, and hits `bob-cli`'s `state_regression` wall. Right: launch/CLI binding updates `bead.assignee`, harvest follows the verified new owner, and `bob agents update --origin dispatch --reclaim` reopens the existing Agent Card through `Running` to `Review`.*

---

### 5.2 Repository 1: `bob-cli` (Guarded In-Place Agent Note Reopen)

Keep `bob-cli`'s regression protection intact for all normal updates, and add a narrow, explicit reopen opt-in for dispatch-origin recovery:

1. **New flag on `bob agents update`: `--reclaim`** (legal **only** with `--origin dispatch`):
   - Extend `AgentState` in `bob-cli/src/native/agents/model.rs` with a helper:
     ```rust
     pub(crate) fn is_reclaimable(self) -> bool {
         matches!(self, Self::Failed | Self::Unknown | Self::Declined)
     }
     ```
   - In `bob-cli/src/native/agents/note.rs` (around `L1035–1055`):
     - When `request.reclaim` is false (default): keep the exact existing `UpdateError::Regression` error (`state_regression`, exit 2) for any `state_before.is_terminal() && !next.is_terminal()`.
     - When `request.reclaim` is true:
       - Require `--origin dispatch`; otherwise return `InvalidValue`.
       - Require `note.facts.logged_at.is_none()`; if already logged, refuse with a typed reason (`already_logged`)—logged runs are immutable history (`decisions:agent-log-keeps-earlier-runs`).
       - Allow `state_before.is_reclaimable() && next.is_active()` (specifically `Running`, `Queued`, or `NeedsYou`; also idempotent if `state_before` is already active and matching).
       - Still **forbid** reopening `Accepted`, `Dropped`, `Review`, or `ReviewThin` (returns `UpdateError::Regression`).
       - On a valid reclaim transition:
         - Clear terminal-only fields (`ended_at = None`, `host_outcome = None`, stale `reason = None` unless supplied, stale `review_summary`/`return_*` fields if any).
         - Update `state`, `state_since`, `observed_at`, `host`, `model`, and `launched_at` from the replacement run's facts.
         - Append a concise, idempotent timeline event (e.g., `reclaimed · <worker_agent>` via `--event`), preserving the prior failure entry in the note's timeline for full auditability.
2. **Preserve `require_note_owner` in Phase 1:** `bob-cli/src/native/agents/ownership.rs` (`L230–245`) continues enforcing `dispatch_host` ownership (`wrong_machine`) so two hosts cannot fight over the same Agent Note.
3. **Phase 2 hook (not required for Phase 1):** If cross-machine reclaim is added later, pair `--reclaim` with an explicit `--transfer-host` flag that rewrites `dispatch_host` under the vault lock only when `state_before.is_reclaimable()` and `logged_at.is_none()`.

---

### 5.3 Repository 2: `sase` & `sase-core` (Bob-Agnostic Plan Binding & Dead-Owner Takeover)

Keep `sase` completely agnostic of Obsidian or `sase-bob` internals; build clean, reusable bead-resilience primitives that benefit *all* SASE beads and give `sase-bob` reliable signals:

#### A. Launch-Time Plan Frontmatter Binding for `#coder:<plan>`
Today `sase/src/sase/macros/coder.md` is a static 11-line text expansion. Upgrade `#coder` (in `sase`'s prompt/macro launch pipeline where `#coder:<plan>` is resolved before runner launch) to inspect the archived plan's frontmatter (already stamped by `_plan_propose_archive.py`):

1. **Resolve target bead & project from plan frontmatter:**
   - Read `project:` (optional), `bead:` (tale plans), and `parent_bead:` / `bead_id:` (epic/legend plans).
   - If the launch already specified an explicit bead binding, respect it and do not overwrite it.
2. **Project & privacy check (Phase 1 fail-closed):**
   - Compare plan `project:` against the launch's target project.
   - If they differ:
     - **Do not silently bind a foreign bead into a different project's store** (which fails `resolve_sdd_store` today and risks leaking private beads into public projects).
     - Emit a clear launch-time diagnostic naming the mismatch (e.g., *"Plan `<plan>` belongs to project `<plan-project>` (bead `<id>`), but launch targeted `<launch-project>`. Re-run with `#<plan-project> #coder:<plan>` to re-claim bead `<id>`."*).
     - Optionally, in interactive `sase tui` / CLI launch confirmation, offer a one-key/auto-route prompt to switch the launch project to `<plan-project>` (only when the user explicitly confirms or opts in—never silently crossing a visibility boundary).
3. **Branch by plan tier:**
   - **Tale plan (`bead: <id>`):** Attach `bead_id = <id>` to the launch request (setting `agent_meta.json["bead_id"]` and `launch_bead_id`) so `claim_bead_for_agent_launch()` runs with dead-owner takeover enabled (see §5.3B).
   - **Epic / Legend plan (`parent_bead: <id>`):** Do **not** run an epic plan as a single flat `#coder` turn without warning—prefer routing/hinting `sase bead work <plan_file>` (which already instantiates the child epic `<id>.1` under `parent_id = <id>`). If the user explicitly runs `#coder` on a single-phase override, bind to `<id>` only when `<id>` has no open child epic already running.
4. **Surface bead delivery context in the prompt:**
   - When the bound bead exists and is open, inject a compact host notice telling the agent: *"This run is bound to bead `<id>` (re-claimed from prior dead owner `<old>`)."* If the bead has `task_type == "bob"`, include its Bob return contract reminder (or read from `task_type_fields` via the existing bead prompt renderer so the coder knows to run `sase bead return <id>` before closing, just like a native Bob launch).
   - If the bead is already `closed`, reuse the existing `closed_bead_launch_notice(issue)` (`run_agent_runner_bead.py:L221–236`) and do **not** reopen it.

#### B. General Dead-Owner Takeover in `claim_bead_for_agent_launch()`
Extend `sase/src/sase/axe/run_agent_runner_bead.py` (`L106–125`) with a clean, general **dead-owner takeover** check:

1. When `issue_is_in_progress_for_another_agent(current_issue, agent_name=claim_assignee)` is true:
   - Query SASE's agent liveness oracle (reusing the same liveness inspection used by `cli_work_task.py`'s `live_former_delivery` and `sase_bob`'s host completion lookup) for `current_issue.assignee`, plus check for any open child epic/phase beads with `parent_id == bead_id` that have a live assignee.
   - **If alive or indeterminate:** Fail closed! Raise a typed `BeadOwnerAliveError` naming `bead_id`, `current_issue.assignee`, its live state/gate/host, and human stop commands. For `#coder` or `sase bead work`, this aborts the launch cleanly before spending model tokens.
   - **If verifiably dead/terminal** (`failed`, `finalizer_failed`, `stopped`, `killed`, `lost`, `timeout`, `dismissed`, or `settled` while the bead remains open):
     - Allow `project.claim_for_agent_launch(bead_id, claim_assignee, ...)` to take ownership under `bead_store_write_lock(beads_dir)`.
     - Record an audit note on the bead: `RECLAIMED: <new_assignee> took over from dead owner <old_assignee> (<prior_outcome>)`.
     - Commit and publish the SDD bead claim synchronously before model execution (using the existing `commit_sdd_store_files` + `publish_bead_claim` path).
2. **Preserve TUI Retry (`R`) & `sase agent restart` continuity:**
   - Ensure retry launches (e.g., `<bead>.r1`) pass `bead_id` and run through the same dead-owner takeover path so `bead.assignee` updates from `<bead>` to `<bead>.r1` atomically on launch.
3. **Add an in-turn root-agent bind helper (`sase bead claim <id>` / internal API):**
   - For the Tier-2 fallback (`sase bob reclaim`) when a running root agent was launched unbound via a free-form prompt, provide a guarded host helper (refusing subagents, refusing already-bound turns pointing to a *different* open bead, checking prior-owner liveness) that atomically writes `agent_meta.json["bead_id"]` (plus `reclaimed_from` metadata) and executes the same locked `claim_bead_for_agent_launch` reassignment.

---

### 5.4 Repository 3: `sase-bob` (Assignee-Driven Harvest, Ledger Reopen, and `sase bob reclaim`)

#### A. Ledger State Machine (`sase-bob/src/bob_sase/ledger/states.py`)
Update `REQUEST_FLOW` to allow recoverable terminal generations to re-enter `S.LAUNCHED`:

```python
S.DECLINED: frozenset({S.LAUNCHED, S.DROPPED}),
S.FAILED: frozenset({S.LAUNCHED, S.REVIEW, S.REVIEW_THIN, S.DROPPED, S.DECLINED}),
```

- `S.ACCEPTED`, `S.DROPPED`, `S.REVIEW`, and `S.REVIEW_THIN` **never** transition back to `S.LAUNCHED`.
- Add a small ledger helper `reclaim_request(request_id, *, worker_agent, worker_run, reclaimed_at, reason)` using compare-and-set (`expected_state in {S.FAILED, S.DECLINED}`) that:
  - Moves state to `S.LAUNCHED`;
  - Updates `worker_agent` (and `lead_agent` if `mode == "research"` and the takeover agent is a single replacement owner or new planner), `worker_run`, and resets terminal-only fields (`ended_at`, `reason`, `bead_settled`) while incrementing a `reclaim_count` counter (or recording a ledger event row) for observability.

#### B. Assignee-Driven Harvest (`sase-bob/src/bob_sase/harvest.py`)
Generalize the pattern `swarm_owner.py` already proved for research swarms so **all** Bob modes (`direct`, `plan`, and `research`) follow a verified replacement owner:

1. **Resolve the active worker from `bead.assignee` with proof of binding:**
   - Replace `_worker_agent_for(request)`'s fixed `request.worker_agent or request.bead_id` with a helper `_verified_worker_for(request, bead)`:
     - Start with `recorded = request.worker_agent or request.bead_id`.
     - If `bead` is loaded and `bead.assignee` is non-empty and differs from `recorded`:
       - Look up `bead.assignee` in SASE and verify its `agent_meta.json` (or `launch_bead_id`) binds to `request.bead_id` (preventing accidental adoption of an unrelated agent whose name happened to be typed into `assignee`).
       - If verified, adopt `bead.assignee` as the active worker!
2. **Detect recovery even while `request.state in {S.FAILED, S.DECLINED}`:**
   - Today `harvest.py:L405–412` returns immediately on `S.FAILED` unless `bead` is already closed with a return.
   - Change the `S.FAILED` / `S.DECLINED` poll check (skipping only if `request.note_state == "dropped"`, `bead_id in self._logged`, or `request` is not the `current_request(request.anchor)`):
     - Read the bead record (`self.beads.bead(request.destination.key, bead_id)`).
     - **Case 1 — New live verified worker on `bead.assignee` (or a new open child epic with `parent_id == bead_id`):**
       - Call `ledger.reclaim_request(...)` (`S.FAILED -> S.LAUNCHED`).
       - Call `bob agents update --origin dispatch --reclaim --state running` (or `needs_you` if already at a gate) with the replacement run's facts (`host`, `model`, `launched_at`, `observed_at`) and `--event "reclaimed by <assignee>"`.
       - From this tick onward, the row is back in `S.LAUNCHED`, so **all existing `sase-bob` machinery resumes automatically**: live status updates (`live_updates.py`), `Needs you` gate surfacing, child-epic progress (`Epic · k/n`), and Obsidian `Stop and log` cancel propagation!
     - **Case 2 — Verified replacement worker already finished before the next harvest tick (fast recovery):**
       - If `bead.finished` and `bead.return_record is not None`, look up `host_completion` for the **verified replacement `bead.assignee`** (not the dead original agent!).
       - If that replacement's `completion.verdict == "settled"`:
         - Allow transition to `Review` / `ReviewThin` / `Declined` (writing the return fields to the Agent Note), updating `worker_agent` to the replacement.
         - **Keep `TRIP_FALSE_REVIEW` intact:** if *neither* the original agent nor any verified replacement assignee has `completion.verdict == "settled"`, harvest still trips/refuses rather than writing an unverified `Review`.
       - Widen `CORRECTABLE_REASONS` for **verified replacement completions** (when `bead.assignee != original_worker` or a newer `run_id` settled after `request.state_since`) to cover all recoverable failure reasons (`finalizer_failed`, `followup_failed`, `plan_rejected`, `plan_cancelled`, `plan_timed_out`, `epic_canceled`, `report_not_registered`, in addition to `no_return`, `run_failed`, `no_answer`), while keeping the tighter 7-day / 3-reason window only for same-run late-return corrections.

#### C. Tier-2 Fallback CLI & Skill: `sase bob reclaim`
For free-form prompts that bypass `#coder` and `sase bead work` (e.g., *"Look at Bob bead `task-4l`, finish what the failed agent started, and close it"* or *"Implement plan `202612/foo.md`"* without `#coder`), add a dedicated subcommand:

```bash
sase bob reclaim <bead-id | plan-ref> [-f json]
```

**What `sase bob reclaim` does (deterministically, inside host code):**
1. **Caller validation:** Require a root SASE agent (`SASE_AGENT_NAME`, artifacts dir, non-subagent). Refuse if `agent_meta.json["bead_id"]` is already bound to a *different* open bead (`already_bound`). Idempotent no-op returning the contract if already bound to `<bead-id>`.
2. **Target resolution:** Accept either a bead ID directly or a plan path/ref (reading `bead:` or `parent_bead:` from plan frontmatter). Verify `task_type == "bob"` (if non-Bob, exit cleanly with a message directing to `sase bead claim`).
3. **Ledger & Note eligibility:**
   - Look up `<bead-id>` in `dispatch.sqlite`.
   - Refuse if `logged_at` is set (`already_logged`), if note/ledger state is `accepted`/`dropped`/`review`/`review_thin`, if the bead is `closed`, or if the ledger row is not the anchor's current generation (`superseded`).
   - Check host ownership (`dispatch_host == current_host`); refuse with `wrong_machine` and actionable instructions if another host owns the note (Phase 1).
   - Check project/exposure boundary (same privacy checks as `sase-bob/src/bob_sase/claim.py`); refuse with `project_mismatch` or `exposure_refused` rather than binding a private bead to a public-store project.
4. **Prior-owner liveness gate (the core safety guarantee):**
   - Check both `request.worker_agent` (or research owner) AND current `bead.assignee`, plus any open child epics under `parent_id == <bead-id>`.
   - **If any is alive or indeterminate:** Return non-zero structured JSON:
     ```json
     {
       "status": "refused",
       "reason": "previous_agent_alive",
       "bead_id": "task-4l",
       "live_owner": "task-4l.plan",
       "live_state": "needs_you",
       "action": "ABORT. Do not modify or work this bead while the prior owner is alive. Tell the user to stop/dismiss the live owner or answer its pending gate first."
     }
     ```
5. **Atomic in-place takeover:**
   - Call `sase`'s turn-bead binder (updates `agent_meta.json["bead_id"]`, reassigns `bead.assignee` under store lock, writes `RECLAIMED:` bead note, publishes SDD claim).
   - Transition the `dispatch.sqlite` row `S.FAILED`/`S.DECLINED` -> `S.LAUNCHED` with the caller's `worker_agent` and `worker_run`.
   - Call `bob agents update --origin dispatch --reclaim --state running --event "reclaimed by <caller>"` so Obsidian flips to `Running` immediately (zero wait for the next harvest poll!).
6. **Return the full Bob delivery contract:**
   - Print the bead's Bob task brief, `agent_instructions`, mode delivery rules, and exact `sase bead return <id> ...` requirements (matching `sase bob claim` output), ensuring the replacement agent knows how to return the bead properly!

**Agent instruction footprint:** Keep the instruction concise (either a short section in `bob_claim/SKILL.md` or a lightweight rule in `sase-bob`'s memory): *"When asked in free-form prose to take over, finish, or implement a failed Bob task bead (or a plan whose frontmatter names a Bob bead) and your turn is not already bound to it, run `sase bob reclaim <target>` first. If it reports `previous_agent_alive`, abort immediately and report the live owner to the user."*

---

## 6. Edge-Case Matrix

| Scenario | Expected Behavior under Recommended Design |
|---|---|
| **Prior agent is still running / waiting on monitor / paused on human gate** | **Fail closed & abort.** Launch (`#coder`, `sase bead work`) or `sase bob reclaim` refuses with `previous_agent_alive`, names the owner and state, and never kills or dismisses it. |
| **Prior research swarm failed (e.g., `.final` or `.plan` died)** | Re-claim checks all live clan members (`research_owner_names` + active clan members). If all are dead, a replacement agent (or replacement planner/coder) takes over `bead.assignee`; harvest follows the verified new assignee and reopens the card. |
| **Plan is a multi-phase Epic plan (`parent_bead: <bob-bead>`)** | Launching `sase bead work <epic-plan>` creates child epic `<bob-bead>.1` with `parent_id = <bob-bead>`. Harvest detects the open child epic from `S.FAILED`, reopens the ledger to `S.LAUNCHED` and Agent Card to `Running` (`Epic · 0/N`), and tracks child progress through to return/close. `#coder` on an epic plan warns and suggests `sase bead work`. |
| **User launches `#dev #coder:<private-project-plan>` (cross-project mismatch)** | **Phase 1:** `#coder` reads `project:` from plan frontmatter, detects mismatch before execution, refuses unsafe cross-visibility binding (private bead -> public store), and tells the user the exact `#<plan-project> #coder:<plan>` command (or offers interactive reroute in TUI). **Phase 2 (optional):** allow same-visibility / private-to-private `bead_project` binding across `run_agent_runner_bead`, `bead_stop/discovery`, `bead_cancel`, and `commit_expectation_facts`. |
| **User launches replacement on Machine B while Machine A owns `dispatch_host`** | **Phase 1:** `sase bob reclaim` sees no local `dispatch.sqlite` row (or `bob agents update` returns `wrong_machine`) and fails closed with a clear message: *"Owned by `<host-a>`; run recovery on `<host-a>` or use Obsidian Redo."* **Phase 2 (optional):** `--transfer-host` on `bob agents update --reclaim` + ledger adoption row on Machine B + Machine A yielding gracefully on `wrong_machine`. |
| **Bead is already `closed`, or Agent Note is `accepted`, `dropped`, `review`, `review_thin`, or `logged_at` set** | **Refuse in-place re-claim.** Closed beads follow `closed_bead_launch_notice` without reopening; logged/accepted/dropped Bob tasks must start a fresh generation via Obsidian `Redo` or `/bob_claim`. |
| **Replacement agent itself fails too** | Ledger is back in `S.LAUNCHED` pointing to the replacement worker; harvest transitions normally back to `S.FAILED` with the replacement's failure reason and `ended_at`. A third replacement can re-claim again (`reclaim_count` increments). |
| **User clicks "Stop and log" in Obsidian after re-claim** | Because the ledger row is back in `S.LAUNCHED` with updated `worker_agent` and `bead.assignee`, `sase-bob`'s cancel loop (`cancel.py`) targets the *new* replacement worker automatically. |
| **Two replacement agents race to re-claim the same failed bead** | Serialized by `bead_store_write_lock(beads_dir)` in `sase` and SQLite CAS (`WHERE state IN ('failed', 'declined')`) in `sase-bob`. Winner binds and becomes live; loser immediately sees a live assignee and aborts cleanly. |
| **Agent reads a failed Bob bead or plan purely for research/comparison** | Structured `#coder` / `sase bead work` only trigger when the user explicitly invokes them. Free-form agents only call `sase bob reclaim` when explicitly asked to work/finish/implement the bead or plan—never during read-only inspection. |

---

## 7. Phased Rollout & Verification Plan

### Rollout Sequence (Zero-Break Dependency Order)

1. **Phase 1a — `bob-cli` (`--reclaim` on `bob agents update`):**
   - Add `AgentState::is_reclaimable()`, `--reclaim` CLI flag (dispatch-only), `logged_at` guard, terminal-field clearing, and timeline entry.
   - Unit + integration tests verifying: `failed`/`unknown`/`declined` -> `running` succeeds with `--reclaim` and still fails with `state_regression` without it; `accepted`/`dropped`/`review`/`review_thin`/logged notes always fail even with `--reclaim`.
2. **Phase 1b — `sase` (Plan binding + Dead-owner takeover):**
   - Upgrade `#coder:<plan>` launch resolution to parse `bead:`, `parent_bead:`, and `project:` frontmatter, warn/fail-closed on project mismatch, bind `bead_id`, and surface Bob return instructions when `task_type == "bob"`.
   - Extend `claim_bead_for_agent_launch()` with verified dead-owner takeover and `BeadOwnerAliveError` fail-closed refusal; ensure TUI Retry / `sase agent restart` reassigns `bead.assignee`; expose guarded `sase bead claim <id>` for root turns.
   - Unit + integration tests for live-owner refusal, dead-owner takeover, concurrent race under `bead_store_write_lock`, closed-bead non-reopen, and cross-project mismatch refusal.
3. **Phase 1c — `sase-bob` (Assignee-driven harvest + `sase bob reclaim`):**
   - Add `S.FAILED -> S.LAUNCHED` and `S.DECLINED -> S.LAUNCHED` in `ledger/states.py` + CAS `reclaim_request()`.
   - Update `harvest.py` to follow verified `bead.assignee` across all modes, detect live replacement workers and new child epics while `S.FAILED`, call `bob agents update --origin dispatch --reclaim`, and allow settled replacement completions to reach `Review` while preserving `TRIP_FALSE_REVIEW`.
   - Implement `sase bob reclaim <bead-id | plan-ref>` and update `bob_claim` skill/instructions with the concise Tier-2 fallback and abort-on-live-owner rule.
   - End-to-end tests reproducing the exact incident: failed `#plan` run -> `#coder:<plan>` recovery -> card moves `Failed -> Running -> Review` with return fields populated; plus failed run -> live owner still running -> replacement aborts cleanly without killing original.
4. **Phase 2 (Optional Follow-Up — Cross-Machine & Private Cross-Project):**
   - Only if needed after Phase 1 proves out in practice: add `--transfer-host` to `bob agents update --reclaim`, ledger adoption on the new host, and `bead_project` metadata in `sase` (`run_agent_runner_bead`, `bead_stop/discovery`, `bead_cancel`, `commit_expectation_facts`) strictly gated to same-visibility / private-to-private boundaries.

---

## References (Repository Paths & Decision Records)

- **`sase`:**
  - `src/sase/macros/coder.md` (`#coder` macro definition)
  - `src/sase/main/_plan_propose_archive.py` (stamps `project:`, `bead:`, `parent_bead:` on archived plans)
  - `src/sase/axe/run_agent_runner_bead.py` (`claim_bead_for_agent_launch`, `closed_bead_launch_notice`)
  - `src/sase/bead/cli_work_task.py` (`live_former_delivery`, `already_running` protection)
  - `src/sase/agent/bead_stop/discovery.py`, `src/sase/agent/bead_cancel.py`, `src/sase/finalizers/commit_expectation_facts.py`
  - Decisions: `decisions:run-links-to-its-bead`, `decisions:canceled-bead-stops-agents`, `decisions:live-bead-not-snapshot`, `decisions:goals-host-binds`
- **`sase-core`:**
  - `crates/sase_core/src/plan/validate.rs` (plan frontmatter schema: `bead`, `parent_bead`, `project`)
- **`sase-bob`:**
  - `src/bob_sase/ledger/states.py` (`REQUEST_FLOW`, `TERMINAL_STATES`)
  - `src/bob_sase/harvest.py` (`CORRECTABLE_REASONS`, `_worker_agent_for`, `_correction_due`, `TRIP_FALSE_REVIEW`)
  - `src/bob_sase/swarm_owner.py` (`research_owner_name`, assignee-wins precedent)
  - `src/bob_sase/claim.py` (`sase bob claim` guards, project/exposure checks)
- **`bob-cli`:**
  - `src/native/agents/model.rs` (`AgentState::is_terminal`, `takes_redo`)
  - `src/native/agents/note.rs` (`UpdateError::Regression`, terminal update guards)
  - `src/native/agents/ownership.rs` (`require_note_owner`, `dispatch_host` pinning)
  - Decisions: `decisions:agent-log-keeps-earlier-runs`, `decisions:machine-owns-agent-request`, `decisions:queued-claims-land-on-edited-tasks`, `decisions:review-is-read-from-the-agent`, `decisions:task-owned-sase-blocks`, `decisions:task-text-stays-live-on-its-bead`, `decisions:servers-queue-note-writes`, `decisions:task-card-agent-stage`
