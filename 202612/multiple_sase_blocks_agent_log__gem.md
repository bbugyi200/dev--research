# Multiple SASE Blocks for a Single Obsidian Task — Design & Architecture Study

- **Date:** 2026-12-28
- **Perspective:** Independent design study (`gem`)
- **Scope:** `bob-cli`, `sase-bob`, `bob-plugins`, and `sase`

---

## 1. Executive Summary

**Verdict: Yes — build sequential multi-run support anchored on Agent Card `d` moving each finished or aborted run into a new Zone 8 `🤖 **AGENT LOG**`.**

Today, Bob's one-active-run architecture (`decisions:task-owned-sase-blocks`) forces users who want a second, genuinely different agent or swarm pass on the same Obsidian task — for example, a `research` swarm followed by a `plan` run, a retry targeting a different project, or recovery from a failed epic — to either overwrite the task's headline link with `n` (losing Run 1's SASE recipe and leaving Run 1 disconnected) or duplicate the Obsidian task entirely.

The proposed workflow solves this cleanly **without breaking the 1:1 active-binding invariant** that makes Bob's dispatch ledger, live-mirror updates, and Obsidian Agent Card reliable:

1. **At most one run is live on a task at any instant** (owning the headline `#agent` tag, headline agent-note wikilink, and Zone 4 ```` ```sase ```` fence).
2. **Pressing `d` on the Agent Card atomically retires the current run** in `bob-cli`: it removes `#agent` and the headline link, moves the Zone 4 SASE block and a frozen, high-signal run summary (verdict, agent note link, verify line, clickable evidence links, and nested foldable recipe) to a new newest-first entry under Zone 8 `🤖 **AGENT LOG**`, and marks the agent note `state: dropped`.
3. **The server bridge (`sase-bob`) follows `d` with a real SASE force-cancel** (`bead_event_origin("bridge")`, `force=True`, `stop_bead_agents()`), which safely leaves already-`done` beads untouched while closing any still-open, failed, or in-flight bead `canceled` and stopping all associated agents and child phases.
4. **Starting Run 2 is effortless and cross-machine safe**: once `d` clears the headline link, Task Card `a` (Agent stage) automatically opens its SASE composer face for a fresh recipe; when the user re-adds `#agent`, `sase-bob` reads the prior run stem directly from the synced vault's `AGENT LOG` (`agent_log_stems`), admits the re-tag without hitting `retag_needs_link`, and links Run 2's new `bob` bead to Run 1's bead via SASE's `derives-from` relation (gated by a strict public/private visibility check).

No mandatory changes are required in `sase` core: SASE already recognizes `bridge` as a person-initiated cancel origin, sweeps open descendants and stops agents on force-cancel, and auto-expands one-hop `derives-from` neighbors into Run 2's launch prompt.

---

## 2. Critique of the Plan & Justified Requirement Adjustments

Overall, the plan in the task brief is **directionally excellent**: sequential runs avoid the state-explosion and UI clutter of parallel SASE blocks; reusing Agent Card `d` keeps the keyboard surface small; folding prior runs into a task-local log keeps the Obsidian task self-contained; and wiring `d` to bead cancellation closes a real operational hazard where failed or dropped runs leave SASE agents burning tokens in the background.

However, inspecting the four codebases and an anonymous aggregate audit of **215 real agent notes** reveals **six places where the initial requirements have internal tension, subtle edge cases, or a cleaner design choice**. Each justified adjustment is called out explicitly below.

### Adjustment 1: Allow `d` from *any* non-`accepted` state (not only returned runs), with a second-press guard on active runs

- **Original requirement:** *"To start, we should require that the user wait for the agent to return the task."* vs. *"This functionality should also be useful for failed/canceled runs, so make sure the `d` option properly cancels the associated bob task bead (which should trigger the killing of any agents associated with that bead)."*
- **Why adjust:** Those two bullets pull in opposite directions — and the second bullet describes the real operational need. In practice, a failed epic can leave child phases running or waiting while the parent agent note already shows `failed`, a run can hang in `running` or `unknown` (13 of 215 historical notes are `unknown`), or a user can cancel a bead directly in SASE (leaving the agent note `dropped` while the headline link and Zone 4 block are still stuck on the task!). Requiring a prior return blocks the exact recovery cases where `d` is most valuable.
- **Adjusted requirement:**
  - Enable `d` on **every state except `accepted`**: ended states (`review`, `review_thin`, `failed`, `declined`, `unknown`, plus already-`dropped` notes still linked on the task headline) drop on a **single keypress**; active/in-flight states (`running`, `needs_you`, `queued`, `held`, `claimed`) require a **second `d` confirmation press** inside the Agent Card footer (`Press d again to stop & drop · Esc to cancel`) to prevent accidental kills.
  - Because `sase-bob` still only launches one active run at a time, sequential execution is strictly preserved while allowing immediate, safe abort-and-restart when a run goes sideways.

### Adjustment 2: Write a static, inert copy at drop time — not a live projection

- **Original requirement:** *"a copy of (or a projection of?) the return summary left by the returning agent."*
- **Why adjust:** A static Markdown copy written atomically by `bob agents drop` beats a live Obsidian projection on every axis:
  1. **Technical blocker on live projection:** In Bob's agent note schema (`bob-cli/src/native/agents/note.rs`), `summary`, `verify`, and `evidence` (including host-resolved `open ↗` URLs) live in the Markdown *body*, not YAML frontmatter. Obsidian's `metadataCache` only caches frontmatter and headings — projecting summary and evidence live inside every task view would require async disk reads per log entry, directly violating Bob's landing-latency invariant (`decisions:walk-landings-take-half-a-second`).
  2. **Immutability:** Once a run is dropped into `AGENT LOG`, its verdict, summary, verify line, and evidence are historical facts (matching `decisions:task-log-entries-are-stamped-at-write`).
  3. **Markdown-first durability:** With plugins disabled, on mobile, in `rg`, or in git diffs, the task remains 100% readable without chasing links into `agents/YYYY/`.
- **Adjusted requirement:** Copy the frozen run facts statically into `🤖 **AGENT LOG**` at `d` time. If the run was aborted mid-flight (no return recorded yet), copy the best available status snapshot (`progress` / `reason` / `state`) and stamp it with `⊘ canceled` (or `✕ failed` / `? unknown`).

### Adjustment 3: Keep the frozen 12-state `AgentState` vocabulary (`dropped`), add contextual Agent Card labels, and suppress inline chips inside `AGENT LOG`

- **Original requirement:** Use `d` (drop) to move a completed or failed run into `AGENT LOG`.
- **Why adjust:** Setting `state: dropped` on a *successful* `review` run creates a subtle UX paper cut if rendered naively:
  - Calling `d` "Drop" on a healthy `review` run feels destructive when the user is actually logging a completed research pass before starting implementation.
  - Worse, Obsidian's inline Agent Chip decorator (`bob-plugins/plugins/bob-ledger-tools/src/271j-plugin-agent-chips.js`) decorates *any* wikilink pointing at `agents/YYYY/<stem>.md` with a live state pill. If left enabled inside `AGENT LOG`, a successful run's log line would display **`✓ done · ⊘ dropped`** right next to each other!
  - Adding a 13th `AgentState` (`logged` or `archived`) is tempting, but `AgentState` is a frozen 12-variant wire contract shared across `bob-cli`, `sase-bob`, `bob-plugins`, and tests; adding a 13th state forces synchronized rollouts across every parser and walk classifier for minimal benefit when the agent note already preserves `outcome` (`done` / `partial` / `declined`) and `host_outcome` in frontmatter.
- **Adjusted requirement:**
  1. Keep `state: dropped` on the agent note (preserving the 12-state wire contract and ensuring retired runs immediately leave the Agent Walk and `REVIEW` review group).
  2. Label the `d` action contextually in the Agent Card: **`d Log & clear`** on `review`/`review_thin`, **`d Drop to log`** on `failed`/`declined`/`unknown`, **`d Stop & drop`** on active states, and **`d Archive to log`** when the note is already `dropped` (e.g., canceled in SASE) but still on the headline.
  3. Record the **pre-drop verdict** (`✓ done`, `◑ partial`, `✕ failed`, `⊘ canceled`, `? unknown`) in the `AGENT LOG` line, and **suppress inline Agent Chip widgets** on `log-entry/agent` lines so the frozen verdict badge is the sole visual status inside the log.

### Adjustment 4: Clarify Task Card `a` (not `d`) for adding the next SASE block, and reconcile `n` ("Run again") and `r` ("Request changes")

- **Original requirement:** *"From there, the user should be able to add a new SASE block (using the `d` option in Obsidian's agent card, for example) and add the `#agent` tag when they are ready to trigger a new agent/swarm launch."*
- **Why adjust:** The parenthetical "`d` option in Obsidian's agent card" refers to the older Task Card `d` (Delegate) shortcut, which was consolidated into **Task Card `a` (Agent stage)** (`decisions:task-card-agent-stage`). Today, `a` is already context-aware: when a task has a bound headline link, `a` opens the run-inspector face; once `d` clears the headline link, `a` **automatically opens the SASE block composer face**! Meanwhile, Task Card already has a separate `n` ("Run again") action on ended runs (`bob-navigation-hotkeys/src/355c-picker-task-card-agent-runs.js`) that currently overwrites the headline link without archiving Run 1's SASE block or summary — and omits `unknown` from `TASK_AGENT_OVER_STATES`.
- **Adjusted requirement:**
  - Document the canonical two-step loop as: Agent Card **`d`** (retire & log Run 1) → Task Card **`a`** (compose Run 2's SASE block) → add `#agent` when ready.
  - Route Task Card **`n` ("Run again")** through the same `bob agents drop` archive step before opening the composer (and include `unknown` in `TASK_AGENT_OVER_STATES`), so there is no longer a backdoor that silently loses Run 1's recipe or summary.
  - Keep Agent Card **`r` ("Request changes / redo")** as the fast-path same-project feedback loop; in a follow-up phase, extend `claim_task` to also append the superseded run to `AGENT LOG` so *every* multi-run task has one unified history.

### Adjustment 5: Include `Verify` ("Check it") alongside `Summary`, plus conditional exception fields

- **Original requirement:** *"Think hard about what other information about an agent's/swarm's run we should leave in this agent log entry (the goal is to make it unlikely that the user needs to navigate to that agent note again, without cluttering the task too much)."*
- **Why adjust:** Across 215 historical agent notes inspected read-only:
  - `summary` is present on 168/168 returned notes (median **103 chars**, p90 **141**, cap 160).
  - `verify` ("Check it" — exact commands/paths/PRs to verify the result) is also present on 168/168 returned notes (median **147 chars**, p90 **198**, cap 240) and is the #1 piece of actionable information a user opens an agent note to read after scanning the summary.
  - `evidence` appears on 146/215 notes (296 items total, ~2.0 items per note; 65% carry host-resolved clickable HTTPS `open ↗` URLs).
  - User-authored `## Notes` inside agent notes occurred on only **1 of 215 notes (0.5%)** — confirming that users almost never want to live inside agent notes.
- **Adjusted requirement:** Always include the compact metadata header (`verdict`, `link`, `project`, `mode`, `model`, `duration`), `Summary`, `Verify` (when present), `Evidence` (preserving host-resolved `open ↗` links), and the nested foldable `Recipe`; conditionally include `Progress` / `Reason` (on failed/canceled runs), `For bead` (when attached to a separate epic/target bead), and `Missed edits` (only when `task_changes_missed` is non-empty).

### Adjustment 6: Resolve prior bead lineage from the synced vault (`agent_log_stems`) with cross-project support and a mandatory public/private visibility gate

- **Original requirement:** *"Make sure that the new bob task bead we create links to the bob task bead associated with the previous run for that Obsidian task."*
- **Why adjust:** Three hidden cross-system bugs would break a naive implementation:
  1. **Cross-machine blindness:** `sase-bob`'s SQLite dispatch ledger is strictly local to each server host. If Run 1 ran on `host-a` and Run 2 targets `host-b`, `host-b`'s ledger has zero record of Run 1. Only the **synced vault** (`AGENT LOG` entries + `agents/YYYY/<stem>.md` frontmatter) is shared across every machine.
  2. **Cross-project refusal:** In `sase-bob/src/bob_sase/sase_api.py`, `_verify_derives_from_target()` calls `project.show()` on Run 2's store, which fails whenever Run 1 lived in a different SASE project (e.g., Run 1 researched in `+api`, Run 2 implements in `+web`).
  3. **Public/private leakage hazard:** If Run 1 ran in a **private** project store and Run 2 targets a **public** project store, writing Run 1's bead ID into Run 2's public `derives-from` link leaks a private identifier into a public git repo!
- **Adjusted requirement:**
  - Expose `agent_log_stems` (newest-first) on `bob agents requests --json`.
  - Resolve `prior_bead_id` from `agent_log_stems[0]`'s agent note frontmatter (`bead:` and `visibility:`), falling back to the local ledger only when no Agent Log entry exists.
  - Use SASE's **`derives-from`** relation (which is in `LAUNCH_NEIGHBORHOOD_RELATIONS` and automatically surfaces Run 1 in Run 2's one-hop launch prompt, unlike `related`).
  - Match `_ensure_bob_link()`'s cross-project pattern (verify with `project.show()` when same-project; write outbound `derives-from` directly on Run 2's store when cross-project).
  - **Enforce the visibility gate** (matching `linked_tasks.py`'s `_may_show`): write `derives-from` only when Run 2's destination is `private` OR Run 1's agent note declares `visibility: public`.

---

## 3. Visual, Interaction & Markdown Design of the Agent Log

### 3.1 How `d` Reshapes the Task Block

Bob tasks follow a strict, closed eight-zone anatomy (`decisions:task-block-anatomy`): Headline → Subtasks / Reqs → Zone 4 (`sase` block) → Zones 5–7 (notes, links, drawers) → Zone 8 (managed logs). Because `bob-cli` and `bob-plugins` already restrict active task-owned SASE blocks to **depth-1 direct-child fences**, nesting Run 1's ```` ```sase ```` fence inside a Zone 8 `🤖 **AGENT LOG**` entry makes it inert automatically — excluded from `SaseBlock`, live `bob_task` snapshots, `task_todos`, and `bob-sase` recipe cards/LSP.

```mermaid
---
title: "How does pressing d reshape a task block?"
accTitle: "Task block anatomy before and after drop"
accDescr: "Before drop, Run 1 owns the headline link, #agent tag, and Zone 4 sase fence. Pressing d clears the headline and Zone 4 and combines existing Zone 8 logs with a new AGENT LOG entry holding Run 1's verdict, links, and nested fence."
config:
  layout: dagre
  flowchart:
    rankSpacing: 40
    nodeSpacing: 22
    wrappingWidth: 230
    subGraphTitleMargin:
      top: 6
      bottom: 14
---
flowchart LR
  subgraph BEFORE["Before d: Run 1 bound"]
    B1["`**Headline**<br/>#agent + agent link`"]
    B2["`**Zone 4: SASE block**<br/>Active Run 1 fence`"]
    B4["`**Zone 8: Logs**<br/>Work, Schedule, Rotten`"]
  end

  subgraph AFTER["After d: Ready for Run 2"]
    A1["`**Headline**<br/>Tag and link cleared`"]
    A2["`**Zone 4: Open**<br/>Add Run 2 via Card a`"]
    A4["`**Zone 8: Logs + AGENT LOG**<br/>Run 1 verdict, links, nested fence`"]
  end

  B1 -->|"clears tag<br/>and link"| A1
  B2 -.->|"empties<br/>Zone 4"| A2
  B2 ==>|"moves fence<br/>and verdict"| A4
  B4 -->|"kept with<br/>new log"| A4

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3

  class B1,B2 focus
  class A1,A2,A4 outcome
  class A4 proposed
  class B4 muted
  style BEFORE fill:none,stroke:#3B78C2
  style AFTER fill:none,stroke:#2E7D4F
```

*Figure 1: Pressing `d` strips the active `#agent` tag and headline link, leaves Zone 4 open for Run 2 (and Zones 5–7 untouched), and combines existing Zone 8 logs with a new `AGENT LOG` entry holding Run 1's frozen verdict, links, and nested `sase` fence.*

### 3.2 Canonical Markdown Format (Three-Level Folding)

The key aesthetic challenge is **density without clutter**: a task with three prior runs should stay scannable in one glance when folded, answer 95% of questions without leaving the task note when a single run is expanded, and still preserve the exact SASE recipe verbatim for copy-paste or tweaking.

Using standard indented Markdown bullets gives **three natural Obsidian fold levels** with zero custom syntax:
- **Level 1 (Log folded):** One quiet eyebrow line: `🤖 **AGENT LOG**` (rendered by Task Anatomy Marks with a monochrome robot glyph and collapsed count badge `AGENT LOG · 2`).
- **Level 2 (Log open, entries folded):** One compact scan line per run, newest-first: timestamp, verdict badge, clickable agent note link, project, mode, model, and wall duration.
- **Level 3 (Entry open, Recipe folded by default):** `Summary`, `Verify`, `Evidence` (inline for 1 item, nested bullets for ≥ 2 items), conditional diagnostic lines only when relevant, and a `- **Recipe:**` bullet wrapping the exact dynamic-backtick ```` ```sase ```` fence so even long multi-line prompts fold to a single line!

````markdown
- [/] Redesign cache eviction policy #task ^redesign-cache
	```sase
	+api #plan
	Implement the LRU-K eviction design chosen in the research pass.
	```
	- **Notes**
		- Keep memory overhead under 64 MB per worker.
	- 🛠️ **WORK LOG**
		- *2026-12-27 16:10* — Benchmarked current LRU hit ratio on staging traces.
	- 🤖 **AGENT LOG**
		- *2026-12-28 11:42* — ✕ failed · [[agents/2026/api-48c|api-48c]] · +api · plan · pro · 1h 18m
			- **Reason:** Epic phase `api-48c.2` failed lint verification; dropped and canceled.
			- **Progress:** 2/4 phases landed before failure (`api-48c.1`, `api-48c.2`)
			- **Evidence:** [PR #412](https://example.com/org/api/pull/412) · `file:explicit:91a4c` ([open ↗](https://example.com/artifacts/91a4c))
			- **Recipe:**
				```sase
				+api #plan
				Implement LRU-K eviction with strict memory cap.
				```
		- *2026-12-27 19:05* — ✓ done · [[agents/2026/api-41a|api-41a]] · +api · research (swarm) · pro · 24m
			- **Summary:** Compared LRU-K, W-TinyLFU, and S3-FIFO on trace workload; recommended 2-queue LRU-K for deterministic tail latency.
			- **Verify:** Read `research:202612/cache_eviction_study.md` §5 and run `cargo test -p cache bench_replay`.
			- **Evidence:**
				- `research:202612/cache_eviction_study.md` · [open ↗](https://example.com/org/research/blob/main/202612/cache_eviction_study.md)
				- `commit:8f31d2a` · [open ↗](https://example.com/org/api/commit/8f31d2a)
			- **Recipe:**
				```sase
				+api #research
				Compare LRU-K, W-TinyLFU, and S3-FIFO against our memory budget.
				```
````

#### Format Invariants
1. **Timestamp:** Matches `decisions:task-log-entries-are-stamped-at-write` (`*YYYY-MM-DD HH:MM*` in local wall time at drop write, newest-first prepend).
2. **Entry Header Line:** Always fits on one crisp line (~85–110 chars):
   `*YYYY-MM-DD HH:MM* — <verdict> · [[agents/YYYY/<stem>|<stem>]] · <project> · <mode>[ · <model>][ · <duration>]`
   - Optional segments (`model`, `duration`, `project`) are omitted cleanly if unknown (never printing `null`, `—`, or empty separators).
   - `mode` appends `(swarm)` when the recipe/run used a swarm or planner-epic workflow (derived from frontmatter `mode:` + `for_bead:` / recipe tags if available).
   - `duration` formats `ended_at - launched_at` (or `now - launched_at` on active-abort) cleanly (`<1m`, `24m`, `1h 18m`, `2d 3h`).
3. **Verdict Glyphs (frozen from pre-drop state & `outcome`):**
   - `✓ done` — `review` / `review_thin` with `outcome: done` (or unset positive return)
   - `◑ partial` — `review` / `review_thin` with `outcome: partial`
   - `✕ declined` — `declined` (or `review` with `outcome: declined`)
   - `✕ failed` — `failed`
   - `⊘ canceled` — dropped from `running`, `needs_you`, `queued`, `held`, `claimed`, or already-`dropped` (SASE-side cancel)
   - `? unknown` — dropped from `unknown` (missing/stale heartbeat)
4. **Dynamic Backtick Fence:** When copying the Zone 4 SASE block under `- **Recipe:**`, compute `fence_len = max(3, longest_backtick_run_in_body + 1)` (matching `bob-cli/src/native/markdown/fences.rs`) so a SASE prompt containing nested code blocks never breaks the Markdown fence. If the task had no Zone 4 SASE block (e.g., a pure `#agent` run or `sase bob claim` bind), omit `- **Recipe:**` cleanly.
5. **Evidence Fidelity:** Copy the agent note's rendered `## Evidence` items verbatim (preserving `· [open ↗](https://...)` host-resolved links), collapsing a single item onto `- **Evidence:** <item>` and using nested bullets when ≥ 2 items exist. If `no_evidence` was explicitly recorded, omit the bullet rather than adding noise.

### 3.3 What to Include vs. Omit (Information Architecture)

| Field | Inclusion | Where | Rationale (215-Note Empirical Audit) |
|---|---|---|---|
| **Pre-drop verdict** (`✓ done`, `◑ partial`, `✕ failed`, `⊘ canceled`, `? unknown`) | Always | Header | Primary scannable outcome; preserves truth even though the agent note transitions to `state: dropped`. |
| **Agent note wikilink** (`[[agents/YYYY/stem\|stem]]`) | Always | Header | One-click escape hatch to full transcript/history, and the cross-machine anchor for `agent_log_stems`. |
| **Project & Mode** (`+api · plan`) | Always (when known) | Header | Distinguishes sequential phases at a glance (`+api · research` → `+api · plan` → `+web · direct`). |
| **Model & Duration** (`pro · 24m`) | Always (when known) | Header | High signal when deciding whether to retry with a stronger model or diagnose a hung run (~12 chars total). |
| **Summary** | Always (when present) | Sub-bullet | Median 103 chars (cap 160); answers "what happened?" immediately. |
| **Verify** ("Check it") | Always (when present) | Sub-bullet | Median 147 chars (cap 240); answers "how do I check it?" — eliminates the #1 reason to open the agent note. |
| **Evidence** (with `open ↗` URLs) | Always (when non-empty) | Inline (1) / Sub-list (≥ 2) | Present on 68% of notes (avg 2.0 items); 65% have clickable HTTPS links to PRs, commits, or reports. |
| **SASE Recipe** | Always (when Zone 4 fence existed) | `- **Recipe:**` nested fence | Core requirement; wrapping under a bullet lets Obsidian fold long prompts to 1 line. |
| **Reason / Progress** | Conditional (failed / canceled / declined / unknown / thin) | Sub-bullet | Explains *why* a run failed or stopped mid-flight (`reason:` + `progress:` frontmatter) without cluttering healthy `done` entries. |
| **For bead** (`for_bead:` + `for_bead_state:`) | Conditional (only when attached to another bead/epic) | Sub-bullet | Surfaces child epic or target-bead linkage when the run drove a separate epic. |
| **Missed task edits** (`task_changes_missed:`) | Conditional (only when non-empty) | Sub-bullet | Alerts the user before Run 2 that mid-run edits on the task were missed by Run 1. |
| **Host (`dispatch_host`), `request_id`, `external_ref`, `launched_at`/`ended_at` raw ISO, `origin`, `visibility`** | **Omit** | Stays in agent note | Machine/plumbing metadata rarely needed on the task; one click away via the agent note link. |
| **Full transcript / prompt body / bead notes** | **Omit** | Stays in SASE / agent note | Would bloat the task note and risk leaking non-task prose. |

### 3.4 Obsidian Visual Polish & Interaction Details (`bob-plugins`)

To make this feature genuinely **beautiful and intuitive** inside Obsidian:

1. **Matching Zone 8 Eyebrow & Stroke Glyph (`bob-ledger-tools`):**
   - Register `log-header/agent` and `log-entry/agent` in `264-plugin-task-anatomy-model.js` and `264-plugin-task-anatomy-marks.js`.
   - Add a crisp monochrome 16×16 stroke SVG glyph (`--bob-anatomy-glyph-agent`, matching the existing `bob-agent-glyph` robot silhouette) in `styles.css`, hiding the leading `🤖 ` emoji at rest when the cursor is off the line — visually unified with `WORK LOG`, `SCHEDULE LOG`, and `ROTTEN LOG`.
   - When folded, show a subtle right-aligned entry count (`AGENT LOG · 2`) using the same quiet eyebrow typography as sibling logs.
2. **Suppress Live Agent Chips Inside `AGENT LOG`:**
   - In `271j-plugin-agent-chips.js` (Live Preview CM6 plugin) and its Reading View counterpart, skip decorating agent wikilinks on lines classified as `log-entry/agent` (or within an `AGENT LOG` subtree).
   - Instead, style the `[[agents/YYYY/stem|stem]]` link as a subtle monospace pill/link next to the frozen verdict (`✓ done · api-41a`), eliminating the jarring `✓ done · ⊘ dropped` contradiction while keeping click-to-open and hover-preview intact.
3. **Contextual Agent Card `d` Action & Safe Active Confirmation:**
   - Update the Agent Card footer so `d` reflects intent cleanly:
     - `review` / `review_thin` → **`d Log & clear`** (1 press)
     - `failed` / `declined` / `unknown` → **`d Drop to log`** (1 press)
     - `dropped` (still linked on headline) → **`d Archive to log`** (1 press)
     - `running` / `needs_you` / `queued` / `held` / `claimed` → **`d Stop & drop`** (1st press arms inline confirmation: `Stop agents & move to Agent Log? [d] Confirm · [Esc] Cancel`; 2nd `d` executes).
4. **Flush Dirty Obsidian Editor Buffers Before `bob agents drop`:**
   - Today, `agentCardRunAction` spawns `bob agents drop` directly against disk without checking whether the active Obsidian editor has unsaved edits on the task note. Because `bob agents drop` will now rewrite **both** the task note and the agent note atomically, `bob-plugins` MUST flush/save any open dirty editor buffer for the target task note (via `app.workspace` / `MarkdownView.save()`) before invoking `bob agents drop`, preventing Obsidian's 2-second autosave timer from clobbering the newly written `AGENT LOG`!
5. **Seamless Flow Into Run 2 (Task Card `a`):**
   - Once `d` finishes and Obsidian reloads the updated task line (now free of `#agent` and the headline link), pressing **`a`** on the Task Card opens the **SASE Composer face** immediately, ready to pick a project, mode, and prompt for Run 2. When ready to launch, the user adds `#agent` (or toggles it directly from the composer).

### 3.5 Draft `bob-cli` Glossary Memory Strand (`sase/memory/glossary/agent-log.md`)

**Placement:** This strand belongs in **`bob-cli`'s `sase/memory/glossary/` web** (alongside `work-log.md`, `rotten-log.md`, `schedule-log.md`, `sase-block.md`, and `task-drawer.md`), not `sase`'s glossary (which holds zero Bob vault concepts).

````markdown
---
type: strand
title: Agent Log
summary: >-
  Task-local history of past agent and swarm runs stored as a Zone 8
  `🤖 **AGENT LOG**` child written when Agent Card `d` retires a run.
---

A task-local history of retired agent and swarm runs, stored as a `🤖 **AGENT LOG**`
direct child in Zone 8 (Logs) with newest-first entries
`*YYYY-MM-DD HH:MM* — <verdict> · [[agents/YYYY/<stem>|<stem>]] · <project> · <mode> [· <model>] [· <duration>]`.

When Agent Card `d` (or `bob agents drop`) retires a task's bound run, `bob-cli` writes
the entry and clears the task's active `#agent` tag, headline agent-note link, and Zone 4
[[sase-block]] in one atomic multi-file transaction, while marking the agent note
`state: dropped`. Each entry freezes a static copy of the run's pre-drop verdict
(`✓ done`, `◑ partial`, `✕ declined`, `✕ failed`, `⊘ canceled`, or `? unknown`), its
agent-note link, `Summary`, `Verify`, clickable `Evidence` links, conditional failure or
epic context (`Reason`, `Progress`, `For bead`, `Missed edits`), and the run's verbatim
`sase` fence nested under `- **Recipe:**` (individually foldable and inert because only
depth-1 fences are active [[sase-block]]s).

An Agent Log entry is excluded from the live `bob_task` mirror, `task_todos`, manual log
recall, and recurrence copies, and refuses task demotion (like the [[work-log]]); moving
or archiving the task still retargets `parent:` and `task:` on every agent note linked in
the log. Obsidian renders the header with a quiet stroke glyph and suppresses live Agent
Chip pills on log entries so the frozen verdict stays authoritative. On subsequent runs,
`bob agents requests` exposes `agent_log_stems` (newest-first) so `sase-bob` admits
re-tagging after `d` and links the new run's bead to the prior run's bead via
`derives-from` across machines and projects (subject to public/private visibility).
````

---

## 4. End-to-End Architecture & Cross-Repo Engineering Specification

### 4.1 Cross-Machine Drop, Force-Cancel, and Run 2 Lineage Flow

```mermaid
---
title: "How do drop, cancel, and Run 2 lineage coordinate?"
accTitle: "Cross-machine drop, bead cancel, and Run 2 lineage"
accDescr: "Sequence across Obsidian, bob-cli, sase-bob, and SASE showing atomic drop to AGENT LOG, bridge force-cancel stopping agents without overwriting done beads, and Run 2 linking derives-from via agent_log_stems."
config:
  sequence:
    actorMargin: 28
    messageMargin: 26
    boxMargin: 6
    width: 115
    mirrorActors: false
---
sequenceDiagram
  autonumber
  participant Obs as Obsidian
  participant Bob as bob-cli
  participant Bridge as sase-bob
  participant Sase as SASE

  Obs->>Bob: Flush note,<br/>run drop
  Bob-->>Obs: Write AGENT LOG<br/>+ state dropped
  Note over Obs,Bridge: Vault sync reaches host
  Bridge->>Sase: Force-cancel<br/>(origin=bridge)
  alt Closed done
    Sase-->>Bridge: Leave done
  else Open or canceled
    Sase-->>Bridge: Cancel +<br/>stop agents
  end
  Note over Obs,Bob: User adds Run 2 via<br/>Card a and agent tag
  Bridge->>Bob: Read requests<br/>+ log stems
  Bob-->>Bridge: Prior stem<br/>from AGENT LOG
  Bridge->>Sase: Draft Run 2<br/>derives-from Run 1
  Sase-->>Bridge: Launch Run 2<br/>with 1-hop context
```

*Figure 2: `bob-cli` commits the vault drop atomically, `sase-bob` follows it with a bridge force-cancel that stops live agents without overwriting `done` beads, and Run 2 reads `agent_log_stems` from the synced vault to admit re-tagging and link `derives-from` across machines.*

### 4.2 Complete 12-State Drop Transition Matrix

| Pre-Drop `AgentState` | Agent Card `d` Label & Guard | `bob-cli` Vault Action | `sase-bob` Bead & Agent Settlement | `AGENT LOG` Verdict |
|---|---|---|---|---|
| `review` (`outcome: done`) | `d Log & clear` (1 press) | Archive to `AGENT LOG`, strip `#agent` + link + Zone 4, set `state: dropped` | `SaseBeadCancels.cancel()` → sees bead closed `done`, leaves `done` (`bead_settled="finished"`). If bead still open (unclosed), cancels & stops any lingering children. | `✓ done` |
| `review` (`outcome: partial`) | `d Log & clear` (1 press) | Same atomic archive | Bead is typically open → force-canceled (`origin="bridge"`), stopping any lingering agents; bead retains its `partial` return for Run 2's `derives-from` context. | `◑ partial` |
| `review_thin` | `d Log & clear` (1 press) | Same atomic archive | Same as `review` (leaves `done` untouched; force-cancels if open). | `✓ done` / `◑ partial` |
| `declined` | `d Drop to log` (1 press) | Same atomic archive + `Reason` | Force-cancels if still open; leaves closed `done`/`superseded` untouched. | `✕ declined` |
| `failed` | `d Drop to log` (1 press) | Same atomic archive + `Reason`/`Progress` | **Force-cancels bead + sweeps open child phases + calls `stop_bead_agents()`** until `remaining == 0`. | `✕ failed` |
| `unknown` | `d Drop to log` (1 press) | Same atomic archive + `Reason` | **Force-cancels bead + calls `stop_bead_agents()`** until `remaining == 0`. | `? unknown` |
| `running`, `needs_you`, `queued`, `held`, `claimed` | `d Stop & drop` (**2nd-press confirm**) | Same atomic archive + `Progress`/`Reason` | Revokes unlaunched admission grant if queued/held; **force-cancels bead + sweeps descendants + calls `stop_bead_agents()`** until `remaining == 0`. | `⊘ canceled` |
| `dropped` (still linked on task headline, e.g., canceled in SASE) | `d Archive to log` (1 press) | **Idempotent archive**: task headline/Zone 4 cleared into `AGENT LOG`; agent note stays `state: dropped` | Already terminal or finishes stopping any remaining agents if `bead_settled == "canceling"`. | `⊘ canceled` |
| `accepted` | **Disabled** (hidden/refused) | Refused (`already accepted`; task is being completed/accepted, not dropped) | N/A | N/A |

### 4.3 `bob-cli` Changes (Vault Owner & Closed Anatomy Registry)

`bob-cli` owns every byte written to the vault and carries zero SASE imports.

1. **Atomic `bob agents drop` (`src/native/agents/drop_cli.rs` + `note.rs`):**
   - Replace the current single-file agent-note mutation with a **multi-file atomic `vault_rewrite` transaction** (after calling `check_nothing_queued` to avoid colliding with pending server queue writes per `decisions:servers-queue-note-writes`):
     - **Accept all states except `accepted`** (removing the `running` refusal, and making already-`dropped` notes *idempotent* when the task headline still carries the agent link or Zone 4 block so SASE-canceled runs can be cleanly archived).
     - **Locate the bound task** via the agent note's `task:` frontmatter block-ID anchor (handling moved tasks cleanly via the vault block-ID index; if the task is genuinely missing or already has no headline link/Zone 4 block and already has this stem in `AGENT LOG`, converge cleanly as an idempotent no-op).
     - **Extract run snapshot from the agent note** before changing `state: dropped`: pre-drop `state`, `outcome`, `host_outcome`, `project`, `mode`, `model`, `launched_at`, `ended_at`, `reason`, `progress`, `for_bead`, `for_bead_state`, `task_changes_missed`, plus parsed body sections (`## Summary`, `## Verify`, `## Evidence` verbatim list items).
     - **Transform the task block** via `task_block_layout`:
       1. Strip `#agent` (and any agent-launch tag via `agent_tags`) and the bound headline agent-note wikilink (`agent_link_spans`).
       2. Extract and remove the Zone 4 direct-child ```` ```sase ```` fence (if present).
       3. Prepend the formatted newest-first entry into Zone 8 `🤖 **AGENT LOG**` (creating the `🤖 **AGENT LOG**` direct child in canonical Zone 8 order if absent, using dynamic backtick fencing for `- **Recipe:**`).
     - **Update the agent note**: set `state: dropped` (preserving `outcome`, `host_outcome`, `bead`, `visibility`, `summary`, `verify`, and `evidence` untouched!).
     - Commit both files together via `vault_rewrite`. Add `--no-log` only if internal tests need legacy behavior; default `bob agents drop <stem>` performs the full archive-and-clear.

2. **Register `ManagedTaskLogKind::Agent` / `ManagedLogKind::Agent` across the closed anatomy registry (`decisions:task-block-anatomy`):**
   Verified touchpoints across `bob-cli/src/native/`:
   - `capture/sub_bullet.rs`: add `ManagedTaskLogKind::Agent`, marker `"🤖 **AGENT LOG**"` (plus case-insensitive header parsing matching `ROTTEN LOG` / `WORK LOG` / `SCHEDULE LOG`).
   - `task_children.rs`: add `ManagedLogKind::Agent`, map `ManagedTaskLogKind::Agent => ManagedLogKind::Agent`.
   - `task_anatomy.rs`: map `ManagedLogKind::Agent => "agent"` (`log-header/agent`, `log-entry/agent`).
   - `task_block_layout.rs`: place `ManagedLogKind::Agent` in `Zone::Logs` (stable deterministic Zone 8 ordering: `Cancel`, `Work`, `Agent`, `Schedule`, `Rotten`, `Reopen`).
   - `vault_block_merge/outline.rs` & `weave.rs`: assign merge slot `"log Agent"` so concurrent sync merges preserve both sides' Agent Log entries without clobbering.
   - `log_history/parse.rs`: return `None` for `ManagedLogKind::Agent` (matching `Reopen`) so machine-written Agent Log entries never pollute the human Work/Schedule/Rotten log recall picker.
   - `task_demote/refusals.rs`: in `agent_work()`, refuse demoting a task that has `ManagedLogKind::Agent` (`demote_agent_log`: `"^{id} has an Agent Log"` — matching `demote_work_log`, while `task_merge` continues to work!).
   - `task_recur/spawn.rs`: strip `ManagedLogKind::Agent` when spawning the next occurrence of a recurring task (matching `Work`/`Rotten`/`Schedule` logs).
   - `highlights_ref/note_snapshot/{visibility,transclusion}.rs` & `capture_pomodoros_agenda.rs`: verify `ManagedLogKind::Agent` follows the exact same hidden/excluded rules as `Work`/`Rotten` logs.
   - `tests/fixtures/task_anatomy/vectors.json`: add canonical test vectors for `🤖 **AGENT LOG**` (including nested ```` ```sase ```` fences proving they classify as `log-entry/agent`, **not** `sase-block`!).

3. **Critical Catch — Extend `agents/residence.rs` for Moved & Archived Tasks:**
   - Today, `plan_agent_residence_in()` (`src/native/agents/residence.rs:55`) only calls `agent_link_spans(&line, folder)` on the **task headline line**. Once `d` moves the agent link off the headline into Zone 8 `🤖 **AGENT LOG**`, running `bob task move` or archiving the task would leave every archived agent note's `parent:` and `task:` frontmatter pointing at the old note!
   - **Fix:** Extend `plan_agent_residence_in()` to scan both the moved task headline *and* all `log-entry/agent` lines under the task's `🤖 **AGENT LOG**` child, retargeting `parent:` and `task:` on every linked agent note in the same atomic move batch.

4. **Additive `bob agents requests` JSON Field (`src/native/agents/requests.rs` & `requests/rows.rs`):**
   - Add `agent_log_stems: Vec<String>` (newest-first agent note stems parsed from Zone 8 `🤖 **AGENT LOG**` entry headers) to each serialized `AgentRequest` row.
   - Because `sase-bob` ignores unknown fields on older versions and defaults `agent_log_stems` to `()` when absent, this maintains clean rolling-upgrade compatibility.

5. **Nested `sase` Fences Are Already Safe (Verify with Regression Tests):**
   - `note_tasks/sase_blocks.rs`, `task_anatomy.rs`, `agents/requests/rows.rs`, and `task_todos.rs` only inspect direct-child (depth-1) ```` ```sase ```` fences. A fence nested under `🤖 **AGENT LOG**` → `- *timestamp* ...` → `- **Recipe:**` sits at depth 3 and is therefore **automatically excluded** from `SaseBlock`, `Snapshot` (`bob_task` mirror), `live_updates`, and `task_todos`. Add explicit regression tests locking this invariant in place.

### 4.4 `sase-bob` Changes (Dispatch, Cancel & Lineage Bridge)

1. **Fix `reactions.py` `_drop()` to Properly Cancel Beads and Stop All Agents:**
   - **Current bug (`src/bob_sase/reactions.py:252-304`):** `_drop()` sets `bead_settled="left_open"` for every `POST_REVIEW` state (including `failed` epics with live child phases!) AND for every live/uncertain worker, and even for pre-launch drafts calls `self.beads.close()` instead of `SaseBeadCancels.cancel()`.
   - **Fix:** Wire `SaseBeadCancels` (already implemented in `src/bob_sase/sase_api.py:2852-2955` and proven by `CancelDesk` in `src/bob_sase/cancel.py`) into `Reactions`:
     - On observing `note.state == "dropped"` for any non-terminal ledger request (or a `FAILED` / `REVIEW` / `REVIEW_THIN` / `DECLINED` request transitioning to `DROPPED`):
       1. Immediately annotate `note_state="dropped"` so `harvest` cannot overwrite it on the same tick.
       2. Revoke any pending unlaunched admission grant (`_cancel_launch()`).
       3. If `request.bead_id` is set and `cancels.ready()`:
          - Annotate `bead_settled="canceling"` (if not already settled).
          - Call `work = self.cancels.cancel(project, request.bead_id, reason="dropped in Bob", seconds=DROP_STOP_SECONDS)`.
          - **`work is None`**: `cancel_in_store()` confirmed the bead was already closed `done` (or `superseded`)! Annotate `bead_settled="finished"` and transition ledger to `S.DROPPED`. **Zero unwanted cancellation of completed beads.**
          - **`work.remaining == 0`**: Bead is closed `canceled` (with `force=True` sweeping open descendants) and all agents stopped! Annotate `bead_settled="canceled"` and transition ledger to `S.DROPPED`.
          - **`work.remaining > 0`**: Leave the request in its pre-terminal state with `bead_settled="canceling"` (deferring `S.DROPPED`) so the next tick retries `cancels.cancel()` until every agent and child phase has stopped — reusing the exact crash-resilient loop from `CancelDesk`!
       4. If `request.bead_id is None` (dropped before bead drafting): transition directly to `S.DROPPED` with `bead_settled="none"`.
     - **Important nuance for already-terminal `FAILED` / `REVIEW` runs:** Verify whether `Reactions` scans requests whose ledger state is `FAILED` or `REVIEW` (`POST_REVIEW` is non-terminal in the ledger — `ACCEPT` and `DROP` are the terminal transitions!). Because `POST_REVIEW` stays open to reactions, pressing `d` on a `failed` or `review` run reliably triggers `_drop()` on the next tick.

2. **Fix `intake.py` Re-Tag Admission & Canceling-Join Race:**
   - **Fix `retag_needs_link` (`src/bob_sase/intake.py:665-672`):** Currently, when a task has a prior terminal ledger generation, `_qualify()` requires `prior.bead_id in line.link_stems` — which would **refuse every Run 2 after `d` removes the headline link!**
     - Update the check to:
       ```python
       prior_known = (
           prior.bead_id in line.link_stems
           or prior.bead_id in line.agent_log_stems
       )
       ```
     - Why this preserves full safety: a stale pre-claim sync restore (the bug `retag_needs_link` was built to block) has *neither* the headline link *nor* an `AGENT LOG` entry referencing `prior.bead_id`, so it is still rejected; meanwhile, a legitimate post-`d` re-tag has `prior.bead_id` recorded in `agent_log_stems` and is admitted cleanly.
   - **Guard against joining a canceling Run 1 (`src/bob_sase/intake.py:552`):** If the user presses `d` on an active Run 1 and immediately adds `#agent` for Run 2 while Run 1 is still stopping agents (`current.note_state == "dropped"` or `current.bead_settled == "canceling"`), `_decide()` must **defer** (wait for Run 1 to finish canceling and reach terminal `DROPPED`) instead of calling `self._join()` onto the dying Run 1!

3. **Wire Cross-Machine, Cross-Project, Privacy-Safe `derives-from` Lineage (`draft.py` + `sase_api.py`):**
   - **Resolve `prior_bead_id` in `draft.py` (`_prepare_dispatch_draft()`):**
     - Currently only `reactions.py` (`redo`) and `claim.py` (`sase bob claim`) pass `derives_from`; ordinary fresh dispatches pass `derives_from=None`.
     - Look up the newest prior run from `line.agent_log_stems[0]` (available from `bob agents requests`), read `agents/YYYY/<stem>.md` frontmatter via `bob` (or vault reader) to obtain `(prior_bead_id, prior_visibility)`. If `agent_log_stems` is empty, fall back to the local ledger's latest terminal generation with a `bead_id`.
   - **Enforce the visibility gate (prevent private→public leaks):**
     - Only attach `derives_from = prior_bead_id` when `request.exposure == "private"` OR `prior_visibility == "public"`. If Run 1 was `private` and Run 2 targets a `public` store, omit `derives_from` and log a structured diagnostic (`lineage_skipped:visibility`).
   - **Allow cross-project `derives-from` in `sase_api.py` (`_verify_derives_from_target()`, L919):**
     - Today `_verify_derives_from_target()` unconditionally calls `project.show(target_ref)` on Run 2's project store, which fails if Run 1 lived in a different SASE project (e.g., `api-41a` referenced from `+web`).
     - Match `_ensure_bob_link()`'s existing cross-project pattern (`sase_api.py:1016`): if `target_ref` matches Run 2's store prefix, verify via `project.show()` to resolve canonical ID; if `target_ref` belongs to another project prefix, validate bead-ID syntax and write the outbound `derives-from` link directly on Run 2's bead store without requiring a local `project.show()` hit.
   - **Respect `decisions:machine-owns-agent-request`:** Do **not** write `next: [[agents/YYYY/<run2>]]` onto Run 1's agent note if Run 1 belongs to another `dispatch_host` (or simply let the task's `AGENT LOG` + SASE's `derives-from` link serve as the bidirectional chain without cross-host writes).

4. **`linked_tasks.py` Polish:**
   - When Task B links to Task A (`linked_tasks.py`), continue prioritizing Task A's active headline bead if present, and fall back to the newest `AGENT LOG` bead (subject to `_may_show` visibility) if Task A has retired its latest run to the log.

### 4.5 `bob-plugins` Changes (Obsidian UX & Classifier Twins)

1. **`plugins/bob-ledger-tools/`:**
   - `142n-agent-card-model.js`: expand `AGENT_CARD_ACTION_STATES.drop` to include `claimed`, `running`, `unknown`, and `dropped` (when still bound on headline); supply contextual `d` labels (`Log & clear`, `Drop to log`, `Stop & drop`, `Archive to log`) and an `activeConfirm: true` flag for active states.
   - `271l-plugin-agent-card.js`: implement the 2nd-press confirmation for `activeConfirm` states; **flush dirty Obsidian editors** for the bound task file before spawning `bob agents drop`.
   - `264-plugin-task-anatomy-model.js` & `264-plugin-task-anatomy-marks.js`: mirror `ManagedLogKind::Agent` (`🤖 **AGENT LOG**`, `log-header/agent`, `log-entry/agent`), hide raw `🤖 ` at rest on `log-header/agent`, and display collapsed count (`AGENT LOG · N`).
   - `styles.css`: add `--bob-anatomy-glyph-agent` (monochrome 16×16 stroke robot head) and quiet styling for `log-entry/agent` links/verdict glyphs.
   - `271j-plugin-agent-chips.js` (and Reading View chip processor): **suppress live Agent Chip pill widgets inside `log-entry/agent` lines**.
   - `138a-task-drawers-twin.js` + `scripts/fixtures/task_anatomy/vectors.json`: keep in exact parity with `bob-cli`.

2. **`plugins/bob-navigation-hotkeys/`:**
   - `142t-task-agents.js` / `319j-task-card-agent-runs.js` / `355c-picker-task-card-agent-runs.js`: add `unknown` to `TASK_AGENT_OVER_STATES`; unify Task Card `n` ("Run again") so it invokes `bob agents drop` (archiving Run 1 to `AGENT LOG`) before opening the Task Card `a` composer face.
   - `693a-task-drawers-twin.js`, `694-task-reqs-lines-twin.js`, `259-task-split-req-carry.js`: mirror `ManagedLogKind::Agent` alongside `work`/`rotten`/`schedule`.

3. **`plugins/block-id-prompt/` & `plugins/task-status-cycler/`:**
   - Sync `164a`/`165` and `193a`/`194` task-drawer and managed-log twin classifiers + fixture parity tests.

4. **`plugins/bob-sase/`:**
   - `020-task-fences-twin.js` already limits live SASE blocks to direct task children (`depth == 1`). Add a unit test verifying a nested ```` ```sase ```` fence inside `🤖 **AGENT LOG**` produces zero live recipe cards and zero LSP diagnostics.

### 4.6 `sase` Core Verification (Zero Mandatory Changes)

Direct inspection of `sase` confirms all required primitives already exist:
- `sase/src/sase/bead/changes/interrupt.py:55`: `person_is_acting()` already treats `resolve_bead_event_origin() in {"human", "bridge"}` as a person-initiated action.
- `sase/src/sase/bead/cancel_agents.py` & `sase/src/sase/agent/bead_stop/stopping.py`: `stop_bead_agents()` already stops agents (and child-epic workers across local and synced remote hosts) for `Resolution.CANCELED` beads.
- `sase/src/sase/sdd/artifact_link_neighborhood.py:27`: `LAUNCH_NEIGHBORHOOD_RELATIONS = frozenset({"implements", "derives-from", "supersedes"})` automatically injects Run 1's bead into Run 2's one-hop launch context when linked via `derives-from` — even when Run 1's bead is closed (`done` or `canceled`).

### 4.7 Synergy with Parallel Resilience Work (`dev-34`)

Bead `dev-34` (*"Make agent cards / notes / chips much more resilient when it comes to failures / restarts!"*) is in progress concurrently and directly intersects three scenarios handled by this design:
1. **Failed epics with still-running child phases:** Because `_drop()` uses `SaseBeadCancels.cancel()` with `force=True` and retries until `remaining == 0`, pressing `d` on a failed epic reliably kills every lingering phase worker instead of leaving it orphaned (`left_open`).
2. **`unknown` agent notes after host crash/restart:** Including `unknown` in `AGENT_CARD_ACTION_STATES.drop` and `TASK_AGENT_OVER_STATES` guarantees users are never trapped with an undroppable zombie chip.
3. **SASE-canceled `dropped` notes still on the task headline:** Making `bob agents drop` idempotent on `state: dropped` (when the headline link/Zone 4 block is still present) lets users clear any SASE-canceled run into `AGENT LOG` with one keypress `d`.

---

## 5. Alternatives Considered & Why Rejected

| Alternative | Why Considered | Why Rejected |
|---|---|---|
| **Parallel SASE blocks on one task** | Avoids retiring Run 1 before Run 2 starts. | Violates `decisions:task-owned-sase-blocks`, explodes headline chip / Agent Card / `bob_task` mirror / ledger complexity, and creates conflicting concurrent edits to the same task and repo. Sequential + `AGENT LOG` covers 95%+ of real workflows cleanly. |
| **Live Obsidian projection of return summary & evidence** | Avoids duplicating text from agent notes into tasks. | Evidence lives in the agent note body (not frontmatter), so `metadataCache` cannot project it without async disk reads violating `decisions:walk-landings-take-half-a-second`; also degrades plugins-off, git, and mobile readability. |
| **13th `AgentState` (`logged` / `archived`)** | Separates "logged a completed run" from "canceled a bad run" in frontmatter. | Breaks a frozen 12-state cross-repo wire contract (`bob-cli`, `sase-bob`, `bob-plugins`) for minimal benefit when the Agent Log entry already stamps the frozen verdict (`✓ done` vs `⊘ canceled`), the agent note keeps `outcome:`, and the Agent Card renders contextual `d` copy. |
| **Leave the SASE block only in the agent note (don't move it to `AGENT LOG`)** | Keeps `AGENT LOG` slightly shorter. | Forces the user to open the agent note to inspect or copy-tweak Run 1's prompt/flags for Run 2 — defeating the goal of making agent-note navigation unnecessary. Wrapping the fence under `- **Recipe:**` gives the best of both worlds (1 line folded, exact verbatim copy expanded). |
| **Include `AGENT LOG` inside the `bob_task` mirror sent to Run 2** | Automatically shows Run 1's summary in Run 2's prompt. | Bloats Run 2's task snapshot over multiple iterations, risks leaking cross-project/private run text into a public Run 2 bead, and duplicates SASE's cleaner `derives-from` one-hop neighborhood mechanism (which already honors SASE's visibility boundaries). |

---

## 6. Recommended Solution & Phased Implementation Plan

Implement the design in **three additive-first phases** (plus one optional polish phase) so that `bob-cli`, `sase-bob`, and `bob-plugins` stay backward-compatible at every step:

### Phase 1: `bob-cli` — Vault Anatomy, Atomic `drop`, Residence, and Glossary
1. Register `ManagedTaskLogKind::Agent` / `ManagedLogKind::Agent` (`🤖 **AGENT LOG**`) across `capture`, `task_children`, `task_anatomy`, `task_block_layout` (Zone 8), `vault_block_merge`, `log_history` (`None`), `task_demote` (`demote_agent_log`), `task_recur`, `highlights_ref`, and `task_anatomy/vectors.json`.
2. Extend `agents/residence.rs` to retarget `parent:` and `task:` on agent notes linked inside `AGENT LOG` entries during `bob task move` / archive.
3. Add `agent_log_stems: Vec<String>` (newest-first) to `bob agents requests --json`.
4. Upgrade `bob agents drop` to perform the single atomic `vault_rewrite` (with `check_nothing_queued`), supporting all non-`accepted` states (and idempotent cleanup of already-`dropped` notes still on the headline), writing the canonical 3-level foldable `AGENT LOG` entry with dynamic backtick fencing and preserving `outcome`/`host_outcome` on the agent note.
5. Add `sase/memory/glossary/agent-log.md` and update/supersede governing decision records (`decisions:task-block-anatomy`, `decisions:task-owned-sase-blocks`, `decisions:task-log-entries-are-stamped-at-write`).

### Phase 2: `sase-bob` — Force-Cancel Settlement, Re-Tag Admission, and `derives-from` Lineage
1. Wire `SaseBeadCancels.cancel()` (`origin="bridge"`, `force=True`, `stop_bead_agents()`) into `reactions.py` `_drop()` with `bead_settled="canceling"` multi-tick retry until `remaining == 0`, leaving `done` beads untouched (`bead_settled="finished"`).
2. Update `intake.py`: admit post-`d` re-tags when `prior.bead_id in line.agent_log_stems` (fixing `retag_needs_link`), and defer instead of `_join()`ing while Run 1 is `dropped`/`canceling`.
3. Update `draft.py` and `sase_api.py`: resolve `prior_bead_id` and `prior_visibility` from `agent_log_stems[0]` (falling back to local ledger), pass `derives_from` on fresh dispatches, support cross-project outbound `derives-from` links (matching `_ensure_bob_link()`), and enforce the public/private visibility gate.
4. Update `linked_tasks.py` to fall back to the newest `AGENT LOG` bead when no active headline link is present.

### Phase 3: `bob-plugins` — Obsidian Rendering, Agent Card `d`, Flush Guard, and `n` Unification
1. Sync `ManagedLogKind::Agent` twin classifiers and shared JSON vector fixtures across `bob-ledger-tools`, `bob-navigation-hotkeys`, `block-id-prompt`, and `task-status-cycler`.
2. Add `--bob-anatomy-glyph-agent` monochrome stroke glyph, collapsed `AGENT LOG · N` eyebrow, and **suppress live Agent Chips on `log-entry/agent` lines**.
3. Update Agent Card `d` (`142n`, `271l`): enable on all non-`accepted` states (including `running`, `unknown`, `claimed`, and `dropped`-still-on-headline), show contextual labels, add 2nd-press confirmation for active runs, and flush dirty Obsidian buffers before invoking `bob agents drop`.
4. Add `unknown` to `TASK_AGENT_OVER_STATES` and route Task Card `n` ("Run again") through `bob agents drop` before opening Task Card `a`.
5. Add a `bob-sase` regression test verifying nested ```` ```sase ```` blocks inside `AGENT LOG` stay inert.

### Phase 4 (Optional Follow-Up): Unify Agent Card `r` ("Request changes / redo")
- Once Phases 1–3 settle, extend `bob agents claim` (`claim_task` v3) so `r` (redo) also appends the superseded run to `🤖 **AGENT LOG**` when replacing the headline link — giving every multi-run Obsidian task one completely uniform chronological Agent Log regardless of whether Run 2 started via `d` → `a` or `r`.

### Verification Checklist
- **Rust unit & fixture tests (`bob-cli`):** atomic multi-file `drop` across all 12 states; idempotency on SASE-canceled `dropped` notes; dynamic backtick fence escaping (` ``` ` inside prompts); `residence.rs` move/archive retargeting of Agent Log notes; `task_demote` refusal (`demote_agent_log`); `task_recur` log stripping; nested `sase` fence exclusion from `SaseBlock`/`Snapshot`/`task_todos`.
- **Python tests (`sase-bob`):** `_drop()` on `done` bead (stays `done`), `failed` epic with live phases (force-canceled + agents stopped across ticks), `running` run (revoked + canceled + stopped); `intake` admission via `agent_log_stems` vs. stale pre-claim sync rejection; canceling-join race deferral; cross-machine `agent_log_stems` lineage; cross-project `derives-from`; private→public visibility block.
- **JS/CSS tests & live Obsidian check (`bob-plugins`):** shared `task_anatomy/vectors.json` parity across all 4 plugins; zero Agent Chip pills rendered inside `AGENT LOG`; dirty buffer flush before `bob agents drop`; 1-press ended vs. 2-press active `d` UX; clean collapse at all 3 fold levels; seamless `d` → `a` composer handoff.
