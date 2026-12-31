[SASE](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/work_env.py#L126-L158)
·
[sase-core](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/changes/unread.rs#L116-L176)
·
[sase-bob](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/live_reach.py)
·
[bob-cli](https://github.com/bobs-org/bob-cli/blob/094292b5eb0808b98d64021f0c7594f768bbfb48/src/native/agents/note.rs#L1693-L1788)
· 2026-12 · Public research edition

# Bead followers for Bob swarms

**Build it.** When I change “remove duplicates” to “keep the earliest copy,” I want the agent
fixing the importer and the agent writing the tests to see the same correction. When the run
ends, I want one answer, one way to check it, and a short account of how the team got there.

Give every member the existing bead-change workflow. Keep one assignee and one authoritative
return. Record the other agents’ work as **contributions**. The distinction pays off the first
time two agents produce competing fixes. Each can show its work even if only one fix ships.

## What the user would see

All output below is proposed. The examples use a synthetic task. In the launch preview and
`sase bead work --dry-run`, add one line to the existing member listing.

```text
3 agents · 1 assignee · 2 followers
  fix     follows     saves a diff
  tests   follows     saves a diff
  land    assigned    waits for fix and tests · returns the task
```

No recipe changes. An edit gets one confirmation, even for a large swarm.

```text
Noted · demo-7 · Keep the earliest copy
2 agents will be reminded · 1 will catch up when it starts
```

On `sase bead list` and `search`, add a quiet `[2 followers]` suffix, absent at zero. Use the
stored count of enrolled follower slots for this launch. It includes a finished contributor.
Avoid `+2`, which already means independent corroborations. Keep compact rows cheap, with no
agent history walks, ledger reads or link resolution per bead. On `show` answer the next two
questions together.

```text
◐ demo-7 · Deduplicate imported contacts                  IN PROGRESS
Assignee  demo-7.land   waiting for fix, tests

FOLLOWERS (2)                        Latest update · note 4
  fix      working   6m              Read 14:08
  tests    working   4m              Shown · read pending

NOTES
  4  14:06  Keep the earliest copy.
            1 of 2 read · tests pending · land queued
```

After settlement, keep the return prominent and place the work below it.

```text
RETURN   done · Keeps the earliest copy across batches
Verify   Import the same address twice and check the first date.
Evidence 4ad8c2b · merged fix

CONTRIBUTIONS (2)
  fix      Proposed a stable ordering by creation date.   saved diff
  tests    Added a regression case for equal dates.        83ac912
```

Make names resolvable even when shortened. Collapse the common prefix only when unambiguous.
Preserve launch order, use text for state, wrap summaries under names, hide elapsed time before
clipping identity, and respect plain output and cell widths. Show the first few pending or
failed rows plus “6 more” on large teams, with an explicit `-F/--followers` expansion on
show/read for all rows and earlier attempts. A single agent keeps today's layout. For multiple
readers, summarize older notes with counts, name exceptions on the latest one, and put the full
per-event breakdown behind expansion. Nine agents and twenty changes otherwise cost up to 180
lines just for delivery.
[Existing row badges](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/cli_query_render.py#L52-L69)
and
[per-agent note labels](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/delivery.py#L35-L60)
are good extension points.

Give an agent a small, actionable header on a full audited `read`, even when all it needs to do
is read a correction.

```text
You follow demo-7 · demo-7.land returns it · 1 change since your last read
```

Keep the changed text in the existing fenced data sections. A read must work in an independent
research swarm without revealing a sibling's conclusion, report path or reply. During
independent work show only roles, one's own delivery and one's own contribution. Apply that
projection to JSON, history, expanded views and generated links too. Delay durable publication
of draft findings until the independent wave has ended. This prevents accidental disclosure
through a required re-read. Host metadata identifies the wave and its consumers. If that
distinction is unavailable, delay findings until all contributing peers have settled. Existing
authorization and audit rules still govern opening the actual artifacts.

For programs, extend the
[detail envelope](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/cli_show_batch_render.py#L148-L176)
without changing `issue.assignee`, `issue.return`, `changes_since_last_read` or the
single-object versus batch-array contract. For example, the live view could include this object.

```json
{
  "participation": {
    "version": 1,
    "launch_id": "g2",
    "follower_count": 2,
    "delivery_scope": "local",
    "followers": [
      {
        "slot": "fix", "agent": "demo-7.fix", "attempt": 1,
        "state": "working", "source": "swarm",
        "latest_change": {"event_id": "n4", "step": "read", "read_at": "2026-12-01T19:08:00Z"},
        "contribution": null
      },
      {
        "slot": "tests", "agent": "demo-7.tests", "attempt": 1,
        "state": "working", "source": "swarm",
        "latest_change": {"event_id": "n4", "step": "shown", "read_at": null},
        "contribution": null
      }
    ]
  }
}
```

In the complete JSON return every permitted row, stable IDs, UTC timestamps, full names, model
when known, role, latest attempt and structured refs. Distinguish empty, pending, withheld and
unavailable. Use a count alone on list rows. Human `show` can include local delivery, audited
`read` should retain the current separation of peer delivery from the agent view. Respect
`--no-links` and send reminders only to stderr.
[Current read and show routing](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/_cli_query_show.py#L157-L240)
already makes these distinctions.

## What exists, and what breaks if we simply turn it on

The [one-owner swarm study](../swarm_blocks_one_owner/swarm_blocks_one_owner__final.md) and the
approved plan for “Swarms in SASE Blocks” agree on a single delivery path. I checked the linked
task and read the plan and its prior research. At the inspected revisions the declared-swarm
path exists. Treat general block planning, `swarm_owner` and `wait.results` from the parallel
work as integration targets. This feature can start with declared swarms. It need not select
owners, expand new block syntax, infer a winner, or wait for those other changes.

1. **The launch already knows the difference.** The
   [compiler](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/work_sase_swarm.py#L463-L517)
   checks that exactly one member binds the bead. The
   [launcher](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/cli_work_task.py#L661-L697)
   passes the launch bead to every selected member. Only `lead_name` gets `SASE_BEAD_ID`.
   [Launch provenance](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/agent/launch_bead.py#L1-L20)
   drives cancellation and survives continuations.
   [Assigned identity](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/assigned_bead.py#L19-L50)
   also feeds claims,
   [commit declarations](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/finalizers/_declaration_context.py#L318-L340)
   and
   [monitor interruption](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/interrupt.py#L250-L268).
   Giving everyone the assignment would change all of those.
2. **“Follower” already means something broader internally.**
   [`bead_followers()`](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/followers.py#L61-L152)
   enumerates every local session that has a baseline, including the assignee and finished
   sessions. Keep that API's inclusive meaning for integrations. Introduce a separate roster
   projection for the public role. The
   [change ledger](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/change_ledger/wire.rs#L7-L80)
   stores event IDs and times locally, retains untouched records for 30 days and limits the
   signal to 50 events. It cannot be the permanent team list.
3. **One edit already makes one reminder.** The bridge
   [writes the difference as a bridge note and the text as host data](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/sase_api.py#L2022-L2096)
   in one commit, then publishes.
   [Core classification](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/changes/unread.rs#L43-L176)
   filters by event ID, origin and author. Sending each agent its own note would multiply
   reminders. Using ordinary notes for results would interrupt peers and invite a feedback loop.
   A `+1` can even change task status.
4. **A return has business effects.**
   [The store replaces it on an open bead](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/mutation/return_record.rs#L27-L126)
   and enforces
   [one evidence list or a reason](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/wire.rs#L229-L262).
   [Bob stops accepting task edits once a return exists](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/live_updates.py#L713-L737).
   A researcher returning early can silently cut off everyone's updates.
   [Canonical report validation](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/harvest.py#L2637-L2665)
   also depends on the exact official refs. Simply concatenating evidence would obscure a weak
   return and could exhaust its 12-ref limit.

The familiar part of this design has precedent. GitLab supports subscription to an individual
issue, separates it from assignment, and leaves related issues outside an epic subscription. Its
API handles repeated subscriptions without duplicate membership. Adopt that scope and
idempotence. SASE additionally needs proof of display and a bounded recovery path. See
[GitLab notifications](https://docs.gitlab.com/user/profile/notifications/) and
[Issues API](https://docs.gitlab.com/api/issues/).

### A small experiment that changed the recommendation

I exercised selected Python definitions directly from the pinned checkouts in memory with
synthetic records and stubbed store calls. No live launches, account data or vault writes were
involved. I tested the functions in isolation. The end-to-end cases below remain unrun.

- Passing four synthetic names to `research_task_work_segment_env` with the fourth as planner
  produced four launch beads. `resolve_assigned_bead_id` resolved only the planner. The other
  three had no change target through the current
  [session resolver](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/session.py#L56-L109).
- I gave
  [`start_change_session`](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/session.py#L219-L249)
  a store containing event `initial` and bridge note `N`. With no record it seeded both.
  [`pending_change_reminder`](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/reminder.py#L54-L78)
  returned nothing. With a pre-seeded baseline of just `initial`, the reminder for `N` survived.
  The
  [brief is compiled from an earlier issue](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/work_sase_swarm.py#L173-L222)
  and
  [tracking starts at execution](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/axe/run_agent_exec.py#L415-L432).
  A queued member can therefore miss a correction if its old prompt and new baseline disagree.
- I passed all 25 ordered pairs of read, shown, too late, baseline and missing records through
  `BeadFollowers.deliveries` and
  [`note_reads_in_store`](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/sase_api.py#L2251-L2274).
  Missing meant no record in the enumeration. These are the revealing cases.

| Two expected slots for N | Current aggregate  | What the UI may safely say                 |
| ------------------------ | ------------------ | ------------------------------------------ |
| Read, shown              | false              | One reminder still pending                 |
| Read, too late           | true               | One eligible reader, one already finishing |
| Too late, too late       | false              | Nobody covered this edit                   |
| Baseline, missing        | true, no read time | No proof of an audited read                |
| Read, missing            | true               | Only the known reader is confirmed         |

The current reducer answers a narrower question correctly for the records it has. It cannot
distinguish a queued slot from a running member whose ledger is missing. **Capture the brief's
revision and expected audience at launch.** A green “everyone read it” inferred solely from the
ledger would be misleading.

## The contract I would implement

### One change target per agent in the first release

Use the resolved member list. Set `role=assignee|follower` and the launch identity in host-owned
metadata. A follower's target is the recorded launch bead. No directive, extra click, per-member
prompt edit or ambient lookup is needed. Apply this to every actual non-owner SASE agent in a
block swarm, including synthesis, image, linker and waiting roles. Keep the underlying change
target generic across bead types. Enable contribution collection for Bob tasks first. A single
worker has zero followers.

| Situation                                           | Change target                     | Settlement                                                                                          |
| --------------------------------------------------- | --------------------------------- | --------------------------------------------------------------------------------------------------- |
| Declared research with planner                      | Everyone tracks the task          | Planner owns delivery, with existing approved-plan handoff                                          |
| Research without planner                            | Everyone tracks the task          | Lead assigned. If the recipe names a linker to deliver, only that delegate publishes and returns it |
| General block fork or chain                         | Everyone tracks the task          | The selected owner, including an added land agent, returns once                                     |
| Retry, gate or monitor continuation                 | Carry the same logical membership | No new privilege on retry                                                                           |
| Child epic, named work target, unrelated nested run | Existing target for that run      | Existing delegation and dependency rules                                                            |
| Native helper within a turn                         | Shares the root's view            | Returns to its parent                                                                               |

The second row is easy to break.
[Bob's delivery instructions](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/draft.py#L858-L903)
and
[claim logic](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/claim.py#L981-L990)
distinguish an assignee from an authorized publisher. A blanket ban on returns by everyone
except the assignee would regress non-planning research. Keep the delivery grant independent of
following. Record the specific delegate from the trusted recipe, never guess from a name ending
in `.linker`. Show “returns for lead” on that row. Preserve an authorized child lander, owner
successors, claim takeover and human intervention. A follower has no rights from its
subscription to claim, answer, keep, close, cancel or return a bead.

Share the approved swarm work's guard across the CLI, status-changing updates, finalizer bead
actions, claim paths and
[`sase bob answer`](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/answer.py#L86-L111).
**Check before Bob writes the answer.** Checking only the later SASE return is too late. At the
inspected revision
[the return handler](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/cli_crud_return.py)
passes the request through without this membership check. Verify coverage on declared swarms
too, since the linked plan aims to preserve their behavior. A clear refusal would say “You
follow demo-7. demo-7.land returns it. Your work will be listed under Contributions.”

**Why one?** An assignment or one automatic subscription covers this launch model. Two targets
raise new questions about contradictory requests, which project may receive output, who can stop
the run and how many recovery turns to spend. Keep storage keyed per bead and session so the
decision is reversible. If unrelated observers prove useful, add a same-project
`%id(follow=demo-7)` as a separate decision later, exclusive with `bead=`. Never treat a read,
mention, name prefix, `%wait` edge, dependency or shared clan as consent. A run attached through
`works_on` follows its Bob run bead. It does not automatically subscribe to the named target.

### Launch, reminder and recovery

1. **Enroll once.** At
   [preclaim and checkpoint](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/cli_work_task.py#L561-L620),
   save a host-authored roster for the resolved launch with the assignee, optional delegate,
   ordered slots, roles and a generation ID. Bind the generation to the Bob request on the
   owning machine. Keep private request IDs off public beads. Use stable slot IDs and separate
   attempt IDs. A plan fingerprint checks shape, but identical recipes can run twice. Use
   [clan generation and member metadata](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/agent/clan_membership.py#L23-L44)
   when present. Empty membership there means unknown. Keep the compiler's roster for retries.
   Exclude skipped branches. A reservation shows as queued until execution is confirmed. Roll
   back failed reservations with the claim, retain proven starts, and revalidate IDs on
   relocation. Dry runs write nothing.
2. **Bind the brief.** Take the issue and its event IDs from the same read view that builds the
   quoted brief. Store the snapshot once per launch locally, referenced by each member. At first
   admission seed the existing ledger with that set, then compare to a fresh authoritative
   snapshot. Present pending changes before work starts, including to the waiting owner. Require
   an initial full audited read if the member did not get the brief, pending notes were omitted,
   or the snapshot cannot be matched. Never mark queued work as read just because an event
   exists at wake-up. A verified initial brief may count as “included at start,” separately from
   an actual read time. Never interpolate note contents into directives.
3. **Resolve once per turn.** Add a lightweight `resolve_change_target` alongside the assignment
   resolver. Use assignment first, otherwise verified swarm membership and `launch_bead_id`.
   Reject conflicting new bindings at admission. Preserve the role, generation, slot and
   snapshot through runner refresh, monitor, recovery and successor metadata. Scrub bootstrap
   environment on child launches. Use run metadata alone in supervisors. A reused display name
   must not inherit prior reads. Namespace the ledger identity by the launch instance and
   durable session for new swarms, with the same identity mapping for author exclusion, fast
   file lookup, display and lookup by the bridge. A continuation reuses its record. A
   replacement attempt gets a fresh record and current brief.
4. **Reuse every delivery surface.** Route
   [change sessions](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/session.py),
   the
   [cheap command exit check](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/main/bead_change_reminder.py#L43-L100),
   [Claude's separate hook](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/llm_provider/_claude_bead_change_hook.py#L41-L92),
   [monitor follow-up](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/monitor/followup.py#L585-L598),
   [audited reads](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/reads.py),
   [pre-write checks](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/gates.py),
   [final context and prepared completion](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/finalizers/bead_changes.py)
   and
   [recovery](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/finalizers/bead_change_recovery.py#L60-L134)
   through that identity. Keep the hot no-change path file-only. Hook and CLI share one shown
   record. Refresh and replay the store at admission and finish so truncated signals do not lose
   changes. Keep self-writes silent, other agents' real notes audible. Only a successful full or
   JSON audited read from the matching store clears its pre-render snapshot. A new edit during
   rendering stays pending.
5. **Preserve limits.** Same finishing cutoff, one recovery turn per agent, current `observe`
   default and optional `enforce`. Tracking failure warns without trapping the agent. Surface
   unknown coverage. A handoff passes unread work to its successor. Follow status alone never
   starts a process, interrupts a monitor, reopens a bead or resurrects finished work. The
   existing launch cancellation rules and assignee-only `note -i` remain intact. See the
   [delivery contract](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/docs/reference/work-units/bead-changes.md).

### Measure coverage without changing what the planner knew

Maintain two answers. For each edit, which eligible readers got it? Separately, did the planner
have it before the child epic was created? Today
[`ReachDesk`](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/live_reach.py#L258-L358)
can switch from the task to its epic copy, and `_Epic.knew` uses an aggregate time. Once
followers count, a late illustrator could cause an unnecessary copy, or one fast researcher
could make a waiting planner look informed.

Use the planner's own read or verified brief for the epic decision. Keep the existing single
copy, privacy checks and land-agent route. Continue delivering the original to still-active
swarm members. For each original note, combine the eligible original readers with the epic
reader when a copy is needed, counting the edit once. The copy takes over the outstanding owner
obligation only. Exclude authors, proven skips and agents already past cutoff. A stopped worker
that owed a read keeps a missed receipt in history. A designated replacement can cover its slot.
A scheduled member needs verified catch-up or a proven skip. Show queued separately from the
current denominator.

Mark an edit covered only with affirmative evidence for the required slots, including the
delivery path. An empty set cannot establish success. Unknown store or roster data triggers
another check. Preserve a visible unresolved count if proof is unavailable at settlement. Keep
Bob's sent/read/missed counts in **edits**, with per-member detail separate, and preserve its
first post-return sync rule. Retain a per-edit audience or freeze the relevant slot IDs with the
note so later launches cannot rewrite history.
[Live update policy](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/docs/dispatch.md#sent-read-and-missed)
ends with return. Later Obsidian edits belong to the next request.

## Contributions that survive the swarm

Use a typed host record on the bead for each settled follower attempt. Ship automatic capture
first. Prompting eight independent agents to remember a second closing ritual will lose exactly
the failed and interrupted attempts worth investigating.

| Field                                        | Source and use                                                                                                                                                     |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Launch, slot, attempt, session, role         | Host binding joins the correct run even after a retry or reused name                                                                                               |
| Model, start, end, verdict, finalizer result | Host completion distinguishes failed, stopped, saved, or finished work                                                                                             |
| One sentence                                 | Optional attributed summary, bounded to 160 characters. A factual fallback such as “Saved a diff for the importer” when omitted                                    |
| Evidence                                     | Up to three distinct durable refs in the preview, full validated set in detail. Show commit with repo, explicit report or plan, or a verified saved-diff reference |
| Coverage                                     | Counts of required, read and missed edits at the cutoff, with unknown explicit. Keep volatile per-event timing local                                               |

[Host completion](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/agent/_host_completion_types.py#L14-L45)
already supplies many of these facts. Use
[artifact associations](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/agent/_host_completion_research.py#L187-L228)
for explicit outputs, verifying producer and attempt. Draft reports are legitimate contributions
even though the canonical-report lookup deliberately filters them out. If a diff has no durable
reference, display “diff saved locally” without a path. If a member leaves no file, a brief
reason such as “Reviewed ordering only” is useful. Missing evidence never changes the owner's
return quality. Call a change merged or adopted only when the owner or host explicitly connected
it to the result.

If the agent wants to explain its work, offer a local, optional
`sase bead contribute demo-7 -s "Covered equal dates" -e 83ac912` before finishing. It stages a
correction to **that attempt's** summary and proposed refs, with no authority fields or status
transition. No command is required for host capture. Reuse
[return reference validation](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/mutation/return_record.rs#L128-L160)
and add provenance and visibility checks. Refuse other actors and unrelated targets. Never
scrape final replies or assume a passing test from an agent's prose.

**One writer, retryable results.** Let the owning bridge reconcile terminal host facts against
the roster in batches on harvest. Persist the validated results in SASE through a host mutation,
then project from the bead. Reuse a batched host lookup across members, including results from
the linked swarm work where available. `wait.results` is only a supplement. An independent or
late agent may lie outside the owner's wait graph. Do not rely on the owner copying results, a
running workspace, or one success callback. Record pending IDs durably for retry after a crash,
including terminal requests with a late member. Keep raw text out of the bridge ledger. Back off
on unavailable data and expose a repair count.

A simpler implementation would keep all results in the bridge database and render them from
there. It would lose the history on another machine, leave `sase bead` dependent on Bob, and
prevent recovery from the bead alone. The extra event schema work buys a durable explanation in
both clients.

In `sase-core` add a roster operation and a contribution operation with typed payloads,
validation, deterministic reduction, history and empty-omitted projections. Use
[event operations](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/events/wire.rs#L160-L214),
[reduction](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/events/reduction.rs#L580-L650)
and
[the mutation pattern](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/mutation/return_record.rs#L17-L50).
Deduplicate by launch, slot and attempt, including after concurrent replay. Identical restores
are no-ops. Reconcile conflicting payloads for one attempt using the recorded host verdict. A
new attempt supersedes the previous one in the summary while preserving both in history.
Classify both new operations as silent in Rust. Exclude them from task freshness, answer checks,
triage, return quality and close semantics. A trusted receipt for an already enrolled member may
arrive after a normal close. Preserve close timestamps, return bytes and status. Freeze canceled
or logged generations, keep late diagnostics with their originating attempt, and never attach
them to a redo.

### One Obsidian page per run

Keep the official callout and evidence. Add a folded, readable section with a useful collapsed
title. This is a proposed rendering, using only synthetic data.

```markdown
> [!example]- Contributions · 2 agents · 1 saved diff
> **fix** · 6m · Proposed a stable ordering by creation date. · Diff saved locally
>
> **tests** · 4m · Added a regression case for equal dates. · Commit 83ac912
```

If an attempt failed, say so in the title and put it first. Render the successful retry once,
with “2 attempts.” The primary callout already credits the returner. Include a separate assignee
row when the actual returner was a delegate. Avoid duplicating that delegate in the visible
list. A person can expand the callout on a narrow screen without scrolling a grid. Leave the
task line, card state, 40-character progress, timeline, evidence count and Agent Log format
alone.

Extend
[`BeadRecord`](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/sase_api.py#L454-L498),
then model a state-free, dispatch-only `bob agents update -J/--contributions-json @FILE` on the
[task change writer](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/bob_client.py#L804-L817).
Use the existing owner check, explicit matching request, run and generation, vault lock and
stale-write guard. Send a complete, deterministically sorted snapshot only on change. Apply it
only when still current. Protect against older snapshots of the same generation with a revision
check. Omission means preserve. A failed scan must never clear data. Retry independently of
return and review updates, including after acceptance, until synced or the run is logged or
replaced. At log time freeze the last safe projection and keep the Agent Log's existing link to
that run's note.

In bob-cli extend the
[managed parser](https://github.com/bobs-org/bob-cli/blob/094292b5eb0808b98d64021f0c7594f768bbfb48/src/native/agents/note.rs#L700-L774),
[update](https://github.com/bobs-org/bob-cli/blob/094292b5eb0808b98d64021f0c7594f768bbfb48/src/native/agents/note.rs#L1051-L1170),
[renderer](https://github.com/bobs-org/bob-cli/blob/094292b5eb0808b98d64021f0c7594f768bbfb48/src/native/agents/note.rs#L1693-L1788)
and
[JSON read model](https://github.com/bobs-org/bob-cli/blob/094292b5eb0808b98d64021f0c7594f768bbfb48/src/native/agents/cli.rs#L1003-L1088)
together. Write the fold before the first evidence heading, after any saved recipe. Use an
explicit section boundary and quoted lines. A bare dash list after Evidence would be swallowed
as owner evidence by the existing parser. Require parse → update → render to preserve the
section, surrounding prose, recipe, line endings and timeline. Test relink, redo, accept and log
too. Older writers may discard an unknown section, so upgrade writers before enabling projection
and allow repair from the bead.

Use the existing
[bounded link resolver](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/evidence_links.py#L1-L41)
and
[Bob URL validator](https://github.com/bobs-org/bob-cli/blob/094292b5eb0808b98d64021f0c7594f768bbfb48/src/native/agents/cli.rs#L1912-L2022).
Render unresolvable safe references as inert text. Withhold unapproved or private content
entirely, even from public event history. Escape markup, control characters, embeds, tags and
directives at the output boundary. No prompts, machine paths, answer text, private links or
copied vault excerpts. No agent edits the vault directly.

## Proposed glossary strand

The natural home is SASE's glossary, `sase/memory/glossary/bead-follower.md`. Suggested text for
the implementation review follows.

```markdown
---
keyword: Bead Follower
aliases: [follower]
summary: An agent that receives a bead's changes while another agent holds the assignment.
---

A **bead follower** is a [[glossary:sase-agent]] that subscribes to a bead
without being assigned to it. Following gives the agent the same requests to
re-read changes as the assignee. It grants no authority to return or close the bead.

When a task block launches several agents, the assignee already receives updates.
Each other member follows the task automatically. A [[glossary:sase-agent-session]]
counts once across turns. On an update, use a full or JSON `sase bead read` with
a reason. A displayed reminder still needs that read.

For example, if two investigators report to a planner, each investigator follows
the task. Their work appears under Contributions. The planner owns delivery.
A finished investigator stays in the history and receives no new work.
```

Use a distinct memory decision in the implementation plan for this one strand, default yes with
the full request below.

> We should add an excellent new “bead follower" (aka "follower") glossary memory strand.

On approval regenerate through `sase memory init` and verify both selectors and the linked
terms. Link the general swarm term if it has landed by then. Update the bead-change reference,
integration API, dispatch guide and Bob agent-note format in the implementing repositories.

## Changes to the brief and release criteria

- **“Every agent”** means each SASE member from the resolved block, including waiting members
  when they start. Count the assignee once. Native helpers, skipped variants, unrelated
  descendants and closed sessions gain no new obligations.
- **“Co-assignee”** means a contributor with a shared obligation to read edits. Keep delivery
  authority explicit. Start with one automatic change target.
- **“See my updates”** means a reminder, catch-up and audited display with honest coverage,
  within the existing lifetime and enforcement policy. No guarantee of understanding or
  immediate interruption.
- **“Return sub-evidence”** becomes automatic host collection plus an optional explanation. A
  missing contribution is visible and repairable. It cannot veto, fake or replace an official
  return.

Implement shared behavior in Rust and expose it through the Python binding. Advance SASE's core
pin. I compared the core checkout to SASE's pin `9c5844c2` and found no diff under the bead
module. The
[operation enum](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/events/wire.rs#L160-L188)
is closed. A sparse JSON field alone will not make old binaries able to replay a new event. Ship
readers and projection round trips first across every writer and sync host. Hold event emission
until compatibility is established. Test old data on new readers and mixed-version refusal in
disposable stores. Stop new writes on rollback while retaining capable readers. A legacy Bob can
skip the fold without blocking the official result.

Relevant SASE decisions are `live-bead-not-snapshot`, `canceled-bead-stops-agents`,
`helpers-return-roots-declare`, `handoffs-end-through-host-completion`, `host-owned-completion`,
`run-links-to-its-bead` and `rust-core-required`. Bob's `task-text-stays-live-on-its-bead`,
`machine-owns-agent-request` and `agent-log-keeps-earlier-runs` govern the projection. These are
separate decisions from enabling general swarm syntax.

**Release tests** should extend the
[real swarm fixture](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/tests/test_bead/test_work_sase_swarm_real_plugin.py),
[delivery tests](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/tests/test_bead/test_bead_changes_followers.py),
[live bridge tests](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/tests/e2e/test_real_sase_live.py)
and
[epic and missed-edit cases](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/tests/test_live_reach.py)
in temporary stores and a synthetic vault.

| Exercise                                                                                 | Pass condition                                                                                                                           |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Two active workers, queued owner, one task edit, repeated tick                           | One note. Both workers reminded independently. One read clears only its own record. Owner sees the edit before acting.                   |
| Human note, agent note, edit, deletion, two edits during render, more than 50 events     | Same classification as the assignee. No self-echo. A compact read, show or failed print clears nothing.                                  |
| Missing ledger, broken fetch, delayed sync, retry under a reused name                    | Unknown stays visible. A stale read never covers a new attempt. A valid read always clears a refusal.                                    |
| Monitor, gate, prepared completion, cancellation, one ignored edit                       | Correct successor sees pending work. One bounded recovery. Both enforcement modes and `--keep-agents` retain their contracts.            |
| Research with and without planner and linker, fork with added lander, delegated question | One authorized result. Unauthorized answer fails before any write. Concurrent independent agents see no peer findings through a re-read. |
| Slow follower, planner reads before epic creation, then a second edit                    | No copy caused by the slow follower alone. The new edit reaches both remaining workers and the epic's lander once.                       |
| Replay identical evidence, crash between stores, retry, late contributor, redo           | One row per logical slot. Prior attempts recoverable. No official evidence change, duplicate timeline event, stale update or reopening.  |
| Plain and colored 48/80-column snapshots, large swarm, old Bob and private evidence      | Legible identity and pending state, valid JSON, no private content, unchanged single-worker page.                                        |

## Recommended solution

Ship automatic change tracking first, with the roster, queued catch-up and coverage tests
together. Add durable contributions next, then enable the Bob fold after round-trip and recovery
tests. **Make the demonstration one edit during a fork.** Both workers should adjust, the
waiting owner should see the correction before deciding, and the final page should show which
work was used and which alternatives were tried. That delivers the useful part of shared
assignment while keeping one person or agent accountable for the answer.

[Related study on choosing one owner](../swarm_blocks_one_owner/swarm_blocks_one_owner__final.md) ·
[All topics](../public_repositories.md)
