# Swarms in SASE Blocks: Architecture, Critique, and Recommended Design

[sase](https://github.com/sase-org/sase/tree/b71b8f12ca40557da7c66206d70eac1d1f2fa857) · [sase-core](https://github.com/sase-org/sase-core/tree/a30b832148033f957d0d21cd79022d0734f8386f) · [sase-bob](https://github.com/bobs-org/sase-bob/tree/b56aa123ed40d2d6e81b570cd450f67037689b38) · [bob-cli](https://github.com/bobs-org/bob-cli/tree/525aa8ab516fdfa1c6131a202cd9ca0c19d78c8e) · 2026-12 · Researcher `gem` draft

## Bottom Line

**Build it — strongly recommended.** Supporting general SASE swarms (`---`, `%{...}` / `%alt`, and arbitrary macro swarms like `#reads`) inside Bob task `sase` blocks is a high-leverage upgrade that removes the awkward cliff between single workers and `#research_swarm`. Dropping `%dispatch` and `%repeat` cuts out the heaviest cross-machine and loop-tracking complexity that pushed the earlier feasibility study (`research:202612/bob_macro_agnostic_recipes.md`) to **xlarge**, bringing a clean, full-featured implementation down to **large** (deliverable in three vertical slices: **small** + **medium** + **large**).

However, **ending with a parallel fork is not the only blocker**. Five other concrete blockers exist in today's code across `sase-core`, `sase`, and `sase-bob`:

1. **Task brief injection vs. bead ownership:** Every swarm member needs task context, while **strictly one** terminal owner may hold `SASE_BEAD_ID`, record `sase bead return` / `sase bob answer`, and close the bead.
2. **Graph sinks vs. naive final-wave detection (plus the bare `%wait` fan-out trap):** A single-agent final wave can still leave an unawaited parallel branch orphaned; ownership must be decided by **terminal DAG sinks** (`out-degree == 0`), and bare `%wait` after a `%{...}` segment currently binds only the *last* variant rather than the whole segment.
3. **Bead-scoped clan namespacing & local `%id`:** `sase-core` currently forbids `%id`/`%clan` and errors on multiple `%model` directives across a block. Swarms need per-slot model validation and local `%id:<name>` support automatically namespaced into one deterministic bead clan `<bead_id>` so parallel tasks never collide and retries reuse completed slots cleanly.
4. **Concurrent writers and `#plan` gate explosion:** Two parallel branches editing the primary repo will race on `main` unless multi-sink fork branches default to `SASE_COMMIT_METHOD=create_proposal` (primary repo only). Likewise, `%{%m:opus | %m:codex} #plan` will spawn competing `PlanApproval` gates unless top-level `#plan` is hoisted to the consolidator.
5. **Generalized clan harvest & structured consolidator handoff (`wait.agents`):** Today both `sase`'s `host_completion` (`lookup_research_clan`) and `sase-bob`'s `harvest.py` hard-code `.final`/`.plan`/`.linker` research clans. Without a generalized `lookup_clan()`, non-research swarms will stall as `Queued` when an upstream branch fails or asks a human question. And without a structured `wait.agents` runtime namespace exposing diffs, commits/PRs, artifacts, vars, plans, and chats per waited agent, a consolidator macro has to guess what each forked branch produced.

**Zero breaking changes are required in `bob-cli`.** Because `bob-cli` already treats `sase` blocks as opaque UTF-8 (`decisions:task-owned-sase-blocks`), isolates child fences in capture before parsing, and keeps `AgentMode` (`direct | plan | research | manual`) focused on delivery semantics with a free-text `progress` field, the entire feature lands cleanly in `sase-core`, `sase`, and `sase-bob`.

---

## Critique of the Plan

### What the Proposal Gets Right

- **Framing the feature around SASE's own swarm semantics** (not inventing a Bob-only orchestration DSL) aligns with `decisions:task-owned-sase-blocks` and the core recommendation of `bob_macro_agnostic_recipes.md`: reuse SASE's real prompt expansion planner instead of adding macro-by-macro special cases.
- **Explicitly excluding `%dispatch` and `%repeat`** is the single highest-ROI scope cut possible. Both are slated for removal, and together they account for almost all of `dev-2a`'s Step 4 complexity (remote writer authority, cross-host cancellation, dynamic `STOP` short-circuiting).
- **Appending a configurable consolidator macro for forked tails** is an elegant, SASE-native solution. It mirrors the proven `.final` pattern from `#research_swarm` and `#reads`, lets power users write domain-specific consolidators, and guarantees the single-owner bead invariant even for one-line blocks like `%{%m:opus | %m:codex}`.
- **Adding a `swarm` glossary strand** closes a real vocabulary gap: `sase` currently defines `Macro Swarm`, `Agent Clan`, `Clan Wave`, and `Sase Agent Session`, but has no top-level term for the user-facing prompt/launch concept.

### Where the Original Assumption Falls Short (5 Hidden Blockers)

The task brief states: *"I think the only thing really holding us back from this one is that not every swarm end with a single-agent wave."* Code inspection across all five repos shows five additional load-bearing issues that must be solved together or the feature will feel fragile:

1. **Silent work loss and silent guard stripping exist today.**
   In `sase/src/sase/bead/work_sase_block.py` and `sase-core/crates/sase_core/src/editor/sase_block/analyze.rs`:
   - `analyze.rs:611` only recognizes `swarm`-tagged macros as swarms (and errors with `missing_task_dispatch` if they lack `task_dispatch`). Untagged multi-segment macros slip into single-worker compilation and silently drop segments 2..N.
   - `analyze.rs:781-815` (`push_model_diagnostics`) counts `%model`/`%m` across the *entire* block rather than per launch unit, so `%{%m:opus | %m:sonnet}` and two-stage `%m:opus --- %m:sonnet` both fail with `multiple_models_in_sase_block`.
   - Runtime `%if::` script guards and `%proc` units currently pass directive extraction and get stripped, launching unguarded agents on `launch_planned_bead_work_agents` (`work_sase_block.py` / `launch_cwd_bead_work.py`).

2. **"Single-agent final wave" is not equivalent to "single terminal owner."**
   In `sase-core/crates/sase_core/src/clan_waves.rs`, a DAG with `A → B` and an independent branch `C` layers as Wave 1 = `{A, C}`, Wave 2 = `{B}`. The final wave has one agent (`B`), yet `C` is never awaited by `B`. Treating `B` as the sole owner lets `B` close the bead while `C` is still running or failed. The exact graph condition is **terminal sinks** (`S = {u ∈ V | out-degree(u) == 0}`): in any finite DAG, `|S| == 1` if and only if that unique sink transitively waits on *every* other unit.

3. **Bare `%wait` after `%{...}` is a major footgun.**
   Today in SASE (`sase/src/sase/agent/multi_prompt_launch_execution.py:551-557` and `docs/reference/macros/multi-agent-prompts.md:18`), bare `%wait` in segment 2 after a `%{a | b}` fan-out in segment 1 sets `previous_agent_name = last_planned_name` — waiting *only* for `b` and leaving `a` unawaited. Anyone writing:
   ```text
   %{%m:opus | %m:sonnet}
   Analyze the bug.
   ---
   %wait
   Pick the best analysis and fix it.
   ```
   will intuitively expect `%wait` to wait for **both** models. Without fixing bare `%wait` across fanned-out predecessors, this natural recipe silently orphans `opus` (or surprises the user by injecting an unwanted consolidator over `{opus, seg2}`).

4. **Parallel branches editing code or proposing plans will collide unless guarded.**
   Each SASE agent gets an isolated numbered workspace (`Sase Workspace`), so parallel branches do not corrupt each other's working directory on disk. Collision happens at `/sase_final`:
   - **Code edits:** Without a rollover macro, `builtin@commit` runs `sase stitch create` (`create_commit`) on the default branch. Two parallel branches completing a coding task race to push to `main`, causing non-fast-forward conflicts or landing half-baked competing edits before the consolidator even starts.
   - **Plans:** If a user writes `%{%m:opus | %m:codex} #plan`, expanding `#plan` into both branches launches two competing `PlanApproval` gates (and potentially two coders), and a session-level `%wait` on either branch stays parked until its coder finishes (`directive-launch.md`).

5. **`sase-bob` harvest and `sase` host completion are hard-coded to research swarms.**
   - `sase/src/sase/agent/_host_completion_research.py:55-56` hard-codes `lead_name = f"{clan_name}.final"` and `expected_linker_name = f"{clan_name}.linker"`.
   - `sase-bob/src/bob_sase/enforcement.py:349-413` (`map_research_note`) fails any research clan that doesn't register a canonical `research:<YYYYMM>/<name>/<name>.md` artifact.
   - `sase-bob/src/bob_sase/harvest.py:1558` only inspects clans when `request.mode == "research"`. In `direct` or `plan` mode, harvest polls only the bead owner (`_worker_agent_for`). If an upstream branch crashes or raises a `/sase_questions` gate while the owner is `WAITING`, the Obsidian Agent Card stays stuck on `Queued` instead of showing `Running (1/2)`, `Needs You`, or `Failed`.

### Alternatives Considered (and Why Not)

- **Alternative 1: Require `task_dispatch:` frontmatter on every swarm macro.**
  *Rejected.* Forces boilerplate on every personal macro like `#reads`, cannot represent handwritten `---` or `%{...}` blocks at all, and forces `delivery_kind` expansion for every workflow flavor. Keep `task_dispatch` strictly as an **opt-in specialization** for macros with custom delivery contracts (like `#research_swarm`'s mandatory canonical report publication and linker/media options).
- **Alternative 2: Always append a consolidator to *every* swarm (even those ending in a single agent).**
  *Rejected.* Wastes a full LLM turn and degrades output quality via double-summarization on swarms that already built their own sink — such as `#reads` (which already ends in `final`), `#research_swarm`, or a handwritten `Investigate --- %wait Implement` pipeline.
- **Alternative 3: Add a new `swarm` value to `bob-cli`'s `AgentMode` enum.**
  *Rejected.* Conflates *execution topology* (single vs. swarm) with *delivery contract* (`direct` vs. `plan` vs. `research`). A swarm can deliver a direct answer/code change, a plan/epic, or a canonical research report. Keeping `AgentMode` unchanged avoids breaking `bob-cli`, Obsidian plugin cards, and `bob agents` JSON contracts.

---

## Glossary: Adding the `Swarm` Memory Strand

Auditing `sase`'s glossary (`sase memory read -p sase roster:glossary`) confirms **there is currently no `swarm` strand** among its 74 terms — only `Macro Swarm`, `Agent Clan`, `Clan Wave`, `Agent Hood`, `Agent Tribe`, `Sase Agent`, and `Sase Agent Session`.

Recommended new strand at `sase/memory/glossary/swarm.md` (with `macro-swarm.md` updated to cross-link `[[glossary:swarm]]`):

```markdown
---
title: Swarm
aliases: [agent swarm]
---

A swarm is any single prompt accepted by SASE whose expansion launches two or more
[[glossary:sase-agent]] instances (single-turn agents or [[glossary:sase-agent-session]]
chains) from one dispatch — through top-level `---` segment separators, `%{...}` /
`%alt` alternations, a [[glossary:macro-swarm]], or a project-tag cluster.

A swarm is a prompt- and launch-time concept; at runtime its members are typically
grouped in an [[glossary:agent-clan]] whose `%wait` edges form [[glossary:clan-wave]]
layers. A single agent session whose sequential turns grow over time (such as
`--plan` → `--code`, monitors, or gate follow-ups) is not a swarm.
```

---

## Scope and Justified Requirement Adjustments

### Taxonomy: What Counts as a Supported Swarm vs. Explicit Exceptions

| SASE Construct | Supported in SASE Blocks? | Behavior & Rationale |
|---|---|---|
| Declared `task_dispatch` swarms (`#research_swarm`) | **Yes (preserved)** | Keeps existing `research` mode, `research_linker`, canonical report verification, and `plan=true` ownership. |
| Raw `---` multi-agent prompts | **Yes** | Supports YAML frontmatter (`macros:`, defaulted `input:`), `%wait`, bare `%wait`, local `%id`, `agents[...]`, `wait_chats`, `wait.artifacts`, `wait.agents`. |
| `%{a \| b}` / `%alt` / `%(a, b)` alternations | **Yes** | Covers multi-model (`%{%m:opus \| %m:sonnet}`), single-branch with/without (`%{extra}`), named/correlated branches, nested alternations, and Cartesian products. |
| Undeclared / custom macro swarms (`#reads`, user `.md` macros with `---`) | **Yes** | Expands via SASE's shared planner (sole, embedded, recursive). Fixes `dev-2a`'s silent segment drop. |
| Static `%if(should_run=...)` | **Yes** | Evaluated at compile time (`fanout.rs`). Refuses fail-closed (`empty_swarm`) if 0 segments survive. |
| In-batch sequential sessions (`%id:a --- %id(rev, session=a)`) | **Yes** | Scoped as `<bead_id>.a` and `<bead_id>.a--rev`; counts as 1 session under clan `<bead_id>`. |
| `%dispatch` (remote machines) | **Excluded (per brief)** | Slated for deletion. Machine selection remains on the Bob fence opener (` ```sase @<machine> `). |
| `%repeat` / `%r` | **Excluded (per brief)** | Slated for deletion. Continues to refuse fail-closed. |
| Multi-project fan-out (`+a +b`, `%{+a \| +b}`) | **Exception — Refuse (v1)** | Breaks Bob's 1-task → 1-bead → 1-project routing and fail-closed `VisibilityResolver` boundary. Use separate tasks or `/sase_repo`. |
| Runtime `%if::` script guards & `%proc` units | **Exception — Refuse (v1)** | Executes arbitrary host code at admission time, bypasses `launch_planned_bead_work_agents`, and can dynamically leave 0 agents to deliver the bead. Must refuse fail-closed (fixing today's silent strip). |
| Standalone YAML workflows (`#!name`) | **Exception — Refuse (v1)** | No `prompt_part`; can loop arbitrarily or run zero agents. Inline YAML workflows *with* `prompt_part` (`#commit`, `#pr`, `#propose`, `#bob`) remain fully supported. |
| Defaultless frontmatter `input:` / raw placeholders | **Exception — Refuse** | Bob dispatch is non-interactive (`--yes-to-all`). Fail closed at preview/intake naming the missing inputs. |
| Swarms + `#for:<bead>` | **Yes (guarded)** | Preserves `#for` single-project routing; only the single terminal owner works/closes the `#for` bead. |

### Explicit Adjustments Recommended to the Brief

Calling out every adjustment from the original notes clearly:

1. **Use DAG terminal sinks (`out-degree == 0`), not "final clan wave size," to decide when to append the consolidator.** Prevents orphaned parallel branches when one branch is deeper than another (`A → B` alongside unawaited `C`).
2. **Fix bare `%wait` after a fanned-out segment to bind ALL slots of the preceding segment** (rather than only the last slot). Makes `%{%m:opus | %m:sonnet} ...\n---\n%wait\nSynthesize...` behave intuitively without manual `%id` bookkeeping.
3. **Allow local `%id:<name>` inside swarm SASE blocks (while keeping `%clan`, `%id:!<name>`, and `%id(..., bead=...)` reserved)**, automatically namespacing every member into clan `<bead_id>` and preserving local keys in `agents[...]`. Without local `%id`, users cannot author diamond DAGs or read `agents["step1"].var` in handwritten `---` blocks.
4. **Default non-owner parallel fork branches (when a consolidator is appended) to `SASE_COMMIT_METHOD=create_proposal` on the primary repo** (configurable via `bob_sase.swarms.branch_commit_mode: propose | readonly | allow_commit`), unless a branch explicitly specifies `#commit`, `#pr`, or `#research`. Eliminates parallel push races on `main` while turning `%{%m:opus | %m:codex}` on coding tasks into a clean, zero-conflict bake-off.
5. **Hoist top-level `#plan` / `#tale` / `#epic` onto the consolidator in multi-sink forks** (and refuse `#plan` inside an individual non-sink branch). Turns `%{%m:opus | %m:codex} #plan` into parallel design exploration feeding one consolidated plan gate instead of two competing approval gates.
6. **Add a structured `wait.agents` runtime context in SASE** so the consolidator receives every awaited branch's model, chat transcript, proposal diff, landed commits/PRs/patches, registered artifacts, output variables, and proposed plan files in one clean object — instead of trying to reconstruct them from `wait_chats` alone.
7. **Add a per-task fan-out safety budget (`bob_sase.swarms.max_agents`, default `8`, plus `hard_max_agents: 32`)** reusing `sase-bob`'s existing individual confirmation gate (`requires_individual_gate`). Prevents an accidental Cartesian product from spawning dozens of unattended agents while still allowing intentionally large swarms after one explicit confirmation.
8. **Auto-bind the fenced Bob task brief to a single unsatisfied required `text` input on undeclared macro swarms** (and show the binding in `sase bob preview`). Makes macros like `#reads` work out of the box as a bare `#reads` SASE block without requiring `task_dispatch` frontmatter.
9. **Gate general swarms behind `bob_sase.swarms.enabled` (requiring `enforcement.enabled`), keeping `bob-cli`'s `AgentMode` unchanged.** Allows safe incremental rollout alongside `modes.plan` and `modes.research`, with zero breaking `bob-cli` changes.

---

## Recommended Solution

### 1. End-to-End Compilation Pipeline (`sase-core` + `sase`)

Replace today's hard binary split ("single worker OR `task_dispatch` research swarm") with one **shared read-only expansion + topology pipeline** used by both `sase bob preview` / intake and `sase bead work`:

```text
SASE Block
  │
  ├─► Pass 1 (sase-core): scan syntax, strip & verify single leading +project / #for
  │
  ├─► Pass 2 (sase-core + sase, read-only):
  │     • parse frontmatter (macros:, defaulted input:; refuse missing required inputs)
  │     • render block-level Jinja (bead_id; shield DEFERRED_RUNTIME_VARS)
  │     • if single declared task_dispatch macro (and no extra top-level ---)
  │         └─► existing declared-swarm path (#research_swarm, unchanged)
  │     • else expand via SASE's shared swarm planner:
  │         1. auto-bind single unsatisfied required `text` input (if sole undeclared macro swarm)
  │         2. expand_macro_swarms_with_metadata (sole, embedded, recursive)
  │         3. evaluate static %if(should_run=...) & reject runtime %if::, %proc, %repeat, %dispatch, #!workflow
  │         4. expand %{...} / %alt per segment; verify single project across all slots
  │         5. validate per-slot %model uniqueness (not whole-block)
  │         6. bind bare %wait to ALL slots of the preceding segment
  │
  ├─► Topology & Ownership (sase-core SwarmTopologyWire):
  │     • |V| == 0  ──► refuse fail-closed (empty_swarm)
  │     • |V| == 1  ──► existing single-worker path (unchanged)
  │     • |V| >= 2  ──► Swarm Compilation into clan `<bead_id>`:
  │         - namespace every unit deterministically under `<bead_id>.<member>`
  │         - rewrite intra-swarm %wait / #fork / #resume / session=
  │         - preserve local `agent_key` in SASE_AGENT_VAR_UPSTREAMS_JSON
  │         - compute terminal sinks S = {u | out-degree(u) == 0}
  │         - if |S| == 1: unique sink u* owns `<bead_id>`
  │         - if |S| >= 2: hoist top-level #plan (if present), set primary-repo
  │                        branch commit mode (`create_proposal`), append
  │                        `<bead_id>.consolidate` waiting on all s ∈ S as owner
  │
  └─► Output: SwarmPromptPlan (generalized ResearchPromptPlan)
        • dry-run / preview: returns exact topology, models, stores, gate flags (zero side effects)
        • launch: dispatches through launch_planned_bead_work_agents + cli_work_task_slots
```

### 2. Deterministic Bead-Scoped Clan Namespacing

Every non-`task_dispatch` swarm for task `<bead_id>` compiles into **one rootless clan named `<bead_id>`** (matching how `#research_swarm` already names its clan after the bead since commit `53857e6`):

| Source Segment / Branch | Compiled Concrete Name | Directives Emitted |
|---|---|---|
| User `%id:sec` | `<bead_id>.sec` | `%id(!sec, clan=<bead_id>)` |
| User `%id:a` + `%id(rev, session=a)` | `<bead_id>.a`, `<bead_id>.a--rev` | `%id(!a, clan=<bead_id>)`, `%id(!rev, session=<bead_id>.a)` |
| `%{%m:opus \| %m:sonnet}` (no `%id`) | `<bead_id>.cld_opus`, `<bead_id>.cld_sonnet` | Reuses `_directive_alt_naming.py` suffixes with base `<bead_id>` |
| Unnamed `---` segments | `<bead_id>.1`, `<bead_id>.2`, … | Deterministic 1-based ordinal (plus `.alt_suffix` if fanned out) |
| Undeclared macro (`#reads`: `reads-{@1}.agy`, `.cld`, `.cdx`, `.final`) | `<bead_id>.agy`, `<bead_id>.cld`, `<bead_id>.cdx`, `<bead_id>.final` | Re-roots the macro's generated clan/hood token under `<bead_id>` (prefixing `<macro>.` only if two macros collide on a suffix) |
| Appended consolidator | `<bead_id>.consolidate` | `%clan(<bead_id>, tribe=swarm, summary_script="sase_clan_summary_task <bead_id>") %id(!<bead_id>.consolidate, bead=<bead_id>)` |

**Why this makes retries, TUI display, and cancellation effortless:**
- **Zero cross-task collisions:** Two Bob tasks running the exact same handwritten `%id:plan --- %id:code` recipe get `dev-5a.plan`/`dev-5a.code` and `dev-5b.plan`/`dev-5b.code`.
- **Preserved `agents[...]` references:** `build_agent_var_upstream_record` (`output_variable_context.py:106`) already separates runtime `name` from Jinja `agent_key`. Recording `agent_key: "sec"` (alongside `"<bead_id>.sec"`) lets users write `{{ agents["sec"].findings }}` naturally without knowing `<bead_id>`.
- **Selective retries out of the box:** `cli_work_task_slots.py` already inspects every slot in `plan.segment_names`, preserves completed members, and force-reuses only failed or missing members. Because a waiting consolidator stays parked until a failed dependency completes, retrying just the failed branch automatically unblocks consolidation without re-running healthy siblings.
- **Total cancellation (`decisions:canceled-bead-stops-agents`):** Every segment receives `launch_bead_env(bead_id)` so canceling the Bob task stops every running and waiting member in the clan, while **only** `owner_name` receives `SASE_BEAD_ID=<bead_id>`.

### 3. Task Brief Injection and Owner vs. Member Roles

- **Non-owner members** receive:
  1. A concise role header: *"You are member `<name>` of swarm `<clan>` working on task `<bead_id>`. Do NOT run `sase bead return`, `sase bob answer`, or `sase bead close` — `<owner_name>` delivers the bead after your work finishes."*
  2. The fenced `_build_swarm_task_brief(issue, feedback=feedback)` (quoted Bob task, inherited instructions, linked tasks, previous run, launch feedback, and a note that any mirrored `@attachment:...` files live on `<bead_id>`).
  3. Their own segment prompt (or macro expansion; when auto-bound to a macro's sole required `text` input, the brief fills that input directly instead of duplicating).
  4. When running as a parallel branch before an appended consolidator with `branch_commit_mode=propose` (and no explicit `#commit`/`#pr`/`#research`): `SASE_COMMIT_METHOD=create_proposal` (primary repo only) plus a note that any primary-repo edits will be captured as a proposal diff for the consolidator to review and land cleanly.
- **The single owner** (unique sink or appended consolidator) receives:
  1. `%clan(<bead_id>, tribe=<tribe>, summary_script="sase_clan_summary_task <bead_id>")` and `%id(!<owner_name>, bead=<bead_id>)`, plus `SASE_BEAD_ID=<bead_id>`.
  2. Instruction to run `sase bead read <bead_id> -r "Need task scope and delivery contract"` (satisfying `decisions:live-bead-not-snapshot` and surfacing live updates, attachments, Question vs. Task delivery, Gmail rules, and `#for` instructions) — unless the user explicitly invoked `#bd/work_task:{{ bead_id }}`.
  3. For unique sinks (non-consolidator owners): their authored segment prompt appended directly after the task-work header.
  4. For appended consolidators: `#<consolidator_macro>(bead_id=<bead_id>, plan_requested=..., ...)`.

### 4. Structured `wait.agents` Runtime Context & The Consolidator Macro

#### Upgrading `wait` in SASE (`src/sase/axe/run_agent_refs.py`)

When a waiting agent wakes up, `resolve_wait_context()` already inspects each waited agent's `done.json`, `agent_meta.json`, artifact index rows, and output variables. Extending `WaitRuntimeNamespace` with **`wait.agents`** exposes a deterministic, per-producer list to any waiting prompt or macro:

| Field on `a` in `wait.agents` | Source | Purpose |
|---|---|---|
| `wait_name`, `agent_name` | Wait resolution | Identify which branch produced what |
| `model`, `outcome` | `agent_meta.json` / `done.json` | Show which model/variant answered |
| `chat_path` | `done.json["response_path"]` | Full transcript in `~/.sase/chats/` |
| `diff_path` | `done.json["diff_path"]` / `commit_result.json` | Saved `#propose` unified diff for code bake-offs |
| `commits` | `commit_result.json` / host completion | List of `{sha, repo, message, pr_url, patch}` if `#commit`/`#pr` ran |
| `plan_file` | Submitted plan marker / `agent_meta.json` | Proposed plan ref if a branch drafted a plan |
| `created_epics` | `agent_meta.json["created_epics"]` | Any child epics created |
| `artifacts` | `query_artifact_context` grouped by agent | Registered explicit/auto files (`ref`, `label`, `kind`, `path`, `source_path`) |
| `vars` | `agents[agent_key]` (`sase var set`) | Structured JSON outputs set by the branch |

This is a clean general SASE improvement — useful for every macro swarm, not just Bob blocks.

#### The Default Consolidator Macro (`#bd/consolidate_swarm`)

Shipped as a built-in SASE macro (tagged `swarm_consolidator`) and configurable at three levels:
1. **Config:** `bob_sase.swarms.consolidator_macro` (default `"bd/consolidate_swarm"`) and `bob_sase.swarms.consolidator_model` (default `""` → `@xlarge`), pinned onto the drafted `bob` bead's fields so preview and launch always match.
2. **Macro shadowing:** Dropping `~/sase/macros/bd/consolidate_swarm.md` (or a project-local `sase/macros/...`) overrides the default via SASE's normal discovery order.
3. **Per-block inline control:** Adding `---\n%wait\n#my_consolidator` (or custom synthesis instructions) at the end of a SASE block creates a unique sink, automatically suppressing the default consolidator with zero extra syntax!

**Custom consolidator contract:** Any macro accepting `bead_id: word` (plus optional `plan_requested: bool = false`, `wait_names: line = ""`, `prompt: text = ""`) is valid — validated by `sase bob doctor` and at intake. The compiler injects `%clan`, `%id`, and `%wait:<sinks>` around the call so custom macro authors write only synthesis instructions using `{% for a in wait.agents %}`.

**Multi-modal consolidation logic inside `#bd/consolidate_swarm`:**
1. **Read the live bead first** (`sase bead read {{ bead_id }}`) to learn the task requirements, any live updates, and the exact delivery contract (Question → `sase bob answer`, Plan → `/sase_plan`, General/Code → `sase bead return` + `sase bead close`, `#for` → target bead rules).
2. **Inspect the rendered `wait.agents` dossier** across every awaited branch, adapting to the actual output types present:
   - **Prose / Q&A / Reviews (`chat_path`):** Read every branch's transcript; synthesize consensus, resolve contradictions with independent verification where needed, and highlight meaningful disagreements.
   - **Code bake-offs (`diff_path`):** Read each branch's proposed diff (and test results in its transcript); pick the strongest implementation or combine the best pieces in the consolidator's own clean workspace; run the repo's verification (`sase tool run check` / tests); commit **once** via `/sase_final`.
   - **Landed commits / PRs (`commits` / `pr_url`):** Inspect all landed changes/PRs; reconcile gaps or follow-up commits if needed; cite the canonical SHA/PR URL(s) and flag any superseded draft PRs.
   - **Artifacts (`artifacts`):** Read via `sase artifact read`; if branches wrote competing drafts, produce and register one canonical consolidated artifact via `sase artifact create`; if complementary, cite every ref cleanly.
   - **Output variables (`vars`):** Consume structured JSON outputs directly without re-deriving.
   - **Hoisted plans (`plan_requested=true`):** Synthesize all branches' candidate designs/trade-offs into **one** coherent plan, validate it, and submit it once via `/sase_plan` (finishing with `bead_action: "keep"`).
3. **Deliver the bead cleanly (or escalate honestly):**
   - Question → `sase bob answer` citing consolidated artifacts/commits or `agent:<consolidator>` so Bryan can open the full synthesis from the Agent Card.
   - Task → `sase bead return -o done` with verifiable evidence + `sase bead close` (or `bead_action: "close"`).
   - Unresolvable conflict / human judgment needed → record `partial` (or use `/sase_questions` when interactive clarification is appropriate) summarizing each branch's case rather than guessing silently.

### 5. Generalized Clan Tracking, Privacy, Budgets, and Preview (`sase-bob`)

#### Generalized `lookup_clan()` & Harvest Mapping

In `sase/src/sase/agent/host_completion.py`, add `lookup_clan(clan: str, *, owner_name: str | None = None) -> ClanStatus | None` (refactoring `lookup_research_clan` on top of it). `ClanStatus` returns every member's `HostCompletion` (grouping `--turn` sessions under their `<clan>.<member>`), `owner_name`, and member counts.

In `sase-bob/src/bob_sase/harvest.py`:
- Persist `lead_agent` (owner name) and `is_swarm` (or non-null `lead_agent` / clan marker) on the ledger row for **every** swarm, regardless of whether `mode` is `direct`, `plan`, or `research`.
- During harvest of any swarm request:
  1. If **any** clan member has `verdict == "needs_you"`, map to `Needs You · waiting` (or `plan approval` if the owner has a plan gate) and publish its `gate_id`.
  2. If the **owner** has failed or its finalizer failed → `Failed` (respecting strand recovery hold).
  3. If **any** member is `running` → `Running` with compact `progress` (e.g. `1/3 done` or `wave 1/2 · 2 running`).
  4. If the **owner** has not started (`waiting`/`unknown`) and **any** upstream member is `failed` / `finalizer_failed` (with recovery `none`) → immediately map to **`Failed`** with reason naming the failed member (`<member> failed`) instead of stalling on `Queued`.
  5. Once the **owner** reaches `settled`, hand off to the request's existing mode verifier:
     - `research` → `map_research_note` (requires canonical research report)
     - `plan` → `_map_plan` (tracks PlanApproval → coder / child epic → lander)
     - `direct` → `map_enforced_note` + `map_question_note` (verifies `sase bead return` or `sase bob answer`)
- Also update `sase-bob/src/bob_sase/fanout.py` so manual `#bob(<task>)` claims recognize `tribe in {"research", "swarm"}` and honor `bead_owner` metadata instead of hard-coding `.final`/`.plan`.

#### Privacy / Exposure & Cost Safety

- **Expanded-segment exposure check:** Compute `output_stores` across *all* expanded segments (always `beads` + `agents`, plus `research` if any segment invokes `#research*` or `delivery_kind == "research"`, plus `plans` if planning, plus `primary` unless pure research) and verify every store via `VisibilityResolver.for_stores`. Reject any expanded segment that introduces a second project (`multiple_projects_in_sase_block`).
- **Fan-out budget gate:** Add `bob_sase.swarms.max_agents` (default `8`) and `hard_max_agents` (default `32`):
  - `count > hard_max_agents` → refuse fail-closed at intake (`swarm_too_large`).
  - `max_agents < count <= hard_max_agents` → set `requires_individual_gate = True`, reusing `launch_gate.py`'s existing individual confirmation gate with a preview resource showing the exact expanded waves, agent names, models, and consolidator!
- **Rich `sase bob preview`:** Print the wave-by-wave plan directly from the read-only compiler so Bryan sees the exact agent roster, models, `[propose]` branch mode, auto-bound macro inputs, and whether an auto-consolidator will be appended before tagging `#agent`.

---

## Repository Impact & Phased Rollout

| Phase | Size | Repos | Concrete Deliverables |
|---|---|---|---|
| **Phase 0: Glossary & Guardrails** | Small | `sase`, `sase-core`, `sase-bob` | Add `sase/memory/glossary/swarm.md` (+ cross-links). Fix `dev-2a` silent misruns: fail closed on `%if::`, `%proc`, `#!workflow`, and untagged macro swarms until general swarms are enabled. |
| **Phase 1: Core Planner, `wait.agents` & Preview** | Medium | `sase-core`, `sase`, `sase-bob` | Lift `raw_segment_separator`/`raw_fan_out` in `analyze.rs`; per-slot model checks; allow local `%id` in swarms; add `SwarmTopologyWire` (DAG sinks & waves); unify `SwarmPromptPlan` compiler (bare `%wait` fan-out fix, `<bead_id>` clan namespacing, single-`text`-input auto-bind); add `wait.agents` runtime context + default `#bd/consolidate_swarm` macro; ship wave-by-wave `sase bob preview`. |
| **Phase 2: Launch, Consolidator & Generalized Harvest** | Large | `sase`, `sase-bob` | Add `lookup_clan()` in `host_completion.py`; wire `SwarmPromptPlan` launch + selective retry in `cli_work_task.py` / `cli_work_task_slots.py`; primary-repo `create_proposal` default for multi-sink forks; top-level `#plan` hoisting; `bob_sase.swarms.*` config + `max_agents` confirmation gate; swarm-aware `draft.py` instructions; generalized clan harvest in `harvest.py` & `fanout.py`; full real-binary E2E test suite. |
| **Optional Polish (Post-v1)** | Small | `bob-cli`, `bob-plugins` | Optional compact swarm badge/progress formatting on Obsidian Agent Cards; `bob-cli` needs **zero** changes to ship Phases 0–2. |

### Key E2E Verification Scenarios

1. **Multi-model question (`%{%m:opus | %m:codex}`):** Auto-appends `<bead>.consolidate`, both branches stay read-only, consolidator synthesizes transcripts via `wait.agents` and runs `sase bob answer` once.
2. **Coding bake-off (`%{%m:opus | %m:codex}` on code task):** Both branches finalize primary-repo edits as `create_proposal` diffs with zero push races; consolidator inspects `diff_path`, applies and verifies the winning changes, commits once via `/sase_final`, and closes the bead.
3. **Handwritten diamond DAG (`---` + local `%id:a`/`%id:b` + `%wait:a,b` + `agents["a"]`):** Namespaces to `<bead>.a`, `<bead>.b`, `<bead>.lead`; unique sink owns bead with no extra consolidator; `agents["a"]` resolves cleanly.
4. **Undeclared macro swarm (`#reads`):** Auto-binds sole required `text` input (`topic`) to fenced brief, re-roots clan to `<bead>`, unique sink `<bead>.final` owns bead.
5. **Planning fork (`%{%m:opus | %m:codex} #plan`):** Hoists `#plan` to `<bead>.consolidate`, produces a single `PlanApproval` gate, and hands off cleanly to coder/epic tracking.
6. **Failure + selective retry:** Kill branch `a` while branch `b` succeeds → Agent Card immediately shows `Failed (<bead>.a failed)` → retry preserves `b`, re-runs only `a`, and automatically unblocks `<bead>.consolidate`.
7. **Safety gates & privacy:** `count > max_agents` forces individual Launch/Drop gate with wave preview; expanded segment touching `#research` checks the `research` store's visibility; `%if::`, `%proc`, `#!workflow`, `%repeat`, `%dispatch`, and multi-project blocks fail closed; canceling the task stops every swarm member.

---

## Open Decisions (with Recommended Defaults)

1. **Fix bare `%wait` after `%{...}` globally in SASE, or only in SASE blocks?**
   *Recommendation:* Fix it **globally in SASE** (`multi_prompt_launch_execution.py`) so TUI multi-agent prompts and SASE blocks share one intuitive rule (update `docs/reference/macros/multi-agent-prompts.md` and any test pinning the legacy last-slot behavior). If backwards compatibility is a concern, gate it behind a small clean change or wait-all rewrite in the SASE block compiler first.
2. **Should `bob_sase.swarms.branch_commit_mode` default to `propose` or `readonly`?**
   *Recommendation:* **`propose`** (primary repo only). Read-only branches incur zero overhead (no changes → no diff written), while coding bake-offs immediately work safely without clobbering `main`. Setting `readonly` would needlessly break `%{%m:opus | %m:codex}` on implementation tasks.
3. **Should `bob_sase.swarms.enabled` start `false` (like `modes.plan`/`modes.research`) or `true`?**
   *Recommendation:* Start **`false`** in `default_config.yml` (matching `sase-bob`'s inert-by-default rollout convention) and enable it explicitly per machine once Phase 2 lands and passes `sase bob doctor`.

---

## Evidence and Governing References

- **Inspected revisions:**
  - `sase-org/sase` @ `b71b8f12ca40557da7c66206d70eac1d1f2fa857` (`src/sase/bead/work_sase_block.py`, `work_sase_swarm.py`, `work_env.py`, `work_types.py`, `cli_work_task.py`, `cli_work_task_slots.py`; `src/sase/agent/launch_slots.py`, `launch_cwd_bead_work.py`, `macro_swarm.py`, `multi_prompt_launch_execution.py`, `multi_prompt_launch_plan.py`, `host_completion.py`, `_host_completion_research.py`, `output_variable_context.py`; `src/sase/axe/run_agent_refs.py`, `run_agent_exec.py`; `src/sase/macro/_directive_alt_naming.py`, `_sase_block_models.py`, `propose.yml`; `sase/macros/reads.md`)
  - `sase-org/sase-core` @ `a30b832148033f957d0d21cd79022d0734f8386f` (`crates/sase_core/src/editor/sase_block/analyze.rs`, `scan.rs`, `wire.rs`; `crates/sase_core/src/agent_launch/fanout.rs`, `typed_units.rs`, `plan_resolution.rs`, `identity.rs`; `crates/sase_core/src/clan_waves.rs`; `crates/sase_core/src/macro_catalog/task_dispatch.rs`)
  - `bobs-org/sase-bob` @ `b56aa123ed40d2d6e81b570cd450f67037689b38` (`src/bob_sase/sase_block.py`, `swarm_owner.py`, `fanout.py`, `draft.py`, `harvest.py`, `enforcement.py`, `visibility.py`, `launch_gate.py`, `config.py`, `default_config.yml`, `ledger/rows.py`, `sase_api.py`)
  - `bobs-org/bob-cli` @ `525aa8ab516fdfa1c6131a202cd9ca0c19d78c8e` (`src/native/note_tasks/sase_blocks.rs`, `src/native/capture_language/sase_block.rs`, `src/native/agents/model.rs`, `src/native/agents/note.rs`)
  - `sase-org/sase-research-artifacts` @ `65935e83821e11ed5a7f1015619ef59f3034febb` (`src/sase_research_artifacts/xprompts/research_swarm.md`)
- **Prior research:** `research:202612/bob_macro_agnostic_recipes.md` (`dev-2a`), `research:202612/sase_blocks_user_guide.md`.
- **Governing ADRs consulted:**
  - `+sase`: `decisions:single-turn-agents`, `decisions:host-owned-completion`, `decisions:canceled-bead-stops-agents`, `decisions:live-bead-not-snapshot`, `decisions:rust-core-required`
  - `+bob-cli`: `decisions:task-owned-sase-blocks`, `decisions:agent-log-keeps-earlier-runs`, `decisions:machine-owns-agent-request`, `decisions:questions-file-before-done`, `decisions:question-reports-close-with-their-question`, `decisions:review-is-read-from-the-agent`
