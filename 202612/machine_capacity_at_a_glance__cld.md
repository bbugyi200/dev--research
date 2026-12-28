# Show each machine's free agent slots next to Bob's menu bar icon

> **Research question:** What is the best way to show the current capacity of the Mac,
> apollo and athena in Obsidian and in the Mac menu bar, so that it is easy to pick a
> machine for a Bob agent? Is this a good idea at all?
>
> *Researched Mon Dec 28, 2026, for bead `dev-36`. I read the `sase`, `sase-core`,
> `bob-cli`, `sase-bob`, `bob-plugins` and `bob-mac-capture` repositories and measured on
> all three machines. I changed nothing on them.*

## Short answer

**Yes, build it, with one change of emphasis: show how many more agents can start, and
show it where you pick the machine as well as in the two places you named.**

- SASE already counts capacity correctly on each machine. What is missing is a cheap way
  to read another machine's count.
- Each machine should publish a small capacity record through the gateway it already
  runs. One new command, `bob agents machines`, reads all three and feeds every display.
- The Mac is fast enough. Asking all three machines took 50–80 ms and 10–20 ms of
  processor time. The one thing to avoid is starting `sase` on a timer, which costs about
  0.6 s of processor time on the Mac every time.

![Mockup of the menu bar, its menu, the machine menu, the Obsidian footer and the four states](machine_capacity_at_a_glance__cld__mockup.png)

*Figure 1. One number per machine, worded the same way everywhere. This is a simulated
mockup drawn in a similar font, not a screenshot.*

## Is it a good idea?

Yes. You cannot see this today: the capacity chip in SASE's TUI says in its own tooltip
that "remote capacity is not shown". There are three limits to know about.

1. **It is advice, not a reservation.** A tag has to settle for 10 seconds and pass through
   a vault sync before a machine claims it, so the number can change in between. A wrong
   pick usually costs a wait in the queue, not a failure.
2. **The Mac is the exception.** Bob never moves a task to another machine. A task sent to
   the Mac just before the lid closes waits until it opens again.
3. **Free slots do not prove that a machine is healthy.** While I worked, apollo reported
   2 units free. At the same moment it refused every repository clone I asked for, because
   its disk was below your 20 GiB floor. A bare "2" would have sent you there.

## What I would change in the request

| You asked for | I recommend | Why |
| --- | --- | --- |
| Current capacity | **Room:** how many more standard agents would start now | It answers your real question. "5.25/8" needs arithmetic, and fractions of a unit cannot start a standard agent |
| Obsidian footer and menu bar | Those two, **plus the `%sase:` machine menu and the Task Card** | That is where you choose. The machine menu can show it with no Mac app change |
| An indicator near the Bob Capture icon | **Make that icon wider**; do not add a second one | You were cutting icons today, and macOS lets items be reordered, so a second one may not stay next to it |
| (not mentioned) | A **▲ warning** for low disk | See limit 3 |
| (not mentioned) | A **dash** when there is no fresh answer | An old number is worse than none |
| As fast as possible | **Cheap by design**, not tuned | The measurements below leave nothing worth tuning |

**No colour in the menu bar.** Bob's colour for athena is blue, and in today's screenshot
your menu bar is blue too. Letters and digits also adapt to light and dark on their own.
Colours stay in the menus, beside the full names.

**Letters in the menu bar, names in the footer.** `t`, `p` and `m` are the keys that
already pick athena, apollo and the Mac in Bob's machine menu, so the bar shows the key
you would press. The footer needs full names, because `t` already means the Today walk
there.

## What the measurements say

| Measured | Result |
| --- | --- |
| Asking all three gateways from the Mac | 50–80 ms, 10–20 ms processor time (first try 760 ms) |
| Starting `bob` on the Mac | 30–50 ms |
| `sase agent load -j`, started fresh | 0.6 s processor time on the Mac, 0.8 s on athena, 1.7 s on apollo |
| The same count inside a running SASE process | 6–9 ms on the Mac, about 50 ms on athena and apollo |
| `bob conflicts`, which Capture already runs every minute | 0.5–0.6 s |

The Mac was already under load (8 to 13) during these tests. A poll every 15 seconds should cost well under 1% of one core. That is my estimate from the rows above,
not a measurement of finished code.

**One trap.** SASE limits display rescans to one every 120 seconds. On busy athena, five
reports in a row came from an out-of-date scan. The record must therefore carry the time
of the *scan*, and the publisher should be allowed to rescan more often than that.

## Options for moving the number

| Option | Verdict |
| --- | --- |
| **Gateway publishes, `bob` reads** | **Best.** Already running on all three machines; cheap; one wording for every display |
| Run `sase agent load` over SSH | Fine for a trial. Each poll costs a remote machine 0.8–1.7 s of processor time |
| The Mac app and the plugin each call the gateways | Breaks Bob's decision that Capture is a thin client of `bob`, and duplicates the rules in two languages |
| SASE's own remote-machine feature | The Mac has no machines enrolled, and it carries agent lists, not capacity |
| A status file in the vault | Adds a commit for every change and is as late as the sync |
| A Hammerspoon item | Quick to write, but separate from Bob's icon and its menu |
| Live push instead of polling | Possible later. Reconnecting after sleep adds work for a few seconds' gain |

**A bigger alternative is to let Bob choose**, for example with `%sase:auto`. I would not
start there: the best choice also depends on disk, sleep and what the task needs. It could
use the same record later.

## Recommended solution

```mermaid
---
title: "How does a machine's capacity reach the Mac?"
accTitle: "Proposed capacity data path"
accDescr: "On each machine SASE publishes a small capacity record that its gateway serves; on the Mac one bob command asks every gateway and feeds four displays."
config:
  flowchart:
    rankSpacing: 26
    nodeSpacing: 18
    wrappingWidth: 260
    subGraphTitleMargin:
      top: 6
      bottom: 14
---
flowchart TB
  subgraph EACH["Every machine (SASE)"]
    direction TB
    HOST["`**Service host**<br/>recounts when agents change`"]
    FILE["`**Capacity record**<br/>small local file`"]
    GATE["`**Gateway health page**<br/>already served on the tailnet`"]
    HOST -->|"writes"| FILE
    FILE -->|"is read by"| GATE
  end
  subgraph MAC["On the Mac (Bob)"]
    direction TB
    BOB["`**bob agents machines**<br/>asks all three, words the answer`"]
    BAR["`**Menu bar**`"]
    MENU["`**Machine menu**<br/>in Capture`"]
    FOOT["`**Obsidian footer**`"]
    CARD["`**Task Card**<br/>Delegate`"]
    BOB -->|"feeds"| BAR
    BOB -->|"feeds"| MENU
    BOB -->|"feeds"| FOOT
    BOB -->|"feeds"| CARD
  end
  EACH ==>|"answers in about 50 ms"| MAC
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class HOST,FILE,GATE focus
  class BOB,BAR,MENU,FOOT,CARD outcome
  style EACH fill:none,stroke:#3B78C2
  style MAC fill:none,stroke:#2E7D4F
```

*Figure 2. Each machine publishes its own count, and one `bob` command turns the three
answers into every display. (Mermaid CLI 11.4.2; 792 × 883 px, fit 82%.)*

### 1. SASE publishes a capacity record

- The **service host** writes the record. It already runs on every machine, looks after the
  gateway, and wakes once a second. It checks for changes on each wake, recounts only
  after a change, and recounts at least every 30 seconds to notice crashed agents. The
  count runs on its own thread, so a slow one cannot delay the host.
- The **gateway** adds the record to its existing health page as a new `capacity` field. It
  only reads the file and never counts.
- The rules for room, state and warnings belong in `sase-core`, as SASE's Rust boundary
  requires.

```json
{"schema_version": 1, "room": 2, "free": 2.0, "used": 3.0, "limit": 5.0, "queued": 0,
 "state": "open", "warnings": [{"code": "low_disk", "text": "low disk: new clones refused"}],
 "scanned_at": "2026-12-28T18:58:11Z"}
```

**Why the health page:** it needs no login, so there is nothing to pair. Bob's other
gateway calls use a device token, and SASE writes an audit line for each of those. At four
polls a minute that would be over 17,000 lines a day across the three machines.

**The trade-off:** any device on your private network could read these numbers. The record
must never hold agent, project or model names.

### 2. Bob reads all three

- `bob agents machines` asks every machine in `agents.machines` at once and gives up on each
  after 2 seconds. It saves the answer for 10 seconds, so Capture and Obsidian share one
  request.
- It returns numbers *and* finished words, such as `Room for 2 more`. The displays do no
  arithmetic.
- It matches machines by Bob's name for them. SASE calls the Mac something else.
- The `%sase:` menu adds the saved answer to each row and never waits for the network.

### 3. Four displays

| Place | Shows | Refreshes |
| --- | --- | --- |
| Menu bar | `t2 p2▲ m1` beside the **b** | Every 15 s, on wake, and when the menu opens |
| Bob's status menu | Room, units in use, queue and warnings | When it opens |
| `%sase:` menu and Task Card | `room for 2 · 2 queued · default` | From the saved answer |
| Obsidian footer, last item | `athena 2  apollo 2▲  mac 1`; click for details | Every 15 s, only while the window is visible |

**The four states:** a bright number means room. A faded `0` means full, so a new agent
queues. `▲` means there is room but something needs a look. A faded dash means no fresh
answer for 2 minutes. Every state has its own shape, so none depends on colour.

Room and a queue can appear together, as on athena in Figure 1. A queued agent can be
waiting for its own stricter limit while a standard agent would still start.

The menu bar text adds roughly 60–70 points. Hiding the four icons you circled today frees
about 150. A Settings switch should turn it off. Obsidian's mobile apps do not support
custom status bar items, so the footer is desktop only.

### 4. Build order

1. **SASE:** the record and the health field, released to all three machines.
2. **Bob:** the command and the `%sase:` menu words. This already helps you choose, and
   Capture shows the new words without an update.
3. **Capture** (menu bar and menu) and **Obsidian** (footer and Task Card), in parallel.

You can stop after step 2 and still have most of the benefit at the moment of choice.

### 5. How to know it works

- Start an agent on athena. The number drops within about 20 seconds.
- Turn off apollo's gateway. Its number becomes a dash within 2 minutes, and the other two
  stay correct.
- Run an older SASE on one machine. It shows a dash and "update SASE", not an error.
- Fill a machine. It shows a faded `0`, and the menu says how many agents are queued.
- Watch Capture for 10 minutes on the Mac. The new polling stays under 1% of one core.
- Check the wake and conflict badges. They still sit on the **b**, which is drawn in a
  fixed square today and needs care when the item gets wider.

## Decision for you

**May the capacity numbers be readable without a login on your private network?** I
recommend yes. If not, Bob needs its own pairing with each machine, and SASE should stop
auditing each poll. Everything else stays the same.

## What I did not verify

- The mockup uses Inter, not Apple's font. Check the real width and legibility on the Mac.
- I did not build or time `bob agents machines`; its cost is estimated from its parts.
- The first count in a new process took 0.3–2 s of processor time. I did not separate
  loading from scanning, so measure a rescan before choosing how often to allow it.
- I read Apple's advice on menu bar extras only as a summary, because the page was cut off.
- Several agents started within the same minute will not be counted until SASE claims
  them. Subtracting your own pending tags would fix that and is a good second version.

## Sources

**Code and docs read**

- `sase`: `docs/reference/runner-slots.md`, `src/sase/core/runner_slots/`,
  `src/sase/ace/tui/widgets/agent_load_indicator.py`, `src/sase/service/`,
  `docs/reference/integrations/mobile-gateway.md`
- `sase-core`: `crates/sase_gateway/src/routes/router.rs` (health page) and `support.rs`
  (audit)
- `bob-cli`: `docs/agents.md`, `src/native/capture_complete/machines.rs`; decision
  `mac-capture-is-a-thin-client`
- `bob-mac-capture`: `StatusItemController.swift`, `StatusItemGlyph.swift`,
  `ConflictStatusStore.swift`, `docs/sase-recipes.md`
- `bob-plugins`: `244c`/`244d` (agents status bar), `294` (Keep indicator), `264p`
  (machine pill)
- `sase-bob`: `docs/dispatch.md`, `src/bob_sase/tick.py`
- Earlier research: [Hide the four circled menu bar icons](mac_menu_bar_icons.md)

**Web**

- Bjango: [Designing macOS menu bar extras](https://bjango.com/articles/designingmenubarextras/)
  (22-point height; one-colour template images are tinted automatically)
- Obsidian: [Status bar](https://docs.obsidian.md/Plugins/User+interface/Status+bar) (not
  supported on mobile)
- Apple: [The menu bar](https://developer.apple.com/design/human-interface-guidelines/the-menu-bar)
  (summary only: show a menu on click, and let people choose whether the item appears)
