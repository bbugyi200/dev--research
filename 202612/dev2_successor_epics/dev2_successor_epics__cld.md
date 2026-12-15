# After beads-2 (dev-2): the Bob → SASE epic chain, and what must be true before epic 2

> **Question.** Which epics are planned after beads-2 (soon dev-2), and is everything in
> place so the next epic can launch the moment beads-2 lands, with no gaps in the plan?
>
> **Audience.** Bryan, and the agent that plans epic 2.

_Researcher `cld`, 2026-12-15. Every claim was checked against the code at these
commits: sase `5e1b281a63`, sase-core `3fcd576d`, bob-cli `d68a131d` (0.9.0),
bob-plugins `35af5858`, bob-sase `a476533`. I also read the live dev bead store, the
epic plan, the lead research report, and the Bob vault (read-only). "Proposed" means
the thing does not exist yet._

## TL;DR

- **The chain.** Epic 1 (beads-2) names agents on Bob tasks. Then come **epic 2**, the
  `#agent` dispatch loop; **epic 3**, enforcement plus generic `launch: auto`; **epic
  4**, plan and research modes; and **epic 5**, optional polish. Only epic 2 is next.
  Each later epic is planned after the previous one lands.
- **Verdict: not launch-ready yet. No new research is needed; the gaps are mostly
  decisions and bookkeeping.** The source plan's epic 2 list is directionally right,
  but it misses **7 pre-launch items** (P1–P7, three of them Bryan's calls) and **13
  design seams** (S1–S13) that the code shows the epic 2 plan must settle.
- **The five gaps that matter most:**
  1. Epic 1's claim-then-launch identity would create a _second_ agent note (S1).
  2. Routing and privacy change once beads-1 makes `dev--beads` public. `dev.md`
     matches two projects, and life areas would be eligible to route (P5, S12).
  3. Bob's own tracking task for epic 2 depends on the **rejected** prior design (P3).
  4. `agent_creatable: false` blocks the bridge's own `sase bead create` (S3).
  5. None of epic 1's bob-cli half is on master yet, and bob-sase pins bob 0.10.0
     against bob-cli 0.9.0 (P1).
- **Good news.** Epic 2 needs **no sase or sase-core change**. SASE already has launch
  submission (it reuses an active launch and accepts free-form feedback), launches
  from `open`, a unique `external_ref`, plugin task types, plugin routines, and workers
  named by bead ID.

![What comes after beads-2, and what gates each epic?](bob_sase_epics_after_dev2__cld_assets/epic_chain.png)

_Figure 1. Epic 2 can start only after beads-2 lands, the live pilot passes, and P1–P7
are closed. Epics 3 and 4 each need new platform work (dashed) built inside them.
(Mermaid CLI 12.0.0, PDF-mirroring config; 786 × 1068 px, fit 83%.)_

<details><summary>Mermaid source</summary>

```mermaid
---
title: "What comes after beads-2, and what gates each epic?"
accTitle: "Bob to SASE epic chain after beads-2"
accDescr: "Epic 1 (beads-2, soon dev-2) names agents on Bob tasks. A pre-launch gate of seven items must close before epic 2, the dispatch loop. Epic 3 adds enforcement and generic launch in SASE core, epic 4 adds plan and research modes, and epic 5 is optional polish. Each later epic is planned only after the previous one lands."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 16
    wrappingWidth: 260
---
flowchart TD
  E1["`**Epic 1 · beads-2 (dev-2)**<br/>Named agents on Bob tasks`"]
  G1{{"`**Pre-launch gate**<br/>P1–P7 closed?`"}}
  E2["`**Epic 2 · dispatch loop**<br/>tag → bead → claim → launch`"]
  E3["`**Epic 3 · enforcement**<br/>launch: auto, return contract`"]
  E4["`**Epic 4 · real mix**<br/>plan and research modes`"]
  E5["`**Epic 5 · delight**<br/>optional polish`"]
  R2["`**E2 plan decides**<br/>seams S1–S13`"]
  R3["`**New in sase-core**<br/>launch field, return role`"]
  R4["`**New in sase**<br/>land closes task bead`"]
  E1 ==>|"lands + live pilot"| G1
  G1 -->|"yes"| E2
  R2 -.->|"shapes"| E2
  E2 -->|"lands"| E3
  R3 -.->|"built in"| E3
  E3 -->|"lands"| E4
  R4 -.->|"built in"| E4
  E4 -.->|"optional"| E5
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3
  class E1,E2 focus
  class G1,R2 decision
  class E3,E4,E5,R3,R4 muted
  class E3,E4,E5,R3,R4 proposed
```

</details>

## 1. The epics after beads-2

The plan is in `plan:202612/bob_sase_agent_identity.md` § "Follow-up epics", which
implements the phasing in
`research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md`.

| Epic                  | What Bryan gets                                                                                                                                       | Main work (repo)                                                                                                                                                                                                                                                             | Exit test (from the report)                                                                                                       |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **1 · beads-2**       | `#bob(<note>:<id>)` on any launch names the agent on its task line: `[[agents/2026/<name>\|🤖 <name>]]`, a Work Log pickup line, and a chip.          | bob-cli `bob agents requests/update/list/show/bind`, `#agent` family reserved, `%a`; bob-sase macro, `sase bob bind/refresh/scan --dry-run`; bob-plugins chip; sase scheme guard ✅                                                                                           | A TUI launch and a research swarm each show one named chip after one sync. Replay adds no duplicates.                             |
| **2 · dispatch loop** | Type `#agent` on an open task. Within about 2 min it becomes the agent link, and a worker named after the bead runs.                                  | bob-sase routine on athena: settle → draft `task(bob)` bead (`bob:req:<digest12>`) → claim through the guarded bind → launch. Also caps (12/day, 5/tick, 8 awaiting review), refresh and harvest, `⚠️ AGENT:` refusal rows, claimed-digest dedupe. bob-cli `agents.writer`. | From the task line alone you can name the agent, see its state, and open its result. A crash after bead-create converges to one bead and one worker. |
| **3 · enforcement**   | A close without a return is refused. `review` appears only after host completion. The Agent Card lets Bryan accept or redo.                           | sase-core `launch: auto` plus provenance, and triage-tick admission (kill switch, dependencies closed, daily cap); the `return` field role plus `close.require_evidence`; the Agent Card (bob-plugins); redo generations; review backpressure.                                | A close without a return is refused. A finalizer failure never shows `review`.                                                    |
| **4 · real mix**      | `#agent_plan` and `#agent_research` work; a Delegate action; an Agents dash.                                                                          | The PlanApproval and epic chip, the swarm → report → `#ref` flow, the Delegate stage, the Agents dash, and personal areas opted in one by one.                                                                                                                                 | (not specified)                                                                                                                   |
| **5 · delight**       | Answer gates from the card, a status bar, and goal binding.                                                                                           | Tailscale gateway, status-bar counts, goal binding once goals bind at spawn.                                                                                                                                                                                                  | optional                                                                                                                          |

**What beads-2 hands to epic 2, as of now:**

| Hand-off                                                            | Where       | Status now                                                                                       |
| ------------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------ |
| `external_ref` scheme guard (`bob:` refs normalize to `""`)         | sase        | ✅ landed, `5e1b281a63` (beads-2.1)                                                               |
| `bob agents` noun, `#agent` reservation, `%a`, agent-note species   | bob-cli     | ⏳ in progress. Not on master; bob-cli is still at 0.9.0 with no `agents` subcommand              |
| BobClient, `sase bob status/doctor`                                 | bob-sase    | ✅ scaffolded (`a476533`). The fixtures are provisional; see P1                                   |
| `#bob` macro, `sase bob bind/refresh/scan`                          | bob-sase    | ⏳ in progress (beads-2.7, 2.8)                                                                   |
| Chip and glyph (the `claimed`/`queued`/`held` states are reserved)  | bob-plugins | ⏳ in progress (beads-2.9)                                                                        |
| Install, config, README, fixture smoke test, pilot checklist        | chezmoi, dev | ⏳ beads-2.10                                                                                    |

## 2. Before launching epic 2: the pre-launch checklist

| #      | Item                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Owner                                | Why it blocks                                                                                                                                                                  |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **P1** | **Land epic 1 for real, then reconcile the contract.** The bob-cli `agents` verbs must be on master and installed on every host (hosts run `just install` from master; crates.io lags by up to a day). Re-record bob-sase's `tests/fixtures/bob/*.json` against real output. Set `BOB_AGENTS_RELEASE` (`bob_client.py:46`, `"0.10.0"`) to the actual release. This is beads-2.6's `PROPOSED FOLLOW-UP`.                                                                                                                                                                                                 | beads-2 land agent                   | Epic 2's bridge builds on these JSON shapes. bob-sase wrote them before bob-cli shipped, so the names may drift.                                                               |
| **P2** | **Run the live pilot**, using the checklist in beads-2.10's close note. **Add the report's missing phase-0 exit:** tag five _real_ tasks and confirm `sase bob scan --dry-run` classifies all five correctly. Epic 1 only smoke-tests a fixture vault.                                                                                                                                                                                                                                                                                                                                                  | Bryan                                | The dry run is exactly the classifier epic 2 will act on. A wrong route in epic 2 launches an agent.                                                                           |
| **P3** | **Re-point Bob's tracking chain.** `sase.md ^e2-bob-sase` ("Implement E2 of bob-sase epic chain!") depends on `^ref-bob-task-agent-delegation`. That is the _bob-cli sidecar_ design: no new repo, `bob sase sync`. The lead report rejected it as "prior 2". Meanwhile `^ref-bob-sase-agent-loop`, the epic's actual basis, is `[-]` "superseded by" it. `bob.md ^bob-sase` chains off E2.                                                                                                                                                                                                              | Bryan (agents never write the vault) | An E2 planner or reviewer who follows Bob's links reads the wrong design.                                                                                                      |
| **P4** | **Write the deferred bob-cli decision records.** The epic 1 plan's "memory carve-out" defers four: the line-borne agent link and agent-note species; the `#agent` reservation and the refusal under agent signatures; pickup raises the lane; the agent note is the only write target after bind. bob-cli's `sase/memory/decisions/` has none of them today. The land agent should turn the phase proposals into `memory` task beads.                                                                                                                                                                    | land agent → memory beads            | Epic 2 workers must cite `decisions:<keyword>`. Without the records, every worker re-derives the epic 1 contract.                                                              |
| **P5** | **Settle routing and privacy now that beads-1 is in flight** (three decisions, listed below the table).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Bryan → E2 plan decisions            | These are privacy and scope calls the plan must not guess.                                                                                                                     |
| **P6** | **Finish the `beads` → `dev` rename and verify it.** I found no general re-prefix command. `sase bead doctor -I` only repairs a prefix that leaked a raw project key, and existing IDs keep their prefix. Confirm that `dev-2` resolves, and that the epic plan's `bead_id:` and page links follow it.                                                                                                                                                                                                                                                                                                   | Bryan / sase                         | The E2 plan names its predecessor. Cite `plan:202612/bob_sase_agent_identity.md`, which is stable, rather than a bead ID.                                                       |
| **P7** | **Triage beads-2.1's two worker-environment follow-ups.** First, a stale `sase_core_rs` 0.44.2 in agent-opened sase checkouts makes 13 tests fail on a clean base. Second, `sase validate` fails on the missing dev `attachments` sidecar; beads-1's publish phase has Bryan create `dev--attachments`.                                                                                                                                                                                                                                                                                                   | land agent                           | Minor for epic 2, which makes no sase change. It is a real blocker for epic 3's sase and sase-core phases, whose `just check` would fail for reasons unrelated to the change. |

**P5, the routing and privacy decisions:**

- **(a) Where do `dev.md` tasks route?** `dev.md` is named `dev`, which matches project
  `+dev`, but it also lists `project_name_aliases: [tailnet]`, which matches `+tailnet`.
  After beads-1, `dev--beads` is public, and `dev` is not in the `public_ok` seed.
  Pick one target, and add `dev` to `public_ok` or leave it out on purpose.
- **(b) Add a v1 dispatch allowlist.** The report's R7 says v1 covers only
  _allowlisted coding projects_. But `body--beads`, `cash--beads`, `job--beads`, and
  `love--beads` are already private, so under epic 1's scan rules (route + visibility)
  those life-area tasks would be **eligible**. A `dispatch_ok` list, separate from
  `public_ok`, closes that.
- **(c) Prune the `public_ok` seed.** bob-plugins and sase-spotify are not enabled
  SASE projects on this host.

Bead-store visibility, checked live with `gh repo view`: bob-cli and sase are
**public**. body, cash, job, love, dev, and tailnet are **private**, and dev flips to
public with beads-1. nut has no bead store, so it is treated as public (fail closed).

## 3. Seams the epic 2 plan must decide

These were verified in code. Each comes with a recommended call.

![Where would epic 2 create a duplicate agent note?](bob_sase_epics_after_dev2__cld_assets/claim_launch_seam.png)

_Figure 2. Epic 2 claims the task before any run exists. If the worker then reruns epic
1's `#bob` macro, the bind sees the same stem with a new run key. Under epic 1's rule
that adds a numbered second note and a "picked up (after …)" Work Log line, unless
bind learns to adopt a claimed note. (Mermaid CLI 12.0.0; 856 × 645 px, fit 76%.)_

<details><summary>Mermaid source</summary>

```mermaid
---
title: "Where would epic 2 create a duplicate agent note?"
accTitle: "Claim-before-launch identity seam"
accDescr: "The bridge drafts an open bob bead and claims the task before any run exists. It then launches the bead with feedback that carries the bob macro. The macro pre-step binds again with the real run key; it must adopt the claimed note rather than add a numbered second note. Post-steps then record the return on the same note."
config:
  sequence:
    actorMargin: 18
    messageMargin: 20
    diagramMarginX: 4
    width: 130
---
sequenceDiagram
  autonumber
  participant X as bridge (bob-sase)
  participant V as bob (vault)
  participant S as SASE launcher
  participant W as worker and bob macro
  X->>S: create open task(bob) bead<br/>external_ref bob:req:digest12
  X->>V: claim: bind --agent bead-id<br/>no run yet, state claimed
  X->>S: submit launch from open<br/>feedback carries #35;bob(locator)
  S->>W: start worker named bead-id
  W->>V: pre-step bind with run key<br/>must ADOPT the claimed note
  Note over V: epic 1 rule today: same stem,<br/>different run → new note "-2"
  W->>V: post-step update<br/>review / review_thin / failed
```

</details>

| #       | Seam                                                                                                                                                                                                                                                         | Evidence                                                                                                         | Recommended call                                                                                                                                                                                                            |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **S1**  | **Identity across claim and launch.** The bridge claims with `--agent <bead-id>` before any run key exists. The worker (named `<bead-id>`) rebinds with a run key, which creates a "-2" note under epic 1's "same stem, different run → suffix" rule.        | Epic 1 plan, phase `agent-bind` step 2. Worker naming: `work_prompt.py:93` `%id(!{bead_id}, bead={bead_id})`.    | The claim writes `state: claimed`, `origin: dispatch`, and no run. Bind **adopts** a note whose run is empty and whose agent matches: no suffix and no second Work Log line. Pin this with a replay test.                   |
| **S2**  | **How dispatched workers return.**                                                                                                                                                                                                                           | `submit_task_launch_for_project(project, bead_id, *, feedback, origin)` (`task_launch.py:123`). Feedback becomes a prompt line (`work_prompt.py:73-101`). | Pass `feedback="#bob(<locator>)"`. Epic 1's prompt part (the quoted snapshot and the `bob-return` block) and its post-steps then run unchanged. The first phase should verify that feedback is macro-expanded.             |
| **S3**  | **Creating the bead.** `agent_creatable: false` is refused for _every_ `sase bead create`, the bridge's included.                                                                                                                                            | `task_types/fields.py:64-65`, `cli_crud_create.py:193-198`.                                                       | Create through the Python API (`project.create(…, task_type="bob", external_ref=…)`), as the GitHub mirror does (`external_mirror/_issue_apply.py:99-110`).                                                                |
| **S4**  | **Which status to launch from.** Setting `ready` raises a TaskTriage gate, which the 300 s triage tick only cancels after the launch.                                                                                                                         | `cli_work_task.py:134` accepts `open`, `ready`, or `in_progress`. `_bead_task_triage_tick.py:238-262`.            | Launch straight from `open`. Use `ready` only as the fallback: a request held for more than 24 h becomes an ordinary TaskTriage gate. That previews R3's "degrade to triage".                                              |
| **S5**  | **Caps and dependencies.** SASE checks neither today.                                                                                                                                                                                                        | `_bead_task_triage_state.py:159-195`, `cli_work_task.py:128-138`.                                                 | Epic 2 enforces 12/day, 5/tick, and 8 awaiting review in the bridge. Epic 3 moves them into core.                                                                                                                         |
| **S6**  | **Scope of the `agents.writer` pin.** If it pins `bind` and `update`, epic 1's manual `#bob` binds on apollo and the Mac break.                                                                                                                              | `check_writer` is copied per file (`gmail/sync/command.rs:1021`, `attach.rs:877`, `unarchive.rs:870`).          | Pin only the bridge's claim path. Factor one shared `check_writer` helper instead of a fourth copy.                                                                                                                        |
| **S7**  | **Contract additions.** The agent note has no `bead`, `bead_url`, or `store`, and bind has no state or origin flags.                                                                                                                                          | bob-sase `models.py:324-344`. Epic 1's v1 frontmatter.                                                           | These are additive fields within `schema_version: 1` (bob-sase models ignore extras), plus `--state claimed --origin dispatch` or a `claim` alias.                                                                          |
| **S8**  | **Refusal rows.** The `GMAIL ROUTE` helper is hard-wired to its own marker.                                                                                                                                                                                  | `native/gmail/sync/health.rs:45,788`.                                                                            | Parameterize `apply_warning_edit` by marker rather than copying it, then add `bob agents refuse --task … [--clear]`.                                                                                                      |
| **S9**  | **Settle-skip for `%a`.** The requests JSON carries no signal of where a tag came from.                                                                                                                                                                      | Epic 1 `agents-requests` schema.                                                                                 | v1: settle everything. That costs about 1 min. Add a capture provenance field only if the pilot shows the latency hurts.                                                                                                   |
| **S10** | **Which hosts run the routine.** `axe.routines` in a plugin's `default_config.yml` runs on every host that has the plugin installed.                                                                                                                         | `plugin-api.md:553-605`. `default_config.yml:1516-1518` (`run_every`).                                           | Ship it default-off and enable it in athena's chezmoi config. The writer pin is the second lock.                                                                                                                           |
| **S11** | **Seeing closed tasks.** Withdraw and "Bryan settles first" need the lane of a _closed_ task.                                                                                                                                                                | Epic 1 lists only live lanes, and bind exits 2 on closed tasks.                                                  | `requests --task` returns closed lanes (`eligible: false`) instead of erroring. Check this when epic 1 lands.                                                                                                             |
| **S12** | **Route precedence.** The rule between note name, alias, and `sase_project:` is unspecified, and `dev.md` matches two projects. `sase_project:` appears nowhere in bob-cli; it is only free-form frontmatter.                                                  | `dev.md` frontmatter. bob-cli has no `sase_project` mention.                                                     | Precedence: `routes` > `sase_project:` > note name > alias. Two matches on one note means refuse ("ambiguous route"). Document `sase_project:` in `vault-format.md`.                                                      |
| **S13** | **Harvest window.** `sase agent list -j -a` keeps at most 50 finished agents per project and has no bead field.                                                                                                                                              | `agents/cli_list.py:63-124`.                                                                                     | Harvest on every 60 s tick and match on agent name = bead ID. The macro post-step (S2) is the primary path; harvest is the backstop.                                                                                      |

**Already answered (the report's Q15 spike, partly):** launch submission takes a file
lock and reuses an active launch for the same bead (`task_launch.py:101-102`), and the
worker name is the bead ID. Launch correlation therefore needs no new persistence.

### A suggested phase sketch for epic 2 (for the planner; not decided)

| Phase              | Repo        | Depends on   | Scope                                                                                                                                                                              |
| ------------------ | ----------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `claim-contract`   | bob-cli     | (none)       | S1, S6, S7, S11: bind adopts a claimed note, the claim gets state and origin, the note gets `bead`/`bead_url`/`store`, `--task` reports closed lanes, and `agents.writer` guards the claim path. |
| `refusal-rows`     | bob-cli     | (none)       | S8: parameterize the warning-row helper, then add `bob agents refuse`.                                                                                                             |
| `bob-task-type`    | bob-sase    | (none)       | `sase_task_types: bob` with `agent_creatable: false`, `triage.min_plus_ones: 0`, and a `body_template` that says never edit the vault, ask when unsure, and end with `bob-return`. |
| `intake`           | bob-sase    | first 3      | S3, S4, S5, S9, S12: settle, draft through the Python API, claimed-digest dedupe, claim, launch from `open` with `#bob` feedback, caps, `dispatch_ok`.                           |
| `routine-harvest`  | bob-sase    | `intake`     | S10, S13: axe routine (default-off), refresh and harvest, withdraw and settle-first, held → `ready` after 24 h.                                                                   |
| `pre-claim-chip`   | bob-plugins | (none)       | Labels for the reserved `◌ starting`, `◌ queued`, and `◌ held · <reason>` states, plus styling for the refusal row.                                                              |
| `rollout`          | chezmoi, dev | all         | Enable on athena, writer pin, caps. A fixture end-to-end test that includes a crash after the draft. A pilot checklist.                                                           |

## 4. Later epics: prerequisites already checked

- **Epic 3** depends on sase-core work that does not exist yet:
  - task-type field roles are only `data` and `template`
    (`sase_core/src/task_type/spec.rs:31`);
  - there is no `close.require_evidence`, no bead `launch` field, and no
    dependencies-closed admission check.
  - **Naming hazard:** `%auto` is already a SASE directive that auto-resolves
    plan and notification gates, so `launch: auto` could be misread. Say "approved
    launch" in the docs.
- **Epic 4.** `#agent_plan` relies on a fact the report asked to verify, and it is
  **false**. The `bd/land_epic` macro closes only phase or plan parents
  (`default_config.yml:2526-2536`), so a task bead that spawned an epic stays open. That
  needs a small sase change or a bridge-side close. The privacy prerequisite for
  "personal areas behind private stores" is **already met** for body, cash, job, and
  love; what remains is opting each one in.
- **Epic 5** depends on goals binding at spawn, which the report says does not exist.
  I did not re-verify this.

## 5. Notes for whoever plans epic 2

- **Read these:** the lead report (§4 pickup protocol, §5 invariants, reliability
  table), `plan:202612/bob_sase_agent_identity.md`, and this report's §2–3. Ignore
  `bob_task_agent_delegation` (see P3).
- **Quote any frontmatter title that contains `#`.** beads-2.2's title was cut to
  "Reserve the" because an unquoted `#agent` started a YAML comment.
- **Scope check:** epic 2 touches bob-cli, bob-sase, bob-plugins, and chezmoi only.
  If a phase reaches for sase or sase-core, it belongs in epic 3.
- **Privacy of planning itself:** once beads-1 publishes `dev--agents` and
  `dev--research`, prompts and reports that quote live vault tasks become public. Use
  fixture tasks in examples.

## Sources

- `plan:202612/bob_sase_agent_identity.md` (epic 1 plan; its follow-up epics list) and
  `plan:202612/make_dev_repos_public.md` (beads-1).
- `research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md` (lead design and
  phasing), read through `sase artifact read`.
- Beads `beads-2` and `beads-2.1`–`beads-2.10`: status and `PROPOSED FOLLOW-UP` notes.
- Code, opened through `sase repo open`: sase, sase-core, sase-github, bob-cli,
  bob-plugins, and bob-sase, at the commits listed at the top.
- Live state: `sase project list`, `gh repo view <store> --json visibility`, and
  `bob query` plus a read of the frontmatter in `sase.md`, `bob.md`, `dev.md`, and the
  `ref/chat/*` notes.
