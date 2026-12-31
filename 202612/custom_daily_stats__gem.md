# Custom Daily Stats: Architecture, Critique, and Visual Design

> Research study for bead `dev-4y` (`sase_bob.md#^custom-daily-stats`) · 2026-12 · Independent analysis (`gem`)

## 1. Executive Summary & Recommendation

**Verdict: Build — with a layered, abstract architecture and six targeted adjustments to the initial requirements.**

Adding external daily output metrics (SASE commits, approved plans, and Bob beads opened/closed) to Bob's daily and period notes is a **high-value idea**. Today, Bob's Stats engine measures *human attention and task-management input* (`Worked`, `Reviewed`, `Done`, `Created`, `Review closed`, `Gaps`). For an agentic engineering workflow spanning a dozen+ SASE projects (empirically 119 commits and 41 committed plans in a single day, alongside ~10 Bob beads opened/closed per day in `dev` alone), those human-input metrics no longer capture what the fleet actually shipped.

Crucially, exploring `bob-cli`, `bob-plugins`, `sase`, `sase-core`, and `sase-bob` reveals that **more than half of the engine already exists in `bob-cli`**:

- `bob-cli` already implements `stats.metrics.<id>` with `kind: field` reading top-level YAML frontmatter from canonical daily notes, inferring `since`, computing 7-day rolling medians and `typical` day comparisons, and rendering full charts/tables in `bob stats` and `dash_stats.md`.
- `bob-cli`'s `vault_block_merge` already merges YAML frontmatter **property by property** (`Kind::Property(key)`), meaning server-written keys on yesterday's daily note merge cleanly with Mac edits to `reflection`, `intentions`, or body tasks.
- `bob nightly` already runs unattended on `athena` at **03:30 America/New_York** under `bob_sync.lock` with scoped commits sandwiched between `vault-sync` cycles—whereas `bob tick` runs every 5 minutes on the sleeping MacBook (`hypnos`).

**Recommended architecture at a glance:**

| Layer | Recommended Choice | Owning Repo(s) | Why It Wins |
| --- | --- | --- | --- |
| **Data producers** | Extend `sase stats project` (`--facets output` + `--plans` freshness) and `sase bead stats` (`-a`, `-r`, `-T`, `-j` + `--beads` freshness) | `sase-core`, `sase` (**zero changes** to `sase-bob`) | Fleet-wide, git-backed, timezone-exact (`America/New_York`); avoids machine-local `sase-bob` SQLite ledger and Agent Note lifecycle mismatches. |
| **Ingestion & scheduler** | Standalone `bob stats pull` invoked as a step in `bob nightly` on `athena` (`stats.pull.writer: athena`) with 7-day catch-up lookback | `bob-cli` | Runs where all SASE projects live, 3.5 hours after midnight, with automatic scoped commit + vault-sync and easy manual backfill (`-d START..END`). |
| **Storage** | Top-level scalar keys in daily-note YAML frontmatter (`sase_commits`, `sase_plans`, `bob_beads_opened`, `bob_beads_closed`), marked `Role::Derived` in `bob props` | `bob-cli` | Works directly with existing `kind: field`, Dataview (`bob query`), per-property `vault_block_merge`, and Obsidian Properties; stays tucked inside the Day Card's collapsed `Properties` cabinet (`0`). |
| **Config abstraction** | 3-layer `stats:` config: `stats.pull.collectors` (1 command → N numeric fields + freshness guards), `stats.metrics` (`kind: field` + `aggregate`/`group`/`short_label`), `stats.strip_metrics` | `bob-cli`, `~/.config/bob/config.yml` | Completely SASE-agnostic; runs each command once per day instead of per field; backward-compatible with older `bob` builds on other hosts. |
| **Visual surface** | Dedicated **Custom Stats Band** mounted immediately below the 6 core facts on both Day Strip and Period Strip (with **inline mini-sparklines** on period notes, group kicker, metric-hue ink, `typical` lines, and quiet overnight-pending state on today) | `bob-plugins` (`bob-ledger-tools`), `bob-cli` (`bob periods show` & `brief`) | Unmistakably prominent above the fold, harmonizes with Bob's refined borderless/accent-rail aesthetic, never crowds the 6-column core grid, and drills straight into `dash_stats.md`. |

---

## 2. Codebase Ground Truth Across All Four Repositories

### 2.1 `bob-cli`: What Already Exists vs. What Is Missing

Deep inspection of `bob-cli` uncovers substantial ready-made machinery—and exact extension points:

1. **`kind: field` metrics already exist (`src/native/stats/index.rs`, `metrics.rs`, `registry.rs`)**:
   - `parse_frontmatter_fields()` extracts every top-level YAML scalar from every canonical daily note (`YYYY/YYYYMMDD.md`) during the single-pass `StatsIndex` build.
   - `evaluate_fields()` evaluates `MetricSpec::Field { field, source }` (`frontmatter`, `inline`, or `either`), infers tracking start via `field_since()`, marks pre-adoption dates `not_tracked`, and marks missing keys `missing` (never a fake zero).
   - `add_typical_days()` (`src/native/stats/typical.rs`) automatically computes the 7-day rolling median (`D-7..D-1`, ≥4 usable days) and `▲`/`▼`/`=` relation for any `count` or `minutes` metric.
   - **Gaps:** `parse_field_value()` currently rejects `MetricUnit::Signed` (returning `None`) and has no `aggregate` mode (always summing in `periods/report.rs`). `PaletteSlot` currently accepts only 5 colors (`orange`, `violet`, `green`, `blue`, `gray`), rejecting newer hues on older builds.
2. **Period aggregation is already generic, but strip membership is hardcoded (`src/native/periods/report.rs`)**:
   - `aggregate()` and `build_typical()` already sum any numeric metric across days in a week, quarter, year, or all-time span, and compute prior-period typicals (median of 4 closed weeks, 4 quarters scaled by week count, 3 years scaled by week count).
   - **Gap:** `FACT_IDS` is a hardcoded 6-element constant (`["worked", "reviewed", "done", "created", "review_closed", "gaps"]`). `bob periods show` only computes and returns those 6 facts, and `bob periods brief` (`src/native/periods/brief.rs`) only renders those facts for agent summaries.
3. **Frontmatter merging and property ownership are already mature**:
   - `vault_block_merge` (`src/native/vault_block_merge/outline.rs`) parses YAML frontmatter into individual `Kind::Property(key)` nodes. Two machines editing different top-level frontmatter keys (e.g., `athena` adding `sase_commits: 119` while `hypnos` edits `reflection:` or `intentions:`) auto-merge cleanly without conflict.
   - `bob props` (`src/native/props/roles.rs`) classifies every key on `NoteKind::Day` into `Identity`, `Derived`, `Card`, or `Loose`. Under `decisions:card-editors-cover-authored-type-fields`, Bob-owned derived keys MUST be classified `Role::Derived` (read-only in the Properties cabinet, naming their owner and refresh command) rather than `Role::Loose`.
4. **Live scheduling topology (`cronctl list` / `cronctl status --all` + `src/native/nightly.rs` + `docs/tick.md`)**:
   - `bob-nightly` runs on **`athena`** daily at `30 3 * * *` (03:30 `America/New_York`, ~48s runtime). It acquires `bob_sync.lock`, runs `vault-sync`, runs 8 maintenance steps (each producing a scoped commit when changed), and finishes with `vault-sync`.
   - `bob-tick` runs on **`hypnos`** (macOS laptop) every 5 minutes (`*/5 * * * *`), skips during macOS dark wakes, requires today's rendered daily note with `## Pomodoros` for most gates, and runs sub-hourly intervals (`5m`–`1h`).

### 2.2 `bob-plugins` (`bob-ledger-tools`): Rendering Contracts

1. **Daily Strip (`239-plugin-day-strip-model.js`, `239-plugin-day-strip-render.js`, `236-plugin-stats-data.js`)**:
   - `api.stats` already executes `bob stats show -a -f json`, so **every custom `stats.metrics.<id>` is already present in the fetched JSON report**!
   - Currently `dayStripModel()` filters `report.metrics` to hardcoded `DAY_STRIP_METRIC_IDS` (the 6 built-ins).
   - The 6-column `.bob-day-strip-facts` grid is tightly calibrated for 6 columns (tightening side padding below `38em` and wrapping to 3×2 below `34em` so the 6th fact's `typical` line doesn't clip).
2. **Period Strip (`239-plugin-period-strip-model.js`, `239-plugin-period-strip-render.js`)**:
   - Reads `bob periods show -f json` (`facts`, `charts`, `columns`, `children`). Period charts (`Both`/`Roots`/`Types`/`When`) occupy 215–282 px vertically.
3. **Bank Badge (`241n-plugin-bank-badge-model.js`, `241na-plugin-bank-badge.js`)**:
   - Demonstrates Bob's established visual language for a companion read-only readout: a crisp `2px` `border-inline-start` accent edge, subtle `6–12%` `color-mix` wash, muted uppercase label, tabular numerals, `span[role="link"]` (no `<button>` elements, `mousedown.preventDefault()` so Vim mode keeps focus), rich hover tooltip, and direct click-to-drilldown navigation.
4. **Day & Period Card (`296a–296da`, `240q`)**:
   - Owns the note's native Properties container (`bob-property-card-owns-frontmatter`) and folds all frontmatter keys into the collapsible `Properties` cabinet (`0`), so adding pulled keys to daily frontmatter creates **zero visual clutter** in the card header.
5. **Stats Dash (`dash_stats.md`, `238-plugin-stats-block.js`, `239-plugin-stats-panel-render.js`)**:
   - Already supports any `kind: field` metric in its Focus metric picker, full focus chart, quartile band, rolling median, `vs prior`, and point table (and overview tiles if listed in `stats.overview`).

### 2.3 `sase` & `sase-core`: Exact Behavior and Three Hidden Gaps

Testing `sase stats project -r 2026-12-30 -N -j` and reading `sase/src/sase/stats/project/` + `sase-core/crates/sase_core/src/project_stats/` exposed four critical facts:

1. **Why `athena` is genuinely required**:
   - `sase project list` on `apollo` lists 11 enabled projects and explicitly notes `Not set up here yet: +actstat +roost +sase-bob +sase-spotify +snipstop`. Running on `athena` is essential so all registered projects are measured.
2. **Verified JSON output and runtime**:
   - `.data.portfolio.output.commits` (119 on 2026-12-30; `.agent_commits`: 116) and `.data.portfolio.output.plans_committed` (41: 8 epic, 33 tale, 0 legend) aggregate across all enabled projects in SASE's configured timezone (`America/New_York`, verified `window_start_ts`..`window_end_ts` = exact local midnight to midnight).
   - **Performance gap:** Cold run took **35s** and warm run took **8.4s** even with `-N`, because `stats_handler_project.py` always requests `ALL_FACETS` (`output`, `code`, `runs`), running SLOC counting across 20+ repos and locking the agent artifact index. `sase-core`'s `query_project_stats()` *already* short-circuits `code` and `runs` when `facets = ["output"]` (`crates/sase_core/src/project_stats/query.rs:42`), so exposing `--facets output` on the CLI eliminates unnecessary work.
3. **Freshness gap #1 — `--plans` sidecars are NOT refreshed**:
   - `refresh_project_repos()` (`src/sase/stats/project/refresh.py:191`) iterates exclusively over `project["code_repos"]`. It never checks or fast-forwards `project["plan_store"]["repo_path"]` (`<project>--plans`). Although AXE's `sidecar_auto_sync` chop backstops opted-in sidecars every 5 minutes, any project without `auto_sync` on `plans` (or if AXE lagged) can undercount plans approved on `apollo`.
4. **Freshness gap #2 — exit code `0` on offline/unconfirmed runs**:
   - By design (`sase stats project --help`), `sase stats project` exits `0` even when `freshness.status == "offline"` or individual repos are unconfirmed (`≥` lower bounds). A collector that only checks exit code `0` would silently write stale undercounts into yesterday's daily note forever.
5. **`plans_committed` vs. "approved plans" nuance**:
   - In SASE (`docs/reference/work-units/plans.md`, `plan-cli.md`), rejected and pending proposals are never committed to `<project>--plans`. Every approved epic, every approved legend, and every tale approved with Commit (the default) *is* committed to `<project>--plans`. The sole edge case is a tale approved with Commit explicitly unchecked (`--kind approve` without commit), which leaves no git record. The alternative `PlansQuestionsView.plans_approved` is machine-local (misses plans approved on `apollo`). Thus `plans_committed` is the right fleet-wide source—just label/document it honestly as `"Approved plans committed to SDD plan stores"`.

### 2.4 `sase-bob` & Bob Beads: Why Neither `sase-bob` Nor `bob agents` Works

Empirical verification on `dev` proves why **neither `sase-bob`'s ledger nor `bob agents list` can produce `bob beads opened/closed`**:

- **`sase-bob`'s SQLite ledger (`src/bob_sase/ledger/schema.py`) is machine-local**: `athena`'s ledger only records tasks dispatched by `athena`, missing every Bob task dispatched on `apollo` (like `dev-4w` and `dev-4y` themselves) or `hypnos`.
- **`bob agents list` tracks Obsidian Agent Notes, not SASE beads**:
  - In the live vault, there are 347 Agent Notes (`331` with `bead`, `16` without); in `dev`, there are **62** Agent Notes vs. **56** `task_type: bob` beads (extra notes come from manual binds, failed/logged retries, and redos).
  - Worse, Agent Notes record run `launched_at` / `ended_at` and Obsidian review state (`review`, `accepted`, `dropped`)—**not** bead `closed_at`. For example, `dev-4w` has `status: closed`, `closed_at: 2026-12-31T17:17:45Z`, `resolution: done` in SASE, while its Bob Agent Note is still `state: review`.
- **The sole authoritative source** is each enabled project's `--beads` sidecar store (`task_type == "bob"`, filtering `created_at` and `closed_at` converted to SASE's timezone). `sase` already has cross-project read-only store discovery (`enabled_project_store_snapshots()` in `src/sase/bead/cross_project.py`, used by `sase bead zombies -a`), but **no command currently aggregates bead counts across projects by date range** (`sase bead list` is single-project and filters only `created_at`; `sase bead stats` is single-project all-time totals).

---

## 3. Plan Critique & Justified Requirement Adjustments

### 3.1 Honest Critique of the Overall Plan

1. **Is this a good idea?** **Yes.** Pairing human-attention metrics (Worked, Done, Gaps) with fleet-output metrics (Commits, Approved Plans, Bob Beads Opened/Closed) gives an accurate daily and period pulse of agentic engineering leverage. Making it abstract in `bob-cli` keeps Bob cleanly decoupled from SASE and unlocks future personal metrics (reading pages, workouts, PRs, Anki cards) with zero new code.
2. **Beware the Goodhart / vanity-metric trap (`docs/stats.md` precedent):** `bob-cli/docs/stats.md` explicitly listed `commits/words/lines` under *Rejected* built-in metrics because raw commit counts are noisy and measure machine throughput rather than human judgment. That critique remains valid for *built-in defaults* and for *blending commits into the 6 core human facts*. Keeping custom pulled metrics **opt-in** and **visually separated** into a companion tier solves this cleanly: Approved Plans (human design decisions) and Bob Beads Opened/Closed (units of delegated work) provide high-signal balance alongside Commits (raw fleet velocity).
3. **Storage tension — daily-note frontmatter vs. `.bob/stats/` JSONL journal:**
   - Bob's existing Stats philosophy (`docs/stats.md`: *"The engine derives every number at read time from vault data and never writes... The review journal is the only data Stats ever records"*) prefers append-only `.bob/stats/*.jsonl` files over mutating Markdown notes.
   - However, the task explicitly requests **adding these fields to every daily file**, and daily-note frontmatter has four decisive advantages here:
     1. Zero new storage reader: `bob stats`'s `kind: field` already parses daily frontmatter.
     2. First-class Dataview (`bob query`), Obsidian Properties, and plain-Markdown durability forever.
     3. `vault_block_merge` merges frontmatter per top-level property key, avoiding whole-file conflicts.
     4. Day Card hides frontmatter inside the collapsed `Properties` cabinet (`0`), preventing visual clutter.
   - **Real trade-off to acknowledge:** If a day has *no* canonical daily note (e.g., an off-grid travel day where Obsidian was never opened), frontmatter storage cannot record a value until that daily note exists (`bob stats` reports `missing`, matching every other daily metric). A `.bob/stats/pulled/` JSONL journal would record no-note days and eliminate daily-note git commits, at the cost of losing Dataview/Properties/Markdown visibility. **Recommendation: use top-level daily-note YAML frontmatter** as requested, mitigated by a 7-day catch-up window—and document the JSONL journal as the clean alternative if Bryan prefers zero writes to daily `.md` files.
   - **Flat top-level keys vs. nested `stats:` YAML mapping:** Always store **top-level scalar keys** (`sase_commits: 119`), never a nested `stats: { sase_commits: 119 }` map. Top-level keys work out of the box with `parse_frontmatter_fields()`, `vault_block_merge`'s per-property merge (nested maps would conflict as one block!), Dataview queries, and Obsidian's native Properties UI (which flags nested YAML mappings as unsupported).
4. **`bob nightly` vs. `bob tick`:** **`bob nightly` wins decisively.** `bob nightly` already runs on `athena` (where all SASE projects exist) at 03:30 NY (giving 3.5 hours for late-night commits and 5-min `sidecar_auto_sync` to settle), holds `bob_sync.lock`, makes scoped commits, and sandwiches work between `vault-sync` runs. `bob tick` runs every 5 minutes on the sleeping MacBook (`hypnos`) and is designed for sub-hourly interactive syncs gated on *today's* daily note.

### 3.2 Six Justified Requirement Adjustments (Explicitly Called Out)

| # | Original Assumption | Justified Adjustment | Why It Matters |
| --- | --- | --- | --- |
| **A1** | Configure pulled fields individually ("which fields get pulled") | **Separate `collectors` (1 command → N fields) from `metrics` (meaning/display)** | Avoids running `sase stats project` twice (commits + plans) and `sase bead stats` twice (opened + closed); adds declarative JSON-path extraction and `require:` freshness checks without shell-wrapper scripts. |
| **A2** | Numeric fields aggregate implicitly across period notes | **Add explicit `aggregate: sum \| mean \| median` (default `sum`) and allow `unit: signed` (reserve `decimal` for v2)** | Count/flow metrics (`commits`, `plans`, `beads`) sum cleanly across periods, but an abstract numeric-field framework will quickly hit gauge metrics (weight, sleep score, resting HR) where summing is nonsensical. Allowing `signed` integers also unlocks net deltas. |
| **A3** | Pull strictly for "yesterday" once the next day | **Add a `lookback_days` catch-up sweep (default `7`), immutable-once-written unless `-F`, plus explicit backfill range (`-d START..END`)** | Automatically heals missed nights (reboots, offline GitHub, late-created daily notes) without manual intervention, never freezes offline lower bounds, and lets Bryan backfill months of SASE git history on Day 1 so `typical` baselines work immediately. |
| **A4** | Treat pulled fields identically to live vault metrics on today's note | **Model `cadence: next_day` so absent values on `today` never trigger `⚠ missing` warnings or mark open periods `partial`** | Because fields are pulled *the next day*, today's daily note will always lack them during the workday. Without next-day awareness, today's note would flash four `⚠` alerts all day and every open week/quarter would falsely degrade to `partial`. |
| **A5** | Display prominently in daily & period notes (implied: inside existing strip/card) | **Keep the 6 core facts untouched; add a dedicated Custom Stats Band immediately below them (with inline mini-sparklines on period notes)** | Cramming 4 more columns into the calibrated 6-column grid breaks wrapping and mixes fleet throughput with human attention. A dedicated band sits above the fold in the exact same slot on every day & period note and makes custom stats visually unmistakable. |
| **A6** | Scope limited to daily + period visual display | **Also surface configured `strip_metrics` in `bob periods brief` and classify pulled keys as `Role::Derived` in `bob props`** | Gives daily/weekly/quarterly/yearly review agents verified SASE output numbers (preventing narrative blind spots) and keeps `bob props` compliant with `decisions:card-editors-cover-authored-type-fields`. |

---

## 4. Alternatives Considered & Rejected

| Alternative | Pros | Why Rejected |
| --- | --- | --- |
| **`.bob/stats/pulled/YYYY-MM.<host>.jsonl` instead of frontmatter** | Zero daily-note commits; works on days with no daily note; matches review journal. | Contradicts explicit request to add fields to daily files; invisible to Dataview (`bob query`), Obsidian Properties, and raw Markdown readers; requires building a new `StatsIndex` reader when `kind: field` already exists. |
| **Schedule inside `bob tick` (or standalone cron script)** | `bob tick` already has retry/offline gates. | `bob tick` runs on `hypnos` (MacBook), which sleeps overnight and lacks all SASE projects. A standalone cron script outside `bob nightly` would race `bob_sync.lock` and lose unified nightly logging, dry-run, and config validation. |
| **Count Bob beads via `bob agents list` or `sase-bob` SQLite ledger** | No `sase` changes needed. | Empirically inaccurate: `sase-bob`'s ledger is per-host (misses `apollo` dispatches), and `bob agents` tracks Obsidian Agent Notes (retries, manual binds, `review` state) rather than bead `created_at` / `closed_at`. |
| **Route nightly frontmatter writes through `note-queue`** | Strictly zero server commits to `.md` notes (`decisions:servers-queue-note-writes`). | Adds latency (values wouldn't appear in `~/bob` until Mac wakes and syncs) and a new `upsert_frontmatter` queue op + version handshake. `bob nightly` already writes scoped commits on `athena`, and `vault_block_merge` merges top-level frontmatter properties cleanly. *(Reopen if frontmatter conflicts ever appear in `_conflicts/journal`.)* |
| **Render static Markdown `## Stats` block or inject into Day Card** | Zero plugin changes (static Markdown). | Violates Bob's rule against writing derived aggregates into period notes; loses live `typical` deltas, sparklines, and `dash_stats.md` drilldown; clutters the narrative Day Card. |

---

## 5. Recommended Solution — End-to-End Design

### 5.1 Part A: SASE Data Producers (`sase-core` + `sase`; zero `sase-bob` changes)

Following `decisions:rust-core-required` and `rust_core_backend_boundary`, core counting logic belongs in `sase-core` with thin Python CLI wiring in `sase`.

#### 1. Targeted upgrades to `sase stats project`
- **Expose `--facets <list>` (or `-O/--output-only`)**: Passes `facets=("output",)` into `prepare_project_stats()` / `load_project_stats()`. `sase-core` already skips SLOC `code` measurement and `runs` index locking when `facets == ["output"]`, cutting runtime dramatically while keeping identical `.data.portfolio.output` JSON.
- **Refresh `--plans` sidecars in `refresh_project_repos()`**: Include each selected project's distinct `plan_store.repo_path` in the origin check / fast-forward pass (when `mode != "skip"` and `storage != "local"`), and report plan-store freshness in `.freshness.plan_stores` (folding unconfirmed plan stores into `.freshness.status`). This guarantees plans approved on `apollo` late at night are reflected on `athena` at 03:30.

#### 2. Cross-project, range-aware `sase bead stats`
Upgrade the existing `sase bead stats` command (keeping bare `sase bead stats` 100% backward-compatible for single-project terminal output):

```text
sase bead stats [-a|--all-projects] [-D|--include-disabled] [-F|-N]
                [-f|--format text|json] [-j|--json] [-p|--project PROJECT]...
                [-r|--range RANGE] [-T|--task-type SLUG]...
```

- **Discovery & core implementation:** Uses `enabled_project_store_snapshots()` (same pattern as `sase bead zombies -a`) to pass each project's bead store path to a new Rust function in `sase_core::bead` (exposed via `sase_core_rs`), reusing `parse_stats_range()` and SASE's timezone (`America/New_York`).
- **Freshness:** In default check mode, fetches/fast-forwards each project's `--beads` sidecar clone (parallel, 5s timeout, `-N` skips, `-F` forces 30s) just like `sase stats project`, emitting `.freshness.status` (`confirmed | partial | offline | skipped`) and per-store statuses.
- **Exact date semantics (in SASE timezone `[start_ts, end_ts)`):**
  - `opened`: beads matching `-T` filter whose `created_at` falls in range.
  - `closed`: currently-closed beads matching `-T` filter whose `closed_at` falls in range (`closed_done + closed_canceled + closed_other`).
  - `closed_done`: subset of `closed` with `resolution == "done"` (or legacy `null` without cancel reason).
  - `closed_canceled`: subset of `closed` with `resolution == "canceled"`.
- **JSON contract (`schema_version: 1`):**

```json
{
  "schema_version": 1,
  "range": { "label": "2026-12-30", "start_ts": 1798606800, "end_ts": 1798693200, "timezone": "America/New_York" },
  "filters": { "all_projects": true, "task_types": ["bob"] },
  "freshness": { "status": "confirmed", "mode": "check", "stores": [...] },
  "totals": {
    "opened": 14,
    "closed": 16,
    "closed_done": 15,
    "closed_canceled": 1,
    "open_now": 23
  },
  "projects": [
    { "key": "gh_bbugyi200__dev", "label": "dev", "opened": 9, "closed": 11, "closed_done": 10, "closed_canceled": 1 }
  ]
}
```

### 5.2 Part B: Abstract Pull Engine, Storage & Config (`bob-cli`)

#### 1. Configuration schema (`~/.config/bob/config.yml`)

The schema adds two top-level keys under `stats:` (`pull` and `strip_metrics`) plus optional metadata keys on `stats.metrics.<id>` (`short_label`, `group`, `aggregate`). **All additions are verified backward-compatible with older `bob` builds**, which ignore unknown keys under `stats:` and `stats.metrics.<id>` (note: keep `color` within the existing 5-slot stats palette `blue | violet | orange | green | gray` until every host updates if extending palette slots).

```yaml
stats:
  overview: [worked, gaps, coverage, done, sase_commits, sase_plans, bob_beads_closed]
  period_strip:
    top_roots: 5

  # Ordered list of custom numeric metrics displayed in the Custom Stats Band
  # on daily notes and period notes (week, quarter, year, all_time).
  strip_metrics:
    - sase_commits
    - sase_plans
    - bob_beads_opened
    - bob_beads_closed

  # Automated daily collectors (run by `bob nightly` on `writer`, or `bob stats pull`).
  pull:
    writer: athena          # host label pin (matches agents.writer / gcal.writer)
    lookback_days: 7        # catch up missing fields on existing daily notes up to 7d back
    timeout_secs: 90        # per-collector subprocess timeout
    collectors:
      sase_output:
        command: [sase, stats, project, --facets, output, -r, "{date}", -j]
        require:
          - path: freshness.status
            in: [confirmed, partial]
        fields:
          sase_commits: data.portfolio.output.commits
          sase_plans: data.portfolio.output.plans_committed
      sase_bob_beads:
        command: [sase, bead, stats, -a, -T, bob, -r, "{date}", -j]
        require:
          - path: freshness.status
            in: [confirmed, partial]
        fields:
          bob_beads_opened: totals.opened
          bob_beads_closed: totals.closed

  metrics:
    sase_commits:
      label: SASE commits
      short_label: Commits
      group: SASE
      kind: field
      field: sase_commits
      source: frontmatter
      unit: count
      aggregate: sum
      direction: up
      color: blue
      description: Default-branch commits across all SASE projects.

    sase_plans:
      label: Approved plans
      short_label: Plans
      group: SASE
      kind: field
      field: sase_plans
      source: frontmatter
      unit: count
      aggregate: sum
      direction: up
      color: violet
      description: Approved plans committed to SDD plan stores.

    bob_beads_opened:
      label: Bob beads opened
      short_label: Beads opened
      group: SASE
      kind: field
      field: bob_beads_opened
      source: frontmatter
      unit: count
      aggregate: sum
      direction: neutral
      color: orange
      description: Bob task beads created across all SASE projects.

    bob_beads_closed:
      label: Bob beads closed
      short_label: Beads closed
      group: SASE
      kind: field
      field: bob_beads_closed
      source: frontmatter
      unit: count
      aggregate: sum
      direction: up
      color: green
      description: Bob task beads closed across all SASE projects.
```

> **Simplicity for single-value scripts:** A collector that only needs one field can also emit a bare number on stdout using `field: <name>` instead of `fields: { <name>: <json.path> }`, e.g.:
> ```yaml
> anki_reviews:
>   command: [my-anki-count, "{date}"]
>   field: anki_reviews
> ```

#### 2. Validation & security invariants
- **Argv-only execution:** `command` is an explicit argv list (no shell interpolation, matching `capture.clipboard_history_command` and `highlights.listen_command`). `{date}` is replaced only with a validated `YYYY-MM-DD` string.
- **Strict numeric enforcement (Requirement 2):**
  - Every extracted value MUST be a finite JSON number (or plain numeric string in single-value mode) matching the target metric's `unit` (`count` → integer `>= 0`; `signed` → integer; `minutes` → non-negative integer minutes). Booleans, `null`, floats for integer units, `NaN`, or strings fail that collector cleanly with a structured diagnostic and write nothing.
  - Every metric listed in `stats.strip_metrics` MUST resolve to a numeric unit (`count`, `signed`, `minutes`)—non-numeric metrics (`bool`, `ratio`) warn and are skipped.
- **Owned-key collision guard:** `stats.pull` refuses at config validation time to target any reserved Bob frontmatter key (`parent`, `type`, `created`, `tags`, `aliases`, `template`, `intentions`, `summary`, `summary_digest`, `summary_drafted`, `reflection`, `review_*`), or assign the same frontmatter key to two collectors.
- **Freshness guard (`require:`):** Supports `eq`, `ne`, `in`, `not_in` over dotted JSON paths. When a guard fails (e.g., `freshness.status == "offline"`), the collector reports `skipped (precondition)` and writes nothing, leaving the day eligible for tomorrow's `lookback_days` retry.

#### 3. CLI contract: `bob stats pull` + `bob nightly` integration
Following `bob-cli`'s `cli_rules.md` (alphabetical options, short alias for every long option, `schema_version: 1` JSON):

```text
bob stats pull [-b DIR] [-c COLLECTOR]... [-d DATE|START..END] [-F|--force]
               [-f human|json] [-h] [-n|--dry-run] [-o|--offline] [-q|--quiet]
```

- **Default date resolution (`-d` omitted):** Scans existing canonical daily notes in `(today - lookback_days)..=yesterday` (skipping today and future dates) and collects only `(date, collector)` pairs where at least one of that collector's target frontmatter keys is absent.
- **Explicit date / backfill (`-d 2026-12-30` or `-d 2026-10-01..2026-12-30`):** Runs over every existing daily note in the inclusive range (rejecting future dates; warning on missing daily notes without creating them). Already-populated keys are preserved unless `-F/--force` is set.
- **Writer pin:** If `stats.pull.writer` is set and does not match the local host slug:
  - Inside `bob nightly`: prints `skipped (writer is athena)` and exits `0`.
  - Direct `bob stats pull`: exits `2` (`wrong_writer`) unless `-n/--dry-run` (read-only preview works on any host).
- **Atomic frontmatter write & Git commit:**
  - Uses `bob-cli`'s span-preserving YAML frontmatter patcher (preserving BOM, CRLF, comments, unrelated key order, and body bytes; appending new pulled keys in config order at the end of frontmatter, then re-parsing to verify every untouched key before committing).
  - Standalone `bob stats pull` runs sync-sandwiched under `bob_sync.lock` (`pre-sync` → write → one scoped commit `stats: pull daily fields (2026-12-30)` → `post-sync`; `-o` skips syncs).
  - Inside `bob nightly`, `stats::pull::nightly_step()` runs with the existing lock (right after `records`, before the final `vault-sync`), making one scoped commit when any daily note changed. If one collector fails, other collectors still proceed; a failing collector prints `✗` in the nightly summary without blocking the final `vault-sync`.
- **`bob props` integration (`src/native/props/roles.rs`):**
  - Any key declared in `stats.pull.collectors.*.fields` is classified `Role::Derived` on `NoteKind::Day` (`owner: "stats pull"`, `reason: "Pulled daily stat; refresh with bob stats pull -d <date> -F"`). Unmanaged `kind: field` keys remain `Role::Loose`.

#### 4. Next-day cadence & additive `bob periods show` / `brief` contract
- **Next-day awareness:** Any `kind: field` metric backed by `stats.pull` automatically carries `cadence: "next_day"` (manual fields carry `cadence: "live"`).
  - On `today` (`provisional: true`), an absent `next_day` field reports `quality: "pending"` (or `provisional: true` + `reason: "pulls overnight"`) instead of a warning-bearing `missing`.
  - In `bob periods show` for an open period (`so_far: true`), `today` is excluded from missing-day quality checks for `next_day` metrics, so `2026-W53` on Thursday with Mon–Wed filled reports `quality: "ok"` and `coverage: "Mon–Wed"`.
- **Additive `custom_facts` in `bob periods show -f json` (`schema_version: 1`):**
  - Keeps `facts[]` as the 6 core built-ins (100% backward-compatible with older plugins).
  - Adds `custom_facts[]` in `stats.strip_metrics` order, each carrying:
    - `metric`, `label`, `short_label`, `group`, `color`, `unit`, `aggregate`, `cadence`, `direction`
    - `value`, `display` (with thousands separators when `>= 1000`, e.g. `1,240`), `so_far`, `quality`, `typical` (same `Typical` object as `facts[]`)
    - `sparkline`: array of child-period points `{ id, label, path, value, display, state, quality }` (7 days for a week, 13–14 weeks for a quarter, 12/52 buckets for a year, years for all time) so period strips paint crisp mini-sparklines without spawning a second `bob` process!
- **`bob periods brief`:** Appends `custom_facts` (label, display, `typical_words`) to both JSON and Markdown briefs so review-drafting agents have verified fleet-output numbers alongside Worked and Done.

---

### 5.3 Part C: Visual & Interaction Design (`bob-plugins` / `bob-ledger-tools`)

#### 1. Placement & Visual Hierarchy (Identical Spatial Slot Everywhere)

Place the **Custom Stats Band (`.bob-custom-stats`)** immediately below the 6 core facts on **both** daily notes and period notes—above the Day Ribbon / Roots-Types bars on daily notes, and above the tall 260 px Period Charts on period notes:

- **Why this exact slot wins:**
  1. **Zero scrolling required:** On period notes, putting custom stats below 280 px of Roots/Types/When charts buries them; placing them right under the 6 core facts puts them immediately above the fold.
  2. **Consistent muscle memory:** Your eye always scans `Card (Intentions / Summary) → Core 6 Facts → Custom Stats Band → Time Ribbon / Charts → Bank Badge`.
  3. **Core grid stays pristine:** The 6-column `.bob-day-strip-facts` layout keeps its exact padding, height budget, and 3×2 wrap behavior untouched.

#### 2. Visual Blueprints

**A. Closed Daily Note (e.g., `2026/20261230.md`)**

```text
  WORKED      REVIEWED     DONE       CREATED    REVIEW CLOSED    GAPS
  4h 25m      94           32         28         ✓ met            1h 15m
  ▲ typ 3h50  ▲ typ 80     ▲ typ 24   = typ 28                    ▼ typ 1h40

┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┃ SASE
┃ ● COMMITS           ● PLANS             ● BEADS OPENED      ● BEADS CLOSED
┃ 119                 41                  9                   11
┃ ▲ typical 92        ▲ typical 31        = typical 9         ▲ typical 8
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  08:15 → 18:40 · span 10h 25m                        [Day Ribbon]
  ● sase 2h 10m   ● bob-cli 1h 30m   ● dev 45m        [Roots Bar]
  ■ BUILD 2h 05m  ■ PLAN 1h 20m      ■ FIX 1h 00m     [Types Bar]

  ┃ BANK · Out $47.20
```

**B. Today's Daily Note (before overnight pull, e.g., `2026/20261231.md`)**

Instead of flashing four empty dashes and `⚠` warning icons during the workday, collapse absent `next_day` metrics into one quiet, zero-alarm whisper line (preserving full vertical space for today's active work while still giving instant baseline context and one-click access to `dash_stats.md`):

```text
┃ SASE · pulls overnight · typical 92 commits · 31 plans · 9 beads opened · 8 closed
```

*(If any configured metric has a value today—e.g., a manual `energy: 4` or an explicit `bob stats pull -d today`—the full band renders immediately for populated metrics while pending ones stay quiet without `⚠`.)*

**C. Period Note (e.g., `2026/2026-W53.md`, `2026/2026-Q4.md`, `2026.md`, `all_time.md`)**

Each custom metric tile pairs its bold aggregated numeral with an **inline 16px-tall mini SVG bar sparkline** across the period's children—giving instant visual shape to *how* the period unfolded, not just a flat sum:

```text
  WORKED      REVIEWED     DONE       CREATED    REVIEW CLOSED    GAPS
  12h 45m     376          221        215        4 of 4           11h 45m
  typ 24h 30  typ 346      typ 220    typ 271                     typ 57h 33

┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
┃ SASE                                                         so far · Mon–Wed
┃ ● COMMITS           ● PLANS             ● BEADS OPENED      ● BEADS CLOSED
┃ 348  ▅█▆·           108  ▄█▆·           26   ▆█▅·           25   ▅█▇·
┃ typical 612         typical 175         typical 48          typical 45
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [Period Charts: Roots / Types / When]
  ┃ BANK · Out $312.40 · 2 waiting
```

#### 3. Visual Craft & Design Tokens (Harmonized with `bob-ledger-tools`)

- **Surface & accent rail:**
  - Tinted translucent capsule: `background: color-mix(in srgb, var(--text-normal) 4%, transparent)` (or subtle `color-mix(in srgb, var(--bob-custom-group-accent) 6%, transparent)` when all metrics in a group share a hue), `border-inline-start: 2.5px solid color-mix(in srgb, var(--interactive-accent) 55%, transparent)`, `border-radius: var(--radius-s)`, `padding: 0.45em 0.7em`, `margin: 0.45rem 0 0.35rem`.
  - When multiple `group` names are configured (e.g., `SASE` and `HEALTH`), each group renders its own compact band stacked cleanly with a `0.35rem` gap; ungrouped metrics render in one band with no kicker.
- **Typography & color restraint:**
  - Group kicker: `0.68em`, uppercase, `letter-spacing: 0.08em`, `--text-faint`, right-aligned coverage/meta note (`so far · Mon–Wed`) when applicable.
  - Metric label: `6px` circular swatch in the metric's palette hue + `0.72em` uppercase `--text-muted` label (`short_label`, falling back to `label`).
  - Numerals: `1.35em`–`1.45em`, `font-weight: 650`, `font-variant-numeric: tabular-nums`, tinted via `color-mix(in srgb, var(--color-<slot>) 70%, var(--text-normal))` so it reads crisply in both light and dark themes with guaranteed AA contrast. Zero, `–`, `not_tracked`, and stale-cache values stay uncolored (`--text-muted`), matching Bob's `WORKED`/`GAPS` ink invariant.
  - `typical` line: reuses `dayStripRenderRef()` / `periodStripRenderRef()` verbatim (`▲`/`▼`/`=` SVG mark + `typical <display>`).
- **Mini-sparkline (Period notes only):**
  - Inline SVG (`width: 44px–56px`, `height: 16px`) right beside the numeral, baseline-aligned.
  - Filled rounded micro-bars (`rx="1"`, `1px` gaps) in `color-mix(in srgb, var(--color-<slot>) 65%, transparent)`; missing/future child periods paint a quiet `2px` baseline dot (`·`) so the week's progress is immediately legible.
  - Hovering an individual sparkline bar shows its exact child tooltip (e.g., `Wed Dec 30 · 119 commits`) and subtly brightens the bar; clicking the tile opens `dash_stats.md` pinned to that period with that metric focused (or Ctrl/Cmd-click opens in a new leaf).
- **Accessibility, Vim safety, and display states:**
  - Every interactive tile is `span[role="link" tabindex="0"]` (zero `<button>` elements; `mousedown.preventDefault()` keeps Vim normal mode intact).
  - Color never carries meaning alone (`aria-label` carries Bob's full spoken sentence: `"Commits 119, 27 above the typical day of 92"`).
  - Responsive CSS container query (`container-type: inline-size`): 4-across on normal desktop widths (`auto-fit` / equal columns), wrapping cleanly to 2×2 below `34em`.
  - **Pre-adoption (`not_tracked`) & future notes:** If every configured custom metric is `not_tracked` (e.g., a 2024 daily note) or the note is in the future, the band renders nothing (zero height, zero noise).
  - **Closed past day missing a pulled value:** Renders `–` in muted text with a quiet `⚠` indicator whose tooltip names the exact repair command (`bob stats pull -d 2026-12-30`).
  - **Graceful downgrade:** Older `bob` builds that omit `custom_facts` in `bob periods show` render the existing Period Strip unchanged with zero errors; a `stats.custom_strip` boolean toggle (default `true`) and `Toggle Custom stats` command let Bryan hide/show the band per session or durably.

---

## 6. Phased Implementation Plan & Verification

| Phase | Repository | Scope | Key Verification |
| --- | --- | --- | --- |
| **1. Core SASE producers** | `sase-core`, `sase` | Add Rust cross-project bead range counter (`sase_core::bead`) + PyO3 binding; ratify `sase-core-revision.txt`; extend `sase bead stats` (`-a`, `-r`, `-T`, `-j`, `-F`/`-N`); add `--facets` & `--plans` refresh to `sase stats project`. | Hermetic `sase-core` unit tests (timezone boundaries, reopened beads, `done` vs `canceled`, freshness statuses); `sase` CLI JSON contract tests; verify `sase stats project --facets output` wall time drop. |
| **2. Pull engine & `bob nightly`** | `bob-cli` | Add `stats.pull` & `stats.strip_metrics` config parsing; allow `unit: signed` & `aggregate` on `kind: field`; implement `bob stats pull` + `nightly_step`; register pulled keys as `Role::Derived` in `props/roles.rs`; add `next_day` cadence & `custom_facts` + `sparkline` to `bob periods show` and `brief`. | Golden fixture tests for JSON extraction, `require:` guards, strict numeric rejection, span-preserving YAML round-trip, `vault_block_merge` concurrent Mac+athena merge test, `props` coverage parity test, `periods show` aggregation + typical tests. |
| **3. Visual band & sparklines** | `bob-plugins` (`bob-ledger-tools`) | Render `.bob-custom-stats` band in Day Strip (`239-plugin-day-strip-*`) and Period Strip (`239-plugin-period-strip-*`), inline mini-sparklines, today's quiet whisper state, CSS light/dark tokens, click-to-pin `dash_stats.md` drilldown, `Toggle Custom stats` command. | Unit tests for model states (ready, today-pending, past-missing, not-tracked, future, multi-group, narrow wrap); real-browser Chromium matrix capture (`scripts/preview-stats-block.cjs` light/dark × narrow/wide); `bob plugins sync`. |
| **4. Rollout & Day-1 backfill** | `~/.config/bob/config.yml` (via `chezmoi` / hosts) | Wait for daily `bob-cli` release train on `athena`, `apollo`, `hypnos`; deploy plugins; add `stats.pull`, `stats.metrics`, `stats.strip_metrics`; run `bob stats pull -n -d 2026-12-30` dry-run on `athena`; backfill history (`bob stats pull -d 2026-10-01..2026-12-30`); verify next 03:30 `bob-nightly` log via `cronctl logs bob-nightly --machine athena`. | Verify `bob props show 2026/20261230`, `bob periods show 2026-W53 -f json`, `bob stats -f json`, and visual inspection on daily + weekly + quarterly + yearly notes. |

---

## 7. Open Decisions for Bryan Before Planning

Three small product choices warrant a quick confirmation before locking the implementation plan:

1. **Definition of `bob_beads_closed`:** Should it count **all closed** Bob beads (`totals.closed`, including canceled, so `opened − closed` equals net open-backlog delta) or only **completed** Bob beads (`totals.closed_done`, matching how Bob's own `Done` excludes `Dropped`)? *(Both keys will exist in `sase bead stats -j`; recommendation: `totals.closed_done` if you want a "shipped" signal, or `totals.closed` if you want queue-drain balance—easy to switch in config anytime!)*
2. **Today's daily note presentation (before 03:30 pull):** Do you prefer the **quiet one-line whisper** (`┃ SASE · pulls overnight · typical 92 commits · 31 plans · …`) on today's note, or **hiding the band completely on today** until values exist? *(Recommendation: quiet one-line whisper—keeps typical pace visible at minimal ~24 px height with zero warning clutter.)*
3. **Storage confirmation (frontmatter vs. `.bob/stats/` journal):** Confirm that **top-level daily-note YAML frontmatter** (with 7-day catch-up for late-created daily notes, skipping days with no daily note) is preferred over an append-only `.bob/stats/` JSONL journal. *(Recommendation: daily-note frontmatter—directly fulfills the prompt, leverages existing `kind: field` and Dataview, and merges cleanly per property.)*
