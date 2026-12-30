# Running any SASE swarm from a Bob task

> **Research query:** What is the best way to let a Bob task's `sase` block hold any SASE swarm (within reason, any
> prompt that launches several agents, including `---`, `%{ }` and macro swarms like `#research_swarm`, but not remote
> dispatch or `%repeat`), so the feature is intuitive, reliable and beautiful? When a swarm ends in parallel agents,
> should one configurable macro wait for them, consolidate their output and return the bead, or would you take a
> different approach? Critique the plan in general, clearly call out any justified adjustments to the requirements, and
> end with a recommended solution.

![Infographic titled "One swarm, one owner", labeled as a design proposal for Bob and SASE blocks. One prompt can start several agents, but only the owner returns the result to Bob. Keep the existing owner: in research, build, review, the review depends on every earlier step. Add a land agent: when research leads to build while an audit runs alone, build can finish last and still miss the audit, so a configurable land agent waits for both branches. Of 23,339 possible six-agent graphs with one agent in the last wave, 13,574, or 58 percent, left a branch out. What changes in Bob: two parallel attempts plus a land agent cost three runs, forks save diffs and the owner tests and commits once, and one task card shows progress and retries only the failed agent.](swarm_blocks_one_owner_infographic.png)

## Bottom line

**Verdict: build it.** The idea of a configurable macro that finishes the job is right. I'd change when it runs: add it
only when no single agent is left at the end. I'd size the work as **large**, in [five steps](#build-steps).

Everything rests on [one rule](#one-owner-per-swarm). **Every swarm has one owner, the agent that returns the task.** If
one agent already finishes last and depends on all the others, it is the owner. Otherwise SASE adds a *land agent* that
waits for the rest.

- **The fork isn't the only blocker.** [Six other things](#blockers-beyond-the-fork) stand in the way, and some blocks
  already lose work today.
- **The request needs [adjusting](#changes-to-the-request).** For example, SASE supplies the list of results and the
  macro only judges them. Forked agents save diffs, and the owner commits.
- **The [biggest risk](#commits) is the propose path**, which is cold. Prove it with a real two-agent run before
  building on it.
- **Keep launches off** until step 4 passes [its tests](#tests-before-turning-it-on).

## One owner per swarm

![Four swarm shapes, each ending in one owner. Steps in order: the reviewer owns the task and nothing is added. A fork of opus and sonnet: a land agent is added. A loose end, where research leads to build while audit runs alone: a land agent is added. A declared swarm, research_swarm: its final agent is already the owner.](swarm_blocks_one_owner__final-owners.png)

*The land agent is added only for the two shapes with loose ends. [Scalable version](swarm_blocks_one_owner__final-owners.svg)*

**Why "last wave" isn't enough.** An agent can be alone in the last wave without having waited for everyone. I
checked every possible ordered wait graph of up to six agents. At six, 58% of those with one agent in the last wave
(13,574 of 23,339) left someone out. Real prompts are simpler, but the failure is silent. The correct test is just as
cheap: count the agents that nobody waits for. If there is exactly one, it depends on all the others.

## What it would feel like

![A proposed three-part flow. Write: a task with a two-line sase block. Check: a preview listing opus, sonnet and an added land agent. Follow: one card that moves from Running to Needs you to Review, or to Failed with a retry.](swarm_blocks_one_owner__final-experience.png)

*A mockup of the proposal. The block stays exactly as written. [Scalable version](swarm_blocks_one_owner__final-experience.svg)*

To decide how the results are combined, end the block with your own step. It becomes the owner, and nothing is added:

```text
%{%m:opus | %m:sonnet} Fix the cache.
---
%wait
Pick the smaller diff that includes a regression test.
```

**Is it worth the cost?** A two-way fork costs three runs instead of one. That suits hard fixes, reviews and designs, and
is wasteful for routine tasks. The preview should always lead with the number of agents.

## Blockers beyond the fork

Is the fork really the only blocker? No. The launch code is closer than expected: its
[plan type](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_types.py#L52)
already holds any list of agents plus one owner, and `bob-cli` stores the block as
[plain text](https://github.com/bobs-org/bob-cli/blob/525aa8ab516fdfa1c6131a202cd9ca0c19d78c8e/src/native/note_tasks/sase_blocks.rs#L1).
But six other things stand in the way. I checked each one in the code or with a test.

| Blocker | What I found |
| --- | --- |
| **Some blocks already lose work** | `#sase/reads` plans four agents, but a block [compiles it as one worker](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_sase_block.py#L128), which [keeps only the first step](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/macro/_processor_render.py#L159). Script guards (`%if::`) and `%proc` also compile as one worker. |
| **The planner looks in the wrong project** | From another project, `+sase #sase/reads` plans one agent instead of four, because swarm expansion [loads macros without a project](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/macro_swarm.py#L252). A preview built on it would be wrong. |
| **Saved diffs can overwrite each other** | Files are [named by change and time, to the second](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/workflows/commit_utils/workspace.py#L77). With both saves in the same second, the second replaced the first. |
| **A bare `%wait` misses variants** | After a fork it waits for [only the last one](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/multi_prompt_launch_execution.py#L549). |
| **Tracking assumes research** | `sase-bob` follows several agents [only in research mode](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/harvest.py#L1557). In any other swarm, a failed member would leave the card waiting. |
| **Anyone can return the task** | [`sase bead return`](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/cli_crud_return.py#L19) doesn't check who is calling, so a member could replace the owner's result. |

## Changes to the request

| Requested | Recommended | Why |
| --- | --- | --- |
| Insert the macro at the end of the swarm | **Only when several agents are left** | A chain and `#research_swarm` already have an owner. Another agent costs a run and can overrule it. |
| A configurable macro | **A macro tag, `land_task`**, with a built-in `#bd/land_task` | Epics already [work this way](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/macros.py#L1). Tag your own macro to replace it everywhere, or write a last step to replace it once. |
| Consolidate the output "somehow" | **SASE supplies [a list of results](#results-and-the-land-agent).** The macro only judges them. | Today a waiting agent gets [transcripts and artifacts](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/templating.md#L36), but no outcomes, commits or diffs. |
| Any swarm | **One project, with a known number of agents** | See the [exceptions below](#exceptions-for-now). |
| *Not mentioned* | **Forked agents save diffs. The owner [commits](#commits).** | Two attempts at the same fix must not both land. |
| *Not mentioned* | **One plan approval per task** | `%{%m:opus \| %m:sonnet} #plan` would otherwise ask twice. |
| *Not mentioned* | **A bare `%wait` waits for the whole previous step** | It's what people expect, and it makes the [example above](#what-it-would-feel-like) work. |
| *Not mentioned* | **A limit of eight agents**, for hand-written swarms only | One line can start dozens. |

### Exceptions for now

`%repeat` and `%dispatch` (as requested), `%if::` scripts, `%proc`, several projects, standalone `#!workflow`, a
`$(command)` that could add agents, and a declared swarm mixed with other agents. Each refusal should say what to do
instead. `%if(should_run=false)` is fine, unless it leaves no agents.

## How it should work

### Names

`%id:impl` becomes `<bead>.impl`, so two tasks never clash. The added agent is `<bead>.land`, like an epic's. Every agent
gets the task text. Only the owner gets the return instructions, and SASE refuses a return from anyone else.

### Results and the land agent

Add a `wait.results` list with one entry per agent the owner depends on, including indirect ones: name, model, outcome,
final reply, artifacts, commits, saved diffs, plan file and output variables. The built-in macro then follows what it
finds:

| Agents produced | The land agent |
| --- | --- |
| Diffs | Picks one or combines them, runs the checks and commits once |
| Commits | Checks that they work together and fixes what doesn't |
| Reports | Writes and registers one report, noting where they disagree |
| Plan drafts | Proposes one plan |
| Answers | Gives one answer and says where the agents differed |

If the agents conflict and the task doesn't settle it, the land agent returns `partial` and names the choice.

### Commits

Agents from `%{ }` use the existing [`#propose`](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/vcs/commit-workflows.md#L106)
method. `---` steps commit as they do today, because later steps build on them. An explicit `#commit` or `#pr` wins.

> **Biggest risk:** the propose path is cold. I found 27 uses, the last in August. The setting also
> [applies to every repository](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/finalizers/commit_repair_stitch.py#L487)
> a run touches, so a report bound for the research repository would become a diff too. Limit it to code repositories,
> and prove it with a real two-agent run before building on it.

### Preview and launch

Both use SASE's own [planner](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/launch_slots.py#L129).
Launch plans again and holds if the agents, owner or destinations have changed. Up to the limit, a swarm starts like
any other task. Above it, `sase-bob` asks through its existing
[single-task gate](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/ledger/rows.py#L466).

### Tracking

Extend the [research rules](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/enforcement.py#L341)
to every swarm: any member can raise `Needs you`, and a failed member shows at once. A swarm is not a new agent mode, so
`bob-cli` needs no changes. Its 40-character [progress field](https://github.com/bobs-org/bob-cli/blob/525aa8ab516fdfa1c6131a202cd9ca0c19d78c8e/docs/agents.md#L383)
fits `2 of 3 done · landing`.

## Where the four reports disagreed

All four said to build it, keep one owner and leave `#research_swarm` alone. These are my calls on the rest.

| Question | My call | Why |
| --- | --- | --- |
| **A member fails. Land anyway, or stop?** | **Stop, show `Failed`, and retry just that member** | Failure is rare: a researcher failed in 2 of 182 research swarms since October. Landing without a member needs a new kind of wait. Add that later if failures become common. |
| **How to fix a bare `%wait`?** | **Change it everywhere in SASE** | The alternatives were a new `%join` directive or a warning. In 49 macro files I found none that relies on today's behavior. |
| **Where does the macro setting live?** | **In SASE, as a tag** | SASE compiles the block, so the composer could use the same macro later. |
| **Is eight the right limit?** | **Yes, but exempt declared swarms** | 158 of the last 187 research swarms had eight or nine agents. A blanket limit would have stopped most of them. |
| **Fill in a macro's missing input from the task?** | **Not yet. Refuse and name the input.** | Guessing is convenient but easy to get wrong. |

## Recommended solution

Build the [one-owner rule](#one-owner-per-swarm) on SASE's planner, and add a land agent only for loose ends. Keep
launches behind `bob_sase.swarms.enabled`, off until step 4 passes its tests.

### Build steps

| Step | What ships | Where | Size |
| --- | --- | --- | --- |
| **0. Stop the losses** | Refuse blocks that would run as the wrong thing. Give saved diffs unique names. | `sase-core`, `sase` | Small |
| **1. Preview** | Plan in the task's project. Show agents, owner, added agent and refusals. Add the [glossary term](#glossary-term). | `sase-core`, `sase`, `sase-bob` | Medium |
| **2. Hand-off** | `wait.results`, the bare `%wait` fix, and a proven propose path. | `sase-core`, `sase` | Medium |
| **3. Launch** | Compile any supported swarm, `#bd/land_task`, one plan approval, the limit, and the return check. | `sase`, `sase-bob` | Large |
| **4. Track** | One card per swarm, `Needs you` from any member, failure and retry. | `sase-bob` | Medium |

Steps 0 to 2 are useful even if the rest waits. The owner rule belongs in `sase-core`, so the preview, launcher and
editor always agree.

### Tests before turning it on

1. Two forked agents save diffs in the same second, and both survive.
2. The "loose end" shape gets a land agent, and the audit reaches it.
3. One member fails. The card says so, a retry starts only that member, and the land agent then runs.
4. A launch stops halfway. The retry leaves one agent per role and one return.
5. Canceling the task during landing stops every agent.
6. A member that tries to return the task is refused.
7. A private task is refused if any member could write to a public repository.
8. `#research_swarm` behaves exactly as before, with and without a planner.

### Glossary term

SASE defines *macro swarm* but not *swarm*. Suggested strand:

> **Swarm:** one prompt that launches two or more agents, through `---`, `%{ }`, several project tags or a macro that
> expands to them. An agent session counts once, however many turns it takes. A swarm that runs for a bead has one owner,
> which returns the result.

## Open questions

| Question | Default |
| --- | --- |
| Should forked agents save diffs instead of committing? | Yes. If [step 2](#build-steps) can't prove the propose path, support forks only for answers, reports and plans at first. |
| Can one plan approval ship in step 3? | Yes, when `#plan` applies to the whole fork. Refuse it inside one branch. If moving it proves hard, ask for a last step with `#plan`. |
| Should the land agent have its own model setting? | Not at first. Use the task's default model. A custom macro can set its own. |
| Does this need to wait for the `%repeat` and remote-machine removals? | No. Both are refused here either way. |

## Evidence and limits

The question this report set out to answer: should a Bob task's `sase` block accept any prompt that starts several
agents? If so, how should those agents end in one result?

- **Tested, without launching agents:** planning 20 prompts, compiling eight blocks, checking nine against the block
  rules, the overwritten diff (in temporary repositories, with the clock fixed), and the wait graphs. The graph counts
  match an earlier count by one of the four researchers.
- **Counted from local records:** swarm sizes, failures and uses of propose. A restart under the same name can hide an
  earlier failure, and research swarms may fail less often than coding ones.
- **Read but not run:** commits across several repositories, retry while the owner is waiting, and moving `#plan`.
- **From one report, not repeated:** a prototype that found an owner for 14 of 15 swarm shapes using SASE's current plan
  checks. The other was two copies of `#research_swarm`, whose agents got the same names.
- `land_task`, `wait.results` and `bob_sase.swarms` are proposed names.

## Sources

**The four reports:** [cdx](swarm_blocks_one_owner__cdx.md) · [cld](swarm_blocks_one_owner__cld.md) ·
[grk](swarm_blocks_one_owner__grk.md) · [gem](swarm_blocks_one_owner__gem.md)

**Related:** [Can a Bob task run any SASE macro?](../bob_macro_agnostic_recipes.md) ·
[Block guide](../sase_blocks_user_guide.md) ·
[Block design study](../sase_macro_code_blocks/sase_macro_code_blocks__final.md) ·
[All topics](../public_repositories.md)

[sase-bob](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/sase_block.py#L514) · 2026-12 · Public research edition
