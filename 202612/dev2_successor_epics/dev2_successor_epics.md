# After beads-2 (soon dev-2): the epic roadmap, and what must be true before the next launch

> **Research query:** Which epics are planned after beads-2 (soon to be renamed dev-2),
> and is everything ready for the next epic to launch as soon as beads-2 completes, with
> no gaps in the plan? The answer should guide both the requester, on what the epic is
> doing, and future agents such as the one that plans the second epic.

![Infographic: after dev-2, five loop epics run one at a time (identity, dispatch, enforcement, real mix, optional delight); readiness gates A–E must close before one dispatch planner launches; dispatch caps of 12/day, 5/tick, and hold at 8 unreviewed; scope limited to bob-cli, bob-sase, bob-plugins, and chezmoi](dev2_successor_epics_infographic.png)

## Bottom line

- **The chain (all five researchers agree).** `beads-2` is **loop epic 1: identity** —
  named agents on Bob tasks, manual `#bob(<locator>)` bind, a live chip, and the
  `#agent` tag family reserved and classified by a dry run. After it land:
  [**loop epic 2, the `#agent` dispatch loop**](#what-the-dispatch-epic-builds) (the
  only epic to launch next); then **loop epic 3, enforcement** (`launch: auto` in core,
  return contract, Agent Card); then **loop epic 4, Bryan's real mix** (`#agent_plan`,
  `#agent_research`, Delegate, Agents dash, private areas); then **loop epic 5, optional
  delight**. `beads-1` (make the dev repos public) runs in parallel and changes the
  privacy math.
- **The dispatch epic has no plan and no bead today.** Closing `beads-2` triggers
  nothing automatically — Bryan (or a `sase run`) must launch one planner. The bead
  store's counter is at 3 (verified), so the new epic will mint as `dev-3` if the
  prefix rename happens first.
- **Verdict: the roadmap itself has no missing epic, but the epic 1 → epic 2 handoff
  is not turnkey.** Five readiness gates must close first
  ([readiness gates](#five-readiness-gates-before-planning-the-dispatch-epic)), and the
  dispatch plan must settle about a dozen code-verified design seams
  ([design seams](#design-seams-the-dispatch-plan-must-settle)). All of it is decisions
  and bookkeeping — **no new research is needed**.
- **One correction to carry forward:** `sase bead doctor --fix-issue-prefix` will
  **not** perform the `beads` → `dev` rename. Verified in code: it only repairs
  key-leaked prefixes and treats `beads` as a deliberate choice. The rename is a
  separate, deliberate migration
  ([gate C](#five-readiness-gates-before-planning-the-dispatch-epic)).

![Loop epics after beads-2, gated by five readiness checks](dev2_successor_epics__final_assets/roadmap.png)

*Figure 1. The identity epic (in progress, 2 of 10 phases closed) and the parallel
public-repos epic both feed one readiness gate; when its five checks are green, exactly
one dispatch-epic planner launches. Dashed boxes do not exist yet. (Mermaid CLI 12.0.0,
PDF-mirroring config; 629.7 × 1140 px, fit 78.3%. Source: `roadmap.mmd` beside the
PNG.)*

## The roadmap

Source of truth: `plan:202612/bob_sase_agent_identity.md` § "Follow-up epics", which
implements the phasing in
`research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md` (the lead design
report). Later epics are **planned one at a time, after the previous one lands** — no
legend bead exists and none should be created; stop after any epic that is already
loved.

| Epic | What Bryan gets | Main work (repos) | Exit test |
| --- | --- | --- | --- |
| **1 · identity** (`beads-2`/`dev-2`, in progress) | `#bob(<note>:<id>)` on any manual launch names the agent on its task line: `[[agents/2026/<name>\|🤖 <name>]]`, Work Log pickup, live chip; `#agent` reserved; `%a` sugar | bob-cli `bob agents requests/update/list/show/bind`; bob-sase `#bob` macro + `sase bob bind/refresh/scan --dry-run`; bob-plugins chip; sase scheme guard (landed) | One TUI launch and one research swarm each show one named chip after one sync; replay adds no duplicates |
| **2 · dispatch** (next; likely `dev-3`) | Type `#agent` on an open task; within ~2 min the tag becomes an agent link and a worker named after the bead runs; refusals render inline | bob-sase routine on athena: settle → draft `task(bob)` bead (`bob:req:<digest12>`) → claim via guarded bind → launch via existing submit API; caps; harvest; `⚠️ AGENT:` refusal rows; bob-cli `agents.writer` + bind extensions | From the task line alone you can name the agent, see its state, and open its result; a crash at any boundary converges to one bead, one worker |
| **3 · enforcement** | A close without a return is refused; `review` appears only after host completion; accept/redo from the Agent Card | sase-core `launch: auto` + provenance, triage-tick admission (kill switch, deps closed, daily cap), `return` field role, `close.require_evidence`; Agent Card (bob-plugins); redo generations | Close without return refused; a finalizer failure never shows `review` |
| **4 · real mix** | `#agent_plan` and `#agent_research` work; Delegate action; Agents dash; personal areas opt in | Plan-approval chip and epic-land close of the parent task bead; swarm → report → `#ref` flow; Delegate stage; dash; per-area opt-in | Majority delegation mix works without leaking to public stores |
| **5 · delight** (optional) | Answer gates from the card; status-bar counts (`🤖 2 · ? 1 · ✓ 3`); goal binding | Tailscale/mobile gateway actions; status bar; goal bind-at-spawn (missing in sase today) | Optional; each needs its own end-to-end proof |

**Numbering, reconciled.** Two researchers called the dispatch epic "dev-3", two
called it "epic 2"; both are right. It is *loop epic 2* (the identity plan and lead
report count loop epics), and its tracker ID will be whatever the store mints next —
`next_counter` is 3 (verified), so `dev-3` after the rename. `beads-1`/`dev-1` is a
parallel track, not a loop epic. Future planners should search both prefixes and cite
the stable plan paths, not bead IDs.

## What dev-2 hands to the dispatch epic

Live status at consolidation time (2026-12-15, verified): `beads-2` IN_PROGRESS,
assignee `beads-2.land`; phases 2.1 (scheme guard, sase) and 2.6 (bob-sase skeleton)
closed; 2.2–2.5, 2.7–2.10 in progress. `beads-1` also in progress. Approved reviewer
decisions on the epic: `repo_public = yes`, `return_block = yes`,
`bind_raises_lane = yes`, `pct_a_sugar = yes` (verified on the bead).

Contracts the dispatch planner consumes (verify field names against the *landed* epic,
not the plan — see [gate A](#five-readiness-gates-before-planning-the-dispatch-epic)):

- **`bob agents requests -f json`** (`schema_version: 1`): locator, block id, digest,
  lane, mode, residence, parent chain (stem, aliases, `sase_project`), snapshot,
  flags (gmail / recurring / `prj_line`), agent links. Closed lanes omitted; Blocked
  listed ineligible.
- **`bob agents bind --task --agent --expect`**: one vault transaction; exit 3 on
  digest mismatch; tag consumed; link + Work Log pickup written; lane raise.
- **Agent note v1**: `origin: bind|dispatch`; identity writes `running`, `review`,
  `review_thin`, `declined`, `failed`, `unknown`; **reserved for dispatch:**
  `claimed`, `queued`, `held`, `needs_you` (chip already maps them).
- **`sase bob scan --dry-run -f json`**: route (🔒/🌐), mode, size (default
  `medium`), refusal reasons (no route, public store outside `public_ok`, Gmail,
  recurring, `^prj`, Blocked, plan/research modes).
- **Macro vs routine**: the `#bob` macro harvests *manual* launches only. Dispatched
  workers go through `sase bead work` and never run the macro — the `bob` task type's
  `body_template` carries their snapshot and return-block instructions, and a harvest
  routine is their return path.

## Five readiness gates before planning the dispatch epic

Closing the `beads-2` epic bead alone proves neither release nor deployment. These are
the five gates in Figure 1, merged from all five reports.

| Gate | What must be true | Owner |
| --- | --- | --- |
| **A · Epic 1 really shipped** | All 10 phases closed and the epic landed; the bob-cli daily train with `bob agents *` installed on athena, apollo, and the Mac; `bob plugins sync` run; bob-sase installed and registered as a SASE project. **Re-record bob-sase's fake-bob fixtures against real `bob agents` JSON and fix the placeholder `BOB_AGENTS_RELEASE = "0.10.0"`** — the bridge was scaffolded before bob-cli shipped, and this is already an explicit follow-up note on `beads-2.6`. Building dispatch on guessed JSON is the single most-cited risk (5/5 reports). | land agent |
| **B · Live pilot green** | Epic 1 smoke-tests only a fixture vault. On the live vault: tag ~5 real tasks and confirm `sase bob scan --dry-run` classifies all correctly (that classifier is exactly what dispatch will act on); bind one TUI launch and one research swarm; each shows one named chip after one sync. Do not enable auto-launch before this is signed off. | Bryan |
| **C · `beads` → `dev` rename done deliberately** | **`sase bead doctor --fix-issue-prefix` cannot do this rename** — verified in `prefix_policy.py` / `cli_admin_repairs.py`: it repairs only key-leaked prefixes and returns "No issue prefix to repair." for a stored `beads` prefix. The rename is a deliberate migration (store `issue_prefix` config, currently `"beads"`, plus existing bead/event IDs and plan links). Window: **after** dev-2 closes (in-flight phase IDs stay stable) and **before** the dispatch epic mints `task(bob)` beads — dispatch embeds bead IDs in agent-note filenames and vault links, so renaming later orphans them. | Bryan / sase |
| **D · Routing & privacy settled after beads-1** | `beads-1` flips `dev--beads` public while epic 1's `public_ok` seed omits `dev` — so all `dev.md` `#agent` tasks will refuse unless Bryan opts `dev` in (accepting that those tasks become public) or leaves it refused on purpose. Also: `dev.md` matches **two** projects (name `dev`, alias `tailnet`) and route precedence is unspecified — recommend `routes` > `sase_project:` > note name > alias, refusing on ambiguity. Consider a `dispatch_ok` allowlist separate from `public_ok`: the private life-area stores (body, cash, job, love — all verified private) would otherwise already be *eligible*. Resolve `dev--attachments` (beads-1.3), which also clears the `sase validate` failure noted on beads-2.1. | Bryan → plan `decisions:` |
| **E · Planning hygiene** | (1) **Re-point Bob's own tracking chain**: `sase.md ^e2-bob-sase` currently depends on the *rejected* bob-cli-sidecar design (`^ref-bob-task-agent-delegation`) while the epic's actual basis is marked superseded — a planner following vault links reads the wrong design; only Bryan edits the vault. (2) File the four deferred bob-cli decision records (agent-link species, `#agent` reservation, lane raise, sole-write-target) as `memory` beads so dispatch workers can cite `decisions:<keyword>`. (3) Triage beads-2.1's follow-ups: stale `sase_core_rs` in agent-opened sase checkouts (13 tests fail on clean base) — minor for dispatch (no sase change) but a real blocker for epic 3. (4) Fix the truncated `beads-2.2` title ("Reserve the" — unquoted `#agent` started a YAML comment; quote `#` in frontmatter titles). | Bryan / land agent |

## What the dispatch epic builds

Bryan writes `#agent` on an open task (or captures with `%a`). A pinned bridge routine
on **athena** does the rest; Bryan still checks `[x]` himself — a worker return never
settles the task.

![Dispatch runtime loop with the three contract seams epic 1 does not ship](dev2_successor_epics__final_assets/dispatch.png)

*Figure 2. The bridge persists the request, claims the Bob task, then launches —
in that order, so every crash boundary is recoverable from durable facts. Dashed red
boxes are contract extensions epic 1 does not ship (refusal verb, dispatch-mode claim,
cap-hold). Caps: 12/day, 5/tick burst, hold intake at 8 unreviewed returns. (Mermaid
CLI 12.0.0, PDF-mirroring config; 720.1 × 1146 px, fit 77.9%. Source: `dispatch.mmd`
beside the PNG.)*

**Scope fence.** Dispatch touches **bob-cli, bob-sase, bob-plugins, and chezmoi only
— no sase or sase-core change** (3/5 reports verified independently; SASE already has
launch submission with active-launch reuse, launch from `open`, unique `external_ref`
dedupe, plugin task types and routines, and workers named by bead ID). If a phase
reaches for sase-core, it belongs in epic 3. Left for later epics: `launch: auto`,
`return` field role, `close.require_evidence`, review gated on host completion, Agent
Card, redo generations (epic 3); plan/research modes, Delegate, dash, personal areas
(epic 4); gateway, status bar, goals (epic 5). Never build: vault-writing agents,
auto-`[x]`, a new checkbox lane, live Obsidian polling.

**Acceptance tests** are the lead report's reliability contract: crash after draft /
after claim / around launch acknowledgement, double submit, digest race, restored
tag, identical twin tasks, two writers, budget-boundary restart, public-store refusal,
finalizer failure, task closed mid-flight. Integrity failures target zero. After ~30
dispatches, compare first-return acceptance, tag-to-link latency, review minutes, and
redo rate before raising any cap — review capacity, not launch speed, is the binding
constraint.

## Design seams the dispatch plan must settle

Code-verified across the reports; each has a recommended call the planner can adopt.

| # | Seam | Recommended call |
| --- | --- | --- |
| 1 | **Claim/bind identity (top seam).** The bridge claims before any run exists; the worker then rebinds with a real run key, which under epic 1's "same stem, different run" rule would mint a second `-2` note | Extend bind (no new verb): `--state claimed --origin dispatch --bead-url --store`; bind **adopts** a claimed note whose run is empty and agent matches — no suffix, no second Work Log line. Pin with a replay test |
| 2 | **Writer pin scope.** A blanket `agents.writer` pin would break manual `#bob` binds on apollo/Mac | Gate the pin on `--origin dispatch`, `refuse`, and routine writes only; factor one shared `check_writer` helper instead of a fourth copy |
| 3 | **Bead creation.** `agent_creatable: false` refuses *every* `sase bead create`, the bridge's included | Create through the Python API (as the GitHub mirror does); populate fields so the worker's `sase bead read` shows the snapshot and `bob-return` instructions (`body_template` is display-only) |
| 4 | **Launch status.** Setting `ready` races the TaskTriage tick's gate | Launch straight from `open`; flip to `ready` only when degrading to an ordinary gate (24 h hold or 2 failed launches) |
| 5 | **Caps live in the bridge.** SASE checks neither caps nor dependencies today | Bridge enforces 12/day (durable across restarts), 5/tick burst → one human decision, 8-unreviewed backpressure; epic 3 moves them into core, with one explicit authority migration — both must never launch the same request |
| 6 | **Settle & `%a`.** Requests JSON carries no capture-provenance signal | Uniform two-tick (≥60 s) settle for everything, `%a` included (~1 min latency is negligible); revisit only if Delegate (epic 4) needs instant pickup |
| 7 | **Request identity & dedupe.** A block digest alone conflates identical tasks; Bob's own edits change the block | sase-core's `external_ref` lookup already spans all statuses incl. closed (verified) — permanent per-project dedupe is free. Seed `bob:req:<digest12>` with path + digest; keep a bridge-local ledger for cross-project moves; never treat a managed refusal-row edit as new human intent |
| 8 | **Closed tasks vanish from intake.** Requests exclude closed lanes; withdraw/settle-first need them | `requests --task` (or `agents list`) reports closed lanes and link presence instead of erroring; reconcile from the claim inventory, not just requests |
| 9 | **Refusal rows.** The Gmail-route warning helper is hard-wired to its own marker | Parameterize it by marker, then add `bob agents refuse --task … [--clear]` |
| 10 | **Routine placement.** A plugin-default routine runs on every host with the plugin | Ship default-off in bob-sase; enable only in athena's chezmoi config; the writer pin is the second lock. Verify `sase doctor`/`validate` accept the new `bob_sase:` config key |
| 11 | **Harvest & truthful status.** `sase agent list -j -a` keeps ≤50 finished agents and has no bead field; a returned turn is not completed work | Harvest every tick matching agent name = bead ID (macro post-step never runs for dispatched workers); best-effort: check host outcome and continuation state before writing `review`, keep questions/plans as `needs_you` and failures as `failed`. Hard gating of `review` on host completion is an **epic 3** exit criterion — say so in the plan so reviewers don't pull sase-core in |
| 12 | **Rollback.** Disabling intake must not strand accepted work | The kill switch stops *new* intake; harvest and reconciliation keep running for claimed work; no destructive cleanup as rollback |

A phase sketch consistent with all reports (planner owns the real graph):
`claim-contract` (bob-cli: seams 1, 2, 8) → `refusal-rows` (bob-cli: 9) →
`bob-task-type` (bob-sase: 3) → `intake` (bob-sase: 4–7) → `routine-harvest`
(bob-sase: 10–11) → `chip-labels` (bob-plugins: reserved-state labels, held-reason
text) → `rollout` (chezmoi + dev: enable on athena, crash-injection fixture tests,
pilot checklist, 12).

## Frozen decisions

Do not relitigate these. Already approved on epic 1 or settled by the lead report; the
dispatch planner treats them as given: tag family `#agent`/`#agent_plan`/`#agent_research`
with only `#agent` dispatching now · public `bobs-org/bob-sase` repo · return block
(`return_block=yes`) · bind raises lane · `%a` ships · writer host **athena**, others
read-only · default size `medium` · caps 12/5/8 · notes under `agents/<YYYY>/` · key
`bob:req:<digest12>` (guard landed) · task type `bob`, `agent_creatable: false`,
`min_plus_ones: 0` (type does not exist yet — verified; dispatch creates it) · Bryan
settles first · CLI nouns `bob agents` / `sase bob` · ownership boundary: bob-cli writes
vault bytes, bob-sase orchestrates, SASE runs agents, bob-plugins displays cached facts.

## Notes for the dispatch-epic planner

Read, via `sase artifact read`: `plan:202612/bob_sase_agent_identity.md` (and its land
close note), `research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md`
(§ pickup protocol, invariants, reliability table), and this report. Ignore the
superseded `bob_task_agent_delegation` design. Quote any frontmatter title containing
`#`. Use fixture tasks in examples — once beads-1 lands, plans and reports quoting
live vault tasks are public. A prompt skeleton:

```text
+dev Plan the next Bob→SASE epic: the #agent dispatch loop (loop epic 2).

Identity landed as dev-2 (was beads-2): plan:202612/bob_sase_agent_identity.md.
Read that plan, research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md,
and research:202612/dev2_successor_epics/dev2_successor_epics.md via sase artifact
read. Confirm readiness gates A–E from the latter are closed.

One epic plan. Extend bob agents bind as the claim (adopt claimed notes). Approve
through submit_task_launch_for_project with bridge-side caps 12/5/8. Harvest in an
athena axe routine pinned by agents.writer. Declare task type bob in bob-sase.
Scope fence: bob-cli, bob-sase, bob-plugins, chezmoi only — no sase/sase-core.
Leave launch: auto, the return role, the Agent Card, and the plan/research modes
for later epics. Do not open a legend. Lock public_ok/dispatch_ok for +dev now
that dev--beads may be public (beads-1).
```

## Verified facts for the epic 3 to 5 planners

These facts serve the planners of loop epics 3–5.

- **Epic 3:** sase-core has no `launch` field, no `return` field role, no
  `close.require_evidence`, and no dependencies-closed admission check — all net-new.
  Agents close their bead via host finalizers *after* the turn ends, so return-field
  validation must run before `/sase_final` (or inside its manifest), not at close
  time. Naming hazard: `%auto` already means something in SASE; call it "approved
  launch" in docs. Launch-authority migration from bridge to core happens once, with
  compatibility for existing notes and in-flight dispatches.
- **Epic 4:** the "verify land closes the parent" homework came back **negative**
  (verified in `close_one_and_delegated_parent`): epic land auto-closes only *phase*
  parents, never a parent *task* bead — `#agent_plan` needs a small core change or a
  bridge-side close. Good news: body, cash, job, and love already declare private bead
  stores; epic 4 only opts them in. Research mode follows the swarm lead's report into
  the existing `#ref` flow, never every member.
- **Epic 5:** mobile-gateway lifecycle and status-bar precedents exist; goal
  bind-at-spawn does not — re-check before planning, and never auto-settle goals.

## Where the researchers disagreed and the resolutions

| Disagreement | Resolution |
| --- | --- |
| `--fix-issue-prefix` performs the beads→dev rename (grk) vs. it cannot (gem) | **gem is right** — verified in code this turn ([gate C](#five-readiness-gates-before-planning-the-dispatch-epic)). Plan a deliberate migration |
| Next epic is "dev-3" (grk, mus) vs. "epic 2, don't assume the ID" (cdx, cld) | Both: loop epic 2; tracker ID mints from `next_counter = 3` (verified), so `dev-3` if the rename lands first. mus's `dev-4`–`dev-6` are predictions, not beads |
| `%a` skips the settle window (lead report) vs. uniform settle (cld, gem, cdx) | Uniform settle in v1 — no provenance signal exists to trust a skip |
| New `claim` verb (lead report sketch) vs. reuse/extend `bind` (identity plan; cld, gem, grk) | Extend `bind` with dispatch flags — one guarded transaction implementation |
| Truthful `review` belongs in dispatch (cdx) vs. enforcement (grk) | Split: best-effort host-outcome check at harvest in dispatch ([seam 11](#design-seams-the-dispatch-plan-must-settle)); hard core gating is epic 3's exit criterion |

## About this report

> **Question.** Which epics are planned after `beads-2` (soon `dev-2`), and is
> everything in place so the next epic can launch the moment `beads-2` completes, with
> no gaps in the plan?
>
> **Audience.** Bryan (what the current and next epics do), and the agent that plans
> the next epic.

*Consolidated 2026-12-15 from five independent researcher reports (`__cdx`, `__cld`,
`__grk`, `__mus`, `__gem`, in this directory) plus the lead's own verification of the
live bead store, the sase prefix-rename code, and the task-type catalog. "Proposed"
means the thing does not exist yet.*

### Sources and method

- The five researcher reports in this directory (`dev2_successor_epics__{cdx,cld,grk,mus,gem}.md`),
  each read through its registered artifact reference; their asset directories moved
  alongside them. No predecessor chat transcripts were read.
- Lead verification this turn: audited `sase bead read beads-2` (status, phases,
  reviewer decisions); `sase bead list --tier epic` (only beads-1, beads-2 exist);
  `sase bead task-type list` (no `bob` type); the dev bead store config
  (`issue_prefix: "beads"`, `next_counter: 3`); and, in the sase checkout opened via
  `sase repo open`, `src/sase/bead/prefix_policy.py` and
  `src/sase/bead/cli_admin_repairs.py` (the `--fix-issue-prefix` finding).
- Upstream artifacts cited throughout: `plan:202612/bob_sase_agent_identity.md`,
  `plan:202612/make_dev_repos_public.md`,
  `research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md`.
- Figures: authored for this report, rendered with Mermaid CLI 12.0.0 under the
  PDF-mirroring config; both PNGs visually inspected (roadmap fit 78.3%, dispatch fit
  77.9%); `.mmd`/`.svg`/`.png` siblings in `dev2_successor_epics__final_assets/`.
