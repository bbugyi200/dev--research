# Capacity Pacing Across the Fleet (`%sase:auto`): Design Research & Critique

**Bead:** `dev-55` (`sase_bob.md#^capacity-pacing`) · **Date:** 2026-12-31 · **Researcher:** `gem`
**Repositories examined:** `bob-cli`, `bob-mac-capture`, `bob-plugins`, `sase`, `sase-core`, `sase-bob`, `chezmoi`

---

## 1. Executive Summary & Verdict

**Is capacity pacing a good idea?** **Yes — unequivocally.** The fleet already publishes live per-machine capacity from SASE (`GET /api/v1/capacity`), polls it into Bob's shared local cache, and routes tasks via single-owner `sase @<machine>` fences. Today, however, every `#agent` capture still requires manually glancing at menu-bar room numbers, mentally comparing heterogeneous limits (e.g., 32 capacity units on `athena` vs. 20 on `apollo`), mentally excluding `hypnos` (4 units on an 8 GB MacBook), and picking a machine key. Automating that choice through `%sase:auto` — with a one-keystroke `<backspace>` escape hatch back into the MACHINE menu — removes friction on the hottest keyboard path in Bob while naturally distributing load across servers. Even `bob-cli`'s own `decisions:capacity-glance-shows-room` explicitly anticipated this moment in its *Reopens when* clause: *"or bob starts choosing the machine itself."*

**Recommended approach:** Implement **capture-time resolution in `bob-cli`** backed by an additive **`queued_units` field from `sase` / `sase-core`**, a thin-client **two-stage `<backspace>` peel and live preview in `bob-mac-capture`**, and **zero changes to `sase-bob`'s dispatch loop or `bob-plugins` in v1**.

Why this design beats naive capture-time resolution *and* dispatch-time resolution:

1. **Zero race conditions and zero SPOF:** `bob capture` resolves `%sase:auto` to a concrete ` ```sase @<machine> ` fence at commit time. Every task in the vault still has one unambiguous owner (`decisions:machine-owns-agent-request`), `sase-bob` stays untouched, and if the default writer (`athena`) is down, `%sase:auto` routes straight to `apollo` with no broker bottleneck.
2. **Weighted queue awareness without breaking the Bob/SASE boundary:** SASE already tracks per-waiter `requested_weight` (4 units for coders/phases/landers vs. 1 unit for planners/researchers) and waiter blocker tones. Exposing an additive `queued_units` field on `GET /api/v1/capacity` (`schema_version` stays `1`) lets Bob compute **effective available capacity percentage** smoothly across under-loaded, full, and queued machines, with a graceful fallback to `queued` count for older gateways.
3. **Solves the 30–120s feedback-lag thundering herd:** Because a newly captured `#agent` task takes ~30–120 seconds (vault sync + settle + claim + admission + 15 s publisher + 20 s cache) to show up in remote gateway counts, naive capture-time selection dumps bulk captures and rapid back-to-back captures onto one machine. Combining **in-batch virtual deduction** with a tiny host-local **pending-assignment shadow ledger** (`pacing_pending.json`, 90 s TTL, armed tasks only) spreads bursts proportionally across machines immediately.
4. **Fail-open reliability:** Offline or stale capacity readings never block capture; `%sase:auto` falls back deterministically to `agents.writer` (if eligible, else the first eligible machine) with a clear warning, and **never** selects an excluded machine (`hypnos`).
5. **Ergonomic and visual polish:** `%o:a` and `%sa` expand to `%sase:auto ` (caret in the recipe payload, `sase-macro-lsp` immediately live), live preview shows `auto → ● apollo · 80% free`, a single `<backspace>` deletes `"auto "` (leaving `%sase:|` cleanly with the MACHINE menu open), a second `<backspace>` reverts the recipe lead/shortcut as before, and `bob agents capacity` marks the live winner (`★ auto`) and excluded hosts (`manual`).

---

## 2. Current Architecture (Verified Codebase Ground Truth)

Exploring `bob-cli`, `bob-mac-capture`, `bob-plugins`, `sase`, `sase-core`, `sase-bob`, and `chezmoi` reveals a tightly layered system governed by explicit ADRs:

| Layer | Owning Repo(s) | Current Mechanism & Key Governing Decisions |
|---|---|---|
| **Capacity publication** | `sase` (`src/sase/axe/capacity_publisher.py`, `src/sase/core/runner_slots/_capacity_file.py`) | Every 15 s, SASE's scheduler writes `<sase_home>/machine_capacity.json` (`schema_version: 1`) with `computed_at`, `state` (`ok`/`tight`/`full`/`over`/`blocked`/`unknown`), `used`, `limit`, `free`, `room`, `queued` (waiter count, not weight), `summary`, and `warnings`. SASE alone defines capacity (`decisions:bob-reads-capacity-from-the-gateway`). |
| **Gateway serving** | `sase-core` (`crates/sase_gateway/src/capacity.rs`, `routes/capacity_handlers.rs`) | `GET /api/v1/capacity` reads `machine_capacity.json` without spawning Python, converts `computed_at` into `age_seconds` using its own clock, and authenticates via loopback `Tailscale-User-Login` (`mobile_gateway.capacity_logins`). |
| **Capacity polling & cache** | `bob-cli` (`src/native/agents/capacity/{mod,model,fetch,cache,render}.rs`) | `bob agents capacity` polls all `agents.machines[].gateway_url` in parallel via `curl` (2 s timeout) into `$XDG_STATE_HOME/bob-cli/agents/capacity.json` (`CACHE_FRESH_SECS = 20`, single-flight `capacity.lock`, `STALE_AFTER_SECS = 180`). `bob-mac-capture`'s `MachineCapacityStore` refreshes every 60 s and on panel show/wake/unlock/menu open. |
| **Machine ownership** | `bob-cli` (`src/native/config/agents.rs`, `src/native/agents/ownership.rs`, `src/native/sase_opener.rs`) | `agents.machines` lists configured rows (`name`, `hosts`, `label`, `color`, `key`, `gateway_url`); `agents.writer` is the default owner (`athena`). A task's direct fence opener names its owner (` ```sase @apollo `); unknown names fall back to `agents.writer` so only one host writes refusals (`decisions:machine-owns-agent-request`, `decisions:machine-is-known-by-its-row`). |
| **Capture grammar & expansion** | `bob-cli` (`capture_language/sase_block.rs`, `sase_expand.rs`, `capture_rewrite.rs`, `capture_complete/machines.rs`, `auto_apply.rs`, `GRAMMAR_REVISION = 68`) | `%sa` (via `bob capture-rewrite`) and `%o:a` (via `bob capture-complete` `auto_apply.lead`) both prove the site via `prove_sase_directive_expansion()`. When `agents.machines` has `>= 2` rows, both stop at `\n  %sase:` (caret at `:`) to open the `sase_machine` MACHINE menu (`cached` lock-free capacity headlines shown in `detail`). |
| **Capture Panel thin client** | `bob-mac-capture` (`SaseDirectiveExpansion.swift`, `CaptureTypeExpansion.swift`, `CapturePanelModel.swift`, `CapturePanelController.swift`, `SaseMachinePresentation.swift`) | `bob-cli` owns 100% of capture grammar (`decisions:mac-capture-is-a-thin-client`). The Mac app strictly validates both `expand_sase_directive` and `auto_apply.lead` (`CaptureExpansionLeadPlan.isValidInsertion` currently requires exact suffix `"%sase:"`), handles `<backspace>` peels in `.deleteBackward`, reconciles fast-typed `se:`/`se!`, and shows `runs on ● apollo` / `stays on ● apollo` in dry-run preview. |
| **Vault dispatch loop** | `sase-bob` (`intake.py`, `dispatch_tick.py`, `sase_block.py`, `docs/dispatch.md`) | Each machine runs `bob_dispatch` (60 s) and `bob_dispatch_lane` (2 s fs-triggered), claiming only tasks where `request.machine.owned == true`. Median tag-arrival-to-admission latency target is 90 s (`settle_seconds: 10` plus a full vault sync). Servers queue vault note edits via `notes.servers` (`decisions:servers-queue-note-writes`). |
| **Obsidian plugins** | `bob-plugins` (`bob-sase`, `bob-ledger-tools`, `bob-navigation-hotkeys`) | Reads `agents.machines` directly from `~/.config/bob/config.yml` (ignoring unknown keys on `agents:` and machine rows), renders `@machine` pills on fences/chips, and shows room on the Task Card Agent Stage (`decisions:capacity-stays-out-of-the-footer`). |
| **Fleet config** | `chezmoi` (`home/dot_config/bob/config.yml`, `home/dot_config/sase/sase*.yml`) | `sase.yml` defines `queue.role_weights: { coder: 4, epic_phase: 4, epic_land: 4 }` (planners/researchers = 1). Machine limits: `athena = 32`, `apollo = 20`, `hypnos = 4`. All three run `bob_dispatch` with `allow_public: true` and shared auto-cloned `projects:`. |

---

## 3. Critique of the Plan & Core Architectural Trade-Offs

### 3.1 Capture-Time vs. Dispatch-Time Resolution

The single highest-leverage architectural decision is **when** `auto` turns into a concrete `@<machine>`:

| Dimension | Option A: Capture-Time Resolution in `bob capture` *(Recommended)* | Option B: Dispatch-Time Broker (`sase @auto` in vault, `agents.writer` assigns) | Option C: Leaderless Dispatch-Time Election |
|---|---|---|---|
| **Single-owner invariant (`decisions:machine-owns-agent-request`)** | **Preserved 100%.** Vault always holds a concrete `sase @<machine>`. | Broken for `@auto` tasks until broker rewrites the fence. | **Violated.** Multiple hosts inspect/claim concurrently → duplicate beads & conflicts. |
| **High availability if `athena` is down** | **Full HA.** Mac Capture polls all eligible gateways directly; dead `athena` is skipped and `apollo` is chosen immediately. | **Single point of failure.** If `athena` (`agents.writer`) is down, every `@auto` task stalls even while `apollo` is idle. | Complex consensus needed. |
| **Dispatch start latency** | **Zero added latency** (stays within 90 s median target). | **Adds 1–3 minutes** on off-writer picks: `athena` queues a note edit via `notes.servers` → Mac drains queue & pushes → `apollo` pulls → `apollo` settles 10 s + sync. | Unpredictable. |
| **Dry-run preview clarity** | **Live concrete preview:** `auto → ● apollo · 80% free` before pressing Return. | Opaque (`auto`); user does not know where it landed until minutes later. | Opaque. |
| **Deferred tasks (`starts after` / un-armed drafts)** | **Main trade-off:** freezes machine at capture time, not at later wake/arm time. | Fresh capacity at actual launch time. | Fresh capacity at launch time. |
| **Multi-repo blast radius** | **Minimal:** `bob-cli` + `bob-mac-capture` (+ optional 5-line `sase`/`sase-core` additive field). `sase-bob` & `bob-plugins` unchanged. | **Huge:** `bob-cli` (opener, ownership, requests schema bump, note-queue op) + `sase-bob` (broker stage) + `bob-plugins` (3 plugins) + `bob-mac-capture`. | Huge + fragile. |

**Critique & Verdict:** **Option A (capture-time resolution)** is overwhelmingly superior for reliability, latency, availability, and simplicity, and matches Bryan's original note (*"select which `@<machine>` to add to the sase block"*).

Its two real limitations deserve honest acknowledgement:
1. **Un-armed drafts & `starts after` chains:** A task captured with `%sase:auto` without `%o:agent` (armed days later) or held behind `~^other|"starts after"` (launching hours later) gets assigned based on capacity at capture time. For `starts after` chains captured together in one draft, in-batch virtual deduction actually helps (spreading tasks across hosts), and if a task sits un-armed for days, re-pacing is one gesture (`@route+id %sase:auto` or Task Card `m`). If deferred-task drift ever becomes a real pain point later, `decisions:capacity-pacing-picks-at-capture` can name that exact reopen trigger.
2. **Capture-burst feedback lag:** Solved directly in Option A via shadow accounting (§3.2.4).

### 3.2 Selection Algorithm & Signals ("Think Hard About This")

Bryan asked whether we should consider queued agents and anything else beyond available capacity percentage. Working through real fleet numbers proves that **yes — raw `free / limit` alone fails in four concrete ways**, while several tempting extra signals should deliberately be kept *out*.

#### 3.2.1 Why Queued Work Must Be Included (And Why `queued_units` Beats Raw `queued` Count)

Consider Bryan's actual limits (`athena = 32`, `apollo = 20`, `coder = 4`, `planner/researcher = 1`):

- **Scenario 1 — Saturated fleet with unequal queues:**
  - `athena`: `used = 32 / 32` (`free = 0`, 0% free), `queued = 8` (8 waiters).
  - `apollo`: `used = 20 / 20` (`free = 0`, 0% free), `queued = 0`.
  - Naive `free / limit` sees `0% == 0%`, falls through to tie-breaking (`athena`), and piles a 9th waiter onto `athena` while `apollo` has an empty queue.
- **Scenario 2 — Partial free slots blocked by high-weight waiters (`free > 0` AND `queued > 0`):**
  - `athena`: `used = 29 / 32` (`free = 3`, **9.4% free**), **2 coders queued** (`2 × 4 = 8` units waiting because neither fits in 3 units).
  - `apollo`: `used = 19 / 20` (`free = 1`, **5.0% free**), **0 queued**.
  - Naive `free / limit` picks `athena` (`9.4% > 5.0%`) — directly behind 8 units of queued backlog — even though `apollo` has 0 queue and a live 1-unit slot!
- **Scenario 3 — Weighted vs. unweighted queue count:**
  - `sase/src/sase/core/runner_slots/_capacity_view.py` already computes `CapacityQueuedRow.requested_weight` and `tone` (`"capacity"`, `"ready"`, `"held"`, `"deferred"`, `"never_fits"`, `"other"`), yet `_capacity_file.py` currently collapses them to `"queued": len(resolved_view.queued)`.
  - Two queued coders (`8` units) are **4× heavier** than two queued planners (`2` units), and a `"held"` or `"never_fits"` waiter is not actively competing for admission.
  - **Clean fix:** Add one additive field to Contract A (`machine_capacity.json` and `sase_gateway`'s `GET /api/v1/capacity`, keeping `schema_version: 1`):
    ```python
    queued_units = sum(
        row.requested_weight
        for row in resolved_view.queued
        if row.tone in ("capacity", "ready", "deferred")
    )
    ```
    In `bob-cli`, use `queued_units` when present and fall back to `queued as f64` (1 unit per waiter) against older gateways.

#### 3.2.2 Effective Available Percentage + Immediate-Start Admission Tier

Define for each eligible, live, unblocked machine $m$ (with $\text{limit}_m > 0$):

$$\text{effective\_free}_m = (\text{limit}_m - \text{used}_m) - \text{queued\_units}_m - \text{shadow\_units}_m$$

$$\text{effective\_pct}_m = \frac{\text{effective\_free}_m}{\text{limit}_m}$$

Notice how clean $\text{effective\_pct}_m$ is:
- At `used = 0, queued = 0`: $+1.00$ (`100%` free).
- At `used = 16/32, queued = 0`: $+0.50$ (`50%` free).
- At `used = 32/32, queued_units = 4`: $-0.125$ (`-12.5%`, i.e., 12.5% over-subscribed).
- At `used = 20/20, queued_units = 4`: $-0.20$ (`-20.0%`, deeper relative backlog than `athena`!).

Now check **two crucial subtleties**:

1. **Immediate-start room tier (`effective_free >= 1.0`):**
   - Suppose `apollo` (`limit = 20`) has `used = 19.25` (`free = 0.75`, `room = 0`, **`3.75%` free** — a default agent will queue) while `athena` (`limit = 32`) has `used = 31.0` (`free = 1.0`, `room = 1`, **`3.125%` free** — a default agent starts *now*).
   - Raw percentage would choose `apollo`, forcing the agent to queue while `athena` has a whole free slot!
   - Placing `can_start_now = (effective_free >= 1.0 - 1e-6)` as a **higher tier** before comparing `effective_pct` guarantees we never voluntarily queue an agent when another paced machine can start a default agent immediately.

2. **Pre-placement vs. post-placement percentage (`effective_free / limit` vs. `(effective_free - 1) / limit`):**
   - Both converge to the same ~32:20 proportional split across idle/busy fleets, **but pre-placement wins on human explainability**.
   - Example: `athena` at `28.5/32` (**89.1% free**) vs. `apollo` at `18/20` (**90.0% free**). Post-placement computes `27.5/32 = 85.9%` vs. `17/20 = 85.0%` and picks `athena` even though `apollo` displays a higher free percentage (`90% > 89%`).
   - Pre-placement (`effective_pct`) ensures the number shown in the Capture Panel preview and `bob agents capacity` **always agrees with the winner**, while clean deterministic tie-breakers (`free` descending → `agents.writer` → `agents.machines` config order) send the first task on an equally empty fleet (`100% == 100%`) to `athena` (the larger primary server).

#### 3.2.3 Solving the 30–120s Feedback Lag (Shadow Accounting)

Look at the real end-to-end timing measured across the repos:
- SASE publishes `machine_capacity.json` every **15 s**.
- `bob agents capacity` serves its local cache for **20 s** (`CACHE_FRESH_SECS = 20`).
- Mac Capture polls every **60 s** (plus on panel open).
- A newly captured `#agent` task takes **~30–120 s** (median 90 s in `sase-bob/docs/dispatch.md`) to sync, settle (10 s + sync), draft, claim, and register in SASE's runner slots.

Without local shadow accounting, capturing 4 tasks in one bulk draft — or capturing 4 tasks 10 seconds apart — reads identical gateway numbers every time and piles **all 4 tasks onto one machine**.

**Solution: Two-layer shadow accounting inside `bob-cli`:**
1. **In-batch virtual deduction (dry-run AND commit):** When planning a multi-item bulk draft containing multiple `%sase:auto` items, each resolved armed item adds `+1.0` to `shadow_units[winner]` in memory before evaluating the next item in the draft. In live preview, Bryan immediately sees item 1 → `● apollo` and item 2 → `● athena`.
2. **Host-local pending shadow ledger (`$XDG_STATE_HOME/bob-cli/agents/pacing_pending.json`, mode `0600`):**
   - On **real `bob capture` commit** (never on `--dry-run`!), if an item resolved via `%sase:auto` **and** arms `#agent` (new `#agent` task, or `@route+id %o:agent %sase:auto`), append `{ machine, at, weight: 1.0, baseline_load }` (where `baseline_load = used + queued_units` at commit time, if live).
   - On read (lock-free, `< 0.2 ms`, pruned on write), sum `weight` for entries younger than **`PENDING_WINDOW_SECS = 90`** (matching `sase-bob`'s 90 s median start target).
   - **Self-cancelling refinement:** If a fresher gateway reading (`as_of > entry.at`) already shows `used + queued_units >= entry.baseline_load + entry.weight`, or after 90 s elapses, that entry expires — avoiding double-counting once SASE actually admits the agent!
   - Un-armed drafts (`%sase:auto #plan` without `#agent`) do **not** write to `pacing_pending.json`, since they will not start an agent yet.

*Worked walkthrough — 5 rapid captures on an idle fleet (`athena: 0/32`, `apollo: 0/20`, `hypnos: excluded`):*

| Capture | `athena` effective | `apollo` effective | Winner | Resulting Shadow Load |
|---|---|---|---|---|
| #1 (`t = 0s`) | `32/32 = 100.0%` | `20/20 = 100.0%` | **`athena`** *(tie → higher `free` / writer)* | `athena: +1` |
| #2 (`t = 8s`) | `31/32 = 96.9%` | `20/20 = 100.0%` | **`apollo`** | `athena: +1, apollo: +1` |
| #3 (`t = 16s`) | `31/32 = 96.9%` | `19/20 = 95.0%` | **`athena`** | `athena: +2, apollo: +1` |
| #4 (`t = 24s`) | `30/32 = 93.8%` | `19/20 = 95.0%` | **`apollo`** | `athena: +2, apollo: +2` |
| #5 (`t = 32s`) | `30/32 = 93.8%` | `18/20 = 90.0%` | **`athena`** | `athena: +3, apollo: +2` |

Result: **`athena, apollo, athena, apollo, athena`** — an exact 3:2 ≈ 32:20 proportional spread with zero thundering herd, even before a single remote gateway updates!

#### 3.2.4 Full Signal Audit (What Else Should — and Should Not — Be Considered?)

| Signal | Verdict | Reasoning |
|---|---|---|
| **Per-machine exclusion (`capacity_pacing: false`)** | **Include (hard filter)** | Keeps `hypnos` (8 GB MacBook) strictly manual; never chosen even on fallback. |
| **Gateway liveness & staleness (`status == live`, `< 180s`)** | **Include (hard filter)** | Dead/sleeping/rebooting servers are skipped automatically → built-in HA. |
| **Blocked state (`state == blocked` or `limit <= 0`)** | **Include (hard filter)** | Invalid SASE accounting or `max_running_agents = 0` cannot admit new agents. |
| **Active utilization (`used`, `limit`)** | **Include (core metric)** | `limit` already incorporates live TUI `Ctrl+R` runner overrides automatically! |
| **Weighted queue (`queued_units`, fallback `queued`)** | **Include (core metric)** | Prevents piling onto full machines or behind 4-unit queued coders. |
| **Burst shadow units (in-batch + 90 s local ledger)** | **Include (core metric)** | Eliminates thundering herd across the 30–120 s capture-to-admission lag. |
| **Immediate-start tier (`effective_free >= 1.0`)** | **Include (tier 1 vs 2)** | Prevents queueing on `0.75/20` (3.75%) when `1.0/32` (3.125%) can start now. |
| **OS CPU / RAM / disk metrics** | **Exclude in v1** | Violates `decisions:bob-reads-capacity-from-the-gateway` ("SASE decides what capacity means"); transient compiler spikes cause flapping. SASE's per-host `max_running_agents` already encodes hardware envelopes; if OS pressure should throttle a host, SASE should adjust `effective_limit` or `state` itself. |
| **LLM weekly usage (`usage-pacing`)** | **Exclude** | Orthogonal: all machines share the same LLM provider quotas. Usage pacing picks *which model*; capacity pacing picks *which machine*. |
| **Recipe weight parsing in `bob-cli` (`#plan` vs coder vs swarm)** | **Exclude** | Violates `decisions:task-owned-sase-blocks` ("`bob-cli` treats the payload as opaque UTF-8: it imports no SASE code"). Estimating `1.0` default unit keeps the clean Bob/SASE wall intact. |
| **Per-machine project/privacy matrix** | **Exclude in v1** | All paced servers share `projects:` auto-clone and `allow_public: true`. Document homogeneous dispatch authority among paced hosts as an explicit assumption; non-eligible machines opt out via `capacity_pacing: false`. |
| **2–5% hysteresis band** | **Exclude** | Would cause surprising UI contradictions (picking `athena` at 74% over `apollo` at 76%). Exact float tolerance (`1e-6`) + `free`/writer tie-breaking keeps display and choice 100% consistent. |

#### 3.2.5 Deterministic Fail-Open Fallback Ladder (Offline / Error Resilience)

Because `%o:a` and `%sa` will auto-insert `%sase:auto `, **refusing capture when Tailscale or gateways are unreachable would break offline capture**. Instead, use a strict fail-open ladder over the non-excluded (`eligible`) machines:

1. **Tier 1 — Live, unblocked, immediate room:** `eligible` machines with `status == Live`, `tone != Blocked`, `limit > 0`, and `effective_free >= 1.0`. Rank by `(effective_pct desc, free desc, is_writer desc, config_order asc)`.
2. **Tier 2 — Live, unblocked, would queue:** Same filter with `effective_free < 1.0`. Rank by `(effective_pct desc, free desc, is_writer desc, config_order asc)`.
3. **Tier 3 — No live unblocked reading (offline / stale / unreachable):** Never trust stale capacity counts (`decisions:capacity-glance-shows-room`). Pick `agents.writer` if it is eligible and not known-`Blocked`, else the first eligible non-`Blocked` machine in config order; emit a non-fatal capture warning (e.g., `capacity unavailable — routed to @athena (default)`).
4. **Tier 4 — Every eligible machine is `Blocked`:** Pick `agents.writer` if eligible, else first eligible machine; emit a clear capture warning (`all paced machines are blocked — routed to @athena`).
5. **Zero eligible machines:** Refuse `%sase:auto` with a clear configuration error (and never auto-expand to `%sase:auto `).

### 3.3 Subtle Codebase Edge Cases Discovered

Inspecting the actual code surfaced **seven subtle traps** that would bite a naive implementation:

1. **`auto` in `MachineMenu` breaks `athena`'s `'t'` accelerator!**
   - `bob-cli/src/native/capture_complete/machines.rs::own_letter()` gives each machine the first letter of its name that appears in *no other* machine's name (`athena` → `t`, `apollo` → `l`, `hypnos` → `y`).
   - Because `"auto"` contains `'t'`, naively adding `"auto"` to the same `own_letter` pool would silently steal `'t'` from `athena` and break muscle memory!
   - **Fix:** Compute `own_letter` strictly over configured `agents.machines`, place configured machines first in the MACHINE menu (default `athena` first so `<backspace>` then `⏎` picks `athena`), and append `auto` as a synthetic final row matched by prefix (`au`) or an unclaimed letter (e.g. `u`) that never collides with configured machines.
2. **`"auto"` must be reserved in `agents.machines` validation:**
   - `sase_opener::machine_slug("auto")` is currently valid. Reserve `"auto"` in `parse_machine_rows()` (both `name` and `hosts`) so a host can never shadow `%sase:auto`.
3. **`CaptureExpansionLeadPlan.isValidInsertion` in `bob-mac-capture` rejects `%sase:auto `:**
   - `Sources/CaptureCore/CaptureTypeExpansion.swift` (lines 273–307) hard-validates that `auto_apply.lead.insertion` ends in literally `"%sase:"`, and `SaseDirectiveExpansion.swift` (lines 234–267) hard-validates that `%sa` replacement ends in `"%sase:"` or `"%sase: "`.
   - Both must be updated together with a **`GRAMMAR_REVISION` bump (`68` → `69`)** so older Mac builds keep receiving `%sase:` cleanly or gate cleanly on `grammar >= 69`.
4. **Fast-typed `%sase!` reconciliation in `SaseDirectiveExpansion.swift`:**
   - Today, typing `%sase!` quickly after `%sa` triggers `SaseDirectiveExpansion.action(typed:)` which catches `"s"`, `"e"`, `"!"` and rewrites `se:` → `se!`.
   - When `%sa` expands to `%sase:auto `, `SaseDirectiveExpansion` must still track `markerSuffixStart` and reconcile `se!` by replacing `se:auto se!` → `se!`, so fast-typed `%sase!` continues to clear blocks seamlessly!
5. **`Shift-Return` creates a child fence ```` ```sase @auto ```` in capture drafts:**
   - `CapturePanelModel.saseShiftReturnEdit()` turns an inline `%sase:<machine> <payload>` tail into a multi-line child fence ```` ```sase @<machine> ````.
   - Therefore, capture's `resolve_set_machine()` must accept `auto` in **both** inline tails (`%sase:auto ...`) **and** capture child fences (` ```sase @auto `), resolving both to a concrete `sase @<winner>` on commit — while vault-level `ownership.rs` continues to recognize only concrete configured machines.
6. **Trailing space on `<backspace>` peel:**
   - Requirement 3 says *"delete the 'auto', leave the cursor after the ':', and trigger machine completion."*
   - Deleting only the 4 bytes `"auto"` from `"%sase:auto "` would leave `"%sase:| "` with a dangling trailing space after the cursor. Deleting all 5 bytes `"auto "` (or just `"auto"` when an older user-typed space was reused) leaves clean `"%sase:|"`, triggers `sase_machine` completion, and lets a **second `<backspace>`** cleanly invoke the existing `removeExpansionLead` / `SaseDirectiveExpansion.backspaceEdit`!
7. **Partial supersession of `decisions:capacity-glance-shows-room`:**
   - Clause 3 of `bob-cli`'s `decisions:capacity-glance-shows-room` states *"Room informs and never decides."* Under `bob-cli`'s ADR rules, this feature must record a new immutable decision (`decisions:capacity-pacing-picks-at-capture`) and mark `decisions:capacity-glance-shows-room` as partly superseded (for `%sase:auto` only; manual selection and menus remain strictly informational).

---

## 4. Explicit Summary of Proposed Requirement Adjustments

All adjustments below refine or extend the task brief and are called out explicitly for approval:

1. **Delete `"auto "` (5 bytes, including the expansion's trailing space) on first `<backspace>`, with a two-stage peel:**
   - *Brief said:* delete `"auto"`, leave cursor after `":"`, trigger machine completion.
   - *Adjustment:* Delete `"auto "` so no stray space trails `%sase:|`, open `sase_machine` completion, and preserve a **second `<backspace>`** to remove the `\n  %sase:` lead (after `%o:a`) or restore literal `%sa` (after `%sa`).
2. **Require `>= 2` eligible (non-excluded) machines for auto-expansion to activate:**
   - *Brief said:* expand to `%sase:auto ` iff capacity pacing is enabled.
   - *Adjustment:* Expand iff `agents.capacity_pacing: true` **and** at least 2 machines in `agents.machines` remain eligible (matching `MachinesPin::choices()`'s existing `>= 2` rule). If only 1 eligible machine exists, an explicitly typed `%sase:auto` still resolves to it; if 0 exist, `%sase:auto` refuses with a config error.
3. **Include weighted queue demand (`queued_units`) + immediate-start tier + 90 s burst shadow accounting:**
   - *Brief asked:* *"Should we consider the number of agents in the queue for each machine maybe? Should we consider anything else?"*
   - *Adjustment:* Rank live unblocked eligible machines by `(effective_free >= 1.0, effective_free / limit, free, is_writer, config_order)` where `effective_free = (limit - used) - queued_units - shadow_units`. Add additive `queued_units` in `sase`/`sase-core` (with `queued` fallback) and `pacing_pending.json` (90 s TTL, armed tasks only) + in-batch deduction in `bob-cli`.
4. **Fail-open offline fallback (never block capture; never pick excluded machines):**
   - *Adjustment:* When all eligible gateways are stale/unreachable/blocked, resolve to `agents.writer` (if eligible, else first eligible machine) with a visible warning rather than failing capture.
5. **Reserve `"auto"` in `agents.machines` and support ```` ```sase @auto ```` in capture child fences + `@route+id %sase:auto` re-pacing:**
   - *Adjustment:* Prevents name collisions, keeps Shift-Return multi-line recipes working, and lets `@route+id %sase:auto` re-pace an existing task's machine while keeping its recipe payload.
6. **Refuse `%sase:auto` with a dedicated diagnostic when `agents.capacity_pacing: false`:**
   - *Adjustment:* Give a clear actionable message (`capacity_pacing_disabled`) instead of the misleading `unknown_sase_machine` error.
7. **Record a `bob-cli` decision record partially superseding `decisions:capacity-glance-shows-room`:**
   - *Adjustment:* Required by `bob-cli`'s `decisions` web rules when Bob begins choosing a machine from capacity readings.

---

## 5. Detailed Recommended Design

### 5.1 Configuration Schema & Chezmoi Changes

All capacity-pacing configuration belongs in **`~/.config/bob/config.yml`** (`chezmoi/home/dot_config/bob/config.yml`), right beside `agents.writer`, `agents.machines`, and `agents.run_log`:

```yaml
agents:
  writer: athena
  # Let `%sase:auto` (and `%o:a` / `%sa` expansions) pick the eligible machine
  # with the most effective available capacity. Off when absent or false.
  # Older bob builds and bob-plugins ignore this key.
  capacity_pacing: true
  machines:
    - name: athena
      label: home server
      color: blue
      gateway_url: https://athena.example.ts.net
    - name: apollo
      label: rendezvous server
      color: orange
      gateway_url: https://apollo.example.ts.net
    - name: hypnos
      hosts: [mac, hypnos-local]
      label: MacBook
      color: green
      gateway_url: https://hypnos.example.ts.net
      capacity_pacing: false # never picked by %sase:auto; %sase:hypnos still works
  run_log: true
```

**Why row-level `capacity_pacing: false` beats a separate `exclude: [hypnos]` list:**

| Option | Pros | Cons |
|---|---|---|
| **Row-level `capacity_pacing: false` *(Recommended)*** | Co-located with every other machine attribute (`hosts`, `label`, `color`, `key`, `gateway_url`); cannot drift when a machine is renamed; mirrors `agents.capacity_pacing` verbatim; ignored safely by older `bob-cli` and `bob-plugins`. | Slightly distributed if a fleet grows to 10+ machines. |
| **Row-level `auto: false`** | Shorter key; evokes `%sase:auto`. | Slightly less self-explanatory next to `agents.capacity_pacing`. |
| **Block-level `agents.capacity_pacing: { enabled: true, exclude: [hypnos] }`** | All pacing settings in one block; easy room for future knobs. | Duplicates machine names across two places (must handle renames / `hosts` aliases). |

**Validation rules in `bob-cli/src/native/config/agents.rs`:**
- `agents.capacity_pacing`: optional boolean (default `false`); non-boolean yields `ConfigError::Invalid("agents.capacity_pacing in <path> must be true or false")` (matching `agents.run_log`).
- `agents.machines[].capacity_pacing`: optional boolean (default `true`); non-boolean puts `MachinesPin::Invalid(...)` (matching other row fields).
- Reserved name guard: reject `name == "auto"` and `"auto"` in `hosts` inside `parse_machine_rows()` with `MachinesPin::Invalid("agents.machines cannot use reserved name \"auto\"")`.
- Backward compatibility verified: `bob-plugins`'s JS validator (`taskSaseMachinesNormalize` in `bob-sase`, `bob-ledger-tools`, `bob-navigation-hotkeys`) and older `bob-cli` versions ignore unknown keys on both `agents:` and machine rows.

### 5.2 Capacity Contract & Selection Algorithm

#### Additive Contract A Extension (`sase` + `sase-core`)
- **`sase/src/sase/core/runner_slots/_capacity_file.py`:** Add `"queued_units": float(...)` equal to `sum(row.requested_weight for row in resolved_view.queued if row.tone in ("capacity", "ready", "deferred"))`. Keep `MACHINE_CAPACITY_SCHEMA_VERSION = 1`.
- **`sase-core/crates/sase_gateway/src/capacity.rs` & `wire.rs`:** Add `#[serde(default, skip_serializing_if = "Option::is_none")] pub queued_units: Option<Number>` to `MachineCapacityFile` and `MachineCapacityResponseWire`. Update gateway contract snapshots.
- **`bob-cli/src/native/agents/capacity/model.rs`:** Add `queued_units: Option<f64>` to `GatewayReading`, `GoodReading`, and `MachineCapacityRow`. Effective queued demand for pacing is `queued_units.unwrap_or_else(|| queued.unwrap_or(0) as f64)`.

#### Pure Selection Function (`bob-cli/src/native/agents/capacity/pace.rs`)
Keep selection a pure function over `(machines, report, writer, pending_shadows)` so unit tests cover every edge case deterministically:

```rust
pub(crate) struct PacedPick {
    pub(crate) machine: String,
    pub(crate) fallback: bool,
    pub(crate) reason: String,           // e.g. "80% free (16 of 20)" or "fallback · no live capacity"
    pub(crate) effective_pct: Option<f64>,
    pub(crate) warning: Option<String>,  // emitted only on fallback
}
```

**Scoring steps:**
1. Filter `machines` to `eligible = machines.iter().filter(|m| m.capacity_pacing)`. If empty, return `Err(NO_ELIGIBLE_MACHINES)`.
2. For each `m` in `eligible`, look up its projected `MachineCapacityRow` in `report`:
   - If `row.status == MachineStatus::Live && row.tone != Tone::Blocked && row.limit.is_some_and(|l| l > 0.0)`:
     - `limit = row.limit.unwrap()`
     - `used = row.used.unwrap_or(0.0)`
     - `queued_demand = row.queued_units.unwrap_or(row.queued.unwrap_or(0) as f64)`
     - `shadow = pending_shadows.units_for(&m.name)`
     - `effective_free = (limit - used) - queued_demand - shadow`
     - `effective_pct = effective_free / limit`
     - `can_start_now = effective_free >= 1.0 - 1e-6`
     - Add to `live_candidates`.
3. If `live_candidates` is non-empty, pick the maximum by lexicographic tuple:
   1. `can_start_now` (`true > false`)
   2. `effective_pct` (higher wins; within `1e-6` treated as tied)
   3. `effective_free` (higher absolute headroom wins exact percentage ties; within `1e-6` tied)
   4. `is_writer` (`m.name == writer` wins)
   5. `config_order` (earlier row in `agents.machines` wins)
4. Otherwise (fail-open fallback):
   - Prefer `eligible` machines whose row is not `Live + Blocked` (preferring `writer`, else config order).
   - If all `eligible` machines are `Live + Blocked`, pick `writer` if eligible else first `eligible`.
   - Set `fallback: true` and emit a clear warning naming the reason and chosen machine.

#### Freshness & Latency Discipline
- **`bob capture-complete` (`sase_machine` menu):** Lock-free read of `capacity.json` + `pacing_pending.json` only. Zero network, zero locks — strictly respects `decisions:capture-keystrokes-have-latency-budgets`.
- **`bob capture --dry-run` (live preview):** Lock-free read of `capacity.json` + `pacing_pending.json` + in-batch virtual deduction. Never triggers `curl` while typing.
- **`bob capture` (actual commit):** If any item uses `%sase:auto`, call `collect_capacity(&all_configured_machines, /*refresh=*/false)` once per invocation. In the common Mac Capture path (panel `.show` already refreshed), the `< 20s` cache hits in `< 1 ms`; from a cold CLI call, parallel `curl` completes in `<= 2 s`. Then resolve each `%sase:auto` item sequentially with in-batch virtual deduction, write concrete ` ```sase @<winner> ` fences, and after commit succeeds append armed `%sase:auto` items to `pacing_pending.json`.

### 5.3 Capture Grammar, Expansion & Two-Stage `<backspace>` State Machine

#### Grammar & Wire Changes (`GRAMMAR_REVISION = 69`, `feat(capture)!`)
1. **`SaseBlockSet` (`capture_language/sase_block.rs`):** Replace `machine: Option<String>` with:
   ```rust
   pub(crate) enum SaseMachineTarget {
       Named(String),
       Auto,
   }
   ```
   - When token is `"auto"` (case-insensitive) in `%sase:auto` or child fence ```` ```sase @auto ````:
     - If `agents.capacity_pacing` is `true` and `eligible >= 1`: set `machine = Some(SaseMachineTarget::Auto)` and strip `auto` + optional single space from the payload span.
     - If `agents.capacity_pacing` is `false`: set `machine_error = Some(("capacity_pacing_disabled", ...))`.
     - If `agents.capacity_pacing` is `true` and `eligible == 0`: set `machine_error = Some(("capacity_pacing_no_machines", ...))`.
   - Note: `is_machine_only_set()` accepts `SaseMachineTarget::Auto`, so `@route+id %sase:auto` re-paces an existing task's machine while preserving its stored payload!
2. **`bob capture-parse`:** Emit `sase_machine` span for `auto` with `hue: null` and additive `"auto": true` so clients paint it distinctly and keep `sase_block_payload` starting right after `%sase:auto ` (letting `sase-macro-lsp` activate immediately).
3. **`prove_sase_directive_expansion()` (`sase_expand.rs`) & `agent_lead()` (`capture_complete/machines.rs`):**
   - Let `paces_auto = options.capacity_pacing && options.machines.is_some_and(|p| p.eligible_pacing_count() >= 2)`.
   - When `paces_auto == true`:
     - `%sa` (`bob capture-rewrite`, `expand_sase_directive`) expands to `"{prefix}%sase:auto "` (reusing a trailing space if present) with caret after the space and `opens_machine_menu = false`.
     - `%o:a` (`bob capture-complete`, `auto_apply.lead`) emits `insertion: "{eol}{indent}%sase:auto "` with `cursor_after` after the space, `text: "%sase:auto"`, `peel_to_machine: { delete_start, delete_end, cursor_after }` (exact byte span of `"auto "` so the Mac client stays 100% thin — zero Swift string parsing!), and `requires: { existing_sase_block: "absent" }` preserved for existing targets.
     - Also emit `auto_peel` metadata on `expand_sase_directive` (or let `SaseDirectiveExpansion.swift` validate the exact `"%sase:auto "` replacement shape alongside `"%sase:"`).
   - When `paces_auto == false`: **100% identical to today's behavior** (`%sase:` opening the MACHINE menu).

#### Two-Stage `<backspace>` State Machine (`bob-mac-capture`)

Both `%o:a` and `%sa` converge on the **exact same user mental model**:

```text
Path A (%o:a):
  "Fix bug @dev %o:a"
    ── auto-expand ──►  "Fix bug @dev %o:agent\n  %sase:auto |"   [recipe ready; LSP active; hint: ⌫ pick machine]
    ── 1st <backspace> ──►  "Fix bug @dev %o:agent\n  %sase:|"    [MACHINE menu opens immediately! athena preselected]
    ── 2nd <backspace> ──►  "Fix bug @dev %o:agent|"              [removes \n  %sase: lead, same as today]
    ── 3rd <backspace> ──►  "Fix bug @dev %o:|"                   [peels %o:agent, same as today]

Path B (%sa):
  "Fix bug @dev %sa"
    ── auto-expand ──►  "Fix bug @dev\n  %sase:auto |"            [recipe ready; LSP active; hint: ⌫ pick machine]
    ── 1st <backspace> ──►  "Fix bug @dev\n  %sase:|"             [MACHINE menu opens immediately!]
    ── 2nd <backspace> ──►  "Fix bug @dev %sa|"                   [restores literal %sa, same as today]

Path C (Fast-typed %sase! after %sa):
  "Fix bug @dev %sa" → "\n  %sase:auto |" → user types "s", "e", "!"
    ── reconcile ──►  "Fix bug @dev\n  %sase!|"                   [clears block cleanly, no broken "%sase:auto se!"]
```

Implementation notes in `bob-mac-capture`:
- Gate `%sase:auto ` acceptance on `CaptureGrammarGate.supportsCapacityPacing(grammar)` (`grammar >= 69`).
- In `CapturePanelModel.swift`:
  - Add a clean `autoPacedPeel` stage on `CaptureExpansionLeadPlan` (for `%o:a`) and on `SaseDirectiveExpansion` (for `%sa`).
  - First `<backspace>` replaces `"auto "` with `""` in its own native undo group (`breakUndoCoalescing`), parks the caret right after `:`, transitions the arm to the stage-2 lead/expansion state (so a second `<backspace>` works immediately!), and calls `scheduleAnalysis(cursorUTF8Offset: colonUTF8, requestCompletion: true, trigger: .edit, debounceNanoseconds: 0)` + `awaitSaseMachineMenu(...)` so the MACHINE menu opens with zero debounce!
  - Any other edit or caret movement disarms the peel cleanly (identical to existing `typeLeadPeel` and `saseDirectiveExpansion`).
  - Undo (`⌘Z`) after 1st `<backspace>` cleanly restores `%sase:auto `.

#### MACHINE Menu (`capture_complete/machines.rs`)
- Order: default machine (`athena`) first, remaining configured machines in config order (`apollo`, `hypnos`), and — only when `paces_auto == true` — a trailing **`auto`** row:
  - Name: `auto`
  - Detail: `paced · → apollo · 80% free` (computed lock-free from `capacity.json` + `pacing_pending.json`, or `paced · automatic` if cache is absent/stale)
  - Accelerator: `own_letter` is computed over configured machines *only*; `auto` matches `a`/`au`/`auto` via prefix and gets an unclaimed letter (e.g. `u`) only if no configured machine uses it — never stealing `t` from `athena`!

### 5.4 Visual & Interactive Polish

Making the feature *feel* intuitive and beautiful across every surface:

1. **Editor token (`CaptureEditorPalette.swift`):** Paint `auto` in `%sase:auto ` with a calm, muted-accent / neutral pill tint (distinct from blue `athena`, orange `apollo`, green `hypnos`, and red unknown) so your eye immediately distinguishes "dynamic paced" from "pinned machine."
2. **Live Preview line (`SaseMachinePreviewLineView.swift`):**
   - Pinned machine: `runs on ● apollo` *(unchanged)*
   - Paced machine (live): **`auto → ● apollo`** `· 80% free` (with `apollo`'s real orange dot & ink!)
   - Paced machine (fallback): **`auto → ● athena`** `· fallback (no live capacity)` (muted/amber note)
   - Multi-item bulk preview shows each item's resolved target updating in real time — e.g., Item 1 `auto → ● apollo`, Item 2 `auto → ● athena`!
3. **Subtle discoverability hint:** Only while the untouched `"auto "` peel is armed after `%o:a` or `%sa`, show a quiet secondary hint chip in the Capture Panel status/footer strip: `⌫ pick machine`. It disappears on the first typed character of the recipe.
4. **CLI observability (`bob agents capacity`):**
   ```text
   ● athena  16 free   ████────  16 of 32 in use
   ● apollo  16 free   ██████──  4 of 20 in use · ★ auto
   ● hypnos   4 free   ████████  0 of 4 in use · manual
   ```
   And `bob agents capacity -f json` gains purely additive fields (`schema_version` stays `1`):
   - Per machine: `"capacity_pacing": true | false`, `"queued_units": 0.0` (when reported), `"effective_free_pct": 0.80` (when live & unblocked).
   - Top-level (when `agents.capacity_pacing: true`): `"pacing": { "enabled": true, "selected": "apollo", "fallback": false, "reason": "80% free (16 of 20)" }`.

### 5.5 Proposed Glossary Entry (`Capacity Pacing`) & Governing Decision

**Location:** `bob-cli` (`sase/memory/glossary/capacity-pacing.md`), cross-linked from `glossary:agent-machine` and `glossary:sase-block`. *(SASE's own glossary has `Usage Window` and does not own `%sase:auto`; `sase-bob` has no `sase/memory/` directory.)*

#### Draft Glossary Strand (`bob-cli: sase/memory/glossary/capacity-pacing.md`)

> # Capacity Pacing
>
> aka auto machine, paced machine, `%sase:auto`
>
> Automatic capture-time selection of an [[agent-machine]] for a task's [[sase-block]],
> written in [[capture]] as `%sase:auto` (or ```` ```sase @auto ```` in a capture child
> fence) and resolved to a concrete `sase @<machine>` opener when `bob capture` writes
> the task. Only one configured machine ever owns the resulting task in the vault
> ([[decisions:machine-owns-agent-request]]), so dispatch loops never race over a paced
> request.
>
> Capacity pacing is gated on `agents.capacity_pacing: true` in `~/.config/bob/config.yml`
> and needs at least two eligible machines. Individual rows in `agents.machines` opt out
> with `capacity_pacing: false` (for example a laptop that runs work only when addressed
> explicitly) and are never chosen by `%sase:auto`, even on fallback. Bob ranks eligible,
> live, unblocked machines using each host's gateway capacity reading
> ([[decisions:bob-reads-capacity-from-the-gateway]]): it prefers machines with immediate
> room for a default agent over ones where work would queue, then chooses the highest
> effective available capacity percentage — counting occupied units, queued capacity
> demand, and recent local paced captures that have not yet appeared in remote readings.
> If no eligible machine has a live unblocked reading, capture fails open to
> `agents.writer` (if eligible, else the first eligible machine) with a warning rather
> than blocking capture.
>
> In the [[capture-panel]], when capacity pacing is active, `%o:a` and `%sa` expand to
> `%sase:auto ` with the caret ready for recipe text; pressing Backspace immediately
> removes `auto `, parks the caret after `:`, and opens the MACHINE menu to pick a
> specific host.
>
> Not SASE's usage pacing (which paces weekly LLM provider allowances across model sizes
> at agent start rather than host compute across machines at capture), not explicit
> `%sase:<machine>` routing, and not SASE's `%dispatch` directive.

#### Companion Decision Record (`bob-cli: sase/memory/decisions/capacity-pacing-picks-at-capture.md`)
Records:
- **Claim:** `%sase:auto` resolves at capture time using `bob agents capacity` (live unblocked eligible machines, immediate-room tier, highest effective available percentage including `queued_units` and 90 s local burst shadow accounting, fail-open fallback to eligible default) and writes concrete `sase @<machine>` fences.
- **Partly supersedes `decisions:capacity-glance-shows-room`:** Relaxes clause 3 (*"Room informs and never decides"*) specifically for `%sase:auto`; explicit machine picks, menus, and Task Card launches remain non-refusing and never reorder machines.
- **Reopens when:** Deferred tasks (`starts after` chains or long-lived un-armed drafts) routinely land on stale machines at launch time, or SASE exposes a fleet-wide broker that can claim without introducing a single point of failure or note-queue round-trip.

---

## 6. Recommended Rollout Order & Phase Plan

Because every contract addition is strictly additive or revision-gated, the rollout can land cleanly across four small, independently testable phases with zero downtime:

1. **Phase 1 — Additive `queued_units` in `sase-core` + `sase` *(optional but recommended first)*:**
   - `sase-core`: add optional `queued_units` to `MachineCapacityFile` and `MachineCapacityResponseWire`; update gateway contract snapshot; pass `sase tool run check`.
   - `sase`: publish `queued_units` (sum of `requested_weight` for `capacity`/`ready`/`deferred` waiters) in `_capacity_file.py`; bump `sase-core-revision.txt` if needed; pass checks.
2. **Phase 2 — Core Capacity Pacing in `bob-cli` (`GRAMMAR_REVISION = 69`, `feat(capture)!`):**
   - `config/agents.rs`: `agents.capacity_pacing`, `agents.machines[].capacity_pacing`, reserve `"auto"`.
   - `agents/capacity/`: parse optional `queued_units`, add `pace.rs` (pure selector + `pacing_pending.json` 90 s shadow ledger), update `bob agents capacity` text (`★ auto`, `manual`) and JSON.
   - `capture_language/` + `capture_parse.rs` + `capture_rewrite.rs` + `capture_complete/`: `SaseMachineTarget::Auto` (inline + child fence), `%sa` / `%o:a` expansion to `%sase:auto ` with peel metadata, `auto` trailing row in MACHINE menu (preserving `own_letter`!), `capacity_pacing_disabled` diagnostic.
   - `capture/plan.rs` + `batch.rs` + `output.rs`: dry-run cache-only + in-batch resolution with `machine_pacing` preview metadata; commit resolution with `collect_capacity(..., false)`, concrete `sase @<winner>` write, and `pacing_pending.json` recording for armed tasks.
   - Docs (`docs/agents.md`, `docs/capture.md`), `glossary:capacity-pacing`, `decisions:capacity-pacing-picks-at-capture`, and partial supersession notice on `decisions:capacity-glance-shows-room`.
   - Ships on the daily `bob-cli` release train.
3. **Phase 3 — Thin-Client UX in `bob-mac-capture`:**
   - Gate on `grammar >= 69`.
   - Update `SaseDirectiveExpansion.swift`, `CaptureTypeExpansion.swift`, `CapturePanelModel.swift`, and `CapturePanelController.swift` for `%sase:auto ` acceptance, two-stage `<backspace>` peel (`"auto "` → `%sase:|` + MACHINE menu; 2nd `<backspace>` reverts lead/shortcut), and `se!` reconciliation.
   - Update `CaptureEditorPalette.swift` (`auto` span styling), `SaseMachinePresentation.swift` / `SaseMachinePreviewLineView.swift` (`auto → ● apollo · 80% free` & fallback notice), and subtle `⌫ pick machine` hint while peel is armed.
   - Verify via `just portable-check` on Linux and `Scripts/macos-ci-check` / `--landed` on GitHub Actions (never build on `hypnos`).
4. **Phase 4 — Fleet Rollout in `chezmoi`:**
   - Once all machines have the updated `bob` (and Mac has the updated `Bob Mac Capture`), set `agents.capacity_pacing: true` and `capacity_pacing: false` on `hypnos` in `chezmoi/home/dot_config/bob/config.yml`, commit, and run `chezmoi update -a --force` across the fleet.

### Clean Future Extensions (Out of Scope for v1)
- **Obsidian Task Card Agent Stage (`bob-plugins`):** Add an `auto` option to `m` machine cycling that reads `bob agents capacity -f json`'s `pacing.selected` and writes the resolved `@<machine>` on Enter.
- **Google Keep phone capture (`bob gkeep`):** Support `#@auto` (or optional default pacing for Keep agent notes) using the exact same `select_paced_machine()` function in `bob-cli`.
