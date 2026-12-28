# Standing tasks: answers and open decisions for agents that routines start

2026-12-27 · bead `dev-30` · about the Bob task *Agents launched via routines should require a "recurring task"!*

> **Question:** What are the answers to that task's open questions, and which important decisions are missing from it?

## Short answer

**Build it, with three changes.**

1. **Call it a standing task, and call each piece of work under it a run.** "Recurring task" already means something
   else in Bob.
2. **Link runs to the standing task. Don't nest them, and don't use Obsidian's repeating tasks.** SASE can't store a
   task bead under another one, and dispatch refuses any task with a `repeat` field.
3. **Don't make an Obsidian task for every run.** Make one only when you would review the result.

Much of this shipped today. `sase bob add <bead> --keep --agent` makes a Bob task for an existing bead, starts an agent,
and leaves the bead open afterward. If that bead already has an open Bob task, it returns that one.

The biggest gap in the current plan is a brake. Your config sets both global launch limits to 1,000,000, so one bad check
could start agents until you notice.

## How it would work

```mermaid
---
title: "What happens each time a standing task is checked?"
accTitle: "Life of one standing task"
accDescr: "A routine runs the check. If the statement is true nothing happens. If it is false and no run is open, the run is either quiet or gets an Obsidian task. After the work lands, the check looks again at the item that started the run. A pass frees the standing task. Two misses in a row pause it and ask Bryan."
config:
  layout: dagre
  flowchart:
    rankSpacing: 26
    nodeSpacing: 34
    wrappingWidth: 260
---
flowchart TD
  C["`**Routine runs the check**<br/>on its normal schedule`"]
  T{{"`**Is the statement true?**`"}}
  Z["`**Do nothing**<br/>no agent, no task`"]
  B{{"`**Is a run still open?**`"}}
  J{{"`**Would you review it?**<br/>set once per standing task`"}}
  Q["`**Quiet run**<br/>shown only on the bead`"]
  O["`**Obsidian task**<br/>you review it as usual`"]
  A{{"`**Work landed.<br/>Is that item fixed?**`"}}
  F["`**Free again**<br/>the standing task stays open`"]
  P["`**Pause after two misses**<br/>and ask you once`"]
  C --> T
  T -->|"yes"| Z
  T ==>|"no"| B
  B -->|"yes, wait"| Z
  B ==>|"no"| J
  J -->|"no"| Q
  J -->|"yes"| O
  Q --> A
  O --> A
  A ==>|"yes"| F
  A -->|"no"| P
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class C,Q,O focus
  class T,B,J,A decision
  class Z,F,P outcome
```

*A standing task is a statement that should stay true. An agent starts only when a script finds it false, and the same
script decides whether the work fixed it.*

This is how one would look in SASE. The `RUNS` list exists today. The `standing` type and the IDs are made up:

```text
◆ sase-sb1 · The sase docs are up to date                    standing · open
  RUNS
    ● sase-2a1   running 14m       112 commits since the last refresh
    ✓ sase-27c   done · Dec 24     104 commits since the last refresh
    ◐ sase-25f   partial · Dec 20  Two pages still describe the old flow
```

## Your open questions

| Question | Answer | Why |
| --- | --- | --- |
| What should it be called? | **Standing task** | Bob's docs already define a recurring task, with its own *recipe*, *record* and *occurrence chain*. Your notes already say "standing bug" in four places, but a release or a summary isn't a bug. *Goal*, *routine* and *gate* are all taken in SASE. |
| What are the children called? | **Runs** | SASE already uses this word for work on an existing bead. |
| Recurring tasks, or project and area notes? | **Neither** | The standing task lives in SASE. Each run that needs you is an ordinary one-time task in the project's note. |
| New task bead type, or a new kind of bead? | **A new task type, `standing`** | `#for` accepts only task beads. Feature flags already work this way. The type must do three things: never close because a run finished, refuse to be closed by an agent, and stay out of triage. |
| Nest the runs under it? | **No, link them** | `decisions:run-links-to-its-bead`: one nested task bead breaks every read of the store. The `RUNS` list gives you the nested look. |
| Does this replace routines? | **Only the launch step** | Something still has to run the check on a schedule. Just two of your jobs start agents: `toobig_split` and `refresh_docs`. Once both have moved, SASE can refuse a scheduled launch that names no standing task. |
| How does an agent start a run? | **It asks, and you approve** | Agents can't use `sase bob add`, and Bob refuses `#agent` from them. Keep both rules. The agent opens a gate, and your approval runs the command. |
| What about "recurring task gates"? | **Call them checks, and reuse scheduler jobs** | A SASE gate already means "ask Bryan". Jobs already have triggers, per-project settings and structured output. Task templates don't fit here, because they only fill in dates, not a file path. |
| Required attachments? | **Not yet** | None of your examples needs one. Attach the check's output to the run instead, so the agent sees why it started. |
| Does it live forever? | **Yes, with status `open`** | A `ready` bead goes to triage, so it would come back to you after every run. |

## Decisions you haven't listed

The first three matter most. Each has a default that a plan can use.

### 1. Does every run need an Obsidian task?

![Stacked bars for December 15 to 27. Bob started 194 agents and the file-split routine landed 92 commits. On December 22 there were 35 agents and 31 splits, 66 in all.](standing_tasks_for_routine_agents__run_volume.png)

*December 22 to 24 include a backlog left by a five-day stall. Over the last 30 days, splits averaged four a day.*

`sase bob add` counts a task awaiting your review as open. The next run therefore waits until you close the last one.
That is right for a release and wrong for file splits, which would stop until you reviewed each one.

**Default:** a quiet run, recorded only on the bead, when a script can prove the result. An Obsidian task when you would
want to look. Quiet runs are new work: SASE can store the link, but no routine writes it yet.

### 2. What stops a runaway?

SASE normally stops at 12 launches a day or 8 unreviewed returns. You turned both off, which made sense while you started
every agent yourself.

**Default:** each standing task gets one run at a time, its own daily limit, and a pause after two misses in a row. The
pause makes one Obsidian task for you.

### 3. How far back does the statement reach?

![A grid of 1,232 daily notes from July 2023 to December 26, 2026. Only the last 40, from November 17 on, have a summary.](standing_tasks_for_routine_agents__summary_gap.png)

*Taken literally, your daily-summary example asks for 1,192 runs.*

**Default:** every statement that covers history names a start date, such as "since November 17".

### The rest

| Decision | Why it matters | Default |
| --- | --- | --- |
| **What proves a run worked?** | An agent can say `done` while the statement is still false. | Run the check again on the item that started the run. |
| **Where does the check live?** | It is a command that runs with nobody watching. Vault notes and beads sync between machines. | In your config, never in a note or bead. `decisions:task-chips-name-a-template` protects agent prompts the same way. |
| **Which machine runs it?** | The lock that prevents duplicates covers one machine only. | Exactly one machine, named in config. |
| **How do you pause it?** | Canceling a bead stops its agents. A snooze ends on a date. | A pause switch. Closing the bead retires it. |
| **What if an agent spots the problem first?** | It would file a new bug. A `+1` on the standing task would make it `ready` and send it to triage. | `/sase_new_task` finds the standing task and adds a note. `+1` never changes its status. |
| **When does a commit count restart?** | If it restarts at launch, a failed run hides the problem for another 100 commits. | When the work lands. |
| **Can it run at 2 AM?** | Routines know "every 24 hours", not a time of day. | Add a "not before" time when the release needs it. |
| **How much history shows?** | At four a day, one bead collects about 1,500 runs a year. The CLI prints them all. | Show the newest 20 and a count. |

## Your first use cases

| Statement | True today? | Verdict |
| --- | --- | --- |
| Python files stay at 700 lines or fewer | No, 5 are over | **Yes, as quiet runs.** Fix the check first: `just toobig` passes today, because it fails only above 1,000 lines. Keep the 10-minute schedule too. One file a day can't keep up with four. |
| Docs are up to date | Yes: 83 commits since the last refresh, limit 100 | **Yes, and do it first.** It ran about once a week this month, and the limit can already be set per project. |
| Past days and weeks have summaries | Yes since November 17 (days) and week 27 (weeks) | **Use the task templates you added today.** `bob templates add day-summary` is safe to repeat, so a daily schedule is enough. Run it on the Mac, because servers may not write today's note. |
| Release sase and bob-cli | No. sase last shipped on [October 25](weekly_commits_2026_12_20_to_27.md), bob-cli on December 16 | **Yes, but start an agent only when a release is stuck.** bob-cli shows why. Its scheduled release needs no agent, but it has failed 21 times since December 16. 322 commits are waiting, and the last attempt was blocked by one Mac-only test (`bob-cli-14e`). For sase, finish the release train first. |
| Delete the 3 largest unused features every day | Never | **No.** This is a quota, so it never becomes true and never stops. Try a weekly list that you pick from. |
| *My addition:* `master` is green, one per repo | Not checked | **Yes, after the pilot.** `ci_watch` already detects failures for the sase repos, but by design it starts no agents. |

## What I would do

1. **Pilot the docs refresh with what you have.** Make one bead by hand and leave it `open`. Have the job run
   `sase bob add <bead> --keep --agent` instead of launching its own agents. Try it for two weeks.
2. **Build the `standing` type** with the three rules above, the brakes from decision 2, and glossary entries in SASE and
   Bob.
3. **Add quiet runs, then move file splits.** After that, let SASE refuse scheduled launches without a standing task.
4. **Add releases, then CI.** Start with "bob-cli's release train is moving".

**Three calls only you can make:**

- **Is a quiet run acceptable?** Your notes say every run should be an Obsidian task. I would say yes for file splits
  only.
- **What daily limit should file splits get?** I suggest 12. The worst recent day landed 31.
- **Do older days ever get summaries?** I suggest no.

Suggested glossary text:

> **Standing task:** a task bead for a statement that should stay true. It stays open until you retire it. A check starts
> a run when the statement is false.
>
> **Run:** one attempt to make it true again. It has its own bead, linked to the standing task.

## How sure am I?

- **Read in the code or docs:** the refusals, the reuse rule, the `RUNS` list, the triage and `+1` rules, and your limits.
- **Measured today:** agent starts, split commits, summaries and file lengths. Splits count landed commits, so failed
  attempts are missing.
- **Not tested:** `sase bob add` from a scheduled job, and from a gate you approve. Its docs allow a scheduler, but step 1
  is the first real try. The docs job also resets its commit count when its own agents succeed, so that logic has to move.
- **My judgment:** the names, the daily limit, two misses, and 20 rows.

## Sources

- **sase** `c2ae808a12`: `docs/reference/automation/scheduler-jobs.md`,
  `docs/reference/work-units/{bead-approved-launch,bead-triage}.md`, `src/sase/bead/_cli_detail_sections_runs.py`,
  `Justfile`; `decisions:run-links-to-its-bead`, `decisions:goal-ledger`, `decisions:canceled-bead-stops-agents`
- **sase-bob** `0707840`: `src/bob_sase/{add,claim,for_bead,scan}.py`, `docs/commands.md`
- **bob-cli** `f46f69ceb` and its release runs up to December 27: `docs/{recurring-tasks,task-templates,agents}.md`;
  `decisions:bob-owns-recurring-occurrence-spawn`, `decisions:agent-tasks-land-in-today`,
  `decisions:task-chips-name-a-template`
- **dotfiles** `d06a8c2c` for routines and limits; **bugyi-chops** `069ce4b` for `toobig_split`
- **Earlier reports:**
  [A Bob task for a bead that already exists](https://github.com/sase-org/sase--research/blob/main/202612/bob_task_for_existing_bead/bob_task_for_existing_bead__final.md),
  [Fixing `toobig_split`](https://github.com/sase-org/sase--research/blob/main/202612/toobig_split_stall_and_queue_redesign/toobig_split_stall_and_queue_redesign__final.md),
  [Nightly release agent](https://github.com/sase-org/sase--research/blob/main/202612/nightly_release_agent/nightly_release_agent.md),
  [Task templates and task chips](https://github.com/bobs-org/bob-cli--research/blob/main/202612/task_templates_and_task_chips/task_templates_and_task_chips.md)
