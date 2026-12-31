# Daily numbers from outside Bob: commits, plans, and beads on every daily note

Design study · 2026-12-31 · researcher `cld` · covers bob-cli, bob-plugins, sase-bob, and sase

## Bottom line

**Build it, but as a small addition to Bob Stats, not a new system.** Most of it already
ships. Bob Stats has a `field` metric that reads a number from a daily note's frontmatter
and handles totals, typical-day comparison, charts, and bad values. I tested it on a
scratch vault with the installed `bob`, and it works today.

Three pieces are missing:

1. **A collector** that fills those fields once a day from a command you configure.
2. **A place to show them.** The daily and period strips have six hard-coded facts, so
   custom metrics never appear there.
3. **A source for bead counts.** `sase stats project` has no bead numbers.

Recommended shape:

- `bob nightly` runs the collector and writes plain numbers into the finished day's
  frontmatter.
- A tinted **numbers band** shows them under the six facts on daily, week, quarter, year,
  and all-time notes.
- Today's note shows *yesterday's* numbers, because that is the note you have open when
  they arrive.

## Changes to the requirements

| # | You asked for | I recommend | Why |
| - | --- | --- | --- |
| 1 | Configure which fields get pulled | Keep. Any command that prints JSON can be a source | `bob` stays unaware of SASE, which is an existing rule between the two repos |
| 2 | Numeric values only | **Tighten to whole numbers, zero or more** | Bob Stats does integer math only. Anything else is refused and stays blank, never 0 |
| 3 | Add to every daily file the next day | Write to the finished day's note, **and show it on today's note as "Yesterday"** | Otherwise the numbers land on a page you have stopped looking at |
| 4 | "Approved plans" | **Count plans committed**, labelled "Plans" | This is what SASE reports. Approval commits the plan by default; the `approve`-only kind does not, so those are not counted |
| 5 | Beads opened/closed from the same command | **Add a small `sase bob stats` command** to sase-bob | The stats command does not report beads |
| 6 | `bob tick` or `bob nightly` | **`bob nightly`** | See [Why nightly](#why-nightly) |
| 7 | Display in period notes | Computed live, **never written into period notes** | `docs/periods.md`: "No number is ever written into Markdown" for strips and tables |

## Is this a good idea?

Yes, with two cautions.

**It reverses a written choice.** `docs/stats.md` lists "commits/words/lines" under
*Rejected*, next to productivity scores and streaks. No decision record backs that line,
and you are now asking for the opposite, so go ahead. The change should edit that line and
add a decision record, or a later agent may "fix" it back.

**Commits is the weakest of the four.** Agents write nearly all of these commits, so the
number mostly measures how much agent work ran. The other three say more about you:

- **Plans**: decisions you made. This is usually the real bottleneck.
- **Beads opened**: work you handed off.
- **Beads closed**: work that came back.

So show all four as neutral context: no green for more, no red for less, no streaks, no
combined score. Keep your order in the config; if the band ever feels crowded, drop
commits first.

## What I verified

| Claim | Result |
| --- | --- |
| The `field` metric works end to end | Yes. A week of test values gave a total, a median, quartiles, and "9 above the typical day of 73" |
| A non-numeric value is caught | Yes. `lots` became *missing*, with the reason shown, and was left out of the total |
| Period strips show custom metrics | **No.** `FACT_IDS` in `periods/report.rs` and `DAY_STRIP_METRIC_IDS` in the plugin are fixed lists of six |
| Stats for one day are the same on two machines | Yes. Same commits and plans for 2026-12-30, though the machines had 11 and 14 projects enabled |
| Bead counts are the same on two machines | Yes. All 335 `bob` beads matched, day by day |
| Speed | Stats took 13 s on the nightly server and 59 s on the other machine. Beads took 5–8 s for all projects |
| Daily notes exist for every day | 12 missing in 2026, none since May |
| Frontmatter survives a sync conflict | By documented design. Vault sync merges notes one property at a time, so a number and a late reflection are both kept |

Three traps found on the way:

- **Do not add up the per-project rows.** A repository shared by two projects is counted
  in both. On the sampled day the sum was 9% too high. Use the portfolio total.
- **Exit code 0 does not mean the count is complete.** If SASE cannot confirm a
  repository, it still exits 0 and only marks the total as a lower bound. The collector
  must check `/freshness/status`.
- **Old plan counts are misleading.** They read 0 up to July 10, then 3,428 for July
  11–31, then 806 for August. That looks like a bulk import, not real approvals.

## Design

```text
03:30  bob nightly
        ├─ ask each source for missing days     (before taking the vault lock)
        ├─ vault-sync
        ├─ daily numbers: write blank fields only, one commit
        ├─ … existing steps …
        └─ vault-sync                            → every machine

read   daily frontmatter → bob stats → day strip · period strips · Stats page · briefs
```

### In the daily note

```yaml
commits: 84
plans: 17
beads_opened: 21
beads_closed: 26
```

Flat keys, plain numbers. They work with Dataview, show in Obsidian's Properties on
mobile, and can be corrected by hand.

### In the config

```yaml
stats:
  numbers: [commits, plans, beads_opened, beads_closed]   # the band, in order; [] hides it
  collect:
    host: <nightly server>     # only this machine collects
    lookback: 7                # also fill blank days this far back
    sources:
      sase:
        command: sase stats project -r {date} -j
        timeout: 5m
        require: { /freshness/status: confirmed }
      beads:
        command: sase bob stats -r {date} -f json
        timeout: 2m
        require: { /status: complete }
  metrics:
    commits:
      label: Commits
      kind: field
      field: commits
      source: frontmatter
      unit: count
      color: blue
      since: 2026-09-28
      collect: { from: sase, value: /data/portfolio/output/commits }
    plans:
      label: Plans
      kind: field
      field: plans
      source: frontmatter
      unit: count
      color: violet
      since: 2026-09-28
      collect: { from: sase, value: /data/portfolio/output/plans_committed }
    # beads_opened and beads_closed: same shape, from: beads
```

Why this shape:

- **One idea to learn.** A field is a number in the daily note. With `collect:`, Bob fills
  it in. Without it, you type it, so `energy` or `sleep` can join the band too.
- **One command can feed several fields,** so the slow stats command runs once per day
  collected.
- **`value` is a JSON Pointer,** a standard path syntax. No `jq` and no wrapper script.
- **Safe to roll out.** Older `bob` versions ignore unknown metric keys, so a shared
  config will not break a machine that has not updated.
- `command` is split into arguments and run without a shell, like the existing
  `listen_command`.

### Commands

```text
bob stats collect                     fill blank fields for recent finished days
bob stats collect -n                  show what would be written, and write nothing
bob stats collect -r 2026-12-01..2026-12-30    backfill a range
bob stats collect -r 2026-12-30 -R    recompute and replace that day
```

`bob stats` calls itself read-only today. Help and docs should say that every verb except
`collect` is.

### Reliability rules

1. **Unknown is never zero.** A failed command, a timeout, a failed `require`, or a
   missing, `null`, or non-integer value writes nothing.
2. **Existing values win.** Nightly fills blanks only, so a hand correction survives. Only
   `-R` replaces a value.
3. **It heals itself.** If the server is down for three nights, the next run fills all
   three days.
4. **Only finished days.** Today is always refused.
5. **Never create a daily note.** A missing note is reported and skipped.
6. **Sources fail separately.** A SASE error does not block bead counts or the other
   nightly steps. The step still exits non-zero, so the cron wrapper sends its usual
   failure and recovery mail.
7. **Bob owns only configured keys.** Config checks reject names Bob already uses, such as
   `date`, `summary`, and `intentions`.
8. **Do slow work before the lock.** Commands run first; the lock covers only the write.
   Each note is read again before writing.

One known gap: a commit made before midnight but pushed after 03:30 is missed. I did not
measure how often that happens. `-R` fixes a given day.

### Why nightly

| | `bob nightly` | `bob tick` |
| --- | --- | --- |
| Where cron runs it | The server you want | The Mac only |
| Timing | Once, at 03:30 | Every 5 minutes, by interval; it has no "once per finished day" |
| Sync | Before and after, in the same run | Separate |
| If the machine sleeps | Not an issue | Work waits |

Yesterday is final by 03:30, and the numbers sync before your morning review.

### Bead counts

`sase bob stats -r YYYY-MM-DD -f json` belongs in sase-bob, which defines the `bob` bead
type and already reads bead stores.

- **Opened**: `bob` beads created that local day.
- **Closed**: `bob` beads closed that local day, for any reason. Report `done` and
  `canceled` separately too, so you can switch later. So far 292 were done and 15
  canceled.
- **`status`**: `complete`, or `partial` with the names of the stores it could not read. A
  project with no bead store is not an error.
- Timestamps are stored in UTC, so convert to local time before picking the day.

A bead reopened later keeps its original count in the note. That is what a daily record
should do.

## How it should look

The strip today is flat text: no card, no tint. That makes one soft tinted band enough to
stand out without shouting. All numbers below are invented.

**A finished day.** The band sits directly under the six facts:

```text
 WORKED     REVIEWED   DONE       CREATED    REVIEW CLOSED   GAPS
 4h 10m     38         27         31         ✓               1h 45m
 ▲ typical  = typical  ▲ typical  ▼ typical                  ▼ typical

░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
░ ▎COMMITS         ▎PLANS           ▎BEADS OPENED    ▎BEADS CLOSED  ░
░  84              17               21               26             ░
░  ▃▅▂▄▆▁█         ▂▄▃▅▃▂▄          ▅▂▃▆▄▁▃          ▂▃▅▄▃▂▇        ░
░  ▲ typical 62    = typical 17     ▼ typical 24     ▲ typical 19   ░
░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
```

**Today.** Same place, clearly labelled, one click to yesterday's note:

```text
░ YESTERDAY · WED 30 →                                              ░
░ ▎COMMITS  84     ▎PLANS  17       ▎BEADS OPENED 21 ▎BEADS CLOSED 26░
```

**A week.** Totals, with one bar per day. Click a bar to open that day:

```text
░ ▎COMMITS         ▎PLANS           ▎BEADS OPENED    ▎BEADS CLOSED  ░
░  412             96               143              131            ░
░  ▃▅▂▇▆▁▄         ▂▄▃▇▅▁▃          ▅▃▆▇▄▁▂          ▂▄▅▇▅▁▃        ░
░  ▲ typical 365   = typical 96     ▲ typical 120    ▲ typical 118  ░
```

Visual rules:

- **Bigger numbers.** 2.0em, against 1.5em for the six facts. Size does most of the work.
- **Color identifies, never judges.** Each metric's color appears on its left tick and its
  current bar. The digits stay in the normal text color, because green and red digits
  already mean Worked and Gaps in this strip.
- **Small bars give context.** A day shows the last 7 days. A week shows its days, a
  quarter its weeks, a year its quarters, and all time its years.
- **Long totals stay readable**: `13.4k`, with the exact number on hover and for screen
  readers.
- **Same behavior as other facts.** Click opens the Stats page on that metric. Keyboard
  focus, high-contrast mode, and stale-data dimming match.
- **At most six numbers.** On narrow panes the band folds to two columns.
- **Bob supplies every value and label;** the plugin only draws.

Special states:

| State | Shows |
| --- | --- |
| Not collected yet | `·` and "arrives overnight" |
| Collection failed | `–` with ⚠ and the reason |
| A real zero | `0` |
| A period with a blank day | `412`, with "6 of 7 days" beneath, so a low total is never silent |
| Before `since` | `–`, "Tracking since Sep 28" |

"Not collected yet" needs a new state in Bob. Today an absent field counts as *missing*,
which the strip marks with ⚠, so today's note would show a false warning every day. Treat
a blank as pending until the first nightly run after that day.

Two more places:

- **The Stats page** gets these metrics with no extra work, since it lists every
  configured metric.
- **Day and period briefs** should include them. Agents drafting your summaries may only
  use numbers from the brief, so without this they can never mention them.

## Alternatives considered

| Option | Verdict |
| --- | --- |
| **Frontmatter + `field` metric** | **Recommended.** Matches your request, and the reading side already exists |
| A machine log under `.bob/stats/` | Runner-up. It would survive a missing daily note, but it is hidden from you, Dataview, and mobile, and needs a new reader |
| Compute live when a note opens | Too slow (13–59 s), and every device would need every repository |
| Write totals into period notes | Goes stale on every correction, and breaks an existing rule |
| Add these to the six existing facts | Ten small columns; nothing stands out |
| Put them in the day card at the top | Most visible, but that card is for your words: intentions, summary, reflection |
| A SASE job that pushes into Bob | Works, but splits the schedule, retries, and config across two repos |
| Beads inside `sase stats project` | Reasonable later, for all bead types. Slower to ship |

## Recommended solution

Build it in this order. Each step is useful alone.

1. **sase-bob: `sase bob stats`.** The small bead counter above.
2. **bob-cli: the collector.** `stats.collect`, the `collect:` key, `bob stats collect`,
   and the nightly step. Reuse the frontmatter patcher behind `bob periods draft`, which
   already preserves other keys and verifies its result; today it accepts only a fixed set
   of keys. After this step the numbers are already in your notes, `bob stats`, and the
   Stats page.
3. **bob-cli: strip data.** Add a `numbers` list to the period report, the pending state,
   and the brief entries. Leave the six `facts` unchanged so older plugins keep working.
4. **bob-plugins: the band,** for day and period strips.
5. **Turn it on.** Update `bob` on the server first, then add the config, then dry-run and
   run the backfill.

**Backfill commits and plans from September 28, 2026,** the first day of Q4. That gives
one complete quarter and avoids the July import. At 7–13 s per day, about 94 days is
roughly 11–20 minutes on the server. The first `bob` bead is from December 16, so give
both bead metrics `since: 2026-12-16`. The 2026 year total will then cover only part of
the year, and the band should say so.

Docs to change in the same work: the *Rejected* line, the "never writes" principle, and
the read-only wording in `docs/stats.md`; the Stats Strip and Day Strip glossary entries;
and one new decision record.

### How to check it

- Collected values for one day match `sase stats project -r <day> -j` exactly.
- With SASE unavailable, nothing is written, no zero appears, and cron sends mail.
- Skip two nights, run once: both days fill in.
- Edit a value by hand, run nightly: the edit stays.
- Write a reflection on one machine while the collector writes on another: both survive
  the sync.
- A week total equals the sum of its seven days, and one blank day shows "6 of 7 days".
- Today's note shows yesterday's numbers and no warning.
- An older `bob` and an older plugin still work with the new config.

## Questions for you

Each has a default, so none blocks planning.

1. **Should canceled beads count as closed?** Default: yes, so opened minus closed tracks
   what is still open.
2. **Is "Yesterday" on today's note right,** or would you rather see it only on the
   finished day? Default: show it.
3. **Is a Q4 backfill enough?** Default: yes.

## Limits of this study

- I read the merge rules for frontmatter but did not run a two-machine conflict.
- The July import is inferred from the counts, not traced to a commit.
- The mockups are text. Exact sizes and tints need checking in light and dark themes.
- The scratch-vault test covered daily stats and one period report, not the plugin.

## Sources

- bob-cli: `docs/stats.md`, `docs/periods.md`, `docs/tick.md`, `docs/vault-git-sync.md`,
  `src/native/nightly.rs`, `src/native/stats/metrics.rs`, `src/native/periods/report.rs`,
  `src/native/periods/brief.rs`, `src/native/intentions/write.rs`
- bob-plugins: `plugins/bob-ledger-tools/src/239-plugin-day-strip-model.js`,
  `239-plugin-period-strip-model.js`, `styles.css`
- sase-bob: `README.md`, `docs/dispatch.md`, `src/bob_sase/task_types.py`,
  `src/bob_sase/sase_api.py`
- sase: `sase stats project --help` and JSON output (0.20.0),
  `src/sase/stats/project/refresh.py`, `docs/reference/cli/plan.md`
