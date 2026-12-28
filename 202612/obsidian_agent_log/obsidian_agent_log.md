# Run several agents on one Obsidian task, one after another

> **Research query:** What is the best way to let one Obsidian task run several agents or swarms, one at a time, with
> each earlier run moved into an "agent log" on the task, in a design that is intuitive, reliable and beautiful? Is the
> plan a good idea in general, or would you take a different approach? Clearly call out any justified changes to the
> requirements, and end with a recommended solution.

![Infographic titled "One task, one run at a time". The current run, demo-3, stays on the task line with its recipe, and two earlier runs, one failed and one done, fold into the Agent Log below it, newest first. The d key logs the run with its result and exact recipe, the a key writes the next recipe on the Task Card, and the #agent tag requests a run. The next run waits until the previous machine confirms all agents have stopped. When privacy allows, the new bead links to the old one and quotes its result.](obsidian_agent_log_infographic.png)

## Bottom line

**Build it.** All four researchers recommend the same basic design, and I agree with it:

- The task line shows the current run. A task still has at most one live SASE block.
- Pressing `d` on the Agent Card moves the finished run into a new [**Agent Log**](#what-you-would-see) at the end of
  the task: result, how to check it, evidence, agent note link and the exact SASE block that ran.
- You then write the next SASE block with `a` on the Task Card and add `#agent` when you are ready.
- The next run starts only after the old one has really stopped, and its bead
  [links to the old bead](#link-the-beads-and-pass-on-the-result).

The log is the easy part. The work is in three places that would break if `d` only edited the task:

1. **[The task could not run again.](#allow-the-next-run)** sase-bob refuses a new `#agent` when the old 🤖 link is gone.
2. **[Old agents could keep running beside the new one.](#the-owner-confirms-that-the-run-is-over)** sase-bob already
   counts a failed run as over, so it would accept a new tag at once, even with agents left behind.
3. **[The next agent would read the old recipe as your notes](#register-the-log-everywhere-before-writing-one),**
   unless every machine's `bob` knows the new log first.

*Lead report for bead dev-35, 2026-12-28. It merges four independent reports
([cdx](obsidian_agent_log__cdx.md), [cld](obsidian_agent_log__cld.md), [grk](obsidian_agent_log__grk.md),
[gem](obsidian_agent_log__gem.md)) with my own checks of the source. Nothing described as new has been built.*

## Is this a good idea?

Yes, for one specific case: **the same task needs a different recipe next**, such as research and then a build. Nothing
you have today covers it.

| Today | What it does | What it misses |
| --- | --- | --- |
| Request changes (`r`) | Same job again, with your feedback | You can't choose another recipe |
| Run again (`n`) | Starts a new run and replaces the link | The old run disappears from the task, and the beads aren't linked |
| Drop (`d`) | Marks the agent note as dropped | Leaves the task as it was, and leaves a failed run's bead open |
| Copy the task | Gives the second run its own task | Splits the notes and history. This task is itself such a copy |

The need is real but not frequent. In 199 dispatched runs, 164 of the 166 that returned said "done", and three tasks had
been copied to get another run (cld). So a task that runs once must look exactly as it does now.

The stronger reason is cleanup: **11 of 14 failed runs still have an open bead** (cld). Drop leaves those open on
purpose today, and `d` would fix that.

I would not take a different approach. I would cut the scope, as listed under [First version](#first-version).

## What you would see

A task on its third run. All values are made up.

````markdown
- [/] #task Compare export formats [[agents/2026/demo-3|🤖 demo-3]] ^exports
	```sase
	#plan Build the CSV export.
	```
	- Keep the reader's local time.
	- 🤖 **AGENT LOG**
		- *2026-12-28 14:25* — ✕ Failed · [[agents/2026/demo-2|demo-2]] · Tests failed in phase 2
			- **Run:** Plan · 41m · stopped at 2/4
			```sase
			#plan
			```
		- *2026-12-28 13:08* — ✓ Done · [[agents/2026/demo-1|demo-1]] · CSV keeps the dates. JSON keeps time zones.
			- **Check:** Open the two samples in the report.
			- **Evidence:** [Report ↗](https://example.org/report) · [Samples ↗](https://example.org/samples)
			- **Run:** Research · 24m
			```sase
			#research_swarm Compare both export formats.
			```
````

- **Folded, it is one quiet line:** `AGENT LOG · 2`. Unfold it for one line per run, and unfold a run for the rest.
- **The answer comes first.** Each run's line ends with its summary, so you can scan results without opening anything,
  even on a phone or with the plugins off.
- **It looks like the other logs:** same small header, muted rows and line-drawn icon, newest first, stamped with the
  time you logged it.
- **No live status chips inside the log.** They would show `✓ Done` beside `⊘ dropped`. The one exception is
  `◌ stopping`, shown until the old agents are gone.

### What an entry keeps

| Part | When | Why |
| --- | --- | --- |
| Result, agent note link, summary | Always. A failed run shows its reason instead | What happened |
| Check | If returned | How to verify it, which is the next thing you would open the note for |
| Evidence | If any. Keep every link | You asked for all of it, and only 2 of 166 runs had more than five |
| Run: mode, duration, last progress | When known. Progress only if it didn't finish | Tells research from build, and shows how far a failure got |
| Edits the agent missed | Only if there were some | Explains a result that ignores something you wrote |
| SASE block | If the run had one | The exact text and machine that ran |

Leave out the model, machine name, size, IDs, timeline and transcript. They describe how the run went, and the agent
note is one click away. Failed runs will stay thin: none of the 21 failed or dropped runs had a summary (cld).

**Copy or projection? Copy.** A finished run doesn't change, so a copy can't go stale. It also works offline, in plain
Markdown and in `bob query`.

## What the keys do

| The run is | `d` on the Agent Card | Asks first? |
| --- | --- | --- |
| Returned (including thin) or declined | **Log run** | No |
| Failed | **Log run**, "stops anything still running" | No |
| Waiting for your answer, or unknown | **Stop and log** | Yes, because agents may still be working |
| Already dropped, but still on the task line | **Log run** | No |
| Queued or held, never started | **Drop**, exactly as today | No |
| Running, or claimed and about to launch | Not offered | – |
| Accepted, or the task is closed | Not offered | – |

- **`n` (Run again)** logs the old run too, and keeps its recipe as the next draft. Otherwise `n` keeps losing history.
- **`a`** opens the composer once the line is clear. It already does this today.
- **`r` and Enter** don't change.
- `d` never changes the task's status, dates or place in today's note, and it never starts a run.

```mermaid
---
title: "What happens after you press d?"
accTitle: "From pressing d to the next run"
accDescr: "A run that never started keeps today's Drop. Any other run is filed on the task at once. Its owner then cancels the bead if it is open and stops any agents, repeating until nothing is left. Only then can a new tag launch the next run, which links to the previous bead."
config:
  flowchart:
    rankSpacing: 26
    nodeSpacing: 34
    wrappingWidth: 240
---
flowchart TD
  Q1{{"`**Did it ever start?**`"}}
  KEEP["`**Drop, as today**<br/>Recipe and link stay`"]
  FILE["`**Run logged**<br/>Link and old recipe leave the task`"]
  Q2{{"`**Anything still open?**`"}}
  STOP["`**Owner stops it**<br/>Cancels bead, stops agents`"]
  DONE["`**Run settled**<br/>Owner signs the agent note`"]
  NEXT["`**Next run may launch**<br/>New bead derives from the old one`"]
  Q1 -->|No| KEEP
  Q1 ==>|Yes| FILE
  FILE -->|"owner's next check"| Q2
  Q2 -->|Yes| STOP
  STOP -->|"check again"| Q2
  Q2 -->|No| DONE
  DONE -->|"you add #35;agent"| NEXT
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class Q1,Q2 decision
  class KEEP,FILE,STOP focus
  class DONE,NEXT outcome
```

*Logging is instant, but the next run waits until the machine that ran the old one confirms that nothing is left.*

## Changes to your requirements

| You asked for | I recommend | Why |
| --- | --- | --- |
| `d` adds the next SASE block | Use `a` on the Task Card | Recipes are written there now. One key that both files a run and starts another invites mistakes |
| Move the SASE block into the log | [Log the block **that ran**](#save-the-recipe-at-pickup). Remove the task's block only if it is the same | You can edit the block after launch. In 1 of 61 runs it differed (cld), and `d` must not take your next draft |
| Remove `#agent` | Remove the link. Leave a tag you have just added | Pickup already removes `#agent`, so a tag that is there is a new request |
| `d` cancels the bead | Cancel it only if it is still open | A finished bead should keep saying done. In a sample of 44 runs, all 41 that returned had closed theirs |
| Wait for the run to return | Keep this. `d` stays hidden while a run is working | It is your own starting rule. Canceling the task already stops a working run |
| Every drop makes an entry | Not for a run that never started | There is nothing to record, and your recipe should stay where it is |
| Link the new bead to the old one | Also quote the old result in the new bead | The link alone doesn't put the old result in front of the agent ([see below](#link-the-beads-and-pass-on-the-result)) |
| *(not asked)* | Run again logs the old run | Same history, whichever key you use |

## How it should work inside

"Owner" means the machine whose sase-bob dispatched the run.

### Save the recipe at pickup

Bob holds the task's text, under a lock, when a run claims it. Store the exact SASE block, its checksum and its machine
selector on the agent note at that moment. `d` can then work from the vault alone, which matters because Bob
deliberately knows nothing about SASE's bead store. For older notes, use the task's block if the note isn't marked
`task_block_changed`. Otherwise write "recipe not saved" and leave the task's block alone.
[The saved-recipe diagram](#figure-saved-recipe) traces both routes, the comparison with the saved recipe and the edit
flag on older notes, to what stays on the task.

<div id="figure-saved-recipe">

```mermaid
---
title: "Which recipe would the proposed Agent Log keep?"
accTitle: "Which recipe goes into the Agent Log, and what stays on the task?"
accDescr: "Log the recipe saved at pickup and remove only a matching block. For older notes with no saved copy, use an unchanged block. If marked changed, record that the recipe was not saved and leave the draft alone."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 12
    wrappingWidth: 260
---
flowchart TD
  S{{"`**Recipe saved at pickup?**`"}}
  A["`**Log saved recipe**<br/>Exact block that ran`"]
  M{{"`**Same block on task?**`"}}
  K["`**Keep draft**<br/>Edits stay`"]
  R["`**Clear block**<br/>Copy in log`"]
  L{{"`**Block flagged as edited?**`"}}
  F["`**Keep block**<br/>Log “recipe not saved”`"]
  T["`**Log task block**<br/>Then clear it`"]
  S -.->|Yes| A
  S -.->|"No, older note"| L
  A -.-> M
  M -.->|No| K
  M -.->|Yes| R
  L -.->|Yes| F
  L -.->|No| T
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class S,M,L decision
  class A,R,T focus
  class K,F outcome
  class S,A,M,K,R,L,F,T proposed
```

_Log run keeps the draft when it differs from the saved recipe or an older note flags an edit._

</div>

### Logging is one local write

`d` is one local write. Add `--log` and `--keep-recipe` to `bob agents drop`. Under one lock it adds the entry, clears
the link and the matching recipe, and stamps `logged_at` on the agent note. Plain `drop` keeps its current meaning.

- An entry is identified by its agent link, so repeating a half-finished command never duplicates it.
- If a queued change for the task is still on its way, refuse and say so, as Accept does.
- The plugin must save an open editor first. [The card's action code](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-ledger-tools/src/271l-plugin-agent-card.js#L856-L897)
  doesn't, and an autosave could overwrite the new entry.

### The owner confirms that the run is over

`logged_at` asks the owner to finish the run. sase-bob already has the right tool: the
[cancel desk](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/cancel.py)
closes a canceled task's bead, stops its agents and retries until nothing is left. It leaves a bead that is already done
alone. When it finishes, it sets the note to `dropped` and stamps `log_settled_at`.

Use that second stamp, not the `dropped` state, as proof that the run is over. Older dropped runs were left with open
beads, so `dropped` alone proves nothing.

Three details need care. Only cdx caught the first one:

- **`review`, `failed` and `declined` already count as finished** in
  [sase-bob's ledger](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/ledger/states.py#L50-L52),
  and the cancel desk skips finished runs. It must also pick up any run that is logged but not settled.
- **A new tag must wait for an unsettled run.** Today it would join a run that is still open, or replace a failed one
  immediately. The check has to come before both.
- **Late results.** Once a run is logged, harvest must not change its note's state.

The cancel desk runs first in both the one-minute tick and the faster lane, so a finished run normally settles before
you have written the next recipe.

### Allow the next run

Let `bob agents requests` report `logged_runs[]`, newest first. Bob lists a run only if the log entry and the agent note
name each other, so a hand-typed line unlocks nothing. sase-bob then accepts a new tag if the previous run is linked, as
today, **or** logged and settled. This also works when the next run uses another machine. That machine's ledger has never
heard of the old run, but the vault has. If the old owner is offline, the tag waits and says which machine it is waiting
for. [The vault-proof diagram](#figure-vault-proof) follows a new tag through both checks, from the matching records to
the old owner's settlement stamp, and shows where it waits.

<div id="figure-vault-proof">

```mermaid
---
title: "Proposed check for a new tag on another machine"
accTitle: "When can a second machine accept a tag after logging?"
accDescr: "With the old link cleared, the vault must show a matching log entry and agent note. The tag waits for the original machine's settlement stamp, even if that machine is offline."
config:
  flowchart:
    rankSpacing: 20
    nodeSpacing: 25
    wrappingWidth: 255
---
flowchart TD
  V["`**Check the vault**<br/>Old agent link cleared`"]
  M{{"`**Log and note cross-link?**`"}}
  U["`**Unverified history**<br/>Log cannot authorize launch`"]
  S{{"`**Owner stamped log_settled_at?**`"}}
  W["`**Tag waits**<br/>Name the owner if offline`"]
  P["`**Tag accepted**<br/>Next run may launch`"]
  V -.->|"check both links"| M
  M -.->|No| U
  M -.->|Yes| S
  S -.->|No| W
  S -.->|Yes| P
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class V,U,W focus
  class M,S decision
  class P outcome
  class V,M,U,S,W,P proposed
```

_After logging, another machine can accept the tag only when the two records match and the original machine confirms the run has stopped._

</div>

### Link the beads and pass on the result

- **Always use `derives-from`,** as Request changes does. Ordinary dispatch doesn't write it today.
- **Across projects** it fails now only because sase-bob
  [looks the old bead up in the new project](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/sase_api.py#L919-L933).
  SASE's core
  [accepts a bead from another project](https://github.com/sase-org/sase-core/blob/b93cd578925d03faa613156431e31d8f96328513/crates/sase_core/src/bead/mutation/links.rs#L792-L806),
  so skip that lookup when the prefix differs.
- **Quote the old result in the new bead:** outcome, summary, check and evidence, marked as data. SASE adds linked items
  to a prompt only for documents,
  [not for beads](https://github.com/sase-org/sase/blob/42c5c5b8694750a41eb3722d168a8c28542ce6f9/src/sase/artifact_ref_prompt_rendering.py#L165-L215).
- **Protect private runs.** If the old run is not known to be public and the new bead may be, leave out both the link
  and the quote, and launch anyway. sase-bob already applies this rule to linked tasks.

[The bead-history diagram](#figure-bead-history) separates these checks: a different project changes the lookup, while a
privacy risk drops the link and the quote but not the launch.

<div id="figure-bead-history">

```mermaid
---
title: "Proposed rules for passing on a run’s result"
accTitle: "When may the new bead inherit the previous result?"
accDescr: "If the new bead may be public and the old run is not known to be public, omit both the link and the quote and launch anyway. Either safe case permits both, even across projects."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 24
    wrappingWidth: 245
---
flowchart TD
  N{{"`**New bead possibly public?**`"}}
  O{{"`**Old run known public?**`"}}
  X["`**Launch without history**<br/>Omit link and quote`"]
  D{{"`**Different project prefixes?**`"}}
  B["`**Skip local lookup**<br/>Old bead belongs elsewhere`"]
  Q["`**Use derives-from**<br/>Quote the result as data`"]
  N -.->|"Yes or unknown"| O
  N -.->|"No, private"| D
  O -.->|"No or unknown"| X
  O -.->|Yes| D
  D -.->|Yes| B
  D -.->|No| Q
  B -.->|"across projects"| Q
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class N,O,D decision
  class B,X focus
  class Q outcome
  class N,O,X,D,B,Q proposed
```

_Either a private new bead or a known public previous run permits linking and quoting the result, even across projects._

</div>

### Register the log everywhere before writing one

I repeated cld's test in a scratch vault. With an unregistered `AGENT LOG`, the old result, check and recipe all appeared
in the next agent's task text. With a registered kind of log, none did. A SASE block nested in a log entry stayed
inactive in both cases.

So every machine needs a `bob` that knows the Agent Log before the first entry is written. Treat it like the Work Log in
sync merges, moves, archives, splits, tidying and recurring tasks. One exception needs new code: when a task moves, Bob
[updates only the agent notes linked on the task line](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/residence.rs#L55-L70).
It must update the logged ones too.

## Where the reports disagreed

| Question | Positions | Decision |
| --- | --- | --- |
| Offer `d` on a working run? | cld, gem: yes, after a confirmation. cdx, grk: no | **No, for now.** It matches your brief. The stop logic is the same, so adding it later is a small card change |
| Close a returned run's bead as `superseded`? | grk: yes. Others: leave it done | **Leave it.** Those beads are already closed |
| Where does the logged recipe come from? | cdx, grk: the bead. cld: saved at pickup. gem: the task | **Saved at pickup.** Bob can't read beads, and the task's block may have changed |
| What unlocks the next run? | grk: ledger only. cld, gem: the log. cdx: log and note must match | **Log and note must match.** The ledger can't see other machines, and a log line alone can be typed by hand |
| Link across projects? | cld: `related`. cdx, gem: `derives-from` | **`derives-from`.** The core allows it |
| Private old run, public new bead? | cdx: refuse to launch. gem: skip the link | **Skip the link.** The task still shows the history |
| Does "starts after" count a logged run as finished? | cdx: yes, if it returned done. Others: not covered | **No.** [See below](#starts-after-and-a-logged-run) |
| Add a "Next" note when logging? | cld: yes | **No.** Your next SASE block says it better, and the prompt would slow every `d` |

### Starts after and a logged run

If task B "starts after" task A, and you log A's run, B will wait. I confirmed this with the installed `bob`, which
reports `not_started`. I think that is right: you logged A instead of accepting it, so A isn't finished. Only the wording
should change, from "No agent works on it" to something like "Its last run was logged".

## Risks

| Risk | What to do |
| --- | --- |
| `d` ships before sase-bob is ready, and tasks get stuck | Release in the [order below](#first-version). The plugin offers **Log run** only if `bob` supports `--log` and sase-bob reports that it can settle logged runs |
| Two runs at once | The next tag waits for `log_settled_at`, on every machine |
| `d` stops something you wanted | Ask first when agents may be working. The card names what will stop |
| Overlap with dev-34, which changes when a run is called failed | Either can land first. Agree on the new note keys and on who owns the chip code. dev-34 should also make "failed with agents still running" rarer |
| Long recipes make long tasks | They fold. The cost is file size, not reading time |

## First version

Build it as an epic, in this order. Each step is safe to ship alone.

1. **bob-cli, format.** Register the Agent Log in Bob and in the plugin copies of its parser, with shared test cases.
   Save the recipe at pickup. Update `bob` on every machine.
2. **bob-cli, commands.** `drop --log`, `logged_runs[]`, and agent notes that follow a moved task.
3. **sase-bob.** Settle logged runs, make new tags wait, accept logged runs, and link and quote the previous run.
4. **bob-plugins.** The `d` and `n` changes, the log's look and folding, and saving the editor first.
5. **Docs and memory.** The [glossary entry below](#draft-glossary-entry-for-bob-cli), updates to *SASE Block* and the task
   anatomy docs, and a decision record that amends `task-owned-sase-blocks`: one live recipe, any number of logged ones.

**Leave out for now:** parallel runs, several live recipes, `d` on a working run, logging the run that Request changes
replaces, undo, and filling in old runs.

**Before calling it done, try these on real notes:**

- Research, then a build, then a review on one task: three beads, two links, two log entries.
- A failed swarm with an agent still running: it stops, and an early `#agent` waits for it.
- A recipe edited after launch: the log has the old one, and your draft is untouched.
- A crash at each step of `d`, then `d` again: one entry, nothing lost.
- A next run on another machine, in another project, and from private to public.
- A logged task that moves to another note.

### Open questions with defaults

| Question | Default |
| --- | --- |
| Label for `d` on a returned run | **Log run**. "Drop" sounds like throwing away good work |
| Agent note state after logging | `dropped`, with its real outcome kept. No new state, because three repositories share the list |
| Where the saved recipe lives on the agent note | In the part of the note that Bob manages |
| Old owner stays offline | Keep waiting and name the machine. No override in the first version |

### Draft glossary entry for bob-cli

> **Agent Log**: The `🤖 **AGENT LOG**` section at the end of a task. It lists the task's earlier agent runs, newest
> first, one entry per run or swarm. An entry keeps the result, agent note link, summary, check, evidence, duration and
> the exact [[sase-block]] that ran. `d` on the Agent Card and Run again write it. The 🤖 link on the task line is the
> current run and is never in the log. A logged SASE block can't launch, and agents don't see the log in their task
> text. Not the [[work-log]], which records Bryan's own work.

## What I checked

- Source of sase-bob `a6e5caa`, bob-cli `b2cb57cf7`, bob-plugins `229b939a`, sase `42c5c5b8` and sase-core `b93cd578`.
- Four small tests with the installed `bob` in scratch vaults:
  [the leak](#register-the-log-everywhere-before-writing-one), a registered log as a control, a nested SASE
  block, and "starts after".
- The bead status of 44 finished, failed, dropped or held runs. This was a sample of the smaller projects, not all runs.
  The larger counts are cld's, and I did not repeat them.
- I did not build anything, launch or stop a real run, or try the design in Obsidian. The look and the folding are
  proposals.

## Recommended solution

**Build the Agent Log, with `d` as "Log run".**

- **On the task:** one current run on the line, and earlier runs in one folded log with the answer, check, evidence and
  exact recipe.
- **`d`** logs the run at once, clears the line, cancels a bead that is still open and stops leftover agents. It asks
  first only when agents may still be working. **`n`** does the same and keeps the recipe.
- **The next run** waits until the old run's machine confirms that nothing is left. Its bead derives from the old bead
  and quotes the old result.
- **[Order](#first-version):** bob-cli on every machine, then sase-bob, then the plugin.
