# Several agent runs on one Obsidian task: the Agent Log

[bobs-org/sase-bob](https://github.com/bobs-org/sase-bob) · 2026-12 · bead `dev-35` · researcher `cld`

> **Question:** Should one Obsidian task be able to go through several agent runs, one after another? If so, where do
> the finished runs go, and what should `d` on the Agent Card do?

## Short answer

**Yes, build it.** The task line shows the current run. A new **Agent Log** section on the task keeps the earlier ones,
one folded line each. `d` moves a run into the log, clears the line, and stops the run if it is still working.

Four things have to be right, and the brief doesn't mention them:

1. **Today, `d` as described would lock the task.** sase-bob refuses to run a task again once its 🤖 link is gone. That
   rule has to change before the new `d` ships.
2. **The recipe has to be saved with the run.** You can edit a task's SASE block after launch, so the block on the task
   may not be the one that ran.
3. **The log has to be hidden from the next agent's task text.** In my test, an unregistered log sent the old recipe
   and the old result to the next agent as if you had written them as notes.
4. **The link to the previous bead must survive a change of project.** The obvious way to add it fails there, and the
   new run would not start.

## Is this a good idea?

Yes. The need is small in numbers, but nothing else covers it.

| What I found in 199 dispatched runs | What it means |
| --- | --- |
| 164 of the 166 runs that returned said "done" | One run is normally enough. The log must cost nothing on those tasks |
| 3 tasks were copied to get a second run, including the one for this feature | A second run already happens. Today it splits the notes and history over two tasks |
| 11 of 14 failed runs still have an open bead | Drop leaves those beads open on purpose. Your cancel request fixes a real leak |

Three gestures already come close, and each misses the same case: **a different recipe on the same task**, such as
research first and then a build.

| Today | What it does | What is missing |
| --- | --- | --- |
| **Request changes** (`r`) | Same job, with feedback. Links the two beads | You can't choose a new recipe |
| **Run again** (`n` on the Task Card) | Starts a new run and replaces the link | The old run vanishes from the task, and the beads aren't linked |
| **Drop** (`d`) | Marks the agent note as dropped | Changes nothing on the task, isn't offered on a running agent, and never stops one |

The main argument against is size: this touches three repositories and the task format. I would build it, but leave out
everything listed under [Not in the first version](#not-in-the-first-version).

## How it looks

A task whose third run is working. The values are made up.

````markdown
- [/] #task Fix login redirect [[agents/2026/demo-3|🤖 demo-3]] ^login
	```sase
	#beau #plan
	```
	- Users must land on the page they asked for.
	- 🤖 **AGENT LOG**
		- *2026-12-24 09:12* — ✕ Failed · plan rejected · [[agents/2026/demo-2|🤖 demo-2]] · 41m
			- **Next:** keep the session store we have.
			```sase
			#plan
			```
		- *2026-12-22 16:40* — ✓ Done · [[agents/2026/demo-1|🤖 demo-1]] · 1h 5m
			- Compares three ways to keep the page across a login. Design only.
			- **Check:** read the last section of the report.
			- **Evidence:** [login_redirect ↗](https://example.com/report)
			```sase
			#beau Research how to keep the page across a login.
			```
````

- **Folded by default.** Each earlier run is one line. The folded header shows the count: `AGENT LOG · 2`.
- **Newest first**, with the time you logged it in front, like every other task log.
- **Quiet.** It uses the same small header and muted rows as the other logs, with the existing robot outline as its mark.
- **Absent until needed.** A task that runs once never gets a log.

### What an entry keeps

| Part | When | Why it is there |
| --- | --- | --- |
| Result, reason, agent link, run time | Always | Answers "what happened?" without unfolding. The link text is also the bead ID |
| Last progress, such as `Epic 3/6` | Stopped or failed runs that have it | These runs have no summary, so this is all they can say |
| Summary | If the run returned one | At most 160 characters |
| **Check** | If the run returned one | At most 240 characters |
| **Evidence** | If there is any | First five links, then `+2 in the note`. Only 2 of 166 runs had more than five |
| **Next** | If you typed it | What the next run should know. No agent can supply this |
| Edits the agent never saw | Only if there were some | Explains a result that ignores something you wrote |
| Recipe | Always | The exact SASE block that ran |

Summary, check and evidence together are short: a median of 335 characters, and 432 at the 90th percentile.

Leave out the model, machine, size, request ID, timeline, gates and commit counts. They describe how the run went, not
what you got, and the agent note is one click away.

**Failed runs will be thin.** None of the 21 failed or dropped runs has a summary. Their entries can only show the
reason, the last progress and the run time, so you may still open the agent note for those.

### Copy or projection?

**Copy what is finished. Show live what is still changing.**

- The result, summary, check and evidence never change after the run, so a copy can't go stale. It also works on your
  phone, in plain Markdown and in `bob query`.
- The one thing that still moves is a run being stopped. Don't store that. Let the plugin draw the existing
  `◌ stopping` chip beside the link in the log, read from the agent note, until the run is gone.

## What the keys mean

```mermaid
---
title: "What happens to a task when its run is over?"
accTitle: "How a task moves from one agent run to the next"
accDescr: "A task with a current run can be accepted, which closes the task. Pressing d logs the run and leaves the task without an agent or recipe. Pressing n logs the run and keeps the recipe. Both lead to a new run, which starts only after the old one has stopped."
config:
  flowchart:
    rankSpacing: 28
    nodeSpacing: 40
    wrappingWidth: 260
---
flowchart TD
  RUN["`**Current run**<br/>its link is on the task line`"]
  DONE["`**Task done**<br/>the last run stays on the line`"]
  IDLE["`**Task without an agent**<br/>run logged, recipe logged`"]
  ARMED["`**Task tagged again**<br/>run logged, recipe ready`"]
  NEXT["`**Next run**<br/>linked to the logged one`"]
  RUN -->|"Enter: accept"| DONE
  RUN ==>|"d: drop to log"| IDLE
  RUN -->|"n: run again"| ARMED
  IDLE -->|"a: new recipe"| ARMED
  ARMED -->|"once the old run has stopped"| NEXT
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class RUN,IDLE,ARMED focus
  class DONE,NEXT outcome
```

*`d` is for a different recipe next, `n` is for the same one again, and both keep the old run in the log.*

`d` opens one small step, so a stop is never a single stray key:

```text
Drop to log                                                 Back
Fix login redirect

   ✕ Failed · plan rejected · 41m
   Next  ▏anything the next run should know (optional)

 ❯ ⏎  Drop to log        Keeps the result, evidence and recipe
```

On a live run the row turns amber, reads **Stop and log**, and names the agents that will stop.

| The run is | `d` does this |
| --- | --- |
| Queued or held, never started | Takes the request back. No entry, and the recipe stays on the task |
| Running, needs you, or unknown | Logs it as `⊘ Stopped`, cancels the bead, stops its agents |
| Failed or declined | Logs it, and cancels the bead if it is still open |
| Returned, waiting for review | Logs it with its real result. A bead that is already done stays done |
| Accepted, or the task is closed | Not offered. Bob doesn't rewrite closed tasks |

`d` never changes the task's status, dates or place in today's note.

## Changes to your requirements

| You asked for | I suggest | Why |
| --- | --- | --- |
| `d` on the Agent Card also adds the next SASE block | Use `a` on the Task Card | That is where recipes are written now. `d` on the Agent Card is only Drop |
| Move the SASE block into the log | Log the recipe **that ran**. Remove the task's block only if it is the same one | If you have already written the next recipe, `d` must not file it as the old one or take it away |
| Remove `#agent` and the link | Same, though only the link is normally there | Picking up a task already removes `#agent` |
| Wait for the agent to return first | You may tag the task early, and the new run waits | Still never two at once, but you don't have to come back |
| `d` cancels the bead | Only a bead that is still open | A finished run's bead should keep saying done |
| Link the new bead to the previous one | Also put the previous result in the new bead's text | A link alone doesn't make an agent look |
| Every drop makes an entry | Not for a run that never started | There is nothing to record |
| *(not asked)* | An optional **Next** line | It is the best input the next agent can get |
| *(not asked)* | **Run again** logs the old run too | Otherwise `n` keeps losing history |

## How it should work inside

### Save the recipe when the agent picks up the task

I compared the recipe in the bead with the block on the task for 61 runs. One differed. The original copy of this
feature's own task also differs: it was changed to a swarm after the first run. Both are tasks being prepared for
another run, which is exactly when `d` is pressed.

Bob reads the block when it claims a task, so it can store the exact text and its checksum on the agent note then. `d`
copies from there. For older notes without it, use the task's block, and say `recipe not saved` if the note is marked
`task_block_changed`.

### One write by you, no second write to the task

- **One command.** Add `--log`, `--next TEXT` and `--keep-recipe` to `bob agents drop`. Under one lock it adds the
  entry, removes the recipe, clears the link and updates the agent note. `n` uses `--keep-recipe`. Plain `drop` stays
  as it is.
- **Safe to repeat.** An entry is keyed by its agent link. If the command stops halfway, running it again finishes the
  job without a duplicate.
- **A stop is a request on the agent note.** For a live run, the command writes `stop_requested_at` and leaves the
  state alone. sase-bob already has a "cancel desk" that closes a canceled task's bead, stops its agents, retries until
  nothing is left, and then marks the note Dropped. A stop request becomes its second trigger.
- **sase-bob never edits the log.** Dispatch hosts change task notes through a queue that syncs through your computer.
  Rewriting "Stopping" to "Stopped" in the task would need a new kind of queued change. The chip avoids that.

### Starting the next run

- **History comes from the task.** `bob agents requests` returns the logged runs. sase-bob accepts a new tag when the
  previous run is linked **or logged**. This also works from another machine, whose local records don't know the run.
- **A new tag waits for a stop.** Today a tag on a task with an unfinished run *joins* that run, so an early tag would
  attach to the agent being stopped. It has to wait instead, and say `waiting for demo-2 to stop`.
- **Link the beads by project.** In the same project, use `derives-from`, as Request changes does. Dispatch doesn't set
  it for a plain new tag today. Across projects that link raises an error and blocks the draft, so use the `related`
  link that sase-bob already writes for linked tasks. This is a real case: this task's first run was in another project.
- **Mind the audience.** Put the previous result and your **Next** line in the new bead only if the old run was public
  or the new bead is private. Otherwise give just the old run's name.

## Risks

| Risk | What to do |
| --- | --- |
| `d` works but the task can't be tagged again | Ship the sase-bob change before the plugin change. The plugin offers the new step only when `bob` supports `--log` |
| The old recipe or result reaches the next agent as your notes | Register the log as a known task section. With a registered log kind in its place, nothing leaked in my test |
| An old recipe launches by accident | Already safe. Bob ignores a `sase` block nested below the first level |
| A stop fails, or the other machine is offline | The chip keeps saying stopping, and the next run keeps waiting |
| The task moves to another note | Bob updates only agents linked on the task line today. Include logged ones |
| Wrong run times on old entries | 53 of 190 notes have a start time five hours early. A time-zone bug fixed on Dec 23 caused it, and no later note has it. Take run time from the note's timeline |
| Clash with `dev-34`, which is changing how agent cards and notes handle failures and restarts | Land that first, or agree on the note keys and chips before starting |

## Other approaches

| Approach | Verdict |
| --- | --- |
| **A new task for each run** | Still right when the goal changes. Wrong for another try at the same goal, because it splits the notes |
| **Several links on the task line** | No new section, but the line keeps growing and it is unclear which recipe is next |
| **A live view of the agent notes** | No copied text, but nothing to see on the phone, in plain Markdown or in queries |
| **Entries in the Work Log** | No new section, but long results would bury short time entries, and its phrases feed the "used before" suggestions |
| **Agent Log** | Recommended |

An [earlier report on the same request](https://github.com/bobs-org/bob-cli--research/blob/main/202612/agent_log_for_repeat_runs.md)
reached the same main idea. I read it after studying the code, and checked its claims. I differ on four points: save the
recipe at pickup, show a stop with a chip and not a second edit, use `n` for a retry in place of a new "As last run"
choice, and link beads across projects.

## Build order

This is an epic. Each step is safe to ship alone, in this order:

1. **bob-cli, format:** register the Agent Log everywhere the four current logs are listed, with shared test vectors.
   Save the recipe on the agent note at pickup.
2. **bob-cli, commands:** `drop --log`, and logged runs in `bob agents requests`.
3. **sase-bob:** accept a logged run, wait for a stop, link the beads, add the previous result, act on stop requests,
   and cancel open beads of failed runs. Plain Drop keeps its current behavior, which tests such as
   `test_drop_with_live_worker_never_kills_it` protect.
4. **bob-plugins:** the `d` step, the log's mark and folding, the stopping chip, and `n`.
5. **Docs and memory:** the pages for agents and task anatomy, the glossary entry below, an update to the *SASE Block*
   entry, and a decision record. `decisions:task-owned-sase-blocks` says to reopen it when "a task needs more than one
   recipe". The new rule: one **live** recipe, any number of logged ones.

Before calling it done, try these on real notes: a failed run, a live swarm, a returned run, a recipe edited after
launch, a drop while a machine is offline, a crash halfway, a moved task, and a next run in another project.

### Not in the first version

- Parallel runs, or several live recipes.
- Logging the run that **Request changes** replaces. That happens on the dispatch host and needs a new queued change.
- An undo for `d`. The entry holds everything needed to put a finished run back by hand, and a stop can't be undone.
- Backfilling old runs, or a page that lists every log.

### Draft glossary entry

> **Agent Log** (*logged run*): The `🤖 **AGENT LOG**` section at the end of a task, listing the agent runs that are over
> for that task, newest first. Each entry keeps the result, a link to the agent note, the run time, the summary, how to
> check it, the evidence, an optional **Next** line from Bryan, and the exact [[sase-block]] that ran. The 🤖 link on the
> task line is the current run and is never in the log. A logged recipe can't launch, and agents don't see the log in
> their task text. `d` on the Agent Card and Run again write entries. Not the [[work-log]], which records Bryan's own
> work, and not the agent note, which keeps the full record of one run.

## What I checked

- Code and docs of `sase` (`42c5c5b869`), `bob-cli` (`b2cb57cf7`), `sase-bob` (`a6e5caa`) and `bob-plugins`
  (`229b939a`). Read-only looks at 215 agent notes, 199 of them dispatched, and the beads of 22 failed, dropped or held
  runs.
- The recipe comparison is a random sample of 70 runs. Nine had no saved recipe to compare.
- The leak and nested-recipe tests ran in a scratch vault with the installed `bob`.
- I built nothing. The look, the folding and stopping a run whose state is unknown are untested.

## Recommended solution

**Build the Agent Log, with `d` as "Drop to log".**

- **On the task:** the line shows the current run. The log keeps earlier ones as one folded line each, with the
  summary, check, evidence and exact recipe copied inside.
- **`d`** asks once, with an optional note for the next run. It logs the run, clears the line, cancels a bead that is
  still open and stops live agents. **`n`** does the same and starts the same recipe again.
- **The next run** waits until the old one is gone, links to its bead in any project, and is told what the last run
  found.
- **Underneath:** save the recipe at pickup, make a stop a request on the agent note, and never let sase-bob edit the
  log.
- **Order:** bob-cli, sase-bob, then the plugin, so `d` never leaves a task that can't run again.
