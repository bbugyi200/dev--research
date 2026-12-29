# Do the dev-3l and dev-3m plans conflict?

Status check · 2026-12-29 10:28 EST · dev-3l is being built, dev-3m was approved at 10:25 and is starting

## Bottom line

**🟢 No conflict, and no need to worry. Just make sure dev-3l is closed before phase `dev-3m.1.5` starts.**

- **They solve different problems.** dev-3l makes the bridge's bead changes, such as closing a canceled bead,
  actually reach the shared store. dev-3m lets a new agent finish a failed Bob task on the same bead and card.
- **One dev-3m phase needs dev-3l.** Its safety rule refuses to take over a closed bead. Until dev-3l is installed, a
  canceled bead can still read open.
- **The order will probably work out by itself.** `dev-3m.1.5` is the takeover phase, and three earlier phases
  have to land before it. But dev-3m's plan never mentions dev-3l, so nothing guarantees the order.

To make it explicit, leave notes for the workers of two phases. The second covers a small wording problem, explained
below.

```bash
sase bead note dev-3m.1.5 "Do not start until dev-3l is closed and installed. The takeover rule relies on its fix."
sase bead note dev-3m.1.6 "When the closed bead was canceled, suggest a new run from the task, not sase bead open."
```

## Why the order matters

```mermaid
---
title: "What goes wrong if dev-3m ships its takeover first?"
accTitle: "Why dev-3l should be installed before dev-3m's takeover"
accDescr: "When a failed run is filed, its bead is canceled. With dev-3l installed the bead reads closed everywhere and a takeover is refused. Without it the bead still reads open, a new agent takes it over, and the next cancel retry stops that agent."
config:
  flowchart:
    rankSpacing: 26
    nodeSpacing: 40
    wrappingWidth: 260
---
flowchart TD
  S["`**You file a failed run**<br/>its bead gets canceled`"]
  Q{{"`**Is dev-3l installed?**`"}}
  Y1["`**Bead is closed everywhere**`"]
  Y2["`**Takeover is refused**<br/>nothing is wasted`"]
  N1["`**Bead still reads open**`"]
  N2["`**A new agent takes over**`"]
  N3["`**Next cancel retry stops it**<br/>its work is cut short`"]
  S --> Q
  Q ==>|Yes| Y1
  Y1 ==> Y2
  Q -.->|No| N1
  N1 -.-> N2
  N2 -.-> N3
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class S,Q focus
  class Y1,Y2 outcome
  class N1,N2,N3 risk
```

_Figure 1. With dev-3l installed, dev-3m's takeover sees the cancel and refuses. Without it, a new agent can start on a
bead that the bridge is still trying to cancel._

I tested the fork in this figure with two copies of one bead store. The "after" column passes the workspace lease
along, which is the core of dev-3l's fix.

| What the other copy sees | Before dev-3l | After dev-3l |
| --- | --- | --- |
| A bead the bridge canceled | 🔴 Still open | 🟢 Closed as canceled |
| A research bead the bridge completed | 🔴 Still in progress | 🟢 Closed as done |

The last two red boxes come from reading the code. I didn't run a takeover, because it isn't built yet.

## Will their code changes collide?

![Functions each plan edits in the two shared code files](dev_3l_vs_dev_3m__edits.png)

_Figure 2. The plans share two code files but name different functions, so a merge conflict is unlikely. They also edit
different sections of the same docs._

dev-3m also changes `bob-cli`, `sase` and `sase-core`. dev-3l changes only `sase-bob`.

## Three small things to know

| | What happens | What to do |
| --- | --- | --- |
| 🟡 **Misleading advice** | When you launch `#coder:<plan>`, dev-3m will answer "this bead is closed" with "reopen it". For a canceled bead that is wrong: the bridge may cancel it again, or the work continues without a live card | Leave the second note above |
| 🟡 **Lost credit** | dev-3m reads who returned the work. When the bridge completes some research beads, it records the return again under your username, with no run. dev-3l makes that write succeed. In my test the agent's name was gone afterward | Nothing now. It affects only research that an agent claimed itself, and I expect the card to reach Review anyway |
| 🟡 **Update during a run** | dev-3l ends by updating SASE on your machines. One of dev-3m's research reports blames such updates for two crashed agents. I didn't recheck that | If a dev-3m phase dies with an import error around then, relaunch it |

## What already fits

- **Run again.** dev-3m keeps its meaning, "start over", and fixes the card before it allows takeovers. That matters more
  after dev-3l, because cancels will then reach every copy of the bead.
- **The repository migration.** Finishing dev-3l releases that task's research. If repositories move later, dev-3m's
  plan already tells its workers to follow them.

## How sure I am

- **Tested:** both rows of the before-and-after table and the lost credit, in a scratch copy of `sase-bob` with real SASE
  bead stores and no real agents.
- **Read, not run:** both plans, dev-3m's final report, and the code they name at `sase-bob` `54071b50` and `sase`
  `6806c5d5`.
- **Could change:** dev-3l's agent hadn't edited any code when I last looked, so Figure 2 shows what the plans name, not
  finished changes.

Background: [Letting a new agent finish a failed Bob task](bob_failed_run_takeover/bob_failed_run_takeover__final.md)
