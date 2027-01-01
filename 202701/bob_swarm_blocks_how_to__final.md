# How to use swarm blocks in a Bob task

> **Question.** Are swarm blocks currently enabled? If so, how do I use them?

[bobs-org/sase-bob](https://github.com/bobs-org/sase-bob) · [sase-org/sase](https://github.com/sase-org/sase) · checked 2027-01-01

## Answer

**Yes, they are on, on every machine.** They have been on by default since 2026-12-31
([`7909972`](https://github.com/bobs-org/sase-bob/commit/7909972c12c34d6f066931037aa317522101f474)).

To use one, put a fork in the task's `sase` block and tag the task `#agent`:

````markdown
- [ ] #task Fix the cache #agent
	```sase
	%{%m:opus | %m:sonnet}
	```
````

That starts three agents. `opus` and `sonnet` each do the task, then `land` picks or combines their work and returns one result. Every agent gets the task's text, so the block doesn't have to repeat it.

```mermaid
---
title: "What happens when I tag a task with a two-way fork?"
accTitle: "Life of a swarm block"
accDescr: "A tagged task starts two agents at once. Each saves its result. A land agent waits for both, makes one result and returns the task."
config:
  flowchart:
    rankSpacing: 28
    nodeSpacing: 40
    wrappingWidth: 260
---
flowchart TD
  TASK["`**Your task**<br/>#agent and a fork block`"]
  A["`**opus**<br/>saves its attempt`"]
  B["`**sonnet**<br/>saves its attempt`"]
  LAND["`**land**<br/>picks or combines them`"]
  DONE["`**One result**<br/>on one Agent Card`"]
  TASK -->|starts| A
  TASK -->|starts| B
  A -->|when done| LAND
  B -->|when done| LAND
  LAND ==>|returns the task| DONE
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class TASK,A,B focus
  class LAND decision
  class DONE outcome
```

*Two agents try the same task, and a third turns their attempts into one result.*

## Draft, preview, launch

1. **Draft.** Put the block directly under the task, and leave `#agent` off. A block inside a note or requirement does nothing.
2. **Preview.** Run `sase bob preview --task '<note>.md#^<id>'`. It lists the agents, or says what to change:

   ```text
   sase block · swarm · 3 agents · ✓ allowed
     1  opus    saves a diff
        sonnet  saves a diff
     2  land ◆  waits for opus and sonnet, commits, returns the task
   ```

3. **Launch.** Add `#agent` to the task line. One Agent Card counts the agents: `1 of 3 done`, then `2 of 3 done · landing`, then Review.
4. **If an agent fails**, run `sase bead work <bead>`. Only the agents that failed or never started run again.

The capture panel can write the block and launch it in one go. For a new task:

```text
Fix the cache @work^cache-fix %o:agent
  %sase: #m_opus_sonnet
```

For a task that already exists:

```text
@work+cache-fix %o:agent %sase: #m_opus_sonnet
```

Leave out `%o:agent` to save a draft.

## Pick a block

The `#m_…` names are macros already in the SASE config.

| You want | Block | Agents | Who returns the task |
| --- | --- | --- | --- |
| Two attempts | `#m_opus_sonnet` or `#m_opus_codex` | 3 | `land` |
| Three attempts | `#m_swarm` | 4 | `land` |
| Two reports, merged | `#research #m_opus_codex` | 3 | `land` |
| Two draft plans, one approval | `#plan %{%m:opus \| %m:sonnet}` | 3 | `land` |
| Your own rule for picking | Example A | 3 | your last step |
| Build, then audit | Example B | 2 | `audit` |

**Example A: your own last step replaces `land`**

```text
%{%m:opus | %m:sonnet}
---
%wait
Pick the smaller diff that includes a regression test.
```

**Example B: steps in order**

```text
%id:build Build it.
---
%wait
%id:audit Audit the change and fix what you find.
```

`---` starts a new step. A bare `%wait` waits for every agent in the step before it.

## Watch out for

- **Don't put `#plan` beside a fork macro.** `#plan #m_opus_sonnet` tells each agent to propose its own plan, and `land` proposes none. Write the fork out, as in the table. The bug is filed as `dev-5t`.
- **Cost.** A two-way fork runs three agents instead of one.
- **More than 8 agents**, `land` included, wait for you to choose Launch or Drop.
- **Refused:** `%repeat`, `%clan`, two projects in one block, `#plan` in only one branch, and `#research_swarm` beside other agents.
- **`#research_swarm` on its own still works.** It brings its own team and has its own setting.

## What was checked

| Claim | Evidence |
| --- | --- |
| Swarm blocks are on | `sase bob doctor` on each machine: "swarm blocks are on; more than 8 agents ask first" |
| The blocks above start the agents listed | Each one run through the installed planner. Nothing was launched |
| `#plan` beside a fork macro goes wrong | Same planner: the written-out fork gives one plan from `land`, the macro gives none. What happens at approval is inferred |
| The capture forms parse | `bob capture-parse` on both. Neither was saved |
| A fork starts, and `land` runs after it | Seen live: the task behind this report was a swarm, and its `land` agent wrote this page |
| Retries, cancel and one plan approval | Covered by automated end-to-end tests with scripted models, which were not rerun here |
| A code fork that ends in one commit | Not seen live yet |

**Next step:** try `#m_opus_sonnet` on a small code fix. That covers the last row.

## Where this came from

Two agents answered the question separately and agreed on the answer. This page replaces both reports.

- [The first report](bob_swarm_blocks_how_to__opus.md) supplied the table of blocks, the limits and the `#plan` bug.
- [The second report](bob_swarm_blocks_preview_guide.md) supplied the draft-first order and the capture form for an existing task. It recommends `#plan` before a fork but doesn't mention the macro bug.

Docs: [task swarms](https://github.com/bobs-org/sase-bob/blob/main/docs/dispatch.md#task-swarms) in sase-bob, [blocks with several agents](https://github.com/sase-org/sase/blob/master/docs/reference/work-units/bead-work.md#planning-a-block-with-several-agents) in sase, and [SASE recipes](https://github.com/bobs-org/bob-cli/blob/master/docs/capture.md#sase-recipes) in bob-cli. Versions checked: sase-bob `5c1c06c`, sase `9821c26973`.
