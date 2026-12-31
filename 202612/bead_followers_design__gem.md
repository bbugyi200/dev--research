# Bead Followers: Architecture, Critique, and Recommended Design

## Bottom line

**Build this feature.** Making **bead follower** a first-class SASE concept fills three genuine gaps across `sase-core`, `sase`, `sase-bob`, `bob-cli`, and `bob-plugins`:

1. **Swarm members are currently blind to live Obsidian task edits.** SASE's live bead change-tracking layer (`sase:src/sase/bead/changes/`) already handles multiple agents per bead, and `sase-bob` already aggregates read status across all tracked sessions — yet only the single **assignee** (`.plan`, `.final`, or `.land`) ever enters change tracking because `current_change_session()` only checks `resolve_assigned_bead_id()`.
2. **Co-workers are invisible in `sase bead`.** Running `sase bead show <id>` displays only `Assignee: <owner>`, hiding every other swarm member's live status, model, read progress, and outputs.
3. **Obsidian Agent Pages lose multi-agent provenance.** A swarm's Obsidian note (`agents/<YYYY>/<stem>.md`) displays only the returning owner's summary, verification note, and evidence list, hiding every contributing agent's draft reports, saved diffs, commits, infographics, and verdicts.

At the same time, inspecting all five repositories (`sase-core`, `sase`, `sase-bob`, `bob-cli`, `bob-plugins`, plus `sase-research-artifacts`) reveals **five critical design traps** that warrant concrete adjustments to the original requirements — most importantly:

- **Harvest sub-evidence automatically in the host finalizer** rather than forcing follower agents to run a manual CLI command (preserves Bob's `Host-attested` vs. `Agent says` trust boundary, requires zero boilerplate in `sase` blocks, reuses `dev-4f`'s `wait.results` extractor, and avoids peer re-read storms).
- **Seed every swarm member's change-ledger baseline at launch time (`T0`)**, not at turn start (`T2`), so waiting Wave 2/3 agents whose prompts carry the `T0` task snapshot never miss edits Bryan made while Wave 1 ran.
- **Keep `follow_bead_ids` strictly separate from both `bead_id` (assignee) and `launch_bead_id` (cancel-stop scope)**, and allow an agent to follow **multiple beads** (0..8) via a repeatable `%follow` directive plus `sase bead follow` / `unfollow`.
- **Store durable follower rosters and sub-evidence in `sase-core`'s bead event store** (for *all* beads, not only `bob` task beads) and overlay live local state at display time, while rendering Obsidian followers inside a new `**Followers (N)**` managed-region section (not frontmatter arrays, which `bob-cli` explicitly rejects as note damage).

---

## Current codebase reality

Before proposing changes, here is what the repositories actually do today and which accepted decisions govern the design.

### Governing architectural decisions

| Decision | Repo | What it constrains here |
| --- | --- | --- |
| `decisions:live-bead-not-snapshot` | `sase` | Running agents are judged against the live bead by event ID, never timestamps; tracking errors fail open; notices hold metadata only, never prose. |
| `decisions:canceled-bead-stops-agents` | `sase` | Canceling a bead stops every agent whose `launch_bead_id` is that bead or a descendant. Stop scope must stay tied to `launch_bead_id`, not arbitrary subscriptions. |
| `decisions:host-owned-completion` | `sase` | Host finalizers own commits, proposals, and durable run-completion recording; agents declare intent rather than performing lifecycle side effects directly. |
| `decisions:rust-core-required` | `sase` | Shared deterministic bead domain logic, wire schemas, event reduction, and change classification live in `sase-core` with no Python fallback. |
| `decisions:run-links-to-its-bead` | `sase` | Task beads cannot have child tasks; external/standing runs use `works_on` + blocking dependencies. Co-workers on a single task cannot be modeled as child task beads. |
| `decisions:task-text-stays-live-on-its-bead` | `bob-cli` | `sase-bob` syncs Obsidian task edits to the bead as one text-update + diff-note commit (`origin: bridge`) and reports read/missed status back to `task_changes_*` keys. |
| `decisions:agent-log-keeps-earlier-runs` | `bob-cli` | One task owns one live Agent Note (`agents/<YYYY>/<stem>.md`); earlier runs archive into `AGENT LOG`. Enriching a swarm's live Agent Note fits the existing one-note-per-run model. |

### Four decisive discoveries from the code

1. **Multi-agent change delivery already exists — only the enrollment hook is single-assignee.**
   - `sase-core:crates/sase_core/src/bead/change_ledger/paths.rs` already stores per-session records at `~/.sase/bead_changes/sessions/<bead_id>/<session_id>.json` — naturally many-to-many.
   - `sase:src/sase/bead/changes/followers.py` already queries every session record on a bead (`bead_followers(bead_id)`), and `delivery.py` already renders multi-agent delivery rows under each note (`if len(followers.records) > 1`).
   - `sase:src/sase/bead/changes/outlook.py` already prints per-agent outlooks when multiple agents follow one bead (`Agent <name> will see this after its next sase command.`).
   - `sase-bob:src/bob_sase/sase_api.py` (`note_reads_in_store`) already treats a Bob task-update note as read only when **every** non-`too_late` follower has read it.
   - **The sole blocker today:** `sase:src/sase/bead/changes/session.py` (`_change_session`) calls `resolve_assigned_bead_id()`, which reads only `SASE_PHASE_BEAD_ID` / `SASE_BEAD_ID` (or `agent_meta.json`'s `phase_bead_id` / `bead_id`). In `sase:src/sase/bead/work_env.py` (`research_task_work_segment_env`), non-owner swarm members receive `SASE_LAUNCH_BEAD_ID` for cancel-stop, **never** `SASE_BEAD_ID`. Consequently, non-owner swarm agents never seed a change-ledger record and never see reminders.

2. **Waiting swarm waves have a subtle stale-prompt baseline trap.**
   - In `sase:src/sase/bead/work_sase_swarm.py` (`_build_swarm_task_brief`) and `plan:202612/swarm_blocks.md` (Phase `compile`), the bead's Bob Task brief is rendered at **launch time (`T0`)** and embedded into every segment's prompt — including Wave 2 (`.final`, `.land`) and Wave 3 (`.linker`, `.plan`) agents that sit in `%wait`.
   - Today, `start_change_session()` runs in `sase:src/sase/axe/run_agent_exec.py` right before each agent's LLM turn (`T2`, after `%wait` releases).
   - If Bryan edits his Obsidian task at `T1` (`T0 < T1 < T2`), seeding `.final` or `.plan`'s baseline at `T2` would include `T1`'s event in `baseline.event_ids` (`started_with`), silently hiding the edit even though the agent's prompt contains the stale `T0` text!
   - Fortunately, `sase-core:crates/sase_core/src/bead/change_ledger/wire.rs` already implements **"earliest seed wins"** for `baseline_event_ids`. Seeding every swarm member's change-ledger baseline at `T0` (launch time) closes this gap completely.

3. **`bob-cli` enforces strictly scalar frontmatter on Agent Notes.**
   - In `bob-cli:src/native/agents/note.rs` (`fact_value`), any YAML sequence or mapping in a Bob-owned frontmatter key fails parsing with `NoteDamage("frontmatter \`<key>\` must be a single value")`.
   - Therefore, structured per-follower records **must** live in the Bob-owned managed region (`<!-- bob:agent:begin v1 -->` ... `<!-- bob:agent:end -->`) alongside `**Evidence (N)**` and `**Timeline**`, while frontmatter holds only sparse scalar summary fields (e.g., `host_followers`).

4. **Alignment with linked task `dev-4f` ("Swarms in SASE Blocks", `plan:202612/swarm_blocks.md`).**
   - `dev-4f` (currently in progress via epic `dev-4f.1`) has already landed `swarm_shape.rs` in `sase-core` and will land:
     - Phase `save`: per-repo saved proposal diffs recorded in run artifacts with content hashes.
     - Phase `results`: `wait.results` collecting `{name, model, outcome, reply_path, artifacts, commits, diffs, plan_file, vars}` per finished session.
     - Phase `compile` & `returns`: `swarm_owner` metadata on every swarm member and a shared guard refusing `sase bead return` / `sase bead close` by non-owner members.
     - Phase `track`: `lookup_task_swarm` beside `lookup_research_clan` so `sase-bob` tracks every member of any swarm.
   - Bead followers build directly on `dev-4f`'s primitives without duplicating them — and can ship independently for `#research_swarm` and `%follow` even before `dev-4f` finishes, then automatically cover arbitrary `sase` block swarms once `dev-4f` Phase `compile` wires `%follow` / `SASE_FOLLOW_BEAD_IDS`.

---

## Critique of the plan & justified requirement adjustments

### General critique: Is this a good idea?

**Yes — with targeted refinements.** The core abstraction ("one assignee owns lifecycle; any number of followers subscribe to live changes and contribute visible work") is clean, orthogonal to clans and epics, and solves real pain Bryan hits every time a swarm runs on a Bob task.

However, implementing the requirements literally without examining the trust boundaries and concurrency edge cases across `sase-core`, `sase`, `sase-bob`, and `bob-cli` would cause four predictable failures:

1. **Manual follower "sub-return" ceremony would break simple swarms.** If every follower had to invoke a new CLI command to submit sub-evidence, a 1-line `sase` block like `%{%m:opus | %m:sonnet} Fix the cache.` would require prompt injection instructing every model to file a sub-return before `/sase_final`. Models would occasionally forget, leaving silent gaps or wasting recovery turns, and agent-authored text would blur Bob's clean separation between `Host-attested` facts and `Agent says` claims.
2. **Storing sub-evidence as bead notes would trigger an `N × N` re-read storm.** Because `sase:src/sase/bead/changes/session.py` sets `OTHER_AGENTS_MUST_READ = True`, any `NoteAppended` event written with `origin: agent` forces *every* sibling follower to re-read the bead. In `#research_swarm`, independent researchers are explicitly forbidden from reading peers' findings! Sub-evidence **must** be a dedicated non-notifying structured event (`origin: host`).
3. **Overloading `SASE_BEAD_ID` or `SASE_LAUNCH_BEAD_ID` would break lifecycle invariants.** Every caller of `resolve_assigned_bead_id()` (`commit_instructions.py`, `_declaration_context.py`, `plan_propose_handler.py`, `artifact_cli/create.py`, `stitch_create_handler.py`) assumes the returned bead is *owned* by the turn (requiring `bead_action: keep|close`, binding proposed plans, attributing commits). Meanwhile `SASE_LAUNCH_BEAD_ID` controls cancel-kill scope: an ad-hoc agent working on bead `A` that runs `%follow:B` should be notified if `B` is canceled, **not** killed!
4. **Crashed followers and post-close companions break naive delivery and return guards.**
   - In `sase-bob:src/bob_sase/sase_api.py`, `note_reads_in_store` checks `all(agent.step == "read" for agent in waiting)`. If a follower crashes before `start_finishing()` sets a `cutoff`, its ledger record stays in `saved` forever, pinning Obsidian's `task_changes_state` to `sent` even after a retry finishes.
   - In `#research_swarm`, trailing members like `.image` or `.audio` can legitimately finish *after* the owner closes the bead. If sub-evidence writes rejected closed beads like `record_bead_return` does, those outputs would be lost.

### Summary of justified adjustments to the requirements

| Original requirement / note | Proposed adjustment | Justification |
| --- | --- | --- |
| **Req 3:** Followers of *bob task beads* should return useful "sub-evidence" left on the bob task bead (and copied to Obsidian). | **1. Host-harvested sub-evidence by default** (automatic at finalization, sharing `dev-4f`'s session-output collector), plus an **optional** 1-line agent summary hint — never a mandatory agent CLI step. | Zero prompt bloat or forgotten calls; preserves Bob's `Host-attested` vs. `Agent says` trust boundary; guarantees verified refs (commits, saved diffs, explicit artifacts, plans); silent (`origin: host`) so zero peer re-read storms. |
| **Req 3:** Scoped to *bob task beads*. | **2. Record durable follower rosters & host sub-evidence on *all* followed beads in SASE**, not only `task_type == "bob"`. Only the Obsidian copy/transform lives in `sase-bob` / `bob-cli`. | Keeps `sase-core` and `sase` Bob-agnostic; gives non-Bob swarms and `%follow` helpers the exact same rich `sase bead show` and GitHub bead-page experience for free. |
| **Req 3 / lifecycle:** Implies sub-evidence writes behave like `sase bead return`. | **3. Allow `origin: host` sub-evidence updates on already-closed beads for already-registered followers**, and keep the bead's authoritative `return_record` strictly owner-only. | Trailing `#research_swarm` companions (`.image`, `.audio`, `.linker` under `plan=true`) may settle after the owner closes the bead; their sub-evidence should still land on the bead and propagate to Obsidian. |
| **Req 4:** Followers receive the same re-read requests as assignees when a new note is added. | **4. Full live-bead parity** (notes *and* prose field edits, CLI stderr reminders, Claude `PostToolUse` hook, finalizer/gate refusals, monitor follow-ups, single recovery turn), **plus** launch-time (`T0`) baseline seeding for waiting swarm waves and terminal cutoff sealing on crashed/failed followers. | `T0` seeding prevents waiting Wave 2/3 agents from missing edits to their baked prompt brief; sealing cutoffs on terminal failures prevents dead followers from hanging `task_changes_state` in Obsidian. |
| **Req 1 / terminology:** Add "bead follower" (aka "follower") glossary strand. | **5. Disambiguate existing internal symbol `bead_followers()` in `sase/bead/changes/followers.py`** (rename or alias internal helper to `bead_change_subscribers()`), reserving "bead follower" strictly for *non-assignee* subscribers everywhere. | Today `changes/followers.py` calls the assignee itself a "follower". Aligning code vocabulary with the new glossary strand prevents long-term confusion for humans and agents. |

---

## Detailed architecture and design

### 1. Specifying followers & multi-bead support

#### Should an agent be allowed to follow more than one bead?

**Yes — allow an agent to follow `0..N` beads (capped at `MAX_FOLLOWED_BEADS = 8`), disjoint from its optional single assigned bead.**

- **Why multi-bead following is valuable:**
  - Cross-cutting refactors or bug-triage agents launched for two related beads (`%follow:sase-12 %follow:sase-15`) without owning either.
  - A `works_on` standing-task run bead (`dev-9a`) assigned to its run bead while following the underlying standing bead (`dev-2k`) so live notes on the standing task reach the active worker.
  - An epic phase worker assigned to `dev-4f.1.3` that opts into following the parent epic `dev-4f.1` or sponsor `dev-4f`.
  - Dynamic mid-turn subscription (`sase bead follow <id>`) when an agent discovers a live upstream dependency.
- **Why multi-bead following is cheap:**
  - `sase-core`'s `bead/change_ledger` is already keyed by `(session_id, bead_id)` — zero ledger schema change.
  - The 99% single-bead fast path (`bead_change_reminder.py` and `_claude_bead_change_hook.py`) still reads just 2 small JSON files (<1 ms); following 2–4 beads reads 4–8 tiny JSON files (<2 ms, well within the 5 ms fast-path budget).
  - Capping at 8 prevents accidental notification overload and bounds worst-case hook latency.
- **Strict disjointness rule:**
  - An agent has **at most 1 assigned bead** (`SASE_BEAD_ID` / `bead_id`) and **0..8 followed beads** (`SASE_FOLLOW_BEAD_IDS` / `follow_bead_ids`).
  - If a bead is already the agent's assigned bead, following it is a no-op (or rejected with a clear message in `%follow`). If a follower later takes over or claims the bead (`sase bob claim`), promotion atomically removes it from the bead's active follower set and makes it the assignee.

#### How following is specified (three complementary entry points)

Comparing candidate prompt syntaxes:

| Option | Example | Verdict |
| --- | --- | --- |
| **`%follow` repeatable directive** | `%follow:dev-4s` / `%follow:dev-4s,dev-4f` / `%follow(dev-4s, role=researcher)` | **Recommended.** Naturally repeatable (`_MULTI_VALUE_DIRECTIVES`, parallel to `%wait` and `%final`), works on auto-named agents without `%id`, keeps `%id` focused on identity/ownership (`bead=`, `clan=`, `session=`, `tribe=`). **No `%f` short alias** (avoids confusion with `%final`, matching `%final`, `%hold`, `%tab`). |
| `%id(..., follow=...)` keyword | `%id(!gem, clan=dev-4s, follow="dev-4s,dev-4f")` | **Rejected.** `%id` is single-occurrence, making multi-bead following awkward (quoted CSV inside parens), forces `%id` even on auto-named agents, and mixes identity with subscriptions. |
| Launch env only (`SASE_FOLLOW_BEAD_IDS`) | Internal to `sase bead work` | **Insufficient alone.** Covers `sase` block swarms but gives users and custom macros no way to declare followers in ad-hoc prompts. |

**The complete specification contract across all three layers:**

1. **Automatic swarm wiring (primary path for Bob `sase` blocks — zero user syntax needed):**
   - When `sase bead work <bead>` compiles a declared swarm (`work_sase_swarm.py`, e.g., `#research_swarm`) or an arbitrary `sase` block swarm (`dev-4f` Phase `compile`):
     - The **owner** receives `SASE_BEAD_ID=<bead>` and `SASE_LAUNCH_BEAD_ID=<bead>` (unchanged).
     - Every **non-owner member** receives `SASE_FOLLOW_BEAD_IDS=<bead>` and `SASE_LAUNCH_BEAD_ID=<bead>` (and no `SASE_BEAD_ID`).
     - In the same launch mutation that claims/assigns `<bead>` to the owner, `sase bead work` writes one batch `FollowersRegistered` (or repeated `FollowerAdded` in one commit) event listing every non-owner member with its planned model and inferred role (e.g., `researcher`, `lead`, `image`, `audio`, `linker`, or step name `opus`/`audit`), AND seeds every member's (owner + followers') `change_ledger` baseline to the bead's current event IDs (`T0`).
   - Inside user-authored Bob `sase` blocks (`editor/sase_block/analyze.rs`), explicit `%follow:<other-bead>` can be allowed for same-project beads (checked by `sase-bob`'s exposure rules so private tasks never leak) or initially deferred to standalone prompts/macros while `sase bead work` auto-attaches the task's own bead.
2. **Prompt directive (`%follow`):**
   - Added to `_KNOWN_DIRECTIVES` and `_MULTI_VALUE_DIRECTIVES` in `sase:src/sase/macro/_directive_types.py`.
   - Forms: `%follow:<id>`, `%follow:<id1>,<id2>`, `%follow(bead:<id>, role=<label>)`, repeatable across a segment.
   - At runner boot (`run_agent_directives_prompt.py`), resolved full bead IDs are stored in `agent_meta.json["follow_bead_ids"]`, exported as `SASE_FOLLOW_BEAD_IDS`, registered on each bead idempotently (if not already registered by `sase bead work`), and seeded in `change_ledger`.
   - Multi-turn session continuity (`continued_follow_beads_env`) carries `follow_bead_ids` across turns of the same session (monitor follow-ups, gate follow-ups, recovery turns), while `env_hygiene.py` scrubs `SASE_FOLLOW_BEAD_IDS` before spawning unrelated child agents via `/sase_run`.
3. **Runtime CLI (`sase bead follow` / `sase bead unfollow`):**
   - `sase bead follow <bead-id>... [-r/--role <role>] [-a/--agent <name>]`: inside an agent turn, defaults `-a` to the current durable session, updates `agent_meta.json` under `.agent_meta.lock` (mirroring `bind_turn_bead`), seeds the `change_ledger` baseline, and appends `FollowerAdded` to the bead. A human may also pass `-a <session>` explicitly.
   - `sase bead unfollow <bead-id>... [-a/--agent <name>]`: removes the bead from `agent_meta.json["follow_bead_ids"]`, seals the `change_ledger` cutoff so no further reminders fire, and records `FollowerRemoved` on the bead (preserving any already-recorded sub-evidence for history).
   - `sase bead list --followed-by <agent>` (short alias `-F` if free, checking `cli_rules.md` alphabetical/short-alias conventions): lists beads followed by `<agent>`.

---

### 2. Storage model & wire schema (`sase-core`)

Following `decisions:rust-core-required`, the durable follower model belongs in `sase-core` (`crates/sase_core/src/bead/`), paired with a lightweight local runtime overlay in `sase`.

#### Two-layer truth model

| Layer | Stored in | Written when | Purpose |
| --- | --- | --- | --- |
| **Durable roster & sub-evidence** | Bead event store (`events/streams/<root>.jsonl`, reduced into `IssueWire.followers`) | **Once at launch** (single batch commit for the whole swarm) + **once per follower at terminal completion** (`origin: host`) | Cross-machine truth for `sase bead show/read`, JSON, GitHub bead pages, and `sase-bob` Obsidian sync. Survives local artifact cleanup and machine switches. |
| **Live runtime overlay** | Local `~/.sase/bead_changes/` + local agent artifact index | Zero bead-store writes while running | Real-time `running` / `monitoring` / `needs_you` / `waiting` states, wait targets, active monitor command/age, and per-note delivery steps (`Saved` / `Shown` / `Read 22:14` / `Too late`). |

**Why this hybrid model is reliable and fast:**
- **Zero git churn while running:** Launching a 7-follower swarm takes **1** bead commit (bundled with the assignee claim). Each follower writes **at most 1** small `FollowerEvidenceRecorded` event when it finishes (git event streams merge cleanly on concurrent push because event IDs are deterministic and keyed per follower session).
- **Zero runtime overhead on finished beads:** When all followers on a bead have durable terminal status (`settled` / `failed` / `unfollowed`), `sase bead show` doesn't even touch the local agent index.

#### Rust wire structures (`crates/sase_core/src/bead/wire.rs` & `events/wire.rs`)

Add an optional, backward-compatible `followers: Vec<BeadFollowerWire>` field to `IssueWire` with `#[serde(default, skip_serializing_if = "Vec::is_empty")]`:

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum BeadFollowerStatusWire {
    /// Subscribed and awaiting start or still running (live state overlaid locally).
    Following,
    /// Host completion verified a clean finish.
    Settled,
    /// Run or finalizer failed / stopped abnormally.
    Failed,
    /// Explicitly unsubscribed via `sase bead unfollow`.
    Unfollowed,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct BeadFollowerCommitWire {
    /// Repo display/configured name (empty or omitted for primary).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub repo: Option<String>,
    /// Canonical lowercase hex SHA (7..=40 chars).
    pub sha: String,
    /// Single-line commit subject (capped at 120 chars).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub subject: Option<String>,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct BeadFollowerDiffWire {
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub repo: Option<String>,
    /// Canonical SASE artifact ref (e.g., `file:explicit:<id>`), never a raw filesystem path.
    pub artifact_ref: String,
    pub files_changed: u32,
    pub insertions: u32,
    pub deletions: u32,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct BeadFollowerArtifactWire {
    /// Canonical ref (e.g., `file:explicit:<id>`, `plan:202612/foo.md`).
    pub r#ref: String,
    /// Human-readable canonical label (e.g., `research:202612/topic__gem.md`).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub label: Option<String>,
    /// Kind tag: `markdown`, `image`, `audio`, `plan`, `file`, etc.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub kind: Option<String>,
}

#[derive(Debug, Clone, Default, PartialEq, Eq, Serialize, Deserialize)]
pub struct BeadFollowerSubEvidenceWire {
    #[serde(default = "default_sub_evidence_schema_version")]
    pub schema_version: u64, // = 1
    /// Host verdict/outcome (`done`, `failed`, `finalizer_failed`, `stopped`, etc.).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub outcome: Option<String>,
    /// Optional concise 1-line summary (<= 160 chars) or failure code.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub summary: Option<String>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub commits: Vec<BeadFollowerCommitWire>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub diffs: Vec<BeadFollowerDiffWire>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub artifacts: Vec<BeadFollowerArtifactWire>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub plan_file: Option<String>,
    /// Extra verified refs (URLs or SASE refs, capped at 12 total items per follower).
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub refs: Vec<String>,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct BeadFollowerWire {
    /// Durable agent session name (e.g., `dev-4s.gem`), never a per-turn suffix.
    pub agent: String,
    /// Optional short role label (e.g., `researcher`, `lead`, `linker`, `audit`).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub role: Option<String>,
    pub status: BeadFollowerStatusWire,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub model: Option<String>,
    pub followed_at: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub updated_at: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub ended_at: Option<String>,
    /// Latest run timestamp/ID for this follower session.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub run: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub sub_evidence: Option<BeadFollowerSubEvidenceWire>,
}
```

#### New event operations (`BeadEventOperationWire` / `BeadEventPayloadWire`)

Three minimal, composable event operations (keeping `BEAD_EVENT_SCHEMA_VERSION = 1`):

1. `FollowerAdded { agent, role, model, run }` — idempotent upsert keyed by `agent` (if an existing failed/unfollowed session retries, resets `status` to `Following`, updates `model`/`run`, and preserves `followed_at`!). Also supports a batch helper `register_bead_followers` that stages all swarm followers inside one commit.
2. `FollowerRemoved { agent }` — sets `status = Unfollowed` (keeps the row if it already recorded sub-evidence; omits or marks `unfollowed` in UI so history is never silently erased).
3. `FollowerEvidenceRecorded { agent, status, model, ended_at, run, sub_evidence }` — written by host completion (`origin: Host`) on terminal settlement or failure. Upserts the follower's `status` (`Settled` or `Failed`), `ended_at`, `model`, `run`, and merges/replaces `sub_evidence` for the session (accumulating commits/artifacts across turns of one session). **Explicitly allowed on already-closed beads** when `agent` is already registered in `issue.followers`.

**Critical `sase-core` invariants to maintain:**
- **`crates/sase_core/src/bead/changes/unread.rs`:** Add `FollowerAdded`, `FollowerRemoved`, and `FollowerEvidenceRecorded` to the `return None` ("Never notifies") arm of `classify()`. Zero re-read noise on sibling followers or the assignee.
- **`crates/sase_core/src/bead/events/merge.rs`:** During ID collision relocation (`old_id -> new_id`), rewrite any `bead:<old_id>` inside `sub_evidence.refs` (same pattern as `works_on` and links).
- **Public-store privacy validation:** Reject absolute filesystem paths (e.g., `/home/...`, `/Users/...`, `~/...`) in `sub_evidence` fields at the Rust validation boundary (`validate()`), allowing only canonical SASE refs (`research:`, `plan:`, `file:explicit:`, `stitch:`, `agent:`, `bead:`, `audio:`, `image:`, `diagrams:`), commit SHAs, and `https://` URLs. Never store machine hostnames or raw chat paths in durable bead events.
- **SQLite read-model (`read_model/tail.rs`):** Keep `followers` inside the serialized `row` JSON (no extra index table needed unless `list --followed-by` proves slow; if indexed, add a small `bead_followers(bead_id, agent)` join table in a clean read-model schema bump, mirroring `works_on`!).

---

### 3. Requirement 1: The `Bead Follower` glossary memory strand

File to create (via `/sase_memory_write` in `+sase`, followed by `sase memory init`):
`sase/memory/glossary/bead-follower.md`

```markdown
---
keyword: Bead Follower
aliases:
  - follower
---

A bead follower is a [[glossary:sase-agent]] (or [[glossary:sase-agent-session]]) that
subscribes to a bead without being assigned to it. Every bead has at most one `assignee`
— the owner responsible for recording its return and closing it — while any number of
followers may work alongside the assignee or track the bead's live state. A single agent
may follow multiple beads (even while assigned to a different bead), and cannot follow
the exact bead it is already assigned to.

Followers share the assignee's live-bead change contract: when a person, bridge, or
other agent edits the bead's prose or adds a note, every active follower receives the
same re-read notices (CLI reminders, provider hooks, finalizer and gate refusals, and
monitor follow-up prompts) and must read the change before finishing. Unlike an
assignee, a follower never owns the bead's lifecycle: it does not declare `bead_action`
in `/sase_final`, cannot record the bead's authoritative return, and cannot close it.
Following a bead also does not widen cancel-stop scope on its own — only agents launched
for a bead (including its swarm members) stop when a person cancels it.

When a [[glossary:swarm]] runs for a bead inside an [[glossary:agent-clan]] (such as a
[[glossary:macro-swarm]] or a `sase` block swarm), its single owner is the assignee and
every other member automatically follows the bead, with change baselines seeded at
launch so waiting waves still see mid-swarm edits. When a follower finishes or fails,
host completion records its host-attested sub-evidence (verdict, model, commits, saved
diffs, and registered [[glossary:artifact]] references) on the bead without triggering
re-read notices on peers, enriching `sase bead` views, bead pages, and downstream
integrations such as Obsidian agent pages. Following is declared via repeatable
`%follow:<bead-id>` prompt directives, wired automatically by `sase bead work`, or
managed dynamically with `sase bead follow` and `sase bead unfollow`.
```

**Why this strand is crisp and durable:**
- Directly contrasts **assignee** (lifecycle owner, cardinality 0..1) vs. **follower** (live subscriber + sub-evidence contributor, cardinality 0..N).
- Cross-links existing SASE vocabulary (`sase-agent`, `sase-agent-session`, `swarm`, `agent-clan`, `macro-swarm`, `artifact`).
- Explicitly documents the subtle behavioral rules agents get wrong if left unstated: no `bead_action`, cannot return/close, separate from cancel-stop scope, `T0` baseline seeding, and silent host sub-evidence.

---

### 4. Requirement 2: Representations in `sase bead` output (humans & agents)

The goal is maximum signal-to-noise ratio: show **who**, **state**, **model**, **duration**, **whether they read live changes**, and **what concrete outputs they produced** — aligned cleanly in terminal columns, zero visual noise when a bead has no followers, and machine-readable in JSON.

#### A. `sase bead show <id>` (Human full view) & `sase bead read <id> -r "<why>"` (Agent view)

**1. One-line summary in the header block** (directly beneath `Assignee:`, omitted when 0 followers):

```text
◐ dev-4s · Every agent associated with a swarm launched from a sase block should "follow" that bob task bead!   [IN_PROGRESS]
Type: task · Owner: bryanbugyi34@gmail.com · Project: dev
Assignee: dev-4s.plan
Followers: 7 (4 done · 1 running · 2 waiting)
Size: large
Task type: ◈ bob
```

**2. Aligned `FOLLOWERS` section** (placed right after `RETURN` / `RUNS` and before `DEPENDS ON` / `LINKS` so the full team's status and outputs sit high up beside the owner's return):

*Example 1 — Mid-flight `#research_swarm(plan=true, image=true)` after Bryan added a task update note:*

```text
FOLLOWERS (7 · 4 done, 1 running, 2 waiting)
  ✓ dev-4s.cdx      done      codex/gpt-6.3-astra   6m   read 1/1
      research:202612/bead_followers__cdx.md · file:explicit:a1b2c3d4
  ✓ dev-4s.cld      done      claude/opus           5m   read 1/1
      research:202612/bead_followers__cld.md · file:explicit:e5f6a7b8
  ✓ dev-4s.gem      done      agy/gemini-4-neon     7m   read 1/1
      research:202612/bead_followers__gem.md · file:explicit:9c0d1e2f
  ✓ dev-4s.grk      done      grok/grok-4.7         4m   read 1/1
      research:202612/bead_followers__grk.md · file:explicit:3a4b5c6d
  ● dev-4s.final    running   claude/opus           2m   unread 1
  ◌ dev-4s.image    waiting   codex/gpt-6.3-astra   —    waits on .final
  ◌ dev-4s.linker   waiting   claude/opus           —    waits on .final, .image
```

*Example 2 — Code-fork swarm (`%{%m:opus | %m:sonnet} Fix the cache.`) from `dev-4f`:*

```text
FOLLOWERS (2 · 1 done, 1 failed)
  ✓ dev-9.opus     done     claude/opus     4m   diff: +42/-11 (2 files) · file:explicit:7f8a9b0c
      "Fixed LRU eviction race and added regression test"
  ✕ dev-9.sonnet   failed   claude/sonnet   2m   finalizer_failed · unread 1
```

*Example 3 — Sequential chain (`audit --- fix`):*

```text
FOLLOWERS (1 · 1 done)
  ✓ dev-12.audit   done     claude/opus     3m   sase@a1b2c3d (1 commit) · file:explicit:4d5e6f7a
      sase@a1b2c3d: refactor(cache): split lock acquisition helper
```

**Design details that make this representation both beautiful and genuinely useful:**

- **Measured column alignment:** Measure column widths with `rich.cells.cell_len` (mirroring `_cli_detail_sections_runs.py` for `RUNS`), stripping verbose effort suffixes like `-xhigh` / `@xhigh` only if needed to keep narrow terminals clean (or truncating gracefully above 80 cols).
- **Accessible shape + color vocabulary** (never color alone):
  - `✓` (green): `done` (durably `settled`)
  - `●` (cyan/blue): `running` or `monitoring` (live local overlay)
  - `?` (yellow/amber): `needs_you` (live gate waiting on Bryan!)
  - `◌` (dim): `waiting` / `queued` / `following` (not yet started, or remote/unknown live state)
  - `✕` (red): `failed` / `finalizer_failed`
  - `–` (dim): `unfollowed`
- **Smart progressive disclosure (zero noise on simple cases):**
  - The **change-delivery column** (`read 1/1`, `shown 1/1`, `unread 1` in amber) appears **only** when the bead actually has post-launch must-read changes. Unchanged beads omit it completely.
  - The **wait/monitor hint** (`waits on .final`, `monitoring: just check (4m)`) appears only for active local followers.
  - **Sub-evidence lines** indent 6 spaces beneath the follower row, capped at 4 items per follower (`+N more` when exceeded) so no single follower floods the terminal.
  - **Large-swarm cap:** If a bead has >12 followers, render all active (`running`/`needs_you`/`waiting`) and `failed` rows plus the newest terminal rows up to 12, then `… and N more followers (use --format json for all)`.
- **Agent ergonomics (`sase bead read`):**
  - Canonical SASE refs (`research:...`, `file:explicit:...`, `plan:...`, `stitch:...`) print verbatim so an agent reading the bead can immediately pass them to `sase artifact read`!
  - In `sase bead show`'s interactive pager (`cli_show_batch_render.py`), those refs and `agent:<name>` names automatically become clickable jump targets.
  - Any optional agent-authored summary line is rendered cleanly and safely (quoted/inert in `sase bead read` when `quote_sections_as_data=True`).
- **Delivery lines under `NOTES`:** `sase:src/sase/bead/changes/delivery.py` ALREADY switches to per-agent lines under each note when `len(subscribers) > 1` (`dev-4s.cdx: Read 22:14`, `dev-4s.final: Shown`). To keep `NOTES` concise when a swarm has 6+ followers, collapse uniform states when all finished reading (e.g., `Read by all 5 agents (by 22:18)` instead of 7 separate lines; expand per-agent lines only when states differ or someone hasn't read yet!). **That single UX touch keeps `NOTES` gorgeous even on 8-agent swarms.**

#### B. `sase bead list` / `ready` / `blocked` / `search` (Compact 1-line view)

Add a tiny 3-character follower badge beside `row_badges` / `compact_attachment_suffix` in `sase:src/sase/bead/cli_query_render.py` — omitted completely when `len(issue.followers) == 0`:

```text
◆ ◈ ◐  L dev-4p · Make the mac menu bar capacity counts use the same color gradient... 📎2  ⧖ 2h
◆ ◈ ◐  L dev-4s · Every agent associated with a swarm launched from a sase block...   ◎7  ⧖ 8m
```

- `◎<N>` in dim/cyan when all followers are healthy/done, amber if any follower is `needs_you` (when live), red if any follower has durable status `failed` (e.g., `◎7` or `◎7!` when failed).
- Fits cleanly alongside SASE's existing geometric glyphs (`◆`, `◈`, `◐`, `⧖`, `[+N]`, `[↺N]`, `📎N`).

#### C. `sase bead show/read -f json` (Machine-readable contract)

- **`issue.followers`:** Durable array directly from `IssueWire` (always present when non-empty, or `[]` — follow sparse convention matching `return` / `works_on` or always list like `notes` / `plus_one_evidence`; matching `plus_one_evidence` as an always-present list `[]` makes `jq '.issue.followers[]'` trivial for agents!).
- **`follower_runtime`** (top-level envelope key, omitted when empty): Best-effort local host overlay keyed by follower session name:
  ```json
  "follower_runtime": {
    "dev-4s.final": {
      "live_state": "running",
      "waiting_on": [],
      "monitor": null,
      "unread_changes": 1,
      "shown_changes": 1,
      "read_changes": 0
    }
  }
  ```
- Keeps durable cross-machine bead data (`issue.followers`) cleanly separated from machine-local volatile telemetry (`follower_runtime`), identical to how `issue.notes` separates stored data from `availability`/`local_path` and `changes_since_last_read`.

#### D. Published bead pages (`sase bead pages`) & SASE TUI (`beads_detail.py`)

- **GitHub bead pages (`sase:src/sase/bead_pages/`):**
  - `_ownership_facts`: append `**Followers:** N` when non-empty.
  - `rendering_tables.py`: add a `## Followers` Markdown table (`| Agent | Role | Status | Model | Sub-Evidence |`) with hosted links resolved through `PlanLinkResolver` / `artifact_url`, respecting public-page visibility rules (unresolvable or private refs render as escaped plain text, never broken links).
- **SASE TUI (`sase:src/sase/ace/tui/widgets/artifacts/beads_detail.py`):**
  - Add a `Followers` summary row in `bead_properties_header` and a `## Followers` block in `bead_body_markdown`, reusing the same shared presentation formatter (`sase/bead/follower_presentation.py`) so CLI, pager, and TUI never drift.

---

### 5. Requirement 3: Follower sub-evidence -> transformation -> Obsidian Agent Pages

Let's trace the complete pipeline from follower completion to Bryan's Obsidian vault.

#### Stage 1: Host-harvested sub-evidence on the bead (`sase`)

When any agent turn reaches terminal settlement or terminal failure inside SASE's host completion / finalizer runner (and the session has non-empty `follow_bead_ids` in `agent_meta.json`):

1. **Extract verified session outputs** using the shared session-output collector introduced alongside `dev-4f` Phase `results` (`axe/run_agent_refs.py` / `agent/host_completion.py`):
   - **Verdict / outcome:** `settled` (`done`) vs. `failed` / `finalizer_failed` / `stopped`.
   - **Model & timestamps:** resolved model string, `ended_at` RFC 3339 instant, `run` timestamp.
   - **Commits:** every commit created by this session across primary, linked, and sidecar repos (`repo`, `sha`, single-line `subject`).
   - **Saved proposal diffs** (from `dev-4f` Phase `save`): `repo`, `artifact_ref` (`file:explicit:<id>`), `files_changed`, `insertions`, `deletions`.
   - **Explicit registered artifacts:** every `sase artifact create` snapshot produced by this session (`ref`, `label`, `kind` — e.g., `research:202612/...__gem.md`, `image:...`, `diagrams:...`, `audio:...`).
   - **Plan drafts:** canonical `plan:...` ref if the follower drafted or proposed a plan.
   - **Optional 1-line summary (agent hint, never required):** if the agent explicitly called `sase var set follower_summary "<1 line>"` (or an optional `sase bead follow note <id> "<1 line>"`), attach it (capped at 160 chars, single-line). Never fail or nag if absent!
2. **Write one `FollowerEvidenceRecorded` event (`origin: host`)** to each followed bead via the hidden/machine bead-store write lane (`writable_bead_store_for_machine` or existing bead mutation path).
   - Because `origin: host` and `FollowerEvidenceRecorded` is non-notifying in `unread.rs`, sibling followers and the assignee are never interrupted.
   - If the followed bead is already closed, the write still succeeds for already-registered followers (capturing trailing `.image` / `.audio` / `.linker` outputs cleanly).
   - Failure to write sub-evidence logs a warning and **never** fails the agent's own completion (fail-open, matching `decisions:live-bead-not-snapshot`).

#### Stage 2: Transformation & link enrichment (`sase-bob`)

During `sase-bob`'s `harvest` stage (and during a bounded post-return check while any registered follower on the bead is still `following` — e.g., `.linker`/`.image` finishing alongside `.plan`):

1. **Read `bead.followers`** from `BeadRecord` (durable) + overlay live status from `lookup_task_swarm` / `lookup_research_clan` when the swarm is still active.
2. **Transform each follower into an Obsidian-ready `FollowerEntry`:**
   - **Role & display name:** short readable agent name (`dev-4s.gem`), optional role when informative (`researcher`, `lead`, `linker`, `image`, `audio`, `audit`).
   - **Status:** normalized to Bob's closed follower state set (`running`, `waiting`, `needs_you`, `done`, `failed`, `unfollowed`).
   - **Model & duration:** concise model label (`claude/opus`, `agy/gemini-4-neon`, `codex/gpt-6.3-astra`), computed wall duration (`6m`, from `followed_at`/`launched_at` to `ended_at` when known).
   - **Curated sub-evidence items (max 5 per follower, deduplicated):**
     - Prefer canonical human-readable labels over raw opaque IDs: if an artifact has both `label: "research:202612/...__gem.md"` and `ref: "file:explicit:9c0d1e2f"`, render `research:202612/...__gem.md` as the display text rather than emitting two redundant bullets!
     - Format commits as `<repo>@<short-sha> — <subject>` (or `<short-sha> — <subject>` for primary repo).
     - Format saved diffs as `Saved diff (<repo>, +42/-11, 2 files) · file:explicit:<id>`.
     - Include optional `summary` line when present.
   - **Moved research-draft link repair (crucial `#research_swarm` polish!):**
     - Independent researchers register `research:202612/<draft_stem>__gem.md` before `.final` moves the file into `202612/<topic>/<topic>__gem.md`.
     - When `sase-bob` knows the swarm's canonical report directory (`<YYYYMM>/<topic>/`, from `.final` or `.linker`'s report or `bead.return_record`), it tries resolving the moved path `research:<YYYYMM>/<topic>/<topic>__<suffix>.md` whenever the original draft label resolves as `missing`! Result: **every researcher's draft report gets a live clickable `[open ↗](https://github.com/...)` link in Obsidian instead of `not found`!**
3. **Batch-resolve all follower URLs in ONE `sase artifact resolve` call:**
   - Reuse `sase-bob:src/bob_sase/evidence_links.py` (`prepare_evidence` + `EnrichmentBudget`, fail-open to plain strings on timeout/error): resolve both each follower's `agent:<name>` page URL (giving `[agent ↗](URL)`) and every sub-evidence commit/document ref (giving `[open ↗](URL)` / `[open in PROJECT ↗](URL)`).
4. **Enforce privacy & change detection:**
   - Never pass local paths; respect `request.visibility`; hash/compare the transformed followers payload against the last written payload so unchanged ticks make **zero** vault writes (`bob agents update` stays byte-identical on replay!).
5. **Write to Bob via capability-checked `bob agents update`:**
   - Pass `--followers-json @<tmpfile>` (and `--host-followers <N>` or derived automatically by `bob-cli` from the JSON array, just like `evidence` count is derived from `--evidence-json`!).
   - Probe `bob agents update --help` for `--followers-json`; on an older `bob`, skip the flag cleanly (fail-open, matching `--evidence-json` link downgrade in `evidence_links.py`).

#### Stage 3: Obsidian Agent Page & Agent Card rendering (`bob-cli` + `bob-plugins`)

**In `bob-cli` (`src/native/agents/model.rs`, `note.rs`, `cli.rs`):**

1. **Sparse frontmatter key (1 scalar key — respects `fact_value()`'s scalar-only rule!):**
   - Add `host_followers` (`Option<u32>`) to `FRONTMATTER_KEYS` and `DISPATCH_KEYS` (derived automatically as the follower count whenever `--followers-json` is provided, cleared when empty — exactly like `evidence: <count>`!).
   - Single-agent notes never write `host_followers` and remain **byte-for-byte identical**.
2. **New managed-region section `**Followers (N)**`** (sits between `**Evidence (N)**` and `**Requested changes**` / `**Timeline**` inside `<!-- bob:agent:begin v1 -->` ... `<!-- bob:agent:end -->`):

*Obsidian Agent Page mockup for a completed `#research_swarm(plan=true, image=true)` (`agents/2026/dev-4s.md`):*

```markdown
---
parent: "[[sase_bob]]"
agent: dev-4s
run: e918002fa39d
task: "[[sase_bob#^bob-bead-followers]]"
project: dev
mode: research
origin: dispatch
state: review
...
outcome: done
summary: Proposed hybrid bead-follower design across sase-core, sase, sase-bob, and bob-cli
verify: Read the consolidated report and approve the epic plan
evidence: 2
content: agent-authored
request: e918002fa39d
bead: dev-4s
host_outcome: completed
host_commits: 1
host_artifacts: 2
host_followers: 7
---
<!-- bob:agent:begin v1 -->
> [!success] ✓ Review · since 2026-12-30 22:45
> **Outcome:** done
> **Summary:** Proposed hybrid bead-follower design across sase-core, sase, sase-bob, and bob-cli
> **Verify:** Read the consolidated report and approve the epic plan

**SASE block**

```sase
#research_swarm(lead_model=@xxlarge,gemini=true,image=true,image_model=codex/gpt-6.3-astra,grok=true,plan=true):: ...
```

**Evidence (2)**

- file:explicit:ab12cd34
- research:202612/bead_followers/bead_followers.md · [open ↗](https://github.com/bugyi-life/dev--research/blob/main/202612/bead_followers/bead_followers.md)

**Followers (7)**

- ✓ **dev-4s.cdx** · `codex/gpt-6.3-astra` · 6m · [agent ↗](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202612/dev-4s.cdx.md)
  - research:202612/bead_followers/bead_followers__cdx.md · [open ↗](https://github.com/bugyi-life/dev--research/blob/main/202612/bead_followers/bead_followers__cdx.md)
- ✓ **dev-4s.cld** · `claude/opus` · 5m · [agent ↗](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202612/dev-4s.cld.md)
  - research:202612/bead_followers/bead_followers__cld.md · [open ↗](https://github.com/bugyi-life/dev--research/blob/main/202612/bead_followers/bead_followers__cld.md)
- ✓ **dev-4s.gem** · `agy/gemini-4-neon` · 7m · [agent ↗](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202612/dev-4s.gem.md)
  - research:202612/bead_followers/bead_followers__gem.md · [open ↗](https://github.com/bugyi-life/dev--research/blob/main/202612/bead_followers/bead_followers__gem.md)
- ✓ **dev-4s.grk** · `grok/grok-4.7` · 4m · [agent ↗](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202612/dev-4s.grk.md)
  - research:202612/bead_followers/bead_followers__grk.md · [open ↗](https://github.com/bugyi-life/dev--research/blob/main/202612/bead_followers/bead_followers__grk.md)
- ✓ **dev-4s.final** · `claude/opus` · 9m · [agent ↗](https://github.com/bugyi-life/dev--agents/blob/main/prompts/202612/dev-4s.final.md)
  - research:202612/bead_followers/bead_followers__final.md · [open ↗](https://github.com/bugyi-life/dev--research/blob/main/202612/bead_followers/bead_followers__final.md)
- ✓ **dev-4s.image** · `codex/gpt-6.3-astra` · 3m
  - image:202612/bead_followers/bead_followers_infographic.png · [open ↗](https://github.com/bugyi-life/dev--research/blob/main/202612/bead_followers/bead_followers_infographic.png)
- ✓ **dev-4s.linker** · `claude/opus` · 4m
  - research:202612/bead_followers/bead_followers.md · [open ↗](https://github.com/bugyi-life/dev--research/blob/main/202612/bead_followers/bead_followers.md)

**Timeline**

- *2026-12-30 21:55* — claimed · picked up
- *2026-12-30 21:56* — running
- *2026-12-30 22:45* — review
<!-- bob:agent:end -->

## Notes
```

*And for a code-fork swarm (`%{%m:opus | %m:sonnet} Fix the cache.`):*

```markdown
**Followers (2)**

- ✓ **dev-9.opus** · `claude/opus` · 4m
  - Saved diff (`+42/-11`, 2 files) · `file:explicit:7f8a9b0c`
  - *Summary:* Fixed LRU eviction race and added regression test
- ✕ **dev-9.sonnet** · `claude/sonnet` · 2m · `finalizer_failed`
```

3. **Safety & contract guarantees in `bob-cli`:**
   - Every agent-authored string (agent name, role, model, summary, sub-evidence item text) passes through Bob's existing inert boundary (`inert_single_line` / `inert_line_body`), preventing `#task`, `[k:: v]`, `[[wikilink]]`, `<% %>`, or `^id` injection.
   - Every link object (`agent_link` or sub-evidence `link`) is validated against `agents.evidence_link_hosts` (HTTPS only, default `[github.com]`); invalid URLs degrade to plain inert text with a warning.
   - `parse_region` in `note.rs` adds `Section::Followers` cleanly (parsing `- <glyph> **<agent>**...` and nested `  - <item>` lines, round-tripping byte-identically on no-op updates, and exposed in `bob agents show -f json` as a `followers: [...]` array!).
   - `clear_failed_result` on `--resume` preserves or clears followers cleanly according to whether the resumed run supplies a fresh `--followers-json`.

**In `bob-plugins` (`plugins/bob-ledger-tools/src/142n-agent-card-model.js`):**
- In `agentCardHostFacts(facts)`: when `facts.hostFollowers > 0`, add `7 followers` to the **Host-attested** strip (zero extra file I/O; read from Obsidian's metadata cache!).
- In `buildAgentCardElement`: add a collapsible `<details class="bob-agent-card-followers">` drawer right above `History` (toggled with `f`), parsed lazily from the managed region's `**Followers (N)**` section using the exact same fence-aware parser pattern as `agentCardHistory(text)`. Bryan can inspect every swarm member's verdict, model, and sub-evidence right from the Agent Card without even leaving his task note!

---

### 6. Requirement 4: Live bead re-read parity for followers

Every piece of SASE's live-bead re-read pipeline (`plan:202612/bead_change_messages.md`) generalizes cleanly from **1 assigned bead** to **1 assigned bead + 0..8 followed beads**:

| Component | File(s) in `sase` | Required change |
| --- | --- | --- |
| **Bead resolution** | `src/sase/assigned_bead.py` (or sibling `tracked_beads.py`) | Keep `resolve_assigned_bead_id()` strictly for the assigned bead (`SASE_PHASE_BEAD_ID` / `SASE_BEAD_ID`). Add fast, stdlib-only `resolve_followed_bead_ids()` (reading `SASE_FOLLOW_BEAD_IDS` + `agent_meta.json["follow_bead_ids"]`) and `resolve_tracked_bead_ids()` (assigned first, then followed, deduplicated). |
| **Session tracking** | `src/sase/bead/changes/session.py` | Add `current_change_sessions()` and `run_change_sessions(artifacts_dir)` returning `tuple[BeadChangeSession, ...]` (1 per tracked bead). Keep `current_change_session()` for single-assigned callers. `start_change_session()` seeds baselines for *all* tracked beads (no-op if already seeded at `T0`!). |
| **Launch-time baseline (`T0`)** | `src/sase/bead/cli_work_task.py` / `work_sase_swarm.py` | Right after compiling a swarm prompt from `issue`, seed `change_ledger` baselines for **every** planned swarm member (owner + all followers) with the snapshot's `event_ids`. Because `sase-core` uses earliest-seed-wins, waiting Wave 2/3 agents wake up with any post-`T0` edit already marked unread! |
| **Fast CLI stderr reminder** | `src/sase/main/bead_change_reminder.py` | Loop over `resolve_tracked_bead_ids()` (2 tiny JSON reads per bead, stdlib-only). Print one compact `◈ BEAD CHANGED · <bead_id> · N unread changes` block per bead with unread changes, each naming its exact `sase bead read <bead_id> -r "Review bead changes"` command. |
| **Claude `PostToolUse` hook** | `src/sase/llm_provider/_claude_bead_change_hook.py` | Mirror `resolve_tracked_bead_ids()` in stdlib-only Python and emit combined `additionalContext` for every tracked bead with newly unread changes. |
| **Audited read clearing** | `src/sase/bead/changes/reads.py` | `begin_change_read(requested_ids)` snapshots **every** tracked bead that `requested_ids` may name (so `sase bead read b1 b2 -r "..."` clears both in one command!). Attach `Changed since your last read` banners to every matched entry in `show_changes()`. |
| **Turn-ending refusals** | `src/sase/bead/changes/gates.py` | `refuse_unread_changes()` checks all tracked sessions. Refuses `sase final submit`, `sase final prepare`, `sase monitor start`, and `sase plan propose` if *any* assigned or followed bead has unread changes. For `sase bead close`, refuses closing any tracked bead that has unread changes (and non-owner close guard already refuses followers from closing). |
| **Finalizer context & recovery** | `src/sase/finalizers/bead_changes.py`, `bead_change_recovery.py` | `bead_changes_context()` reports unread/read changes across all tracked beads (preserving the single-bead schema when 1 bead is tracked, and adding a `beads: [...]` list when >1). `settle_bead_changes()` takes cutoffs across all tracked beads and runs one combined `bead_change_recovery` turn listing every bead with unread changes. |
| **Monitor follow-ups & prepared completion** | `src/sase/monitor/followup.py`, `host_completion_run.py`, `host_completion_execute.py` | Check `run_change_sessions(artifacts_dir)` across all tracked beads so a follower waiting on a monitor or prepared completion sees unread notes on its followed bead(s) immediately on resume/pre-commit. |
| **Failed/crashed cutoff sealing** | `sase/axe/run_agent_exec.py` (terminal `finally` / failure cleanup) | When a run ends terminally (crash, failure, cancel-stop) without entering `start_finishing()`, seal its change-ledger `cutoff` to empty/current unread set so `sase-bob`'s `note_reads_in_store` never treats a dead follower as permanently `saved` (unread). |
| **Author feedback & monitor interrupts** | `src/sase/bead/changes/outlook.py`, `interrupt.py` | `outlook.py` already handles multiple active subscribers per bead — enrich `_bead_agent_outlooks` to include `issue.followers` (so even a waiting Wave 2 follower appears cleanly as `"Agent dev-4s.final will see this when its next turn starts."`, not invisible!). Update `interrupt.py` (`sase bead note -i`) to discover active monitors across assignee + followers: interrupt the sole active monitor or all active monitors on that bead, reporting each stopped monitor clearly. |
| **Naming cleanup** | `src/sase/bead/changes/followers.py` | Clarify that `bead_change_subscribers(bead_id)` returns all change-tracked sessions (assignee + followers), keeping `bead_followers` as a deprecated alias for backward compatibility with existing `sase-bob` versions until `sase-bob` migrates. |

---

## Recommended solution & phased roadmap

### Recommended design summary

Adopt the **Hybrid Durable-Bead + Live-Overlay Follower Architecture**:

1. **Clear ontology (`glossary:bead-follower`):** Assignee (0..1, owns lifecycle & authoritative return) vs. Bead Follower (0..N per bead, 0..8 per agent, subscribes to live changes and contributes host-attested sub-evidence) vs. Launch Bead (cancel-stop scope).
2. **Three intuitive ways to follow:**
   - Automatic at `sase bead work` launch for every non-owner member of declared swarms (`#research_swarm`) and arbitrary `sase` block swarms (`dev-4f`), with `T0` baseline seeding.
   - Repeatable `%follow:<bead-id>` / `%follow(<bead-id>, role=<role>)` prompt directive.
   - Dynamic `sase bead follow` / `sase bead unfollow` CLI commands.
3. **Rust-owned durable bead model (`sase-core`):** Additive `followers: Vec<BeadFollowerWire>` on `IssueWire` + 3 non-notifying event operations (`FollowerAdded`, `FollowerRemoved`, `FollowerEvidenceRecorded`), validating public-safe canonical refs only and allowing `origin: host` sub-evidence writes on already-closed beads for already-registered followers.
4. **Automatic host-harvested sub-evidence:** Captured in host finalization for **all** followed beads (reusing `dev-4f`'s session-output collector), recording verified commits, saved diffs, explicit artifacts, plan drafts, verdict, model, and timestamps — plus optional 1-line agent summary hint — with zero extra ceremony required from follower agents.
5. **High-signal, concise views everywhere:**
   - `sase bead show/read`: 1-line header roll-up (`Followers: 7 (4 done · 1 running · 2 waiting)`), aligned `FOLLOWERS` section with glyphs, model, duration, live delivery status, and indented sub-evidence refs, collapsed uniform note-delivery lines, `◎N` compact badge in `sase bead list`, durable + runtime JSON split, GitHub bead pages table, and SASE TUI pane.
   - Obsidian (`bob-cli` + `sase-bob` + `bob-plugins`): sparse `host_followers` frontmatter count, inert & host-resolved `**Followers (N)**` managed-region section (including moved `#research_swarm` draft link repair), and a collapsible `Followers (N)` drawer (`f`) on the Obsidian Agent Card.

### Suggested implementation phases

This design ships incrementally with clean vertical slices and **does not block on `dev-4f`**:

| Phase | Repository | Deliverable |
| --- | --- | --- |
| **1. Core schema & events** | `sase-core` | Add `BeadFollowerWire`, `BeadFollowerSubEvidenceWire`, `FollowerAdded` / `FollowerRemoved` / `FollowerEvidenceRecorded` events, reducer, public-safe ref validation, `merge.rs` remapping, and `unread.rs` non-notifying arms. |
| **2. Glossary & directive + CLI follow** | `sase` | Ratchet `sase-core` pin; add `glossary/bead-follower.md` via `/sase_memory_write` + `sase memory init`; add repeatable `%follow` directive, `SASE_FOLLOW_BEAD_IDS` / `follow_bead_ids` propagation & `env_hygiene` scrubbing, and `sase bead follow` / `unfollow` / `list --followed-by`. |
| **3. Live re-read parity & `T0` baselines** | `sase` | Generalize `bead/changes/` (`current_change_sessions`, `reads.py`, `gates.py`, `bead_change_reminder.py`, `_claude_bead_change_hook.py`, `bead_change_recovery.py`, `monitor/followup.py`, `outlook.py`, `interrupt.py`), seed `T0` baselines on swarm launch, and seal cutoffs on failed/crashed followers. |
| **4. Swarm wiring & host sub-evidence** | `sase` (+ `sase-research-artifacts` optional roles) | Wire `work_sase_swarm.py` (and `dev-4f` swarm compiler when present) to auto-follow non-owner members in one batch launch commit; record host-attested `FollowerEvidenceRecorded` (`origin: host`) in host finalization for all followed beads. |
| **5. `sase bead` presentation** | `sase` | Implement `follower_presentation.py`, header roll-up, aligned `FOLLOWERS` section, collapsed uniform note-delivery lines, `◎N` list badge, JSON `follower_runtime`, GitHub `bead_pages` `## Followers` table, and SASE TUI `beads_detail.py` integration. |
| **6. Obsidian Agent Note contract** | `bob-cli` | Add sparse `host_followers` frontmatter key, `Section::Followers` (`**Followers (N)**`) in `note.rs` with inert boundary & link allowlist, `--followers-json` on `bob agents update -O dispatch`, `bob agents show -f json` output, and `docs/agents.md` update. |
| **7. Bridge transform & harvest** | `sase-bob` | Read `bead.followers`, transform & deduplicate sub-evidence, batch-resolve `agent:` and sub-evidence URLs via `sase artifact resolve` (with `#research_swarm` moved-draft repair), handle trailing post-return followers, and write via capability-checked `--followers-json`. |
| **8. Obsidian Agent Card drawer** | `bob-plugins` | Display `N followers` in `agentCardHostFacts` and add collapsible `Followers (N)` drawer (`f`) in `142n-agent-card-model.js` / `271l-plugin-agent-card.js`. |

### Open choices with recommended defaults (for the lead / planner)

1. **Optional agent summary hint (`sase var set follower_summary` vs. host-only):** *Recommended default:* ship host-attested sub-evidence first (commits, saved diffs, explicit artifacts, plan drafts, verdict, model, duration) and accept an optional `follower_summary` output variable if set (<=160 chars), without adding any new required prompt instructions.
2. **Multi-monitor `sase bead note -i`:** *Recommended default:* when a person adds `-i` to a note and multiple active followers/assignees are waiting on monitors for that bead, interrupt all active monitors on that bead and report each stopped command; add an optional `--agent <name>` filter to narrow to one.
3. **Late follower updates to Obsidian after owner returns:** *Recommended default:* let `sase-bob` harvest keep polling `bead.followers` briefly after `review` (e.g., for up to 30 minutes while any registered follower is still `following`, without changing the note's `review` state or timeline) so trailing `.image` / `.audio` / `.linker` outputs land on the Obsidian Agent Page automatically.
