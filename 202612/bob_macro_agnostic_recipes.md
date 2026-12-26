# Can a Bob task run any SASE macro?

SASE · Bob · December 2026 · Feasibility study

A Bob task can carry a **recipe**: a `sase` block that says how agents should do the
work. The **composer** is the prompt box in the SASE terminal app. This report asks what
it would take for a recipe to launch everything the composer can.

## Short answer

**It is medium-hard: one large epic, mostly in `sase`, `sase-core` and `sase-bob`.**
`bob-cli` needs little, because it stores the recipe without interpreting it.

- **Expanding the macros is the easy part.** The composer already uses a shared planner
  that handles swarms, splits, repeats and variants. Bob recipes don't go through it.
- **Tracking the result is the hard part.** A Bob task needs one agent that answers for
  it, a clear finish, safe retries and a limit on surprise launches.
- **Three cases already go wrong silently.** Fix those first, whatever you decide about
  the rest. They are filed as `dev-2b`.

![Coverage table. Bob recipes match the prompt composer in four of thirteen rows. Six are refused and three are accepted but then misbehave.](bob_macro_agnostic_recipes__coverage.png)

*Bob covers most single-agent recipes, but only one multi-agent recipe: the research
swarm. ([SVG](bob_macro_agnostic_recipes__coverage.svg))*

I also planned 48 recipes both ways. Fourteen of them start several agents in the
composer. Bob accepted two of those, and both were `#research_swarm`.

## Why Bob falls behind

Bob recipes have their own compiler, and it knows two shapes: one worker, or a swarm
macro that declares itself with `task_dispatch`. That declaration only allows
[research deliveries](https://github.com/sase-org/sase-core/blob/5e4d03fbe0e10f5d045181a85ef1ea13951f0623/crates/sase_core/src/macro_catalog/task_dispatch.rs#L124),
and only `#research_swarm` has one. The fix is to send recipes through the
[shared planner](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/agent/launch_slots.py#L128), then add what Bob needs on
top: an owner, the task's brief and launch limits.

```mermaid
---
title: "Where does Bob's path leave the composer's?"
accTitle: "Launch planning today and proposed"
accDescr: "Today the prompt composer expands a prompt with a shared planner while a Bob recipe goes through a separate compiler that allows one worker or one declared research swarm. The proposal sends Bob recipes through the shared planner and then adds an owner step."
config:
  layout: dagre
  flowchart:
    rankSpacing: 26
    nodeSpacing: 12
    wrappingWidth: 190
---
flowchart TB
  subgraph NEXT["Proposed: one planner"]
    direction TB
    C2["`**Composer prompt**`"] --> P2["`**Shared planner**<br/>Any mix of agents`"]
    B2["`**Bob recipe**`"] --> P2
    P2 -->|"composer"| L2["`**Launch**`"]
    P2 -->|"Bob"| O2["`**Bob envelope**<br/>Owner, brief, limits`"]
    O2 --> L2
  end
  subgraph TODAY["Today: two planners"]
    direction TB
    C1["`**Composer prompt**`"] --> P1["`**Shared planner**<br/>Any mix of agents`"]
    P1 --> L1["`**Launch**`"]
    B1["`**Bob recipe**`"] --> K1["`**Bob compiler**<br/>Knows two shapes`"]
    K1 -->|"worker"| L1
    K1 -->|"research<br/>swarm"| L1
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class C1,P1,B1,C2,P2,B2,L1,L2 focus
  class K1 risk
  class O2 outcome
  class O2 proposed
  style TODAY fill:none,stroke:#6B7280
  style NEXT fill:none,stroke:#2E7D4F
```

*Bob should plan recipes the way the composer does, then add its own rules in one step.*

I considered two other designs and would skip both:

- **Make every swarm declare `task_dispatch`.** Each new macro would need extra work, and
  `---`, repeats and variants would still be refused.
- **Start one agent that launches the recipe itself.** It costs an extra agent, needs a
  launch approval, and makes the real workers harder to track.

## The hardest open questions

The first three decide the design. The others limit the risk.

| | Question | Why it is hard | Recommended answer |
| --- | --- | --- | --- |
| 1 | **Which agent answers for the task?** | Bob links one agent and expects one answer. Many recipes have no obvious last agent. | Use the agent that names the bead, then the only agent nobody waits for, then a closer that Bob adds. |
| 2 | **When is the task finished?** | Helpers can fail or still be running when the answer arrives. | The owner's answer finishes it. List failed and running helpers beside it. Canceling stops them all. |
| 3 | **What does a retry launch?** | Agent names can be generated, and a macro may have changed since the first try. | Save the expanded plan and names before launching. Retry only the missing agents. A redo makes a new plan. |
| 4 | **What does each agent see?** | Today the brief goes to one worker or to the research prompt. | Give everyone the brief as quoted data. Only the owner gets the steps for returning an answer. |
| 5 | **Can a private task leak?** | An undeclared macro doesn't say where it writes. | Assume it can write to every store in its project. Run a private task only if all of them are private. |
| 6 | **How many agents may start unattended?** | Today's limits count requests, not agents. One recipe could start dozens. | Show the exact count in the preview. Ask first above six agents, or when the count can't be known. |
| 7 | **What do guards and processes mean?** | A guard can say no, and a process can't answer a task. | Require at least one agent. If the guard says no, close the request as canceled and give the reason. |

### Question 1 in detail

"The last agent owns it" is a good default, but it isn't enough alone. I tried it on 12
recipe shapes. It found a single owner in eight. The other four had several agents
finishing last, such as parallel prompts or model variants.

It can also pick the wrong agent. With images and audio on, `#research_swarm` ends with
its linker, but its lead writes the answer. So a recipe must be able to name its owner,
and that choice must win.

```mermaid
---
title: "Which agent answers for the Bob task?"
accTitle: "Proposed owner rule for multi-agent recipes"
accDescr: "An agent that names the task's bead owns the task. Otherwise the only agent nobody else waits for owns it. Otherwise Bob adds a closing agent that waits for every other agent."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 24
    wrappingWidth: 260
---
flowchart TD
  Q1{{"`**Does one agent name the bead?**`"}}
  Q2{{"`**Is one agent last?**`"}}
  A["`**That agent owns it**<br/>#research_swarm`"]
  B["`**The last agent owns it**<br/>#sase/reads, chains, repeats`"]
  D["`**Bob adds a closer**<br/>Variants, parallel prompts`"]
  R["`**One answer on the task**<br/>Others show as helpers`"]
  Q1 -->|"Yes"| A
  Q1 -->|"No"| Q2
  Q2 -->|"Yes: nobody<br/>waits for it"| B
  Q2 -->|"No: several<br/>finish last"| D
  A --> R
  B --> R
  D --> R
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class Q1,Q2 decision
  class A,B,D focus
  class R outcome
```

*Every recipe ends up with exactly one owner. The closer is an extra agent, so the
preview must show and count it.*

Here is what a two-agent recipe could look like. The reviewer is the only agent nobody
waits for, so it would own the task:

```text
Draft a fix for the login timeout.
---
%wait
Review the draft and correct it.
```

## Suggested build order

| Step | What you get | Where | Size |
| --- | --- | --- | --- |
| **0. Stop silent failures** | Undeclared swarms, `%if::` and `%proc` are refused with a clear message | `sase`, `sase-core` | Medium |
| **1. Shared planner and owner rule** | A preview that lists every agent. Swarm macros, `---`, `%repeat`, frontmatter and custom names all plan correctly | `sase`, `sase-core` | Large |
| **2. Tracking for any team** | Claim, progress, cancel, retry and finish work for any set of agents | `sase-bob` | Large |
| **3. Closer and agent limit** | Variants and parallel prompts work, and large launches ask first | `sase`, `sase-bob` | Medium |
| **4. Guards, processes, several projects** | Full match with the composer | All three | Large |

Steps 1 and 2 have to ship together. A recipe that launches but can't be tracked is worse
than one that is refused. Step 2 is large because `sase-bob` assumes a research team in
many places. For example, it only treats agents in the
[`research` tribe](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/src/bob_sase/fanout.py#L45) as one team. The way out already
exists: every launched agent
[records the bead](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/agent/launch_bead.py#L28) it was started for.

**My recommendation:** do step 0 now. Do steps 1 to 3 if you want to write multi-agent
recipes by hand or expect to add more swarms. Across the 16 enabled projects I found only
two swarm macros, `#research_swarm` and `#sase/reads`, so the gain today is mostly `---`,
repeats and variants. Leave step 4 until a real task needs it.

**Until then,** the docs describe a way to use any recipe: launch it from the composer and
put `#bob(<task>)` in exactly one of its prompts. That agent then owns the task. I didn't
test this live.

## What goes wrong today

- **Undeclared swarms lose agents.** Bob accepts the recipe as one worker, and the worker
  gets [only the text before the first `---`](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/macro/_processor_render.py#L159).
  A three-agent test macro became one agent told to "Draft a plan for login."
- **`#sase/reads` fails instead.** It plans four agents in the composer. In a Bob recipe it
  passes the checks, then stops on a duplicate `%id`.
- **`%if::` and `%proc` disappear.** Both are accepted, then stripped from the prompt. The
  worker would run even if the guard said no, and the process would never run.

## How sure am I?

| Claim | Basis |
| --- | --- |
| What each recipe plans or refuses | Tested with the planner and a dry-run compile |
| Undeclared swarms lose agents | Tested by expanding the worker's prompt |
| Guards and processes are ignored at launch | Code reading and a prompt-extraction test |
| Sizes, build order and recommended answers | My judgment |

Nothing was launched. "Works" in the first figure means the recipe passed the same checks
that Bob runs before a launch.

## Sources

All links point to the revisions I read.

- **SASE** · [Shared planner](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/agent/launch_slots.py) ·
  [Recipe compiler](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/bead/work_sase_block.py) ·
  [Swarm compiler and its one-owner rule](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/bead/work_sase_swarm.py#L464) ·
  [Bead launch path](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/agent/launch_cwd_bead_work.py#L57) ·
  [Guard check it skips](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/agent/launch_cwd_guards.py#L54) ·
  [Multi-agent prompts](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/docs/reference/macros/multi-agent-prompts.md)
- **sase-core** · [Recipe checks](https://github.com/sase-org/sase-core/blob/5e4d03fbe0e10f5d045181a85ef1ea13951f0623/crates/sase_core/src/editor/sase_block/analyze.rs#L617) ·
  [`task_dispatch` rules](https://github.com/sase-org/sase-core/blob/5e4d03fbe0e10f5d045181a85ef1ea13951f0623/crates/sase_core/src/macro_catalog/task_dispatch.rs#L124)
- **sase-bob** · [Dispatch and launch limits](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/docs/dispatch.md) ·
  [`#bob` and teams](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/docs/macro.md) ·
  [Research result handling](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/src/bob_sase/harvest.py#L2217)
- **bob-cli** · [Recipes are stored as written](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/docs/agents.md#L597) ·
  [One agent link per task](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/docs/agents.md#L436)
- **Earlier reports** · [SASE blocks: a user's guide](sase_blocks_user_guide.md) ·
  [SASE block design](sase_macro_code_blocks/sase_macro_code_blocks__final.md)

## Change History

| Date | Author | Change |
| --- | --- | --- |
| 2026-12-26 | Claude (Opus 5.6) | First draft, based on the code, docs and planning tests listed above |
