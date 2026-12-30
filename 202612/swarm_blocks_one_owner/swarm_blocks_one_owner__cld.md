# Should a Bob task be able to run any SASE swarm?

[sase](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_sase_block.py#L128) · 2026-12 · Public research edition

**Yes, build it.** Most of the launch code already works for any swarm. The idea of a
configurable macro that finishes the job is right too, with one main change: add it only
when the swarm has no single last agent, and let it run even if some agents failed.

The design rests on one rule:

> **Every swarm has exactly one owner: the agent that is assigned the bead and returns
> the result.** If the swarm already has a single last agent, that agent is the owner.
> If it has several, SASE adds one *land agent* that waits for them.

I'd size the whole feature as **large**, split into five steps that can ship separately.

## What happens today?

I planned 24 sample prompts with the composer's own
[read-only planner](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/launch_slots.py#L129).
It understood all of them. The block checker accepted single workers and
`#research_swarm`, and refused every `---` and `%{ }` prompt with
[`raw_segment_separator` or `raw_fan_out`](https://github.com/sase-org/sase-core/blob/a30b832148033f957d0d21cd79022d0734f8386f/crates/sase_core/src/editor/sase_block/analyze.rs#L830).

Behind that check, less is missing than it seems:

- **The plan type is already general.**
  [`ResearchPromptPlan`](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_types.py#L52)
  holds a clan, an owner and a list of prompts. Launch, rollback, partial retry and
  dry-run all read it. Only its name mentions research.
- **Cancel already reaches every member**, because
  [each launch records the bead](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_env.py#L126).
- **`bob-cli` needs almost nothing.** It stores the block as
  [opaque text](https://github.com/bobs-org/bob-cli/blob/525aa8ab516fdfa1c6131a202cd9ca0c19d78c8e/src/native/note_tasks/sase_blocks.rs#L1).

To test this, I wrote a throwaway compiler that names the agents, finds the owner and
adds a land agent when needed. SASE's current
[plan validator](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/bead/work_sase_swarm.py#L410)
accepted **14 of 15** swarm shapes. The failure was two copies of `#research_swarm`,
whose agents got the same names; each copy needs its own prefix.

**One existing bug matters now.** A macro that contains `---` but lacks the `swarm` tag
isn't refused. An [earlier study](../bob_macro_agnostic_recipes.md) found that it runs as one
worker and keeps only the first step. Fix that even if nothing else here is built.

## How is the owner chosen?

SASE expands the block, then looks at which agents wait for which. It does not look at
which segment was written last.

| The swarm | Owner | Agents added |
| --- | --- | --- |
| Is one macro that declares an owner, like `#research_swarm` | The declared one | 0 |
| Has one agent that nobody waits for | That agent | 0 |
| Has several agents that nobody waits for | A new land agent, `<bead>.land` | 1 |
| Ends with a land macro the author wrote | That land agent | 0 |

The second row is safe: if only one agent has nobody waiting for it, every other agent
leads to it. Waiting in a circle is refused.

| Block | Agents | Owner |
| --- | --- | --- |
| `%{%m:opus \| %m:sonnet} Fix the cache.` | 2 + land | land |
| Implement `---` `%w` Review | 2 | the reviewer |
| Two variants `---` `%w` Merge them | 3 | the merger |
| A, then B and C both waiting for A | 3 + land | land |

## What did I change in the request?

| Requested | Recommended | Why |
| --- | --- | --- |
| Insert one macro at the end of the swarm | Insert it **only when several agents are left** | A chain already has a natural finisher. A second one costs a run and can overrule the first. |
| It waits for all the forked agents | It waits until they have all **stopped**, and needs at least one success | Today a failed agent [parks its waiter](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/automation/scheduler-default-routines.md#L247) until that agent succeeds. One bad variant would stall the task. |
| It consolidates their output "somehow" | SASE hands it a **list of results**; the macro only judges | Scraping transcripts is slow and misses failures. |
| Any swarm | Leave out script `%if::`, `%proc`, several projects and standalone `#!workflow` | The bead launcher [skips the coordinator](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/launch_cwd_bead_work.py) that runs guards and processes. A bead belongs to one project. |
| *(not mentioned)* | **Variants propose; the land agent commits** | Two agents trying the same task must not both push. |
| *(not mentioned)* | **One plan approval per task** | `%{%m:a \| %m:b} #plan` would otherwise ask twice about the same work. |
| *(not mentioned)* | **A limit on agents per block** | One line can plan dozens of agents. |

`%repeat` and `%dispatch` stay refused, as requested. A static `%if(should_run=false)`
works.

The earlier study advised adding a combining agent only on request. I'd add it automatically: writing `%{a | b}` in a task that takes one result
is already the request. The preview must always show the added agent.

## How should the land agent work?

**Configuring it.** Add a `land_task` macro role with a built-in `#bd/land_task`. To
replace it, tag your own macro `land_task`. SASE already does this for
[epics](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/default_config.yml#L2636)
with `land_epic`. To steer a single task, write the macro as the last segment, and SASE
fills in the waits:

```text
%{%m:opus | %m:sonnet} Fix the cache.
---
#bd/land_task: Prefer the smaller diff.
```

**Waiting.** Add `%wait(<agent>, until=settled)`. An agent is settled when it succeeded,
failed, or can't start because something it needs failed. SASE already
[computes this](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/agent/launch_producer_settlement.py#L107)
for conditional launches, except for the last case. Airflow's
[`all_done_min_one_success`](https://www.astronomer.io/docs/airflow/airflow-trigger-rules)
rule works the same way, including that last case.

- **Some failed:** land what succeeded and name the failures in the result.
- **All failed:** fail the run without starting the land agent.
- **An agent waits for a person:** it isn't settled, so the task shows "needs you".

Waits that the author wrote keep today's meaning. If an implementer fails, its reviewer
shouldn't run. The task then shows which agent failed and offers a retry.

**Reading results.** Give the macro a `wait.results` list. Each entry has the agent's
name, model, outcome, failure reason, final reply, artifacts, commits, saved diff, plan
file and output variables. Today's
[`wait.artifacts`](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/core/artifact_context_query_facade.py#L47)
has none of the outcomes, commits, diffs or replies.

**Combining them.** The built-in macro follows the kind of output:

| Agents produced | The land agent |
| --- | --- |
| Saved diffs | Picks one or combines them, runs the checks, commits once |
| Commits | Checks that they work together and fixes what doesn't |
| Reports | Writes and registers one report, noting disagreements |
| Plan drafts | Merges them into one plan and asks for one approval |
| Answers | Gives one answer and says where the agents differed |
| A mix | Handles each kind, then lists what each agent contributed |

It returns the bead once, naming the choice and the reason.

**Who commits.** `%{ }` variants save a diff through the existing
[`#propose`](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/vcs_provider/plugins/_git_commit_dispatch.py#L356)
method. `---` segments commit as they do today, because later steps need the earlier
commits. An explicit `#commit`, `#propose` or `#pr` always wins.

> **Fix first:** saved diffs are
> [named by task and second](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/workflows/commit_utils/workspace.py#L73).
> From the code, two variants that finish in the same second would overwrite each
> other. I haven't reproduced it. Adding the agent's name to the file fixes it.

## What does the author write and see?

**Names just work.** The author can write `%id:impl` and `%wait:impl`. SASE turns them
into `<bead>.impl`, so two tasks never clash. Unnamed variants keep the short names the
composer already gives them, such as `sec` or `cdx`. Every agent also receives the task
text, so a block can be as short as `%{%m:opus | %m:sonnet}`.

**A bare `%wait` should wait for all variants.** Today it waits for
[only the last one](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/docs/reference/macros/multi-agent-prompts.md#L18),
which surprises people. Change it in the composer and in blocks together. Until then, the
preview should warn.

**The preview** shows the shape, the cost and anything SASE added:

```text
Swarm · 3 agents · 1 result

  opus     proposes a diff   ─┐
  sonnet   proposes a diff   ─┴─ land ∎   picks one, checks it, commits
                                 added by SASE
```

**The launch gate** adds one line to today's title and project:
`3 agents: opus, sonnet → land ∎`.

**The task card** has one status for the whole swarm, never one per agent:

| State | Card |
| --- | --- |
| Working | `1 of 3 done` |
| A member needs a person | `sonnet needs you` |
| Landing | `land ∎ is combining 2 results` |
| Done with a failure | `Done · opus chosen · sonnet failed` |

The Agents tab already marks an epic's
[last agent with `∎`](https://github.com/sase-org/sase/blob/b71b8f12ca40557da7c66206d70eac1d1f2fa857/src/sase/ace/tui/models/_agent_clan_waves.py#L168).
Using the same mark here keeps one visual language.

**Refusals say what to do.** For example: "`%proc` can't run from a task yet. Launch this
prompt from the composer with `#bob`."

## What did I rule out?

| Alternative | Why not |
| --- | --- |
| Always add the land agent | Wastes a run on every chain and on `#research_swarm` |
| Make the author name an owner | Reliable, but turns a one-line `%{a \| b}` into boilerplate |
| Require a declaration on every swarm macro | Never covers prompts written by hand, and today's [declaration](https://github.com/sase-org/sase-core/blob/a30b832148033f957d0d21cd79022d0734f8386f/crates/sase_core/src/macro_catalog/task_dispatch.rs) only supports research |
| Turn each swarm into an epic | Adds a bead per agent for what is one task |

**The main risk is cost, not code.** Each variant is a full run, and comparing them takes
another. I'd cap a block at eight agents, counting the land agent. Above that, it always
needs its own approval.

## Recommended solution

Build it in this order, behind a `modes.swarm` setting in `sase-bob` that starts off:

| Step | What ships | Where | Size |
| --- | --- | --- | --- |
| **0. Fix** | Refuse untagged macro swarms. Give saved diffs unique names. | `sase-core`, `sase` | Small |
| **1. Preview** | Show agents, owner, added land agent and refusals. Launch nothing new. | `sase-core`, `sase`, `sase-bob` | Medium |
| **2. Join** | `until=settled` and `wait.results`. Useful in the composer too. | `sase-core`, `sase` | Medium |
| **3. Launch** | Any supported swarm, `#bd/land_task`, variants propose, one plan approval, agent limit | `sase` | Large |
| **4. Track** | One status per swarm, "needs you" from any member, retry, cards | `sase-bob`, Bob clients | Medium |

Turn the setting on only after step 4. The rules for finding the owner belong in
`sase-core`, so the preview, the launcher and the editor always agree.

For tracking, `sase-bob` can probably follow the owner through its existing
[worker field](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/harvest.py#L4172).
It must stop assuming that every swarm is
[research](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/fanout.py#L49),
in both its mode and its clan lookup.

**Tests to pass before turning it on:**

1. One of three variants fails, and the task still lands and names the failure.
2. All variants fail, and the run ends without a land agent.
3. The launch is interrupted halfway. A retry starts only the missing agents, and the
   bead gets one return.
4. The task is canceled during landing, and every agent stops.
5. Two variants save diffs in the same second, and both survive.
6. A private task is refused if any member could write to a public repository.

**Add the glossary term in step 1.** SASE defines *macro swarm* but not *swarm*:

> **Swarm:** a prompt that launches more than one agent, through `---`, `%{ }` or a macro
> that expands to them. A swarm that runs for a bead has one owner, which returns the
> result.

## Decisions for the author

1. **Should variants propose instead of commit by default?** I recommend yes. If they
   commit, the land agent has to undo the loser's work.
2. **Should a swarm land when some agents failed?** I recommend yes, with failures named.
   Requiring all of them is safer, but one outage then blocks the task.
3. **Is eight the right limit?** It's a starting guess. The largest `#research_swarm` I
   planned used six.

## Evidence and limits

I read the code and docs of `sase`, `sase-core`, `sase-bob` and
`sase-research-artifacts`. For `bob-cli`, I read its decisions, its glossary and the
start of its block code. I launched no agents.

- **Tested:** agent counts, block checks, and names and ownership in the prototype. The
  validator doesn't check waits, so I left those out of its input.
- **Not tested:** saving diffs from linked repositories, commit rules inside a swarm, and
  tracking an ordinary swarm through `sase-bob`.
- **Least certain:** moving `#plan` from the variants to the land agent. If it proves
  hard, refuse it in step 3 and suggest a final `---` segment with `#plan`.
- **Proposed names:** `land_task`, `until=settled`, `wait.results` and `modes.swarm`
  don't exist yet.

[Earlier feasibility study](../bob_macro_agnostic_recipes.md) · [Block guide](../sase_blocks_user_guide.md) · [Block design study](../sase_macro_code_blocks/sase_macro_code_blocks__final.md) · [All topics](../public_repositories.md)
