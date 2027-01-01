# Standing tasks: what to try, and what's missing

> **Question.** How do I test standing tasks end to end, and which gaps should I consider closing? For example, is a log of everything a standing task did already supported?

[sase-org/sase](https://github.com/sase-org/sase) · [bobs-org/sase-bob](https://github.com/bobs-org/sase-bob) · checked 2027-01-01 on sase `d019cee01d`

## Answer

- **The feature is live.** Seven standing tasks are open, and scheduled jobs can no longer start agents without one.
- **The log is only partly supported.** Each standing task lists its runs, newest first, with a result for each. But a run doesn't say which agents worked on it, and the published pages are wrong.
- **Start with steps 1 to 5 below.** They change nothing. Steps 6 to 8 are easy to undo or get refused. Steps 9 to 12 can start real agents.
- **One task needs you now:** `bob-cli-1b5` (bob-cli's docs) missed twice, so nothing will retry it until about January 8. See step 9.

## How it works

A **standing task** is a bead whose title should stay true, such as "Python files stay within 700 lines". A **run** is one attempt to make it true again.

```mermaid
---
title: "What happens when a standing task's statement is false?"
accTitle: "Life of one run of a standing task"
accDescr: "A scheduled check finds a statement false. If the task is free, SASE records a run, starts agents and checks again. The run ends as fixed, missed or interrupted. Two misses on an item set it aside; three in a row pause the task."
config:
  layout: dagre
  flowchart:
    rankSpacing: 26
    nodeSpacing: 26
    wrappingWidth: 240
---
flowchart TD
  C["`**Scheduled check**<br/>finds the statement false`"]
  G{{"`**May a run start?**`"}}
  N["`**Nothing starts**<br/>the reason is recorded`"]
  R["`**Run recorded**<br/>then agents start`"]
  W["`**Checked again**<br/>after the last agent ends`"]
  F["`**fixed**<br/>task stays open`"]
  I["`**interrupted**<br/>one free retry`"]
  M["`**missed**<br/>the item is still false`"]
  S["`**Item set aside**<br/>for seven days`"]
  P["`**Task paused**<br/>until you resume it`"]
  C ==> G
  G -->|"no: paused, busy, set<br/>aside or at its limit"| N
  G ==>|"yes"| R
  R ==> W
  W ==>|"item gone"| F
  W -->|"agent cut off"| I
  W -->|"item still there"| M
  M -->|"2nd miss on<br/>this item"| S
  M -->|"3rd miss<br/>in a row"| P
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class C,R,W focus
  class G decision
  class N,F,I,M,S,P outcome
```

*A run is judged by repeating the check, not by what the agent says. The standing task stays open whatever the result.*

## What to try

### Look around (changes nothing)

| # | Do this | You should see |
| --- | --- | --- |
| 1 | `sase standing` | All seven tasks, with problems first. Each row shows the job and its last check. |
| 2 | `sase bead show sase-29k` | A **RUNS** list: `fixed`, `missed` and `interrupted`, with the file and its line count. |
| 3 | `sase bead show sase-2au` | One run: what was wrong (728 lines), the result and the commit. |
| 4 | `sase standing check sase-29k` | What is false right now. I got 24 files in 8 seconds. It starts nothing. |
| 5 | The TUI, below | The same facts, with the runs folded under their task. |

For step 5, run `sase tui -t artifacts` and press these keys:

1. `3` opens Beads.
2. `/`, then type ` task_type:standing` and press `Enter`. You need the filter, because sase alone has 1,943 tasks.
3. `j` selects the first row. **Don't skip this:** after filtering, nothing is selected and `l` does nothing.
4. `l` unfolds the runs, and `h` folds them.

![The Beads pane with a standing task unfolded and eight numbered callouts](standing_tasks_guide_beads_pane.png)

*A test screenshot from the sase repo with made-up data. The numbers are mine.*

| | What to check |
| --- | --- |
| **1** | The filter. |
| **2** | The standing task: `⟳`, then its state. |
| **3** | Its runs: `●` running, `✓` fixed, `◐` missed, `✗` interrupted. |
| **4** | The state. It says `waiting` while no agent has started yet. The list on the left still says `running`. |
| **5** | Runs started today, out of the daily limit. |
| **6** | Items that no run will touch for now. |
| **7** | The history, up to 20 runs. |
| **8** | `z` pauses or resumes. |

### Pause and get refused (easy to undo)

| # | Do this | You should see |
| --- | --- | --- |
| 6 | Select `sase-29l`, press `z`, give a reason. Run `sase standing`. Press `z` again. | The task turns `‖ paused` and moves to the top, with the command that resumes it. The second `z` asks you to confirm. |
| 7 | Press `w` or `s` on a standing task | A message that the scheduler owns it. |
| 8 | `sase standing start bob-cli-1b5 -w "Testing a refusal"` | No run, because everything is set aside. **Do this before step 9.** |

Use `sase-29l` for step 6 because it has no runs. Resuming a task also forgets its earlier misses.

### Start real agents

| # | Do this | You should see |
| --- | --- | --- |
| 9 | `sase standing resume bob-cli-1b5` | The docs job may try again at its next check, within about three hours. |
| 10 | Ask any agent to run `sase standing start sase-29l -w "Testing a request"` | The agent gets a run ID and keeps working. You get a triage gate with **Launch** and **Close**. Choose **Close** and nothing starts. |
| 11 | `sase standing start sase-29l -w "Testing a start"` | One run with two agents: one updates the docs, then one polishes them. |
| 12 | `sase bead close <run-id> -R canceled -r "Testing cancel"` | Both agents stop. The standing task stays open. |

Afterwards, `sase notify list -t standing -a` shows every notice so far. Five have already fired for real: two runs stuck in the queue for six hours, two that couldn't be judged for hours, and one item set aside.

### What you can skip

- **Crashes, restarts, three misses in a row, and jobs without a standing task.** Automated tests cover these, and they're hard to cause by hand.
- **Runs you review in Obsidian.** Only the bob-cli release task works this way, and you can't trigger it safely. Two real ones have finished: `bob-cli-1bj` and `bob-cli-1bs`.

## Is the log supported?

**Partly. The record exists, but you can't follow it from a standing task to the agents that did the work.**

| You want | Today |
| --- | --- |
| Every run, newest first | ✅ CLI, TUI, and JSON for agents |
| What was wrong, the result, the commit | ✅ On each run |
| **Which agents worked on it** | ❌ Only the other way round: an agent lists its run |
| Grouped by how recent it is | ❌ One flat list |
| Runs older than the newest 20 | ⚠️ Counted, but no command lists them for one standing task |
| Pauses and resumes | ⚠️ Only in `sase bead history <id> -F task_type_fields -f full` |
| When an item was set aside, and until when | ❌ The TUI shows the item but no date |
| A web page to read or share | ❌ Broken: all nine run pages for sase say `open`, though eight had ended |

The missing link to agents is mostly a display problem. Each agent already stores the ID of its run. I matched all eight sase runs that started an agent, one agent each. But I had to search the agents' files to do it.

**I'd build it as one command, one TUI view and one page with the same content.** This is a mock-up. Entries in angle brackets are placeholders:

```text
$ sase standing log sase-29k
Python files stay within 700 lines · 9 runs · 4 fixed, 1 missed, 3 interrupted

TODAY
  ● sase-2aw  waiting      test_artifacts_beads_loading.py    710 lines   toobig-ep
  ✓ sase-2au  fixed        test_escalation_chop_chain.py      was 728     toobig-eo  fe34deed
THIS WEEK
  ◐ sase-29x  missed       cli_work_task.py                   888 → 892   toobig-ek
  ‖ paused <when> · resumed <when> · <reason>
EARLIER · <n> runs, <n> fixed · --all to list them
```

Recent runs get a full line each, and older ones collapse to a count. `-f json` would give agents the same thing.

## Gaps, most useful first

| | Gap | What I saw | What I'd do |
| --- | --- | --- | --- |
| **1** | **No link from a run to its agents** | bob-cli's docs missed twice. Both runs say only "the check still fails". | Show the agents on each run. Then build the log above. |
| **2** | **Published pages are wrong** | See the table above. | Filed as `dev-5v`. Do it before the log's web page. |
| **3** | **A stuck task looks fine** | `bob-cli-1b5` is set aside for a week, but `sase standing` lists it as `open`, among the idle ones. | Add a `set aside` state with the date it ends and the resume command. |
| **4** | **One slow run blocks the rest** | Two runs took 9.6 and 14.6 hours from start to result. The first had landed its fix but waited for the local checkout to catch up. The second sat in the queue for over six hours. | The checkout half is already filed as `sase-2a2`, ready to launch. |
| **5** | **You can't check or start from the TUI** | `z` is the only action on a standing task. | Add both, using the same code as the CLI. |
| **6** | **Splits may not keep up** | 24 files are over the limit, and five have been split since December 30. Each run takes one file. | Let one run take several. The job's `max_proposals: 1` may be all that needs to change; I didn't test it. |
| **7** | **A success can look like a failure** | `sase-2al` landed its fix, but shows `✗ interrupted`. | Call it `fixed` whenever the item is gone. |

Smaller ones:

- **"Can't tell yet" shows as an error.** `bob-cli-1bi` does this now. A fix is in progress in `sase-2av`.
- **`check` hides its reason.** For the same task it prints only `cannot tell: check_failed`, while `sase standing` gives the reason.
- **One hint names a command that doesn't exist**, `sase axe job runs`. Filed as `dev-5w`.

### Requested but not built

- **A weekly public sase release.** It was waiting for `sase-264.1`, which is now closed, so you can start it.
- **Daily and weekly summaries.** Put off because recent ones all existed. I'd still wait.
- **Required attachments.** Left out on purpose, because no standing task needs a file from you yet.

## What I'd do next

1. **Resume `bob-cli-1b5`,** after step 8.
2. **Launch `sase-2a2` and `dev-5v`.** Both are ready.
3. **Scope the log as gaps 1 and 3 plus the command above.** They share the same view.

## How sure I am

- **Ran myself:** steps 1, 2, 3 and 4 (agents use `sase bead read` in place of `show`), the TUI keys in step 5, and the notification list. The numbers are from about 11:30 EST and will change.
- **Read in the code and docs, but didn't run:** steps 6 to 12. They would have changed your live tasks or started agents.
- **Not checked:** why the two bob-cli docs runs failed.

## Sources

- [Standing tasks](https://sase.sh/reference/work-units/standing-tasks/), the reference page, and [runs of a standing task](https://github.com/bobs-org/sase-bob/blob/main/docs/dispatch.md#runs-of-a-standing-task) in sase-bob.
- **Code in sase:** `src/sase/axe/standing_*.py` (runs and results), `src/sase/bead/run_presentation.py` (how a run is shown), `src/sase/bead_pages/publication.py` (pages), `src/sase/ace/tui/widgets/artifacts/beads_standing.py` (TUI).
- **Rules for starting, missing and pausing:** `crates/sase_core/src/axe_chop/standing.rs` in [sase-core](https://github.com/sase-org/sase-core).
- **Earlier research:** [what standing bugs give you](../202612/standing_bug_benefits.md) and [standing tasks for routine agents](../202612/standing_tasks_for_routine_agents.md).
