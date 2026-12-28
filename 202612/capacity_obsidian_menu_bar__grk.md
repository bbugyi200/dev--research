# Show runner capacity where a machine is chosen

> **Research question:** What is the best way to show the current capacity of mac,
> apollo, and athena in Obsidian and in the Mac menu bar, so it is obvious which
> machine can take the next Bob agent?
>
> *Checked Mon Dec 28, 2026, against sase, bob-cli, sase-bob, bob-plugins, and
> bob-mac-capture. This is a private setup note. Leave it out of
> `public_repositories.md` and out of public repository docs.*

## Answer

**Build it, as a painted copy of the number SASE already computes.** Each machine's
runner snapshot (`sase agent load`) is the capacity that decides whether a new agent
starts there. Write that snapshot to a small local digest as a side effect of the scan
SASE already does. Obsidian's footer, the existing Bob Capture menu-bar item, and the
machine menu all read that file. They never scan, never SSH, and never spawn `sase`.

The useful place is the machine menu, at the moment the fence is written. The footer
and the menu bar are the ambient reminder. Dispatch stays on the machine the fence
names.

![Who computes capacity, and who only shows it?](capacity_obsidian_menu_bar__owners.png)

*Figure 1. The solid arrow is today's local cap chip. Dashed arrows are the proposed
digest and the three painters. Any painter can read the file alone. Dispatch runs only
after a person names a machine. (Mermaid CLI 12.0.0; 757 × 975 px, fit 86.2%.)*

## Is this a good idea?

Yes. Today the choice is blind. The Agents-tab chip is explicit about that: "This chip
is this machine's capacity; remote capacity is not shown." A remote row's `cN` and `wN`
badges are that launch's own weight, not the other machine's occupied budget and limit.
`sase-bob` already paces each owner with that owner's `max_running_agents`, and it
launches only the owner the task names. The missing piece is showing those three
budgets before the fence is written.

| Approach | Verdict | Why |
| --- | --- | --- |
| Paint SASE's runner snapshot from a local digest | **Build** | One number, already admission's number, cheap to read |
| Count `#agent` rows, or reuse the agents status bar | Reject | Misses weights, zero-weight holds, overrides, and invalid accounting. That bar also hides at zero |
| Sample CPU, RAM, or disk in the menu bar | Defer | A free runner slot on a swapping machine is a later annotation. Sampling would spend the Mac's CPU to second-guess `max_running_agents` |
| SSH or a new poller on a timer | Reject | The Mac is the scarce machine. The scan SASE already runs is enough |
| Auto-pick the freest machine | Reject | A task names one owner. A machine that is down waits. Two hosts must not claim one request |
| A second menu-bar icon next to Bob Capture | Reject | The bar is already crowded. Same-day research said to hide icons, not add one |
| Store the metric in the vault or the note queue | Reject | Vault git would dirty on every refresh. The note queue is for dispatch and reading-task writes |

## Adjustments to the request

These change the brief. They are the design, not optional polish.

1. **Capacity means runner slots.** Show occupied capacity over the effective
   `max_running_agents` limit (temporary override first). A normal launch claims 1.
   `%queue(weight=…)` claims that weight. `%q(w=0)`, serial partners, and `-w 0` waits
   hold nothing. The Mac's small RAM is already expressed by giving it a lower limit.
2. **Show the number in the machine menu as well as in the chrome.** The footer and
   the menu bar answer "how loaded is everyone?" The MACHINE menu and the Obsidian
   fence answer "where will this agent run?" That second question is the one the task
   is for.
3. **Lengthen the existing Bob Capture status item.** It is created at
   `NSStatusItem.squareLength` and already carries the mark, the snooze count, and the
   conflict badge. Add a short text cluster to that item. A setting returns it to the
   icon, with the same numbers in the menu and the tooltip.
4. **Stay visible at zero.** Idle headroom is the useful reading. The agents status
   bar hides at zero; this one must not.
5. **Leave routing alone.** A hint may name the freshest machine that can take a
   default-weight agent. Nothing in the footer, the menu bar, or the hint writes
   `sase @<machine>`.
6. **Use a slower stale mark than the TUI.** The chip calls a report stale after 25
   seconds because the TUI is watching a live session. An ambient digest republished
   about every 120 seconds would look perpetually stale under that rule. Ambient
   surfaces mark stale after the publisher interval, show the age, and use neutral
   type. The TUI threshold stays 25 seconds.
7. **Readers do no work.** Obsidian watches the file (desktop only, no subprocess).
   Capture reads it when it paints and when the menu opens. Neither may call `sase
   agent load`. Keystroke lanes in capture stay untouched.

## What the number is

`MachineCapacityReport` is the only capacity input the CLI and the TUI read. Display
builds it from admission's scan cache and the same Rust snapshot admission uses, and it
does not take `runner_slots.lock`. A display-initiated rescan is limited to one every
120 seconds. `sase agent load -j` is that report. Shared deterministic behavior stays
in the Rust core (`decisions:rust-core-required`): JavaScript and Swift paint fields,
they do not recompute the snapshot.

Paint these states, in this order. A later row wins.

| Condition | Glance | Color | Sentence in the menu |
| --- | --- | --- | --- |
| File missing, unreadable, or an unknown schema | `—` | Neutral | Capacity unknown |
| `accounting_available` false | `—/<limit>` | Neutral | Holder accounting unavailable — totals only |
| `accounting_valid` false | `?/<limit> !` | Neutral | Admission blocked — capacity accounting is invalid. The occupied figure is a known subtotal |
| `over_limit` | `<occupied>/<limit> ▲` | Inverted red | Over budget by N — no new work starts until load drops |
| Free capacity under 1 | `<occupied>/<limit>` | Lowest bucket | A default-weight agent would queue |
| Free capacity about 0 | `<occupied>/<limit>` | Inverted red | Full — the next launch will queue |
| Healthy | `<occupied>/<limit>` | Free-percent bucket | N headroom |
| Temporary override | append `*` | Same as the row | Limit is a temporary override |
| First local report is still a roster estimate | prefix `~` | Neutral until authoritative | Estimate |
| Older than the ambient window | append `⟳` and a short age | Neutral, last numbers kept | Last report Ns ago |

Whole numbers render as integers (`7/10`). Anything else rounds to two decimals, the
way the chip does. Unavailable never becomes a fake zero, and invalid accounting never
becomes free capacity.

The ten colors are the usage-window buckets, keyed on free capacity as a percent of the
limit, from nearly exhausted `#FF5F6D` to nearly open `#65C3ED` on a dark surface. A
given color means the same headroom on the cap chip and here. Stale and unknown stay
off that ramp.

## How it should look

Three machines, one phrase, the same phrase in every surface. Order follows
`agents.machines`. The documented example is athena (`t`, blue), apollo (`p`, orange),
and mac (green, no key):

```text
t 2/8 · p 7/10 · mac 1/4
```

The letter or the short name is the machine's identity, drawn in its configured hue.
The fraction is drawn in the free-percent color. Identity is the word plus the hue.
Color alone is not the name. The recipe pill's `●` means a running agent, so capacity
does not wear a bullet and does not reuse `@`, which already means "this fence names
that machine."

The footer can hold the full phrase. It sits at the trailing side of Obsidian's status
bar, added after that plugin's other items, desktop only. It watches the digest, waits
about 150 ms before repainting, and skips an unchanged frame. When the window is
narrow it drops the limits first (`t 2 · p 7 · mac 1`) and then the whole cluster to
`…`. It never drops the name while any number remains, and it never replaces the
walker footer.

The menu bar uses the same phrase after Capture's existing mark. Conflict and snooze
stay on that mark. The menu and the tooltip spell the verdict sentences, the age, and
whether the limit is an override. They do not offer Launch or Dispatch. A mis-tap
there would start work.

The MACHINE menu, in Capture and in Obsidian's fence completion, is where the number
earns its place. Each row keeps today's hue and label, and gains the fraction plus the
one-line verdict. Opening the menu reads the file. Choosing a row still only writes
the machine the person picked. A stored recipe stays put: the MACHINE menu already
refuses to move one.

A hint under the list may say which fresh row can take one more default-weight agent.
If every fresh row is full, tight, blocked, or stale, the hint says so and still
writes nothing.

## How the file moves

Each machine writes its own row as a side effect of the capacity scan it already runs.
That write does not take the admission lock and does not scan more often than the
120-second display rescan. Publish by replacing a temp file and renaming, so a reader
never sees a partial JSON.

Suggested shape, one object, schema 1:

```json
{
  "schema": 1,
  "written_at": "2026-12-28T19:00:00Z",
  "machines": [
    {
      "name": "apollo",
      "occupied": 7,
      "limit": 10,
      "over_limit": false,
      "accounting_valid": true,
      "accounting_available": true,
      "waiters": 0,
      "computed_at": 0,
      "scan_current": true,
      "override": false,
      "estimate": false,
      "origin": "local"
    }
  ]
}
```

The local row always comes from the local report. Peer rows are copies. Age for the
staleness mark is the file's `written_at` against the reader's clock, so a peer's
clock cannot paint every row stale. `computed_at` stays the source timestamp in the
menu's detail line.

Peers do not require a new daemon, and the Mac does not need a gateway process for its
own number. SASE already has a cache-only federation host response used for contract
versions; that cache does not carry capacity today. Add the digest there, or in a
sibling cache filled by hellos that already happen. While a surface is reading, refresh
a missing or expired peer at most once per 120 seconds, and prefer the cache. A peer
that does not answer keeps its last row and earns `⟳`. A peer that has never answered
is `—`. A sleeping Mac ages out of other machines' digests the same way. On wake, one
refresh is enough.

Obsidian and Capture read this file and nothing else. bob-cli remains the authority for
machine names, hues, and keys (`decisions:machine-is-known-by-its-row`,
`decisions:mac-capture-is-a-thin-client`). A computer matches the row whose `name` is
its hostname slug, or whose `hosts` list contains that slug. The row name is what the
fence and this digest use. sase-bob keeps launching that named owner
(`decisions:machine-owns-agent-request`). `dispatch.tick_launch_cap` and the host's
`max_running_agents` still pace the tick. This feature does not add a third pace.

## What the implementation plan should hand its workers

The plan cites `decisions:rust-core-required`, `decisions:machine-owns-agent-request`,
`decisions:machine-is-known-by-its-row`, and `decisions:mac-capture-is-a-thin-client`.
Capture changes also stay inside `decisions:capture-keystrokes-have-latency-budgets`:
no new per-keystroke process, and a hidden panel refreshes when it is shown.

**sase.** Publish the digest from the existing report path. Tests: invalid accounting
is stored as invalid and is not a full free budget; a missing snapshot is absent, not
zero; the writer does not take the admission lock; a display rescan still happens at
most once per 120 seconds; the rename is atomic. Peer refresh reads the federation
cache first and does not open an SSH session from a UI process.

**bob-plugins.** A new desktop status-bar item in the plugin that already owns SASE
machine presentation, plus the fraction on the machine row used at fence time. If the
shared pill fragment is edited, keep the three copies byte-identical. File watch only.
Unknown schema and invalid accounting render as unknown, including at `0/N`, which
stays visible. Deploy with `bob plugins sync`, never by editing the vault.

**bob-mac-capture.** Extend the one status item. Variable length, a setting that
returns to the square icon, menu and tooltip sentences, MACHINE rows that show the
fraction. Read the digest file. Do not spawn `sase`. Compile with the repo's Mac
checks (`just portable-check` where Swift is absent, and the repo's macOS CI scripts
before and after a push). A stored recipe still cannot move.

**Leave alone.** Vault notes. The note queue. Dispatch ownership. `sase @<machine>`
grammar. The TUI's 25-second stale threshold. The agents status bar's hide-at-zero
rule, which is a different meter.

## How to know it works

On a quiet fleet the footer, the Capture item, and `sase agent load` on each machine
show the same occupied/limit for that machine. Filling a machine to its limit turns
that row red and the menu says full, while the other rows stay on their own numbers.
An invalid accounting fixture shows `?/<limit> !` and does not look open. Stopping the
publisher, or closing the Mac, turns that row neutral with `⟳` and keeps the last
fraction. Opening the MACHINE menu reads the file and does not change a fence until a
row is chosen. The capture type-ahead path spawns no extra process.
