# Bob → SASE delegation: one gesture, one link, one card

> **Research query:** Should Bryan build one or more new repos (`bobs-org/bob-sase`?)
> that integrate bob-cli's Obsidian tasks with SASE so agents for simpler tasks launch
> easily or automatically: certain tasks (a `#sase` tag?) becoming task beads, perhaps
> via the existing bug-mirroring infrastructure, that auto-launch a SASE agent (with a
> *generic* way for a bead create or update to trigger a launch), the Bob task making it
> immediately clear which agent picked up the work, and agents required to store
> evidence on the bead that is linked or rendered on the Obsidian task? Critique the
> plan and say whether a different approach would be better, adjust the requirements
> where justified and call those changes out, be ambitious where extra scope is
> genuinely useful, draw on and improve upon the two rejected prior swarms, and
> recommend an intuitive, reliable, and beautiful solution.

![Infographic: close the task-to-agent loop. Seventeen delegated tasks name zero agents; one #agent gesture becomes a named agent link, a return with evidence, and a review card; the bob-sase bridge sits between Bob and SASE; ship in phases 0 to 5](bob_sase_agent_loop_infographic.png)

## Bottom line

**Build it** — [phased](#phasing-and-pilot), with one hard prerequisite bug fix, and with the loop's value
re-centered: the expensive thing today is not launching agents (Bryan launches dozens
a day); it is the **open loop**. Live vault, re-verified this turn: 17 tasks sit
parked in `[/]`, every one delegated to an agent or research swarm, and **zero** name
the agent that took them — the Work Log says `athena agent` or `apollo research`. Every
return starts an evidence hunt across the TUI, bead pages, and git logs, on the right
machine. The feature worth building is the closed loop **Bob task → named agent →
required evidence → review from the task line**, with auto-launch as the convenience
on top, not the headline.

All four researchers independently reached "build." They disagreed on five design
calls (repo, tag, wire shape, launch mechanism, rerun semantics); [§ Disagreements and
calls](#disagreements-and-the-calls-i-made) resolves each with evidence.

*Lead consolidation of four independent reports (`__cdx`, `__cld`, `__grk`, `__mus`,
in this directory) plus the lead's own verification, 2026-12-14. Everything marked
**proposed** does not exist today.*

### The recommended solution in one paragraph

Bryan writes **`#agent`** on an open task (by hand, via capture `%a`, or a Task Card
**Delegate** action). On one pinned host, the **`bobs-org/bob-sase`** bridge — a new
SASE plugin, the only process that talks to both sides — reads settled requests
through a small versioned `bob agents` JSON contract, creates a draft `task(bob)` bead
keyed by a unique `external_ref`, then **claims** the task in exactly one guarded
vault write: the tag is consumed and replaced on the task line by
`[[agents/2026/<bead-id>|🤖 <bead-id>]]`, the lane rises `[ ]` → `[/]`, and a Work Log
pickup line is stamped. The bridge approves the bead with a human-only, per-bead
[**`launch: auto`**](#generic-auto-launch) field (proposed, sase-core); SASE's existing triage tick admits it
through runner slots plus three new predicates (kill switch, dependencies closed,
daily cap) and submits the same launch the TaskTriage gate's Launch button runs. The
worker's name *is* the bead ID, so the task line, the TUI, commit footers, and the
hosted bead page share one identity. The agent must close through a [**return
contract**](#evidence-and-the-return-contract) (outcome, summary, verify line, ≥1 piece of evidence), host completion
gates publication, and the bridge harvests everything into a Bob-owned **agent note**
whose frontmatter drives a quiet chip and an [**Agent Card**](#what-you-see-on-the-task) — the review surface where
Bryan accepts (`[x]`), re-delegates with feedback, or drops. Only Bryan settles.

![What happens between #agent and review?](bob_sase_agent_loop__final.delegation_loop.png)

*Figure 1. The bridge is the only process that talks to both sides: bob writes every
vault byte, SASE owns launch admission and evidence enforcement, and Bryan starts and
finishes the loop in Obsidian. (Mermaid CLI 12.0.0, PDF-mirroring config;
718.5 × 815.5 px, fit 90.9%.)*

```mermaid
---
title: "What happens between #agent and review?"
accTitle: "One delegated Bob task, end to end"
accDescr: "Bryan tags a task. The bob-sase bridge reads the settled request through bob, creates a draft bead, claims the task in one guarded vault write that swaps the tag for the agent link, then approves the bead for launch. SASE runs an agent named after the bead, which must close with a return and evidence. The bridge renders the result into the Bob-owned agent note, and Bryan accepts or re-delegates from Obsidian."
config:
  sequence:
    actorMargin: 16
    messageMargin: 22
    diagramMarginX: 4
    width: 120
---
sequenceDiagram
  autonumber
  actor B as Bryan
  participant V as bob (vault)
  participant X as bridge (bob-sase)
  participant S as SASE
  B->>V: add #35;agent
  X->>V: read settled<br/>requests
  X->>S: create draft bead<br/>(unique external_ref)
  X->>V: claim: tag to link,<br/>lane [/], Work Log
  X->>S: approve launch<br/>(launch: auto)
  Note over S: agent = bead id,<br/>close needs return<br/>+ evidence,<br/>host completion
  X->>S: read bead,<br/>agent, gates
  X->>V: render<br/>agent note
  B->>V: Agent Card:<br/>[x] or redo
```

## Is this a good idea? (critique)

**Yes — for a different reason than the request gives.** Launch friction is already
low. The real costs are (a) *identity loss* ([T3](#ground-truth)), (b) *review cost* — every return is
an evidence hunt, and (c) *host coupling* — you must be at a terminal on the right
machine. The loop pays for itself by making the task line answer "who has this, what
did they return, what do I decide?" on every device the vault syncs to.

**Review capacity, not launch throughput, is the binding constraint.** Easy delegation
manufactures review debt. So the design spends its polish on the review surface (the
chip and Agent Card), adds review backpressure (auto-launch holds while too many
returns await), and measures success as **minutes of human effort per accepted
result** — never launch count.

Ways this goes wrong, and the guard for each:

| Risk | Guard |
| --- | --- |
| A half-typed task launches (Obsidian autosaves; sync pushes every ~15 s) | Settle rule: claim only after the task block's digest is stable across two bridge ticks ≥60 s apart. Capture `%a` and Delegate skip settle (complete gestures). |
| Same-line sync conflict quarantines the note | **Exactly one task-line write per delegation** (the claim), digest-guarded, made only after settle. All later churn goes to the agent note. |
| An agent forges a request to launch more agents | bob refuses to write reserved tags when `agent.name_env` resolves; `launch: auto` and `task(bob)` creation refuse inside agent runs; daily caps bound the blast radius. Raw-file forging stays possible on a single-user system — say so honestly; `sase bob doctor` flags suspicious request commits, report-only. |
| Bulk tagging burns a day's budget | Daily cap, burst breaker (>N new requests in one tick → one gate: "launch 3 / all / dismiss"), review backpressure. |
| Private text lands in a public bead store (T10) | Per-project `public_ok` allowlist; screenshots always attached privately; Gmail-derived tasks refused in v1; 🔒/🌐 shown before dispatch. |
| Restored/undone edits re-trigger old requests | Lane filter (T2) + `enabled_since` cutover + **claimed-digest dedupe** (a request digest that already produced a bead never launches again — see [Rerun](#review-redo-and-withdraw)). |
| It becomes a second backlog to groom | No inventory sync, no backfill, no whole-vault scan — only tagged tasks cross, and refusals render in place on the task. |

**Rejected alternatives** (argued across all four reports): an Obsidian command that
launches directly (no durable request; breaks off-host; keep commands as sugar that
writes the tag); bob-cli owning the loop (`bob sase sync` — puts Python-shaped
orchestration on a Rust daily release train and shells to sase for everything; T11
shows the opposite direction already works); generalizing `external_mirror` into a
tracker framework (one consumer; violates corpus-before-mechanism; import its kit
instead); SASE Goals as the bridge object (right semantics, but goal binding at spawn
is not implemented — keep the `bob` type goal-ready and revisit); status drawers or
fields in the task block (churn + conflict risk; rejected by every report).

### Why the two prior consolidations were rejectable

Prior 1 (`sase--research`: *delegation bridge*, `sase-org/sase-bob`, keep `#sase`) and
prior 2 (`bob-cli--research`: no new repo, `#agent` recipes, `bob sase sync` in
bob-cli) both reached "build," then **split on the two questions the request actually
asked** — new repo or not, `#sase` or `#agent` — and both bundled three separable
problems (identity, dispatch, generic auto-launch) into one product with heavy
machinery (journals, recipes, ~10 bespoke admission guards, Work Log milestone
streams, child-wire anatomy work). Specific defects this swarm found that neither
prior flagged: the Dataview `!completed` pitfall (T2), the single-identity collapse of
all tasks in one note (T7), the line-borne-wire precedent that removes the anatomy tax
(T12), Bryan's own cooling note on `[@]` (T13), and the fact that research swarms —
not direct agents — are the majority of real delegations (T3).

## Ground truth

Facts the design stands on. Each was verified by at least one researcher against
pinned revisions (sase `1917d5d6`, sase-core `3fcd576d`, bob-cli `1e287d8f`,
bob-plugins `ce97dbf9`); items marked **[lead]** were independently re-verified by me
this turn against the live vault and source.

| # | Fact | Why it matters |
| --- | --- | --- |
| T1 | **[lead]** `#sase` has 100 uses, all Done/Cancelled, 0 open — and they are *topical* ("Add support for running `sase run` as daemon! #sase"). `#agent` has 0 uses. | `#sase` is live vocabulary meaning "about the SASE project." A future topical use would silently delegate. This decides the tag question. |
| T2 | Dataview's `!completed` treats cancelled `[-]` as not completed: a naive `#sase AND !completed` filter matches 57 cancelled tasks (cld). | Intake must filter by Bob's lane (`[ ]`, `[*]`, `[/]`), never by `!completed`. |
| T3 | **[lead]** 17 `[/]` tasks, 17/17 with Work Logs naming only host+role, 0 naming an agent; 10 of 17 went to research swarms, not direct agents (cld, grk). | Identity is the daily pain, and research is the *majority* delegation mode — the design must plan for it. |
| T4 | Worker name = bead ID, but only on `sase bead work` (`work_prompt.py` emits `%id(!<bead_id>, bead=<bead_id>)`). TUI and research launches use freeform `%id`s. | "Which agent?" is answered by construction on the bead path; manual launches need a *bind* verb instead. |
| T5 | **[lead]** `submit_task_launch_task` locks, reuses an active launch, and runs `sase bead work <id> --yes-to-all`; the TaskTriage gate's Launch calls exactly this. Launch-type gates never auto-resolve. | Auto-launch needs a *decision*, not a new launcher — and it must be framed as an approval that already happened elsewhere, not gate autonomy. |
| T6 | Runner slots (`max_running_agents`, `%queue`) already bound concurrency. **[lead]** The triage tick's `dependencies` dict is dependency-injection plumbing; neither it nor `bead work` checks open blockers. | Admission exists; only a deps-closed predicate (and caps) must be added. |
| T7 | **[lead]** `normalize_external_ref("bob:bob.md#^alt-f", …)` → `bug:<project>#bob.md`: the scheme is stripped, the last path segment kept, so *every task in one note collapses to a single identity*, and the mirror's identity index would treat it as a GitHub issue. `external_ref` is unique per store, enforced in sase-core. | The scheme guard is a hard prerequisite (and a standalone bug worth fixing regardless). Once fixed, bead creation is crash-safe and idempotent. |
| T8 | The GitHub mirror hardcodes type `github`, keys on `int` issue numbers, creates beads that never launch, and never writes back. Its *kit* (backoff, state, report, create budget) is reusable. | Reuse the primitives, not the pass. Bob is a push source with write-back, not a pull-mirrored tracker. |
| T9 | Task-type fields have roles `data` and `template` only; the close path has no typed fields. Beads already carry attributed notes, private/public attachments, artifact refs, `page_url`, and `SASE_BEAD=` commit footers. | A third field role, `return`, is the smallest generic evidence contract. Harvest existing storage; invent none. |
| T10 | `bobs-org/bob-cli--beads` and `sase-org/sase--beads` are **public** repos. | Task text and screenshots would be published without per-project opt-in and private attachments. |
| T11 | SASE already drives `bob`: the `research-highlights` file hook runs `bob ref create` to deliver reports into the vault. | Precedent for the bridge direction — a SASE-side plugin calling `bob` verbs works today. |
| T12 | **[lead]** bob-cli `docs/gmail.md:1013`: "The link is the wire. Every open `#task` whose **own line**, or a direct link-only child bullet, links a saved mail note watches that thread." The anatomy registry's `wire` role is otherwise Gmail-folder-only; command chips may only run `bob`. | A **line-borne** link is already a first-class Bob wire shape — the agent link needs no new anatomy entry, no vectors, no glyph registry work. |
| T13 | **[lead]** `bob.md:345-348` (`^assigned-task-status`): the `[@]` "assigned" lane idea is parked to 2027-03, with Bryan's 2026-10-27 note "I'm not sure I love this one now. Maybe an agent log bullet would be better?" | No new checkbox status. A Work Log pickup line *is* the agent log bullet Bryan asked for. |
| T14 | Routing data exists (`project_name_aliases`, enabled SASE projects for every coding area); capture reserves edge clock tags (`#off`, with `%o` sugar) and refuses writes under `agent.name_env`; vault sync is ~15 s across three machines with conflict quarantine; task moves repair links per-file, not transactionally. | Routing needs no new per-task data; tag reservation, agent-refusal, settle windows, and single-writer discipline all have existing shapes to copy. |
| T15 | Host completion is real: finalizers can be required and verify postconditions after the provider returns; a closed bead alone is a claim, not a result. Bryan's own TUI `work` snippet is `#plan %m:@xlarge …` — his manual delegations usually plan first. | "Review" may only be published after host completion; and the auto path's size default should *not* assume his manual habits (those stay on bind/plan modes). |

## Requirement adjustments (explicit)

| # | You asked | Recommended | Why |
| --- | --- | --- | --- |
| R1 | Tasks with a `#sase` tag create a bead | [**Yes, but spell it `#agent`.**](#the-gesture) A transient request token consumed at pickup, replaced by the agent link. Family reserved day one: `#agent` (do it), `#agent_plan` (plan first), `#agent_research` (swarm); v1 ships bare `#agent`. Only live open (`[ ]`, `[*]`, `[/]`), unblocked, routed, settled tasks qualify; no history scan, no backfill. | T1: `#sase` is your live *topical* vocabulary; a future "about SASE" tag would silently delegate. `#agent` names the intent, has zero collisions, and underscore modes are Bob-idiomatic (`#awaiting_reply`). |
| R2 | Use the bug-mirroring infrastructure | **Reuse its primitives** (unique `external_ref` once the T7 guard lands; backoff/state/report/budget kit), **not the pass**. | T8. Bob pushes explicit requests that must launch and write back; the mirror pulls drafts that never do. |
| R3 | Bead create/update triggers auto-launch, generically | [**A per-bead, human-only `launch: auto` approval field**](#generic-auto-launch) (proposed, sase-core), honored by the existing triage tick through runner-slot admission plus three predicates (kill switch, deps closed, daily cap), falling back to the TaskTriage gate after two failed launches or a 24 h hold — degrades to triage, never to silence. | T5, T6. Approval belongs to a *request*, not a type; any trusted surface (Bob, CLI, Telegram, a GitHub label later) sets the same field with recorded provenance. |
| R4 | Immediately clear which agent picked it up | [**The agent link replaces the tag on the task line:**](#what-you-see-on-the-task) `[[agents/2026/<bead-id>\|🤖 <bead-id>]]`, plus one Work Log pickup line. bob-plugins adds a state chip. | T12: line-borne links are already wires — visible in every rendering (Tasks queries, walk cards, GitHub, grep, plugins-off) with **no anatomy change**. T13: the Work Log line is the "agent log bullet" you asked for. |
| R5 | Agents store evidence → rendered on the task | **(a)** SASE enforces a [**return**](#evidence-and-the-return-contract) at close (outcome, summary, verify, ≥1 evidence ref or an explicit no-evidence reason). **(b)** Publication waits for host completion. **(c)** The bridge harvests into the Bob-owned agent note; the task shows it *through* the link (chip + Agent Card); the task block is never rewritten on return. **(d)** Agents never write the vault. | One write per delegation; evidence reviewable on every synced device; a close event alone is a claim, not a result (T15). |
| R6 | *(implicit)* completion | **Bead done = ready for review, never `[x]`.** Only you settle (`[x]`/`[-]`), or re-tag for a new generation. | Preserves the human check your review walk already is. |
| R7 | *(added)* v1 scope | Direct work (`#agent`) in allowlisted coding projects. Refuse Gmail-derived tasks, recurring tasks, and `^prj` project lines, visibly. Plan and research modes next. | Smallest loop that proves identity, evidence, and review; your real mix (T3) arrives in phase 4 without migrations. |
| R8 | One or more new repos (`bobs-org/bob-sase`?) | **Exactly one: `bobs-org/bob-sase`**, a SASE plugin (Python package `bob_sase`). | It owns real versioned behavior (intake, claim, harvest, doctor, routine, commands), which requires SASE plugin entry points on day one; the vault side stays forever in bob-cli. See [Disagreements](#disagreements-and-the-calls-i-made). |
| R9 | *(added)* privacy | Public bead stores need per-project opt-in; screenshots always attach privately; the Delegate preview shows 🔒/🌐. | T10. |

## The design

### The gesture

- **`#agent` anywhere on an open task** — typed in Obsidian, added at capture (`%a`
  writes the canonical tag, mirroring `%o` → `#off`), or via a **Delegate** action on
  the Task Card (previews route `→ bob-cli 🌐`, mode, size; writes the tag through
  `bob`; chips run `bob` only).
- **Modes are spelled, not configured:** `#agent` = do it (size `medium`, no plan).
  `#agent_plan` = plan first (size `xlarge`; `phase_requires_plan` adds `#plan`, so
  the existing PlanApproval gate fires, then an epic lands). `#agent_research` = run a
  research swarm (reports already flow back as `#ref` tasks via `research-highlights`,
  T11). Capture reserves the family at the item edge (like `#off`) and **refuses to
  write it when `agent.name_env` resolves**, so agents cannot file requests.
- **Settle:** claims happen only after the block digest is stable across two ticks
  ≥60 s apart; `%a` and Delegate skip settle. Expected tag-to-link latency: one
  vault-sync round plus ~2 minutes.
- **Refusals render in place** as a managed child row (the `GMAIL ROUTE` pattern):
  `⚠️ AGENT: no SASE project for garden.md · add project_name_aliases` — recomputed
  every tick, removed when fixed.

### What you see on the task

Stored Markdown (plugins off, GitHub, nvim — also the source of truth):

```markdown
- [/] #task Fix images from Google Keep! [[agents/2026/bob-cli-k3|🤖 bob-cli-k3]] ^gkeep-images
	- The image should be rendered (like `%c` does) and `Z` should work on that line!
	- 🛠️ **WORK LOG**
		- *2026-12-14 18:33* — 🤖 bob-cli-k3 picked up on athena
```

Rendered (Live Preview), the alias's `🤖 ` hides at rest behind a monochrome
stroke-family glyph (exactly as wire envelopes hide `✉️`), and a chip follows the
link, reading **only** the agent note's frontmatter through the metadata cache
(mail-link-marks architecture: display-only, zero subprocesses, truthful or neutral):

| Agent-note `state` | Chip | Notes |
| --- | --- | --- |
| `claimed` | `◌ starting` | Bead drafted, approval pending. |
| `queued` / `held` | `◌ queued` / `◌ held · cap 12/12` | Typed reason, always words. |
| `running` | `● 12m` | Elapsed from `state_since` via the minute ticker; the vault is never rewritten for a clock. |
| `needs_you` | `? asks you` | A question or plan gate is open. |
| `review` | `✓ review · 3` | Return valid, host completion succeeded, 3 evidence items. |
| `review_thin` | `✓ review · no evidence` (amber) | Explicit no-evidence close. |
| `declined` / `failed` | `⊘ declined` / `✕ failed` | Reason on the card; a TaskTriage gate exists for failures. |
| `accepted` / `dropped` | none | You settled; the link fades with the closed owner. |

Identity by shape, never by color; state words always present; reduced motion and
forced colors respected — Bob's existing rules, no new palette.

**The Agent Card** (bob-plugins) is the review surface — hover, or `⌘↵` with the
cursor on the link (the `⌘↵ Gmail` convention), modeled on the Mail Close Card:

```text
╭─ bob-cli-k3 ────────────────────────────── ✓ ready for review ─╮
│ Fix images from Google Keep!                                    │
│ opus-5.5 · athena · 23m · bob-cli 🌐                            │
│                                                                 │
│ Done — Keep images now render inline and Z works on them.       │
│ Verify  capture a Keep note with an image, press Z on its line  │
│                                                                 │
│ Agent's claims        ✓ 1 renders like %c   ✓ 2 Z works         │
│ Evidence              ▣ ▣  2 screenshots                        │
│                       ⎇ 3 commits  a1b2c3d fix(gkeep): render…  │
│                                                                 │
│  ↵ accept   r redo with feedback   o open note   b bead page    │
╰─────────────────────────────────────────────────────────────────╯
```

Card actions run `bob` only: **accept** = `[x]`; **redo** writes a stamped feedback
note under the task and re-adds `#agent`; **open note**; **bead page**. The card
separates the agent's *claims* (summary, requirement claims) from host-attested
*facts* (commits, attachments, completion state).

### The agent note

`agents/<YYYY>/<bead-id>.md` is Bob-owned, one note per delegation generation,
mirroring the mail-note species: frontmatter facts (`agent`, `project`, `mode`,
`task` backlink, `state`, `state_since`, `model`, `host`, `outcome`, `summary`,
`verify`, `evidence` count, `store` visibility, `bead_url`,
`content: agent-authored`), a user-owned `## Notes`, and a bob-managed region between
markers holding the return callout, the agent's requirement claims (never ticked in
Bob), the evidence list, and a compact timeline. Agent text renders escaped and inert
(stray `#task`, `[k:: v]`, Templater syntax neutralized). Evidence images are imported
under `img/agents/<bead-id>/` (size-capped) so they render offline on every machine —
private bead attachments have no hosted URL. Only the pinned writer touches it. An
**Agents** dash section (*Needs you · Running · To review*) becomes a plain Dataview
query over these notes.

### Pickup protocol (crash-safe without a journal)

The order *draft → claim → approve* means a crash can never leave an untracked running
agent:

1. **Read:** `bob agents requests -f json` (proposed, read-only, versioned like the
   Mac-capture contract) lists live open tasks carrying the tag family: locator, block
   digest, lane, derived-Blocked reason, route (project + store visibility, or
   refusal), snapshot (title, numbered reqs, stamped notes, image paths), Gmail flag,
   prior agent links.
2. **Draft:** ensure a `task(bob)` bead in status `open` (never launches, never gates)
   keyed `external_ref = bob:req:<digest12>`; the core unique index makes this
   idempotent (T7 fixed). Screenshots attach privately.
3. **Claim:** `bob agents claim --task <loc> --expect <digest> --agent <bead-id>`
   (proposed) performs the one guarded vault transaction: create agent note, replace
   tag with link, mint `^block-id` if missing, raise to `[/]`, stamp Work Log. Digest
   mismatch → exit 3, retry next tick.
4. **Approve:** set `ready` + `launch: auto` (provenance: "Bryan via Bob `#agent`,
   18:33") and call the admission-checked submit (T5) for immediacy; the triage tick
   is the backstop.

Recovery reads the vault itself: a `claimed` note with an `open` bead means "finish
step 4"; an unclaimed draft older than an hour is closed `superseded` by
`sase bob doctor --repair`.

### Generic auto-launch

*`launch: auto` — proposed, sase-core + sase.*

The generic answer to "how does creating or updating a bead trigger a launch":

```bash
sase bead create -T 'task(bug)' -t "…" -z small --launch auto   # born approved
sase bead update sase-2ab --launch auto    # approve an existing ready bead
sase bead update sase-2ab --launch triage  # revoke, back to the gate
```

- **Human-only.** Refuses inside agent runs (teaching error, like `sase goal new`).
  The bead records `launch_approval {by, via, at}` as an attributed note. This
  respects "privileged gates never auto-resolve" (T5): the approval happened on
  another surface; no gate is bypassed.
- **Honored by the existing `bead_task_triage` tick.** For a `ready` task bead with
  `launch: auto`: `admit` → the same `submit_task_launch_for_project` the gate's
  Launch runs; `hold(reason)` → typed reason in the Beads pane (`deps open: sase-1x`,
  `daily cap 12/12`, `auto-launch off`), and a hold older than 24 h raises the
  ordinary TaskTriage gate; two failed launches → flip to `triage` and raise the gate
  with the failure. **Auto degrades to triage, never to silence.**
- **Admission adds only three predicates** over runner slots: a default-off beta flag
  (`bead.auto_launch.enabled`, via the normal flag workflow), all dependencies closed
  (the predicate T6 shows is missing — needed by *every* launch surface), and a daily
  per-project cap. Concurrency stays with `max_running_agents`.
- **Invariants** (adopted from cdx as the test contract, not as new machinery): one
  request digest → at most one bead → at most one live attempt; an ambiguous spawn
  outcome is *unknown* — reconcile the existing reservation, hold for repair, never
  blindly respawn; a late event from an older generation appends history, never
  regresses state; a completed or canceled request never becomes runnable because a
  bead reopens, a tag reappears, or a policy turns on; evidence-delivery retries never
  rerun the model.
- **Not tied to Bob:** Telegram "do it," a GitHub label, or your own CLI set the same
  field. Agent-filed types (`bug`, `flake`, `ci`, `feature`, `memory`) and the GitHub
  mirror keep their triage and corroboration bars; type-level auto-launch is
  deliberately *not* offered.

### Evidence and the return contract

*Proposed, generic.*

Task types gain a third field role, `return`, plus `close.require_evidence`:

```yaml
# bob task type, declared by bobs-org/bob-sase
fields:
  - {name: task,    type: string, role: [data]}              # locator, set at create
  - {name: outcome, type: enum, values: [done, partial], role: [return]}
  - {name: summary, type: string, max_length: 160, role: [return]}
  - {name: verify,  type: string, max_length: 240, role: [return]}
  - {name: reqs,    type: string, max_length: 400, required: false, role: [return]}
close:
  require_evidence: true   # ≥1 attachment, artifact ref, or SASE_BEAD commit
```

- A `done` close is refused with a teaching error until return fields exist and ≥1
  evidence item is attached — or the agent passes `--no-evidence "<reason>"`, which
  renders amber. Validation lives in core so every close entry point enforces it.
- A task the agent cannot or should not do closes `canceled` with a reason (`⊘
  declined`); "bigger than expected" closes with reason "needs a plan" and you re-tag
  `#agent_plan`.
- **Claims vs facts:** `review` publishes only after host completion succeeds (T15).
  The bridge harvests host-attested facts automatically — commits with
  `SASE_BEAD=<id>` footers, PR/stitch, attachments, artifact refs, `page_url`, model,
  host, duration — so agents record only judgment.

[The return-publication gate diagram](#figure-return-publication-gate) traces the proposed path a `done` return must clear: return fields plus evidence or a no-evidence reason, then host completion before review.

<div id="figure-return-publication-gate">

```mermaid
---
title: "Proposed: when is a return ready for review?"
accTitle: "Proposed return validation and review publication"
accDescr: "A done return needs complete return fields and either attached evidence or an explicit no-evidence reason. Either valid route then needs successful host completion before review can appear. Missing fields or evidence justification refuse the close; failed host completion shows failed, needs attention. A waived-evidence return stays amber."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 16
    wrappingWidth: 200
---
flowchart TD
  FIELDS{{"`**Return fields complete?**`"}}
  EVID{{"`**Evidence attached?**`"}}
  WAIVER{{"`**Explicit waiver reason?**`"}}
  REFUSE["`**Close refused**<br/>Teaching error`"]
  HOST{{"`**Host completion succeeds?**`"}}
  FAIL["`**Failed**<br/>Needs attention`"]
  REVIEW["`**Ready for review**<br/>Amber if evidence waived`"]
  FIELDS -.->|Yes| EVID
  FIELDS -.->|No| REFUSE
  EVID -.->|No| WAIVER
  EVID -.->|Yes| HOST
  WAIVER -.->|No| REFUSE
  WAIVER -.->|Yes| HOST
  HOST -.->|No| FAIL
  HOST -.->|Yes| REVIEW
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class FIELDS,EVID,WAIVER,HOST decision
  class REVIEW outcome
  class REFUSE,FAIL risk
```

_Either evidence or an explicit waiver must accompany complete return fields; successful host completion then permits review, with waived evidence amber._

</div>

### Review redo and withdraw

![Who moves a delegated Bob task through its life?](bob_sase_agent_loop__final.lifecycle.png)

*Figure 2. The bridge moves a request only as far as "running." The agent can only
ask, return, decline, or fail. Every move into Settled, and every new generation, is
Bryan's gesture. (Mermaid CLI 12.0.0, PDF-mirroring config; 743.4 × 1066 px, fit
83.8%.)*

```mermaid
---
title: "Who moves a delegated Bob task through its life?"
accTitle: "Delegated Bob task lifecycle"
accDescr: "Bryan requests with the #agent tag. The bridge claims the task and approves the launch. The agent can ask Bryan a question, return with evidence, decline, or fail. Only Bryan accepts, drops, or re-tags for a new generation."
config:
  state:
    nodeSpacing: 24
    rankSpacing: 30
---
stateDiagram-v2
  direction TB
  state "Requested: #agent on task" as REQ
  state "Claimed: agent link, lane [/]" as CLM
  state "Queued or held, with reason" as Q
  state "Running" as RUN
  state "Needs you: gate open" as ASK
  state "Returned: ready to review" as RET
  state "Failed or declined" as BAD
  state "Settled by Bryan" as DONE
  REQ --> CLM: bridge, after settle
  CLM --> Q: approved
  Q --> RUN: runner slot
  RUN --> ASK: agent asks
  ASK --> RUN: Bryan answers
  RUN --> RET: return + evidence
  RUN --> BAD: crash or decline
  RET --> DONE: Bryan [x] or [-]
  BAD --> DONE: Bryan [-]
  RET --> REQ: Bryan re-tags with feedback
  BAD --> REQ: Bryan re-tags
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class REQ,CLM,Q,RUN,ASK focus
  class RET,DONE outcome
  class BAD risk
```

- **Review lives where it already does:** `[/]` tasks come due in the PENDING tier of
  the daily walk; the chip says whether to wait (`●`), answer (`?`), or review (`✓`).
- **Accept** = `[x]`; the note flips to `accepted` and the link fades.
- **Redo = generation N+1.** Add feedback under the task and re-tag (or press `r` on
  the card). The bridge creates a **new** bead linked `derives-from` the previous,
  feeding your notes plus the prior summary/verify as launch feedback. The new link
  replaces the old on the line; the Work Log names both (`picked up (after
  bob-cli-k3)`). One bead per generation: one snapshot, one agent, one return.
- **Rerun safety (resolves cdx vs cld):** the claim journal is the digest. A request
  digest that already produced a bead **never launches again** — so an undo, file
  restore, or sync ghost that resurrects a consumed tag shows a chip ("already ran as
  bob-cli-k3 — add feedback and re-tag") instead of spawning. A new generation
  requires a *changed* block (your feedback changes the digest) or the explicit card
  action. Level-trigger convenience, edge-trigger safety.
- **Withdraw:** tag removed before claim → nothing happens. Task closed before launch
  → bead closed `canceled` with an attributed note. Task closed mid-run → the agent is
  never killed silently; one SASE gate asks ("Task closed in Bob; stop bob-cli-k3?"),
  answerable in TUI/Telegram/mobile. Link deleted by hand → the bridge stops
  projecting and never re-inserts.

### Routing, privacy, trust

- **Route:** walk the residence note's `parent` chain; first match against enabled
  SASE projects via stem, `project_name_aliases`, or `sase_project:` frontmatter wins;
  a config map can override; otherwise refuse visibly. Never guess.
- **Privacy:** public stores (T10) require the project in `bob_sase.public_ok`
  (seeded with coding projects). Screenshots always attach privately. Snapshots never
  expand transclusions or `[[mail/…]]`; Gmail-derived tasks are refused in v1.
- **Trust, stated honestly:** the tag is treated as Bryan's launch approval. Defenses:
  bob refuses reserved tags under agent signatures; `launch: auto` refuses inside
  agent runs; caps and backpressure bound damage. An agent editing vault files
  *directly* could still forge a request — acceptable for a single-user system;
  `sase bob doctor` reports heuristically.
- **Prompt hygiene:** the snapshot is quoted data, never macro-expanded. The worker
  may read the vault read-only (`bob query`); the `bob` type's `body_template` says:
  never edit the vault, ask through questions when ambiguous, close with a return.

### Repos and ownership

| Repo | Owns (all proposed) |
| --- | --- |
| **`bobs-org/bob-sase`** (NEW — Python SASE plugin, like sase-github) | The bridge: `sase_task_types: bob` (`agent_creatable: false`, return fields, `body_template`); the 60 s pinned-host routine; `sase_commands: bob` → `sase bob status · scan --dry-run · sync · show <bead> · doctor [--repair]`; intake/claim/approve, refresh, harvest, withdraw; routing + `public_ok` config; imports the mirror kit (T8); contract tests against a fake `bob` and a temp bead store. |
| **bob-cli** (Rust — the only vault writer) | `bob agents requests · claim · update · list · refuse · doctor` (versioned JSON, zero sase imports); `agents.writer` host pin; `agent_run` note species; `#agent` family edge reservation + refusal under `agent.name_env`; agent links excluded from derived titles; managed `AGENT` problem child; `bob agent bind` (see phasing). |
| **bob-plugins** (JS — display only) | Chip + glyph (mail-link-marks pattern), request pill pre-claim, Agent Card, Delegate stage, Agents dash section. |
| **sase-core** (Rust) | `external_ref` scheme guard (standalone bug fix); `launch` field + approval provenance + admission predicate with typed hold reasons; `return` field role + `close.require_evidence`. |
| **sase** (Python) | Scheme guard in `bug_links`/TUI normalizers; triage tick honors `launch: auto`; `--launch` on create/update (human-only); return fields on close; beta flag; Bob origin glyph in the Beads pane. |
| **chezmoi** | Everything personal: writer host, allowlist, caps, `public_ok`, routing overrides. |

Why `bobs-org` and not `sase-org/sase-bob`: the package exists only for this vault;
its contract partner is bob's JSON surface; sase-org plugins read as general-purpose
catalog entries. Nothing personal lives in the repo itself.

## Reliability contract

Test these before the beta flag turns on. Integrity failures (duplicate execution,
wrong-task write, lost authored text) target **zero**; investigate every one.

| Failure | Required behavior |
| --- | --- |
| Crash after draft, before claim | Draft stays `open` (never launches); next tick reuses it by `external_ref`; doctor supersedes after 1 h. |
| Crash after claim, before approve | Note is `claimed` + bead `open`; next tick approves. |
| Launch submitted twice | `submit_task_launch_task` reuses the active launch (T5); one worker. |
| Launch acknowledged, outcome unknown | Reconcile the existing reservation; hold as *unknown*; never respawn blind. |
| Task edited during settle / claim race | Digest changes → wait; claim exits 3 on mismatch and retries. |
| Task edited mid-run | Agent works from its snapshot; card shows "task changed since pickup." |
| Task moved or merged | The link moves with the line; move engine repairs backlinks. |
| Vault offline / bob write fails | Bead + evidence stay in SASE; note rewritten on next success. **Delivery retries; the agent never reruns.** |
| Agent closes without a valid return | Core refuses the close; if the turn ends anyway, state is `failed`, never a confident `review`. |
| Host finalization fails after close | `failed · needs attention`; `review` never shows. |
| 15 tasks tagged at once | Burst breaker claims nothing; one gate offers "launch 3 / all / dismiss." |
| Cap or backpressure reached | `◌ held · <reason>`; after 24 h, an ordinary TaskTriage gate. |
| Restored tag with an already-claimed digest | Chip "already ran as <id>"; no launch. |
| Cancelled history (T2) | Lane filter + `enabled_since`; the 57 `[-]` tasks never qualify. |
| Two hosts run the bridge | Only `agents.writer` claims; others dry-run; doctor warns. |
| Public store, unapproved project | Refused in place; nothing written to SASE. |
| Bryan settles first | Unclaimed bead closes with an attributed note; running agent gets a gate, never a silent kill. |
| Old-generation event during N+1 | Appends history; never regresses. |

## What not to build

- Inventory sync of the backlog, beads for prose mentions, whole-vault scans, or
  mirroring the bead backlog into Bob.
- Agents writing the vault (a write-capable Bob MCP included); read-only `bob query`
  is fine.
- Auto-`[x]`, ticking requirement boxes, lowering lanes, or a new checkbox status
  (T13).
- Killing agents on tag/link/task edits.
- Changes to the GitHub mirror pass, or a tracker-provider framework with one
  consumer.
- Type-level auto-launch for agent-filed types; extending `%auto` to task beads; AXE
  `proposed_launches` as the bead spawn path.
- Live polling from Obsidian (no per-row subprocesses, no gateway calls in v1);
  frontmatter is the chip's only input.
- Work Log milestone streams, hand-back lines, transclusions, or status drawers in
  the task block — the link is the rendering.
- Request/attempt receipt services, fencing tokens, multi-host active/active —
  deferred until a second writer actually exists; the invariants in [Generic auto-launch](#generic-auto-launch) are tests, not
  features.
- Model-inferred "simple enough," autonomous backlog selection, recurring-task
  delegation (no per-occurrence identity), goal auto-creation.

## Disagreements and the calls I made

| Question | cdx | cld | grk | mus | Call and why |
| --- | --- | --- | --- | --- | --- |
| New repo? | Yes, `bobs-org/bob-sase` | Yes, same | No; later `sase-org/sase-bob` | No; extract later | **One new repo, `bobs-org/bob-sase`.** The bridge needs SASE plugin entry points on day one (task type, routine, commands, harvest), so grk's own extraction trigger fires immediately; putting the loop in bob-cli instead (prior 2, grk, mus) puts Python-shaped orchestration on a Rust daily train and inverts the direction T11 proves works. Keep your name. |
| Tag | `#agent` | `#sase` family | `#agent` | `#agent` + recipes | **`#agent` family** (R1). T1 (lead-verified): `#sase` is live topical vocabulary — the collision is in the *future*, not the archive. Underscore modes, no slash recipes (they fail at capture). |
| Wire shape | Child wire bullet | Line-borne link | Child wire | Child wire | **Line-borne link.** T12 (lead-verified): a task's own line linking a note is already a wire in the Gmail design, so this needs no anatomy registry work — and Tasks queries, walk cards, and grep show the task *line*, not children, which is where "immediately clear" must hold. The Work Log pickup line still gives Bryan his "agent log bullet" (T13). |
| Auto-launch shape | Request/receipt API | Per-bead `launch: auto` | Type-scoped `launch.mode` (v2) | Type-scoped policy | **Per-bead `launch: auto`,** human-only, honored by the triage tick. Approval belongs to a request, not a type (a type policy re-raises "who authorized this bead?"); it answers "create *or update* triggers launch" generically; cdx's invariants are adopted as the test contract instead of a receipts service. |
| Rerun semantics | Explicit Retry only | Re-tag = new generation | Re-tag | Re-tag | **Re-tag + claimed-digest dedupe** ([Review redo and withdraw](#review-redo-and-withdraw)). Keeps the plain-Markdown gesture while making restored/undone tags physically unable to relaunch — both camps' core concern satisfied. |
| Default size | small | medium | small | plan/xlarge | **`medium`.** Tasks worth writing down are rarely trivial, and an under-scoped return costs more review time than the marginal spend; `#agent_plan` covers the heavy path, and mus's plan-default contradicts the request's "simpler tasks" focus. Config knob; revisit against the pilot's accepted-on-first-return rate. |
| Task type name | — | `bob` | `inbox` (generic) | `bob` | **`bob`,** declared by the plugin (the sase-github pattern). Per corpus-before-mechanism, don't name a generic `inbox` source framework before a second source exists. |
| Bridge/writer host | One authority | athena | apollo | rendezvous server | **athena** — `bob nightly` already runs there and 11 of 17 current delegations launched there; co-locate vault-writing jobs. One pin; others dry-run. |
| Bind for manual launches | Persist real run identity | Phase 3 (research) | Slice 1: `%bob` bind | — | **Ship early (phase 1).** grk's bind path (`bob agent bind` / a `%bob:<locator>` composer directive) names today's TUI and research launches on their tasks with zero launch risk — it proves the whole rendering pipeline before any automation exists, and it fixes the 17 anonymous delegations immediately. |

## Phasing and pilot

Each phase ships and is useful alone; stop after any phase that is already loved.

0. **Ground (days).** Land the `external_ref` scheme guard (standalone sase/sase-core
   bug fix — worth doing this week regardless). Reserve the `#agent` family at
   capture. Ship read-only `bob agents requests` + `sase bob scan --dry-run`
   (classify every tagged task: route, store, refusal, snapshot). Write the decision
   records first (bob-cli: line-borne agent link + `agent_run` species, tag
   reservation, pickup raises to `[/]`; SASE: `launch: auto` is relocated human
   approval, not gate autonomy). *Exit:* tag five real tasks; the dry run is right
   about all five.
1. **Identity.** Agent note species, the line-borne link writer, the chip, and
   `bob agent bind` / `%bob` for manual launches. *Exit:* a TUI `work` launch and a
   research swarm each show a named chip on their Bob task after one sync; plugins-off
   Markdown reads cleanly; no duplicate links on replay.
2. **The dispatch loop.** Intake → draft → claim → approve via the existing submit
   API (what TaskTriage's Launch runs), behind bridge-side caps; harvest + refresh;
   the return requested at prompt level (`body_template`). *Exit:* from the task line
   alone you can name the agent, see its state, and open its result; a crash injected
   after bead-create converges to one bead, one worker.
3. **Enforcement + generic launch.** Core `launch: auto` + tick admission (launch
   authority moves out of the bridge); the `return` field role + `require_evidence`;
   the Agent Card; redo generations; review backpressure. *Exit:* a close without a
   return is refused; a finalizer failure never shows `review`.
4. **Your real mix.** `#agent_plan` (chip tracks PlanApproval, then the epic — first
   verify the epic's land closes the parent task bead), `#agent_research` (swarm →
   report → the existing `#ref` flow, linked from the agent note), the Delegate
   stage, the Agents dash, personal areas opted in one at a time behind private
   stores.
5. **Delight (optional).** Answer gates from the Agent Card via the Tailscale
   gateway; a status-bar `🤖 2 · ? 1 · ✓ 3`; goal binding once goals bind at spawn.

**Pilot judgment after ~30 delegations:** accepted-on-first-return (below ~40% →
better snapshots or narrower scope, not more launches); minutes tag-to-link; review
minutes per return; share of returns with real evidence; redo/declined share;
integrity failures (target zero). Review capacity is the binding constraint — if
review is still slower than the manual workflow, fix the card and the snapshots
before raising any cap.

## Open questions, each with a recommended default

1. **Tag family** → `#agent`, `#agent_plan`, `#agent_research`; v1 ships bare
   `#agent`. `#sase` stays a topic tag forever.
2. **Repo** → one new repo, `bobs-org/bob-sase`, a Python SASE plugin; everything
   personal in chezmoi.
3. **Bridge + writer host** → **athena**, pinned (`agents.writer`); others dry-run.
4. **Default size for `#agent`** → `medium` (strong model, no plan); Delegate can
   override; xlarge implies `#plan` automatically.
5. **Caps** → 12 auto-launches/day, burst breaker at 5 requests/tick, review
   backpressure at 8 awaiting returns; concurrency stays with `max_running_agents`.
6. **Agent note home** → `agents/<YYYY>/<bead-id>.md` (bead IDs are globally unique
   and name the project).
7. **`public_ok` seed** → bob-cli, bob-plugins, sase, sase-spotify, tailnet; `dev`
   follows its store's visibility; life areas refused until a private store exists.
8. **External ref** → empty until the scheme guard lands; then `bob:req:<digest12>`.
9. **Settle window** → digest stable across two ticks ≥60 s apart for typed tags;
   none for `%a`/Delegate.
10. **Rerun** → re-tag with changed content (or the card's redo); claimed-digest
    dedupe makes restored tags inert; new bead per generation, `derives-from` linked.
11. **Task type** → `bob`, plugin-declared, `agent_creatable: false`,
    `triage.min_plus_ones: 0` (the human gesture is the corroboration).
12. **Capture sugar** → ship `%a` (cheap; `%o` → `#off` is the exact precedent).
13. **Bryan settles first** → unclaimed bead closes with an attributed note; a
    running agent gets one stop gate, never a silent kill.
14. **CLI nouns** → `bob agents …` (vault side), `sase bob …` (bridge side).
15. **First engineering spike** (before phase 2): prove the scheme guard makes `bob:`
    refs invisible to the GitHub mirror; prove claim/move/restore preserves authored
    bytes with an active editor; prove a required return validates across host
    completion; confirm what launch correlation `task_launch` already persists before
    adding anything.

## Provenance

- **This swarm:** `bob_sase_agent_loop__cdx.md` (reliability invariants, request
  identity, result-contract rigor), `__cld.md` (line-borne link, `launch: auto`,
  return field role, T1–T15 ground truth, Agent Card), `__grk.md` (bind path, no-lane
  evidence T13, `inbox` alternative, honest spawn/admission split), `__mus.md`
  (scope guards, generic-features list, failure-mode table) — all read in full via
  `sase artifact read`.
- **Prior consolidations** (both rejected; read for context): sase sidecar
  `202612/bob_sase_delegation_design/bob_sase_delegation_design.md`; bob-cli sidecar
  `202612/bob_task_agent_delegation/bob_task_agent_delegation.md`.
- **Lead verification this turn:** live `bob query` (tag counts by status; T1);
  `~/bob/bob.md:345-348` (T13); bob-cli `docs/gmail.md:1013` and
  `docs/task-anatomy.md` (T12); sase `src/sase/bug_links.py` (T7, from source),
  `src/sase/scripts/_bead_task_triage_tick.py` and `src/sase/bead/task_launch.py` +
  `_task_gate_actions.py` (T5, T6). Repos opened through `sase repo open`; reports
  and priors read through `sase artifact read`.
- **Figures:** authored for this report, rendered with Mermaid CLI 12.0.0 under the
  PDF-mirroring config; sources and renders sit beside this file
  (`bob_sase_agent_loop__final.*.{mmd,svg,png}`).
