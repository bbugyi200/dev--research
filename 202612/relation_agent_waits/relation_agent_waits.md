# Make a tagged agent wait for the task it "starts after"

> **Research query:** What is the best way to let configurable relation labels, beginning
> with "starts after", trigger SASE agent blockers between linked Obsidian tasks, so that
> the feature is intuitive, reliable and beautiful? Is this a good idea, or would you take
> a different approach? Which adjustments to the requirements are justified, and what
> solution do you recommend?

![Infographic of the proposed workflow: link task B so it starts after task A and tag B with #agent. B keeps its tag, with no agent or workspace, until A lands or is checked off. B waits while A needs you, and shows a warning if A is canceled.](relation_agent_waits_infographic.png)

## Bottom line

**[Build it](#recommended-solution), with
[one change to the brief](#changes-to-your-requirements): don't launch an agent that waits.
Keep the `#agent` tag on the task, and launch when the other task's work lands.**

Say task B "starts after" task A, and you tag B with `#agent`:

- While A is unfinished, B keeps its tag and shows `⧗ after "A"`. It has no bead, agent
  or workspace yet.
- When [A's work lands](#when-b-starts), B launches through the normal path, usually within
  a few minutes. It reads its own text and the repository as they are at that moment.
- If A fails or asks you something, B keeps waiting and its chip turns amber.

You get the result you asked for: link, tag, and the work runs in order. The wait shows on
[both tasks in Obsidian](#what-you-would-see). SASE itself needs no changes.

*Lead report for bead dev-2c, 2026-12-26. It merges four independent reports
([cdx](relation_agent_waits__cdx.md), [cld](relation_agent_waits__cld.md),
[grk](relation_agent_waits__grk.md), [gem](relation_agent_waits__gem.md)) with my own
[source checks](#what-i-checked). Nothing described as new has been built.*

## Whether this is a good idea

Yes, because your review is the slow step between agents. I re-measured this: for 99
delegated tasks that returned `done`, the median gap between landing and you closing the
task was **15 hours**. A quarter took more than 40. The agents took a median of 2.3 hours.

### Which link to use

You also have a slower version today. Tag a task that `Depends On` another, and dispatch
refuses it, then launches it by itself once you check the other task off. So the two links
get separate jobs:

| Link | B's agent starts when | Use it when |
| --- | --- | --- |
| **Depends On** | you check A off | you want to review A before B builds on it |
| **starts after** | A's work lands | B can build on A without your review |

### The case against it

- **Mistakes compound.** B may build on work you would have rejected. `Depends On` is the
  answer when that matters.
- **Tightly coupled work belongs in one plan.** One `#plan` epic with ordered phases shares
  context better than two linked tasks.
- **You rarely link this way yet.** "starts after" has four uses in the vault, and cld
  found only 5 of 1,018 links joining two tasks that both had agents. That argues for a
  small build, and it is a large part of why I prefer
  [this design](#why-keeping-the-tag-wins).

## What you would see

![Two linked tasks in Obsidian at three moments: B waiting while A runs, B started after A lands, and B turning amber when A fails](relation_label_agent_waits__cld.obsidian_mockup_light.png)

*A mockup by researcher cld in the current chip style
([dark version](relation_label_agent_waits__cld.obsidian_mockup_dark.png)). Each task says
what it is waiting for, or what starts after it.*

| Where | When | Text |
| --- | --- | --- |
| B, after the `#agent` capsule | A's agent is queued or running | `⧗ after "A"` |
| B | A is open and has no agent | `⧗ after "A" · not started` |
| B | several unfinished targets | `⧗ after "A" +1` |
| B | A's agent failed, returned partial or declined work, or has a question | `⧗ after "A" · needs you` in amber |
| B, a warning row under the task | A was canceled or can't be found, or the links form a loop | `⚠️ AGENT:` with the reason and the fix |
| B, capsule tooltip | any wait | `Will run on home after "A" lands` |
| A, after its agent chip | B is tagged | `↳ 1 agent next`, or `↳ 1 agent waits` when A needs you |
| A, when you check it off | B is waiting only on A | `✓ Done · starts 1 agent` |
| Link picker, capture and Delegate cards | before you commit | `Starts after "A" lands · running 12m`, or `"A" has landed · starts right away` |

The tooltip extends a sentence you already have. A tagged but Blocked task now says
["Will run on … once unblocked"](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/docs/task-tag-marks.md#L658).

**There are three controls, and you already use all of them:**

- Remove the link to start B now.
- Remove the tag to cancel.
- Check A off to say it is good enough.

## When B starts

B starts when **every** task it "starts after" has finished.

| A's situation | B |
| --- | --- |
| A is checked off `[x]` | starts |
| A's agent note is in Review or Accepted with outcome `done`, and no change request is pending | starts |
| A's agent is queued, held, running or being checked | waits |
| A is open with no agent, or its agent was dropped | waits, marked `not started` |
| A's agent failed, returned `partial` or `declined`, has a question, or ended in an unknown state | waits, in amber |
| You asked for changes on A | waits for the redo |
| A was closed by "implemented by", "superseded by" or a similar label | judges the task that link points to instead |
| A was canceled with no replacement, is missing, or is part of a loop | doesn't start; a warning row names the fix |

### Why Review is the signal

**Review is a sound signal.** A note
[reaches Review](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/enforcement.py#L275-L318)
only after the host has settled the run and the bead has closed with a return. That covers
a single agent, a plan whose epic must land, and a research swarm, with no special cases.
SASE's default finalizer pushes commits, and a failed finalizer shows as Failed. B's
workspace is prepared only at launch, so it should contain A's work.
[The early-closure diagram](#figure-early-bead-closure) follows the proposed wait from the
moment A's bead closes, while A's last agent may still be finishing, to a Review that can
mean partial or done work.

<div id="figure-early-bead-closure">

```mermaid
---
title: "Proposed wait when A’s bead closes early"
accDescr: "A is B’s only predecessor and remains unchecked. If A reaches Review, a partial return still holds B. A done return releases B only without a pending change request."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 22
    wrappingWidth: 230
---
flowchart TD
  CLOSE["`**A’s bead closes**<br/>Last agent still finishing`"]
  HOLD["`**B stays tagged**<br/>No agent launches`"]
  REVIEW{{"`**Outcome in Review?**`"}}
  PART["`**B keeps waiting**<br/>A needs you`"]
  CHANGE{{"`**Change request pending?**`"}}
  REDO["`**B waits**<br/>A needs a redo`"]
  START["`**B launches**<br/>Normal dispatch`"]
  CLOSE -.-> HOLD
  HOLD -.->|"Run settles and<br/>A reaches Review"| REVIEW
  REVIEW -.->|"partial"| PART
  REVIEW -.->|"done"| CHANGE
  CHANGE -.->|"Yes"| REDO
  CHANGE -.->|"No"| START
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class CLOSE,HOLD,REDO focus
  class REVIEW,PART,CHANGE decision
  class START outcome
  class HOLD,REVIEW,PART,CHANGE,REDO,START proposed
```

_When A is B’s only predecessor and remains unchecked, Review releases B only with a `done` return and no pending change request._

</div>

**Review alone isn't enough.** Partial work also shows as Review, so the rule must check
the outcome too. Two live notes are in that state today.

## Where B should wait

All four reports say to build it. All four reject waiting on an agent's name alone, and all
choose a new `agent_wait_labels` list. They differ on where B should wait.

```mermaid
---
title: "Where should task B's wait live?"
accTitle: "Three places to hold a waiting agent"
accDescr: "The dispatch path for task B, with the three points where the four reports would hold it and what each point costs."
config:
  flowchart:
    rankSpacing: 20
    nodeSpacing: 14
    wrappingWidth: 190
---
flowchart TD
  TAG["`**You tag B**<br/>Bob sees the request`"]
  CLAIM["`**Bob claims B**<br/>Creates bead and link`"]
  LAUNCH["`**SASE launches B**<br/>Starts its agents`"]
  WORK["`**B's agents work**`"]
  P1["`**1. Keep the tag**<br/>Nothing exists yet`"]
  P2["`**2. Hold the claim**<br/>Needs launch guards`"]
  P3["`**3. Park the agents**<br/>Needs one wait each`"]
  TAG --> CLAIM --> LAUNCH --> WORK
  P1 -.->|"holds here"| CLAIM
  P2 -.->|"holds here"| LAUNCH
  P3 -.->|"holds here"| WORK
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  class TAG,CLAIM,LAUNCH,WORK focus
  class P1 outcome
  class P2,P3 muted
```

*The later B is held, the more already exists that must be guarded, retargeted or cleaned
up. Solid arrows are today's path; dotted arrows show where each option would stop it.*

| | 1. Keep the tag (cld) | 2. Hold the claim (cdx) | 3. Park with `%wait` (grk, gem) |
| --- | --- | --- | --- |
| A is redone | follows it | must retarget the hold | B stays parked on the old bead |
| A is canceled | B doesn't start | B doesn't start | releases B, unless SASE changes |
| B is a swarm | nothing special | nothing special | every first-wave agent needs its own wait |
| Both tagged together | works | A must be claimed first | needs a separate hold first |
| You edit B meanwhile | simply read at launch | must be re-checked | reaches a parked agent as an update |
| New machinery | a verdict and a skip | ledger state, a launch guard, protection from the 24-hour hand-back | changes in SASE and its Rust core |
| B in SASE's own interface | not shown | not shown as an agent | shown as Waiting |

### Why keeping the tag wins

**Option 1 wins because every design needs it anyway.** grk and gem both hold B before
launch when A has no bead yet, and cdx names the same hold as its fallback. Options 2 and 3
add a second mechanism on top.

**cdx's strongest test still passes.** It closes A's bead while A's last agent is still
finishing, and B must not start. A's note
[doesn't reach Review](#why-review-is-the-signal) until that agent settles.

What option 1 gives up is a Waiting row in SASE's interface. `sase bob dispatch status`
should list waiting tasks instead.

### Problems with a SASE wait

I confirmed the main problems with `%wait` in source:

- A bead wait checks
  [only that the bead is closed](https://github.com/sase-org/sase-core/blob/5e4d03fbe0e10f5d045181a85ef1ea13951f0623/crates/sase_core/src/bead/read.rs#L441-L450),
  so a canceled task would release B.
- Text placed before a swarm
  [reaches only its first agent](https://github.com/sase-org/sase/blob/bfc3ac45f41f0541f09c1870cd6332a0b2d9185b/src/sase/bead/work_sase_swarm.py#L386-L394).

## Changes to your requirements

1. **No early launch and [no `%wait`](#problems-with-a-sase-wait).** B launches when A
   lands.
2. **B waits for A's task, not a named agent.** Redos, plans and swarms then need no special
   handling.
3. **A doesn't need an agent yet.** You can link and tag both in one sitting, or put an
   agent behind a task you will do yourself.
4. **Only `done` work releases B.** Failed, partial and declined work doesn't.
5. **"Landed" doesn't mean "reviewed".** Use [`Depends On`](#which-link-to-use) for that.
6. **Checking A off launches B.** That now has a cost, so the Done notice must say it.
7. **"starts after" keeps its current job.** It still offers B to you when A is parked or
   done, except while B is tagged or has an active agent. Today's offer code doesn't look
   at agents.
8. **The label's description must change.** It now reads "a reminder, not a blocker".
   Suggested text for you to set with `bob relations describe`: "Begin once the other task
   is out of your hands. A tagged agent waits until that task's work lands."
9. **The link must exist before B launches.** Adding it later doesn't affect a running
   agent.

## How to build it

**bob-cli decides, sase-bob obeys, and the plugin displays.** If each judged "finished" for
itself, the chip would eventually be wrong.

### The bob-cli setting and verdict

```yaml
relations:
  successor_labels: # existing: offers the task to you
    - starts after
  agent_wait_labels: # new: a tagged agent waits until the linked task lands
    - starts after
```

- **Allow the overlap.** Bob now
  [drops a label found in two lists from all of them](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/src/native/config/relations.rs#L317-L359).
  The new list must stay out of that check, or this config would switch off both effects.
  Overlap with the cancel, complete or merge lists is still an error. The plugin's parser
  has the same rule and needs the same change.
- **Add `waits_for` to each request** in `bob agents requests`: the target, the label, a
  state (`waiting`, `not_started`, `needs_you`, `refused` or `finished`) and a short reason.
  Leave `eligible` alone.
- **If A's line links several agents,** all of them must have finished.
- **Look for loops across both link types.** None of the reports covers this one: if B
  starts after A, and A `Depends On` B, neither can ever start.
- **Report schema version 4 only while the list is non-empty.** An older sase-bob accepts
  only version 3, so it stops instead of launching B early.
- **Share test cases as JSON** with the plugin, as successor offers already do.

### How sase-bob obeys it

- After its other checks, leave a waiting tag alone and look again on the next tick. Intake
  [already does this](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/intake.py#L533-L540)
  when a host isn't ready. The record survives restarts and needs no ledger migration.
- Check routing, privacy and the recipe **before** the wait, so mistakes show up when you
  tag the task rather than hours later.
- Reset the tag's arrival time when the wait ends, as a
  [cleared refusal does](https://github.com/bobs-org/sase-bob/blob/bae790871826dffa46536b52bce7cd5c4b9353ca/src/bob_sase/ledger/store.py#L416-L420).
  Otherwise long waits trip the slow-start warning.
- Count a waiting tag as decided in the short lane, so it isn't retried there.
- Show waits in `sase bob dispatch status` and `sase bob preview`. `sase bob doctor` should
  warn if the label is set but bob is too old to report waits.
- B's bead already gets a Linked Tasks section, with privacy rules. Use that to point B at
  A's result, and add no new channel.

[The dispatch-loop diagram](#figure-dispatch-recheck) shows the proposed tick order:
routing, privacy and the recipe are checked before the wait, and the tag's arrival time
resets when every predecessor finishes.

<div id="figure-dispatch-recheck">

```mermaid
---
title: "Proposed dispatch loop for a waiting task"
accDescr: "B keeps its tag across restarts. Each tick checks routing, privacy and the recipe before testing the wait. Once all predecessors finish, dispatch resets the tag’s arrival time and launches B."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 26
    wrappingWidth: 240
---
flowchart TD
  HOLD["`**B stays tagged**<br/>Wait survives restarts`"]
  CHECK["`**Check B first**<br/>Routing, privacy, recipe`"]
  READY{{"`**All predecessors finished?**`"}}
  RESET["`**Reset tag arrival time**<br/>Avoid slow-start warning`"]
  START["`**Launch B normally**<br/>Read its current text`"]
  HOLD -.->|"Next dispatch tick"| CHECK
  CHECK -.->|"Checks pass"| READY
  READY -.->|"No, skip the<br/>short-lane retry"| HOLD
  READY -.->|"Yes"| RESET
  RESET -.-> START
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class HOLD,CHECK focus
  class READY decision
  class RESET,START outcome
  class HOLD,CHECK,READY,RESET,START proposed
```

_B skips immediate retries and gets a fresh arrival time on release, so waiting for a predecessor cannot trigger a slow-start warning._

</div>

### How bob-plugins shows it

- Add the [hourglass chip, the `↳` mark, the tooltip sentence](#what-you-would-see), and the
  text in the link picker, capture, Delegate and Done notices.
- Draw A's robot mark on the "starts after" row, and B's on the "starts before" row. Link
  rows are excluded from robot marks today.
- Warn when canceling A would leave agents waiting.
- Say it in words and shape as well as color. Don't animate anything.
- Keep B out of the "needs you" counts. Only A is asking.

### How to turn it on

Update every dispatch machine and the plugin first. Add the line to chezmoi **last**, since
an older bob ignores the setting and would launch B at once. Then update the label's
description, the docs that say these labels never block, and the matching design decision.
[The rollout diagram](#figure-wait-label-rollout) separates the two outcomes on an outdated
machine: an older bob-cli would launch B early, while an older sase-bob would stop at a
version 4 request.

<div id="figure-wait-label-rollout">

```mermaid
---
title: "Proposed rollout with wait labels enabled"
accDescr: "B should wait for unfinished task A. Older bob-cli ignores the setting. Updated bob-cli sends version 4, which older sase-bob refuses."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 18
    wrappingWidth: 260
---
flowchart TD
  TAG["`**B starts after A**<br/>B tagged, A unfinished`"]
  BOB{{"`**Can bob-cli report waits?**`"}}
  EARLY["`**B launches early**<br/>Setting ignored`"]
  REQUEST["`**Version 4 request**<br/>Includes wait details`"]
  DISPATCH{{"`**Can sase-bob read v4?**`"}}
  STOP["`**Dispatch stops**<br/>Only version 3 accepted`"]
  HOLD["`**B waits**<br/>Tag stays in place`"]
  TAG -.-> BOB
  BOB -.->|"No"| EARLY
  BOB -.->|"Yes"| REQUEST
  REQUEST -.-> DISPATCH
  DISPATCH -.->|"No"| STOP
  DISPATCH -.->|"Yes"| HOLD
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef proposed stroke-dasharray:5 3
  class BOB,DISPATCH decision
  class EARLY,STOP risk
  class TAG,REQUEST,HOLD focus
  class TAG,BOB,EARLY,REQUEST,DISPATCH,STOP,HOLD proposed
```

_Enable wait labels last because the version check protects against an older dispatcher only when bob-cli can report waits._

</div>

### Tests that decide whether it works

1. Tag A and B together: B launches once, after A lands.
2. Close A's bead while its last agent is still finishing: B waits.
3. A returns `partial`: B waits, in amber. Check A off: B starts.
4. A fails, you redo it, and it lands: B turns amber, then violet, then starts.
5. B is a research swarm: none of its agents start early.
6. A closes as "implemented by C" while C is running: B waits for C.
7. A and B start after each other, then a loop that includes `Depends On`: both report the
   loop, and neither launches.
8. Remove the link, and separately the tag, during a wait.
9. Restart the dispatcher during a wait: exactly one launch.
10. A and B in different projects, and on different machines.
11. A live run confirming that B's workspace contains A's commit.

## Known limits

- **A redo of A after B starts doesn't affect B.** The Redo card should say so.
- **Vault sync sets the pace between machines.** If you ask for changes on A moments after
  it lands, B may already have started.
- **Projects that open pull requests are different.** There, "landed" can mean opened, not
  merged. Use [`Depends On`](#which-link-to-use).
- **Removing the config line releases every waiting task.** Remove their tags first.
- **Manual agents often end as Unknown** (13 of 16 notes). B then waits until you check A
  off.

## Open questions and defaults

| Question | Default |
| --- | --- |
| Should an open task with no agent hold B? | **Yes.** Three of four reports agree. gem would launch at once, but then the label would mean something different depending on who does the work. |
| Should Review with no evidence release B? | **Yes.** It is still a `done` return, and 16 of 109 look like this. |
| Should a canceled A release B? | **No.** Show the warning row; removing the link starts B. |
| Should waiting tasks appear in the Agents Dash? | **Not at first.** Add a group if the chips and status list prove too little. |
| Should `%wait(bead=…)` in SASE stop treating canceled beads as finished? | **Separate decision.** It matches SASE's documentation, and this feature doesn't use it. |

## What I checked

- **In source:** the overlap rule, the intake hold, the Review mapping, the bead wait, swarm
  text placement, the arrival-time reset and the successor-offer code.
- **In the live vault, read-only:** 152 agent notes, of which 109 returned `done`, plus the
  [landing gap and label counts above](#whether-this-is-a-good-idea). The gap covers closed
  tasks that record a closing time.
- **Not checked:** I didn't run a live agent, so
  [test 11](#tests-that-decide-whether-it-works) matters. The 5-of-1,018 figure is cld's.

## Recommended solution

**Add `agent_wait_labels` with "starts after" as its first entry. A tagged task then waits,
still tagged, until every task it starts after has been checked off or has landed `done`
work. After that it launches through the normal path.**

[Build it](#how-to-build-it) as one epic in this order: bob-cli, sase-bob, bob-plugins, then
the chezmoi line. Leave out `%wait`, bead dependencies and any SASE change. Until it ships,
[`Depends On` plus `#agent`](#which-link-to-use) already gives you the safe, slower version.
