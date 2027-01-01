# Urgency Profiles & Urgency Levels (`dev-66`)

> **Researcher:** `gem` (independent report in the `dev-66` 4-researcher swarm)
> **Scope:** Cross-repo design, critique, UX specification, and implementation architecture for Urgency Levels (`%u`/`%urgency`) and Urgency Profiles across `sase`, `sase-core`, `sase-nvim`, `sase-bob`, `bob-cli`, and `chezmoi`.
> **Builds on:** `bead:sase-2a0` (`plan:202612/queue_role_kwarg.md`, `research:202612/queue_role_kwarg/queue_role_kwarg__final.md`) and `bead:sase-29t` (`plan:202612/worker_role_requests.md`).

---

## 1. Executive Summary & Verdict

**Verdict: Build it — it is a genuinely strong abstraction, provided urgency is *late-bound* (resolved live on every admission poll inside `sase-core`) rather than expanded into `%queue` at launch time.**

Bryan's diagnosis of the `q0`–`q4` snipstop snippets (`%q(7/8,role=worker)` through `%q(1/2,role=worker)`) is right on target. Those snippets conflate two orthogonal axes:

1. **Task urgency** (an intrinsic property of the work, chosen once at launch): *"How important is this task relative to other work?"*
2. **Operator headroom posture** (a machine-wide property of Bryan's current state, shifting throughout the day): *"How many capacity units do I need reserved right now for interactive planners and researchers?"*

Decoupling those axes into **Urgency Levels** (`U0`–`U5`, task-scoped via `%u:<N>` / `%urgency:<N>`) and **Urgency Profiles** (`Active`, `Inactive`, `Sleeping`, machine-scoped and schedule/override-driven) solves all three failure modes of the snippets: queued work automatically opens up when you step away or go to sleep, heterogeneous machine capacities (`athena=32`, `apollo=20`, `hypnos=4`) receive worker-weight-aligned budgets instead of awkward eighths, and routine maintenance (`toobig_split`, `refresh_docs`) stops sitting frozen at `0.5x` overnight.

However, exploring all six repositories revealed **seven concrete gaps, contradictions, and hidden traps** in the draft requirements that must be adjusted before implementation (summarized in §3), including:
- An unintended **11:00 PM – 12:00 AM `Active` gap** in the proposed schedule.
- A **safety contradiction in `U0`** (`capacity=1.5x; priority=1` vs. *"never queue for any reason"*).
- An **inheritance hazard** where cascading unmentioned profile levels from the level above would accidentally give `U1`–`U3` `1.5x` overcommit while `Sleeping`.
- A **cross-machine deployment trap**: `chezmoi` deploys only each host's own `sase_<host>.yml`, so putting urgency definitions exclusively in `sase_athena.yml` / `sase_apollo.yml` would break `sase lsp` completions on **`hypnos`** (where Obsidian, Bob Mac Capture, and local `sase tui` run) and risk OOMing the 4-unit MacBook.
- A **silent brake failure** if fixed integer urgency capacities bypass `Ctrl+R` temporary runner-limit overrides.

---

## 2. Strategic Critique: Is This a Good Idea?

### What Works Brilliantly

| Problem with `q0`–`q4` snippets | How Urgency Levels × Profiles solve it |
|---|---|
| Static capacity frozen at launch time | Late-bound `urgency_level` re-evaluates live when the profile switches (manually or on schedule), unlocking overnight throughput without relaunching queued work. |
| Eighths (`7/8`, `5/8`) misalign with weight-4 workers on `apollo` (`max=20`) | `7/8 × 20 = 18` leaves 2 unusable units and `3/4 × 20 = 15` gives the same 3 workers as `5/8 × 20 = 13`. Per-machine urgency budgets align cleanly on multiples of 4 (`20/16/12/8`). |
| Verbose `%q(...)` syntax & split mental model | Typing `%u:2` is shorter, portable across machines (works seamlessly with Bob's `%sase:auto` and `%dispatch`), and self-documenting via required descriptions in LSP/TUI menus. |
| Separate knobs for worker default (`roles.worker.capacity: 0.75x`) and routine default (`wait_runners: 0.5x`) | Unifies both into one coherent policy: ordinary workers default to `U3`, routine/standing workers default to `U5`. |

### Where a Naive Implementation Would Fail

1. **Launch-time macro expansion breaks Requirement 5.** If `%u:3` simply expanded to `%q(24, p=10, role=worker)` at launch time, switching `Active → Inactive` would do nothing for already-queued agents, and a planner launched at 4:50 PM would bake `24` into its 5:10 PM coder instead of `28`. Urgency **must** be persisted as a first-class semantic integer (`urgency_level: 3`) and resolved at admission time.
2. **Stale `waiting.json` race during profile flips.** In `sase_core::runner_capacity::waiters::build_waiters`, a waking candidate reads every *other* waiter's record to compute priority order and deference windows. If profile resolution ran only per-waiter in Python before calling Rust, waiter A could read waiter B's stale `Active` numbers for up to 2 seconds until waiter B re-polled — letting a lower-urgency task jump a higher-urgency one on a `Sleeping` transition. **Resolution must happen atomically for all waiters inside `sase_core::runner_capacity` using one live `active_urgency_profile` snapshot.**
3. **Fixed integer capacities drift and fight `Ctrl+R`.** Look at the exact arithmetic behind Bryan's requested numbers:

| Level | `athena` (`max=32`)<br>Active / Inactive / Sleeping | `athena` reserve<br>(`max - cap`) | `apollo` (`max=20`)<br>Active / Inactive / Sleeping | `apollo` reserve<br>(`max - cap`) | Priority |
|---|---|---|---|---|---|
| **U0** | `1.5x` (48) / `1.5x` / `1.5x` | overcommit | `1.5x` (30) / `1.5x` / `1.5x` | overcommit | `1` |
| **U1** | `1.0x` (32) / `1.0x` / `1.0x` | `0` / `0` / `0` | `1.0x` (20) / `1.0x` / `1.0x` | `0` / `0` / `0` | `5` |
| **U2** | `28` / `32` / `32` | `-4` / `0` / `0` | `20` / `20` / `20` | `0` / `0` / `0` | `8` |
| **U3** | `24` / `28` / `32` | `-8` / `-4` / `0` | `16` / `20` / `20` | `-4` / `0` / `0` | `10` |
| **U4** | `20` / `24` / `28` | `-12` / `-8` / `-4` | `12` / `16` / `20` | `-8` / `-4` / `0` | `20` |
| **U5** | `16` / `20` / `24` | `-16` / `-12` / `-8` | `8` / `12` / `16` | `-12` / `-8` / `-4` | `30` |

Notice the hidden structure! Every single number on both `athena` and `apollo` is simply **`effective_limit - reserve`**, stepping by 4 units (one heavy worker)!
- If configured as **hardcoded integers** (`28/24/20/16`) without capping, a `Ctrl+R` emergency throttle down to `16` on `athena` would be ignored by `U2`–`U4` (since `waiters.rs` only caps `queue_capacity_from_role` records at `effective_limit`).
- Even **with** capping (`min(N, effective_limit)`), dropping `athena` to `16` via `Ctrl+R` collapses `U2`, `U3`, `U4`, and `U5` all to `16` (destroying relative throttling), and raising `athena` from `32` to `40` under `tailnet-41` leaves `28/24/20/16` silently stale.
- By contrast, supporting a **`-N` headroom-reserve capacity form** (`-4`, `-8`, `-12`, `-16` → `max(0, effective_limit - N)`) **alongside** `N`, `<M>x`, and `A/B` yields the *exact* same numbers today (`28/24/20/16` on `athena`, `20/16/12/8` on `apollo`), automatically scales when `tailnet-41` raises `athena`'s limit, and preserves relative tiering even when `Ctrl+R` throttles a host down!

| Capacity Syntax | Exact match for Bryan's numbers? | Scales if `tailnet-41` raises `athena`? | Preserves tiering under `Ctrl+R` throttle? | Works across machines? |
|---|---|---|---|---|
| Fixed `N` (capped at `effective_limit`) | Yes | No (goes stale) | No (tiers collapse to `effective_limit`) | Per-machine overlay |
| Multipliers / fractions (`7/8`, `3/4`) | Exact on `athena`; awkward on `apollo` (`18, 15, 13, 10`) | Yes | Yes | Mostly shared |
| **Headroom reserve (`-N`)** | **Exact on BOTH `athena` and `apollo`!** | **Yes** | **Yes** | Per-machine reserve (`-4` step) |

**Recommendation:** Accept all four forms (`N`, `<M>x`, `A/B`, and `-N` reserve) in urgency capacity configuration, cap every non-overcommit urgency budget at `effective_limit`, and recommend `-N` reserve in `sase_athena.yml` / `sase_apollo.yml` (while letting Bryan write literal integers if he prefers fixed ceilings).

---

## 3. Justified Adjustments to Requirements

Each adjustment below directly addresses a bug, ambiguity, or operational hazard found during codebase research:

| # | Original Requirement | Recommended Adjustment | Why This Is Justified |
|---|---|---|---|
| **1** | **Req 6:** `Inactive: 5PM–11PM`, `Sleeping: 12AM–6AM`. | **Close the 11:00 PM – 12:00 AM gap:** make `Inactive: 17:00-00:00` and `Sleeping: 00:00-06:00` (or `Inactive: 17:00-23:00` and `Sleeping: 23:00-06:00`), using half-open `[start, end)` intervals with midnight-crossing support. | With `17:00-23:00` and `00:00-06:00`, the hour from **11:00 PM to midnight snaps back to `Active`**, throttling workers right before bed. |
| **2** | **Req 3:** *"any urgency level not mentioned by a profile should use the same configuration as the level described above it."* | **Do NOT cascade `U(n-1) → U(n)`.** Instead, unmentioned levels inherit their **base definition from `urgency.levels.<N>`**, and `Sleeping` explicitly sets `2: 1.0x` and `3: 1.0x` (or a `worker_default_capacity: 1.0x` that never touches `U0`). | Cascading `U0 → U1 → U2 → U3` in `Sleeping` would accidentally give `U1`–`U3` `U0`'s `1.5x` overcommit (48 units on `athena`), contradicting Req 3's *"Full capacity (`1.0x`) for all levels but U4 and U5."* Explicit base inheritance is unambiguous and safe. |
| **3** | **Req 2 (U0):** `capacity=1.5x; priority=1`, *"never queue for any reason"*, *"same for planner (so `%queue` twice?)"*. | **Keep `1.5x` + `priority=1` as a bounded safety ceiling (no unbounded bypass), and add `all_roles: true` on `U0`** instead of emitting `%queue` twice. Active `%hold`s and fail-closed capacity errors still hold `U0`. | Unbounded admission risks OOMing `athena` if a swarm/epic gets `U0`; `priority=1` only works when queueing is possible past `1.5x` or on tie-breaks. `all_roles: true` cleanly covers planners, researchers, default turns, and workers without double-directive hacks. |
| **4** | **Req 2:** Only `athena` and `apollo` mentioned; suggests putting config in `sase_*.yml`. | **Keep canonical level definitions (0–5, descriptions, priorities, `all_roles`) and profile definitions (descriptions, schedules) in shared `sase.yml`;** put ONLY machine-specific capacity overrides in `sase_athena.yml`, `sase_apollo.yml`, and **`sase_hypnos.yml`** (setting `U1`–`U5` to `1.0x` on 4-unit `hypnos`). | `.chezmoiignore` deploys only one `sase_<host>.yml` per machine. `hypnos` runs Obsidian, Bob Mac Capture, `sase lsp`, and local `sase tui` — without shared `sase.yml` definitions, LSP menus on `hypnos` would be empty, and without `sase_hypnos.yml` `1.0x` overrides, weight-4 workers on `hypnos` (`max=4`) could deadlock under `0.5x`. |
| **5** | **Req 2–3:** Absolute integers (`28, 24, 20, 16`) vs `Ctrl+R` runner limit overrides. | **Cap all non-overcommit urgency budgets at live `effective_limit`** (`min(budget, effective_limit)`), and add **`-N` reserve syntax** (`-4`, `-8`, `-12`, `-16`) alongside `N`, `<M>x`, `A/B`. Only explicit overcommit (`> 1.0x` multiplier like `1.5x`) may exceed `effective_limit`. | Ensures `Ctrl+R` in Launch Control remains an absolute host brake when `athena` is under memory/disk stress, and prevents stale configs when `tailnet-41` raises `max_running_agents`. |
| **6** | **Req 5 & 6:** Manual profile switch vs. scheduled windows (unspecified interaction). | **Default manual switches to *"until next scheduled change"* (auto-expiring when the schedule moves to a different profile)**, with explicit options for `--duration` (`2h`), `--until` (`22:00`), `--pin` (until cleared), and `clear` (resume schedule). | If Bryan works late at 6 PM and switches `Inactive → Active`, a sticky pin would silently block `Sleeping` at midnight. Defaulting to *"until next scheduled change"* gives zero-surprise automation while still supporting permanent pins when wanted. |
| **7** | **Req 2 (U3/U5 defaults):** Coexistence with `roles.worker.capacity: 0.75x` and routine `wait_runners: 0.5x`. | **Replace** `roles.worker.capacity: 0.75x` in `sase.yml` with `roles.worker.urgency: 3` (or `urgency.defaults.worker: 3`) and **replace** routine `wait_runners: 0.5x` in `sase_athena.yml` with `urgency.defaults.routine: 5` (overridable per routine/job). Also stamp standing-review Bob tasks via `sase-bob/standing_review.py`. | Eliminates competing config layers so one predictable precedence ladder governs every agent. |

---

## 4. Glossary Terms (Requirement 1)

Designed to match SASE's existing glossary strand conventions (`sase/sase/memory/glossary/*.md`, implicit cross-linking, concise 2-paragraph structure):

### `sase/memory/glossary/urgency-level.md`
```markdown
---
keyword: Urgency Level
aliases:
  - urgency-level
  - urgency tier
---

An urgency level is a configured numeric tier (such as `U0` through `U5`, selected with
`%u:<N>` or `%urgency:<N>`) that expresses how time-sensitive a piece of work is,
independent of machine size or time of day. Each level defines a required description, a
runner-queue priority (lower numbers admit first), and whether it governs only worker
turns (the default) or every role in the launch (as for urgent `U0` work). Ordinary
workers and routine-launched Standing Tasks can each bind a default urgency level.

Unlike a static `%queue` directive, an urgency level does not freeze a numeric capacity
at launch time: it travels with a Sase Agent Session, its Swarms, and its epics, and
resolves live against the host's active Urgency Profile on every runner-admission check.
An explicit `%queue` directive, a queued-agent edit, or a borrowed role request still
takes precedence over the urgency level for the specific field it sets.
```

### `sase/memory/glossary/urgency-profile.md`
```markdown
---
keyword: Urgency Profile
aliases:
  - urgency-profile
---

An urgency profile is a named, machine-wide capacity policy (such as `Active`,
`Inactive`, or `Sleeping`) that maps each Urgency Level to its live runner-capacity
budget based on how much interactive headroom the host should reserve for new planners
and researchers. Every profile requires a description and may declare local wall-clock
time ranges (evaluated in SASE's configured timezone) during which it activates
automatically.

At any moment, the host's active urgency profile is its active manual override (set from
the CLI or TUI, expiring by default at the next scheduled change), else the profile
whose configured schedule covers the current time, else the configured default profile.
Changing the active profile takes effect immediately across all queued agents governed by
an Urgency Level, admitting newly eligible waiters in priority order without interrupting
running Sase Agents.
```

---

## 5. Configuration & Chezmoi Design (Requirements 2, 3, 4, 6)

### Layer-Merge Safety Rules

Inspection of `sase/src/sase/config/layers.py` (`load_config_layers`) revealed two rules the schema **must** respect:
1. **Overlays (`sase_<machine>.yml`) concatenate lists and deep-merge dicts.** Therefore `levels` and `profiles` **must be mappings (dicts)** keyed by level number (`0`–`5`) and lowercase profile slug (`active`, `inactive`, `sleeping`) — never lists! This allows `sase_athena.yml` to override only `capacity` for specific levels while cleanly inheriting `description`, `priority`, `all_roles`, and `schedule` from `sase.yml`.
2. **Urgency config is user/machine-owned, never project-owned.** Just as `projects` is ignored in project-local `sase/sase.yml` (`layers.py:163`), `urgency` must be ignored (with a clear `sase config layers` diagnostic) in project-local `sase/sase.yml`, preventing any cloned repository from raising its own capacity ceilings on your host.

### Schema & Validation Contract (Enforced in `sase-core` + `sase.schema.json`)

- **`urgency.default_profile`** (required when `urgency` is configured): slug matching a key in `urgency.profiles`.
- **`urgency.defaults`** (optional):
  - `worker`: default urgency level for `worker` turns with no explicit `%u` (Bryan: `3`).
  - `routine`: default urgency level for routine/chop-proposed launches and standing-task reviews (Bryan: `5`).
  - (Also allow `roles.<name>.urgency` and `axe.routines.<name>.urgency` / `jobs.<name>.urgency` for granular overrides.)
- **`urgency.levels.<N>`** (`N` is a non-negative integer, e.g. `0`..`5`):
  - **`description`** *(required, non-blank string)* — shown in LSP completions, Prompt Composer, TUI pickers/details, and CLI.
  - **`priority`** *(required, non-negative integer)* — lower starts first (default SASE priority is `10`).
  - **`capacity`** *(required, `N` | `<M>x` | `A/B` | `-N`)* — base capacity (used by the default profile and any profile that omits level `N`).
  - **`all_roles`** *(optional bool, default `false`)* — when `false`, applies only to turns whose given role is `worker` (matching `sase-2a0`'s given-not-borrowed rule). When `true` (`U0`), applies to every role (`planner`, `researcher`, `worker`, `default`), never requiring duplicate `%queue` directives.
- **`urgency.profiles.<slug>`** (lowercase `[a-z][a-z0-9_-]*`):
  - **`label`** *(optional display name, defaults to Title Case of slug, e.g. `Active`)*.
  - **`icon`** *(optional single glyph for TUI/CLI, e.g. `●`/`⚡` Active, `◔` Inactive, `☾` Sleeping)*.
  - **`description`** *(required, non-blank string)* — shown in TUI profile picker, tooltips, Launch Control, Capacity Inspector, and CLI.
  - **`schedule`** *(optional list of `"HH:MM-HH:MM"` 24-hour or `"5PM-11PM"` strings)* — evaluated in SASE's configured `timezone` (`sase.core.time.get_timezone()`, already set to `"America/New_York"` in Bryan's `sase.yml`).
    - **Interval semantics:** Half-open `[start, end)`. If `end < start` (e.g. `23:00-06:00`), wraps across midnight (`t >= start || t < end`). `"24:00"` and `"00:00"` as `end` both mean midnight.
    - **Overlap validation:** `sase-core` rejects overlapping schedules across profiles at validation time (`sase doctor` / `sase config validate`), and fails open to `default_profile` with a diagnostic warning if runtime config is hand-corrupted.
    - **DST semantics (`America/New_York`):** Wall-clock comparison uses local wall time in the IANA zone (`chrono-tz` in Rust / `zoneinfo.ZoneInfo` in Python). On spring-forward (2:00 AM skipped), a `00:00-06:00` range remains continuously active; a boundary landing inside a nonexistent hour resolves to the first valid instant after the gap; an ambiguous fall-back hour resolves consistently on the first occurrence.
    - **Overlay rule for `schedule`:** If a machine overlay specifies `schedule`, it replaces (rather than concatenates) the user layer's `schedule` for that profile.
  - **`levels.<N>`** *(optional sparse map)* — overrides `capacity` (and optionally `priority`) for level `N` when this profile is active. Any level omitted from `profiles.<slug>.levels` inherits its base definition from `urgency.levels.<N>`.

### Bryan's Concrete Chezmoi Configuration

**`home/dot_config/sase/sase.yml`** (deployed to `athena`, `apollo`, AND `hypnos`):
```yaml
urgency:
  default_profile: active
  defaults:
    worker: 3
    routine: 5
  levels:
    0:
      description: "Urgent — jumps the queue up to 1.5x capacity across all roles (planners and workers)"
      capacity: 1.5x
      priority: 1
      all_roles: true
    1:
      description: "High — full machine capacity with elevated queue priority"
      capacity: 1.0x
      priority: 5
    2:
      description: "Important — light headroom reserve, ahead of standard workers"
      capacity: 7/8
      priority: 8
    3:
      description: "Standard — default urgency for workers; keeps active headroom"
      capacity: 3/4
      priority: 10
    4:
      description: "Low — yields extra headroom for interactive and higher-priority work"
      capacity: 5/8
      priority: 20
    5:
      description: "Background — default for routine jobs and standing tasks"
      capacity: 1/2
      priority: 30
  profiles:
    active:
      description: "Actively working — reserves full interactive headroom for planners and researchers"
    inactive:
      icon: "◔"
      description: "Lightly active — still may launch work, with less reserved headroom"
      schedule: ["17:00-00:00"] # Closes the 11PM-12AM gap (alternative: 17:00-23:00 with sleeping 23:00-06:00)
      levels:
        2: { capacity: 1.0x }
        3: { capacity: 7/8 }
        4: { capacity: 3/4 }
        5: { capacity: 5/8 }
    sleeping:
      icon: "☾"
      description: "Asleep — full capacity for U0-U3; keeps U4-U5 slightly throttled behind higher-priority work"
      schedule: ["00:00-06:00"]
      levels:
        2: { capacity: 1.0x }
        3: { capacity: 1.0x }
        4: { capacity: 7/8 }
        5: { capacity: 3/4 }
```

**`home/dot_config/sase/sase_athena.yml`** (`max_running_agents: 32` — shown with recommended `-N` headroom reserves; exact integers `28/24/20/16` also work identically at `max=32`):
```yaml
urgency:
  levels:
    2: { capacity: -4 }   # 28 at max=32
    3: { capacity: -8 }   # 24 at max=32
    4: { capacity: -12 }  # 20 at max=32
    5: { capacity: -16 }  # 16 at max=32
  profiles:
    inactive:
      levels:
        2: { capacity: 1.0x } # 32
        3: { capacity: -4 }   # 28
        4: { capacity: -8 }   # 24
        5: { capacity: -12 }  # 20
    sleeping:
      levels:
        4: { capacity: -4 }   # 28
        5: { capacity: -8 }   # 24
```
*(And remove `wait_runners: 0.5x` from `axe.routines.run_every` and `axe.routines.refresh_docs` — `urgency.defaults.routine: 5` supersedes them cleanly!)*

**`home/dot_config/sase/sase_apollo.yml`** (`max_running_agents: 20`):
```yaml
urgency:
  levels:
    2: { capacity: 1.0x } # 20 at max=20
    3: { capacity: -4 }   # 16 at max=20
    4: { capacity: -8 }   # 12 at max=20
    5: { capacity: -12 }  # 8  at max=20
  profiles:
    inactive:
      levels:
        2: { capacity: 1.0x } # 20
        3: { capacity: 1.0x } # 20
        4: { capacity: -4 }   # 16
        5: { capacity: -8 }   # 12
    sleeping:
      levels:
        4: { capacity: 1.0x } # 20
        5: { capacity: -4 }   # 16
```

**`home/dot_config/sase/sase_hypnos.yml`** (`max_running_agents: 4` — prevents worker deadlock on the 8 GB MacBook while keeping priorities `1/5/8/10/20/30` active):
```yaml
urgency:
  levels:
    2: { capacity: 1.0x }
    3: { capacity: 1.0x }
    4: { capacity: 1.0x }
    5: { capacity: 1.0x }
  profiles:
    inactive:
      levels:
        2: { capacity: 1.0x }
        3: { capacity: 1.0x }
        4: { capacity: 1.0x }
        5: { capacity: 1.0x }
    sleeping:
      levels:
        4: { capacity: 1.0x }
        5: { capacity: 1.0x }
```

*(Also remove `roles.worker.capacity: 0.75x` from `sase.yml`, and retire or update `q0`–`q4` in `home/dot_config/snipstop/snippets.yml` once `%u:<N>` lands.)*

---

## 6. Runtime Architecture: Late-Bound Admission & Propagation

Per `decisions:rust-core-required` and `sase`'s Rust Core Backend Boundary, all shared domain rules belong in `sase_core` (`sase-core`), exposed through `sase_core_py` (`sase_core_rs`), with thin Python adapters in `sase`.

### 6.1 Directive Contract (`%u` / `%urgency`)

- **Syntax forms:** Colon (`%u:2`, `%urgency:2`) and parenthesized (`%u(2)`, `%urgency(2)`). Bare `%u` and `%u+` are parse errors naming configured levels.
- **Alias check:** Verified in `sase_core/src/editor/directive/metadata.rs` — **`%u` is completely unused.**
- **Duplicates:** Identical values (`%u:2 %u:2`) coalesce cleanly (macros can nest); conflicting values (`%u:2 %u:4`) fail at launch.
- **Validation:** Checked against configured `urgency.levels` at launch time; unknown levels fail closed with the configured list and descriptions.
- **Composition with `%queue`:** Disjoint fields compose freely (e.g. `%u:2 %q(w=2)` sets urgency 2 + weight 2; `%u:2 %q(p=3, role=worker)` uses priority 3 while keeping capacity live from `U2`).
- **`%proc` units:** Worker-only urgency levels (`all_roles: false`) are refused on `%proc` (consistent with `sase-2a0` refusing `role=` on `%proc`); `all_roles: true` (`U0`) may gate proc dispatch.

### 6.2 Unified Precedence Ladder (Capacity & Priority Independently)

Resolved per field (first match wins; **weight** stays solely under panel / `%q(w=)` / `queue_roles` / `roles:`):

1. **Live edit of a queued agent (`w` modal) or Custom Approval panel override** (human intervention on this turn/epic).
2. **Explicit plain `%queue` in this turn's own prompt** (`%q:10`, `%q(p=3)`).
3. **Explicit `%queue(..., role=<this_role>)` role line** (`queue_roles` from `sase-2a0`).
4. **Explicit `%urgency:<N>` directive** (live-resolved from active urgency profile; applies iff `all_roles == true` OR turn's given role is `worker`, and never to a borrowed `role_grant`).
5. **Default urgency for this role/source** (`urgency.defaults.routine` / routine config for chop-launched & standing-task agents; `urgency.defaults.worker` for ordinary `worker` turns — live-resolved from active urgency profile).
6. **Static `roles.<role>.capacity`** fallback (when `urgency` is unconfigured or doesn't cover the role).
7. **Machine default** (`effective_limit`, `priority = 10`).

**Borrowed roles (`role_grant`):** Following `sase-2a0`'s given-not-borrowed rule, a planner that requests `worker` via `sase role request worker` ignores worker-only urgency levels (`U1`–`U5`) and keeps whole-machine capacity (`1.0x`) and normal priority (`10`). If the planner itself carries `U0` (`all_roles: true`), it keeps `U0`'s `1.5x` and `priority=1`.

**Master-brake clamping:** Any urgency-resolved capacity *other than* an explicit overcommit (`multiplier > 1.0`) is clamped to `effective_limit` (`min(resolved_budget, effective_limit)`). A `-N` reserve computes `max(0.0, effective_limit - N)` and is **not** lifted above that budget when `effective_limit - N < weight` (a throttled low-urgency worker stays parked until headroom exists).

### 6.3 Atomic Live Evaluation & Instant Wake-Up

1. **Durable Metadata (`agent_meta.json`):**
   ```json
   {
     "urgency_level": 3,
     "urgency_source": "directive"
   }
   ```
   *(Never bake resolved urgency numbers into plain `queue_capacity` / `wait_priority` keys of `agent_meta.json`, or continuations will freeze stale values across profile switches!)*

2. **Runtime Override Store (`sase_core::urgency::override_store`):**
   Mirrors `sase_core::runner_limit_override` (`runner_limit_override.rs`):
   - Path: `~/.sase/urgency_profile_override.json` (plus `.lock`, `fs2` lock, atomic `NamedTempFile` swap, self-cleaning on expiry/malformed JSON).
   - Wire fields: `{ version: 1, profile: "active", mode: "until_next_change" | "relative" | "until" | "pinned", created_at, expires_at, source }`.
   - When `mode == "until_next_change"`, Rust's schedule evaluator computes the exact Unix timestamp of the **next scheduled transition to a different profile** in the configured timezone and stores it in `expires_at` (revalidated if config changes).

3. **Atomic Evaluation in `sase_core::runner_capacity` (Schema Version 8 → 9):**
   - `RunnerCapacityRequestWire` gains `active_urgency_profile: Option<ActiveUrgencyProfileWire>` (the single live map of `level -> ResolvedUrgencyLevelWire` for this machine right now).
   - `RunnerCapacityRecordWire` gains `urgency_level: Option<u32>`, `agent_role: Option<String>`, `borrowed_role: bool`, `queue_capacity_from_urgency: bool`, `wait_priority_from_urgency: bool`.
   - Inside `waiters.rs`, every waiter whose capacity or priority is urgency-governed resolves against `request.active_urgency_profile` **simultaneously** in the same Rust snapshot. Result: zero stale-`waiting.json` race between waiters when a profile flips; `sase agent load`, TUI Capacity Inspector, and admission all agree on the exact same instant.

4. **Waking Parked Waiters (Both Manual & Scheduled Transitions):**
   - **Manual switch (CLI or TUI):** Writes `urgency_profile_override.json` and calls `notify_runner_slot_state_changed()` (`sase/core/runner_slots/_signal.py`), bumping `~/.sase/runner_slots.token`. Parked runners in `run_agent_wait_slots.py` wake within **`<= 2s`** (`_RUNNER_SLOT_POLL_INTERVAL`).
   - **Scheduled transition (e.g. 17:00, 00:00, 06:00) or override expiry:**
     - `MachineCapacityPublisher` (`sase/axe/capacity_publisher.py`, running every 15s in the scheduler) tracks `last_active_profile`; on any change, it immediately bumps `notify_runner_slot_state_changed()` and republishes `machine_capacity.json`.
     - Even if the scheduler were stopped, parked waiters have a 30s backoff cap (`_POLL_MAX_SECONDS = 30.0`), guaranteeing self-healing wakeup within 30s.

### 6.4 All 8 Propagation Paths (Lessons from `sase-2a0`)

`urgency_level` must follow every single propagation seam `queue_roles` uses:
1. **Initial launch:** `agent_launch` (Rust) → `run_agent_directives_extract.py` → `run_agent_directive_metadata_build.py`.
2. **Session continuations:** `create_followup_artifacts`, `build_agent_meta`, monitors, gates, questions, runner restarts (`preserved_agent_metadata`).
3. **Swarms:** `src/sase/agent/macro_swarm.py` (standalone, embedded, multi-swarm) and `src/sase/bead/work_sase_swarm.py` (Bob swarm blocks) — a leading `%u:<N>` propagates to every member (including `#research_swarm(plan=true)`'s `.plan` → coder/epic).
4. **Epics & `sase bead work`:** Add `-u/--urgency N` to `sase bead work`; inject `%urgency:<N>` into every phase and lander prompt (`work_prompt.py`), pass `-u <N>` on manual and `%auto` epic approval, and preserve `-u` in automatic epic recovery (`_recovery_submit_rearm.py`).
5. **Restarts, retries, edited relaunches, hijacks:** Carry `urgency_level` alongside `queue_roles` in relaunch env helpers.
6. **Routine jobs & standing tasks:** `axe/_config_targets.py`, `chop_proposal_models.py`, `chop_proposal_planning.py` — emit `%urgency:<N>` from job/routine config or `urgency.defaults.routine` (`5`) when the proposal prompt sets neither `%urgency` nor explicit `%queue` capacity.
7. **Standing-task Bob review hook:** `sase-bob/src/bob_sase/standing_review.py` — prepend `%u:5` (or configured `urgency.defaults.routine`) to standing-review Bob task recipes unless overridden.
8. **Fleet / Remote dispatch:** Because `%u:<N>` stays semantic in the prompt text (never expanded to `28`), `%dispatch:apollo` and Bob `%sase:auto` automatically resolve `U<N>` against the **receiving machine's** profile and capacity!

---

## 7. Complete UX Design Across All Surfaces (Requirements 4 & 5)

### 7.1 TUI Status-Row Indicator (Concise, Calm-by-Default, Clickable)

Today, the right side of the Agents status row (`AgentInfoRow` in `launch_context_bar.py`) renders:
```text
⌂athena cap 12/32 · model: opus@xhigh · project: +sase
```

**Design principle:** Match SASE's calm-default visual grammar (`AliasOverridesIndicator` stays invisible when default; `AgentLoadIndicator` adds `*` for overrides).

- **On default profile (`Active`, scheduled/un-overridden):** **Hidden from the row** (zero extra noise!), visible inside the `cap` chip hover tooltip (`Profile: Active (default) · Inactive at 17:00 · ,p to switch`).
- **On a non-default scheduled profile (`Inactive` or `Sleeping`):** Render a compact, softly-tinted chip right beside `cap`:
  ```text
  Full:    ⌂athena cap 16/32 · ◔ inactive · model: opus@xhigh · project: +sase
  Full:    ⌂athena cap 24/32 · ☾ sleeping · model: opus@xhigh · project: +sase
  Compact: cap 24/32 · ☾ sleep · opus@xhigh · +sase
  ```
- **On an active manual override (even pinning `Active` during `Inactive` hours!):** Highlight with SASE's override accent + `*` and remaining/target time (matching `LLMOverrideIndicator`):
  ```text
  Full:    ⌂athena cap 12/32 · ✦ active* →00:00 · model: opus@xhigh · project: +sase
  Full:    ⌂athena cap 20/32 · ☾ sleeping* 2h · model: opus@xhigh · project: +sase
  Compact: cap 20/32 · ☾ sleep* 2h · opus@xhigh · +sase
  ```
- **Color palette:** `Active` override = warm amber/gold (`#EBC04F`), `Inactive` = muted teal/cyan (`#76C7C0`), `Sleeping` = calm indigo/lavender (`#9B8CFF`).
- **Interaction:** Clicking the chip opens the **Urgency Profile Picker**; hovering shows active profile description, override/schedule provenance, next transition, live `U0–U5` summary, and `Click (or ,p) to switch`.

### 7.2 TUI Urgency Profile Picker Modal (`,p`)

Leader key **`,p`** is verified free in `sase/src/sase/ace/tui/keymaps/mode_keymaps.py` (`,u` is already taken by `mark_all_unread_done_agents_read` and `,U` by `update_sase`; `,p` sits naturally alongside `,l` capacity inspector and `,m` Launch Control). Also reachable by clicking the status-row pill, pressing `p` in `,l` Capacity Inspector, or selecting the `urgency profile` row in `,m` Launch Control.

```text
╭─ Urgency Profile · athena (max 32) ─────────────────────────── 18:14 EST ─╮
│ Active: ◔ Inactive (scheduled 17:00–00:00) · Next: ☾ Sleeping at 00:00    │
│                                                                           │
│  Profiles                                                                 │
│    1  ● Active     default        Actively working — reserves full…       │
│  ▸ 2  ◔ Inactive   17:00–00:00    Lightly active — still may launch…   ✓  │
│    3  ☾ Sleeping   00:00–06:00    Asleep — full capacity for U0-U3…       │
│                                                                           │
│  Preview: ☾ Sleeping — Asleep — full capacity for U0-U3; keeps U4-U5      │
│           slightly throttled behind higher-priority work                  │
│  ┌───────┬───────────────┬────────┬─────────────────────────────────────┐ │
│  │ Level │ Capacity      │ Prio   │ Description                         │ │
│  ├───────┼───────────────┼────────┼─────────────────────────────────────┤ │
│  │ U0    │ 48 (1.5x)     │  p=1   │ Urgent — jumps queue (all roles)    │ │
│  │ U1    │ 32 (1.0x)     │  p=5   │ High — full machine capacity        │ │
│  │ U2    │ 32 (1.0x)     │  p=8   │ Important — light headroom reserve  │ │
│  │ U3    │ 28 → 32 (+4)  │  p=10  │ Standard — default for workers      │ │
│  │ U4    │ 24 → 28 (+4)  │  p=20  │ Low — yields extra headroom         │ │
│  │ U5    │ 20 → 24 (+4)  │  p=30  │ Background — routines & standing    │ │
│  └───────┴───────────────┴────────┴─────────────────────────────────────┘ │
│  ⚡ Switching to Sleeping would start 2 queued workers immediately:       │
│     • sase-192 (U3, weight 4)  • toobig-split-1 (U5, weight 4)            │
│                                                                           │
│  Enter switch · 1-3 select · x resume schedule · Esc close                │
╰───────────────────────────────────────────────────────────────────────────╯
```

**Why this modal is special:**
- **Live delta highlighting (`28 → 32 (+4)`):** Moving the cursor across profiles immediately shows what changes relative to the currently active profile.
- **Live dry-run admission preview (`Switching to Sleeping would start 2 queued workers immediately`):** Calls `sase_core::runner_capacity` against the live scan with the highlighted profile so Bryan sees the exact operational consequence *before* confirming!
- **Smart Step-2 Duration Picker:** Pressing `Enter` opens SASE's existing `DurationPickerModal` with **`Until next scheduled change (06:00 → Active)`** pre-selected at the top (so `Enter` → `Enter` takes two keystrokes with zero risk of leaving a stale pin overnight!), alongside `1h`, `2h`, `4h`, `Until time…`, and `Until cleared (pin)`.

### 7.3 Every Other UX Surface (Checklist of 13 Locations)

1. **LSP Completions (`sase-macro-lsp` → Neovim, Obsidian `bob-sase`, Bob Mac Capture):**
   - Materialize `~/.sase/macro_lsp/urgency_catalog.json` in `src/sase/integrations/macro_lsp.py` (exact same pattern as `model_catalog.json` and `vcs_project_catalog.json`).
   - Typing `%u:` or `%urgency:` shows `0`–`5` in numeric order with `detail` (e.g. `U3 · 24/32 (Active) · p=10 · default worker`) and `documentation` (full required description + capacities across all profiles!).
   - Hovering over `%u:2` shows the level's description and resolved Active / Inactive / Sleeping table.
   - Works in **Obsidian** and **Bob Mac Capture** automatically with **zero client changes** (`decisions:recipe-completion-has-one-contract`).
2. **TUI Prompt Composer Completions (`directive_completion.py`):**
   - Same `sase-core` directive completion rows with colored `U0`–`U5` labels, descriptions, and current-profile budgets.
3. **TUI Launch Control (`,m` — `models_panel.py`):**
   - Add `UrgencyProfileSettingRow` (`urgency profile`) directly below `RunnerLimitSettingRow` (`runner capacity`), showing active profile, provenance, and description; `Enter`/`o` opens picker, `x` clears override.
4. **TUI Capacity Inspector (`,l` — `capacity_inspector_screen.py`):**
   - Add a `Profile:` line right under the limit line (`Profile: ◔ Inactive (scheduled 17:00–00:00) — Lightly active… · p to switch`).
   - Tag urgency-governed rows in the Queued section and queue lanes with `U<N>` (e.g. `U3 · 24/32 · p=10`).
5. **TUI Agents Tab (`Queue:` field & Agent List Row):**
   - `Queue:` field shows `U3 (24/32 under Active · p=10)` on queued/running workers, and `worker turns: U2 (28/32 under Active · p=8)` on planners carrying `%u:2` (plus `all roles` for `U0`).
   - Agent list row stays calm for default `U3`; renders a subtle compact badge (`U0` bold red/gold, `U1`/`U2` accent, `U4`/`U5` dim) only when non-default urgency is set or the agent is queued.
6. **TUI Wait Modal (`w` — `wait_modal.py`):**
   - Add an **Urgency** field (with completion showing `0`–`5` + descriptions) so Bryan can promote a queued agent from `U4` → `U1` or `U0` in one edit instead of typing both capacity and priority. Explicit Capacity/Priority edits still override urgency when filled.
7. **TUI Custom Approval Modal (`approve_options_modal.py`):**
   - Add an **Urgency** row displaying inherited urgency (e.g. `Default · U3 (24/32 under Active, p=10)` or `U2 (from planner)`) and allowing an override before approving a tale or epic.
8. **TUI `?` Help Modal & Surface Token Watcher:**
   - Document `,p` and `U<N>` glyphs in `?` help (`ace.md` rule); watch `urgency_profile_override.json` in `event_refresh/_surface_tokens/_probe.py` so external CLI switches reflect immediately in open TUIs!
9. **CLI (`sase urgency`, following `cli_rules.md`):**
   - `sase urgency` (bare → delegates to `sase urgency list` with standard notice)
   - `sase urgency list [-j|--json]` — colored active-profile banner + profiles table (with schedules & descriptions) + `U0`–`U5` matrix across profiles (highlighting the active column!).
   - `sase urgency set <profile> [-d|--duration DUR] [-u|--until TIME] [-p|--pin] [-j|--json]` — switches active profile (default: until next scheduled transition), bumps `runner_slots.token`, and reports how many queued agents immediately became eligible.
   - `sase urgency clear [-j|--json]` — clears manual override and returns to schedule/default, waking waiters.
   - `sase urgency show <profile|level> [-j|--json]` — deep inspection of one profile or urgency level.
   - `sase urgency explain [AGENT | -p/--prompt TEXT] [-j|--json]` — mirrors `sase autonomy explain`: shows the resolved urgency level, source, active profile, and effective capacity/priority per role.
   - Plus `sase bead work -u/--urgency N`, `sase agent load` (shows active profile & `U<N>` on queued rows), `sase role list` (shows default urgency on `worker`), and zsh completion (`_sase`).
10. **Neovim YAML Schema (`sase.schema.json` + `sase-nvim/plugin/sase_yamlls.lua`):**
    - Add `urgency` definitions to `sase.schema.json` so editing `sase*.yml` in Neovim gets instant autocompletion and red-squiggly validation for missing `description` fields or malformed time ranges!
11. **`sase doctor` / `sase config validate`:**
    - Validates descriptions, schedule overlaps, valid capacity forms, and flags unreachable levels (e.g. a level whose budget is below the project's worker weight on a machine where it can never fit).
12. **Glossary & Reference Docs:**
    - `sase/memory/glossary/urgency-level.md` & `urgency-profile.md`, `sase/memory/macros.md`, `docs/reference/macros/directive-launch.md`, `docs/reference/agents/runner-slots.md`, `docs/reference/cli/urgency.md`.
13. **Bob / Telegram (Optional Follow-up):**
    - Additive `urgency_profile` info in `machine_capacity.json` / `bob agents capacity` (requires consciously updating `decisions:bob-reads-capacity-from-the-gateway` only if desired — not needed for MVP).
    - Telegram command (e.g. `@athena urgency set sleeping`) for effortless bedtime switching from Bryan's phone.

---

## 8. Cross-Repo Exploration & Impact Map

Per bead `dev-66` instructions, `sase`, `bob-cli`, `sase-bob`, plus `sase-core`, `sase-nvim`, and `chezmoi` were all inspected:

| Repo | Required Changes | Governing Decisions & Notes |
|---|---|---|
| **`sase-core`** | New `crates/sase_core/src/urgency/` module (config, validation, schedule, override store, `%u` parser); `runner_capacity` schema v9 live evaluation; `editor/directive/metadata.rs` (`%u`/`%urgency`); `editor/sase_block` support; `sase_core_py` bindings; `sase_macro_lsp` `urgency_catalog.json` completion & hover. | `decisions:rust-core-required` (no Python fallback); update `RUNNER_CAPACITY_POLICY_SCHEMA_VERSION` copies in both repos; follow `sase-core` `AGENTS.md` binding recipe (`sase-core-revision.txt` pin). |
| **`sase`** | `config/urgency.py` facade + `sase.schema.json` + user-only layer enforcement; directive extraction & all 8 propagation paths (`queue_roles` parity); `run_agent_wait_slots.py` + `capacity_publisher.py` transition wake-up; `integrations/macro_lsp.py` catalog; CLI (`sase urgency`, `bead work -u`, `agent load`); TUI (pill, `,p` picker, `,m`, `,l`, `w`, approval, `Queue:`, Composer, `?` help); glossary & docs. | `cli_rules.md` (alphabetical, short flags, bare `list`); `ace.md` (`?` help, footer rules); `tui.md` / `tui_perf.md` (no extra disk reads per row); `macros.md` & `sase memory init`. |
| **`sase-bob`** | Verify `sase_block.py` accepts `%u`/`%urgency` without refusal (already delegates to `sase_core::editor::sase_block`); update `standing_review.py` so standing-task Bob reviews attach `%u:5` (configured `urgency.defaults.routine`) when no urgency/capacity is set. | No vault schema changes; `%u:<N>` stays valid recipe syntax inside Zone 3 `sase` fences. |
| **`bob-cli`** | **Zero changes required for MVP.** Obsidian (`bob-sase`) and Bob Mac Capture get `%u:` completions with descriptions automatically via `sase-macro-lsp`. | `decisions:recipe-completion-has-one-contract` (server owns rows, clients never parse recipe syntax). Optional follow-up to show active profile in `bob agents capacity` would touch `decisions:bob-reads-capacity-from-the-gateway`. |
| **`sase-nvim`** | **Zero code changes required** — completions delegate to `sase-macro-lsp` and YAML validation reads `sase.schema.json`. Verify semantic highlight handles `%u:<N>` automatically through LSP semantic tokens. | Verified `lua/sase/complete.lua` & `lua/sase/lsp.lua`. |
| **`chezmoi`** | Add `urgency:` to `sase.yml`; add machine overlays to `sase_athena.yml`, `sase_apollo.yml`, `sase_hypnos.yml`; remove superseded `roles.worker.capacity: 0.75x` and routine `wait_runners: 0.5x`; update/retire `q0`–`q4` in `snipstop/snippets.yml`. | Remember `chezmoi` `AGENTS.md`: run `chezmoi update -a --force` after landing commits. |

---

## 9. Key Risks, Edge Cases & Release-Blocking Tests

| # | Risk / Edge Case | Mitigation |
|---|---|---|
| 1 | **Race on profile loosening (`Active → Sleeping`)** — lower-urgency waiter jumps ahead of higher-urgency waiter before the latter re-polls. | Resolve every waiter's urgency budget and priority atomically inside `sase_core::runner_capacity::waiters::build_waiters` from one live `active_urgency_profile` snapshot. |
| 2 | **Forgetting to wake parked waiters at scheduled boundaries** (17:00, 00:00, 06:00). | `MachineCapacityPublisher` detects active-profile transitions every 15s and calls `notify_runner_slot_state_changed()`; waiters also cap backoff at 30s. |
| 3 | **Stale manual override left pinned overnight.** | Default manual override mode is `"until_next_change"` (computed in configured IANA timezone to the next transition to a *different* profile); TUI pill visually flags any active override with `*` and remaining/target time. |
| 4 | **`Ctrl+R` runner limit throttle ignored by fixed integer urgency budgets.** | Clamp all non-overcommit urgency budgets at `effective_limit`, and support `-N` reserve syntax so tier separation survives throttling. |
| 5 | **Worker deadlock on `hypnos` (`max=4`, worker weight `4`).** | Explicit `1.0x` overrides in `sase_hypnos.yml` + `sase doctor` warning whenever a configured level's resolved budget is `< worker.weight` while `> 0`. |
| 6 | **LSP on `hypnos` missing level descriptions** when editing recipes targeting `athena`/`apollo`. | Keep all level/profile definitions & descriptions in shared `sase.yml`; overlays override only machine capacities. |
| 7 | **Urgency dropped on planner → coder / swarm / epic / recovery.** | Reuse the exact 8 propagation paths and test harness established by `sase-2a0`. |
| 8 | **Broken config or corrupt override file strands admission.** | Fail-open override store (auto-removes corrupt JSON, resumes schedule/default, mirroring `runner_limit_override.rs`); strict validation in `sase doctor` & launch-time directive validation. |

### Release-Blocking Tests
1. **Live profile flip wakes the right waiters in priority order:** Queue 3 workers (`U2`, `U3`, `U5`) under `Active` when `athena` has 24/32 occupied. Switch to `Inactive` (`U2=32`, `U3=28`, `U5=20`): `U2` and `U3` become eligible (admitting `U2` first by `p=8 < p=10`), while `U5` stays queued!
2. **Scheduled transition & DST boundary test (pure Rust):** Verify `America/New_York` schedule evaluation across normal days, midnight-crossing windows, spring-forward, fall-back, and `"until_next_change"` override expiry.
3. **`U0` all-roles & `U1`–`U5` worker-only + borrowed-role isolation:** Planner with `%u:0` gets `1.5x, p=1` for both planner and coder; planner with `%u:3` keeps normal machine limit for planner and borrowed `role_grant`, while its coder/epic phases use live `U3`.
4. **`Ctrl+R` master brake:** With `athena` throttled to `12` via `Ctrl+R`, `U2` (configured `28` or `-4`) never admits past `12` (or `8` with `-4`), while `U0` (`1.5x`) scales to `18`.
5. **All 8 propagation paths:** `%u:2` survives continuation, monitor, gate, question, swarm (`#research_swarm(plan=true)`), Bob task swarm, epic (`sase bead work -u 2`), nested epic, recovery, restart, and `w` edit.
6. **LSP & TUI snapshot parity:** `%u:` completion returns `0`–`5` with required descriptions in `sase-macro-lsp` and Prompt Composer; PNG snapshots cover TUI status-row pill (hidden on default, visible on `Inactive`/`Sleeping`/override), `,p` picker modal with live queue-impact preview, and `Queue:` field.

---

## 10. Recommended Solution & Phased Implementation Plan

Deliver as **one 4-phase epic** (all repos in lockstep where `sase-core` bindings change, with no feature flag needed since `%u`/`%urgency` and `urgency:` config are strictly additive):

### Phase 1 — Core Domain, Config, Directive & Live Admission (`sase-core` + `sase`)
- Implement `sase_core::urgency` (config schema & mandatory description validation, `-N`/`N`/`<M>x`/`A/B` capacity math, timezone-aware schedule evaluator, `urgency_profile_override.json` store, `%u`/`%urgency` parser).
- Bump `runner_capacity` wire schema to v9 and evaluate urgency atomically for all waiters inside `waiters.rs` (with `effective_limit` clamping for non-overcommit tiers and borrowed-role immunity).
- Wire `run_agent_wait_slots.py`, `capacity_publisher.py` transition wake-up, and all 8 propagation paths (sessions, swarms, epics + `sase bead work -u`, restarts, routines/chops, `sase-bob/standing_review.py`).
- Add `urgency` to `sase.schema.json` and `sase doctor`, plus glossary strands (`urgency-level.md`, `urgency-profile.md`) and `macros.md`.

### Phase 2 — CLI & LSP Completions (`sase-core` + `sase` + `sase-bob`)
- Implement `sase urgency [list|set|clear|show|explain]` with Rich tables, JSON output, shell completion, and immediate waiter wake-up + count feedback.
- Update `sase agent load` and `sase role list` to surface the active profile, default urgency, and `U<N>` waiter tags.
- Register `%u`/`%urgency` in `sase_core::editor`, materialize `urgency_catalog.json` in `macro_lsp.py`, and add LSP completion + hover in `sase_macro_lsp` (automatically lighting up Neovim, Obsidian, and Bob Mac Capture).

### Phase 3 — TUI Surfaces (`sase`)
- Status-row urgency profile pill beside `AgentLoadIndicator` (hidden on default `Active`, visible on non-default/override with click & hover tooltip).
- Urgency Profile Picker modal (`,p`) with live `U0`–`U5` delta table, live `"N queued workers would start now"` dry-run preview, and smart `"Until next scheduled change"` duration picker.
- Integrate into Launch Control (`,m`), Capacity Inspector (`,l` + `p`), Prompt Composer `%u:` completions, `WaitModal` (`w`), `ApproveOptionsModal`, `Queue:` field, non-default agent-row badge, `?` help modal, and surface-token file watching.

### Phase 4 — Chezmoi Rollout & Cutover (`chezmoi`)
- Add `urgency:` definitions to `sase.yml` and machine capacity overlays to `sase_athena.yml`, `sase_apollo.yml`, and `sase_hypnos.yml`.
- Remove `roles.worker.capacity: 0.75x` (`sase.yml`) and routine `wait_runners: 0.5x` (`sase_athena.yml`); retire or update `q0`–`q4` snipstop snippets.
- Deploy via `chezmoi update -a --force` across all three hosts and verify with `sase urgency list` and a live profile switch.

### Open Questions for Bryan (With Recommended Defaults)

| # | Question | Recommended Default |
|---|---|---|
| 1 | How should the **11:00 PM – 12:00 AM gap** between `Inactive (5PM–11PM)` and `Sleeping (12AM–6AM)` be closed? | `Inactive: 17:00–00:00`, `Sleeping: 00:00–06:00` (or `Sleeping: 23:00–06:00`). |
| 2 | For `athena` and `apollo` overlays, do you prefer **`-N` headroom reserves** (`-4, -8, -12, -16`, scales automatically if `tailnet-41` raises `athena`) or **fixed integers** (`28, 24, 20, 16`, capped by `Ctrl+R`)? | Support both in config; use **`-N` reserves** in `sase_athena.yml` and `sase_apollo.yml`. |
| 3 | Should **`U0`** keep `1.5x` as a bounded ceiling (and still respect active `%hold`s), or should it also bypass `%hold`s? | Keep `1.5x` ceiling + `all_roles: true` and respect `%hold`s. |
| 4 | On **`hypnos`** (`max_running_agents: 4`), confirm `U1`–`U5` at `1.0x` so priorities sort the queue without deadlocking weight-4 workers? | Yes (`1.0x` for `U1`–`U5`, `1.5x` for `U0`). |
| 5 | Do you want active urgency profile status surfaced in **`bob agents capacity` / Bob Mac Capture** and/or switchable via **Telegram** (`@athena urgency set sleeping`)? | Defer to a small follow-up after Phase 4 lands. |

---

## 11. Evidence & Repositories Inspected

- **`sase`** (`d88eac3e81`): `src/sase/axe/run_agent_wait_slots.py`, `run_agent_wait_slot_poll.py`, `run_agent_wait_slot_state.py`, `run_agent_wait_slot_candidate.py`, `capacity_publisher.py`, `chop_proposal_models.py`, `chop_proposal_planning.py`; `src/sase/core/time.py`, `runner_slots/_signal.py`, `_admission.py`, `_admission_capacity_records.py`, `_capacity_view.py`, `_capacity_file.py`, `_capacity_queue_lanes.py`; `src/sase/config/layers.py`, `_sources.py`, `_settings_runner.py`, `runner_limit_override.py`; `src/sase/ace/tui/widgets/agent_load_indicator.py`, `launch_context_bar.py`, `top_bar.py`, `alias_overrides_indicator.py`, `llm_override_indicator.py`, `prompt_panel/_agent_queue_field.py`, `_queue_role_lines.py`, `_directive_completion_candidates.py`; `src/sase/ace/tui/modals/models_panel.py`, `models_panel_runner_limit.py`, `models_panel_rows.py`, `capacity_inspector_modal.py`, `capacity_inspector_screen.py`, `wait_modal.py`, `approve_options_modal.py`; `src/sase/ace/tui/keymaps/mode_keymaps.py`; `src/sase/main/parser_role.py`, `parser_autonomy.py`, `parser_scheduler.py`, `parser_full_registrars.py`; `src/sase/scripts/sase_chop_refresh_docs.py`; `src/sase/default_config.yml`; `sase/memory/glossary/*`; linked plans `plan:202612/queue_role_kwarg.md`, `plan:202612/worker_role_requests.md`, and `research:202612/queue_role_kwarg/queue_role_kwarg__final.md`.
- **`sase-core`** (`b0090cb2` / `v0.50.0`): `crates/sase_core/src/queue_directive.rs`, `queue_roles.rs`, `runner_limit_override.rs`, `runner_capacity/role_weight.rs`, `waiters.rs`, `wire.rs`, `editor/directive/contract.rs`, `metadata.rs`, `candidate_lists.rs`, `editor/sase_block/`; `crates/sase_macro_lsp/src/server/completion.rs`, `catalogs.rs`; `crates/sase_gateway/src/capacity.rs`.
- **`sase-bob`**: `src/bob_sase/default_config.yml`, `sase_block.py`, `for_bead.py`, `standing_review.py`, `dispatch_tick.py`, `launch.py`, `prompt.py`, `claim.py`.
- **`bob-cli`**: `src/native/agents/capacity/model.rs`, `render.rs`; `src/native/config/agents.rs`; decisions `bob-reads-capacity-from-the-gateway`, `capacity-glance-shows-room`, `capacity-pacing-picks-at-capture`, `recipe-completion-has-one-contract`.
- **`sase-nvim`**: `lua/sase/complete.lua`, `lua/sase/lsp.lua`, `plugin/sase_yamlls.lua`.
- **`chezmoi`**: `home/dot_config/sase/sase.yml`, `sase_athena.yml`, `sase_apollo.yml`, `sase_hypnos.yml`, `home/.chezmoiignore`, `home/dot_config/snipstop/snippets.yml`.
