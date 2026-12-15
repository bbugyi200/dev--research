# After beads-2: the next epics and launch readiness

Audience: Bryan, and the agent who plans the 2nd epic.
Scope: `beads-2` (soon `dev-2`) and the four loop epics behind it.

## TL;DR

`beads-2` is loop epic 1 (identity).
It names today's manual launches on their Bob tasks.
It does not auto-launch anything.

Four epics follow. Only the first of them needs a plan next.

- dev-3: dispatch loop (`#agent` auto-launch).
- dev-4: enforcement and generic launch.
- dev-5: Bryan's real mix (plan, research, Delegate, dash).
- dev-6: delight (card answers, status bar, goals).

`beads-2` leaves dev-3 unblocked but not turnkey.
Seven gaps need closing in the dev-3 plan.
The biggest three are the fixture drift, the missing writer host, and the live pilot gate.

## 1. What beads-2 does

Manual bind today, automation tomorrow.

```mermaid
---
title: "beads-2 in one line"
---
flowchart LR
    B["Bryan adds #bob(locator)"] --> P["pre-step: bob agents bind"]
    P --> A["agent runs"]
    A --> U["post-steps: bob agents update"]
    U --> C["chip on task link"]
```

What lands in `beads-2` (10 phases):

- Guard: `bob:` refs no longer collapse to one bug identity.
- Reserved tags: `#agent`, `#agent_plan`, `#agent_research`.
- Refusal: agents cannot file agent requests.
- Capture sugar: `%a` writes `#agent`.
- Read-only contract: `bob agents requests`.
- Agent notes: `agents/YYYY/stem.md` plus update, list, show.
- Bind: one guarded task-line write (link, lane, Work Log).
- Bridge repo: `bobs-org/bob-sase` plus `sase bob status` and `doctor`.
- Macro: `#bob(locator)` with fan-out rule and return block.
- Commands: `sase bob bind`, `refresh`, `scan --dry-run`.
- Display: chip plus glyph, zero subprocesses.
- Rollout: install, README, fixture smoke test, pilot list.

Two phases are done at time of writing: the scheme guard and the bridge skeleton.
The rest are in progress.

## 2. Roadmap after beads-2

```mermaid
---
title: "Loop epics in order"
---
flowchart TB
    B1["beads-1: make dev repos public"] --> B2["beads-2 = dev-2: identity (manual bind)"]
    B2 --> D3["dev-3: dispatch loop (#agent auto-launch)"]
    D3 --> D4["dev-4: enforcement + generic launch"]
    D4 --> D5["dev-5: real mix (plan, research, Delegate, dash)"]
    D5 --> D6["dev-6: delight (optional)"]
    B2 -.->|parallel track| B1
```

| Epic | Goal | State |
| --- | --- | --- |
| dev-3 dispatch | Tagged task launches itself | Planned next |
| dev-4 enforce | Returns required, card review | Deferred |
| dev-5 mix | Plan, research, Delegate, dash | Deferred |
| dev-6 delight | Card answers, counts, goals | Optional |

Detail per epic (from the approved plan and the lead report):

### dev-3: the dispatch loop

Bridge routine on one host reads settled `#agent` tasks.
It drafts a `task(bob)` bead keyed `bob:req:digest`.
It reuses bind as the guarded claim.
It approves through the existing submit path.
Caps bound it: 12 per day, burst breaker, backpressure at 8.
`refresh` becomes a routine.
Refusals render in place as managed rows.

### dev-4: enforcement and generic launch

Core `launch: auto` plus admission predicates.
Return field role plus `close.require_evidence`.
Review gated on host completion.
Agent Card as the review surface.
Redo generations and review backpressure.

### dev-5: Bryan's real mix

`#agent_plan` with land-close check.
`#agent_research` into the `#ref` flow.
Delegate stage and Agents dash.
Private areas behind private stores.

### dev-6: delight

Answer gates from the card.
Status-bar counts.
Goal binding once goals bind at spawn.

## 3. Rename note

`beads-2` becomes `dev-2`.
The four loop epics above become `dev-3` through `dev-6`.
A future planner should search both prefixes.
`beads-3` means the same slot as `dev-3`.

`beads-1` (make dev repos public) is a parallel track.
Do not confuse it with loop epic numbering.

## 4. Is dev-3 ready to plan?

Mostly yes, with seven known gaps.

| Need for dev-3 | beads-2 gives | Gap |
| --- | --- | --- |
| Stable request shape | requests JSON v1 | Fixtures may drift |
| Claim primitive | bind verb | Reuse needs settle |
| Writer host | No writer yet | Pick athena |
| Caps and holds | Dry-run only | Build in dev-3 |
| Privacy gate | Seed list only | Confirm after beads-1 |
| Live proof | Fixture test only | Bryan pilot first |
| Decision records | Deferred | Check need |

### Gap 1: fixture drift (largest)

The bridge was scaffolded before `bob agents` shipped.
Fixtures in `tests/fixtures/bob/*.json` follow the plan, not the real CLI.
Field names may differ.
The bead carries an explicit follow-up to re-record them.

Fix in dev-3 phase zero: run real `bob agents` against a fixture vault.
Reconcile `models.py` and `BOB_AGENTS_RELEASE`.
Do not build dispatch on guessed JSON.

### Gap 2: no writer host yet

The plan defers the bridge host and the `agents.writer` pin.
The lead report recommends athena (nightly already there, most launches there).
Until one host owns claims, two hosts could double-claim.

Fix: pin one writer in chezmoi config.
Other hosts dry-run.
`doctor` warns on violation.

### Gap 3: settle and dedupe are unwritten

`scan --dry-run` classifies but writes nothing.
The settle rule (stable digest across two ticks, 60 s apart) is prose only.
Claimed-digest dedupe (restored tags never relaunch) is prose only.

Fix: implement both before first auto-claim.
Without them, sync ghosts and undos can respawn work.

### Gap 4: caps and backpressure are deferred

Daily cap, burst breaker, and review backpressure live in dev-3.
`refresh` is manual in beads-2 and becomes a routine in dev-3.

Fix: ship caps with intake, not after.
Review is the binding constraint, not launch speed.

### Gap 5: privacy depends on beads-1

`public_ok` seeds coding projects.
Public stores fail closed.
But `beads-1` is still flipping dev sidecars public.

Fix: re-check store visibility at dev-3 plan time.
Confirm screenshots stay private.
Keep refusing Gmail, recurring, and `^prj` lines.

### Gap 6: live pilot is the entry gate

Rollout smoke-tests a fixture vault only.
Live checks (bind one TUI launch, bind one swarm, confirm chips after sync) stay with Bryan.

Fix: do not start auto-launch until the pilot list is signed off.
A broken chip with manual binds becomes a broken review queue with auto-launch.

### Gap 7: small leftovers

- Decision records for the link species and lane raise were deferred. Check if dev-3 needs them.
- Two `beads-2.1` notes flag stale `sase_core_rs` wheels and `sase validate` host state. They block green checks, not dispatch logic.
- `beads-2.2` renders as "Reserve the" in list views. Title text is truncated. Content is intact.

## 5. What the dev-3 planner should do first

1. Confirm the pilot list is done and chips render on one real task.
2. Re-record bridge fixtures against real `bob agents` output.
3. Pin the writer host and the `public_ok` seed after `beads-1`.
4. Specify settle, claim, approve, caps, dedupe, and withdraw in that order.
5. Keep `#agent_plan` and `#agent_research` refused until dev-5.
6. Add the reliability table as acceptance tests (crash after draft, crash after claim, double submit, unknown outcome, restored tag, closed-first).

```mermaid
---
title: "dev-3 entry gates"
---
sequenceDiagram
    participant B as beads-2
    participant Y as Bryan pilot
    participant P as dev-3 plan
    participant D as dispatch
    B->>Y: fixture loop works
    Y->>P: one TUI + one swarm chip seen
    P->>D: fixtures real, writer pinned, caps set
    D->>D: first auto-claim
```

## 6. Risks if gaps are skipped

- Drifted fixtures: dispatch parses fields that do not exist.
- No writer pin: two hosts claim the same task.
- No settle: half-typed tasks launch.
- No dedupe: an undo relaunches finished work.
- Caps late: 15 tags burn a day of review.
- Privacy unchecked: task text lands in a public bead store.
- Pilot skipped: automation hides a rendering bug instead of proving the loop.

## Sources

- Approved plan: `plan:202612/bob_sase_agent_identity.md` (follow-up epics section).
- Lead report: `research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md` (phases 0 to 5).
- Bead reads: `beads-2` plus phases `beads-2.1` through `beads-2.10`.
- Live checks: bead list (2 epics, 15 beads), plan frontmatter, `sase.yml` sidecar pins.
- Peer swarm reports for this question were not opened.
