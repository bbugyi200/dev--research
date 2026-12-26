[sase-bob](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/launch_gate.py) · 2026-12 · Public research edition

# “Starts after” for Bob agents

**Build it. Make one promise.** If I put “Write the client” after “Land the API” and tag the client task `#agent`, Bob should acknowledge my request now. The client’s first worker should see the landed API change from its first turn when the tasks share a repository. I should be able to open either task and tell what is waiting, what will free it, and whether I owe anyone an answer.

The best place to wait is **after Bob claims the request, before SASE authorizes any worker**. Give the source one agent link and a visible place in the queue. Let the target’s existing delivery checks decide when to proceed. This covers ordinary workers, planners and entire swarms with the same rule. The main cost is a new durable condition on dispatch and a small launch safeguard. A guessed worker name costs less to implement but can start the client against an unfinished API.

## What changes for the person using Bob

Here is the whole authored change, using synthetic tasks in one note. In practice, use the existing Links gesture, choose the target and label, then add the tag.

```markdown
- [ ] #task Write the client #agent ^client
  - 🪢 **LINKS:** starts after [[#^api]]
```

The API task already has a dispatch assignment. No recipe edit, second label, generated prompt, or new command. Creating the relation alone spends nothing. In the picker, show the live sentence and both consequences *before* saving.

```text
Write the client   starts after →   Land the API

  Today    Offer the client when the API task is parked or done.
  Agent    If requested, the client waits for the API agent to finish successfully.
```

### One wait, seen from both tasks

Proposed Live Preview and Reading view, during a target epic. Indentation represents the existing relationship rows. The right-hand words belong to the rendered chips.

```text
[/]  Write the client                         🤖 demo-8   ◌ Waiting for API
     ↗  STARTS AFTER  →   Land the API                   ◌ Waiting

[/]  Land the API                             🤖 demo-3   ● Epic · 2/3
     ↙  STARTS BEFORE     Write the client                ↳ Agent waiting
```

Read the top row as “my agent is waiting.” On the bottom row the API agent is running. Its relation tells me who is waiting **on it**. When folded, keep a small `↳ 1 waiting` suffix next to the API chip. For several sources count distinct pending source requests. This is a count of waiters, never a promise that all will start next.

The hardest interaction is a question on the API. Only the API’s chip changes to `? Needs you`. The client stays `◌ Waiting for API`. Open that chip to see a short explanation in the existing Agent Card.

```text
Write the client                                    ◌ Waiting
1 of 2 delivered

✓  Publish schema                                  Delivered
◌  Land the API                                    Needs your answer  ↗

The client can start after the API change lands.
You can review the API result later.

Open API question                                     Drop request
```

“Open API question” goes through the target’s existing card and its verified question action when available. Otherwise show “Open API task.” Drop applies to the client alone. Never copy the API’s gate ID onto the client. If actions are disabled, retain navigation and the read-only explanation.

| Moment | Source | Target |
| --- | --- | --- |
| Linked, no source request | `Agent will wait` in relation detail | `Starts before` with no live waiter count |
| Submitted, still syncing | `Checking assignment` | Count only confirmed waits |
| Waiting on several | `◌ Waiting · 2 left` plus individual rows | Each direct target sees this source once |
| API has closed its bead, lander still running | `◌ Waiting for API` | `● Finishing` when verified, otherwise existing live state |
| API succeeds | Normal launch confirmation or `◌ Queued`, then running | Ordinary Review, waiter suffix clears |
| API fails | `! API failed` with “Open API task” | Existing failure and redo controls |
| Relation edited after commitment to launch | `Applies next run` in detail | No retroactive change to running work |

**Visual direction.** Keep the existing muted small-cap relation pill, mini task checkbox, neutral arrow and pending tone. Put the state word beside the task it describes. Use a short unambiguous target title when it fits the six-word agent chip budget, otherwise use a count. Preserve the machine and missed-edit indicators. No spinner, new palette or second progress bar. Never collapse a still-waiting edge inside the closed-task `✓×N` group. Keep existing link clicks, Mod-click, hover preview and unlink controls. Make detail reachable by keyboard and tap, announce a changed summary once without moving focus, and test at 320 px, high zoom and in both themes. [WCAG on color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) and [status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) support those choices.

This extends Bob’s [current chip contract](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/docs/task-relations.md#10-chips), including a deliberate exception to its rule against waiting badges, scoped to **actual agent requests**. It borrows the paired directions of [GitHub issue dependencies](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-issue-dependencies) while keeping Bob’s own verbs. The human task stays available under its ordinary lane rules.

## Why the obvious implementations fall short

### A label already does something

The [chezmoi source](https://github.com/bbugyi200/dotfiles/blob/338581b9c2b298dd203c3033c83ccebc378bd3f8/home/dot_config/bob/config.yml#L264-L300) already lists `starts after` in `relations.successor_labels`. [Bob’s successor contract](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/docs/task-relations.md#20-successor-labels) offers the source when a supported gesture parks or completes the target. It can fire while the target agent is working. A parked task, a human checking a box and a successful agent delivery are three different events.

A real Bob prerequisite would change the source to Blocked, affect Today and make [dispatch qualification](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/scan.py#L309-L319) refuse it. Keep that independent. A source already blocked for another reason still gets the normal refusal. Never remove its prerequisites to enable an agent.

### A wait can name the wrong finish line

| Candidate | Useful behavior | Reason to avoid it as the release authority |
| --- | --- | --- |
| `%wait(bead=demo-3)` | Full IDs can route across enabled projects. Unknowns stay parked. | [Closed IDs](https://github.com/sase-org/sase-core/blob/5e4d03fbe0e10f5d045181a85ef1ea13951f0623/crates/sase_core/src/bead/read.rs#L441-L450) use status. A canceled bead is closed. Even a done close can precede host finalization. |
| `%wait(demo-3, target=session)` | Session success and default epic-follow handle real handoffs. | [Named waits](https://github.com/sase-org/sase/blob/bfc3ac45f41f0541f09c1870cd6332a0b2d9185b/docs/reference/macros/directive-launch.md#L124-L231) can follow a newer run. Epic closure still says nothing about the lander’s finalizer or the sponsoring return. A turn pin ends earlier. |
| Wait for a planner, lead or whole clan | Useful for a known stage | [Plan-row waits](https://github.com/sase-org/sase/blob/bfc3ac45f41f0541f09c1870cd6332a0b2d9185b/docs/reference/macros/directive-launch.md#L265-L273) can release at proposal. Research may need a linker. Planning research may still have an epic ahead. Ancillary media can also finish independently. |
| Insert a native bead dependency | [Approved admission](https://github.com/sase-org/sase-core/blob/5e4d03fbe0e10f5d045181a85ef1ea13951f0623/crates/sase_core/src/bead/approved_launch.rs#L467-L479) already holds for active local dependencies. | The [active blocker query](https://github.com/sase-org/sase-core/blob/5e4d03fbe0e10f5d045181a85ef1ea13951f0623/crates/sase_core/src/bead/read.rs#L265-L305) treats missing and closed targets as satisfied. It lacks the delivery result, and exposing another project’s ID can leak context. |
| Wait on the target’s Review chip | Cheap and visually simple | Review can include partial delivery. A stale note may survive a redo. Human acceptance is a separate action. |

There is even a [research swarm wait parameter](https://github.com/sase-org/sase-research-artifacts/blob/12d91105b4f43b61b1307e3efb46a7c05a67f496/src/sase_research_artifacts/xprompts/research_swarm.md#L13-L19). Its [expansion](https://github.com/sase-org/sase-research-artifacts/blob/12d91105b4f43b61b1307e3efb46a7c05a67f496/src/sase_research_artifacts/xprompts/research_swarm.md#L220-L262) emits the external wait inside the researcher loop. The lead waits on the researchers, and can also run solo with zero researchers. A loop with zero members emits no external wait. Appending a directive to one prompt or waiting only in the lead could let other members read old code. Dispatching once after delivery covers every entry point and preserves all internal waits.

### Evidence from the current implementation

I passed nine synthetic cases through [`map_enforced_note`](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/enforcement.py#L275-L318). Every input bead was closed. These are results from the existing direct mapper in isolation, followed by the proposed decision. The surrounding harvest can apply additional checks.

| Host verdict | Resolution and return | Existing result | Release? |
| --- | --- | --- | --- |
| Settled | Done, `done` with evidence | Review | Yes |
| Settled | Done, `partial` with evidence | Review | No |
| Settled | Done, `done` with explicit no-evidence reason | Thin review | Yes |
| Settled | Done, `declined` | Declined | No |
| Settled | Done, missing return | Failed | No |
| Running | Done, `done` | Running | No |
| Finalizer failed | Done, `done` | Failed | No |
| Settled | Canceled, `done` | Failed | No |
| Unknown | Done, `done` | Checking | No |

The [partial-return test](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/tests/test_enforcement.py#L92-L119) makes this distinction intentional. Preserve Review as a human inbox. Use a stricter rule to authorize dependent work.

## Proposed contract

### 1. Make this a second, independent property of a label

Add one opt-in list to Bob’s existing configuration. Ship it empty. In the chezmoi-managed `home/dot_config/bob/config.yml` retain the existing list and add the second line below in the same mapping.

```yaml
relations:
  successor_labels: [starts after]
  agent_wait_labels: [starts after]
```

A label can trigger a successor offer, an agent wait, both or neither. No implication from one list to the other. The `plan.link_unblocked` toggle affects human offers alone. The [current parser](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/src/native/config/relations.rs#L284-L367) removes overlapping effect keys. Adding a fifth exclusive effect would disable the very combination we want. Give `RelationsConfig` a separate membership check and expose `waits_for_agent` alongside `offers_source` in the catalog, completion, preview and editor data. Deduplicate suggestions. Keep the existing close/merge overlap rules. Warn on an explicit wait plus cancel/complete/merge collision, leave those existing policies unchanged and refuse affected dispatch until fixed.

Use [`relation_label_key`](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/src/native/relation_labels/mod.rs#L54-L59) and Bob’s existing validation, including reserved mentions and chain labels. Trim, collapse whitespace, strip one trailing colon, lowercase. Hiding or using a one-off does not disable a configured key. Rename must warn about **both** config lists. The inverse phrase is display-only. Typing `starts before` into the other task is not equivalent to reversing the edge with the editor’s flip gesture.

Update [Bob’s copy](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/src/native/task_complete/relation_successors/copy.rs#L341-L395) and the [Obsidian copy twin](https://github.com/bobs-org/bob-plugins/blob/b7a3d8d133321bcadbc2535f855c0eeaba70c0c8/plugins/bob-navigation-hotkeys/src/305-relation-stage-copy.js#L187-L227) together. For a dual-purpose label replace “never blocks” and “nothing left to wait for” with scoped Today and Agent messages. When the target task is closed, say “Task closed · checking agent delivery” until verified. Keep the old copy for offer-only keys.

### 2. Let Bob identify the edges and sase-bob identify the runs

- **Bob CLI.** Start from [the request snapshot](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/docs/reference/json-outputs.md#L267-L307) and [its resolver](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/src/native/agents/requests/targets.rs#L69-L116). Read only managed `kind=links`, `origin=authored`, non-mention entries on the source with a configured key. Support alias labels accepted by the parser. Exclude prose, transclusions outside that grammar, copied context, nested tasks, dependencies, generated backlinks and mentions. A target resolves to a task locator with [agent stems from its own line](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/src/native/agents/requests/targets.rs#L262-L291). Keep missing, ambiguous, non-task and malformed candidates visible as diagnostics. A parser that drops a bad entry must report incompleteness instead of proving an empty set. Read Bob’s queued view, including across notes.
- **Contract.** Proposed `agent_wait_policy` envelope with version, normalized key set, validity and revision, plus per-request completeness and annotated relation targets. Include it for scans, single-task rereads and previews. Keep the policy out of signed task text and the exact recipe digest. When enabled, use a versioned requests contract that [an older bridge will reject](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/bob_client.py#L94-L104), for example v4. Keep v3 unchanged with the feature off. A bridge explicitly expecting waits must refuse v3 or incomplete data, even after a Bob downgrade. Use a capability requirement on dispatch hosts during rollout, never duplicate the labels in SASE config. A missing capability means a visible setup error.
- **sase-bob.** Parse typed fields in [`models.py`](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/models.py#L328-L425). Build a single index per pass from Bob’s agent list and the owning machine’s ledger. Verify the link belongs to that task, the origin is dispatch, the request, generation, project, bead and external reference agree, and the dispatch owner can verify the result. Resolve `next` chains with cycle detection. Reject multiple independent current assignments. The [existing lookup for linked context](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/linked_tasks.py#L447-L463) chooses the last usable link and tolerates missing data. That behavior is fine for reading material. Reusing it for scheduling would silently choose between agents. Turning off linked-task copies must leave scheduling intact.
- **Privacy.** Keep the graph, raw locations, assignment IDs and proofs local to the dispatch store. On a public source bead expose at most a generic launch restriction. Never emit another task’s title, path, project, agent name or return into prompts, gate text, logs or metrics through this feature. Existing [visibility checks](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/docs/dispatch.md#linked-tasks) still govern ordinary context. Use inert, length-bounded codes. Nothing from a label, note or alias becomes executable syntax.

### 3. Define “landed” once

Have harvest emit a small, durable delivery result for the **exact request generation** when evaluating its current facts. Factor the decision out of existing mapping code so the UI and scheduler share the same proof. Store the verified request identity, outcome, delivery role, host observation and any required child/report proof identifiers. Persist the success with the terminal ledger transition. Reconstruct older assignments only from the same verified evidence. A note reading “review” cannot backfill this record by itself.

**Common rule.** Require a matching, enforced sponsor bead closed with resolution `done`, a valid return whose outcome is exactly `done`, and successful host settlement of whoever delivered it. Reuse [`closed_done`](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/sase_api.py#L263-L289) here. The more permissive `finished` can include an open question awaiting its answer. Require actual answers for questions. A valid explicit no-evidence reason is sufficient where the mode permits it. Review and Accept can happen later. For a coding task, this means SASE’s delivery contract has succeeded. It makes no additional guarantee about production deployment or an arbitrary external merge.

| Target mode | Whose delivery matters |
| --- | --- |
| Direct or tale | Settled worker session after handoffs and finalizers. A direct request can become a plan. Check the validated issue tree before deciding. |
| Plan with child epic | Matching child closed done, its actual land session settled successfully, and the sponsoring Bob bead satisfies the common rule. Reuse [harvest’s land checks](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/harvest.py#L1279-L1429). Neither all phases complete nor a missing land record is sufficient. |
| Pure research | Settled publisher, ordinarily the lead or the configured linker, plus [verified canonical report evidence](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/enforcement.py#L343-L438). Ignore unrelated follow-on media. |
| Planning swarm | Follow the [recorded owner and takeover](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/docs/dispatch.md#plan-requests), normally the planner through tale or epic. Publishing the report alone cannot release the source. A recorded successful no-build decision is a delivered decision. Preserve historical ownership for older swarms. |

Use **all** distinct direct target generations, like the all-success condition in [GitHub Actions prerequisites](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs). Deduplicate by stable identity. Show the original direct relations. For A after B after C, A waits for B and B explains C. Avoid flattening that chain or leaking transitive context.

### 4. Wait at the last common point before authorization

```text
source tag → settle → qualify → reserve → draft → claim once
                                                    │
                             durable wait on target deliveries
                                                    │
                            recheck → normal gate or grant
                                                    │
                                        one launch → fan-out
```

1. **Qualify before spending.** Preserve [baseline, sync settling, ownership and normal refusals](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/docs/dispatch.md#intake). Resolve matching targets before reserve. A healthy target already claimed but awaiting approval is a valid assignment. For an unassigned open target, leave the source tag armed with “Assign the API task first.” Retry on assignment through the existing refusal/recheck path, including when only the target changed. Never auto-tag a target. If both tags arrive together, the upstream request can settle first. Detect self-edges and cycles among armed and pending tasks before binding, report the shortest useful loop, and never create a mutual wait.
2. **Reserve exactly once.** In the [ledger reservation transaction](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/ledger/store.py#L518-L585), store a normalized edge fingerprint and child rows keyed by source request and target generation. Keep pending/attention/released status separate from ordinary failures. Repeat on redo, recover the same set on replay. Revalidate when drafting and binding, independently of text-live-update settings. Use [Bob’s idempotent claim](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/docs/agents.md#L411-L440) unchanged. It consumes the tag, sets the ordinary In Progress lane, and makes the source link available even before execution. The waiting chip must disambiguate that lane immediately.
3. **Keep the ledger request claimed.** Pending waits suppress staging individual, batch and command-substitution gates, granting, and submission. Project them as queued with a wait detail. Never translate a normal dependency wait into a timed launch failure. [`_revoke_due`](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/launch_gate.py#L520-L541) can hand ordinary held work to triage after a day. Keep any unresolved wait protected even if another hold coexists. Waiting adds no gate, launch attempt, workspace lease, process, model usage, retry penalty or extra request charge. Ordinary tag admission counts once.
4. **Reconcile on the existing tick.** After processing cancellations, card actions and target harvest, re-evaluate dirty dependents with indexed lookups and bounded batches. Also sweep periodically for restart recovery. Use the same check in the short lane and every [LaunchDesk path](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/launch_gate.py#L477-L519). No sleeping worker or per-edge polling subprocess. Keep changed-note writes idempotent. One full tick of extra latency is acceptable.
5. **Release once.** Recheck source openness, ownership, Drop/cancel, recipe, route, visibility, writer, target identity and delivery set under the normal serialized decision path. Compare the saved fingerprint and current source request. If all pass, record release with a conditional update before making the request eligible for ordinary approval. A replay resumes at this boundary. Release grants no independent permission to launch. Keep [normal gate rechecks](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/launch_gate.py#L1205-L1253), approval, command-substitution confirmation, queue limits and launch-proof recovery intact. An approved grant can be submitted by [a separate admission job](https://github.com/sase-org/sase/blob/bfc3ac45f41f0541f09c1870cd6332a0b2d9185b/src/sase/scripts/_bead_task_triage_admission.py#L1-L27), so withholding an already-issued grant in Bob’s UI would be too late.
6. **Close the manual bypass.** An open bead can be launched [directly](https://github.com/sase-org/sase/blob/bfc3ac45f41f0541f09c1870cd6332a0b2d9185b/src/sase/bead/cli_work_task.py#L145-L173). Give guarded drafts a non-sensitive, versioned marker at creation. Require a positive, generation-bound release record at [shared submission](https://github.com/sase-org/sase/blob/bfc3ac45f41f0541f09c1870cd6332a0b2d9185b/src/sase/bead/task_launch.py#L145-L180) and direct work, before compilation or lease where applicable. Include triage, retry and restored grants. One design is a small generic SASE launch precondition with a read-only plugin lookup against the committed ledger, without taking the tick’s writer lock. Missing plugin, missing record, stale generation or unavailable owner must refuse. Keep shared decision logic in Rust with a thin binding and move the SASE core revision pin if adding that API. Do not put Bob parsing into core. Guarded work must never be handed to unguarded triage. If this safeguard cannot ship, queue **before drafting** as a reduced fallback so there is no independently launchable bead. That fallback sacrifices the normal agent link while waiting.

**Race to design for.** If the API redo and release arrive together, serialize the observed generation change against the release update. A redo recorded first wins. Once released, the client keeps its launch. A disconnected device’s unpublished edits cannot participate in that decision. Show the assignment and last synced time on the card. A delayed projection must never authorize a launch.

## Failure behavior and explicit scope changes

| Situation | Proposed behavior |
| --- | --- |
| Target already delivered, including an accepted or archived task | Proceed immediately on matching proof. Task closure alone, a manually closed task with no assignment, or a missing history requires inspection. |
| Missing link, manual bind without an enforced request, unreadable note, conflicting assignments | Before claim show one repairable refusal. After claim display Checking for transient uncertainty or “Check assignment” for a conflict. Never pick the last link or infer success from silence. |
| Pending question, plan approval, runner queue, or failed evidence read | Keep waiting. Surface the question on its owner only. Include the last verified time. Stale inputs never become progress by aging. |
| Partial, declined, canceled, dropped, failed or finalizer failure | No release. Show the cause and one deduplicated alert where action is needed. Allow a verified late correction or explicit redo. Keep Drop available on the source. |
| Target redo before release | Freeze on a pending change request. Follow only a verified supersession on the same task, atomically replacing the generation and invalidating old proof. Unrelated retags, moves without identity proof or multiple successors need inspection. |
| Source links or applicable policy change before release | Detect additions as well as removals, including an empty-to-nonempty change. Never silently weaken a wait. Show “Links changed · drop and request again.” An unchanged set survives title edits and reorderings under normal live-update rules. After release, relation changes and target redos apply to the next request. |
| Source dropped, canceled, closed or moved | Use existing [Drop and cancellation paths](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/docs/dispatch.md#card-reactions). Clear the projection, withdraw pending authority, and leave the target alone. A manual removal of the consumed tag cannot cancel a claim. |
| Dispatch owner elsewhere | Support different enabled projects under the same verifiable owner first. A foreign machine’s synced agent note alone cannot prove settlement. Explain the limitation before claim and allow retry on a supported owner. |

These are intentional adjustments to the brief. **The launch request waits**, so no SASE worker row exists until the dependency clears. **Success means delivery**, including finalization, without waiting for human acceptance. **The first release requires a verifiable assignment.** Unknown assignments cannot accidentally run in parallel. A separate, owner-attested cross-machine delivery feed can follow if needed. **Release is a one-way boundary** immediately before normal authorization, even if a human gate or capacity delay follows. Never stop running work because somebody edited a relation.

## Making the two views agree

Have Bob persist an optional, dispatch-only, generation-guarded wait detail on the **source agent note** through its existing bind/update boundary. Store bounded typed facts such as target agent-note stems, per-target state code, counts and observation time. Clear the live facts on release, supersession or Drop and retain one short history event. Persist no target prose. Include the detail digest in [note synchronization](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/launch_gate.py#L1013-L1031) so one target finishing can repaint a still-queued request. A text-only `progress` change is insufficient because [queued chip rendering](https://github.com/bobs-org/bob-plugins/blob/b7a3d8d133321bcadbc2535f855c0eeaba70c0c8/plugins/bob-ledger-tools/src/142m-agent-chips.js#L495-L572) treats progress differently from running work.

In Bob Ledger Tools, combine the [live relation index](https://github.com/bobs-org/bob-plugins/blob/b7a3d8d133321bcadbc2535f855c0eeaba70c0c8/plugins/bob-ledger-tools/src/146-relation-chip-model.js#L1-L32) with a reverse map built from [cached agent facts](https://github.com/bobs-org/bob-plugins/blob/b7a3d8d133321bcadbc2535f855c0eeaba70c0c8/plugins/bob-ledger-tools/src/271j-plugin-agent-chips.js#L172-L216). Update only affected chips as the metadata cache changes. Use the same model in [both views](https://github.com/bobs-org/bob-plugins/blob/b7a3d8d133321bcadbc2535f855c0eeaba70c0c8/plugins/bob-ledger-tools/src/282-plugin-relation-render.js#L1-L42), the Agent Card and the task-link summary. If mirrors are disabled, retain the target’s count and list of waiting tasks on its card. If a relation disappears mid-wait, the source card must still explain the pinned assignment. If an index lags, prefer “Checking” to a false “Ready.”

This avoids a second writer on the target, vault-wide scans during rendering, and a feedback loop through [task digests](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/src/native/agents/requests.rs#L474-L544). Leave the Agent Walk and Review counters untouched for machine waits. Keep real question and failure attention with the task that owns it. Explain the wait in the managed agent note for readers without the plugin.

## Delivery and verification

1. Agree on the Bob contract and vectors first. Pair normalized, hidden, alias, inverse, malformed and conflicting labels with matching Rust and Obsidian fixtures. Confirm the same `starts after` edge still offers the source on park, without releasing its agent. Test the editor flip from both ends and a stale generated mirror.
2. Add the guarded launch path, delivery facts, ledger migration, rerunnable claim and projections behind empty defaults. Extend scan/doctor with local-only reasons and counts. Start with preview on synthetic tasks. Verify older binaries reject enabled policy. Upgrade all dispatch owners and readers before adding the chezmoi key. On rollback, pause intake, drain or explicitly drop protected requests, then remove the key. Never reinterpret a pending row as unguarded.
3. Exercise direct, tale, epic, research with and without linker, planning swarm and zero-researcher **sources and targets**. Pause a lander after closing the sponsor, then fail its finalizer. Assert zero launched source members throughout. Repeat with success and assert exactly one source submission, a fresh checkout including the landed change, one claim, one pickup and no duplicate gate. Preserve authored recipe bytes, existing waits and swarm fan-out.
4. Add all-of, chain, cycle, unknown, cancellation, redo, edited-target, cross-project privacy and owner-mismatch cases. Restart between reserve, draft, bind, receipt, release and grant. Hold beyond the triage timeout and try direct bead work, grant replay, batch and individual gates. Verify the same denial everywhere. Test offline display, queued writes, keyboard/touch, folds and stale-cache recovery. Ask a reader to identify who waits, who needs an answer and what starts next from either task in five seconds.

**Research verification.** I inspected pinned source in Bob CLI, sase-bob, SASE, its matching core checkout, the research macro plugin, Bob plugins and the chezmoi configuration. I ran the nine-case mapper probe above and **159 selected existing tests passed** across [enforcement](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/tests/test_enforcement.py), [launch gates](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/tests/test_launch_gate.py), [grant reconciliation](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/tests/test_grant_harvest.py), [harvest](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/tests/test_harvest.py) and [linked tasks](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/tests/test_linked_tasks.py). The isolated run used Python 3.14, the research plugin from source, fake vaults and the available `sase-core-rs` 0.47.0 wheel. The inspected core source identifies as 0.47.2. These checks characterize existing behavior. The proposed feature and visual sketches have not been implemented or user-tested.

Relevant Bob decisions include `decisions:machine-owns-agent-request`, `decisions:queued-claims-land-on-edited-tasks`, `decisions:relation-label-hide-is-suggestions-only`, `decisions:relation-label-rename-rewrites-history`, `decisions:task-deps-are-depends-on-links`, `decisions:review-is-read-from-the-agent` and `decisions:task-text-stays-live-on-its-bead`. SASE’s `decisions:handoffs-end-through-host-completion`, `decisions:canceled-bead-stops-agents` and `decisions:rust-core-required` govern the handoff, cancellation and shared guard.

## Recommended solution

Keep **one relation with two independent uses**. Enable `starts after` as both a human successor offer and an agent wait. Claim the source once, show the wait on both tasks, and release the entire source launch only when every selected target generation has delivered successfully. The decisive acceptance test is simple. Close the API bead while its lander is still finishing. The client must remain visibly queued. Settle that lander successfully and the client can start, even if nobody has reviewed the API yet.

[All topics](../public_repositories.md)
