# Letting a new agent finish a failed Bob task

> **Research query:** What is the best way to make agents automatically re-claim Bob task beads when they are asked to
> work them or to implement the corresponding plans? Is this plan a good idea in general, or would you take a different
> approach? Clearly call out any justified adjustments to the requirements, and end with a recommended solution.

![Infographic titled "Rescuing a failed Bob task", labeled as a proposed design. SASE claims the same bead at launch, and the same Bob card follows the work. A takeover is allowed when the bead is open and SASE can prove the previous work stopped. The new launch is blocked when the bead is closed, a worker is active or waiting, or the evidence is unclear. The previous agent is never killed automatically. The card should go from Failed to Running to Review, and the card must be fixed before takeover is enabled, because a stale Failed card offers Run again, which can stop a healthy replacement](bob_failed_run_takeover_infographic.png)

## Bottom line

**Build it, with SASE doing the [claim at launch](#claim-at-launch) instead of the agent.** The new agent takes over the
same bead, and the same Bob card follows it. If the earlier agent is still alive, [refuse the new
launch](#who-may-take-over) and never kill the old one.

- **The claim alone isn't enough.** Today [the card asks only about the first agent](#what-goes-wrong-today). It says
  Failed even after a second agent has finished and returned the work.
- **The fix is smaller than it looks.** A prototype of about 50 lines in `sase-bob` corrected the card in the main
  takeover cases. It left two gaps, [listed below](#what-i-measured). `bob` and SASE each need one more narrow change.
- **Much of it exists.** `sase plan approve <plan>` already replaces a failed coder and refuses if one is running or
  finished. The plain `#coder:<plan>` that people type skips all of that, so [use the approve command until this
  ships](#until-this-ships).

## What goes wrong today

The plan file names its bead, but four things stop the new agent from taking over:

1. **`#coder:<plan>` ignores the bead.** The [macro](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/macros/coder.md)
   is one sentence of text, so the new agent isn't tied to anything.
2. **SASE refuses a second owner.** The [runner](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/axe/run_agent_runner_bead.py#L107)
   stops if the bead is in progress under another name, even when that agent is dead.
3. **The card follows the first agent.** For direct and plan runs, `sase-bob` always looks up
   [the original worker](https://github.com/bobs-org/sase-bob/blob/54071b50a43cab1e1731b5af1de4841db5253882/src/bob_sase/harvest.py#L3500).
4. **Failed can't go back to Running.** Both the [ledger](https://github.com/bobs-org/sase-bob/blob/54071b50a43cab1e1731b5af1de4841db5253882/src/bob_sase/ledger/states.py#L96)
   and [`bob`](https://github.com/bobs-org/bob-cli/blob/78fd7e28dab5a62bf9d2ad770e5fa7989f56a6a5/src/native/agents/note.rs#L1041) forbid it.

[The coder-routing diagram](#figure-coder-plan-lookup) contrasts today's text-only launch with the proposed lookup, which
would join the planner's session or attach the new agent to the plan's bead.

<div id="figure-coder-plan-lookup">

```mermaid
---
title: "How would #coder find the plan’s bead?"
accTitle: "Current and proposed routing for a typed coder request"
accDescr: "Today the macro supplies text alone. The proposal reuses plan approval lookup for task plans, joining the planner's session when possible and otherwise binding the launch to the plan's bead. Epic plans use the existing epic command."
config:
  layout: dagre
  flowchart:
    padding: 8
    rankSpacing: 14
    nodeSpacing: 12
    wrappingWidth: 260
---
flowchart TD
  subgraph NEXT["Proposed"]
    direction TB
    P["`**#coder**<br/>Plan prompt`"]
    L["`**Reuse lookup**<br/>sase plan approve`"]
    E["`**Suggest**<br/>sase bead work`"]
    Q{{"`**Can SASE join?**`"}}
    J["`**Join**<br/>Planner’s session`"]
    B["`**Attach**<br/>The plan’s bead`"]
    P -.->|"Task plan"| L
    P -.->|"Epic plan"| E
    L -.-> Q
    Q -.->|"Yes"| J
    Q -.->|"No"| B
  end
  subgraph NOW["Today"]
    direction TB
    T["`**#coder**<br/>Plan prompt`"]
    U["`**New agent**<br/>No bead`"]
    T -->|"Text only"| U
  end
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class T,U muted
  class P,L,Q focus
  class J,B,E outcome
  class P,L,Q,J,B,E proposed
  style NOW fill:none,stroke:#6B7280
  style NEXT fill:none,stroke:#3B78C2
```

_If the planner’s session cannot resume, the proposed `#coder` route would tie the new agent to the task plan’s bead._

</div>

One of the four reports checked real runs and found two such rescues in one morning. Both finished the work and both
cards still said Failed. In one of them, two replacements started minutes apart, and one spent about 2.5 hours on work
that was thrown away.

### What I measured

I replayed takeovers in `sase-bob`'s own test harness, first on current code and then with the prototype.

| Situation | Card today | With the prototype |
| --- | --- | --- |
| First agent failed, a second is working | Failed | **Running** |
| The second agent returns the work and ends | Failed | **Review** |
| First agent ended without a return, the second closes the bead but is still running | Review, **too early** | **Running**, then Review |
| A planning swarm's planner failed, and an agent not named `….plan` finishes | Failed | **Review** |
| The retry joins the first agent's session | Failed, then Review | Same: Running is **still missing** |
| The failure is over seven days old, and a second agent is working | Not replayed | **Still Failed** |

The prototype also left the card alone when it should. It stayed Failed for a dropped card and for an agent that wasn't
tied to the bead. Of 721 existing tests in the five related files, 720 passed. The other one asserts that Failed never
returns to Launched, which this feature changes on purpose.

## Changes I would make to the request

**Question:** When a Bob agent fails and someone asks another agent to finish the job, how should the new agent take
over the task bead? Is that a good idea, and what would you change?

| You asked for | I recommend | Why |
| --- | --- | --- |
| Agents re-claim automatically | **SASE claims before the agent starts.** An agent claims only when asked in plain words | In one real rescue, the agent first read the bead 72 minutes in |
| Kill or dismiss the old agent if it's alive | **Never automatically** | It may hold unsaved work or be waiting for your approval |
| Or tell the agent to abort | **Yes, but stop the new one, before it starts** | This prevents the duplicate and costs nothing |
| Re-claim the Bob bead | **Keep the bead, the card and the request** | The plan and any child epic name that bead |
| *(not asked)* | **Refuse if the bead is already done** | Otherwise finished work gets built again |
| *(not asked)* | **Leave Run again and Request changes as they are** | They mean "start over", which is a different wish |
| Bob beads only | **Put the launch rule in SASE for every task bead** | Nothing in it is specific to Bob |

## Who may take over

```mermaid
---
title: "May a new launch take over this bead?"
accTitle: "Takeover rule for a bead that already had a worker"
accDescr: "Three checks run before any model starts. A finished bead, a live worker, or an unproven end refuses the launch. Only a proven dead end lets the new agent take over the same bead."
config:
  flowchart:
    rankSpacing: 22
    nodeSpacing: 26
    wrappingWidth: 260
---
flowchart TD
  L["`**New launch**<br/>names a bead or its plan`"]
  Q1{{"`**Bead already closed?**`"}}
  Q2{{"`**Is anyone still on it?**`"}}
  Q3{{"`**Is the end proven?**`"}}
  R1["`**Refuse**<br/>show how it ended`"]
  R2["`**Refuse**<br/>name the worker, gate or epic`"]
  R3["`**Refuse**<br/>say what is unknown`"]
  T["`**Take over**<br/>same bead, same card`"]
  L --> Q1
  Q1 -->|Yes| R1
  Q1 -->|No| Q2
  Q2 -->|"Yes, or waiting on you"| R2
  Q2 -->|No| Q3
  Q3 -->|"No, or other machine"| R3
  Q3 ==>|Yes| T
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  class Q1,Q2,Q3 decision
  class T outcome
  class L,R1,R2,R3 muted
```

*Proposed rule: a new launch takes over only when SASE can prove that the earlier work stopped. Every other case ends
before a model runs.*

**Don't write a new "is it dead?" check.** SASE already has three. Use the core
[stranded-work verdict](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/core/stranded_work_facade.py#L117):
it covers pending approvals, monitors, handoffs, automatic recovery and child epics. Three details matter:

- **It waits two minutes after a crash.** A launch inside that window should say how long is left.
- **A finalizer failure is not a takeover.** Finished work may be waiting to land, so recover that first.
- **A hijacked agent that you parked still counts as alive.** The refusal should therefore suggest `sase agent kill`,
  or finishing `sase agent recover`. Hijacking and relaunching would be refused again.

## Where the reports disagreed

| Question | Decision | Reason |
| --- | --- | --- |
| New card, or the same one? | **Same card** (three of four reports) | A new card needs a ledger change and an edit to your task line. It also splits one job across two cards |
| Is a new attempt ID needed, with a reservation protocol? | **Not now** | The ledger already stores the worker's name and run. Replacing both was enough to follow the second agent in my replays |
| Is following the bead's assignee enough? | **For a running agent, yes**, if its own run names the bead. For a finished one, use the return | SASE records [who returned the work and in which run](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/bead/_project_mutations_return.py#L29), but `sase-bob` [drops both](https://github.com/bobs-org/sase-bob/blob/54071b50a43cab1e1731b5af1de4841db5253882/src/bob_sase/sase_api.py#L510) |
| Leave out planning swarms? | **Include their approved plans** | A failed planner with an approved plan is a likely rescue. Rerunning a failed research stage stays separate |
| Can a declined run be taken over? | **No** | The agent decided not to do it. Use Request changes |
| New `sase bob reclaim` command? | **No, extend `sase bob claim`** | One command is easier for agents to pick correctly |

## Recommended solution

Make this one epic, shipped in this order. [Step 1](#credit-the-agent-that-finished) is useful alone.

### Credit the agent that finished

**Step 1:** `sase-bob`, small.

- Read `recorded_by` and `run` from the return. If the first worker failed, judge the card by the agent that returned
  the work, and only after that agent has settled.
- Send a planning swarm's bead down the plan path whenever the swarm had a planner. Today the
  [route depends on a `.plan` name](https://github.com/bobs-org/sase-bob/blob/54071b50a43cab1e1731b5af1de4841db5253882/src/bob_sase/harvest.py#L1106).
  Older swarms owned by `.final` keep their current path.
- Keep every current rule for evidence, answers, declined returns and the seven-day window. Cards that are stuck now
  and still inside that window would correct themselves.

[The returning-agent diagram](#figure-returning-agent) traces whose run the proposed card would follow: the new assignee
while work is active, then the agent named in the bead return, which must settle before Review.

<div id="figure-returning-agent">

```mermaid
---
title: "Whose run should a rescued Bob card follow?"
accTitle: "Proposed checks for a resumed Bob task"
accDescr: "A new assignee's run must name the bead. A second failure warrants a fresh alert. After an agent returns the work, Review must wait for that agent's run to settle and existing checks to pass."
config:
  flowchart:
    rankSpacing: 22
    nodeSpacing: 22
    wrappingWidth: 245
---
flowchart TD
  NEW["`**New assignee**<br/>Run names the bead`"]
  ACTIVE["`**Running**<br/>Track assignee and run`"]
  ALERT["`**Failed again**<br/>Send another alert`"]
  RET["`**Bead return**<br/>Read recorded_by and run`"]
  Q{{"`**Has that run settled?**`"}}
  WAIT["`**Keep Running**<br/>Even if the bead closed`"]
  REVIEW["`**Review**<br/>Credit the returning agent`"]
  NEW -.->|"Proposed resume"| ACTIVE
  ACTIVE -.->|"Replacement fails"| ALERT
  ACTIVE -.->|"Agent returns work"| RET
  RET -.-> Q
  Q -.->|"No"| WAIT
  Q -.->|"Yes, existing checks pass"| REVIEW
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class NEW,ACTIVE,RET,Q,WAIT focus
  class ALERT risk
  class REVIEW outcome
  class NEW,ACTIVE,RET,Q,WAIT,ALERT,REVIEW proposed
```

_After the bead closes, Review would still wait for the returning agent’s run to settle and the existing checks to pass._

</div>

### Let the card return to Running

**Step 2:** `bob-cli`, then `sase-bob`, medium.

- **`bob`:** add one explicit "resume" option to `bob agents update`. Allow it only for dispatch, only from Failed, only
  for the same request, and never on a logged, dropped or replaced card. It clears the old end time and reason, and adds
  one history line.
- **`sase-bob`:** add one guarded ledger operation that replaces the worker's name and run and moves Failed to Launched.
  These fields can't be changed today, by design.
- Trigger it for a new assignee whose run names the bead, and for the same session when it starts again. The age of the
  failure shouldn't matter while an agent is running.
- **Alert again if the replacement fails.** The notice is [sent once per request](https://github.com/bobs-org/sase-bob/blob/54071b50a43cab1e1731b5af1de4841db5253882/src/bob_sase/harvest.py#L2638),
  so the second failure was silent in my replay.

**This must ship before [step 3](#claim-at-launch).** Run again on a Failed card cancels the open bead, and SASE then
[stops the agents behind it](https://github.com/bobs-org/sase-bob/blob/54071b50a43cab1e1731b5af1de4841db5253882/src/bob_sase/logged_runs.py#L13).
Once replacements are tied to the bead, a wrongly Failed card would offer a button that stops a healthy one.

The study of [cards that stay Failed after a phase retry](../bob_agent_status_after_phase_retries__cdx.md) needs the same
"resume" option. Build it once.

### Claim at launch

**Step 3:** `sase`, medium.

- Send `#coder:<plan>` through the lookup that `sase plan approve` uses. Join the planner's session when possible, and
  otherwise tie the new agent to the plan's bead. Do this in the launch code, because an approved coder already has an
  `%id(…)`.
- Replace the runner's blanket refusal with [the rule above](#who-may-take-over). Check before launch for a clear
  message, and again under the bead store's write lock so that only one of two launches wins.
- Leave a note on the bead that names the old and new agents, and where any saved work is.
- For an epic plan, point to `sase bead work <plan>`, which already resumes epics.

[The double-claim diagram](#figure-simultaneous-launches) follows two launches that both pass the first check: SASE would
recheck each under the bead store's write lock, so only one can claim the bead.

<div id="figure-simultaneous-launches">

```mermaid
---
title: "How would SASE stop a double claim?"
accTitle: "Proposed takeover when two launches race for the same bead"
accDescr: "If both requests pass the initial check, SASE rechecks each under the bead store's write lock. This example shows A claiming first and B being refused."
config:
  sequence:
    actorMargin: 44
    width: 114
    messageMargin: 27
    diagramMarginX: 16
    diagramMarginY: 14
---
sequenceDiagram
  autonumber
  participant A as Launch A
  participant B as Launch B
  participant S as SASE
  participant L as Bead store
  par Same open bead
    A-->>S: Request takeover
  and
    B-->>S: Request takeover
  end
  Note over A,L: Suppose both pass the initial check.
  S-->>L: Recheck A under lock<br/>and claim for A
  S-->>L: Recheck B under lock<br/>A owns the bead
  Note over A,L: Only A starts. SASE refuses B.
```

_Under the proposed rule, the first claim wins the bead and SASE refuses the other launch before it starts._

</div>

### Cover plain-language requests

**Step 4:** `sase-bob`, small.

- Let `sase bob claim` accept a bead ID or a plan, apply the same rule, and print the return instructions.
- Update the `/bob_claim` skill: use it when asked to finish a bead or its plan, never when only reading one.

### Tests that decide whether it works

- A run fails, `#coder:<plan>` starts, and the card goes Running and then Review.
- Two replacements launch at once, and exactly one starts.
- A planner that is waiting for approval is never replaced.
- An automatic restart after a takeover is refused.
- The replacement closes the bead but is still running, and the card doesn't say Review yet.
- A killed owner counts as gone, and a parked hijack doesn't.
- Dropped, logged and replaced cards never come back.

Run the card tests against the real `bob` as well. The harness's fake vault doesn't enforce the Failed-to-Running ban.

### Leave out for now

- Taking over from another machine. The task's machine owns the card.
- Relaunching failed work automatically. This makes a rescue safe, but starting one stays your choice.
- Reviving a failed research stage. Relaunch the swarm.

## Open questions with defaults

| Question | Default |
| --- | --- |
| The typed project differs from the plan's | **Refuse, and print the corrected prompt.** With no project typed, use the plan's. Committed plan copies [lose their project field](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/workflows/commit/plan_hooks.py#L228), so fall back to the bead ID's prefix |
| The bead is closed, but the work needs more | Refuse, and suggest `sase bead open <id>` first |
| Someone wants to replace a live agent | They stop it themselves, then launch again. No `--force` option in the first version |
| A person recorded the return by hand | Keep today's behavior, because there's no agent run to check |
| `bob` is too old for "resume" | Skip Running and still correct the card at the end |

## Until this ships

To retry a failed coder, run `sase plan approve <plan>` instead of typing `#coder:<plan>`. When it can join the original
session, the card reaches Review by itself. If that session was dismissed, I expect the launch to hit [the runner's
refusal](#what-goes-wrong-today). Check first that the bead is still open.

## How sure I am

- **Replayed by me:** every row in [the measurement table](#what-i-measured), using fake agents and a fake vault. The
  prototype was a scratch copy and isn't in any repository. It followed the bead's assignee. Reading `recorded_by` from
  the return was prototyped in one of the reports instead.
- **Read in the code, not run:** the runner's refusal, the hijack rule, the project field and the Run again hazard.
- **From one report, not rechecked:** the two real rescues, their timings, and its finding that a SASE update during the
  run caused both crashes. That cause deserves its own bug report, because fixing it would remove some rescues.

Code read at `sase` `6806c5d59e`, `sase-bob` `54071b50a4` and `bob-cli` `78fd7e28da`.

## Sources

- [Recovery across worker and plan launches](bob_failed_run_takeover__cdx.md): the early-Review and swarm-name failures,
  and the strictest protocol
- [Real incidents and a staged fix](bob_failed_run_takeover__cld.md): the basis for the build order
- [The case for a new card on the same bead](bob_failed_run_takeover__grk.md)
- [Option comparison and edge cases](bob_failed_run_takeover__gem.md)
- [The Bob and SASE agent loop](../bob_sase_agent_loop/bob_sase_agent_loop.md)
- [All topics](../public_repositories.md)

[sase-bob](https://github.com/bobs-org/sase-bob/blob/54071b50a43cab1e1731b5af1de4841db5253882/src/bob_sase/harvest.py#L385) · 2026-12 · Public research edition
