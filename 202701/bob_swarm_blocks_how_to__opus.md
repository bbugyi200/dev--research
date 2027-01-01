# Swarm blocks are on: how to use them

> **Question.** Are swarm blocks currently enabled? If so, how do I use them?

[bobs-org/sase-bob](https://github.com/bobs-org/sase-bob) · [sase-org/sase](https://github.com/sase-org/sase) · checked 2027-01-01

## Answer

**Yes, they are on, on all three of your machines.** They have been on by default since 2026-12-31 (sase-bob `7909972`), and nothing in your config turns them off.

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

## Pick a block

```mermaid
---
title: "Which block should I write?"
accTitle: "Choosing a swarm block"
accDescr: "Three questions lead to one agent, a fork, a fork with your own last step, or steps in order."
config:
  flowchart:
    rankSpacing: 22
    nodeSpacing: 24
    wrappingWidth: 260
---
flowchart TD
  Q1{{"`**More than one agent?**`"}}
  Q2{{"`**Same job for each?**`"}}
  Q3{{"`**Own rule for picking?**`"}}
  ONE["`**No fork**<br/>an ordinary block`"]
  STEPS["`**Steps**<br/>split by --- and %wait`"]
  FORK["`**Fork**<br/>SASE adds land`"]
  JUDGE["`**Fork and last step**<br/>your step returns it`"]
  Q1 -->|No| ONE
  Q1 -->|Yes| Q2
  Q2 -->|No| STEPS
  Q2 -->|Yes| Q3
  Q3 -->|No| FORK
  Q3 -->|Yes| JUDGE
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class Q1,Q2,Q3 decision
  class ONE,STEPS,FORK,JUDGE outcome
```

*Use a fork for several attempts at one job, and steps for different jobs.*

I ran each block below through the preview code with your live settings. All were allowed.

| You want | Block | Agents | Who returns the task |
| --- | --- | --- | --- |
| Two attempts | `%{%m:opus \| %m:sonnet}` | 3 | `land` |
| The same, shorter | `#m_opus_sonnet` or `#m_opus_codex` | 3 | `land` |
| Three attempts | `#m_swarm` | 4 | `land` |
| Two reports, merged | `#research #m_opus_codex` | 3 | `land` |
| Two draft plans, one approval | `#plan %{%m:opus \| %m:sonnet}` | 3 | `land` |
| Your own rule for picking | Example A | 3 | your last step |
| Build, then audit | Example B | 2 | `audit` |

The `#m_…` names are macros already in your SASE config.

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

In the capture panel, a one-line block goes under the task:

```text
Fix the cache @sase_bob^fix-cache %o:agent
  %sase: #m_opus_sonnet
```

## Check it, then watch it

1. **Before you tag it**, run `sase bob preview --task '<note>.md#^<id>'`. It lists the agents, or says what to change:

   ```text
   sase block · swarm · 3 agents · ✓ allowed
     1  opus    saves a diff
        sonnet  saves a diff
     2  land ◆  waits for opus and sonnet, commits, returns the task
   ```

2. **While it runs**, one Agent Card counts the agents: `1 of 3 done`, then `2 of 3 done · landing`, then Review.
3. **If an agent fails**, run `sase bead work <bead>`. Only the agents that failed or never started run again.

## Watch out for

- **`#plan` with a fork macro is broken.** `#plan #m_opus_sonnet` tells each agent to propose its own plan, and `land` proposes none. Write the fork out instead: `#plan %{%m:opus | %m:sonnet}`. Filed as `dev-5t`.
- **Cost.** A two-way fork runs three agents instead of one.
- **More than 8 agents** (`land` included) wait for you to choose Launch or Drop.
- **Refused:** `%repeat`, `%clan`, two projects in one block, `#plan` in only one branch, and `#research_swarm` beside other agents.
- **`#research_swarm` on its own still works.** It is a separate feature with its own setting.

## What is proven so far

The task behind this report used a swarm block, and it is the first one on any of your 363 Agent Cards.

| Part | Evidence |
| --- | --- |
| Settings and support | `sase bob doctor`: "swarm blocks are on; more than 8 agents ask first" |
| A real fork starts, and `land` waits | Seen in this run: two agents running, `land` waiting, card at `0 of 3 done` |
| Landing, retries, cancel, one plan approval | Automated end-to-end tests with scripted models. I read the list of tests but did not run them |
| A real code fork that ends in one commit | Not seen yet |

**Next step:** use `#m_opus_sonnet` on a small code fix. That covers the last row, which your open end-to-end test task still needs.

## Sources

- [Task swarms guide](https://github.com/bobs-org/sase-bob/blob/main/docs/dispatch.md#task-swarms) in sase-bob
- [Planning a block with several agents](https://github.com/sase-org/sase/blob/master/docs/reference/work-units/bead-work.md#planning-a-block-with-several-agents) in sase
- [The commit that turned swarms on](https://github.com/bobs-org/sase-bob/commit/7909972c12c34d6f066931037aa317522101f474)
- Versions checked: sase-bob `660d4fd`, sase `9821c26973`
