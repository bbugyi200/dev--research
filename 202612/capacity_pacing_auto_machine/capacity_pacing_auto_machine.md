# Let Bob pick the machine: `%sase:auto`

> **Research query:** What is the best way to implement capacity pacing, where `%sase:auto` in Bob's capture syntax picks
> the machine with the highest available capacity percentage, so that it is intuitive, reliable and beautiful, and is it a
> good idea at all? It must be possible to turn it off in configuration and to exclude a particular machine, such as a
> MacBook; it needs a glossary term; and while it is on, `%o:a` and `%sa` should expand to `%sase:auto `, with Backspace
> deleting "auto" and opening machine completion. Should the number of queued agents or anything else count, would you take
> a different approach, which requirements should change, and what solution do you recommend?

![Infographic titled "Capacity pacing: Bob picks a machine once, when you save a task", labeled as a Bob capture design proposal. A note reading %sase:auto points to the middle of three machines. North is 22% free, 7 of 32 units. South is 40% free, 8 of 20 units, and is picked. The laptop is 100% free but excluded. The task is saved as sase @south, and pressing Backspace before saving lets you choose manually. Bob picks the highest percentage free among eligible machines with room for one agent, compares queue size relative to capacity if all are full, and saves to the allowed default with a notice if there are no usable readings. In a simulated replay of 267 captures, the share whose first agent waited over 5 minutes for capacity fell from 4% with manual choice to 0.6% with automatic choice.](capacity_pacing_auto_machine_infographic.png)

## Bottom line

**Verdict: build it.** Bob should pick the machine once, when you save the capture, and write that machine's real name
into the task. The note says `sase @south`, never `sase @auto`.

- **Keep your percentage rule, with one guard:** prefer machines that have room for an agent right now. The full rule is
  in [How Bob picks](#how-bob-picks).
- **Don't subtract the queue.** Use it only [when every machine is full](#when-the-queue-counts).
- **The main gain is one less decision** in almost every agent capture. The faster starts are
  [real but small](#what-the-replay-shows).
- **It needs two code changes**, in `bob-cli` and Bob Mac Capture, then a config change in chezmoi. SASE and `sase-bob`
  stay as they are. The steps are in [Recommended solution](#recommended-solution).

Changes to the task itself are listed in [What I changed in your requirements](#what-i-changed-in-your-requirements).
Nothing here has been built yet, and the replay is a simulation: see [What I am less sure of](#what-i-am-less-sure-of).

This repository is public, so machine names here are stand-ins: **north** is the default server (32 units), **south** is
the second server (20), and **laptop** (4) is the one you want left out. A planner or researcher holds 1 unit and a coder
holds 4.

## Is it a good idea?

Yes, mostly because it removes a decision from almost every agent capture. The faster starts are real but small.

### What the replay shows

I replayed 267 of your captures from Dec 21–31 against the load both servers actually had, letting each proposed rule
choose the server.

![Bar chart of the share of replayed captures whose first agent waited more than five minutes for room. At today's limits: always the default machine 33%, picked by hand 4%, percentage minus queue 0.7%, and the other three capacity rules 0.6%. With a quarter less capacity: 53%, 17%, 9%, and 5% for each of the other three.](capacity_pacing_auto_machine__final-replay.png)

*Simulated from run records. [Scalable version](capacity_pacing_auto_machine__final-replay.svg)*

- **Picking by hand already works well.** About 10 of the 267 tasks would have waited more than 5 minutes for room.
  Automatic picking cuts that to about 2.
- **The benefit grows as the machines fill up**: 17% down to 5% with a quarter less capacity.
- **The exact formula barely matters.** Your percentage and "percentage left after the agent starts" chose differently in
  3 of 285 captures. So the simplest rule you can predict should win.

### Two limits to accept

1. **Bob can't know what a task needs.** Work that must run on a particular machine still needs its name.
2. **The choice can go stale.** A draft saved today and tagged `#agent` next week keeps today's machine. You can pick
   again with `@route+id %sase:auto`.

## How it should feel

![Mockup in three steps. Typing %o:a adds a recipe line reading %sase:auto, with a preview line that says runs on south, auto, 40% free, and a hint that Backspace chooses a machine. Pressing Backspace removes only the word auto and opens the machine menu: north, south, laptop marked not automatic, and auto as the last row. Saving writes a sase block addressed to @south.](capacity_pacing_auto_machine__final-panel.png)

*Mockup, not a screenshot. [Scalable version](capacity_pacing_auto_machine__final-panel.svg)*

Each Backspace takes back one thing Bob added. Only the first step is new:

| Key | After `%o:a` | After `%sa` |
| --- | --- | --- |
| expands to | `%sase:auto ▏` | `%sase:auto ▏` |
| `⌫` | `%sase:▏` and the machine menu | `%sase:▏` and the machine menu |
| `⌫` | recipe line gone, `%o:agent` stays | your original `%sa` |

- **The preview names the machine before you save**, in that machine's color. The success message names the one written.
- **The menu keeps its order, letters and Return.** `auto` is added as the last row with no letter of its own. If it
  took part in letter assignment, it could steal a real machine's shortcut.
- **Typing `%sase:` out in full still opens the menu**, because typing the colon yourself means you want to choose.

## How Bob picks

1. **Keep the usable machines.** The machine must allow automatic work, have a reading under 3 minutes old, have answered
   Bob's latest check, and not be `blocked`.
2. **If any has room for a default agent, take the highest percentage free** among those.
3. **If none has room, take the shortest line for its size:** lowest `(used + queued) / limit`.
4. **If none is usable, use the default machine and say so.** If the default is excluded, use the first allowed machine.

Ties go to the default machine, then config order. When one draft holds several tasks, each earlier task that will start
an agent counts as 1 unit on its machine.

**Example from this afternoon:**

| Machine | Free | Percentage free | Queued | Result |
| --- | ---: | ---: | ---: | --- |
| north | 7 of 32 | 22% | 7 | second |
| south | 8 of 20 | 40% | 3 | **picked** |
| laptop | 4 of 4 | 100% | 0 | excluded |

Without the exclusion, the idle laptop would win. [That setting](#changes-in-bob-cli) is essential to a percentage rule.

### When the queue counts

**Only when every machine is full.** All 7 agents queued on north were waiting for their own lower limits (20 or 24
units), while 7 units sat free. SASE [starts a later agent that fits](https://github.com/sase-org/sase-core/blob/363b4b9944dd5ec5cc0e0766de39ff9e0705660c/crates/sase_core/src/runner_capacity/waiters.rs#L88-L101)
ahead of waiting ones that don't, so a new planner would have started at once. Subtracting the queue would have hidden
that room. In [the replay](#what-the-replay-shows) it nearly doubled the slow starts when capacity was tight (9% against
5%).

### What else did I consider?

| Signal | Use it? | Why |
| --- | --- | --- |
| Machine stopped answering | **Yes** | Bob [keeps showing the last good number](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/agents/capacity/mod.rs#L135-L142) for up to 3 minutes. That's fine to look at, but not to send work to |
| Several tasks in one draft | **Yes** | Otherwise they all see the same reading |
| Tasks sent in the last minute or two | Not yet | In the replay it changed nothing measurable at today's load. It helped only when capacity was tight and readings were 2–3 minutes old |
| Low disk | [Next](#later-if-needed) | A full disk can refuse work while showing room. SASE has a `warnings` field, but [always sends it empty](https://github.com/sase-org/sase/blob/1ab73f4d58e4974644a8472745ca6f86dc587a5b/src/sase/core/runner_slots/_capacity_file.py#L65-L77) |
| Paused dispatcher | Later | It looks free because nothing starts there. Worth adding if it ever happens |
| CPU, memory, model allowance | No | The unit limits already stand for the hardware, and SASE handles model allowance when the agent starts |
| The recipe's real weight | No | Bob deliberately doesn't read recipes |

## What I changed in your requirements

| You asked for | I recommend | Why |
| --- | --- | --- |
| Highest percentage free | The same, **after** checking for room | 0.75 free of 2 beats 1 free of 4 on percentage, but only the second can start an agent |
| Backspace deletes "auto" | It deletes "auto" **and the space Bob added** | Otherwise a stray space sits after the caret |
| `%sa` expands to `%sase:auto ` | **Not when the task already has a recipe** | It would move that task to another machine without asking. `%o:a` already has this check |
| Enable or disable | When off, a typed `%sase:auto` **refuses and names the setting** | Today it would only say "unknown machine" |
| *(new)* | **`auto` can't be a machine name** | Otherwise the word would be ambiguous |
| *(new)* | **Being offline never blocks a capture** | You get the default machine, as you do today when you name none, plus a clear notice |

## Where the four reports disagreed

All four said to build it and to choose at capture time. These were the splits:

| Question | Decision | Why |
| --- | --- | --- |
| Rank by percentage, free units, or percentage left? | **Percentage** | They tie on first starts. Free units looked better in one version of the replay and worse in another |
| No usable reading: refuse or use the default? | **Use the default, visibly** | Shortcuts now insert `auto` for you, so refusing would break ordinary offline captures |
| Remember recent sends in a file? | **No, not in v1** | No measurable gain yet, and it needs expiry and cleanup rules |
| Fetch again on save? | **Only if no cached reading is usable** | Preview and save then normally read the same numbers. In the replay, readings 2–3 minutes old did no harm at today's load |
| Add queue weights to SASE? | **No** | It adds two repositories to support a rule that did worse |
| Exclude machines, or opt them in? | **Exclude** | It's what you asked for, and adding a machine to the list is already a deliberate step |

One report said an older Mac app would still accept the new expansion. It wouldn't: today's app
[accepts only text ending in `%sase:`](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/CaptureCore/CaptureTypeExpansion.swift#L282-L309)
and would drop the recipe line. The [`fill` design below](#changes-in-bob-cli) avoids that.

## Open questions, with defaults

| Question | Default |
| --- | --- |
| Should a draft without `#agent` keep `auto` until you tag it? | **No.** Every tool that reads recipes would have to learn `@auto`. Revisit if [stale picks](#two-limits-to-accept) bother you |
| Should `auto` appear in the machine menu? | **Yes, last.** Completion should list every word it accepts |
| Expand to `auto` when only one machine is allowed? | **Yes**, as long as the menu itself would open (two or more machines listed) |
| What if every machine is excluded? | Shortcuts behave as they do today, and a typed `%sase:auto` refuses and names the setting |

## What I am less sure of

- **The replay is a simulation.** Its load totals matched both servers' live readings exactly when I checked, but today's
  unit weights only began on Dec 30, so I applied them to earlier runs by role. It ignores agents' own lower limits.
- **It measures only the first agent's wait for room.** Results for a task's later agents changed with my assumptions, so
  I draw nothing from them.
- **Nothing here has been built.** I read the Mac app's code but didn't run it.

## Recommended solution

Work in this order: `bob-cli`, then Bob Mac Capture, then chezmoi last.

### Changes in bob-cli

**Config**, in the shared file every machine already reads:

```yaml
agents:
  capacity_pacing: true         # off when missing
  machines:
    - name: laptop
      capacity_pacing: false    # never picked by %sase:auto; you can still name it
```

One term covers the switch, the exclusion and [the glossary](#glossary-entry). Older versions of `bob` and the Obsidian
plugins ignore both keys.

**Picker.** One function serves the preview, the save and `bob agents capacity`. That command gains a line,
`auto → south · 40% free`, plus an optional JSON field, so "why south?" has an answer outside the panel.

**Expansion.** Keep today's `%sase:` edit exactly as it is and add an optional second edit:

```json
"fill": { "insert_at": 22, "text": "auto ", "cursor_after": 27 }
```

- Backspace removes exactly `text`. The draft is then identical to today's, so the existing second Backspace still works.
- An app that doesn't know `fill` ignores it and opens the menu as it does now.
- On an existing task, `fill` carries the same "no stored recipe" condition that `%o:a` uses today.

**Parsing.** Accept `auto` in `%sase:auto` and in a draft's `sase @auto` fence, because Shift-Return turns the first into
the second. Never write `@auto` to a note. Raise the capture grammar revision.

**Records.** Add the glossary term, and a decision named `capacity-pacing-picks-at-capture`. It replaces one clause of
`capacity-glance-shows-room` ("Room informs and never decides"), for `%sase:auto` only. Both are memory files, so the
plan should list them for your approval. Update `docs/agents.md` and `docs/capture.md`, and link this report from the new
section.

### Changes in Bob Mac Capture

- Apply `fill` as its own undo step, and add the first Backspace step.
- Finish the preview line with `· auto · 40% free`, or `· auto · couldn't check capacity`. Bob writes the words.
- Finishing the full spelling after `%sa` (`se:` or `se!`) drops `auto` first.

### Config in chezmoi, last

Once the Mac has both updates, turn pacing on and set `capacity_pacing: false` on the MacBook's row.

### Later if needed

1. SASE reports low disk in `warnings`, and Bob skips that machine.
2. The Obsidian Task Card offers Auto.
3. Bob remembers recent sends, if quick captures start piling onto one machine.

### Glossary entry

For `bob-cli`, beside Agent Machine and SASE Block:

> **Capacity Pacing** (*auto machine, `%sase:auto`*)
>
> Letting Bob choose a new task's [[machine]] by how much of each machine is free.
>
> In [[capture]], `%sase:auto` compares the machines that allow automatic work. Among those with room for one more agent,
> Bob picks the one with the highest percentage of its capacity free. If all are full, it picks the shortest line for the
> machine's size. If it can't check any of them, it uses the default machine and says so. Bob then writes the machine's
> name into the [[sase-block]] (`sase @<machine>`). It chooses once, when the capture is saved, and the task never moves by
> itself.
>
> `agents.capacity_pacing` turns it on. `capacity_pacing: false` on a machine's row keeps that machine out, though you can
> still name it.
>
> Not SASE's usage pacing, which picks a *model* from spare weekly allowance. Not a queue: SASE still decides when the
> agent starts.

### How to know it works

- With south freer, `%o:a` then Return writes `sase @south`. No note ever contains `@auto`.
- The Backspace steps match [the table](#how-it-should-feel), and ⌘Z reverses each one.
- The laptop is never picked, even when it's idle and both servers are full or offline.
- With the Mac offline, a capture still saves and says it used the default.
- `%sa` on a task with a recipe never changes its machine.
- With pacing off, every current capture test passes unchanged.
- An older Mac app with a newer `bob` still opens the menu.
- The capture benchmark shows no typing step more than 20% slower, as Bob's latency rule requires.

## Sources

**The question this report answers:** Should `%sase:auto` send a task to the machine with the most free capacity, and
what is the best way to build it?

**The four reports:** [cdx](capacity_pacing_auto_machine__cdx.md) · [cld](capacity_pacing_auto_machine__cld.md) ·
[grk](capacity_pacing_auto_machine__grk.md) · [gem](capacity_pacing_auto_machine__gem.md)

**Related:** [Handing a task to an agent from the task's own line](../bob_sase_agent_loop/bob_sase_agent_loop_public_design.md) ·
[All topics](../public_repositories.md)

[bob-cli](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture_complete/machines.rs#L366-L421) ·
[bob-mac-capture](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/CaptureCore/CaptureTypeExpansion.swift#L282-L309)
· 2026-12 · Public research edition
