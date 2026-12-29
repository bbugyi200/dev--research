[sase-bob](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/harvest.py) · 2026-12 · Public research edition

# Recovering an existing Bob task from a new worker or plan launch

**Decision for the proposed change.** Build automatic recovery for an explicit request to deliver an
orphaned Bob task. Give the new worker a fresh delivery attempt on the **same Bob request and same
task bead**. If someone still owns delivery, stop the duplicate launch and show how to continue the
existing work. Never kill, dismiss, cancel or interrupt the incumbent on the strength of a second
request.

The most important acceptance test is what happens _after the replacement closes the task_. In
isolated tests, I could make a valid-looking completion disappear, or make Bob show Review before
the replacement had settled, just by changing the first worker's verdict. Reassigning the bead alone
would ship both failure modes.

This is a point-in-time implementation proposal. The code links pin the revisions examined,
including SASE's
[pinned core revision](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/sase-core-revision.txt).
The proposed operations, fields and state changes are design suggestions.

## What the example establishes

In the supplied nine-second screen recording, the first view shows a Failed card with a run failure
and a planning recipe. The later view shows a separately launched coder in a different project, with
context referring to the originating task and an approved plan. In synthetic terms,
`+beta #coder:<approved-plan>` needs to deliver `alpha-42`. The task's owning store, the
implementation workspace and the machine dispatching the Bob request are three different identities.

That observation supports a cross-project test from day one. The clip cannot establish which plan
fields were present, whether the previous worker was still live or recoverable, whether the coder
ever returned the task, or the cause of the original failure. It does not justify killing anything.

## A small experiment that changes the design

I ran **13 existing bridge tests** covering late correction, planning swarms, child delivery and
recovery holds. All passed. I then ran **10 temporary characterization cases** with the same
[harvest harness](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/tests/test_harvest.py).
They used the checkouts' Python sources, a temporary SQLite ledger, fake agents, bead and note
stores, and injected host verdicts. No real worker was stopped or launched and no vault was changed.
These are observations of the mapper under controlled inputs, separate from an end-to-end
reproduction.

For each of an enforced direct task and an acknowledged plan with no child epic, start the original
worker with the bead's name. Set the host verdict below with no recovery and harvest without a
return. Assert Failed. Change only the in-progress assignee to `rescue`, mark that worker running,
and harvest. **All eight cards still showed Failed.** Close the fake bead with the fixture's
evidenced done return, seed the replacement verdict below, and harvest again.

| Original verdict when failure was recorded | Replacement at final harvest | Direct | Plan   | Desired after a verified transfer |
| ------------------------------------------ | ---------------------------- | ------ | ------ | --------------------------------- |
| Failed                                     | Running                      | Failed | Failed | Running or settling               |
| Failed                                     | Settled                      | Failed | Failed | Review                            |
| Settled without a return                   | Running                      | Review | Review | Running or settling               |
| Settled without a return                   | Settled                      | Review | Review | Review                            |

The selected host lookup still named the original worker. The fake return by itself proves no
transfer. The last column assumes the proposed authorization and attribution checks have succeeded.
The running row models the real interval between a bead close and host finalization.

For the other two cases, use the planning-swarm fixture with settled researchers and lead, a failed
planner and no recovery. Reassign to a seeded worker with matching bead metadata. Harvest while
running, then close with the same return and settle. Both stayed Failed while open. At the end
**`rescue` yielded Failed and `rescue.plan` yielded Review**. The name alone changed the mapping. A
replacement coder needs an explicit delivery role even if it has no planner suffix.

The existing test selection in `tests/test_harvest.py` was
`late_failed_card or planning_swarm_plan_gate_then_tale_delivery or planning_swarm_child_epic_progress_then_delegated_close or strand_recovery_hold_expires or finalizer_failure_is_never_held`
with pytest's `-k` option.

To repeat the matrix, use `_enforced(h)` or `h.to_launching(h.claim_plan(), acked=True)`,
`h.beads.set_status`, `h.host_completion.seed(..., recovery="none")`, `h.harvest()` and
`h.beads.close_done(..., return_record=DONE_RETURN)`. For the last pair use
`swarm.research("settled", cdx="settled")`, `swarm.planner("failed", recovery="none")`,
`h.agents.seed` with `_meta(..., bead_id=b)` and `swarm.harvest()`. Keep the original host verdict
fixed. Turn these into permanent regression tests with an authorized transfer and a negative control
where a bare assignee change grants nothing.

## Where recovery breaks today

### The launch path matters

The [work command](https://sase.sh/reference/work-units/bead-work/) already supports resuming tasks.
[Task work](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/bead/cli_work_task.py#L365-L494)
selects launches, rechecks former delivery, can clean up names, and preclaims with a host update
before spawning.
[Group ownership](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/bead/_cli_work_task_ownership.py#L39-L112)
distinguishes sessions and clan generations. Preserve selective relaunch of missing members in the
same clan. A new delivery owner requires a stronger test. A check added only at runner entry would
be too late to protect the preclaim or cleanup.

In contrast, the
[just-in-time runner](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/axe/run_agent_runner_bead.py#L67-L175)
checks the workspace store and rejects another in-progress assignee. It has a useful
[strand exception](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/axe/run_agent_runner_bead.py#L180-L223)
for an exact reserved or launched incident, predecessor, successor and bead. The
[lower-level launch mutation](https://github.com/sase-org/sase-core/blob/e83db1f5a12f062c96940c61e861e89cce5b8895/crates/sase_core/src/bead/mutation/claims.rs#L146-L207)
can replace an assignee. Waiting claims have
[different rules](https://github.com/sase-org/sase-core/blob/e83db1f5a12f062c96940c61e861e89cce5b8895/crates/sase_core/src/bead/mutation/claims.rs#L318-L348).
The bridge's
[fresh assignment](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/sase_api.py#L2036-L2055)
expects an open task or its own existing assignment. Relaxing any one guard globally would create
inconsistent ownership across these paths.

A task launch normally gets its binding from the
[rendered work prompt](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/bead/work_prompt.py#L75-L98).
The
[built-in coder macro](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/macros/coder.md#L1-L11)
asks to implement a displayed plan path. It supplies no claim.
[Ordinary successors](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/axe/run_agent_helpers_artifacts.py#L272-L305)
can inherit a binding, while a separate launch starts without that history. Standalone direct
approval
[looks up the tale's bead in the selected project](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/main/plan_direct_approval_placement.py#L143-L175)
and
[composes the prompt](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/main/plan_direct_approval_prompt.py#L25-L33).
With mocked project lookups, open and in-progress added the binding, a missing entry or closed
status omitted it, and an unavailable lookup retained the ID. That best-effort behavior is
insufficient authority for a cross-project transfer.

### Bob has its own idea of delivery

- The bridge
  [short-circuits failed requests](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/harvest.py#L385-L452)
  until a correctable return appears.
  [Late correction](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/harvest.py#L3456-L3509)
  is limited to the current request, at most seven days old, with a missing return, failed run or
  missing answer.
  [Failed ledger transitions](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/ledger/states.py#L49-L97)
  allow review, thin review, decline and drop. They provide no ordinary route back to running. A
  grace period helps during automatic recovery but cannot adopt a new worker.
- For direct and tale delivery the
  [worker lookup](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/harvest.py#L3497-L3509)
  prefers the recorded worker or bead name.
  [Generation matching](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/harvest.py#L3557-L3566)
  permits an absent recorded run or the same bead on a different run.
  [Host completion](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/agent/host_completion.py#L58-L143)
  resolves a name and then its session history. A recycled name, or even the right bead, cannot
  identify one particular attempt.
- Research
  [follows a recorded owner or assignee](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/swarm_owner.py#L35-L54),
  then
  [selects the mapping](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/harvest.py#L1103-L1118)
  via a
  [`.plan` suffix test](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/enforcement.py#L216-L231).
  [Planned research](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/harvest.py#L1949-L1988)
  uses the plan and child workflow. Ordinary research has separate report requirements. Switching
  those contracts accidentally would either strand valid work or waive required evidence.
- [Bob note updates](https://github.com/bobs-org/bob-cli/blob/78fd7e28dab5a62bf9d2ad770e5fa7989f56a6a5/src/native/agents/note.rs#L979-L1046)
  forbid terminal-to-active regression. For a dispatched note,
  [the request outranks the run key](https://github.com/bobs-org/bob-cli/blob/78fd7e28dab5a62bf9d2ad770e5fa7989f56a6a5/src/native/agents/note.rs#L1162-L1184),
  even when a writer omits a request. A new run string neither reactivates Failed nor protects the
  card from delayed updates for the same request.
  [Dispatch ownership](https://github.com/bobs-org/bob-cli/blob/78fd7e28dab5a62bf9d2ad770e5fa7989f56a6a5/src/native/agents/bind.rs#L406-L454)
  and the
  [locked update path](https://github.com/bobs-org/bob-cli/blob/78fd7e28dab5a62bf9d2ad770e5fa7989f56a6a5/src/native/agents/cli.rs#L1271-L1325)
  are the right boundary for a narrow exception.
- SASE
  [records the actor and run](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/bead/_project_mutations_return.py#L29-L77),
  but the bridge
  [projects only return content](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/sase_api.py#L510-L530).
  A
  [return is replaceable while open](https://github.com/sase-org/sase-core/blob/e83db1f5a12f062c96940c61e861e89cce5b8895/crates/sase_core/src/bead/mutation/return_record.rs#L27-L125).
  The
  [close gate](https://github.com/sase-org/sase-core/blob/e83db1f5a12f062c96940c61e861e89cce5b8895/crates/sase_core/src/bead/mutation/close_gate.rs#L26-L39)
  checks required return or answer facts. It cannot tell which delivery attempt satisfied them. A
  previous return must never silently satisfy a replacement's close.

## Requirement changes I would make

1. **Automate on work intent.** Recognize an explicit task-work launch or implementation of a
   uniquely bound, approved plan. Reading, quoting, researching, editing a plan, mentioning an ID or
   including it in a task body confers no ownership. For a plain-language assignment in an existing
   chat, teach the agent a single supported host action that takes a bead or plan before edits. The
   host validates the same conditions. Do not infer intent by searching prompt text.
2. **Refuse the newcomer if the prior delivery is live.** Return the existing session, gate,
   recovery or child to continue, with a reason. Exit a redundant launch before provider work. In an
   existing chat decline only the conflicting work. A human who really wants replacement can
   separately request a work-preserving stop, wait for settlement and retry. Canceling the bead
   would change the user's task disposition. Dismissing a name supplies no evidence that writes
   stopped.
3. **Separate retry from Run again.** Retry keeps the current request, anchor, bead, instructions,
   owner machine and delivery obligation. Preserve earlier evidence and timeline. A deliberate new
   run keeps its existing generation and Agent Log semantics. Never revive a dropped, accepted,
   canceled, superseded, logged, declined or already delivered generation through a plan reference.
4. **Make successful recovery visible during work and verifiable afterward.** Show the successor and
   current status on the same card, restore live task updates and cancellation, then require that
   delivery's return and settled host verdict. Keep the original failure in history. A late return
   by the original worker still goes through ordinary correction if no transfer occurred.
5. **Start narrower than every stranded task.** Cover confirmed failed delivery and
   settled-without-return on a current, unfinished, enforced Bob task, including a failed planner's
   approved single-agent plan. Also cover a stale active card if the underlying delivery provably
   failed before harvest. Leave approval, answer, privacy, publication, finalizer repair, and
   ambiguous historical cases with their existing recovery paths until individually supported. A
   Failed label alone is never authorization.

## How the host should decide

### Resolve the target before expansion or preclaim

| Input                                                                       | Proposed resolution                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Task work, TUI work/continue, or a top-level resolved `work_task_bead` call | Carry an explicit typed target into the common launch path. Cross-check any explicit assigned bead, session, and work target. Keep fresh assignment, same-session continuation and same-clan member repair idempotent.                                                                                                |
| Independent `#coder` launch, approval recovery or approved successor        | Capture the original typed plan argument before display formatting. Resolve the exact archived revision and approval history. Verify its linkage to the current Bob request and the proposed execution project. An approval is permission to implement that revision, independent of permission to replace its owner. |
| Tale with `bead`                                                            | Resolve its actual owner store. If the target is a Bob task, apply the recovery decision there. If it is a phase or another task, retain that workflow. Do not climb to a Bob ancestor to take it.                                                                                                                    |
| Epic or legend, with `parent_bead` or materialized `bead_id`                | Check the actual tree, existing launch and approval records. Resume the linked child through the existing plan-work machinery. If approved but unmaterialized, let the authorized planner or launcher create it once. Do not claim the parent for a phase worker.                                                     |
| Existing unbound turn explicitly asked to take over                         | Resolve as above. Allow a one-time host bind only for an eligible delivery turn. Reject helpers, researchers, lead/linker observers, another assigned bead, conflicting session, or a launch-only association belonging to a non-owner.                                                                               |
| No Bob relationship                                                         | Preserve ordinary launch semantics. If Bob delivery was requested but the target, approval, generation or store is missing, drifted, ambiguous or contradictory, stop and show the exact missing fact. Never silently launch an unbound replacement.                                                                  |

Use
[resolved worker calls](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/macro/_sase_block_models.py#L207-L216)
and the
[task tag](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/default_config.yml#L2749-L2765).
An explicit `%id(...,bead=...)` is a candidate binding subject to role checks. A launch association
used for
[cancellation](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/agent/launch_bead.py#L1-L18)
is insufficient. An explicit work action is also needed for a session that only discussed the task.

[Archive stamping](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/main/_plan_propose_archive.py#L54-L88)
prefers phase, then epic, then agent. It preserves explicit parents. Combine
[reference resolution](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/sdd/plan_refs.py#L135-L212),
[approval receipts and gate history](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/main/plan_direct_approval_recovery.py#L52-L168),
and
[multi-phase routing](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/bead/cli_work_from_plan.py#L103-L165).
Bind the approved content digest or committed revision to the sponsor and request when recording a
future approval. For old plans, require a unique equivalent link from history. A path, editable
frontmatter, or a copied plan alone is insufficient. Treat a lookup failure as unknown even on a
path where the
[coder recovery scan](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/main/plan_direct_approval_recovery.py#L289-L390)
can fall back to missing history. Preserve the existing refusal to relaunch a successful coder. If
implementation landed and only delivery failed, direct the recovery worker to verify and return the
existing work before considering any edits.

For `alpha-42` implemented in `+beta`, keep execution in beta and resolve read, claim, return,
close, finalization and cancellation against alpha through
[owner routing](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/bead/operation_context.py#L114-L180)
and the
[owning store](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/bead/changes/session.py#L219-L250).
Verify both the request's destination and the allowed execution context. Send only authorized task
context through the normal live read path. Never copy private task text into plan metadata or the
implementation repository. If the dispatch machine is offline or the target store cannot be verified
there, defer to that machine. Cross-project implementation does not require cross-machine takeover.

### Decide whether delivery is actually free

Use the shared Rust
[ownership reducer](https://github.com/sase-org/sase-core/blob/e83db1f5a12f062c96940c61e861e89cce5b8895/crates/sase_core/src/stranded_work/classify.rs#L145-L244)
and
[bead classification](https://github.com/sase-org/sase-core/blob/e83db1f5a12f062c96940c61e861e89cce5b8895/crates/sase_core/src/stranded_work/classify.rs#L393-L485)
with a fresh, complete inventory. Include session history, launch queue, pending creation, clan
generation, gates, monitors, successor receipts, finalizers, escalation reservations, recovery and
descendants. Reuse the discovery inputs behind the
[stop target scan](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/agent/bead_stop/targets.py#L115-L172).
A normal open bead can produce an empty cancellation scan by design. That result says nothing about
availability.

I exercised `sase_core_rs.stranded_work_reduce` with the installed 0.47.4 binding, an in-progress
candidate task, records available, and one failed agent ending at synthetic time 100. These are
reducer outputs, not an inventory or liveness test against a real host.

| Synthetic change                                                                              | Observed verdict                    | Proposed action                                     |
| --------------------------------------------------------------------------------------------- | ----------------------------------- | --------------------------------------------------- |
| At 219, then 220 with default grace                                                           | Settling, then stranded/failed      | Wait for settlement, then test all other conditions |
| At 1000, empty members and no completion failure                                              | Unknown/no records                  | Defer and repair discovery                          |
| Staged plan handoff, live pending gate, relaunch in flight, or recovery in flight, separately | Owned by the corresponding facility | Continue or wait there                              |
| Terminal workspace retention added to the failed member with the stale stage                  | Stranded/failed                     | Preserve and inspect retained work                  |
| In-progress child epic                                                                        | Delegated                           | Resume the child or its recovery                    |

A stranded verdict is necessary for an uncoordinated replacement of an in-progress worker. It is
insufficient on its own. Match the exact predecessor, failed reason, current request, task type,
dependency readiness and delivery contract. Recheck live processes and queued successors even when
the host has recorded a failure. Any unknown or remote gap blocks transfer. A truly fresh, unowned
request uses normal claim. A previous attempt reset to open still needs its history checked. A
legitimately reserved automatic successor consumes its own authorization through the same
serialization point. Never start a competing automatic recovery loop.

### Transfer ownership once, then release the worker

I would keep generic identity, ownership and conditional bead mutations in SASE and its pinned Rust
core. Put the Bob-specific eligibility, attempt history and note coordination in the bridge, called
through a host integration when the selected task type is Bob. Keep native note invariants in
bob-cli. Avoid teaching the runner how to read a vault.

Use an opaque **attempt ID** for each replacement, stable through that attempt's authorized
handoffs. Keep a separate current delivery session, run and role. A session may span turns, and two
attempts may reuse a name. Record expected predecessor, request ID, canonical store and bead,
approved plan revision if any, successor launch ID, delivery role, and any authorized child or clan
generation. Use host-issued identity bound to actual launch metadata. A model typing a matching name
or ID cannot authorize itself.

1. **Reserve on the dispatch machine.** Under a per-request coordinator, compare the current request
   and predecessor, record an idempotency key and a pending attempt with a unique active
   reservation. All contenders must consult it, including task preclaim, forced name reuse, approval
   recovery, plain runner, bridge sweep and strand escalation. Reserve before destructive cleanup or
   ownership change. Do not reuse a workspace containing unaccounted work.
2. **Recheck and commit conditionally.** Refresh the owner store and inventory under the transfer
   protocol. Block new predecessor launches while deciding. Under the store write lock verify the
   expected bead revision, status, assignee, attempt, return, cancellation state and child links.
   Have the core append a replayable conditional ownership change. On a conflict re-resolve
   everything. Never retry an unconditional assignee update against a different predecessor.
   Preserve the old return as history and exclude it from all current close predicates. Defer
   ambiguous existing returns, including ones awaiting publication or finalization.
3. **Publish and verify.** Checkpoint the ownership event and confirm authoritative visibility
   before launch. The
   [ordinary publish helper](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/bead/_sync_publication.py#L114-L144)
   can return a warning or skip. For a shared managed store keep a failed or indeterminate
   publication pending and retry. Use the appropriate durable local checkpoint for a single local
   store. A local lock plus eventual Git sync cannot elect a winner across disconnected machines.
4. **Bind and activate.** Store the same identity in launch and assigned metadata, the permitted
   session/child relationship, the bridge's current attempt and Bob's note. For an already running
   unbound worker use the
   [locked one-time bind](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/agent/bead_binding.py#L34-L122)
   after checking role and launch-only metadata. Ensure downstream hooks read that durable binding
   even when the original environment lacks it. Update or revalidate the live task, instructions and
   feedback before any edits. Release one provider start or acknowledge the existing turn only after
   all required writes agree.
5. **Recover interrupted transfers.** Persist each step in the owner ledger. A restart reconciles
   the same ID against the bead event, note receipt, binding and actual launch receipt before
   resuming. If nothing changed, release the reservation. After the ownership event, finish forward
   or leave the attempt visibly pending repair. Never restore a stale owner over a newer event or
   blindly spawn again after an uncertain launch. Recheck cancellation, drop and supersession before
   release. Use short local transactions and conditional writes across stores, without holding the
   vault lock over Git or provider operations.

### Make the return belong to the right attempt

**In SASE**, use the same expected attempt in ownership-changing updates, return, answer, manual and
automatic close, rollback, failure reopen, commit hooks, delayed host finalizers and delegated
rollup. Reject stale or missing actor provenance on a transferred task. Resolve permission from the
host's current delivery binding or an explicit, audited human repair. A distinct old session must
fail even if its display name matches. Protect the delivery slot as handoffs move between legitimate
members within one attempt. This is a concurrency guard within trusted host workflows. It cannot
revoke arbitrary file writes by an already-running process, another reason to refuse live
replacements.

**In the bridge**, add a dedicated conditional adoption operation, separate from
[fresh claims](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/claim.py#L1025-L1090)
and
[generic annotations](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/ledger/store.py#L1101-L1125).
Archive prior observations. For an eligible Failed request only, move it back to active tracking
through the committed attempt. For Launched, switch attempts atomically. Reject a stale harvest
write even if its expected state is still Launched. Invalidate cached lookups. Resolve the exact
session and attested descendants, include actor, run and attempt in projected return facts, and
choose the mapper by stored delivery role. Update
[live task propagation](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/live_updates.py#L702-L723),
[cancellation](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/cancel.py#L220-L261),
[card actions](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/reactions.py#L320-L350)
and
[logged run cleanup](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/logged_runs.py#L247-L284)
together. An invisible retry with the ledger still terminal loses these protections.

**In bob-cli**, add a dispatch-only, locked retry transition expecting the same anchor, bead,
request, owner machine, eligible prior state and prior attempt. Initialize the next attempt once.
Clear stale ending time, failure reason and run-specific result facts, retain history and
user-authored content, and record exactly one retry event across replays. Once upgraded, require a
matching attempt on every dispatch update to that card, even when the request matches. Older events
may contribute deduplicated history only. Preserve generic terminal regression rejection and
independent manual-bind ordering. Support a pending or queued indication until the actual launch is
confirmed.

**At delivery**, the successor reads the current bead and prior work, verifies what landed, and
supplies a fresh return on the original sponsor with summary, verification and evidence or an
explicit reason for none. Apply the existing
[enforced verdict rules](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/enforcement.py#L273-L315)
to the verified attempt. Running, waiting, missing history or finalizer failure must never yield
Review. Keep evidence-sensitive Review versus thin review, declined and question-specific answer
handling. Do not auto-convert partial work to done. A new failure remains recoverable under its own
identity.

For planning swarms the planner or its authorized delivery successor owns the task. Research
contributors, lead and linker retain their narrower roles. Preserve any required canonical report
and explicit snapshot checks. For an approved child epic, its designated land agent records the
sponsoring task's return **before** closing the child. Check the sponsor's own close and return
separately.
[Automatic parent closure](https://github.com/sase-org/sase-core/blob/e83db1f5a12f062c96940c61e861e89cce5b8895/crates/sase_core/src/bead/mutation/close_remove.rs#L751-L866)
is conditional. A child close alone cannot substitute for a sponsor return. Keep the
[normal lifecycle](https://sase.sh/reference/work-units/bead-lifecycles/) for other tasks and
separate linked run records.

## Cost, alternatives and delivery sequence

| Approach                                                                         | Benefit                                               | Why I would or would not ship it                                                                                          |
| -------------------------------------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Add a prompt instruction to claim or switch the assignee                         | Small change and useful operator guidance             | Misses prelaunch cleanup, leaves the wrong host verdict and cannot reactivate Failed.                                     |
| Follow the current assignee at harvest or extend the seven-day correction window | Helps some late results                               | Loses provenance on name reuse, does not protect returns and still misclassifies swarm roles.                             |
| Stop the incumbent automatically                                                 | Simple visible winner in the happy case               | Can interrupt valid work, leave continuations queued or erase access to retained changes. No proof of exclusive delivery. |
| Always use Run again                                                             | Good for a fresh request or irreconcilable history    | Breaks the requested continuity with the existing approved plan, sponsor and return.                                      |
| Conditional adoption on the owner machine                                        | Preserves intent and permits exact handoff and replay | Requires a coordinated core, host, bridge and native CLI change. Limit the first release to provable cases.               |

The extra schema and coordination work is justified by the false Review case. Avoid a
general-purpose distributed lease service or any timer that grants ownership. The existing dispatch
machine can serialize this small set of operations. If it is unavailable, show a retryable reason.

**Suggested sequence**

1. Add read-only diagnosis to all work and approved-plan entry points. Report the resolved sponsor,
   prior attempt, role, decision and human-readable reason, without leaking task content. Capture
   the ten characterization cases and a real temporary-store integration test. Measure how many
   historical requests have enough evidence for safe adoption.
2. Land the core event, versioned bindings and mutation guards with replay tests, then update the
   SASE core pin. Introduce the bridge attempt table, session-specific lookup, note compare-and-set
   and stale writer protections behind capability checks. Deploy readers before writers. Older
   participants must decline transfer. For legacy rows create a baseline only from a unique, proven
   request and predecessor. Preserve unsupported rows untouched.
3. Enable direct tasks and approved tales on one owning machine, including the cross-project case
   and an arbitrary coder name replacing a failed planner. Default to a dry diagnosis on any
   inconsistent state. Rehearse recovery after each durable write. Expand to other swarm, delegated
   and question cases only once the matching tests pass. Rollback disables new transfers while
   continuing to reconcile and enforce existing attempts.

**Release tests**

- Run `+beta #coder:<approved-plan>` against a failed `alpha-42`. Observe one active replacement on
  the original card, a live task edit reaching it, correct workspace commits, and a return and close
  in alpha. Hold host settlement after close. Review must wait, then appear exactly once with the
  replacement's evidence. Repeat with an old settled worker and a failed successor. Review must
  never appear.
- Race a direct task launch, the coder, a recovery incident and a queued handoff. At most one
  authorization and one provider start may win. Retry the winning request twice. Inject a crash
  after reservation, event, publication, bind, note update and launch acknowledgment. Reconcile
  without duplicate work or an active ghost card.
- Exercise live, waiting, paused, finalizing, unknown, remote, canceled, logged, superseded, blocked
  and delegated cases. Assert no signal, destructive cleanup, new assignment or improper close. Drop
  or cancel mid-transfer and after activation. Confirm the current worker is covered by normal
  cancellation and the card cannot be resurrected by a delayed retry.
- Replay an old return, close, host failure and same-request note update after transfer, including
  identical short names and missing IDs. Assert no current facts change. Try duplicate plan names,
  changed approval content, conflicting task IDs, a private destination, a plain mention, an
  unrelated helper and a launch-only researcher. Preserve ordinary non-Bob behavior.
- Repeat the matrix under the new protocol. Both replacement names must follow the same planning
  contract. Test a live child, a stranded child, missing sponsor return, missing canonical report,
  thin evidence and partial or declined outcomes. Verify an eight-day-old failure with intact proof
  separately from ordinary late correction. Its age alone must neither authorize nor block a
  requested recovery.

## Recommended solution

Implement **one host-authorized retry of the existing Bob delivery** for each explicit work request
that can prove abandonment. Resolve the original sponsor before launch, keep the same request and
bead, give the replacement a distinct attempt, and require its own verified return and settled host
result. Start with task work and approved single-agent plans, including the cross-project coder
case. If delivery is live, delegated, or uncertain, stop the duplicate and direct the user to the
existing work. The decisive success criterion is that Bob shows the right worker while it runs and
accepts exactly that worker's delivery afterward.

Related reading · [Agent Log and prior runs](../obsidian_agent_log/obsidian_agent_log.md) ·
[All topics](../public_repositories.md)
