# After beads-2 / dev-2: the Bob → SASE epic roadmap

*Independent cdx research · 2026-12-15 · Planning guidance, not launch approval.*

**The next epic should turn `#agent` into a safe, recoverable dispatch loop.** The sequence after that is evidence enforcement and review, then plan/research delegation, then optional conveniences. The direction is coherent, but the handoff is not yet launch-ready: epic 1 is still in progress, and the four successors are roadmap entries, not separately approved executable plans. This report supplies the missing contracts and acceptance gates for the next planner. [P1, B1]

**Naming:** “Epic 2” below means the second *Bob integration epic*. `beads-2`—soon `dev-2`—is **epic 1**. Do not assume the next epic's tracker ID will be `dev-3`; resolve the current IDs when planning.

![Five epics: identity, dispatch, enforcement, more modes, optional conveniences](after_dev_2_bob_epic_readiness__cdx_assets/roadmap.png)

*Figure 1. Each step adds a user-visible capability; arrows show the intended sequence, not existing bead dependencies. Dashed boxes are follow-on work. Source: the approved plan's “Follow-up epics.” [P1]*

## What each epic buys you

| Epic | What Bryan can do afterward | Scope and completion test |
| --- | --- | --- |
| **1 · Identity — current** | Launch manually with `#bob(note:block)` and see one named agent link and a status chip on the task. | Bob owns agent notes; the bridge supplies bind, refresh and read-only scan. A TUI launch and a research swarm each produce one link after sync. `#agent` is reserved, but does not dispatch yet. |
| **2 · Dispatch — next** | Add `#agent`; a pinned host picks up the task, launches its worker and returns the result to the note. | Intake, durable claim, `task(bob)`, bounded launch, refresh/harvest, refusal messages and withdrawal. Crash/replay yields one request bead and no duplicate worker. |
| **3 · Enforcement + review** | Trust a required return contract and review, accept or redo from an Agent Card. | Generic per-bead `launch: auto`, approval provenance, admission rules, typed return fields, evidence-required close, redo lineage. Invalid closes fail; failed finalizers never produce confident review. |
| **4 · Real work mix** | Delegate planning and research; use Delegate and Agents dashboard surfaces; opt personal areas into private stores. | `#agent_plan` follows approval through implementation; `#agent_research` follows the swarm lead through report delivery and the existing `#ref` flow. |
| **5 · Optional convenience** | Answer gates from the card, see status-bar counts and connect goals. | Gateway actions and goal integration need separate end-to-end proofs; neither blocks direct dispatch. |

This is the approved roadmap, with stronger epic-2 launch criteria recommended below. **Only Bryan settles the Bob task.** A worker return never automatically checks `[x]`. Preserve the ownership boundary: bob-cli writes vault bytes, bob-sase orchestrates through Bob verbs, SASE runs agents, and bob-plugins displays cached facts. [P1, R1]

## The handoff epic 1 must leave

Treat this as the lander's evidence bundle, then re-check it against the installed versions. A closed epic bead alone does not prove release or host deployment.

- **Contract recorded from real commands.** Capture `requests`, `bind`, `update`, `list` and `show` JSON from a fixture vault; make BobClient accept those exact envelopes and schema versions. The scaffold phase explicitly reports guessed envelopes and a placeholder `BOB_AGENTS_RELEASE = 0.10.0`. Re-recording those fixtures is existing follow-up work, not a hypothetical concern. [B2]
- **Integrated behavior demonstrated.** Run the actual SASE macro loader with the released bob-cli and bob-sase: valid/missing returns, one-link swarm binding, unchanged-byte replay, stale-digest refusal, preserved authored notes, and move/merge behavior. Keep temporary vaults separate from Bryan's vault. [P1]
- **Deployment identified.** Record exact bob-cli release and plugin revisions, supported schemas, host availability on athena/apollo/Mac, project registration and `status`/`doctor` output. Apply the normal release/install process; a source merge does not install the feature. [P1]
- **Human pilot completed or explicitly pending.** After the train ships and plugins sync, verify one TUI launch and one research swarm in the live UI. The current plan intentionally leaves this as Bryan's checklist. Planning can proceed while it is pending; enabling dispatch should wait. [P1]
- **Clean planning inputs.** Read the lander's integration notes and unresolved follow-ups; resolve renamed bead IDs and artifact references. Retain the already selected decisions: public bob-sase repo, return block, lane raise, and `%a` sugar—all approved “yes.” [B1]

At inspection, only the scheme-guard phase was closed; the other nine phases were in progress. The opened bob-sase default branch contained only its license (`b4741569`), so this report audits the **approved contracts**, not unpublished phase implementations. Re-open landed code before writing the executable epic. [B1]

## Eight gaps to close in the epic-2 plan

These are recommended contract decisions. They do not silently amend epic 1.

| Gap | Concrete resolution for the next planner |
| --- | --- |
| **1. Request identity is underspecified.** A task-block digest alone does not distinguish identical tasks; Bob's own link, lane and Work Log edits also change the block. | Keep separate values for the **exact block digest** used by `--expect`, **stable task identity**, and **request/generation identity** used for dedupe. Persist the original request fingerprint and full hash with the bead. Define hashing, collision handling, same-text tasks, missing block IDs, move/rename, route changes and restored tags. `bob:req:<digest12>` is a proposed key format, not a complete algorithm. Never treat a managed refusal-row edit as new human intent. |
| **2. Bind is not yet a pre-launch claim.** Epic 1's bind creates `state: running`, `origin: bind`, and uses a run key; dispatch has no real run yet. | Extend the Bob contract with a claim operation or explicit bind options that atomically create `claimed`, `origin: dispatch`, request/bead identity and the task link. Specify how a temporary claim identity attaches to the actual run without creating a second note or being rejected as an older run. Reuse the writer transaction; do not report “running” before observing the worker. |
| **3. Launch reuse is narrower than request dedupe.** Current SASE submission locks and reuses an **active launch process**. That is not proof a completed launcher has no live worker. | Persist/reconcile request → bead → launch process → worker/run correlation. Check the worker and known terminal attempts before submitting again. An ambiguous acknowledgement becomes `unknown`, with repair guidance; never blindly respawn. Reuse SASE's existing process and lease records before inventing a new service. [C1] |
| **4. Safety is split across epics.** Generic admission is deferred to epic 3, but epic 2 already launches automatically. | Give epic 2 a default-off switch, one pinned writer, serialized intake, dependency checks, durable daily budget, burst breaker and review backpressure. Put them immediately before submission and re-check task eligibility. Keep generic core policy in epic 3, with one explicit migration from bridge authority to triage authority; both must never launch the same request independently. |
| **5. Settle and tag semantics are incomplete.** The earlier report exempts `%a`, but the requests schema carries no trusted capture provenance. | Apply two equal observations at least 60 seconds apart to **all** requests initially. Skip that delay only after an authenticated provenance contract exists. Reject conflicting mode tags visibly. Start with bare `#agent`, default size `medium`; keep plan/research, Gmail, recurring, project lines and Blocked tasks refused. |
| **6. Terminal tasks disappear from intake.** After claim the tag is gone; closed tasks are not returned by the tagged scan. | Reconcile from the persistent claim/agent-note inventory as well as requests. Before launch, closed or withdrawn work cancels its draft; during a run, raise one stop gate instead of silently killing it. A manually deleted agent link stays deleted. Define moved/missing-task lookup and recovery after downtime. |
| **7. A returned turn is not completed work.** Epic 1 reads a response block; host completion and follow-up handoffs may happen later. | Bring **truthful publication** into epic 2: harvest host outcome and continuation state before `review`; pending questions/plans stay `needs_you`, failed finalization stays `failed`, unavailable evidence stays explicit. Keep generic return-field validation in epic 3. Delivery retries update the note and never rerun the model. [C2] |
| **8. Privacy and delivery need executable details.** A snapshot may contain image paths or private text; a vault may be offline. | Check the actual destination bead-store visibility and opt-in **before draft creation**, then re-check at launch. Copy no Gmail/transcluded content; upload screenshots privately and persist their references. Define size limits and offline image delivery through a Bob-owned verb. Persist pending delivery and expose age/error in doctor/status. Never put machine-local paths forward as portable evidence. |

**Recommended defaults to make the plan unambiguous:** athena is the writer; other hosts scan read-only. Start with 12 launches per writer-local calendar day across this bridge, and preserve counts across restart. More than five settled eligible new requests in a tick holds the entire batch for one human decision. Eight unreviewed `review`/`review_thin` notes pause intake; failures and open gates remain separately visible. Reserve budget for uncertain submissions until reconciliation. These are proposed interpretations of the roadmap's `12 / 5 / 8` defaults, not existing configuration behavior. [P1, R1]

## A small, executable next epic

![Dispatch ownership, ordering and recovery boundaries](after_dev_2_bob_epic_readiness__cdx_assets/dispatch.png)

*Figure 2. Proposed epic-2 protocol: persist the request, claim the Bob task, then launch. Every crash boundary must be recoverable from durable facts; uncertain launches are held for reconciliation. “Review” requires host completion, and settlement remains human. Based on [P1, R1, C1, C2].*

Use six dependency-ordered work packages. They are planning units, not newly created beads:

1. **Contract and launch spike — bob-sase + SASE adapters.** Consume the epic-1 evidence bundle; freeze schemas and prove correlation across launcher exit, worker execution, finalizers and handoffs. Record the exact fields/APIs to use.
2. **Claim and identity — bob-cli + bob-sase.** Implement the claim-state extension, durable dedupe, generation rules and managed refusal rows. Prove unchanged-byte replay and stale-write refusal before launching anything.
3. **Admission and dispatch — bob-sase + chezmoi.** Register `task(bob)` (`agent_creatable: false`, `triage.min_plus_ones: 0`), body-template return instructions, pinned-host routine under `axe.routines`, limits and existing submit API. Persist approval provenance. Prevent an ordinary TaskTriage gate racing the bridge's own submission.
4. **Reconcile and return — bob-sase + Bob verbs.** Recover every interrupted boundary, track real runs/gates, handle withdrawal, harvest evidence and retry delivery. Keep the worker prompt snapshot quoted and never macro-expanded.
5. **Fault suite — cross-repository fixtures.** Prove the cases below using the real JSON contract, a temporary bead store and fixture vault. No live-vault writes.
6. **Opt-in rollout — chezmoi + runbook.** Install matched versions, run a read-only scan, enable a small coding-project pilot, and document pause/recovery. Disabling intake must leave harvest/reconciliation running for work already accepted.

**Required before enabling dispatch:**

| Injected situation | Passing result |
| --- | --- |
| Crash after draft; after claim; before/after launch acknowledgement | Reuses the same request bead; at most one live worker; ambiguous launch is held. |
| Two identical task blocks; restored consumed tag; move/rename; refusal-row update | No identity collision, duplicate launch, wrong-task write or synthetic new request. |
| Edit/close task at claim or submit; delete link; settle mid-run | Stale write rejected; launch revalidated; no link resurrection or silent kill. |
| Two writers; restart at budget boundary; batch of six; eight waiting reviews | Only the pinned writer mutates; counters survive; holds are visible and explainable. |
| Public/unapproved or unresolved store; private image; offline vault | No premature disclosure; evidence remains recoverable; delivery retry launches no agent. |
| Missing/malformed return; finalizer failure; question/monitor successor; late older-run event | No false completed result and no state regression; correct current generation remains visible. |

The disable switch stops **new intake**, not accepted work. Rollback should preserve claimed records and evidence, explain every stranded claim, and continue read/refresh. Avoid destructive cleanup as a normal rollback strategy.

## Boundaries the later planners must retain

**Epic 3:** move launch authority once, with compatibility for existing manual agent notes and already accepted dispatches. Enforce return/evidence rules on every close path, including host completion and explicit no-evidence/declined cases. Card actions still call Bob verbs only. Redo needs a fresh generation linked `derives-from`; a restored tag is not redo. Review backpressure already exists in epic 2; epic 3 improves it rather than introducing it too late. [P1, R1]

**Epic 4:** plan approval is not task completion. Prove the original request follows the planning gate, approved plan, implementation and lander closure; test rejection and failure. Research follows the lead's durable report and existing highlights delivery, never every swarm member. These modes should reuse identity and return contracts, with no special second launch path. [P1]

**Epic 5:** re-check goal prerequisites at planning time. SASE's accepted `decisions:goals-host-binds` requires binding before spawn, but that decision is not evidence every launch path implements it. Do not automatically create or settle goals on Bryan's behalf. [C2]

After roughly 30 delegations, compare first-return acceptance, tag-to-link latency, review time, evidence completeness and redo/decline rate. Integrity failures target zero. If review is slower than today's manual loop, improve snapshots and review before raising caps. [R1]

## Evidence and limits

No current-swarm peer report or transcript was consulted. Shared inputs were read through audited SASE commands. No plan, runtime policy, live vault or bead status was changed. This is a readiness audit and planning brief; it cannot certify the future landed implementation.

- **[P1] Approved epic-1 plan:** `plan:202612/bob_sase_agent_identity.md`, especially the Bob JSON contracts, bind, rollout and “Follow-up epics.” [Read on GitHub](https://github.com/bbugyi200/dev--plans/blob/main/202612/bob_sase_agent_identity.md).
- **[R1] Prior lead research, 2026-12-14:** `research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md`, especially pickup protocol, reliability, phasing and defaults. This is shared prior research, not a report from the present swarm. [Read report](bob_sase_agent_loop/bob_sase_agent_loop__final.md).
- **[B1] Live tracker snapshot:** audited `sase bead read beads-2` plus `sase bead list --tier epic --status all --limit 0`, 2026-12-15. Only beads-1 and beads-2 appeared; no successor epic bead was found. [Epic page](https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/README.md). IDs/pages may change during renaming.
- **[B2] Integration evidence:** audited reads of beads-2.6, 2.8 and 2.10; beads-2.6 note 1 explicitly requests real fixture re-recording and release verification. [Scaffold phase](https://github.com/bbugyi200/dev--beads/blob/main/pages/beads-2/beads-2.6.md).
- **[C1] Independently inspected SASE checkout:** `5e1b281a63bcbc4a83a48e8b9486102c30352553`; [task launch](https://github.com/sase-org/sase/blob/5e1b281a63bcbc4a83a48e8b9486102c30352553/src/sase/bead/task_launch.py), [lease submission](https://github.com/sase-org/sase/blob/5e1b281a63bcbc4a83a48e8b9486102c30352553/src/sase/workspace_provider/lease.py), [worker identity](https://github.com/sase-org/sase/blob/5e1b281a63bcbc4a83a48e8b9486102c30352553/src/sase/bead/work_prompt.py). The submit helper dedupes active launcher processes; the full distributed crash contract remains to be proved.
- **[C2] Audited SASE decisions:** `decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion`, `decisions:goals-host-binds`; [agent status projection](https://github.com/sase-org/sase/blob/5e1b281a63bcbc4a83a48e8b9486102c30352553/src/sase/integrations/_agent_list_entry_status.py). A turn status alone does not establish the terminal outcome of an entire delegated request.
- **Figures:** Mermaid CLI 12.0.0, strict PDF-mirroring configuration; editable [roadmap source](after_dev_2_bob_epic_readiness__cdx_assets/roadmap.mmd) and [dispatch source](after_dev_2_bob_epic_readiness__cdx_assets/dispatch.mmd), with SVG/PNG siblings. Both PNGs were visually inspected: roadmap 348 × 870 px (100% PDF fit); dispatch 771 × 842 px (84.7% fit).
