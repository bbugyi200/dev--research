[sase-bob](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L1139) · 2026-12 · Public research edition

# When a phase restarts, the task should still tell the truth

**Build the fix. Keep one card for the work the user handed off.** A phase
can fail, restart, finish and unblock another phase while the same request is
still in progress. A red cross on the task says the whole job stopped. That
is also permission, in several places today, to start over.

The useful question is **“What needs my attention now?”** A failed attempt
belongs in History. A phase that needs intervention belongs on the card. A
newer verified observation of the same work should always be able to reach
the note, even if the bridge or the reader restarted in between.

## What the evidence establishes

The two task images show a completed phase inside an epic with running and
waiting siblings, and a task-level chip reporting “Failed · phase failed”.
The highlighted rows refer to different levels of the same work. Neither
image identifies the failing attempt, proves how a retry was started, or
establishes the order of the two hosts' observations. The following replay
establishes an independent way to produce that disagreement. All examples
below are synthetic.

### How one poll freezes the answer

I exercised the real bridge reducer with the repository's
[harvest harness](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/tests/test_harvest.py#L142),
a temporary SQLite ledger and fake host, vault, notifier and bead store. I
closed and reconnected the ledger after the failure window. Each column
below has the same subsequent observations. The difference is whether
harvest saw an isolated failure, and what it did with it.

| Host evidence over time | Poll misses failure | Poll sees failure | Add only the failure reason to late correction | Keep confirmed recovery active |
| --- | --- | --- | --- | --- |
| Phase 4 runs, phase 8 and land wait | Running | Running | Running | Running |
| Phase 4 fails, recovery pending | — | **Failed** | **Failed** | Queued |
| Phase 4 runs again | Running | Failed | Failed | Running |
| Phase 4 closes done, 8 runs | Running 1/2 | Failed 0/2 | Failed 0/2 | Running 1/2 |
| Phase 8 asks a question | Needs you | Failed | Failed | Needs you |
| Both phases and epic close done, land settles, sponsor closes done with return and evidence | Review 2/2 | **Failed 0/2** | Review 2/2 | Review 2/2 |
| Failure notices | 0 | 1 | 1 | 0 |

**Method and limits.** In the plan fixture I varied missed failure, observed
failure, pending recovery and a live sibling. The missed tick is a control
with no failure sample. Both observed failures, with and without recovery
pending, shrank the forecast from four names to zero. A sibling already
running on the failure tick also avoided the trap. In a second experiment I
used the [planner-owned research fixture](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/tests/test_harvest.py#L2457)
with a linker, a settled planner and the same two-phase child. It reproduced
the stuck column with pending recovery. For the two right columns I changed
only the in-memory reason set or the recovery predicate for that tick. The
last column proves the value of deferring terminality for this sequence.
Other kinds of restart may have no such signal. The fake vault
doesn't exercise real Markdown writes, Git sync, or Obsidian.

To reproduce, extend
[`test_open_plan_epic_phase_failure_is_reported`](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/tests/test_harvest.py#L2114).
Use `_seed_plan_phase` twice with IDs 4 and 8. Seed the waiting records as
`unknown, waiting=True`, the failed record with a current `ended_at`, and
advance the fake clock one minute per harvest. Finish with `DONE_RETURN`.
Assert note state, progress, `agents_to_follow`, gate availability, alerts
and no launches after **each** step. A test that asserts only the last row
would ship the third column.

### Where the state gets stuck

| Layer | Behavior I found | Design consequence |
| --- | --- | --- |
| SASE | [Batched observation](https://github.com/sase-org/sase/blob/3bf7d2135be99fee8db8ed33f0c2ad34ce8f9462/src/sase/agent/host_completion.py#L85) resolves sessions and clans. [The verdict adapter](https://github.com/sase-org/sase/blob/3bf7d2135be99fee8db8ed33f0c2ad34ce8f9462/src/sase/agent/_host_completion_verdict.py#L21) adds strand recovery for settled or failed sessions. | Missing data is inconclusive. The recovery field does not cover every manual retry, reboot, held handoff or automatic relaunch. |
| Bridge | [Plan aggregation](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L1504) considers open phase workers and land, retains questions, then prefers live work. If none is live, one failed worker can fail the request. [Planning swarms use this path too.](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L1943) | Moving the live check earlier won't fix the incident. It is already ahead of failure. The next tick has to be able to revise the answer. |
| Bridge persistence | The [30-minute hold](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L2614) recognizes only “ended without a return” and “run failed”. The [seven-day exception](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L3464) also covers “no answer”, still excluding phase and land failures. [Selection](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L3855), [early return checks](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L399), [plan writes](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L1865) and [legal transitions](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/ledger/states.py#L84) all matter. | A longer timer leaves later restarts stranded. Reasons are display text and a poor way to encode policy. |
| Bob | [The writer](https://github.com/bobs-org/bob-cli/blob/34d1ae7c62473d23bab4d82a214a1f422655b6f3/src/native/agents/note.rs#L863) rejects terminal-to-active transitions. For dispatch notes the request orders generations. The [bridge supplies the request as both run and request](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/bob_client.py#L742). | A retried phase does not get a new Bob generation. A generic “allow regressions” flag would also admit stale writes. Existing failed notes need a guarded repair. |
| Readers | [Chip logic](https://github.com/bobs-org/bob-plugins/blob/be050e8f8625238ddbeb17fcc3b725edee4efb88/plugins/bob-ledger-tools/src/142m-agent-chips.js#L495) ages running observations only. [Task agents](https://github.com/bobs-org/bob-plugins/blob/be050e8f8625238ddbeb17fcc3b725edee4efb88/plugins/bob-ledger-tools/src/142t-task-agents.js#L113) treat Failed as over. | A stale failure affects attention, permission to run again and the risk of duplicate work. A cosmetic chip change misses every other consumer. |

I ran the pure plugin models in Node against synthetic dispatch frontmatter
at revision `be050e8f` (the local upstream snapshot). With actions enabled,
a single Failed row at minutes 1 and 31 allowed **Request changes**, **Drop**
and **Run again**. Queued and Needs you both blocked Run again. Running at
25 minutes showed epic progress, at 26 minutes it showed Checking. The older
working tree used three minutes. Target the upstream 25-minute rule with the
[600-second bridge heartbeat](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/default_config.yml#L36).
This leaves room for one missed heartbeat on a quiet run.

## What I would change in the brief

1. **Make convergence the requirement.** Once the owner can read complete
   evidence, the same facts must yield the same current card regardless of
   which transient failures a previous poll saw. History may differ. Start
   with dispatch-owned plans and planning swarms, including already stuck
   notes. Add direct and publication-only cases against their own tests.
2. **Separate recovery from another request.** An automatic or manual retry
   of the same phase keeps the task link, request, note, sponsor, pickup and
   budget. Request changes and Run again deliberately create new work.
   Reopening Obsidian, restarting the bridge, and rebooting the execution
   host are three different events. None is consent to launch.
3. **Show genuine trouble early.** Suppressing all failures until the parent
   closes would make an abandoned open epic look healthy forever. Show a
   stopped phase and the next useful action. Keep finalizer failures and
   incomplete delivery visible. Preserve operator control over cancellation.
4. **Include the other readers.** Verify the task-link robot, Task Card,
   Agents Dash, walk, counts, waits, edit indicators, and an already open
   Agent Card. Defer a restart button, a new dashboard, note relocation and
   any redesign of storage or scheduling. Manual binds keep their existing
   exact-run rules until SASE can attest a successor.

There are useful precedents. [GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/variables)
keeps a run ID stable across reruns and identifies attempts separately.
[Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/#terminal-job-conditions)
distinguish an intermediate failure condition from a terminal job result.
The lesson here is to keep the identity and the level of each observation
explicit. Bob needs neither another scheduler nor a record of every poll.

## Design the experience around the next decision

### The task line

Use the existing chip footprint, machine treatment and six-word budget.
The first glyph and status answer the question even when the right edge is
clipped. These are proposed examples with an invented machine name.

| What is known | Task chip | What the card adds |
| --- | --- | --- |
| Two siblings working after another phase closed | **● blue · Epic · 4/13** | “Phase 4 finished. Two phases are running.” |
| A retry is confirmed, no worker is live | **↻ Retrying · blue · 4/13** | “SASE is retrying phase 5. No action needed.” |
| One retry is pending, a sibling is working | **● blue · Epic · 4/13** | “Phase 5 is retrying. Phase 8 is running.” |
| An earlier failure remains unresolved while siblings run | **● blue · Epic · 4/13** | “Phase 5 stopped. Other work continues.” Keep a small warning beside that row. |
| Host evidence is stale | **◌ Checking blue · seen 26m ago** | Last confirmed state, time and progress, with no claim that a retry is happening |
| Intervention required | **? Needs you · blue · Phase 5** | “Phase 5 stopped. Inspect it in SASE.” No gate answer button without a real gate. |
| One verified question | **? Needs you · blue** | Question and answer action for that notification only |
| Irrecoverable or confirmed delivery failure | **✕ Failed · blue · land agent** | Cause, last progress and safe next action |
| Delivery proved | **✓ Review · blue · 2** | Return, check, two evidence items and recovery history |

Keep the existing colored machine name, neutral text and compact leading
symbol. Use an outlined circular arrow for an attested retry and a dashed
ring for Checking. Reserve red for confirmed failures, the accent for a
human decision and green for review. Keep the machine and status aligned
through changes with tabular digits. Omit the count before truncating the
verb, respect the existing task-edit pencil budget, and put full details
in the accessible label and card. On mobile omit the machine if unknown.
Keep the robot's box fixed and reuse the pending pip for retries. No spin,
pulsing, toast on success or new glyph appended to every healthy task.

### The open card and plain note

A recovered run should feel ordinary again. Keep one subdued explanation
above the fold for the first confirmed recovery. Let History hold the rest.

```text
Build the weekly digest                          ● Running
Plan · blue                                   seen 1m ago

Epic      ▰▰▰▰▱▱▱▱▱▱▱▱▱                  4 of 13 complete
          Phase 5 and phase 8 are running.
          ↻ Phase 4 finished after a retry.

h  History (3)                      o  Open note   Esc  Close
```

```text
Build the weekly digest                        ? Needs you
Plan · blue                                  4 of 13 complete

Phase 5 stopped
SASE needs you to inspect the saved work.
The other phases are waiting.

o  Open note                         h  History    Esc  Close
```

Use that second explanation only with an attested pause. Otherwise use
the more modest “No running phase confirmed. Check the epic in SASE.”
Name phases only when the ID is verified. Never imply a specific retry
just because the count increased. Use ordinary sentence case, a single
emphasis line and muted metadata on a narrow card. Wrap text under the
title at 320 CSS px and keep the numeric count when the bar drops out.
Preserve the current separation between host facts and agent claims.

The generated Markdown callout should tell the same story without plugins,
for example “Running · 4 of 13 phases complete” and “Phase 4 finished
after a retry.” The existing timeline should retain the observed sequence
of stop, confirmed retry and recovery once each. If only resumed progress
is proved, say “Work continued” instead. A reader can follow the history
offline, and healthy edits do not add timeline entries.

**Keep the open card current.** In the [card watcher](https://github.com/bobs-org/bob-plugins/blob/be050e8f8625238ddbeb17fcc3b725edee4efb88/plugins/bob-ledger-tools/src/271l-plugin-agent-card.js#L452)
ordinary cache changes mostly advance a revision. Refresh follows an
action or [specific handled gate](https://github.com/bobs-org/bob-plugins/blob/be050e8f8625238ddbeb17fcc3b725edee4efb88/plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js#L832).
Subscribe for the displayed note regardless of action availability,
coalesce metadata events, and recompute on reopen, visibility return and
the existing minute tick. Patch the status and enabled actions in place.
Invalidate stale gate replies and lazy history reads by request, gate and
render revision. Preserve focus, scroll, plan reader, expanded history and
unsent feedback. If an edit is in progress, show “Run changed · review
before sending”, keep the draft and disable stale submission. Clean up on
close. Only meaningful transitions in the open card get a polite status
announcement, following [W3C guidance on status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html).
A minute counter or a page of chips must stay quiet.

## Implementation I would approve

### 1. Keep following a recoverable sponsor

Make one pure decision in `sase-bob` for a proposed note, whether to keep
observing, and whether there is a new actionable incident. Use typed
inputs from existing adapters. The calling code applies side effects.
Start by extracting the child-epic decision from `Harvest._map_plan`.
Route direct-to-plan upgrades and planner-owned research through that same
decision. Leave the existing plan selection and [phase counting](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L3196)
intact. A valid replacement child retires its predecessor's worker facts.

The common case can use the existing **launched** ledger state and Bob's
existing nonterminal states. Retain structured detail per affected worker
in the ledger. Clear it on a matching successor, phase closure, verified
resolution or retirement. Do not discard it just because one lookup
failed. A running sibling proves progress but cannot resolve a different
worker's incident.

| Current evidence | Bob state and behavior |
| --- | --- |
| Wrong owner, obsolete request, manual bind, ambiguous lineage, invalid tree, unverified match | Refuse or defer the repair. Preserve facts and timestamps. Existing duplicate and privacy checks still apply. |
| Human accepted, dropped, retired, requested changes, superseded, or cancellation in progress | Hand off to the existing reaction or cancellation path. Never reattach, re-arm, answer or resurrect. Cancellation still follows its own proof and stopping rules. |
| Real gate or retained unresolved question | `needs_you` wins over sibling activity. Keep per-worker retention. Publish only a single unambiguous, current notification. No launch-gate fallback. |
| Valid epic delivery | Use the existing settled-land, sponsor, return and question checks. Preserve Review, thin Review and Declined distinctions. An all-done count alone never releases a dependency. |
| Live child, verified continuation or normal all-phases-done land wait | Use the existing `running` path with current counts. Show unresolved sibling problems as secondary detail. Distinguish “Finishing” from fresh worker liveness when only land is waiting. |
| Host confirms recovery pending or active, with no higher-priority signal | `queued` with retry detail, ledger `launched`. Refresh only on new proof. Suppress failure alerts. A wait marker alone never earns “Retrying”. |
| Observed failure of an open phase, automatic recovery uncertain | Record the incident. Show `queued` with “Checking phase 5” during a short verification window. If the next complete tick still shows an unhandled stop, use `needs_you` with reason “Phase 5 stopped” and no gate. Keep observing. |
| Verified pause, blocked finalizer or failed land requiring human action | Surface the specific problem immediately. For a still-recoverable open delivery use `needs_you` without a gate. Keep a confirmed terminal failure as `failed` and eligible only for the narrow repair below. No automatic retry. |
| Missing or contradictory observations | No new claim of liveness or failure. Keep the last known facts and age locally. A retained question survives the gap. An unreadable tree is different from a valid tree with zero children. |
| Genuinely finished failure with no live path | `failed` with the specific reason and one incident alert. Keep explicit rejection, deliberate stop, canceled or superseded work outside automatic revival. |

Evaluate each rule within its scope. For example, a
closed child follows the land path, and closed phases leave the active
worker set. A human pause needing immediate action should surface even if
a sibling is working. A question can still take the primary action. The
existing [enforced and research mappings](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/enforcement.py#L264)
remain authoritative for valid returns, answer requirements, publisher
identity and canonical reports. Planning research hands delivery to its
planner. A report alone cannot complete a planning swarm.

**Which failures qualify?** Classify by scope and evidence, before choosing
a reason string. A phase failure on a verified active sponsor is local to
the phase. An expired recovery for a direct worker without a child can
still go to Failed. A finalizer failure must never enter the ordinary
strand grace period. A declined request, rejected plan, or canceled epic
keeps its existing disposition. The absence of an advertised recovery
cannot rule out a later manual restart.

**Time policy is a design choice.** For an unclassified stop I would start
with a second complete observation at least one normal polling interval
later. Use the existing 30-minute window as an initial escalation bound
for unresolved recovery, measured from the host end or persisted first
observation, never from the latest poll. Positive new evidence supersedes
the window immediately. At expiry ask for inspection if the stop persists.
If the source is offline show Checking with age and an operational warning.
Elapsed time cannot certify failure, success or a retry. Keep the current
short correction policy for unrelated outcomes until separately tested.

### 2. Make the identity and write boundaries explicit

| Authority | Responsibility |
| --- | --- |
| SASE and its Rust core | Determine the actual session verdict, worker identity, successor and recovery facts. Expose them through the existing batched observation surface. |
| `sase-bob` | Join a request to its sponsor, selected epic, phase and land workers. Decide Bob state, keep observing, deduplicate notices and own reconciliation. |
| `bob-cli` | Validate ownership, generation and expected note revision under the vault lock. Apply one atomic note update, including history. Keep the note queue contract for task edits. |
| Bob plugins | Render cached facts consistently, preserve interaction state, and use Bob's human actions. No per-chip processes, remote polls or direct note edits. |

Use the existing project, generation, request ID, external reference and
sponsor bead to identify the delegation. Scope an incident further by
selected child, phase or land ID, and attested attempt. Agent names, note
paths, last timestamps, progress text, and a PID alone cannot prove that
a new worker belongs to this request. Keep `for_bead` distinct from the
run's own sponsor. Never key a retry to the other bead or to a title.

SASE already [reapplies the launch bead on restart](https://github.com/sase-org/sase/blob/3bf7d2135be99fee8db8ed33f0c2ad34ce8f9462/src/sase/agent/_restart_execute.py#L181).
A [held handoff can be adopted while the failed starter stays failed](https://github.com/sase-org/sase/blob/3bf7d2135be99fee8db8ed33f0c2ad34ce8f9462/src/sase/agent/auto_restart/healer_readopt.py#L1).
[Reboot recovery](https://github.com/sase-org/sase/blob/3bf7d2135be99fee8db8ed33f0c2ad34ce8f9462/docs/reference/automation/reboot-recovery.md)
can preserve a wait or pause working code for a human. Do not read a new
turn suffix as a retry count. Where the [current host record](https://github.com/sase-org/sase/blob/3bf7d2135be99fee8db8ed33f0c2ad34ce8f9462/src/sase/agent/_host_completion_types.py#L18)
cannot distinguish these, request an additive, optional host observation
containing verified launch bead, opaque execution identity, predecessor
when proved and recovery disposition. Let SASE order the attempts. Keep
shared ordering in `sase-core` and adapt both single and batch lookups.
Until that contract exists, only claim the facts available, such as
verified progress in the selected epic. Leave ambiguous same-name
replacements alone.

**Small public contract.** Preserve the twelve state words and the
`Epic · k/n` format. The [Task Card parses a trailing fraction](https://github.com/bobs-org/bob-plugins/blob/be050e8f8625238ddbeb17fcc3b725edee4efb88/plugins/bob-ledger-tools/src/142t-task-agents.js#L44).
Use bounded, inert `reason` for human prose. If a distinct label is needed,
add one sparse, versioned dispatch detail such as `recovery_status` with
`checking`, `retrying`, `paused` or `resumed`. Absent or unsupported means
use the base state. Explicitly clear it when spent. Keep worker details
and observation fingerprints out of the task line. Include the detail in
the bridge's change comparison, Bob's parse, splice, JSON and managed
callout, and each plugin's cache key and accessibility text. Only a new
host sighting can move `observed_at`. When an old observed value becomes
stale, the UI must stop claiming an active retry. Gate actions require
current proof even on old notes. Pass an explicit empty set of notification
IDs for a gate-free `needs_you`, and clear a previous gate atomically.
[The resolver otherwise has a launch fallback.](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/gateway.py#L43)

### 3. Repair old failures without opening a general escape hatch

Preventing new false failures leaves the pictured class of existing notes
behind. Support a narrowly scoped reconciliation for already failed,
current dispatch requests. Use the same code for a later genuine restart
that follows an apparent terminal failure.

1. Share a candidate predicate between the prefetch forecast and harvest.
   Include current plan and planner-owned generations with child execution
   failures, even without a return. Keep the terminal-only late-return
   predicate separate. Inspect already-closed children too. Prefer an
   indexed batch by project and an age-independent, rate-limited scan of
   current failed rows, including a one-time backlog pass. As a starting point, try 20
   older candidates per tick, a persisted fair cursor and backoff to hourly.
   Prioritize changed projects and recently failed rows. Benchmark before
   fixing that budget. Never scan the vault per row.
2. Look up the actual note, task binding and current generation again.
   Require the same dispatch owner, request, sponsor and verified tree.
   Refuse a conflicting successor, pending redo, new request, cancellation,
   missing note, closed or retired task, or unproved identity. A positive
   current running worker, current question, proven recovery or verified
   subsequent phase completion can repair an old failure. An idle open
   epic, age, another machine's name or a newer file cannot. A fully
   delivered result can go straight to the proper terminal note once all
   existing proofs pass.
3. For a verified active repair, introduce a dedicated compare-and-set
   operation in the ledger and an opt-in dispatch-only update in Bob.
   Allow only `failed → launched` in the ledger and `failed → running`,
   `queued` or `needs_you` in the note. The ordinary update path keeps
   [rejecting regressions](https://github.com/bobs-org/bob-cli/blob/34d1ae7c62473d23bab4d82a214a1f422655b6f3/src/native/agents/tests.rs#L541).
   Require a nonempty matching request and expected state plus owned
   revision. Check them [under Bob's lock](https://github.com/bobs-org/bob-cli/blob/34d1ae7c62473d23bab4d82a214a1f422655b6f3/src/native/agents/cli.rs#L1219),
   including `next`, `change_request` and retirement. State alone misses
   Failed → Running → Failed. Persist a monotonic revision or opaque
   compare token for meaningful changes, excluding heartbeats. Reject a
   replay from a retired attempt even if it arrives later.
4. Journal the intended operation with an idempotency key before calling
   Bob. While pending, block re-tag and redo admission for that request.
   Bob applies it once and acknowledges the resulting revision. On a lost
   reply, compare the operation ID and re-read before acting. Finish the
   ledger transition and cached note facts together, or re-evaluate from
   fresh facts on conflict. Resume unfinished repairs ahead of ordinary
   intake on restart. Never hold a database transaction across a CLI call.
   Reuse the existing schema migration pattern. A new ledger schema
   requires a compatible reader before rollback.
5. Remove stale `ended_at`, failed host verdict and obsolete terminal
   counts from the **current** view, including the bridge cache. Keep
   verified previous facts in history. Do not silently destroy evidence,
   return fields, user prose or task changes. If an existing return or
   evidence conflicts with active repair, defer to delivery validation or
   manual inspection. Clear the old reason and spent gate. Recompute
   progress, current host and timestamps from fresh evidence. Preserve
   task identity, pickup, lane, links and recipe.
6. Add a read-only diagnostic showing candidate, proof, exclusion and
   proposed change. With an older Bob, continue safe nonterminal updates
   and eligible terminal corrections. Defer active repair with a clear
   capability warning. Never retry a refused guarded write as an ordinary
   update. Test the compatibility fallback in [`_write_note`](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L2948).

Deduplicate on request, child, worker and incident, using the opening
observation as a stable incident ID when the attempt ID is unavailable.
[Today's failure key](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L2632)
is request-wide. It can suppress a second independent failure. Coalesce
simultaneous issues into one actionable notice, and end that incident
silently on verified recovery.

This is the most expensive part of the proposal. Stage it separately from
prevention. A first release can fix new open-epic observations and correct
already delivered returns, provided it clearly reports old active failures
it cannot yet repair. That is an interim release.

## Coordinate the parallel Bob work

Keep the interface small enough that sequential agents, an eventual
agent log, and a future bead card can consume it independently.

- **One active assignment, many attempts.** A repair never moves the
  recipe, adds a task link or log entry, increments generation, replaces
  a note, or closes a bead. A new user-directed run can still supersede
  a terminal predecessor. Use the [existing generation checks](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/ledger/store.py#L604)
  with a pending-repair exclusion. Recheck at admission even if an old
  client has already displayed Run again.
- **Define Drop together.** Today's [Drop reaction](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/reactions.py#L252)
  can leave submitted work running. A proposed sequential-run workflow
  might instead archive the recipe and cancel the sponsor. Agree on one
  durable retirement marker, its owner and the moment it blocks repair.
  With either policy a dropped card cannot return. Keep a stop in progress
  visible and reserve cancellation for the existing authorized owner.
  Keep Drop's current behavior until that decision lands. Clearly state
  the effect before offering it on an intervention card.
- **One role for each surface.** Publish through Bob's existing verbs.
  Respect owner pinning and queued task writes. Agent log entries can
  reference the previous request, result and optional recovery summary.
  Historical links and nested recipe examples must stay inert. Resolve
  via the configured folder and binding, including moves. Avoid embedding
  a new folder convention or duplicating the recipe editor.
- **Maintain downstream semantics.** Keep the current attention groups,
  precedence and single count per open task. Checking and Retrying stay
  out of the walk. Intervention counts once under Needs you. Update both
  [walk implementations](https://github.com/bobs-org/bob-cli/blob/34d1ae7c62473d23bab4d82a214a1f422655b6f3/src/native/walks/agents.rs)
  against the [same vectors](https://github.com/bobs-org/bob-plugins/blob/be050e8f8625238ddbeb17fcc3b725edee4efb88/plugins/bob-ledger-tools/scripts/fixtures/walks/agent-attention.json).
  [Dependency checks](https://github.com/bobs-org/bob-cli/blob/34d1ae7c62473d23bab4d82a214a1f422655b6f3/src/native/agents/waits.rs#L704)
  must never release waiting work on a retry or partial result. Keep
  [live edits](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/live_updates.py#L680)
  and cancellation monitoring active for the recovering request.

These boundaries reflect the SASE decisions `rust-core-required`,
`below-floor-strands-escalate`, `canceled-bead-stops-agents` and
`handoffs-end-through-host-completion`, and Bob's
`machine-owns-agent-request`, `servers-queue-note-writes`,
`queued-claims-land-on-edited-tasks`, `task-owned-sase-blocks`,
`task-text-stays-live-on-its-bead`, `task-card-agent-stage`,
`agent-walk-counts-waiting-tasks` and `agents-wait-on-their-tag`.

## Rollout and acceptance

First pin the replay as shared fixtures and compare proposed decisions
with current decisions in a read-only shadow pass. Count differences by
reason, skipped identity checks, repair age, notes written and extra host
reads. Keep logs free of prompts, vault content and opaque gate IDs. Ship
the prevention rule first with conservative existing states. Ship additive
reader and writer capabilities before enabling guarded repair. Probe for
support across release skew. Then preview the backlog, canary one owner
and expand. Turning repair off must preserve existing notes and ledger
history. Drain unfinished operations with a compatible binary.

| Test | Release criterion |
| --- | --- |
| Matched plan and planning-swarm traces, polling permutations, restarted bridge | The first successful complete owner tick after proven activity restores the current projection. Once synced, both task and open card agree. Identical evidence converges independent of a missed failure. |
| Pending, unknown, absent or expired recovery, offline reader, aged heartbeat, invalid clock | No false Running, retry promise or Review. No refreshed host timestamp from a cache miss. One notice per actionable incident. A new failure after recovery can alert again. |
| Simultaneous workers, multiple gates, answer while offline, closed phase, replacement child, stale parent | No lost question, wrong answer button, spent gate, resurrected failure or double counting. An old attempt arriving after the new one cannot undo it. |
| Land or finalizer failure, missing return, no answer, thin evidence, declined, publication missing, direct and manual cases | Existing delivery requirements hold. A real problem remains discoverable. A settled child alone never declares success. |
| Crash before and after each note write and ledger commit, repeated identical tick, state changes twice, conflicting human action, queue lag, wrong machine | One current binding and one semantic history entry per event. Replays converge with no new pickup, launch, alert, budget debit or task edit. An unchanged tick before heartbeat writes no new note bytes. |
| Stale Failed card versus re-tag, redo, drop, archived log, canceled sponsor or superseded request | Human intent wins. Check the owner and binding again after sync. No revival, duplicate generation, task closure or implicit cancellation. |
| Desktop and mobile, light and dark, forced colors, narrow card, keyboard, active draft, missing metadata | Same meaning across plain note, chip, robot, dashboard, task stage, walk and card. No focus jump, lost input, action on stale facts or noisy announcements. |

Extend the bridge harvest, ledger, reaction, cancellation and tick suites,
Bob's dispatch and agent-note tests, and the plugin's
[card](https://github.com/bobs-org/bob-plugins/blob/be050e8f8625238ddbeb17fcc3b725edee4efb88/scripts/test-ledger-tools-agent-card.cjs)
and [task-stage](https://github.com/bobs-org/bob-plugins/blob/be050e8f8625238ddbeb17fcc3b725edee4efb88/scripts/test-navigation-task-card-agent-runs.cjs)
tests. Include one round trip through a disposable vault and a second,
delayed reader. The tests above are proposed release checks. The replays
and pure model probes are the experiments completed for this study.

## Recommended solution

**Keep the sponsor observable until its own outcome is known.** Fix the
bridge's child-epic decision first, keep confirmed recovery nonterminal,
show a stopped phase that needs help, and let the next verified worker
or question update the same card. Repair existing false failures through
a narrow owner-checked operation. Extend the open card to follow changes
and keep the ordinary task line quiet. This addresses both the misleading
red cross and the more expensive mistake of starting a second run while
the first is making progress.

Related reading · [Evidence links on agent returns](agent_evidence_link_resolution/agent_evidence_link_resolution.md) · [All topics](public_repositories.md)
