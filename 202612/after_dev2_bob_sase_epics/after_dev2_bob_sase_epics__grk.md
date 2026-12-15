# After beads-2 (soon `dev-2`): launch the dispatch epic

**Verdict:** the next launch is **one** epic, the `#agent` dispatch loop. It has no
plan file and no bead today. After identity lands, rename the issue prefix to
`dev`, run the live pilot, then start a dispatch planner. Leave enforcement,
plan/research modes, and delight for later epics.

Snapshot: 2026-12-15. Identity epic `beads-2` is in progress (2 of 10 phases
closed: `extref-guard`, `bridge-skeleton`). Parallel epic `beads-1` is making
the `dev` stores public.

Primary sources (audited):

- `plan:202612/bob_sase_agent_identity.md` — approved identity epic; follow-up
  list at the end is the dispatch brief
- `research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md` — lead
  research; phases 2–5 of the program
- Live bead graph for `beads-1` and `beads-2`

This report is for Bryan (what the next epic does) and for the agent that
authors that epic plan.

## What beads-2 / `dev-2` is doing

`beads-2` is **epic 1 of the Bob → SASE loop**: named agents on Bob tasks. It
implements research phases 0 (ground) and 1 (identity). After it lands, Bryan
can bind any TUI `work` launch or research swarm with `#bob(<locator>)` and see
`[[agents/2026/<name>|🤖 <name>]]` plus a chip on the task line.

The issue prefix is currently `beads` (sidecar name). `sase bead doctor
--fix-issue-prefix` resets it to the project name `dev`, so this epic becomes
`dev-2`. Do that **after** identity closes, so in-flight phase IDs stay stable.

| Phase | Bead | Repo | Role for later epics |
| --- | --- | --- | --- |
| `extref-guard` | `beads-2.1` closed | sase | `bob:req:<digest12>` is safe to store |
| `agent-tags` | `beads-2.2` | bob-cli | `#agent` family reserved; `%a` ships |
| `agents-requests` | `beads-2.3` | bob-cli | Read-only JSON intake |
| `agent-note` | `beads-2.4` | bob-cli | Note species; dispatch states reserved |
| `agent-bind` | `beads-2.5` | bob-cli | Guarded claim (`--expect`) |
| `bridge-skeleton` | `beads-2.6` closed | bob-sase | Plugin repo exists |
| `bind-macro` | `beads-2.7` | bob-sase | Manual-launch bind + return block |
| `bridge-commands` | `beads-2.8` | bob-sase | `scan --dry-run`, manual `refresh` |
| `agent-chip` | `beads-2.9` | bob-plugins | Display-only chip |
| `rollout` | `beads-2.10` | chezmoi + dev | Install, fixture smoke, live-pilot list |

Identity's own exit is the **live-pilot checklist** in `rollout`: after the
bob-cli train and `bob plugins sync`, bind one TUI launch and one research
swarm on the live vault. That proof is the start line for dispatch.

## The program after identity

![What follows beads-2 once it becomes dev-2?](epic_sequence.png)

*Figure 1. Identity is the current epic. Dispatch is the next launch.
Enforcement, Bryan's real mix, and optional delight follow one at a time.
`beads-1` (public repos) runs in parallel and changes `public_ok` math for
`+dev`. (Mermaid CLI 12.0.0, PDF-mirroring config; 543 × 974 px, fit 91.7%.)*

After the prefix fix, expect:

| ID after rename | Program role | Status today |
| --- | --- | --- |
| `dev-1` (was `beads-1`) | Public `dev` repos | In progress, **parallel** |
| `dev-2` (was `beads-2`) | Identity | In progress |
| **`dev-3` (new)** | **Dispatch loop** | **No plan, no bead** |
| later | Enforcement, real mix, delight | Outlined only |

There is **no legend bead**. Research said to stop after any phase that is
already loved. A legend with `epic_count: 4` would launch four planners at
once. Author **one** dispatch epic after identity.

```mermaid
---
title: "What follows beads-2 once it becomes dev-2?"
---
flowchart TD
  subgraph NOW["In progress today"]
    B1["beads-1 → dev-1"]
    B2["beads-2 → dev-2"]
  end
  E2["Next launch: dispatch"]
  E3["Then: enforcement"]
  E4["Then: real mix"]
  E5["Optional: delight"]
  B2 ==> E2
  E2 --> E3
  E3 --> E4
  E4 -.-> E5
  B1 -.-> E2
```

## What the dispatch epic does

Bryan writes `#agent` on an open Bob task. A pinned bridge on **athena**
settles the request, drafts a `task(bob)` bead, **reuses identity's bind** as
the claim, and submits the **existing** TaskTriage Launch API. The worker's
name is the bead id. A routine harvests the run into the agent note. Bryan
still checks `[x]`.

![What does the dispatch epic do?](dispatch_loop.png)

*Figure 2. The bridge is the only process that talks to both sides. Vault
writes stay in bob. Launch admission stays in SASE. Bryan starts and finishes
in Obsidian. (Mermaid CLI 12.0.0; 826 × 624 px, fit 79.0%.)*

Approved identity plan, follow-up list (this is the dispatch scope):

- `#agent` → bridge routine on athena, pinned `agents.writer` (copy
  `gmail.writer` / `check_writer`), declared under `axe.routines`
- Settle rule: digest stable across two ticks ≥60 s apart (`%a` skips settle)
- Draft `task(bob)` bead keyed `bob:req:<digest12>`
- Bind reused as the guarded claim: `--expect` plus tag consumption
- Approve through `submit_task_launch_for_project`, with bridge-side caps
  (12/day, burst 5/tick, backpressure 8)
- `refresh` and harvest as a routine
- `bob` task type: `agent_creatable: false`, `triage.min_plus_ones: 0`,
  `body_template` carrying the return-block contract
- Managed `⚠️ AGENT:` refusal rows (Gmail route pattern)
- Claimed-digest dedupe, and withdraw / settle-first handling

**Follow the approved identity plan where it already chose:**

| Topic | Identity plan (follow this) | Research one-paragraph sketch |
| --- | --- | --- |
| Claim verb | Reuse `bob agents bind --expect` | New `bob agents claim` |
| Launch | Call `submit_task_launch_for_project` now | Also set core `launch: auto` |
| Manual bind | `#bob(<locator>)` macro | `%bob:` composer directive |
| Note stem, dispatched | `agents/<YYYY>/<bead-id>.md` | Same |
| Note stem, manual | `agents/<YYYY>/<agent-name>.md` | Bead-id only |
| Routing | Bridge `sase bob scan`; bob has zero SASE knowledge | Requests JSON carries route |

`launch: auto` in sase-core, the `return` field role, host-completion gating of
`review`, and the Agent Card belong to **enforcement** (the epic after
dispatch). Dispatch is useful without those core changes: prompt-level
`body_template` plus bridge-side caps.

Dispatched workers go through `sase bead work`, so they **miss** the `#bob`
macro. The `bob` type's `body_template` is how they get the snapshot and
return-block instructions. Harvest is the **routine**, not the macro.

## Frozen decisions (do not relitigate)

Identity already locked these, or deferred them here with the research
defaults. The dispatch planner should treat them as given.

| # | Decision | Owner |
| --- | --- | --- |
| 1 | Tag family `#agent` / `#agent_plan` / `#agent_research`; only `#agent` launches now | Identity |
| 2 | One repo `bobs-org/bob-sase` | Identity (`repo_public = yes`) |
| 3 | Writer host **athena**, pin `agents.writer`; others dry-run | Dispatch |
| 4 | Default size `medium` | Dispatch |
| 5 | Caps 12/day, burst 5, backpressure 8 | Dispatch (bridge); daily cap in core later |
| 6 | Agent notes under `agents/<YYYY>/` | Identity (adapted) |
| 7 | `public_ok` seed: bob-cli, bob-plugins, sase, sase-spotify, tailnet | Identity scan config |
| 8 | External ref `bob:req:<digest12>` | Dispatch (guard already landed) |
| 9 | Settle window two ticks ≥60 s | Dispatch |
| 10 | Re-tag + claimed-digest dedupe | Dispatch |
| 11 | Task type `bob`, uncreatable, `min_plus_ones: 0` | Dispatch |
| 12 | `%a` ships | Identity (`pct_a_sugar = yes`) |
| 13 | Bryan settles first | Dispatch |
| 14 | CLI nouns `bob agents` / `sase bob` | Identity |
| 15 | `task_launch` correlation spike | Dispatch |

Reviewer decisions already on `beads-2` that stay in force: `return_block =
yes`, `bind_raises_lane = yes`.

## Contracts identity must leave behind

Dispatch consumes these. If a field name drifts, the land agent of `beads-2`
should say so in the close note.

**`bob agents requests -f json`** (`schema_version: 1`): `locator`, `block_id`,
`digest`, `lane`, `blocked_reason`, `mode` (`agent | agent_plan |
agent_research | null`), `residence`, `parent_chain` (stem, aliases,
`sase_project`), `snapshot` (title, reqs, notes, images), `flags` (gmail,
recurring, `prj_line`), `agent_links`. Closed lanes omitted. Blocked listed
ineligible.

**`bob agents bind --task --agent --expect`:** one vault transaction; exit 3 on
digest mismatch; family tags consumed; link written; Work Log pickup; optional
lane raise.

**Agent note v1:** `origin: bind | dispatch`, `mode: direct | plan | research |
manual`. Identity writes `running`, `review`, `review_thin`, `declined`,
`failed`, `unknown`. Reserved for dispatch: `claimed`, `queued`, `held`,
`needs_you`. Chip already maps those reserved states to `◌ <word>` / `? asks
you`.

**`sase bob scan --dry-run -f json`:** route (🔒/🌐), mode, size (default
`medium`), snapshot title, refusal. Refusals: no route, public store outside
`public_ok`, Gmail, recurring, `^prj`, Blocked, `#agent_plan` /
`#agent_research`.

**`sase bob refresh`:** manual today; dispatch turns it into the harvest
routine.

**Macro vs routine:** `#bob(...)` harvests *manual* launches. Dispatch must
harvest *bead-work* launches itself.

## Launch readiness

![Can the dispatch epic launch after beads-2?](launch_readiness.png)

*Figure 3. Three gates: identity landed, live pilot green, prefix is `dev`.
Then launch one dispatch planner. (Mermaid CLI 12.0.0; 689 × 914 px, fit
94.7%.)*

### Ready when identity's land note can tick these

- All ten `beads-2.*` phases closed; land agent closed the epic
- bob-cli daily train that contains `bob agents *` is installed on athena
- `bob plugins sync` has the chip
- `sase bob scan --dry-run` classifies five fixture tasks correctly
- Live pilot: one TUI bind and one swarm bind show one named chip after one
  vault sync; plugins-off Markdown is clean
- `+bob-sase` is a registered SASE project (rollout lists this)
- Land agent filed or dismissed `PROPOSED FOLLOW-UP` notes (see gaps)

### Then, before `sase plan propose`

1. `sase bead doctor --fix-issue-prefix` so the new epic is `dev-3`
2. Launch **one** planner (example prompt at the end)
3. Planner writes an epic plan, validates, proposes
4. Bryan reviews `EpicApproval`; phases launch as usual

## Gaps that would stall dispatch

These are the holes. Close them in identity's land, in a short human step, or
in the dispatch plan itself.

### Process (close before proposing dispatch)

1. **No next-epic trigger.** Closing `beads-2` does not start a planner. Bryan
   (or a `sase run`) must launch it. Put the planner prompt in the land close
   note.
2. **No legend, and none should be created** for remaining work. Sequence
   epics; stop if identity-plus-manual-bind is already enough.
3. **Prefix still `beads`.** Rename after close, before the new epic bead.
4. **Live vault is out of scope for identity workers.** The pilot is Bryan's.
   Dispatch planning without that proof is guessing.

### Identity leftovers for the land agent

5. **`PROPOSED FOLLOW-UP` on `beads-2.6`:** re-record fake-bob fixtures against
   the real `bob agents` contract once `beads-2.3`–`2.5` ship. Natural owner:
   `beads-2.7`. If it is still open at land, it becomes a dispatch blocker
   (bridge tests against the wrong JSON).
6. **`PROPOSED FOLLOW-UP` on `beads-2.1`:** stale `sase_core_rs` in
   agent-opened sase checkouts (13 scoped tests fail on clean base); `sase
   validate` wants the public attachments sidecar. Host/tooling, but dispatch
   will open sase again.
7. **Decision records were carved out of identity** (bob-cli `decisions` web
   does not resolve from `dev`). Phases were told to propose `memory` tasks.
   Dispatch should cite whatever records actually exist, or file them.
8. **Truncated phase title** `beads-2.2` / "Reserve the" — hygiene for land.

### Decisions the dispatch planner must lock

9. **`public_ok` vs `beads-1`.** Seed omits `dev`; "dev follows its store's
   visibility." After `beads-1`, the beads sidecar is public, so `+dev` `#agent`
   tasks refuse unless `dev` is added to `public_ok` or dispatch stays on the
   seeded coding projects. Lock this in a plan `decisions:` entry.
10. **Held-chip reason text.** Identity renders `◌ held`. Research wants
    `◌ held · cap 12/12`. Decide whether dispatch adds a bob-plugins phase.
11. **`task_launch` correlation** (research Q15). Confirm what the existing
    submit path already persists before adding receipts.
12. **Caps vs runner slots.** Bridge enforces 12/day and burst 5. Core daily
    cap waits for enforcement. Say so in the plan so reviewers do not pull
    sase-core in.

### Coupling

13. **Three trains:** bob-cli (verbs), bob-plugins (chip), chezmoi (install +
    `agents.writer`). Dispatch on athena needs all three live.
14. **Optimistic `review`.** Identity's `return_block = yes` is prompt-level.
    Core `close.require_evidence` and host-completion gating are enforcement.
    Dispatch `review` can appear before a finalizer succeeds. The reliability
    table's "finalizer failure never shows review" is an **enforcement** exit
    criterion.
15. **No `bob` task type exists** in the live catalog (only bug, ci, feature,
    flake, memory). Dispatch creates it in bob-sase.

## Suggested dispatch phase graph (planner starts here)

This is a sketch. The planner owns the real graph and sizes.

| Sketch id | Repo | Job |
| --- | --- | --- |
| `task-type-bob` | bob-sase | Declare `bob` type, `body_template`, uncreatable |
| `writer-pin` | chezmoi | `agents.writer` on athena, copy `gmail.writer` |
| `settle-draft` | bob-sase | Two-tick settle; draft bead `bob:req:<digest12>` |
| `claim-approve` | bob-sase + bob-cli | Bind `--expect`; `submit_task_launch_for_project`; caps |
| `harvest-routine` | bob-sase | `axe.routines`; `refresh` + harvest |
| `refusals` | bob-cli | Managed `⚠️ AGENT:` rows |
| `dedupe-withdraw` | bob-sase | Claimed-digest ledger; Bryan-settles-first |
| `doctor-repair` | bob-sase | Stale open drafts → `superseded` after 1 h |
| `rollout` | chezmoi | Enable routine on athena; crash-injection tests |

Acceptance tests are the **reliability contract** in the lead research report
(crash after draft, crash after claim, double submit, digest race, restored
tag, two writers, public-store refusal). Integrity failures target zero.

## Scope fence (why the last two swarms were rejected)

Keep inside dispatch: intake, draft, claim, existing submit API, caps,
harvest, refusals, dedupe.

Leave for **enforcement:** sase-core `launch: auto`, triage-tick predicates
(kill switch, deps closed, daily cap), `return` field role,
`close.require_evidence`, `review` gated on host completion, Agent Card, redo
`derives-from`, review backpressure.

Leave for **real mix:** `#agent_plan` (first prove epic land closes the parent
task bead), `#agent_research` → existing `#ref` / research-highlights,
Delegate stage, Agents dash, personal areas behind private stores.

Leave for **delight:** answer gates via the Tailscale gateway, status-bar
counts, goal binding.

Also leave unbuilt (research "What not to build"): vault-writing agents,
auto-`[x]`, a new checkbox lane, GitHub-mirror reuse, type-level auto-launch,
live Obsidian polling, receipt/fencing services.

## Later epics, in one page

**Enforcement.** Move launch authority out of the bridge into a human-only
per-bead `launch: auto` field honored by `bead_task_triage`. Add the missing
deps-closed predicate (verified absent today). Require a return and evidence
at close. Publish `review` only after host completion. Ship the Agent Card on
Command Mode's bob-only chip rules.

**Real mix.** Research T3: 10 of 17 live `[/]` delegations were research
swarms. Identity already reserved the tags; scan already refuses them with
"supported in a later epic." Plan mode must verify that an epic's land closes
the parent `task(bob)` bead.

**Delight.** Optional. Status-bar `🤖 2 · ? 1 · ✓ 3`; card actions through the
gateway; goal binding once goals bind at spawn.

Pilot metrics after ~30 dispatched delegations (from the lead report):
accepted-on-first-return (below ~40% → better snapshots, fewer launches);
minutes tag-to-link; review minutes; evidence share; redo/declined share;
integrity failures (target zero). Review capacity is the binding constraint.

## Planner prompt (paste into `sase run`)

After identity is closed, the prefix is `dev`, and the live pilot is green:

```text
+dev Plan the next Bob→SASE epic: the #agent dispatch loop.

This is epic 2 of the loop (research phase 2). Identity already landed as
dev-2 (was beads-2), plan:202612/bob_sase_agent_identity.md. Read that plan
and research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md through
sase artifact read. Also read
research:202612/after_dev2_bob_sase_epics/after_dev2_bob_sase_epics__grk.md.

Write one epic plan. Reuse bob agents bind --expect as the claim. Approve
through submit_task_launch_for_project with bridge-side caps. Put harvest in
an athena axe routine pinned by agents.writer. Declare task type bob in
bob-sase.

Leave sase-core launch: auto, the return field role, the Agent Card,
#agent_plan, and #agent_research for later epics. Do not open a legend.
Lock public_ok for +dev now that the beads store may be public (beads-1).
```

## Sources and method

- Audited `sase artifact read` of the identity plan and the lead agent-loop
  report
- `sase bead read` / `list` / `search` / `doctor` on the `dev` store
- `sase bead task-type list` (no `bob` type yet)
- Identity plan follow-up section and deferred open questions
- Figures authored for this report, rendered with Mermaid CLI 12.0.0 under
  the PDF-mirroring config (`epic_sequence`, `dispatch_loop`,
  `launch_readiness` `.mmd`/`.svg`/`.png` beside this file)

Peer reports from this swarm were not read.
