# Standing bugs: what do they give you that you didn't have before?

2026-12-28 · bead `dev-37` · context: `sase-26h`

> **Question:** What are the most important benefits that standing bugs give us that we didn't have before?

A standing bug is a bead whose title should stay true, such as "Docs match the code". It stays open until you close it.
When a scheduled check finds it false, SASE starts agents. Each attempt is called a **run**. SASE's docs use the name
*standing task*.

## Short answer

**The biggest benefit is that SASE checks whether the work fixed the problem.** Today a routine only knows whether its
agent finished.

Three more benefits build on that, in this order:

1. **It stops and tells you** when attempts keep failing or an agent never starts.
2. **It keeps every attempt,** not just the last 10.
3. **You can pause one project** with one command, without editing config.

Together they let you give scheduled agents work that matters more, such as keeping releases going.

**You don't have these benefits yet.** The commands and the TUI view exist, but there are no standing bugs, and the parts
that start, check and stop runs are still being built. See [What works today](#what-works-today).

## What you could do before

| | Ordinary bug | Routine today | Standing bug |
| --- | --- | --- | --- |
| Notices the problem by itself | No | Yes | Yes |
| **Checks that the problem is gone** | No, the agent closes it | No, only that the agent finished | **Yes, with the same check** |
| **Stops after repeated failures** | No | Only file splits, after 2 tries on a file in 24 hours | **Yes, for every job** |
| **Limits runs per day** | Not per bug | No | **Yes, 12 unless you change it** |
| **Remembers past attempts** | Its own only | The last 10 per job | **All of them** |
| **Turns off for one project** | Not needed | Edit your config | **One command, or `z` in the TUI** |

*The bold rows are what's new. Schedules, triggers and retries already work in routines, and they stay there.*

## The benefits, most important first

### 1. It checks its own work

```mermaid
---
title: "What happens after a scheduled agent finishes?"
accTitle: "A routine today compared with a standing bug"
accDescr: "Today the job saves whether its agent finished, and the next check starts over. With a standing bug, the same check looks at the item again. If it is fixed, the run closes as done. If not, a miss is counted. Two misses set the item aside, and three in a row pause the standing bug and tell you once."
config:
  layout: dagre
  flowchart:
    rankSpacing: 24
    nodeSpacing: 12
    wrappingWidth: 200
---
flowchart TB
  subgraph STANDING["Standing bug"]
    direction TB
    A2["`**Agent finishes**`"]
    C2{{"`**Same check:<br/>is it fixed?**`"}}
    F2["`**Run closes as done**<br/>the bug stays open`"]
    M2["`**Miss is counted**<br/>on the bug`"]
    S2["`**Item set aside**<br/>other items go on`"]
    P2["`**Bug pauses**<br/>and tells you once`"]
    A2 ==> C2
    C2 ==>|"yes"| F2
    C2 -->|"no"| M2
    M2 -->|"2nd miss on<br/>this item"| S2
    M2 -->|"3rd miss<br/>in a row"| P2
  end
  subgraph TODAY["Routine today"]
    direction TB
    A1["`**Agent finishes**`"]
    J1["`**Outcome is saved**<br/>finished or failed`"]
    N1["`**Next check runs**<br/>no count of misses`"]
    A1 --> J1
    J1 --> N1
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class A1,J1,N1,A2,M2 focus
  class C2 decision
  class F2,S2,P2 outcome
  style TODAY fill:none,stroke:#3B78C2
  style STANDING fill:none,stroke:#3B78C2
```

*A routine saves whether its agent finished. A standing bug runs the same check again, and that answer decides what
happens next.*

The other benefits depend on this one. SASE can't count failed attempts until it can tell that an attempt failed.

**It proves less for docs.** The docs check counts commits since the last refresh, and a finished refresh resets that
count. So a pass shows that both docs agents finished, not that the docs are right.

### 2. It stops, and it tells you

![Bar chart of file splits landed per day from November 28 to December 28. None landed from December 15 to 20, while the files over the limit grew from 5 to 61. 31 landed on December 22.](standing_bug_benefits__split_gap.png)

*One failed split blocked every split after it. You cleared a stuck agent four times, and each time the next one got
stuck. That defect is fixed, but nothing yet warns you about the next one.*

The docs refresh got stuck too. Its agent was queued on December 26 at 13:32 and couldn't start. The research for
`sase-26h` found it the next night, and the next refresh landed on December 28 at 04:49. The plan gives standing bugs a
notice after six hours that names what the agent is waiting for.

**Routines have no daily limit at all today.** Two earlier reports say your two global launch limits are set too high to
stop them. In fact, those limits cover only beads that you approve for launch. Routines never read them.

### 3. It remembers

A job keeps its last 10 finished runs. At one check every 10 minutes, that can be less than two hours. A standing bug
keeps every run as its own bead, with what was wrong, the proof and the result. You would see which files keep coming
back, and what was already tried.

### 4. You can turn it off for one project

`sase standing pause <id> -r "<why>"` stops new runs for one project and records your reason. Only you can resume or
close a standing bug. Agents can't.

Once the last step lands, a scheduled job can't start agents without a standing bug. `sase standing` then lists
everything on a schedule that may start agents.

## What this makes possible

**Releases are the best example.** bob-cli's last 23 scheduled release attempts, since December 16, all failed or were
cancelled, and 339 commits are waiting. An earlier report traced the block to one failing Mac test. Its bug,
`bob-cli-14e`, has been open since December 23, and nobody has started it.

A standing bug, "bob-cli's daily release keeps landing", would notice after a day and start a repair. You would review
that repair in Obsidian.

**If you only wanted file splits and docs, this would be too much.** A longer job history and an alert for stuck agents
would cost less. The case for standing bugs is the work you'd add next.

They don't suit quotas. "Delete the 3 largest unused features every day" never becomes true, so it would never stop.

## What works today

Checked December 28, about 16:00. 5 of the 13 steps in `sase-26h.1` are closed.

| Benefit | State | Still needed |
| --- | --- | --- |
| Checks its own work | Rules written, not connected | Step 6 |
| Stops and tells you | Rules written, not connected | Step 6 |
| Remembers | Views done, but no job records runs yet | Step 5 |
| Pause for one project | Command and TUI key done, nothing to pause yet | Step 11 moves file splits and docs |
| Release repairs | Not started by any job yet | Steps 9 and 12 |
| No scheduled agents without a standing bug | Not in place | Step 13 |

**You don't need to wait to fix bob-cli's releases.** Start `bob-cli-14e` now.

## How sure am I?

- **Measured today:** split commits per day, release attempts, waiting commits, step states, and that no standing bugs
  exist.
- **Read in the code:** the 10-run history, how a job judges its agents, the miss and pause rules, and which launches the
  global limits cover.
- **Taken from earlier reports:** the cause of the split stall, the growth from 5 to 61 files, the stuck docs agent, and
  the Mac test.
- **Not known:** how often an agent finishes without fixing its problem. Nothing records that today, so I can't say how
  often benefit 1 will matter.
- **My judgment:** the order of the benefits.

## Sources

- **sase** `8f4f31bc99`: `docs/reference/work-units/standing-tasks.md`, `docs/reference/automation/scheduler-jobs.md`,
  `docs/reference/work-units/bead-approved-launch.md`, `src/sase/axe/_chop_lifecycle_completion.py`,
  `src/sase/axe/_state_chops.py`, `glossary:standing-task`
- **sase-core** `fdbdf13c`: `crates/sase_core/src/axe_chop/standing.rs`,
  `crates/sase_core/src/bead/mutation/standing.rs`
- **bugyi-chops** `069ce4b` for the file-split retry limit; **dotfiles** `5acf2cda` for the job settings and limits;
  **bob-cli** release runs through December 28
- **Plan:** `plan:202612/standing_tasks.md` in sase
- **Earlier reports:** [Standing tasks: a home for every scheduled agent](https://github.com/sase-org/sase--research/blob/main/202612/standing_tasks_for_scheduled_work/standing_tasks_for_scheduled_work__final.md),
  [Standing tasks: answers and open decisions](standing_tasks_for_routine_agents.md),
  [Fixing `toobig_split`](https://github.com/sase-org/sase--research/blob/main/202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__final.md)
