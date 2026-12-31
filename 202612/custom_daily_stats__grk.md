# A tally row for the day's other numbers

**Verdict.** Add a small, configurable diary of non-negative integers to each daily note, and paint those integers as a second fact row on the day strip and on every period strip. Pull yesterday's numbers on athena, after `bob nightly`, from a job that is neither `bob nightly` nor `bob tick`. The idea is a good one. The sketch in the task needs three corrections: which command supplies "approved plans," which process is allowed to run the pull, and where the numbers are allowed to stand out.

This is a design recommendation for Bryan's vault. It describes current `bob`, `sase`, and `sase-bob` behavior as background for a feature that does not exist yet.

## The idea is worth building

The day strip and the period strip already answer the display problem. Each is a read-only row of facts — label, large tabular figure, quiet `typical` line — painted by Bob Ledger Tools from `bob` JSON. The strip never writes the note. Week, quarter, year, and all-time notes use the same six facts, summed, with `so far` while the period is still open. That is the instrument these new numbers should join.

The numbers are already trying to surface as prose. The 2026-12-30 daily note's agent-drafted `summary` includes a sentence that counts sase tasks and bob tasks closed that day. A sentence cannot be summed into the week, the quarter, or the year. A stored integer can.

What would make the feature fail is also clear from the vault's own history. `task_count` and `open_task_count` are retired frontmatter counters. Nothing maintains them, `bob props` invites their deletion, and vault merge treats them as leftovers. A new counter needs a living writer, a derived property role, and a display that reads the stored value. A key that is written once and then abandoned will rot the same way.

## What already exists

### The strip family

Canonical daily notes are `YYYY/YYYYMMDD.md`. In Live Preview and Reading view the day strip is the first child of the rendered `bob-plan` block. Its six facts, in order, are Worked, Reviewed, Done, Created, Review closed, and Gaps. Review closed is the boolean. The other five are numeric. Each fact keeps a `typical` line: the median of the seven days before, with ▲, ▼, or `=` only after the day has finished, and `typical –` until four usable days exist. Bob computes every value. The plugin calculates nothing. A metric hidden by `stats.hide` is omitted. Opening or refreshing a strip never changes note bytes.

Period notes (`YYYY/YYYY-Www.md`, `YYYY/YYYY-Qn.md`, `YYYY.md`, `all_time.md`) open with the same strip for that period, then a live parts table. They hold no task rows. Monthly notes are retired. `bob periods show <PERIOD> -f json` is the render contract. A bank badge may follow the strip. That badge is the existing pattern for "another family of numbers, beside the pomodoro facts, still bob-owned, still not written into the strip's markdown."

The six facts are a closed layout. The docs budget about 132 px when they fit on one line at 540 px, and they wrap below about 34 em. Adding three or four more facts to that line breaks a layout that was tuned for exactly six, and it mixes hours with counts.

Yesterday's daily note (`2026/20261230.md`) shows the frontmatter the writer must leave alone: `parent` (derived, periods), `intentions`, `summary`, `summary_digest`, `summary_drafted`, and `reflection` (the intention card). `bob props` already classifies those card fields. A metrics writer has to be a span edit on the same fingerprint path, so an intentions edit and a metrics edit do not rewrite each other's bytes.

### The two schedulers

| Job | Where it runs | When | What it is for |
| --- | --- | --- | --- |
| `bob nightly` | athena only | 03:30 America/New_York | Vault maintenance under the shared lock: vault-sync, task archive, prose check, period-note check, areas, projects, notebooks, albums, records, vault-sync again. The period-note step writes nothing. A failing step does not stop later steps. The command's exit status is the first non-zero step. |
| `bob tick` | hypnos only | every 5 minutes | Due background work, and it does not hold the vault lock across steps: snooze, agents, gcal, gmail, gkeep, refs, projects, tasks, tidy. Each step has its own cadence. |

Athena is the right machine for a commit count. `sase stats project` says output and code facts come from each code repo's default branch and match on every machine once the clones are current, while run facts come from the machine that is asking. Athena is the machine that actually has the project clones. Hypnos is the machine whose cron runs `bob tick`, and it sleeps. Apollo's clock is UTC. The configured SASE timezone, `timezone` in the merged sase config, is `America/New_York`, which matches athena and not apollo. A pull that asks the system clock for "yesterday" is only safe on athena.

`bob nightly` is the right *time of day* and the wrong *process*. It takes the shared vault lock before the first step and holds it until the last vault-sync. `sase stats project` checks every code repo's origin (five seconds each, thirty with `--fetch`) before it counts. Holding the vault lock across that check blocks every other vault writer for the slow part of the job. Mixing a sase failure into nightly's exit status also makes a stats outage look like a vault-maintenance failure.

`bob tick` is the wrong machine and the wrong cadence. A new step with a one-day interval would still run only on the Mac. Installing `bob tick` on athena so that one step has a home would also start snooze, gcal, gmail, and the rest of the catalog there.

### Where the three requested numbers live

`sase stats project -r YYYY-MM-DD -j` accepts a bare calendar day as that whole local day in the SASE timezone, a half-open range capped at now. The portfolio integers are at `data.portfolio.output`. A no-fetch, single-project sample on 2026-12-30 returned integer `commits` and `plans_committed` at those keys, with `freshness.status` of `skipped` because `--no-fetch` was set. The production pull has to use the default origin check. The envelope also carries `freshness`, `timing`, and per-repo issues. Exit status stays 0 when a repo cannot be confirmed; the totals that include it are lower bounds, marked `≥` in the human report.

The help text's definition of Plans is: plan documents first committed to the plan store, by first-add committer time. That is `plans_committed`, plus `plans_epic`, `plans_legend`, and `plans_tale`. It is a git fact. On athena, with current plan sidecars, it is the number that is complete across projects.

Approved plans are a different counter, and they are not in this command. The TUI's Plans & Questions view reads `agent_stats_query_activity` in sase-core. That function scans `~/.sase/interaction_requests/plan` and `epic_plan` on the local sase home. A bundle counts as approved when its response choice is `approve` or `commit` (legacy `tale` and `epic` choices count too). The window is the **request** timestamp, the moment the plan was proposed, not the moment it was approved. There is no `sase stats plan` CLI yet. The registry reserves `cli_name: plan` and the parser registers only `project` and `usage`. Gate bundles do not follow the git clones, so athena's directory does not include a plan Bryan approved on hypnos.

Bob beads are the `task_type: bob` beads the sase-bob bridge creates, one per `#agent` request. Only the bridge creates them. `sase bead list --since/--until` filters **creation** time, for the current project, and a closed listing without those flags prints the newest 20. `sase bead stats` is a stock snapshot of one project: open, closed, and the rest, with no day window. Neither command can say how many bob beads closed yesterday across every enabled project. Close time lives on `closed_at` and in `close_history`. A bead closed yesterday and reopened today must still count for yesterday, so the close count has to be events on that day, not "beads whose status is closed right now."

sase-bob's ownership rule decides who may implement the pull. bob-cli writes every vault byte and imports no SASE. sase-bob calls `bob` verbs and never opens a vault file. bob-plugins paints. A pull that shells out to `sase` and then asks `bob` to write is a sase-bob command. A diary that stores integers and serves them to the strip is a bob command. The plugin only paints.

## Critique of the sketch

The sketch says: run `sase stats project` for yesterday on athena, from `bob tick` or `bob nightly`, write the numbers into the daily file, and show them prominently on the daily file and on period notes, as configurable numeric fields.

The configurable numeric diary is the right shape. An empty configuration has to mean the feature is off, including the display. Requiring numbers, so a week can add them up, is the right constraint. Athena is the right machine for commits and for committed plans. "The next day" is the right moment: yesterday is a settled civil day, and writing today's number all day would churn the vault.

The sketch goes wrong in four places.

1. **`sase stats project` does not report approved plans.** Using it as the source for that field would store `plans_committed` under an "approved" label. Those series would then be summed for years under the wrong name. The reliable series from that command are commits and plans first committed.

2. **Neither existing job should own the pull.** Nightly holds the vault lock for the whole sequence and already has a defined maintenance list. Tick runs on the Mac every five minutes. The pull wants athena, once, after midnight, with the slow sase work outside the lock and a short locked write at the end.

3. **Frontmatter alone is not prominent, and a new body section would fight the strip.** Properties sit in the properties panel. The place a number stands out in this vault is the strip: uppercase label, large tabular figure, `typical` underneath, no card, no background, no shadow. A `## Pulse` heading or a Dataview block in the period note would be a second instrument next to one that already works, and period notes are created as a pure function of the period id. The strip fence is already there.

4. **A stored lower bound becomes a lie once a week adds it up.** The project report keeps exit status 0 and marks an unconfirmed total with `≥`. An integer diary has no place to put the `≥`. Writing the lower bound as `14` makes every later sum look exact.

## Adjustments to the requirements

These are changes to the task as written. Each one is a requirement the implementation should follow.

1. **Two series, not one substituted series.** The first plans field is `plans_committed` from `sase stats project`, labeled Plans, with the tooltip "plan documents first committed that day." Approved plans stay a later field. Shipping them means a new CLI over the activity counter, a window on the **response** time, and a rule for gates that live on more than one machine. Do not store the committed count under an approved label in the meantime.

2. **Bob beads mean `task_type: bob`.** Opened is `created_at` on that New York day. Closed is a distinct bead that received a close event that day (`close_history`, plus the current `closed_at` when it is not already in the history). A later reopen does not remove the close from the day it happened. The day strip's Created and Done facts stay what they are: vault tasks. The tally is the SASE work those tasks became. Widening the filter to every bead type would count phases, epics, and flags, and it should be an explicit config change, not the default.

3. **Non-negative integers only.** Reject strings, floats, negatives, and null. A real zero is stored as `0`. A source that failed, timed out, or was unconfirmed leaves the key absent. Absent is not zero, and a period sum must not treat it as zero.

4. **Write the daily note. Compute the period.** The daily file holds the settled map. Period notes display the sum through the strip and do not store it. A stored week total goes stale the moment yesterday is re-pulled.

5. **Do not backfill, and do not pretend the past was zero.** `metrics.since` is the first civil day the feature owns. Earlier days are not tracked: they stay out of the sum and they do not mark a week partial. A day on or after `since` with a missing pull is partial.

6. **The pull is its own athena cron job.** It is not a `bob nightly` step and not a `bob tick` step. Other hosts exit 0 without writing.

7. **An empty field list turns the feature off.** No pull, no frontmatter, no row, no change to the six facts.

## Recommended solution

### Ownership

| Piece | Owner | Responsibility |
| --- | --- | --- |
| Diary | bob-cli | Config, `bob metrics` verbs, the frontmatter write, period sums inside the JSON the strips already consume |
| Paint | bob-plugins | The tally row on the day strip and the period strip. It writes nothing |
| Pull | sase-bob | `sase bob metrics pull`. Knows the sase sources. Calls `bob metrics set`. Never opens a vault file |
| Bead day-count | sase-core, bound through sase | One query for opened and closed `bob` beads across enabled projects on a civil day. The list and stats commands cannot express it |
| Schedule | chezmoi cron data | One athena job, applied with cronctl |

bob-cli still imports no SASE. The source ids are opaque strings in bob config. sase-bob is the producer that understands `sase.commits`, `sase.plans_committed`, `sase.beads_opened`, and `sase.beads_closed`. A later producer can call `bob metrics set` for some other integer. `sase bob doctor` reports a source id this puller does not implement. Unknown sources leave the field absent.

### The diary

Configuration lives in bob's config, because the strip has to know the labels without calling sase:

```yaml
metrics:
  host: athena
  since: 2027-01-01
  fields:
    - id: sase_commits
      label: Commits
      source: sase.commits
    - id: plans_committed
      label: Plans
      source: sase.plans_committed
    - id: beads_opened
      label: Opened
      source: sase.beads_opened
    - id: beads_closed
      label: Closed
      source: sase.beads_closed
```

`id` is the frontmatter key and the JSON key. `label` is the strip text. `source` is the producer's business. Four fields is the density the row is designed for. More than six wraps onto a second line and starts to bury the pomodoro facts; doctor should warn, and the row should still render.

On the daily note, one derived map, written only by `bob metrics set`:

```yaml
metrics:
  sase_commits: 14
  plans_committed: 3
  beads_opened: 6
  beads_closed: 4
metrics_pulled: 2026-12-31T04:12:00-05:00
metrics_status: complete
```

`metrics` is a derived property, owner `metrics`, the way track pages and intention stamps are derived. The properties cabinet shows it and does not offer an edit. A hand edit is overwritten on the next pull of that day. `metrics_status` is `complete` when every configured field is present, and `partial` when any configured field is absent. `bob props` classifies the key so it does not join `task_count` as a loose leftover, and vault merge keeps the map as a machine value with a writer.

`bob metrics set` takes the day, the fingerprint from `bob props` / `bob metrics show`, and a JSON object of integers. It edits spans. Intentions, summary, reflection, comments, key order, and the body stay byte-for-byte. An unchanged map does not write, so a retry does not dirty vault git. A non-integer refuses the whole set. The write holds the vault lock only for that edit.

`bob metrics show --day YYYY-MM-DD -f json` returns the stored map. `bob metrics show --period <week|quarter|year|all> -f json` returns, per field, the sum of present child days, how many elapsed days were not tracked, how many were missing, and the `typical` object the strip already understands (median of the previous same-kind periods, relation only once the period has closed, `typical –` under four samples). The period command reads daily notes. It does not write them. Days before `since` are `not_tracked`. A missing day on or after `since` keeps the sum of the days that do exist and sets the period partial, so the strip can say the total is incomplete.

`bob metrics spec -f json` is what the puller reads: host, since, and the field list. The strip reads the same spec for labels and order.

### The pull

`sase bob metrics pull` with no arguments pulls yesterday in `America/New_York`. `--day YYYY-MM-DD` pulls that settled day and refuses today and the future. On a host other than `metrics.host` it exits 0 and writes nothing.

Order of work:

1. Read `bob metrics spec`. An empty field list exits 0.
2. Outside any vault lock, resolve each source.
   - `sase.commits` and `sase.plans_committed`: one `sase stats project -r YYYY-MM-DD -j` (default origin check, no `--no-fetch`). Read `data.portfolio.output.commits` and `data.portfolio.output.plans_committed`. Store them only when `freshness.status` is `confirmed` and the value is a non-negative integer. `partial`, `offline`, `skipped`, a missing key, or a non-integer leaves that field absent.
   - `sase.beads_opened` and `sase.beads_closed`: one new sase query, all enabled projects, `task_type` `bob`, the New York day. A query failure leaves both fields absent. A real zero is `0`.
3. Call `bob metrics set` with the fields that resolved. Set `metrics_status` from whether the configured set is complete. If nothing resolved, still record the pull time and `partial` when the day is on or after `since`, so a dead sase is visible as a gap and not as a forgotten day. If the resulting map equals what is already stored, `bob metrics set` writes nothing.

The bead query belongs in sase-core next to the other stats queries, with a small CLI the puller can call. Scraping `sase bead list` text will break, and it cannot see close events.

Approved plans are out of this pull until the follow-up exists. When that follow-up is built, the source id is `sase.plans_approved`, the count is gate bundles whose **response** falls on that day, `commit` is included only if the label stays honest about that choice, and the pull names the machines it could not read. Until then the Plans cell means committed plans.

### The tally row

Paint it on the day strip and the period strip, between the six facts and the day ribbon (on a day) or between the six facts and the charts (on a period). One hairline separates the families. No card, no fill, no shadow, no new hue. The temporal accent the day card already uses is enough for the hairline if a line needs a color; the figures stay neutral. Worked is green and Gaps is red because those facts have a sign. A larger commit count does not.

Each configured field is one cell, in config order, with the same three tiers as the facts:

- the label, small, uppercased, muted
- the integer, large, tabular
- the `typical` line bob already computed

A finished day with four or more prior samples shows ▲, ▼, or `=`. Fewer than four shows `typical –`. An open period says `so far` and shows no relation mark. A field with no stored value shows `–`. A partial day or period keeps a quiet warning on the row, the same spirit as the strip's existing `⚠`, and the accessible name says the total is incomplete. Zero shows `0`.

The row has no height when the field list is empty, when the day is before `since`, or on a future note. Today's note stays without a tally until tomorrow's pull. That matches "add it the next day" and keeps the file free of provisional numbers. The six facts continue to show today live, because they are computed from the ledger. These are not.

Cells are not links. The pomodoro facts open Stats with that metric focused. A commits cell that opened the same dashboard would point at the wrong instrument. The tooltip and the `aria-label` carry the label, the value, the typical sentence, the source definition, and the pull time. Each cell is a tab stop so the number can be read, and Enter does not navigate.

The same row on a week, a quarter, a year, and all-time uses the period JSON. Child columns in the parts table stay as they are. The sum is the prominent period surface. A per-day sparkline inside the parts table can wait.

`stats.tally` defaults to true and gates the row the way `stats.day_strip` gates the automatic strip. Turning it off leaves the frontmatter in place. The documented height budget grows by one fact line when the row is present and stays put when it is absent.

A sketch of a settled day, for the lead who draws the figure:

```text
WORKED     REVIEWED    DONE     CREATED    REVIEW    GAPS
5h 00m     1h 10m      12       8          ✓         40m
▲ typical  ▲ typical  = typ.   ▼ typical            ▲ typical
────────────────────────────────────────────────────────────
COMMITS    PLANS       OPENED   CLOSED
14         3           6        4
▲ typical  typical –  ▲ typ.   = typical

09:10 → 18:40 · span 9h 30m          86% tracked
[roots bar]
[types bar]
```

### Schedule

Add one chezmoi cron job, athena only, `10 4 * * *` in New York time:

```text
sase bob metrics pull
```

`bob nightly` stays at 03:30. The pull starts after it, on its own log, and takes the vault lock only for the final set. A sase failure exits non-zero for this job and leaves nightly green. The first successful pull sets `metrics.since` to that yesterday if the key is still empty. No backfill.

### Failure rules the tests should pin

- Freshness other than `confirmed` leaves commits and plans absent. The integer that would have been a lower bound is not stored.
- One source failing leaves the others free to land. Status is `partial`.
- A second pull with the same integers does not write the note.
- A non-integer, a float, a negative, or a null refuses the set and leaves the note untouched.
- The intentions block's bytes survive a metrics write.
- A period sum skips absent days, marks the period partial when any day on or after `since` lacks a pull, and ignores days before `since`.
- An empty field list does not change the strip and the pull exits 0.
- The pull on a host other than athena exits 0 and does not write.
- `--day` equal to today is refused.
- A close yesterday still counts after the bead is reopened today.

## What a plan's workers need

The planner owns bead `dev-4y`. This report does not return or close it.

Workers should read, before editing, bob-cli's `cli_rules.md`, `docs.md`, and `compiling_bob.md` (do not compile on hypnos), the decisions roster, and `docs/stats.md` plus `docs/periods.md` and `docs/props.md`. A new sase command needs sase's `cli_rules.md`. A bead-count query in sase-core follows that repo's binding recipe and moves sase's `sase-core-revision.txt` pin. Plugin edits happen in the bob-plugins repo, then `bob plugins sync`. Vault files are never edited by hand. The cron change goes through cronctl and the chezmoi `cron:` data, not `crontab -e`.

Suggested order:

1. bob-cli diary: config, derived `metrics` role, `spec` / `show` / `set`, period sums on the existing strip JSON, span-preserving write, the tests above.
2. sase-core day query for `bob` beads opened and closed, plus a small sase CLI.
3. sase-bob `metrics pull` and a doctor check for unknown sources.
4. bob-plugins tally row, height budget, and the `stats.tally` switch. Docs in `docs/stats.md`.
5. The athena cron job, after the command exists and a dry run on athena has been seen.

Leave `bob nightly` and `bob tick` unchanged. Leave approved-plan counts out of the first pull. Leave period notes free of stored sums. Leave the six facts on their own line.

## Sources

- bob-cli `docs/stats.md` (day strip and period strip), `docs/periods.md` (note anatomy, frontmatter ownership), `src/native/nightly.rs`, `src/native/tick/mod.rs`, `src/native/props/roles.rs` (derived keys and the retired `task_count` / `open_task_count` counters).
- `bob props show 2026/20261230.md` for the live daily frontmatter roles. The summary sentence that already counts closed tasks is the motivation; the intentions and reflection are Bryan's and are not reproduced here.
- sase `src/sase/main/parser_stats.py` and `src/sase/stats/project/models.py` for the project-stats contract. A no-fetch sample (`sase stats project -p dev -r 2026-12-30 -N -j`) confirmed the portfolio keys. It is not a portfolio total and it was not run on athena.
- sase-core `crates/sase_core/src/agent_stats/activity.rs` and `gate_bundles.rs` for what "approved" counts, and which timestamp it uses.
- sase-bob `README.md` ownership table and `src/bob_sase/task_types.py` (`BOB_TASK_TYPE = "bob"`).
- `cronctl list` for `bob-nightly` (athena, 03:30) and `bob-tick` (hypnos, every five minutes).
- Glossary strands `day-strip`, `stats-strip`, and `period-note` on bob-cli.
