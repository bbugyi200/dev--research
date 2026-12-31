# Let Bob pick the machine with `%sase:auto`

> **Research question:** What is the best way to add capacity pacing, where
> `%sase:auto` sends a task to the machine with the most free capacity? Is it a good
> idea, and what should change in the plan?
>
> *Researched Thu Dec 31, 2026, for bead `dev-55`. I read the `sase`, `sase-core`,
> `bob-cli`, `sase-bob`, `bob-mac-capture`, `bob-plugins` and `chezmoi` repositories,
> and took read-only measurements on athena. I changed none of them.*

## Short answer

**Yes, build it. Let `bob` pick the machine once, when you submit the capture, and write
the real name into the task.** The vault gets `sase @apollo`, never `sase @auto`.

- **It is mostly built already.** `bob agents capacity` reads all three machines in
  about 0.1 s. What is missing is the choice itself and the typing behavior.
- **Only the Mac needs new software at first**: `bob` and Bob Mac Capture. Athena and
  apollo see an ordinary named task.
- **Ignore the queue while a machine has room.** At 16:31 today athena had 7 queued
  agents and 4 free units. All 7 were waiting on their own lower limits, so a new
  default agent would have fit at once.
- **Compare the share left after the new agent starts**, not the share free now. The
  plain percentage always picks an idle laptop first.

## Is it a good idea?

Yes, with modest expectations. You already do this by hand: since Dec 16, 194 runs went
to athena, 115 to apollo and 30 to the Mac.

| Pickup to first "running", last 7 days | athena | apollo |
| --- | --- | --- |
| Runs with both times | 118 | 82 |
| Median | 5 min | 4 min |
| Took 60 minutes or more | 20 (17%) | 8 (10%) |

A better choice can only help the slow tail. These times include every reason for a
wait, not just a full machine, so I can't say how much of the tail it would remove.

Three limits:

1. **With hypnos excluded, this chooses between two machines.** The main gain is one less
   thing to think about. Faster starts come second.
2. **It cannot know what a task needs.** Work that must run on the Mac, or beside
   athena's own services, still needs a name. That is why the Backspace step matters.
3. **It costs you a keystroke when you do want to choose.** Today `%o:a` then `l` picks
   apollo. With `auto` filled in, that `l` is recipe text, so it becomes `%o:a`, `⌫`,
   `l`.

## What I would change in the requirements

| You asked for | I recommend | Why |
| --- | --- | --- |
| Highest available percentage | Highest percentage **left after this agent starts** | An idle hypnos is 100% free, but one agent takes a quarter of it. Kubernetes' LeastAllocated score also includes the incoming work |
| Maybe count the queue | Only when **no** machine has room | SASE skips queued agents that don't fit and starts later ones that do. With one unit free, a default agent starts |
| (not mentioned) | Count tasks you **just sent** | A new task is invisible until it is claimed, usually within a minute. 26% of runs were claimed within 3 minutes of another |
| (not mentioned) | Skip a machine that **stopped picking up tasks** | It looks free because nothing starts there, so it would attract everything |
| Exclude a machine | `auto: false` on its row in Bob's shared config | One file already lists the machines on every host |
| `%sa` expands to `%sase:auto ` | The same, **except on a task that already has a recipe** | Filling in `auto` there would move a saved recipe without asking |
| (not mentioned) | Typing `%sase:` in full still opens the menu | Typing the colon yourself means you want to choose |

One accepted decision has to change. `capacity-glance-shows-room` says "Room informs and
never decides", and lists "bob starts choosing the machine itself" as a reason to reopen
it. The plan needs a new record that replaces that clause only.

## How Bob should choose

Capacity is counted in units. Planners and researchers hold 1 and coders hold 4. The
limits are 32 on athena, 20 on apollo and 4 on hypnos.

1. **Keep the usable machines.** Drop any with `auto: false`, no reading in the last
   3 minutes, a `blocked` state, a warning, or a stalled pickup.
2. **If any has room for one agent, take the largest share left:**
   `(free − just sent − 1) / limit`.
3. **If none has room, take the shortest line for its size:**
   `(used + queued + just sent + 1) / limit`, lowest first.
4. **If none is usable, use the default machine and say so.** If the default has
   `auto: false`, use the first allowed machine. Never refuse a capture over capacity.

Ties go to the default machine, then to config order.

**Worked example.** At 16:31 athena had 4 of 32 free and apollo had 8 of 20. After one
more agent, apollo has 35% left and athena 9%, so apollo wins.

**Why "just sent" matters.** I ran the rule on a tighter case: athena with 4 free,
apollo with 3, and six tasks captured together (the largest burst in your history).

| Rule | Sent to | Would queue |
| --- | --- | --- |
| Percentage free now | 6 to apollo | 3 |
| Share left, counting just-sent tasks | 4 to athena, 2 to apollo | 0 |

At the 16:31 numbers both rules send all six to apollo, where they fit. The difference
appears only when room is short.

This is a known problem. Mitzenmacher found that sending work to the "apparently least
loaded server can significantly hurt performance" when the load figures are old.

### What else I considered

| Signal | Use it? | Why |
| --- | --- | --- |
| Queue length | Only when all are full | It counts agents held by their own limits |
| Tasks just sent | Yes | Closes the gap before a claim shows up |
| Stalled pickup | Yes | Google's SRE book calls a similar failure "sinkholing" |
| Low disk | Next step | An earlier report saw apollo show room while refusing every clone. The `warnings` field already travels end to end, but SASE always sends it empty |
| The recipe's real weight | No | Bob treats recipes as opaque text. A swarm counts as 1 until it starts |
| CPU or memory | No | The unit limits already stand for them |
| Model allowance | No | SASE's usage pacing handles that when the agent starts |
| Project | No | Both servers share one project list and clone on first use |

**Just sent, precisely.** After a successful write, `bob` records the task and machine in
its local state folder. The entry counts as 1 until the task's `#agent` tag is gone and
a newer reading has arrived. Checking it means reading a few notes. Scanning the whole
vault with `bob agents requests` took 0.3–0.4 s on athena and would be slower on the Mac.

**Stalled pickup, precisely.** If a recorded task has kept its tag for 10 minutes and
isn't waiting on another task, skip that machine. Ten minutes is my starting value.

## When should Bob choose?

| Option | Verdict |
| --- | --- |
| **At capture, writing the real name** | **Best.** One choice in one write. Other tools need no change, and a redo stays on the same machine |
| Store `@auto` and let athena choose later | Fresher, but the name must travel through the Mac's note queue and another sync, and apollo's work stops when athena is down |
| Let the first free machine claim it | The best queueing in theory. It needs a fast shared lock, and the vault syncs about once a minute. `machine-owns-agent-request` already rejected it |
| Put it in SASE's `%dispatch` | Bob recipes refuse `%dispatch`, and it can't be combined with `%queue` or `%wait` |
| Only suggest a machine | You have this today: the menu shows `8 free` |

**The cost is a choice that can go stale.** You have 25 open tasks with a saved recipe
and no `#agent` tag. If one is captured with `auto`, its machine is picked now, however
late it runs. The preview should say so, and you can pick again with
`@route+id %sase:auto`.

## How it should feel

Each Backspace takes back one thing that Bob added:

| Key | Draft | Menu |
| --- | --- | --- |
| `%o:a` | `%o:agent` ⏎ `  %sase:auto ▌` | closed |
| `⌫` | `%o:agent` ⏎ `  %sase:▌` | MACHINE |
| `⌫` | `%o:agent▌` | closed |
| `⌫` | `%o:▌` | TAGS |

The last three rows are what the app does today, so only the first is new. After `%sa`,
the second `⌫` restores the literal `%sa`, also as today.

The menu keeps today's order, letters and Return, and gains one row at the end:

```text
MACHINE
▸ athena   default · home server · 4 free     t
  apollo   rendezvous server · 8 free         l
  hypnos   MacBook · 4 free · not automatic   y
  auto     apollo right now                   u
Where should this run? · ⏎ default · ⌫ keep %o:agent
```

- **`auto` must not take part in assigning letters.** It contains a `t`, so counting it
  would take athena's key away.
- **The preview names the machine before you submit**: `auto picks ● apollo · 8 free`.
  The result names the one written.
- **The first Return stays guarded** for the usual 350 ms, so a fast Return can't submit
  by accident.

`bob agents pick` answers "why apollo?" and changes nothing:

```text
auto → ● apollo
● apollo   35% left   8 of 20 free
● athena    9% left   4 of 32 free · 7 queued
○ hypnos   not automatic
```

## Recommended solution

### 1. `bob-cli`

**Config**, in the file every machine already shares:

```yaml
agents:
  capacity_pacing:
    enabled: true      # off when missing
  machines:
    - name: hypnos
      auto: false      # never picked by %sase:auto; you can still name it
```

- Off means exactly today's behavior. A typed `%sase:auto` then refuses and names the
  setting.
- Reserve `auto`, so no machine or old hostname can use it.
- Older versions of `bob` ignore both keys, so the config can land on every host safely.

**Picker.** One Rust function serves the preview, the write and `bob agents pick`.

- The preview reads only the cache, so typing never waits for the network.
- Submit uses a reading up to 60 seconds old and otherwise fetches, with today's
  2-second timeout. Capture already refreshes when the panel opens and every minute.
- Several `auto` tasks in one draft are picked in order, each counting the ones before.

**Typing contract.** Keep today's `%sase:` edit unchanged and add an optional `fill` for
the `auto ` part, on both the `%o:a` and `%sa` replies:

```json
"fill": {"insert_at": 34, "text": "auto ", "cursor_after": 39}
```

This matters because the current Mac app accepts only an edit that ends in `%sase:`. If
Bob simply sent `%sase:auto `, today's app would reject the edit, and `%o:a` would lose
its recipe line. With
`fill`, an older app should ignore the new field and open the menu as it does now.

### 2. `bob-mac-capture`

Apply `fill` as its own undo step, add the first Backspace row above, and show the
preview line. No extra process runs per keystroke.

### 3. `chezmoi`

Turn it on and set `auto: false` for hypnos, once the Mac has both updates.

### 4. Later, in this order

1. **SASE reports low disk** in `warnings`. The gateway already forwards that field.
2. **The Task Card offers Auto** on its `@` key through `bob agents pick`.
3. **Drafts keep `auto` until you tag them**, only if stale picks bother you.

## Glossary entry

For `bob-cli`'s glossary, beside Agent Machine and SASE Block:

> **Capacity Pacing** (*automatic machine, `%sase:auto`*)
>
> Letting Bob choose the [[machine]] for a new agent by how much of each machine is free.
>
> With capacity pacing on, `%sase:auto` in [[capture]] compares the machines that accept
> automatic tasks. Bob picks the one with the largest share of its limit left after this
> agent starts, counting tasks it has just sent. If all are full, it picks the shortest
> line for the machine's size. It then writes that name into the [[sase-block]]
> (`sase @apollo`). The choice is made once, at capture, and the task never moves by
> itself.
>
> `agents.capacity_pacing.enabled` turns it on. `auto: false` on a machine's row keeps
> that machine out, though you can still name it.
>
> Not SASE's usage pacing, which picks a *model* from spare weekly allowance. Not a
> queue: SASE still decides when the agent starts.

The last paragraph matters because "pacing" already has that other meaning in SASE. I
would keep your name, since both spend spare capacity.

## How to know it works

- With apollo freer, `%o:a` and Return writes `sase @apollo`. The vault never contains
  `@auto`.
- The four Backspace steps match the table, and ⌘Z reverses them.
- Hypnos is never picked, even when it is idle and both servers are full.
- Six quick captures with little room spread across both servers.
- With apollo's dispatch paused, `auto` stops choosing it within about 10 minutes.
- With the Mac offline, capture still succeeds and says it used the default.
- On a task with a saved recipe, `%sa` never changes its machine.
- With pacing off, every current capture test passes unchanged.
- The capture bench shows no lane more than 20% slower, as Bob's latency rule requires.

## Decision for you

**Should a draft with no `#agent` tag keep `auto` until you tag it?** I recommend no for
the first version. Keeping it means teaching `@auto` to every tool that reads a recipe,
including six Obsidian plugins and the dispatcher. If you often tag drafts days later,
move that step up.

## What I did not verify

- I did not build or time the picker. Costs come from the parts it reuses.
- I tested the rule only on readings and small made-up cases, not on a replay of real
  load. I found no capacity history to replay.
- I read the Mac app's code but could not run it. That older apps ignore `fill` is my
  expectation from how it decodes replies.
- The queue finding is one moment on athena. I did not inspect apollo's three waiting
  agents.

## Sources

**Code, docs and decisions**

- `bob-cli`: `docs/agents.md`, `docs/capture.md`, `src/native/agents/capacity/`,
  `src/native/agents/ownership.rs`, `src/native/capture_complete/machines.rs`,
  `src/native/capture_language/sase_expand.rs`, `src/native/config/agents.rs`
- `bob-cli` decisions: `capacity-glance-shows-room`,
  `bob-reads-capacity-from-the-gateway`, `machine-owns-agent-request`,
  `machine-is-known-by-its-row`, `servers-queue-note-writes`,
  `mac-capture-is-a-thin-client`, `capture-keystrokes-have-latency-budgets`
- `bob-mac-capture`: `CaptureTypeExpansion.swift`, `SaseDirectiveExpansion.swift`,
  `CapturePanelModel.swift`, `docs/sase-recipes.md`, `docs/diagnostics.md`
- `sase`: `docs/reference/runner-slots.md`, `src/sase/axe/capacity_publisher.py`,
  `src/sase/core/runner_slots/`; decision `usage-pacing`
- `sase-core`: `crates/sase_gateway/src/capacity.rs`
- `sase-bob`: `docs/dispatch.md`, `src/bob_sase/tick.py`
- Earlier research:
  [Show each machine's free agent slots](../machine_capacity_at_a_glance__cld.md) and
  [Show runner capacity where a machine is chosen](../capacity_obsidian_menu_bar__grk.md).
  The second rejected automatic picking because a task names one owner. Writing a real
  name at capture keeps that rule.

**Measurements**

- `bob agents capacity`, `sase agent load -j`, `bob agents requests`, and the start times
  in 339 dispatched agent notes, Dec 16–31

**Web**

- Mitzenmacher, [How useful is old information?](https://www.eecs.harvard.edu/~michaelm/abstracts/tpds2000.html)
  (abstract)
- Google, [Load balancing in the datacenter](https://sre.google/sre-book/load-balancing-datacenter/)
  (sinkholing)
- Microsoft, [AKS pod scheduling demystified](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/aks-pod-scheduling-demystified/4567392)
  (LeastAllocated counts the incoming pod)
- Linux, [`ip_vs_nq.c`](https://linux.googlesource.com/virt/kvm/kvm/+/3ec4350d4efb5ccb6bd0e11d9cf7f2be4f47297d/net/netfilter/ipvs/ip_vs_nq.c)
  (adds one to a server's active count, then divides by its weight)
