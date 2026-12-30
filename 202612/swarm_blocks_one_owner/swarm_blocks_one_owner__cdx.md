# Swarms in SASE blocks · Who returns the result?

[sase-bob](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/sase_block.py#L475)
· 2026-12 · Public research edition

**Build it.** A Bob task should be able to say “review this from two angles” in one line
and get one answer, one evidence list and one place to see what needs attention. Keep
the familiar SASE prompt. Let SASE decide when the work is ready to combine. Let a
configurable macro decide how to explain it.

The tempting shortcut is to count agents in the last wave. **That can lose an entire
branch.** It can also add an unwanted agent to a research swarm that already knows who
delivers. I would add a finishing agent automatically for an ordinary fork, show its
cost before launch, and reuse an existing agent that already waits for everything it
needs.

## What the author sees

For a task asking whether a cache is ready to ship, the whole proposed block could be
this short.

````markdown
```sase
Review the cache for %{correctness | latency}. Give one reproducible test.
```
````

In the Task Card, keep **As written** selected. Put a short launch summary below
**Writes**, separate from the exact bytes being saved.

```text
As written                                      Ready
2 agents → 1 answer                             3 agents
Finish   Bob synthesis · added automatically
Scope    +demo · private                        Details
```

Assume this task is a Bob question. Generic labels should come from facts the host
knows, such as “2 agents → 1 finisher”. Show “Answers in Bob” on a question. For a plan,
say “Proposes a plan” and show how many agents start **before approval**. Never infer
the job from prose. The detail view lists each branch, model source, dependencies,
output destinations and delivery role in authored order. A generated row uses a muted
**Added** label. On narrow screens put the count first, then stack the role and reason.
Keep text labels readable without color. No synthetic prompt appears in the note, undo
history or saved recipe.

An author who wants the last word can write it using ordinary SASE syntax.

```text
%id:check %{data=[[Check cache invalidation]] | time=[[Measure warm reads]]}
---
%wait:check.data,check.time
Recommend ship or hold. Explain the more important risk first.
```

I checked the two base prompts with SASE’s planner. The first expanded to two agents and
the second to three. I also checked the explicit and bare waits with a synthetic
[batch predecessor](https://github.com/sase-org/sase-core/blob/9c5844c2e8ae3419b9aac95065855a86c88e6e8f/crates/sase_core/src/agent_launch/fanout.rs#L157-L198).
The added finisher and UI are design proposals.

For the named version the preview says **3 agents · your last step answers**. There is
no fourth model call. With just `%wait` on the last step, show **4 agents · added a
finisher** and a precise hint, “This step waits only for check.time. Add check.data to
combine both here.” Keep the original wait intact. An independent stage may be
intentional.

[The Task Card](https://github.com/bobs-org/bob-plugins/blob/4386d105fefe6efd1d12b4c2ccc8d4108af66ca5/docs/task-card.md#L369-L411)
already supports As written, editing in the note, estimates and a saved-recipe check.
Its
[eligibility code](https://github.com/bobs-org/bob-plugins/blob/4386d105fefe6efd1d12b4c2ccc8d4108af66ca5/plugins/bob-navigation-hotkeys/src/319g-task-card-agent-check.js#L60-L79)
currently identifies a swarm from research mode. Use the new preview’s actual members
and delivery role instead. Preserve the simple workflow picker for recipes it can edit
safely. Show an estimate on unsaved drafts. For a new swarm, allow saving during an
outage but require a current preflight before any start. If the displayed agent count or
finisher changes after an early Enter, clear the queued action and show the change.

Keep one task link. Send `Swarm · 1/3`, then `Swarm · 2/3 · Combining` through Bob’s
existing
[40-character progress field](https://github.com/bobs-org/bob-cli/blob/f8155577232794dbfe501858e13bc3e1f981e738/docs/agents.md#L383).
Count settled required agents, including the finisher, once per logical role. The
[chip](https://github.com/bobs-org/bob-plugins/blob/4386d105fefe6efd1d12b4c2ccc8d4108af66ca5/plugins/bob-ledger-tools/src/142m-agent-chips.js#L346-L368)
already shortens text, and the
[Agent Card](https://github.com/bobs-org/bob-plugins/blob/4386d105fefe6efd1d12b4c2ccc8d4108af66ca5/plugins/bob-ledger-tools/src/142n-agent-card-model.js#L163-L181)
carries the full line. Use the existing states and shapes. A real gate outranks
progress, stale data ages into Checking, and **Failed · 1 of 3** should open the failed
role’s reason and route to recovery. No flashing diagram, raw task excerpt or per-branch
notification is needed.

## Why the last wave fails

Imagine A checks correctness, B checks latency, and C summarizes B. C can finish before
A. SASE displays A and B together, followed by C alone. Nothing made C read A. This is
exactly what a
[bare wait after an alternation](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/multi-agent-prompts.md#L12-L27)
means. The last launched child is its sole predecessor.

I enumerated every subset of the possible forward edges in a fixed order of two through
six agents. I projected each through
[SASE’s Rust clan wave function](https://github.com/sase-org/sase-core/blob/9c5844c2e8ae3419b9aac95065855a86c88e6e8f/crates/sase_core/src/clan_waves.rs#L103),
then independently walked backwards from the last member. All nodes were required. No
retries, ghosts, special waits or external dependencies were present.

| Agents | Graphs | One member in last wave | Of those, missed at least one agent | Covered all work |
| -----: | -----: | ----------------------: | ----------------------------------: | ---------------: |
|      2 |      2 |                       1 |                                   0 |                1 |
|      3 |      8 |                       6 |                                   3 |                3 |
|      4 |     64 |                      45 |                                  24 |               21 |
|      5 |  1,024 |                     724 |                                 409 |              315 |
|      6 | 32,768 |                  23,339 |                              13,574 |            9,765 |

These exhaustive synthetic cases test the rule. They say nothing about how frequently
real prompts take each shape. At six agents more than half the apparent single finishers
miss work. Even a perfectly computed wave display answers the wrong question.

Use a directed edge from producer to consumer only when the bound dependency guarantees
the producer’s required work has finished. In a finite acyclic graph of such edges,
every path can be extended until it reaches a node with no outgoing edge, called a sink.
A unique sink therefore covers every node. With several sinks, each is independent of
the others for delivery. A linear scan plus reverse traversal suffices to check
coverage. Keep the separate runtime checks for success, output quality and authority.

## What actually works today

The [earlier study](../bob_macro_agnostic_recipes.md) identified a split between composer
planning and Bob compilation. I tested that split again on the revisions linked here.
The following are read-only results, independent of its sample.

I used
[the launch planner](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/launch_slots.py#L129-L166)
with and without `approval=True`,
[the bridge’s real intake decision](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/sase_block.py#L475-L577)
and
[dry-run task compilation](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_sase_block.py#L81-L201).
I used isolated SASE state, the
[compiler fixtures](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/tests/test_bead/work_sase_block_helpers.py#L199-L224),
[synthetic Bob requests](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/tests/test_sase_block.py#L41-L86),
enabled capability fixtures, and the installed `sase-core-rs` 0.47.4 binding. The two
planner counts agreed on all 27 inputs. Of 19 multi-agent inputs, Bob refused 16 and
compiled three as single workers. This sample exercises generic prompts. I examined the
shipped research contract separately in source and
[captured-launch tests](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/tests/test_bead/test_work_sase_swarm_real_plugin.py#L114-L162).
No live agents, predicate scripts, processes or vault writes were used to test recipes.

| Synthetic input                                                                                   |         Planned agents | Bob result today                                                   |
| ------------------------------------------------------------------------------------------------- | ---------------------: | ------------------------------------------------------------------ |
| Two prose segments                                                                                |                      2 | `raw_segment_separator`                                            |
| Three named steps, complete and incomplete joins                                                  |                 3 each | `user_identity_directive` first                                    |
| A two-way variant, either parenthesized alias, model variants, or a one-branch with/without group |                 2 each | `raw_fan_out`                                                      |
| Independent two-way groups, nested three-way group, or correlated pairs sharing branch IDs        |                4, 3, 2 | `raw_fan_out`                                                      |
| Two variants followed by a bare wait                                                              |                      3 | `raw_fan_out`                                                      |
| Two project tags                                                                                  |                      2 | `multiple_projects_in_sase_block`                                  |
| `#pair` with body `One`, separator, `Two`                                                         |                      2 | Direct, one worker. Inline expansion retained only `One`           |
| `#trio` with two named workers and a named-wait summary                                           |                      3 | Direct, one worker. Extracting directives then hit duplicate `%id` |
| `#lenses` containing a two-way alternation                                                        |                      2 | Direct, one worker. Inline expansion left the alternation literal  |
| Two variants before `#pair`                                                                       |                      3 | Refused. SASE varies only the first embedded step                  |
| Sole static false segment / process with explicit working directory                               | 0 / 0 plus one process | Both compiled a direct-worker prompt                               |
| Inline-code variant or fenced separator and variant                                               |                 1 each | Direct, one worker as intended                                     |

I stopped at planning and directive extraction. The static false prompt became empty
during extraction. A script guard also compiled direct and extraction removed its script
from the model text. The
[bead adapter](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/launch_cwd_bead_work.py#L124-L145)
assumes one concrete agent per segment. It cannot substitute for
[typed admission](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/directive-syntax.md#L401-L426).
The
[inline renderer](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/macro/_processor_render.py#L155-L160)
selects the first segment of a swarm by design. A safety fix can ship immediately. If a
supposedly single-worker block expands to several agents, zero agents, a guard or a
process, require a supported plan or refuse before claim.

## One launch plan, two decisions

### 1. What will run?

Keep
[Bob’s fence parser](https://github.com/bobs-org/bob-cli/blob/f8155577232794dbfe501858e13bc3e1f981e738/src/native/note_tasks/sase_blocks.rs#L100-L169)
unchanged. The machine is separate from the payload revision.
[Capture](https://github.com/bobs-org/bob-cli/blob/f8155577232794dbfe501858e13bc3e1f981e738/src/native/capture_language/sase_block.rs#L1-L9)
already treats the recipe as opaque. Keep one live block and one claim. Logged recipes
stay inert. Bob’s choice of request owner still applies even though remote SASE dispatch
is outside this feature.

Have SASE export a versioned plan shared by the composer, block preview, grant and gate
checks, and bead work. Start with the existing expansion order and
[per-segment fan-out](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/multi_prompt_launch_plan.py#L60-L103).
Extend it with bound dependencies and launch identities. The count alone lacks these,
and
[the preview](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/launch_slots.py#L74-L94)
can be inexact or omit reusable units. Keep the existing catalog and runtime adapters in
SASE. Put deterministic graph validation, coverage and eligibility in Rust with PyO3
bindings and advance
[the CI pin](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/sase-core-revision.txt).
Keep the bridge responsible for Bob-specific consent and delivery.

Concretely, replace the
[optional research-only plan](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_sase_block.py#L60-L70)
with an ordered list of launch slots and a separate delivery record. Keep `direct`,
`plan` and `research` as delivery modes. A swarm is a property of the work, so any mode
can have several agents. Feed the same resolved slots into
[launch selection](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/cli_work_task.py#L342-L376),
environment assignment and retry. Use the fast bead launcher only after proving each
submitted segment now describes exactly one concrete agent and every deferred wait still
has the right predecessor.

- **Route first.** Resolve the owning project from the request, any leading override and
  any existing-bead attachment. Then load its trusted catalog. Resolve defaults or
  report missing inputs at the source span. Parse frontmatter, protected literal
  regions, local helpers, aliases, recursive and embedded Markdown swarms, static
  conditions and variants using launch semantics. The
  [variant grammar](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/directive-composition.md#L265-L323)
  includes correlations, project clusters and model suffixes. Multiplying branch counts
  gives wrong answers.
- **Validate per expanded member.** Preserve names, keyed templates, forks, wait scopes,
  model choices and queue settings where they resolve safely. Default a missing project
  to the selected Bob project for every unqualified step and show this in preview.
  Reject conflicting explicit routes. Use the
  [stored model default](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/docs/dispatch.md#L98-L124)
  only for slots without their own selection or alias override. Apply duplicate-model
  errors per slot. Never copy one global model, worker macro, bead assignment or
  automatic plan marker onto all branches.
- **Preserve identity.** Allocate a stable logical slot per expanded agent before
  reservation. Keep authored display names and internally bind dependencies to slots,
  then to exact project, generation and launch artifacts. Use normal SASE name
  allocation and fail on occupied explicit names. Reject force-reuse, foreign session
  attaches, unresolvable references, self-waits, cycles and waits on the sponsoring
  bead. An anonymous member needs an identity too. Group by launch even without a clan.
  A generated finishing agent must sit outside any aggregate it would wait on.
- **Freeze the approved meaning.** Store the raw block digest plus a private, versioned
  launch record keyed by project, request, generation and final bead ID. Capture ordered
  slots, segment origins, dependencies, relevant catalog and config revisions, output
  stores, model requests, delivery policy and added cost. Exclude timestamps and fresh
  allocator names from the approval comparison. Store concrete bindings separately.
  Preserve the
  [reservation checks](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/block_reservation.py#L97-L159).
  Recheck at grant, gate, launch and recovery. Hold on drift even if the block text
  stayed identical. A retry uses the frozen record. A redo plans again. The ledger needs
  only identifiers, digests and safe facts. Keep raw prompts out of it.
- **Treat task content as data.** Inject the task, feedback and applicable instructions
  separately after resolving control syntax. Reuse
  [the distinction between quoted and followable sections](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_sase_swarm.py#L172-L246).
  Keep return instructions out of contributor briefs. Avoid injecting `#bd/work_task` or
  `#bob` into every slot. The
  [automatic binding logic](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/fanout.py#L1-L35)
  recognizes research specially and can otherwise treat each member as its own lead.
  Preserve live task updates, tag each output with the task revision it saw and require
  the finisher to reconcile later edits. If a change invalidates an earlier test, repeat
  it or say what is missing. Recipe edits during work apply to the next run.

The
[Rust analyzer](https://github.com/sase-org/sase-core/blob/9c5844c2e8ae3419b9aac95065855a86c88e6e8f/crates/sase_core/src/editor/sase_block/analyze.rs#L703-L731)
and its
[fan-out diagnostics](https://github.com/sase-org/sase-core/blob/9c5844c2e8ae3419b9aac95065855a86c88e6e8f/crates/sase_core/src/editor/sase_block/analyze.rs#L818-L848),
the bridge and
[post-render checks](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/_work_sase_block_rendered.py#L43-L93)
all need the same capability-aware policy. Replace blanket denials with validation
against the approved plan. Keep legacy callers strict. Preserve the detection of new
control syntax introduced by rendering.

### 2. Who may deliver?

Apply these rules in order.

1. **A declared delivery contract wins.** Today
   [`task_dispatch`](https://github.com/sase-org/sase-core/blob/9c5844c2e8ae3419b9aac95065855a86c88e6e8f/crates/sase_core/src/macro_catalog/task_dispatch.rs#L121-L141)
   supports research. Keep its exact prompt binding, required stores, planner and
   canonical-report checks. Treat a complete declared swarm as one delivery contract.
   Refuse an arbitrary mix of that contract with other delivery owners until it can
   explicitly export contributor-only results.
2. **An ordinary single worker stays single.** Preserve direct and plan behavior. Zero
   surviving agents is an actionable refusal, never a default empty worker.
3. **Reuse a suitable authored endpoint.** A unique required agent at the end of every
   path gets the delivery brief and access to all required results, including indirect
   predecessors. A terminal `#plan` gets the existing plan contract. Refuse competing
   task workers, explicit bead claims on contributors and multiple planners. Do not
   silently reassign someone’s declared owner.
4. **Otherwise add one finisher.** For an ordinary fork, synthesize a separate slot
   gated by every required endpoint. Pass results from **all** required workers. If a
   sole endpoint is explicitly constrained to a different output contract, offer the
   same separate finisher. Never infer incompatibility from free text. A user who needs
   an independent last step can use a policy that always adds one for generic teams.

The strongest counterexample to universal insertion is
[the shipped `#research_swarm` macro](https://github.com/sase-org/sase-research-artifacts/blob/65935e83821e11ed5a7f1015619ef59f3034febb/src/sase_research_artifacts/xprompts/research_swarm.md#L743-L755).
With both planning and linking, two branches can end independently after the lead. The
planner owns the task even when the linker is still publishing.
[Harvest explicitly switches to plan delivery](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/docs/dispatch.md#L2023-L2049).
Without a planner, the lead owns the bead and the linker, if enabled, is authorized to
return it after publication. Otherwise the lead delivers.
[Question routing](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/draft.py#L960-L985)
follows the same distinction. A new catch-all reviewer could delay a plan or answer
twice.

### What the finishing macro controls

Proposed settings, with illustrative names, belong in the bridge’s normal configuration.
The installed plugin supplies the default prompt.

```yaml
bob_sase:
  swarm:
    finish: auto
    finish_macro: "bob/finish"
    max_agents: 8
```

Use `auto` for uncovered branches, `always` for a separate review of generic multi-agent
work, and `explicit` to require an authored covering endpoint. Eight is a starting
budget to validate, including any added agent. This caps initial slots only. Successors
and spend need separate controls. Keep existing queue and capacity controls. On overflow
show the total, explain the extra slot and offer editing or an individual approval with
the revised budget. No truncation.

Resolve a trusted, prompt-only macro by name. Require exactly one agent body and reject
recursive expansion, changes to the graph or delivery authority, commands, extra
destinations and new identities or waits. Apply this check after expansion too. Freeze
the selected macro with the plan. Keep the required task context, output record and
delivery instructions host-supplied even with a custom macro. A missing or disallowed
macro blocks before launch. Use the normal model fallback for the added agent, with any
trusted model override previewed and costed. The default should answer four questions in
order. What do you recommend? What supports it? Where did the workers disagree? How can
the user check?

I differ from the earlier study on one default. Once generic swarm support is enabled,
an uncovered fork should include its visible finisher automatically. Asking the author
to name one every time defeats the terse variant syntax. At rollout, require approval
for newly executable recipes that formerly failed or collapsed, so an old tag cannot
silently multiply work.

## Make completion a host responsibility

A normal
[named wait](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/directive-launch.md#L127-L144)
can remain parked indefinitely on failure and can later resolve against a newer success.
A
[typed dependency](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/directive-syntax.md#L438-L449)
can instead release on a failed target. A turn wait can end before a session does.
Neither a last-child wait nor a whole-clan name gives us the result of this exact set of
required sessions. Preserve the author’s ordinary waits and add an independent host
check before the delivery turn starts.

Two useful precedents are
[AWS Step Functions’ per-branch output collection](https://docs.aws.amazon.com/step-functions/latest/dg/state-parallel.html)
and
[Argo’s explicit distinction between success, failure, skip and omission](https://argo-workflows.readthedocs.io/en/latest/enhanced-depends-logic/).
Borrow those semantics inside SASE. There is no need for another workflow service or an
expression language in Bob.

**Start once.** Reserve the full graph, delivery assignment and output scopes before
spawning. Persist an attempt per slot and record actual start evidence. Reuse
[task preclaim, publication and rollback](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/cli_work_task.py#L522-L679)
and
[admission journal concepts](https://github.com/sase-org/sase-core/blob/9c5844c2e8ae3419b9aac95065855a86c88e6e8f/crates/sase_core/src/agent_launch/admission.rs#L229-L283).
Preserve the original segment grouping when binding bare waits, even if the final launch
uses one materialized slot per segment. Otherwise a second variant may accidentally wait
on its sibling. Resolve bare waits before removing completed slots for retry.

**Account for a waiting owner.** Reserve and register the owner at launch, withhold its
provider call until eligible, and charge no model capacity while waiting. The current
[grant proof](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/scripts/_bead_task_triage_admission.py#L361-L395)
looks for assignment or completion evidence. A design that starts only unassigned
contributors and creates the owner later can look unlaunched. Extend proof and
[liveness](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_liveness.py#L135-L170)
to recognize this generation’s verified starts and pending owner. Reservation alone
proves no spawn. Cover both gate and grant paths. Harvest observes and reports, SASE
schedules.

**Keep one writer for the result.** Every slot receives
[launch-bead cancellation metadata](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/launch_bead.py#L1-L18).
Only the owner gets the assignment, following
[the research precedent](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_env.py#L126-L166).
Enforce the current authorized delivery attempt in host-owned state, including any
explicit transfer to a successor, planner’s coder, land agent or authorized publisher.
Check before Bob bind, answer, return, direct close and delegated close. Carry this rule
through recovery and check it again at mutation. A stale retry loses authority. This is
a new guard. Today
[an open bead’s return can be replaced](https://github.com/sase-org/sase-core/blob/9c5844c2e8ae3419b9aac95065855a86c88e6e8f/crates/sase_core/src/bead/mutation/return_record.rs#L27-L116),
and
[Bob writes an answer before recording the return](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/answer.py#L86-L121).
A prompt reminder or a harvest-time rejection comes too late. Preserve deliberate human
intervention.

**Observe all required sessions.** Extend
[batched host observation](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/host_completion.py#L83-L145)
with exact launch identities. Follow staged handoffs, monitors, gates and required child
execution through finalization. Apply a second check at delivery so a superseded result
can never answer. For generic teams all surviving members are required by default. Only
a declared contract may exempt a companion.

| What the host can prove                                                 | What happens                                                                                                                                                  |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Work running, queued, or a gate pending                                 | Report progress or Needs you. Keep all actionable gate identities, surface one at a time, resume through the existing host path                               |
| Snapshot incomplete, name reused, or recovery still pending             | Keep the last reliable observation without refreshing it. Check again. No delivery and no speculative launch                                                  |
| Required member failed and recovery exhausted                           | Stop dependent starts, settle independent work and show Failed with the blocked role. Keep useful outputs. No automatic success or indefinite parked finisher |
| Every required input settled successfully                               | Admit the one delivery attempt. Recheck current task text, evidence, owner and cancellation before any write                                                  |
| Authorized return recorded, required close and host finalizers verified | Apply the existing result mapping, including question and report checks. A recorded return alone cannot produce Review                                        |
| Human cancellation                                                      | Follow the existing stop policy and suppress all new starts, retries and deliveries. Ordinary task completion is a different event                            |

**Restore safely.** If an acknowledgment is lost, reconcile the exact artifact, run and
process identity first. An uncertain start stays held. Use a durable key for each start
and delivery attempt, with one atomic transition from pending to claimed. Recording the
same successful result again should return its receipt. A different result under the
same key requires review. A proven missing slot may be retried under a new attempt ID.
Invalidate downstream results that consumed a replaced attempt. Never redo a successful
external write to fix a lost acknowledgment. Respect
[partial-launch rollback](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/partial_launch.py#L28-L63)
and recorded stops. Reconcile a delivered answer by digest before resuming its return.
Keep one run bead and one Bob note per generation. A `#for` task targeting an existing
bead keeps
[the separate run link and close rules](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/work-units/beads.md#L287-L304).

## What the finisher reads

Give it a bounded, ordered record for each worker. Include logical role, exact attempt,
task revision, final host verdict, a short result or final-response reference, verified
commits and tests, registered artifacts, and any unresolved issue. Separate **host
facts** from **worker claims**.
[Wait metadata](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/templating.md#L31-L62)
and
[output variables](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/multi-agent-prompts.md#L201-L256)
supply useful inputs. Variables are visible metadata. Avoid copying private prose into
them. Read permitted artifacts by audited reference on demand. A workspace path, a
filename in chat and a model’s “tests passed” are insufficient proof.

| Worker output                                 | Combine it this way                                                                                                                                                                               |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Advice, reviews, proposed replies             | Compare recommendations against the task. Cite the strongest test, preserve dissent and state the missing decision. Never send a proposed reply                                                   |
| Code, patches or checks                       | Match each check to the revision it tested. Verify the final integrated revision. For conflicts, ask for a decision or hand off implementation via a plan. No automatic merging by the summarizer |
| Documents, data or media                      | Verify producer, revision, visibility and readable snapshot. Link distinct outputs, remove duplicates, and preserve declared canonical publication rules                                          |
| A plan or a question                          | Keep approval and question gates. The authorized finisher answers in Bob once, using its answer receipt. Only a person files the answer and finishes the Bob question                             |
| No usable evidence or conflicting conclusions | Distinguish a valid answer with no file, an honest partial result, a refusal and an execution failure. Ask when the missing choice matters. Never manufacture unanimity                           |

For the cache example, if one worker finds stale reads and the other measures faster
responses, the first line should be **Hold release. The cache serves the old value after
an update.** Follow with the reproduction, measured improvement and one retest. The
value is the decision the user can act on.

Honor
[the return limits](https://github.com/sase-org/sase-core/blob/9c5844c2e8ae3419b9aac95065855a86c88e6e8f/crates/sase_core/src/bead/wire.rs#L99-L105)
of 160 characters for the summary, 240 for verification and at most 12 evidence
references, or a reason for no evidence. Use a permitted private evidence index for
overflow. A subtle UI issue surfaced in a separate synthetic check of
[the enforced mapping](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/enforcement.py#L273-L340).
A settled, closed run with evidence mapped to `review` for both `partial` and `done`.
The missing-answer check failed only the latter. Show **Partial** explicitly on the card
when the recorded outcome is partial, retaining the Review lane for human inspection.
Never turn a failed execution into partial automatically.

## Scope adjustments and release criteria

- **Support prompts with a known set of agents first.** Include literal splits, static
  conditions, variants and their aliases, frontmatter with resolved inputs, named waits,
  and trusted generic macro swarms, including embedded compositions the launcher
  accepts. Count independent agent sessions and standalone agents. Sequential turns in
  the same session, native helpers and process-only work do not create another swarm
  member. Preserve declared research and planning recipes.
- **Begin with one owner machine and one project.** Exclude remote dispatch and
  repetition as requested. Defer project fan-out, dynamic guards, process dependencies,
  unbounded standalone workflows, external session attachment and command-generated
  topology. These need more than a known set of agents. Reject them precisely, including
  when hidden in macros. Preserve existing gated single-worker behavior where safe.
  Never evaluate a command during preview.
- **Protect the task and its destinations.** Recheck
  [all output stores](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/visibility.py#L163-L202),
  including linked checkouts and the finisher, before exposing task data. Unknown
  visibility or unbounded writes block launch. Scope private tasks to proven private
  destinations. Start generic parallel work with separate workspaces and one authorized
  integration writer per shared target. Support private snapshots or proposals from
  contributors. If independent writes cannot be isolated, block the recipe before spawn
  and explain how to sequence it. Preserve
  [commit expectations](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_env.py#L95-L124)
  on implementation roles. A synthesis-only role needs no artificial code change.
- **Define the term.** The SASE glossary has **Macro Swarm** and **Clan Wave** but no
  general **Swarm**. Suggested wording for the requested strand follows.

> A **swarm** is a single submitted SASE prompt that expands to two or more SASE agents.
> Each standalone agent or agent session counts once, whether they run concurrently or
> wait on one another. A macro swarm is one way to produce a swarm. A clan groups agents
> for display and coordination. A wave describes dependency depth.

I would size the local feature as **large**, with broader parity a separate project.
Ship the refusal fix first, then a read-only plan in
[`sase bob preview`](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/commands.py#L825-L856)
and the Task Card. Enable general launches only when the core, host and bridge agree on
the plan version and enforcement is available. Older versions should keep known recipes
working and decline unsupported teams. Avoid retrofitting active generations.

Before enabling it, compare the preview against captured launch requests, including
names, model sources, waits, stores, roles and bindings. Test the two cache examples and
the three-agent counterexample with the independent worker finishing last. Include a
one-branch split, nested and correlated variants, quoted task text containing fake
directives, a macro changed under an unchanged block, a skipped sole slot, a blocked
gate, a finalizer failure, and a planner with a concurrent linker. Inject crashes after
reservation, after one spawn, after answer write and after return. Race cancellation and
obsolete attempts against delivery. Assert one authorized result, no duplicate starts or
answers, no false Review, and no private content in diagnostics. End-to-end testing
remains for implementation.

Related reading includes the
[macro-agnostic recipe study](../bob_macro_agnostic_recipes.md) and
[All topics](../public_repositories.md).

## Recommended solution

**Use SASE’s launch planner, verify dependency coverage, and give Bob one authorized
result.** Reuse a qualified final worker, preserve a declared delivery contract, or add
one visible, configurable finisher for an open fork. Have the host track every required
session through settlement and supply the evidence. The author writes one prompt and
gets one answer they can check.
