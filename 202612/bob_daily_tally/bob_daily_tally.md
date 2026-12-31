# Commits, plans, and beads on every daily note

> **Research query:** What is the best way to add the total number of SASE commits,
> approved plans, and Bob beads opened and closed to every daily file the next day, so that
> the feature is intuitive, reliable, and beautiful? Is this a good idea, or would you take a
> different approach? Clearly call out any justified adjustments to the requirements, and
> end with a recommended solution.

![Infographic of Bob's daily tally: an example daily note with 84 commits, 17 plans, 21 beads opened, and 26 beads closed; a timeline from the 03:30 overnight save, to yesterday's counts on today's note, to totals added up on week, quarter, and year notes; and how gaps appear as a confirmed zero, a dash for not collected, or "6 of 7 days"](bob_daily_tally_infographic.png)

## Bottom line

**Build it, as a small addition to Bob Stats.** Bob can already read a number from a daily
note, total it, and compare it with a typical day. Three pieces are missing: something to
collect the numbers, a source for bead counts, and a place to show them.

The [recommended design](#recommended-solution):

- **[Collect](#how-it-works)** in `bob nightly`, once each day is over.
- **[Store](#the-config)** plain numbers in that day's note. Never store totals.
- **[Show](#how-it-should-look)** them in one tinted band under the six facts, on day and
  period notes.
- **Repeat** yesterday's numbers as one line on today's note, because that is the note you
  have open in the morning.

## Is this a good idea?

Yes. The six facts describe your own time and tasks. These four describe the work you
handed to agents, which the notes do not count today.

- **Commits is the weakest of the four.** Agents write about 97% of them, so it mostly
  measures how much agents ran. Plans and beads say more about your decisions. If the band
  ever feels crowded, drop commits first.
- **Keep the numbers neutral.** No goals, streaks, combined score, or green and red. A split
  commit or a canceled bead would earn a "better" number for nothing.
- **It reverses a written choice.** Bob's Stats guide lists commits under *Rejected*. The
  same work should edit that line and record the new decision, or a later agent may undo it.

I would not take a fundamentally different approach. My
[main change](#changes-to-your-requirements) is to keep the first version small: whole
numbers, one band, two sources.

## Changes to your requirements

| You asked for | I recommend | Why |
| --- | --- | --- |
| Choose which fields get pulled | **Keep.** One list in Bob's config; an empty list turns everything off | Any command that prints JSON can be a source, so Bob still knows nothing about SASE |
| Numeric values | **Narrow to whole numbers, zero or more** | Those can always be added up. Averages, such as sleep, need a different rule and can come later |
| Add them the next day | **Keep, and also show them on the next day's note** | Otherwise they land on a page you have stopped looking at |
| Commits from `sase stats project` | **Keep**, using the portfolio total | Adding up the project rows counts shared repositories twice |
| Approved plans from the same command | **Keep.** It reports plans *committed*, which I found to match approvals | See [the check](#committed-plans-compared-with-approvals) |
| Beads opened and closed | **Add a small [`sase bob stats` command](#the-bead-command)** | No existing command counts beads by day across projects |
| `bob tick` or `bob nightly` | **`bob nightly`** | It runs on the server with every project, after midnight, with a sync before and after. `bob tick` runs on a laptop that sleeps |
| Show on period notes | **Keep**, but add the totals up when the note opens | A stored total goes stale after a correction, and Bob's rule is that no number is written into a period note |

## How it works

```mermaid
---
title: "How does a number reach the notes?"
config:
  flowchart:
    rankSpacing: 20
    nodeSpacing: 18
    wrappingWidth: 260
    subGraphTitleMargin:
      top: 6
      bottom: 16
---
flowchart TD
  subgraph NIGHT["03:30, nightly server"]
    direction TB
    S1["`**sase stats project**<br/>commits, plans`"]
    S2["`**sase bob stats** (new)<br/>beads opened, closed`"]
    Q{{"`**Complete?**`"}}
    GAP["`**Write nothing**<br/>retry on later nights`"]
    W["`**Write to finished day**<br/>one commit, then sync`"]
    S1 --> Q
    S2 --> Q
    Q -->|"no"| GAP
    Q -->|"yes"| W
  end
  N["`**Daily note**<br/>four plain numbers`"]
  D["`**That day**<br/>four numbers`"]
  T["`**Next day**<br/>one Yesterday line`"]
  P["`**Week to all time**<br/>totals, added on opening`"]
  W ==> N
  N --> D
  N --> T
  N --> P
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class S1,S2,W,GAP focus
  class Q decision
  class N,D,T,P outcome
  style NIGHT fill:none,stroke:#3B78C2
```

*Each source is checked separately, and only complete counts are written. Every view reads
the same daily numbers.*

### The config

One list sets what is collected, what it is called, and the order it appears in:

```yaml
stats:
  collect:
    host: <nightly server>
    sources:
      sase:
        command: sase stats project -r {date} -j
        require: {/freshness/status: confirmed}
      beads:
        command: sase bob stats -r {date} -j
        require: {/status: complete}
  numbers:
    - {id: commits, label: Commits, from: sase, value: /data/portfolio/output/commits}
    - {id: plans, label: Plans, from: sase, value: /data/portfolio/output/plans_committed}
    - {id: beads_opened, label: Beads opened, from: beads, value: /opened, since: 2026-12-16}
    - {id: beads_closed, label: Beads closed, from: beads, value: /closed, since: 2026-12-16}
```

- `value` is the path to the number in the command's JSON.
- Each source runs once per day counted, even when it feeds several numbers.
- An entry without `from` is one you type yourself, such as `pages_read`.
- Bob turns each entry into an ordinary Stats metric, so the Stats page gets it for free.
- Commands run without a shell, and `{date}` is the only substitution.

The note then holds four plain properties:

```yaml
commits: 84
plans: 17
beads_opened: 21
beads_closed: 26
```

### The rules that keep it reliable

1. **Unknown is never zero.** A failed, incomplete, or non-integer result writes nothing.
   SASE exits 0 even when it could not confirm a repository, so checking `require` is
   essential.
2. **It repairs itself.** Each night fills blanks from the last seven finished days and
   [recounts the last two](#other-results). Older values are left alone.
3. **Bob owns collected numbers.** The property panel shows them as read-only. A name Bob
   already uses, such as `summary`, is refused in the config.
4. **Today is never collected, and a missing daily note is never created.**
5. **Sources fail separately.** A SASE problem does not block beads or the rest of
   `bob nightly`. The job reports failure only if a day is still blank on its second night,
   so one slow network check does not send mail.
6. **Slow work happens before the vault lock.** `bob nightly` takes that lock first today, so
   collection must run ahead of it. The write then rereads each note under the lock.

By hand, `bob stats collect` does the same job, with a dry run, a date range for backfills,
and a replace option for one day.

### The bead command

`sase bob stats` belongs in sase-bob, which defines Bob beads and already reads every
project's beads. It reports:

- **opened**: Bob beads created that local day;
- **closed**: Bob beads closed that day for any reason, each counted once, with done and
  canceled also listed separately;
- **status**: `complete`, or `partial` with the projects it could not read. A project that
  has never held a bead is normal, not an error. Three are in that state today, and SASE's
  own bead commands fail on them, so test this case.

## How it should look

![Three mockups of the numbers band: a finished day with four large numbers and seven-day bars, today's note with a one-line Yesterday summary, and a week with totals and one bar per day](bob_daily_tally__final-band.png)

*Mockup drawn over the plugin's real strips, using its own test data. The band's numbers
are invented, and the lower part of each day strip is cropped.*

- **Size and tint do the work.** The six facts are flat text, so one soft band with larger
  digits stands out without shouting.
- **One accent color.** Two drafts gave each number its own color. The strip already uses
  those colors for areas and task types, and their blue and violet fail a color-blindness
  check when side by side.
- **Small bars show the shape.** A day shows its last seven days. A week shows its days, a
  quarter its weeks, and a year its quarters.
- **It behaves like the six facts.** It has the same "typical" line and keyboard support,
  and a click opens that number on the Stats page. The Yesterday line opens yesterday's note.
- **At most six numbers.** Narrow panes fold to two columns.

### How gaps appear

Gaps are always stated:

![Two narrow dark mockups: a day where Plans shows a dash and "not collected", and a week where Plans shows 79 with "6 of 7 days"](bob_daily_tally__final-gaps.png)

*A missing day is labeled on the day and again in the week's total.*

| Situation | What you see |
| --- | --- |
| Today | Only the Yesterday line. Bob needs a new "pending" state here, because it currently calls today's blank *missing* |
| Collection failed | `–` and "not collected" |
| A real zero | `0` |
| An open week | The total so far, and the last day it includes |
| A period with a blank day | The total, and "6 of 7 days" in place of the comparison |
| A period that began before tracking | The total, and "since Sep 28" |

The day and period briefs should include these numbers too. Agents that draft your summaries
may only quote numbers from the brief.

## What I checked

The four drafts disagreed on several points, so I tested the ones that change the design.

### Committed plans compared with approvals

One draft wanted a new approval query before launch. The data says it isn't needed. For
December 22–30, I compared SASE's count of committed plans with approval records from all
three machines, grouped by the day you approved them.

| Source | Share of approvals counted |
| --- | ---: |
| `sase stats project`, plans committed | **100%**: exact on 8 of 9 days, one extra on the ninth |
| Approval records on the nightly server alone | 63% |

The new query would have been worse, because each machine records only its own approvals.
The one real difference is a plan approved without being committed. That was about 1% of
standard plan approvals on the server, and none since mid-December.

### Other results

| Question | Result | What it means |
| --- | --- | --- |
| Can both machines edit the same note's properties? | Yes. In a scratch test, the server's four numbers and the laptop's reflection, intentions, and finished task all survived | Safe to write from the server |
| Will the new config break an older Bob? | No. The installed version ignored it without a warning | Machines can update in any order |
| Do commits arrive after 03:30? | At most 4% in those nine days, on six of the nine | Recount each day once more on the second night |
| Does the time zone matter for beads? | Yes. 19% were created on a different day in UTC | Convert to local time before choosing the day |
| Do beads get reopened? | None so far. 5% of closed ones were canceled | Counting closes is simple |
| How slow is it? | About 15 s for SASE and 5 s for beads, per day counted | Fine at night, too slow when opening a note |

## Alternatives I would not choose

| Option | Why not |
| --- | --- |
| A separate cron job | Keeps failures apart, but adds another schedule, log, and sync. `bob stats collect` can move to one later without a redesign |
| Bead counts inside SASE itself | More general, but slower to ship. Worth doing if you want other bead types |
| A hidden log instead of note properties | Survives a missing note, but you, Dataview, and mobile cannot see it |
| Ten facts in one row | Breaks a layout tuned for six, and nothing stands out |
| Just a script and a custom Stats metric | Possible today, but the numbers would appear only on the Stats page |

## Recommended solution

### Build order

Build in this order. Nothing changes in your notes until the last step.

1. **sase-bob:** add [`sase bob stats`](#the-bead-command).
2. **bob-cli, collecting:** [the config](#the-config), `bob stats collect`, the nightly step,
   and read-only ownership of collected properties.
3. **bob-cli, reporting:** a separate `numbers` list in the day and period reports, the
   pending state, day coverage, and the brief entries. Leave the six facts unchanged so
   older plugins keep working.
4. **bob-plugins:** [the band and the Yesterday line](#how-it-should-look).
5. **Turn it on:** update Bob on the server, add the config, do a dry run, then backfill
   from September 28.

Steps 2 and 3 should also update the Stats guide, including the *Rejected* line and its
claim that Stats never writes, and add one decision record. bob-cli releases at most once a
day, so allow for that between steps.

### Acceptance checks

**It is done when:**

- one collected day matches both source commands exactly;
- with SASE unavailable, no number and no zero is written;
- after two skipped nights, one run fills both days;
- a second run changes no files;
- a reflection written on the laptop during collection survives the sync;
- a week equals the sum of its days, and one blank day shows "6 of 7 days";
- today's note shows yesterday's numbers and no warning;
- an empty list leaves the strips exactly as they are now.

## Questions for you

None of these blocks planning. Each has a default.

| Question | Default |
| --- | --- |
| Should canceled beads count as closed? | **Yes**, so opened minus closed tracks what is still open |
| Count all commits, or only those by agents? | **All**, as you asked. Switching is a one-word config change |
| Show the Yesterday line on today's note? | **Yes** |
| How far back should the backfill go? | **September 28**, the start of Q4. That gives one full quarter and avoids a bulk import that inflates July's plan count. Beads start December 16, when the first one was created |

## Limits

- The [late-commit figure](#other-results) is an upper bound. It uses when a machine first
  saw a commit, not when it was pushed.
- SASE's completeness check covers code repositories but not plan stores. Those sync every
  few minutes and were current when I looked, and the
  [second-night recount](#the-rules-that-keep-it-reliable) helps. Adding them to the check is
  a sensible follow-up, not a blocker.
- The mockups were rendered in a browser, not in Obsidian.
- The July import and the double-counting of shared repositories come from a draft; I did
  not repeat those checks.

## Sources

This is a consolidated design study dated 2026-12-31. It covers bob-cli, bob-plugins,
sase-bob, and SASE.

- **Drafts:** [cdx](bob_daily_tally__cdx.md), [cld](bob_daily_tally__cld.md),
  [grk](bob_daily_tally__grk.md), [gem](bob_daily_tally__gem.md).
- **bob-cli:** `docs/stats.md`, `docs/periods.md`, `src/native/nightly.rs`,
  `src/native/stats/metrics.rs`, `src/native/periods/report.rs`, `src/native/props/roles.rs`.
  Governing decisions: `servers-queue-note-writes` (it lets other server commands write notes
  directly), `card-editors-cover-authored-type-fields`, and
  `bob-cli-releases-ride-a-daily-train`.
- **bob-plugins:** the day and period strip styles and preview scripts in
  `plugins/bob-ledger-tools` and `scripts/`.
- **sase-bob:** `README.md` ownership rules, `src/bob_sase/sase_api.py`.
- **SASE and sase-core:** `src/sase/stats/project/refresh.py`,
  `crates/sase_core/src/agent_stats/gate_bundles.rs`.
- **Tests run for this report:** nine days of project stats and bead counts on the nightly
  server, approval records on three machines, a two-machine merge and the proposed config in
  scratch vaults, and browser renders of the band.
