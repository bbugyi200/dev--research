# Who finishes a Bob task when the SASE block is a swarm?

[sase-bob fan-out rule](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/fanout.py#L17) · 2026-12 · Research perspective

**Build this.** A Bob task should be able to hold the same multi-agent prompt the SASE composer already accepts, and still end with one assignee and one return. The mechanism in the request — insert a closer whenever the last clan wave has more than one agent — accepts the wrong prompts and rewrites the ones that already have an owner.

Expand the block with the launch planner SASE already uses. The returner is the one agent whose waits cover every required sibling. Add a closer only when the prompt ends on an uncovered fork, show that closer before anything starts, and leave the vault fence byte for byte as the author wrote it.

## What a swarm is

SASE's glossary defines [Macro Swarm](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/multi-agent-prompts.md) and nothing named swarm. A macro swarm is a macro body whose top-level `---` separators, outside fences, launch one agent per segment. Literal `---` in a user prompt is the same splitter, and the glossary calls that a generic multi-agent prompt. `%{...}` alternation is a third expander: one prompt becomes one agent per branch, and several alternations multiply. A project cluster (`+bob-cli +sase`, or `%{+bob-cli | +sase}` at the start of a prompt) can launch one complete swarm per project.

Those are all swarms in the sense that matters here: one launch plan, more than one agent. A `%repeat` chain is serial copies of one prompt. A `%dispatch` sends work to another machine. A `%proc` unit is a process. An epic clan is several prompts launched separately. None of those is a swarm for this feature.

A clan wave is a dependency layer, and the glossary is explicit that a wave is a layer rather than a barrier. Later waves may start while earlier agents are still running. "The last wave has one agent" is a picture of the layer sizes. It is not a statement that one agent waited for the work.

## What a SASE block can launch today

Bob stores the fence as opaque bytes. The payload revision is the exact text, and Bob does not interpret SASE grammar ([`sase_blocks.rs`](https://github.com/bobs-org/bob-cli/blob/525aa8ab516fdfa1c6131a202cd9ca0c19d78c8e/src/native/note_tasks/sase_blocks.rs#L1)). sase-bob asks sase to analyze the block, then accepts one of two shapes ([`decide_sase_block`](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/sase_block.py#L514)):

- One worker. The agent is named after the task. `%id` and `%clan` are rejected because the compiler owns that name.
- One declared swarm: a single top-level macro whose `task_dispatch` field says how to pass the brief and the bead id. `delivery_kind` must be `research` ([`task_dispatch.rs`](https://github.com/sase-org/sase-core/blob/a30b832148033f957d0d21cd79022d0734f8386f/crates/sase_core/src/macro_catalog/task_dispatch.rs#L124)). The macro's body supplies the agents. Exactly one of them binds the bead ([`work_sase_swarm.py`](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_sase_swarm.py#L467)).

Raw `---` is an error: "Raw top-level `---` fan-out is unsafe in a SASE block. Use a declared swarm so each segment has a deterministic owner." Raw `%{...}` is the same kind of error ([`analyze.rs`](https://github.com/sase-org/sase-core/blob/a30b832148033f957d0d21cd79022d0734f8386f/crates/sase_core/src/editor/sase_block/analyze.rs#L819)). `%repeat` is rejected. `%dispatch` is rejected again in sase-bob even when analysis would otherwise succeed. A swarm-tagged macro with no `task_dispatch` is an error. Two declared swarms, or a declared swarm plus a worker or a separate `#plan`, are errors.

That gate is the right safety rail for a compiler that can only name one owner inside a macro that already lists its members. It is a poor steady state. `#research_swarm` works because its author already picked `.final` or `.plan`. A two-model review, a three-step pipeline, and a hand-written team all fail the same diagnostic, for different reasons.

The composer can already list every agent a prompt will start, without launching any. [`plan_launch_slots`](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/launch_slots.py#L1) expands macro swarms, then `%repeat`, then `%{...}`. Typed admission plans `%if` and `%proc`. Bob's block compiler does not use that plan. It special-cases `task_dispatch`. The earlier study of macro-agnostic recipes reached the same conclusion: share the planner, keep one assignee, and add a combining agent only when the author needs one ([`bob_macro_agnostic_recipes.md`](../bob_macro_agnostic_recipes.md)).

## Where the requested closer goes wrong

The request says the missing piece is a swarm that ends in a fork, and the fix is a configurable macro appended to that swarm. The macro would wait for every forked agent, consolidate whatever they produced, and return the bead. Three prompts show why "last wave, then always append" is the wrong rule.

**A fork.** `%{%m:opus | %m:sonnet}` followed by the task is two agents and no waits. Both sit in wave 1. A closer here is the right product: someone has to pick a result and return the bead once.

**A reviewer that waited for one variant.** Document order is a fan-out, then a segment with bare `%wait`. Bare `%wait` means the previous segment, and when that segment fans out the wait binds the last child only ([multi-agent prompts](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/multi-agent-prompts.md#L18)). The reviewer is alone in the last wave, so the wave test would hand it the bead. One variant would finish with nobody reading it. The earlier study hit this with model variants and a reviewer. Appending another closer behind that reviewer would hide the mistake and pay for a second synthesis.

**A research swarm that already named its owner.** `#research_swarm` binds `.plan` when `plan=true`, otherwise `.final` ([bead work](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/work-units/bead-work.md#L132)). Image and audio agents can be sinks the lead does not wait on. The linker can be the publisher while the planner owns the bead. sase-bob already encodes that: tribe `research` binds once, on the planner if the launch has one, otherwise on the lead ([`fanout.py`](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/fanout.py#L23)). A closer that waits for every sink would hold the bead for image generation, and a planning swarm would grow a second owner beside `.plan`. A research-only swarm's report rarely settles the bead (`research_only` on [`ForBead`](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/for_bead.py#L72)). Waiting, synthesizing, and returning are three jobs. One appended macro that always does all three will close research the author meant to leave open.

Two more cuts. The vault fence is the author's recipe. Bob preserves those bytes through tidy, move, and archive. A closer that exists only in the launched prompt has to be visible in the dry run, or the task lies. And "be smart about several output types" is how a closer becomes a long prompt that reads transcripts, diffs, plans, and images the same way. The reliable version is a roster: each member declares what it produced, and the closer has a short rubric per shape.

## Adjustments to the request

These are changes to the requested behavior. Each one is load-bearing.

1. **Judge coverage, not the last wave.** The returner is the agent whose waits include every required sibling. Wave size is only a hint.
2. **Leave a declared owner alone.** A `task_dispatch` swarm that already binds exactly one member keeps that member. Do not append a closer to `#research_swarm`.
3. **Append a closer only when the prompt ends on an uncovered fork.** If the author already wrote a later segment, and that segment does not cover the fork, stop and name the missing agents. Offer `%join`. Do not hide a second agent behind their reviewer.
4. **Make the join visible.** `%join` is an authored directive. The default closer is inserted only in the launch plan, marked `added`, and never written back into the vault fence.
5. **Split join from return.** The returner is the only agent allowed to file the bead. A research-only swarm still does not close the bead. A plan's land agent can still be the one that returns later. Question tasks still follow Bob's rule that the agent drafts and a person files.
6. **Configure the rubric, and let the block override it.** The default macro is `bob/swarm_close`, set in sase-bob config. A block overrides it with `%join #some_macro` or with prose under `%join`. One global macro is enough because the roster tells it the shape. One global macro with no per-block override is not enough.
7. **Allow `%id`, `%clan`, and `%wait` in a generic swarm block.** They are how a pipeline names its owner. They stay forbidden inside a declared `task_dispatch` call, which already owns identity. `%repeat` and `%dispatch` stay forbidden.
8. **Refuse the cases that do not have one bead and one machine.** Listed below. "Any prompt SASE would accept" is wider than a Bob task can honestly own.
9. **Add the glossary strand for swarm.** Macro swarm stays the narrower term. Proposed text is at the end.
10. **Ship the dry run with the launcher.** The earlier study's preview phase is part of this feature. A swarm block that launches with no tree is the hazard the current diagnostic exists to prevent.

## Recommended solution

### The contract

One SASE block launches one swarm in one project on the claiming machine. The swarm has one returner. That returner is the assignee, the only agent with `SASE_BEAD_ID`, and the only agent whose prompt contains the return instructions. Every other member receives the quoted task and one line: it is not the owner, and it does not file a `bob-return` or call `#bob`. Cancelling the bead still stops the whole clan.

The compiler expands the block with the same steps as `plan_launch_slots`, in the task's project, with that project's macros. It then classifies the expanded agents.

| Expanded shape | Returner | Closer |
| --- | --- | --- |
| One agent | That agent | None |
| One `task_dispatch` macro, exactly one `bead=` bind | That member | None. Companions it does not wait on stay companions |
| One sink whose waits cover every required agent | That sink | None |
| One sink that misses some required agents | Nobody. Dry run names the gap and shows `%join` | None |
| Several required sinks, and the prompt ends on that fork | The closer | Added in the launch plan |
| The author wrote `%join` | The `%join` segment | Authored, so nothing else is added |
| Zero agents after static skips | Nobody. The bead stays unstarted | None |

Required agents are the expanded members that are not skipped by a static `%if(should_run=false)` and not marked aside. v1 has no aside marker: every launched agent is required, except companions of a declared `task_dispatch` owner. A later `%aside` can exclude a side branch (image, a broadcast) from the join without holding the bead. Until it exists, a raw side branch is part of the answer. Declared research swarms already encode the exception, which is why they must not go through the generic join.

`%join` on a segment means: wait for every required sink of the preceding plan, by concrete name, and this segment is the returner. Bare `%wait` keeps today's meaning, including "last child of a fan-out." Bob does not silently widen it. The fix the dry run offers is to write `%join` on that segment.

A prompt that both calls `task_dispatch` and uses `---` or `%{}` stays invalid. One structure owns the block.

### What the author types

A two-model fix, with no extra syntax:

```text
%{%m:opus | %m:sonnet}
Fix the flaky test in src/foo.py and add a regression test.
```

The dry run, before launch:

```text
task-14 · 3 agents · closer added
  task-14.cld    opus      variant
  task-14.cdx    sonnet    variant
  task-14.close            waits for both · returns the bead · added
```

A pipeline that already names the finish. Nothing is added:

```text
%id:impl
Implement the parser.
---
%id:tests
%wait:impl
Add the tests and return the bead.
```

```text
task-14 · 2 agents · tests returns the bead
  task-14.impl
  task-14.tests   waits for impl · returns the bead
```

A reviewer that missed a variant. Nothing launches:

```text
task-14.review waits for task-14.cdx only.
task-14.cld would finish with nobody to fold it in.
Write %join on the review, or wait for both names.
```

An authored join, when the default rubric is wrong for this task:

```text
%{%m:opus | %m:sonnet}
Fix the flaky test.
---
%join
Ship the smaller diff that adds the regression test.
```

`#research_swarm` is unchanged. Its owner stays `.plan` or `.final`. The dry run says so and does not list a `.close`.

Names come from authored `%id` when it is concrete. Otherwise the compiler assigns `<task>.<suffix>` using the suffixes SASE already uses for models and branches, and `<task>.close` for an added closer. The preview is the moment those names become real. Launch re-expands and refuses if the names, waits, or returner differ from the approved preview.

### The closer

Ship `#bob/swarm_close` with sase-bob, next to `#bob` and `#for`. Config:

```yaml
swarm_join:
  macro: bob/swarm_close
  max_agents: 12
  hard_max: 24
```

`max_agents` counts the closer. Above it, the dry run asks. At `hard_max`, it refuses. Cartesian products count expanded agents. A block selects another macro with `%join #name`. A block with prose under `%join` uses that prose as the rubric and still receives the roster.

The compiler appends the roster as a fenced record on the closer's prompt. It is generated. The author does not write it.

```yaml
shape: variants   # variants | pipeline | team
bead: task-14
close: when_done  # or never, for research-only and keep
members:
  - name: task-14.cld
    model: opus
    required: true
    expect: [final_message, vars, commits]
  - name: task-14.cdx
    model: sonnet
    required: true
    expect: [final_message, vars, commits]
```

`shape` is `variants` when the agents are one prompt under `%{}`. It is `pipeline` when they are `---` segments with a chain of waits. It is `team` for everything else, including a macro body of role segments that has no `task_dispatch`.

The default rubric stays short.

- **Variants.** Judge each result against the task. If one meets it, return that one and name the others in the summary. If several meet it, return the smaller change. If they conflict and the task does not decide, return `partial` and leave the diffs unmerged.
- **Pipeline or team.** Read each required member in roster order. `done` is allowed only when every required member completed and the task's outcome is met. Otherwise `partial` or `declined`.

Reading order, with caps, is the whole of "be smart":

| Source | What the closer reads | When |
| --- | --- | --- |
| `sase var` values | The JSON the member published for waited agents | Always, under a size cap |
| Registered artifacts | Refs only, then `sase artifact read` for the ones the rubric needs | When the member registered a report, plan, or image |
| Commits | Sha, subject, and repo | When the host finalized a commit. The full diff only when there is one repo and one commit |
| Final message | The last message, truncated | When the member published no vars and no artifacts |
| Status | completed, failed, or skipped | Always |

A member's `bob-return` fence is a draft. The closer mentions it and files exactly one return of its own. Full transcripts stay out. Tool noise is why the cross-agent channel already exists ([output variables](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/multi-agent-prompts.md#L153)).

If a required member failed, the closer still runs, so the bead gets an explanation, and the rubric forbids `outcome: done`. If the closer fails, the bead stays `in_progress` and a retry starts the closer only when the required members are already done. The same shape rules bead work already uses for swapping a worker and a swarm stay in force.

`close: never` means the closer writes the synthesis and returns `partial` or files the report the swarm already asked for, and it does not close the bead. Research-only and `keep=true` set that. A returner that is itself a planner follows the plan contract: the bead stays with the planner, and the land agent of an approved plan returns later. The closer does not also return.

### Prompt injection

Declared research swarms put `#bob` in every member and suppress bind for everyone except the owner. That is why the first researcher can flip the card to running on the owner's behalf ([`#bob`](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/docs/macro.md#L59)). Keep that path for `task_dispatch`.

Generic segments must not all expand `#bob`. The compiler puts the quoted task on every member and the claim-and-return instructions only on the returner. A `#bob` the author pasted into the block is a second claim. Refuse it. The block is already the Bob task.

Mark the launch with the returner's name, stored beside the clan, and teach `is_fanout` to honor that mark. Tribe `research` remains the mark for today's swarms. A generic swarm must not pretend to be research: that tribe also selects research-only close behavior.

Put the members in one clan named after the task, declared by the returner, so the Agents tab shows one group and the bead chip sits on the returner. An added closer is `<task>.close`.

### What v1 refuses, and why

| Prompt | Why it stays out |
| --- | --- |
| `%repeat` | It is scheduled for removal. It is a serial chain with `STOP`, not a team. |
| `%dispatch` | It is scheduled for removal. The claiming machine is the only Bob writer. |
| `%proc`, and `%if::` script guards | Bead launch builds agent slots and skips the coordinator that evaluates guards and starts processes. A static `%if(should_run=false)` may drop its segment first. |
| `%{+a \| +b}` and `+a +b` clusters | One task bead has one project. A second project is a second task. |
| `$(...)` whose output could add agents | The slot planner already flags an uncertain count. Refuse until the count is stable. |
| A returner that is a multi-turn session | v1's returner is one agent turn, so the return has a single place to land. |
| Workflow steps that are `python` or `bash` and would have to be the owner | An agentless step cannot file the bead. Defer with the guard and process work. |
| More than `hard_max` agents | A Cartesian product is an easy typo. Twelve is the ask line. Twenty-four refuses. |

`%hold` may appear on a member. It does not create agents. The closer must not be held by the members it is waiting for.

A macro tagged `swarm` with no `task_dispatch` is an error today. Once the generic path exists, a body that is only `---` segments should compile as a team, and that error should retire for bodies the planner can expand. A `task_dispatch` declaration remains the way a macro names its owner, its plan bit, and its linker.

### Where the work lands

Bob-cli stays opaque. It keeps storing the fence and serving it on the request. It does not learn `%join`.

sase-core owns the new directive and the coverage check: sinks, concrete waits, and the distinction between a covering sink and a bare `%wait` onto the last child of a fan-out. The block analyzer stops calling raw `---` and `%{}` unsafe once a returner is proven, and it keeps the error when the proof fails. `%id` and `%clan` become legal in a generic block and stay illegal beside `task_dispatch`.

sase's `sase bead work` compiles a generic block through the slot planner, assigns the bead to the returner before dispatch, and rechecks the approved plan at launch. Declared swarms keep `compile_sase_block_swarm`.

sase-bob stops treating "not research" as "each member binds." The returner mark is the generic fan-out signal. Harvest, cancel, and retry follow that mark the way they follow `.final` and `.plan` today. The default closer macro and the config knob live here. The dry-run tree is part of scan and preview, in the same words `sase bead work --dry-run` prints.

### How to stage it

| Stage | What lands | Size |
| --- | --- | --- |
| 1. Name the returner | Coverage check and the dry-run tree. Raw fan-out still does not launch. The refusal names the missing waits instead of "use a declared swarm." | Medium |
| 2. Launch a covering pipeline | `---` blocks whose returner already covers the clan. One assignee, member prompts, clan, retry, cancel. Declared swarms unchanged. | Large |
| 3. Join an open fork | `%join`, the default closer, variant and team rubrics, budgets. This is the feature the request describes. | Large |

Stage 1 is the safety net and should merge before stage 3 launches anything. Stages 2 and 3 together are the task. Guards, processes, cross-project clusters, and `%aside` are follow-ups with their own beads.

### Glossary strand

Add `swarm` beside `macro-swarm`. Leave the macro-swarm strand as it is.

> A swarm is one SASE launch that expands to more than one agent, whether each agent is a single turn or a session. The expansion comes from a macro swarm (top-level `---` inside a macro), from top-level `---` in the prompt, from `%{...}` alternation, or from a project cluster that starts one complete run per project. The agents share one launch plan. In a Bob task they share one bead, and exactly one of them, the returner, may finish that bead.
>
> A swarm is not a `%repeat` chain, a `%dispatch` onto another machine, a `%proc` process, or an epic clan whose members were launched as separate prompts.
>
> A macro swarm is the narrower case: the macro body itself is split on `---`. A declared swarm is a macro swarm that also carries `task_dispatch` and names its returner with `bead=` on that member's `%id`. Any other swarm takes its returner from the agent whose waits cover the required members, or from a `%join` segment added so that one agent does.

Suggested aliases: none. Do not alias swarm to macro swarm.

## Why this is the design to build

The product request is sound. People already write swarms in the composer. The block should accept those prompts, and a Bob task should still have one outcome a person can review. The current special case will grow one macro at a time, and handwritten `---` and `%{}` will stay illegal for a reason that a coverage check can retire.

I would ship the dry-run tree, the covering-sink rule, and a visible `%join` with a roster-driven closer. I would leave `#research_swarm` on the path it has. I would keep `%repeat`, remote dispatch, script guards, processes, and cross-project clusters out of this task, for the reasons in the table. The closer's intelligence belongs in the roster and the two rubrics, where a failure has a defined outcome, and the vault continues to show the recipe the author actually wrote.

## Evidence

Read-only against sase `b71b8f12`, sase-core `a30b8321`, sase-bob `b56aa123`, and bob-cli `525aa8ab`. No agents were launched. Line citations are those revisions. The prior recommendation to share the planner and keep a single assignee is [`bob_macro_agnostic_recipes.md`](../bob_macro_agnostic_recipes.md).

## Change History

| Date | Author | Change |
| --- | --- | --- |
| 2026-12-30 | Grok | First draft. Coverage rule, visible `%join`, roster rubric, and the staged launch. |
