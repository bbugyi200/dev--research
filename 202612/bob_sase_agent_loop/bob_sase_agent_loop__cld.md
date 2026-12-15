# Bob → SASE delegation: the tag becomes the agent

> **Research query:** Should Bryan build one or more new repos (`bobs-org/bob-sase`?) so
> that Bob (Obsidian) tasks carrying a `#sase` tag become SASE task beads — perhaps via
> the existing bug-mirroring infrastructure — that auto-launch a SASE agent (with a
> *generic* way for creating or updating a bead to trigger a launch), make it
> immediately clear on the Bob task which agent took the work, and require agents to
> store evidence on the bead that is then linked or rendered on the Obsidian task?
> Critique the idea, adjust the requirements where justified (called out explicitly),
> learn from the two rejected swarms (`bob_sase_delegation_design`,
> `bob_task_agent_delegation`), and end with a recommended solution that is intuitive,
> reliable, and beautiful.

*Researcher cld · swarm 6t · 2026-12-14. Everything marked **proposed** does not exist
today. Every factual claim below was checked against current code, docs, the live vault,
or GitHub; see [Ground truth](#ground-truth-i-verified).*

## Bottom line

**Build it, but build it as one gesture, one link, and one card.**

1. **You type `#sase` on a Bob task.** About two minutes later, the tag has turned into
   the agent:

   ```markdown
   - [ ] #task Fix images from Google Keep! #sase
   ```

   becomes, in **one** guarded write:

   ```markdown
   - [/] #task Fix images from Google Keep! [[agents/2026/bob-cli-k3|🤖 bob-cli-k3]]
   ```

   The agent's name *is* the bead ID *is* the note name. You can read it on the task
   line in every view: Live Preview, Reading view, Tasks/Dataview results, the review
   walk, plugins off, GitHub, and `grep`. With bob-plugins on, a quiet chip follows the
   link: `● 12m` → `? asks you` → `✓ review · 3`.
2. **SASE launches it through a generic, human-approved `launch: auto` flag on the
   bead (proposed).** The flag is honored by the triage tick SASE already runs, admitted
   through the runner slots SASE already has, and falls back to the ordinary TaskTriage
   gate when anything goes wrong. Bob's `#sase` is one approval channel among several.
   The CLI, Telegram, or a GitHub label could be others.
3. **The agent closes with a return** (one-line summary, a "how to verify" line, an
   outcome, and evidence). SASE enforces this at close through a small, generic
   **return contract** on task types (proposed). The bridge renders it into a Bob-owned
   agent note, and the chip and an **Agent Card** show it from the task line. The task
   block is never rewritten on return.
4. **Only you settle.** A return parks nothing new. The task is already `[/]`, and you
   close it `[x]`/`[-]` or re-tag it (`#sase` again) with feedback for another
   generation.

**Repos:** one new repo, **`bobs-org/bob-sase`** (your instinct, kept), a SASE plugin
that is the only process that talks to both sides. bob-cli gets a small,
system-neutral `bob agents` JSON contract. bob-plugins gets the chip, card, and
Delegate stage. sase and sase-core get three generic primitives: an `external_ref`
scheme guard (a bug fix you need anyway), `launch: auto`, and the return contract.

**Where this differs from the two rejected designs** (detail in
[Critique](#critique-of-the-two-rejected-designs)): the agent link lives **on the task
line**, not in a child "wire" bullet. There is **exactly one task-note write per
delegation**. Auto-launch is a **per-bead human approval** that reuses runner-slot
admission, not a type-level policy with a dozen bespoke guards. The evidence contract
collapses into **one generic core concept** (a `return` field role plus
`require_evidence`). The design **plans for your actual delegation mix**: today 10 of
your 17 parked tasks went to research swarms, not direct agents.

## Ground truth I verified

These facts drive the design. I checked them myself on 2026-12-14 against sase
`1917d5d644`, sase-core `3fcd576d`, bob-cli `1e287d8f`, bob-plugins `ce97dbf9`,
sase-github `cad13bc`, the live vault (`bob query`), and GitHub.

| # | Fact | Where | Why it matters |
| --- | --- | --- | --- |
| G1 | **You delegate a lot, and anonymously.** 17 tasks sit in `[/]`. Their Work Log lines read `athena research` (6), `apollo research` (4), `athena agent` (5), and `apollo agent` (2). **None names the agent.** | live `bob query` | "Which agent?" is unanswerable today. Research (10) outnumbers direct agents (7). |
| G2 | **`#sase` is free on live tasks, but `!completed` lies.** A naive Dataview `!completed AND #sase` query returns 57 tasks, and all 57 are cancelled `[-]`, which Dataview treats as not completed. Filtering out `[-]` leaves **0 live open `#sase` tasks** among 1,027 live open tasks. | live `bob query` | The bridge must filter by Bob's lane, never by `!completed`, or 57 cancelled tasks would launch agents. (Neither prior report flagged this `!completed` pitfall.) |
| G3 | **Worker name = bead ID.** Task launches render `%id(!<bead_id>, bead=<bead_id>)`. | `src/sase/bead/work_prompt.py:93` | "Which agent picked it up" is answered by construction. |
| G4 | **The launch primitive exists and is idempotent.** `submit_task_launch_task` reuses an active launch under a lock and runs `sase bead work <id> --yes-to-all` in a leased checkout. The TaskTriage gate's **Launch** calls exactly this. | `src/sase/bead/task_launch.py`, `_task_gate_actions.py` | Auto-launch needs a *decision*, not a new launcher. |
| G5 | **Launch-type gates never auto-resolve.** "Privileged kinds (launch, sudo, custom, triage, …) never auto-resolve." | `src/sase/autonomy/gates.py` | Auto-launch must be framed as *an approval that already happened elsewhere*, not as `%auto` for launches. |
| G6 | **Admission already exists.** Runner slots (`max_running_agents`, `QUEUED`, `%queue` priority and weight) and holds bound concurrency. | `docs/reference/runner-slots.md` | No bespoke "in-flight cap" is needed. |
| G7 | **The triage scan ignores dependencies.** Direct `bead work` does not reject open blockers either. | `docs/reference/work-units/bead-triage.md` | Auto-launch must add a deps-closed predicate. |
| G8 | **`bob:` refs are mangled, and distinct tasks collide.** I reproduced it: `normalize_external_ref("bob:bob.md#^alt-f", project="bob-cli")` → `bug:gh_bobs-org__bob-cli#bob.md`, so **every task in `bob.md` would share one identity**. `bob:z-261215-0a` → `bug:…#z-261215-0a`. | `src/sase/bug_links.py:13` | A scheme guard is a hard prerequisite for any `bob:` ref. |
| G9 | **`external_ref` is unique per store, enforced in core.** | `sase_core/src/bead/mutation/create.rs:182` | Bead creation is crash-safe and idempotent once G8 is fixed. |
| G10 | **The GitHub mirror is not a generic source.** It hardcodes type `github` (`_issue_apply.py:35`), keys on `IssueWire.number: int`, pulls from the project's VCS provider, creates beads that never launch, and never writes back. It *does* have `label_globs` filters, a backoff/state/report kit, and a create budget. | `src/sase/external_mirror/` | Reuse the kit and the external-ref identity, not the pass. |
| G11 | **Task-type fields have roles `data` and `template` only.** The close path has no typed fields. | `sase_core/src/task_type/spec.rs:31` | A third role, `return`, is the smallest generic way to require a structured hand-back. |
| G12 | **Evidence storage already exists.** Beads carry attributed notes, file attachments (private or public), artifact refs, a resolution, and a hosted `page_url`. Commits carry `SASE_BEAD=` and `SASE_AGENT=` footers. | `sase bead close/attach --help`, `bead_hooks.py`, sase `git log` | Harvest; don't invent storage. |
| G13 | **The two target bead stores are public.** `bobs-org/bob-cli--beads` and `sase-org/sase--beads` are PUBLIC. `body`, `love`, `cash`, `job`, and `dev` `--beads` are PRIVATE. | `gh repo view --json visibility` | Your task text (and screenshots) would be published unless the bridge is careful. |
| G14 | **SASE already writes to Bob through `bob`.** The `research-highlights` file hook runs `bob ref create --include-id -P "$SASE_FILE_HOOK_PROJECT" <report>`. | notification `b9cd67c3…` (2026-10-19) | Precedent for the bridge direction: a SASE-side plugin drives `bob` verbs. |
| G15 | **Gmail is the template.** "The link is the wire": a task watches a thread when **its own line** or a direct link-only child links a mail note. Display reads only mail-note frontmatter (`turn`, `turn_since`, `who`), "truthful or neutral". | bob-cli `docs/gmail.md` §Watch, `docs/mail-link-marks.md` | An agent note plus a line-borne link is the most Bob-native shape possible. |
| G16 | **The anatomy registry is closed, and `wire` is Gmail-only** (a direct link-only child under `gmail.folder`). | bob-cli `docs/task-anatomy.md` | A *child* agent wire needs a registry entry, vectors, and a mark. A *line-borne* link needs none. |
| G17 | **Routing data exists.** `project_name_aliases` resolves external names to notes (`bob.md` ↔ `bob-cli`). SASE projects exist for `bob-cli`, `sase`, `dev`, `tailnet`, `body`, `cash`, `job`, `love`, `actstat`, `roost`, and `sase-spotify`. | bob-cli `docs/projects.md`, `sase project list` | Note → project routing needs no new per-task data. |
| G18 | **Bob precedents to copy.** Capture reserves edge clock tags (`#off`). A managed `GMAIL ROUTE` child reports routing problems in place and disappears when fixed. Bob signs agent-authored record notes via `agent.name_env`. | bob-cli `docs/capture.md`, `docs/gmail.md`, dev memory `obsidian.md` | Reservation, refusal display, and agent detection already have shapes. |

## Is this a good idea?

**Yes.** The reason is not the one in the request, though.

- **Launch friction is not the real cost.** You already launch dozens of agents a day.
  The real costs are (a) **identity loss**: nothing ties `athena agent` back to a
  bead, an agent, or its commits (G1); (b) **review cost**: every return starts an
  evidence hunt across TUI tabs, bead pages, and git logs; and (c) **host switching**:
  you have to be at a terminal on the right machine. The bridge pays for itself by
  closing the loop *Bob task → named agent → evidence → your decision*, all from the
  task line.
- **Your review capacity is the binding constraint.** Easy delegation creates review
  debt. So the most important "beautiful" surface is the **Agent Card** you review
  from, not the launch gesture. The design spends its polish there, and it adds review
  backpressure (auto-launch holds while too many returns await you).
- **"Simpler tasks" is narrower than your habit.** Ten of 17 current delegations are
  research swarms. Your direct-agent launches often plan first, too: prior report 2
  found `#plan %m:@xlarge` in your task-launch prompts, and today's direct agent `1mq`
  went through a plan and an epic-plan gate. A bridge that only does small direct work captures a minority of your
  delegations at first. That is the right *place to start* (lowest risk, fastest
  feedback), but the gesture vocabulary should reserve the other modes on day one
  (`#sase_plan`, `#sase_research`) so they arrive without migrations.

What could go wrong, and the guard for each:

| Risk | Guard |
| --- | --- |
| A half-typed task launches an agent (Obsidian autosaves; Mac vault-sync pushes quickly). | **Settle rule:** claim only when the task block's digest is unchanged across two bridge ticks at least 60 s apart. |
| A same-line edit conflict quarantines the note to `_conflicts/`. | **Exactly one task-line write per delegation**, made only after settle, guarded by a preimage digest. All later churn goes to the agent note. |
| An agent forges `#sase` to launch more agents (bypassing LaunchApproval). | bob refuses to *write* the reserved tags when `agent.name_env` resolves. Bead approval is a human-only verb in SASE. Daily caps bound the blast radius. Raw-file forging stays possible (single-user system), so the [trust model](#8-routing-privacy-and-trust) says so honestly. |
| Bulk tagging spends a day's budget. | Daily auto-launch cap, a burst breaker (more than N new requests in one tick → one gate, no launches), and review backpressure. |
| Private task text lands in a public bead store (G13). | Per-project `public_ok` allowlist, screenshots always attached privately, 🌐/🔒 shown in the Delegate stage, and Gmail-derived tasks refused. |
| Cancelled history relaunches (G2). | Lane-based filter (`[ ]`, `[*]`, `[/]` only) plus an `enabled_since` cutover. |

**Alternatives I considered and rejected:**

- **An Obsidian command that launches directly (push, no polling).** The command would
  need `sase` on the Obsidian device or a launch API on the gateway. It also breaks when
  the Mac sleeps, and it leaves no durable request. The tag is portable (Mac, capture,
  nvim, phone), durable, and plain Markdown. Keep the command only as sugar that
  *writes the tag*.
- **bob-cli owns the loop (`bob sase sync`, prior report 2).** bob would shell out to
  sase for beads, agents, gates, attachments, and launches, while running on bob's
  one-release-a-day train (`decisions:bob-cli-releases-ride-a-daily-train`). The heavy
  half of the work is SASE-native (Python APIs, scheduler, notifications), and G14
  shows the SASE → `bob` direction already works.
- **Generalize `external_mirror` into a tracker-provider framework.** Bob would be the
  only consumer, and it is a poor fit: string IDs, a vault write-back, beads that must
  launch rather than sit as drafts, and the bridge mints the identity itself. Building a
  framework before a second consumer runs against the spirit of
  `decisions:corpus-before-mechanism`. Import the mirror's kit (`MirrorReport`,
  `BackoffEntry`, `mirror_state_path`, `read/write_backoff_state`, the create budget)
  instead.
- **SASE Goals as the bridge object.** Goals are the closest semantic match: a
  person-owned outcome with a `review` state that only a human settles
  (`decisions:goals-host-binds`, `decisions:goal-ledger`). But launch-time binding is
  not implemented (no launch path resolves a goal). Keep the `bob` type goal-ready and
  reopen this choice once goals bind at spawn.
- **Status fields or drawers inside the task block.** They churn the task note and
  raise conflict risk. They are rejected in both prior reports too.

## Critique of the two rejected designs

Both prior reports are strong and agree on much that I keep: beads as the vehicle,
worker name = bead ID, agents never write the vault, only Bryan settles, a Bob-owned
note per run, mirror *ideas* rather than the mirror *pass*, and one pinned writer host.
What I would change:

1. **The child "agent wire" bullet (both reports) hides the answer to your main
   question.** Tasks queries, the dash, walk cards, and search results show the task
   *line*, not its children. A child wire also needs a new anatomy registry entry,
   vectors, and a glyph (G16). Gmail already proves that a **line-borne** link to a
   Bob-owned note works as a wire (G15). Putting the agent link on the line makes the
   agent visible everywhere for free and needs **no anatomy change**.
2. **Task-note writes.** Report 1 wrote the task twice (pickup, then return, which
   raises to `[/]`). Report 2 wrote pickup plus Work Log milestones and a hand-back
   line. My design writes the task **once** (pickup). Return changes only the agent
   note. The chip flips from frontmatter.
3. **Lane timing.** Report 1 left the lane untouched until return. That contradicts
   your current ritual: you park to `[/]` *when you launch*, and the Work Log records
   it (G1), as `decisions:task-lanes-are-sticky` codifies for `=x`. Park at pickup
   (report 2 was right).
4. **Auto-launch as type policy plus many guards** (report 1 had about 10 bespoke
   admission rules, and report 2 had S1–S7). Approval belongs to a *request*, not a
   *type*, and SASE already has admission (G6). A per-bead, human-only `launch: auto`
   approval plus three predicates (switch, deps-closed, daily cap) is smaller and more
   general, and it unifies with the TaskTriage gate's **Launch** button. Both are "a
   human approved this launch".
5. **Evidence schema sprawl** (report 1 had typed evidence kinds, outcomes, `--check`,
   and `--req`). All of it reduces to one generic core addition: fields with role
   `return` are required on a `done` close, and `require_evidence` checks that at least
   one attachment, artifact ref, or `SASE_BEAD` commit exists. The `bob` type declares
   `summary`, `verify`, `outcome`, and `reqs` as return fields. No other type pays for
   them.
6. **Tag spelling.** Report 2 rejected `#sase` because of 100 historical tags. The
   tag is now a *transient request token* that is consumed at pickup, and G2 shows no
   live open use, so the history is harmless behind a lane filter. Keep your word.
7. **Neither report planned for research mode,** which is the majority of what you
   delegate (G1).
8. **Neither report flagged the G2 pitfall** (Dataview's `!completed` includes
   `[-]`). **Nor did either catch the identity collapse in G8:** report 1 reproduced
   the `bob:` → `bug:` mangling but not that distinct tasks in one note share an
   identity.

## Requirement adjustments (explicit)

| # | You asked | I recommend | Why |
| --- | --- | --- | --- |
| R1 | Tasks with a `#sase` tag result in a task bead | **Yes. `#sase` is a request token consumed at pickup** (replaced by the agent link). Only live open (`[ ]`, `[*]`, `[/]`), unblocked, routed, settled tasks qualify. There is no scan of history and no backfill. The reserved family is `#sase` (do it), `#sase_plan` (plan first), and `#sase_research` (research swarm). v1 ships `#sase`. | Tag means "please"; link means "taken". Re-adding the tag means "again". The family keeps modes out of config and out of later migrations. |
| R2 | Use existing bug-mirroring infrastructure | **Reuse its primitives** (unique `external_ref` once the G8 guard lands, plus the backoff, state, report, and budget kit), **not the GitHub issue pass**. | G10. Bob is a push source with write-back, not a VCS issue tracker. |
| R3 | A bead create or update triggers auto-launch, generically | **A per-bead `launch: auto` approval (proposed core field), settable only by humans** (CLI outside agent runs, or trusted host jobs), honored by the existing triage tick through runner-slot admission, with deps-closed, a daily cap, and a kill switch. Two failed launches fall back to the TaskTriage gate. | G4–G7. Generic (CLI, Telegram, GitHub label, Bob), auditable (who approved, via what, when), and it reuses admission. |
| R4 | Immediately clear which agent picked it up | **The agent link replaces the tag on the task line:** `[[agents/2026/<bead-id>\|🤖 <bead-id>]]`. bob-plugins adds a state chip. | Visible in every rendering, with no anatomy change (G15, G16). |
| R5 | Agents store evidence on the bead, triggering a link or rendering on the task | **(a)** SASE enforces a **return** at close (summary, verify, outcome, and at least one piece of evidence, or an explicit no-evidence reason). **(b)** The bridge renders it into the agent note. The task shows it **through** its existing link (chip plus Agent Card). The task block is not rewritten on return. **(c)** Agents never write the vault. | One write per delegation. Evidence stays reviewable on every device the vault syncs to. |
| R6 | *(added)* Completion semantics | **Bead done means "ready for review", never `[x]`.** You settle with `[x]` or `[-]`, or you re-tag. | Preserves your human check (`decisions:unblocked-tasks-are-offered` spirit). |
| R7 | *(added)* Scope of v1 | **Direct work (`#sase`, default size `medium`) in projects you allowlist.** Refuse Gmail-derived tasks, recurring tasks, and `^prj` project lines. Plan and research modes come next. | Smallest loop that proves identity, evidence, and review. |
| R8 | One or more new repos (`bobs-org/bob-sase`?) | **Exactly one: `bobs-org/bob-sase`**, a SASE plugin package (`bob-sase` / `bob_sase`). | Bob-specific, personal, and released on its own cadence. Lives with the Bob org. Uses SASE's plugin entry points the way sase-github does. |
| R9 | *(added)* Privacy | **Public bead stores need a per-project opt-in. Screenshots are always attached privately.** The Delegate stage shows 🔒/🌐. | G13. |

## The design

![What happens between #sase and review?](bob_sase_tag_becomes_the_agent__cld_assets/delegation_sequence.png)

*Figure 1. The bridge is the only process that talks to both sides. Bob writes every
vault byte, SASE owns launch and evidence enforcement, and you start and finish the loop
in Obsidian. (Mermaid CLI 12.0.0, PDF-mirroring config: 673.5 × 757 px, fit 96.9%.)*

```mermaid
---
title: "What happens between #sase and review?"
accTitle: "One delegated Bob task, end to end"
accDescr: "Bryan tags a task. The bob-sase bridge reads the request through bob, creates a draft bead, claims the task in one guarded vault write that swaps the tag for the agent link, then approves the bead for launch. SASE runs an agent named after the bead, which closes the bead with return fields and evidence. The bridge renders the result into the agent note, and Bryan accepts or redoes it in Obsidian."
config:
  sequence:
    actorMargin: 16
    messageMargin: 22
    diagramMarginX: 4
    width: 118
---
sequenceDiagram
  autonumber
  actor B as Bryan
  participant V as bob (vault)
  participant X as bridge
  participant S as SASE
  B->>V: add #35;sase
  X->>V: read settled<br/>requests
  X->>S: create draft bead
  X->>V: claim: tag to link,<br/>lane [/]
  X->>S: approve launch
  Note over S: agent = bead id,<br/>closes with<br/>return + evidence
  X->>S: read bead,<br/>agent, gates
  X->>V: render<br/>agent note
  B->>V: review card,<br/>[x] or redo
```

### 1. The gesture

- **Write `#sase` anywhere on an open task.** You can type it in Obsidian, add it at
  capture, or use the **Delegate stage** (proposed, bob-plugins: one key from the Task
  Card). The stage previews the route (`→ bob-cli 🌐`), the mode, and the size, then
  writes the tag through `bob`.
- **Modes are spelled, not configured:** `#sase` = do it (direct work, default size
  `medium`). `#sase_plan` = plan first: size `xlarge` adds `#plan`, so you approve a
  PlanApproval gate, then an epic lands. `#sase_research` = run a research swarm; its
  report already flows back to Bob as a `#ref` task via `research-highlights` (G14).
  Underscore tags are Bob-idiomatic (`#awaiting_reply`, `#prj_is_blocked`) and
  autocomplete from `#sase`.
- **Capture reserves the family at the item edge** (proposed), exactly as it reserves
  `#off` (`decisions:capture-reserves-clock-tags`). Without that, a free edge `#word`
  is parsed as a task type. bob **refuses to write** a reserved tag when
  `agent.name_env` resolves, so agents cannot request delegations through bob.
- **Settle:** the bridge claims only after the task block's digest has been stable
  across two ticks at least 60 s apart. Expected tag-to-link latency is one vault-sync
  round plus about two minutes.
- **Before pickup,** bob-plugins renders the tag as a quiet pill (task-tag-marks
  machinery, the same machinery that turns `#awaiting_reply` into the no-reply pill):
  `🤖 delegate · settling`. Plugins off, it is just `#sase`.
- **Refusals are shown in place** with a managed child row, mirroring `GMAIL ROUTE`
  (G18): `⚠️ AGENT: no SASE project for garden.md · add project_name_aliases`. It is
  recomputed every tick and removed when fixed or when you delete the tag.

### 2. What you see on the task

Stored (plugins off, GitHub, nvim: also the source of truth):

```markdown
- [/] #task Fix images from Google Keep! [[agents/2026/bob-cli-k3|🤖 bob-cli-k3]] ^gkeep-images
	- The image should be rendered (like `%c` does) and `Z` should work on that line!
	- ![[img/20261214_181409.png|400]]
	- 🛠️ **WORK LOG**
		- *2026-12-14 18:33* — 🤖 bob-cli-k3 picked up on athena
```

Rendered (Live Preview). The alias's `🤖 ` hides at rest behind a stroke-family glyph,
exactly as wire envelopes hide `✉️`. The chip reads **only** the agent note's
frontmatter through the metadata cache (the mail-link-marks architecture: display-only,
no subprocesses, truthful-or-neutral).

| Agent-note `state` | Chip after the link | Notes |
| --- | --- | --- |
| `claimed` | `◌ starting` | Bead drafted, approval pending. |
| `held` | `◌ held · cap 12/12` / `◌ held · 8 to review` | Typed reason, always words. |
| `queued` | `◌ queued` | Waiting for a runner slot. |
| `running` | `● 12m` | Elapsed time from `state_since` via the minute ticker. The vault is never rewritten for a clock. |
| `needs_you` | `? asks you` | A question or plan gate is open for this agent. |
| `review` | `✓ review · 3` | Return valid, host completion succeeded, 3 evidence items. |
| `review_thin` | `✓ review · no evidence` (amber) | Closed with an explicit no-evidence reason. |
| `declined` | `⊘ declined` | The agent closed it `canceled` with a reason. |
| `failed` | `✕ failed` | Crash, or two failed launches. A TaskTriage gate exists in SASE. |
| `accepted` / `dropped` | none; link fades with the closed owner | You settled it. |

Rules borrowed verbatim from Bob's design language (`docs/task-anatomy.md`): identity
by shape, never by colour; state words always present; monochrome glyphs; respect
reduced motion and forced colours; and the caret line shows source.

**The Agent Card** (proposed, bob-plugins) is the review surface. It opens on hover,
or on `⌘↵` with the cursor on the agent link, matching the `⌘↵ Gmail` convention. It is
modelled on the Mail Close Card and the Property Card family:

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

Card actions run `bob` only, as command chips must: **accept** = `[x]`; **redo** opens
a feedback line, writes it as a stamped note under the task, and re-adds `#sase`;
**open note**; **bead page**.

### 3. The agent note

`agents/<YYYY>/<bead-id>.md` is Bob-owned, one note per delegation, and mirrors the mail
note exactly (`type`, `cssclasses`, frontmatter facts, a user-owned `## Notes`, and a
bob-managed region between markers):

```markdown
---
parent: '[[bob]]'
type: '[[agent_run]]'
cssclasses: [bob-agent]
system: sase
agent: bob-cli-k3
project: bob-cli
mode: do
task: '[[bob#^gkeep-images]]'
state: review
state_since: 2026-12-14T18:56:02-05:00
started: 2026-12-14T18:33:40-05:00
model: claude-opus-5-5
host: athena
outcome: done
summary: Keep images now render inline and Z works on them.
verify: Capture a Keep note with an image; press Z on its line.
evidence: 3
store: public
bead_url: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-k3/README.md
content: agent-authored
---

# 🤖 bob-cli-k3 · Fix images from Google Keep!

[[bob#^gkeep-images|↩ task]] · [bead page ↗](…) · opus-5.5 on athena · 23m

## Notes

<!-- bob:agent:begin v1 -->
> [!success] Done — Keep images now render inline and `Z` works on them.
> **Verify:** capture a Keep note with an image; press `Z` on its line.

### Requirements (agent's claims, never ticked in Bob)
- ✓ 1 Image renders like `%c`
- ✓ 2 `Z` works on that line

### Evidence
![[img/agents/bob-cli-k3/keep-inline.png|400]]
- ⎇ `a1b2c3d` fix(gkeep): render Keep image attachments inline

### Timeline
- 18:33 picked up · 18:34 running · 18:56 returned
<!-- bob:agent:end -->
```

- The agent note is where all status churn lands, and only the pinned writer touches it.
- Agent text is rendered escaped and inert (stray `#task`, `[k:: v]`, or Templater
  syntax neutralized), and the note is tagged `content: agent-authored`, mirroring
  `content: untrusted-email`.
- Evidence images are imported under `img/agents/<bead-id>/` (size-capped) so they
  render offline and on every machine. Private bead attachments have no hosted URL.
- The note makes an **Agents** dash section a plain Dataview query: *Needs you ·
  Running · To review*.

### 4. Pickup protocol (crash-safe without a journal)

The order *draft → claim → approve* means a crash can never leave an untracked running
agent:

1. **Read:** `bob agents requests -f json` (proposed, read-only) lists live open tasks
   carrying a `#sase*` tag. Each entry has a locator, block digest, lane, derived
   Blocked state and reason, route (project + store visibility, or a refusal reason),
   snapshot (title, numbered reqs, stamped notes, image paths), Gmail flag, and the
   previous agent links in the block.
2. **Draft:** the bridge ensures a `task(bob)` bead in status `open` (a draft, which
   never launches and never raises a triage gate), keyed by
   `external_ref = bob:req:<digest12>`. The core unique index makes this idempotent
   (G9). Referenced screenshots are attached **privately**.
3. **Claim:** `bob agents claim --task <loc> --expect <digest> --agent bob-cli-k3 …`
   (proposed) makes one guarded vault transaction. It creates the agent note, replaces
   the tag with the link, mints `^block-id` if missing (same line, same write), raises
   to `[/]`, and appends the Work Log pickup entry. On a digest mismatch it exits 3, and
   the bridge retries next tick.
4. **Approve:** the bridge sets `ready` plus `launch: auto` (approval provenance: "Bryan
   via Bob `#sase`, 18:33") and calls the admission-checked submit (G4) for
   immediacy. The triage tick is the backstop.

Recovery is read from the vault itself. An agent note in state `claimed` with an `open`
bead means "finish step 4". An `open` `task(bob)` draft with no claiming note after one
hour is closed `superseded` by `sase bob doctor --repair`.

### 5. Generic auto-launch in SASE (`launch: auto`)

This is the generic answer to "how does creating or updating a bead trigger a launch"
(proposed; sase-core owns the field and the admission predicate per
`decisions:rust-core-required`, and sase owns the tick):

```bash
sase bead create -T 'task(bug)' -t "…" -z small -w "…" --launch auto   # born approved
sase bead update sase-2ab --launch auto      # approve an existing ready bead
sase bead update sase-2ab --launch triage    # revoke (back to the gate)
```

- **Human-only.** Setting `auto` refuses inside agent runs (exit 2 with a teaching
  error), exactly like `sase goal new`. The bead records `launch_approval {by, via, at}`
  as an attributed note. This respects G5: no gate auto-resolves. The approval simply
  happened in another surface.
- **Honored by the existing `bead_task_triage` tick.** For a `ready` task bead with
  `launch: auto`, the tick runs core admission instead of raising a TaskTriage gate:
  - `admit` → `submit_task_launch_for_project(origin="axe")`, the same proc the
    gate's Launch runs.
  - `hold(reason)` → no gate. The reason (`deps open: sase-1x`, `daily cap 12/12`,
    `auto-launch off`) shows in the Beads pane. A hold older than 24 h raises the
    ordinary TaskTriage gate, so auto **degrades to triage, never to silence**.
  - `fallback(reason)` after two failed launches → flip to `triage` and raise the gate
    with the failure.
- **Admission adds only three predicates** on top of runner slots (G6): the global
  switch `bead.auto_launch.enabled` (created via `sase flag new` as a default-off beta
  per `sase_flags.md`), all dependencies closed (G7), and a daily per-project cap.
  Concurrency stays with `max_running_agents`.
- **Not tied to Bob.** Telegram "do it", a GitHub label the repo owner applies (via the
  mirror, later), or your own CLI all use the same field.

### 6. Evidence: the return contract

**Core (proposed, generic):** task types gain a third field role, `return`, plus
`close.require_evidence`:

```yaml
# bob task type (declared by bobs-org/bob-sase)
fields:
  - {name: task,    type: string, role: [data]}             # locator, set at create
  - {name: outcome, type: enum, values: [done, partial], role: [return]}
  - {name: summary, type: string, max_length: 160, role: [return]}
  - {name: verify,  type: string, max_length: 240, role: [return]}
  - {name: reqs,    type: string, max_length: 400, required: false, role: [return]}
close:
  require_evidence: true   # ≥1 attachment, artifact ref, or SASE_BEAD commit
```

- A `done` close (via `sase bead close`, or `sase stitch create -B close`) is refused
  with a teaching error until the required return fields exist. Agents set them with
  `sase bead update <id> -f summary=… -f verify=…` or `sase bead close -f …` (proposed
  `-f` on close). `--no-evidence "<reason>"` is the explicit escape for pure-answer
  tasks, and it renders amber.
- A task the agent *cannot* or *should not* do closes `canceled` with a reason, and the
  chip shows `⊘ declined`. A task bigger than expected closes `canceled` with reason
  "needs a plan", and you re-tag it `#sase_plan`.

**Bridge harvest (automatic, so agents record only judgment):** return fields;
attachments (images imported into the vault); artifact refs; commits whose footer is
`SASE_BEAD=<id>` (G12); the PR; `page_url`; and the agent's model, host, and duration.

**Claims vs facts.** `review` is published only after the agent's turn completed and
host finalization succeeded (`decisions:host-owned-completion`). A bead close alone
is a claim. The card separates the agent's claims (summary, `reqs`) from host-attested
facts (commits, attachments).

### 7. Review, redo, withdraw

![Who moves a delegated Bob task through its life?](bob_sase_tag_becomes_the_agent__cld_assets/delegation_lifecycle.png)

*Figure 2. The bridge moves a request only as far as "running". The agent can only
ask, return, decline, or fail. Every move into Settled, and every new generation, is
your gesture. (Mermaid CLI 12.0.0: 688 × 970 px, fit 92.0%.)*

```mermaid
---
title: "Who moves a delegated Bob task through its life?"
accTitle: "Delegated Bob task lifecycle"
accDescr: "Bryan requests with the tag. The bridge claims and launches. The agent can ask Bryan, return with evidence, decline, or fail. Only Bryan accepts, drops, or re-tags for another generation."
config:
  state:
    nodeSpacing: 24
    rankSpacing: 30
---
stateDiagram-v2
  direction TB
  state "Requested: #sase on task" as REQ
  state "Claimed: link, lane [/]" as CLM
  state "Queued or held" as Q
  state "Running" as RUN
  state "Needs you: gate open" as ASK
  state "Returned: review" as RET
  state "Failed or declined" as BAD
  state "Settled by Bryan" as DONE
  REQ --> CLM: bridge, after settle
  CLM --> Q: approved
  Q --> RUN: runner slot
  RUN --> ASK: agent asks
  ASK --> RUN: Bryan answers
  RUN --> RET: close + evidence
  RUN --> BAD: crash or decline
  RET --> DONE: Bryan [x] or [-]
  BAD --> DONE: Bryan [-]
  RET --> REQ: Bryan re-tags
  BAD --> REQ: Bryan re-tags
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class REQ,CLM,Q,RUN,ASK focus
  class RET,DONE outcome
  class BAD risk
```

- **Review lives where it already does.** `[/]` tasks come due daily in the PENDING
  tier (`decisions:review-walk-is-tiered`). The chip tells you whether to wait (`●`),
  answer (`?`), or review (`✓`).
- **Accept:** `[x]`. The bridge sets the note to `accepted`, and the link fades with
  the closed owner.
- **Redo = generation N+1.** Write feedback under the task and re-add `#sase` (or use
  the card's `r`). The bridge creates a **new** bead linked `derives-from` the previous
  one, with launch feedback containing your notes since the last pickup plus the
  previous summary and verify line. The new link replaces the old one on the line, and
  the pickup Work Log entry names both (`🤖 bob-cli-m7 picked up (after
  bob-cli-k3)`). One bead per generation means one snapshot, one agent, one return,
  and one close.
- **Withdraw:**
  - Tag removed before claim: nothing happens.
  - Task closed or cancelled before launch: the bead is closed `canceled` with an
    attributed note.
  - Task closed while the agent runs: the agent is **never killed silently**. The
    bridge raises one SASE gate ("Task closed in Bob; stop bob-cli-k3?"), answerable in
    the TUI, Telegram, or mobile.
  - Link deleted by hand: the bridge stops projecting and never re-inserts the link.

### 8. Routing, privacy, and trust

- **Route:** walk the residence note's `parent` chain. The first note whose stem or
  `project_name_aliases` matches an enabled SASE project, or that carries
  `sase_project:` frontmatter, wins (G17). A config map can override. Otherwise the
  bridge refuses visibly (§1). It never guesses.
- **Privacy:** if the target store is public (G13) and the project is not in
  `bob_sase.public_ok` (seeded with your coding projects: bob-cli, bob-plugins, sase,
  sase-spotify, tailnet), the bridge refuses with a reason. Screenshots are always
  attached privately (`-K`). The snapshot excludes Gmail note bodies, and Gmail Tasks
  are refused in v1 (untrusted content stays out of prompts).
- **Trust model, stated honestly.** The `#sase` tag is treated as Bryan's launch
  approval. Defenses: bob refuses to write reserved tags under an agent signature;
  SASE refuses `--launch auto` inside agents; the daily cap, burst breaker, and review
  backpressure bound damage. An agent editing vault files *directly* (against the
  vault rule that agents write through `bob`) could still forge a request. That is
  acceptable for a single-user system, and `sase bob doctor` flags requests whose
  vault commit came from a host where you do not edit (heuristic, report-only).
- **Prompt hygiene:** the snapshot is quoted data in the bead description and is never
  macro-expanded. The worker may read the live vault read-only (`bob query`) for
  context. The `bob` type's `body_template` tells it never to edit the vault, to ask
  through `/sase_questions` when the request is ambiguous, and to close with a return.

### 9. Repos and ownership

| Repo | Owns (all proposed) |
| --- | --- |
| **`bobs-org/bob-sase`** (NEW, Python SASE plugin) | `sase_task_types: bob` (`agent_creatable: false`, glyph, return fields, `body_template`); `sase_config` routine `bob` → job `bob_sync` (60 s, pinned host); `sase_commands: bob` → `sase bob status · scan --dry-run · sync · show <bead> · doctor [--repair]`; intake/claim/approve, refresh (bead + agent + gates + commits → note state), harvest, withdraw; routing and `public_ok` config; imports the mirror kit (G10); contract tests against a fake `bob` executable and a temporary bead store. |
| **bob-cli** (Rust, vault owner) | `bob agents requests · claim · update · list · refuse · doctor`, JSON and versioned like Mac Capture's contract (`decisions:mac-capture-is-a-thin-client`); `agents.writer` pin (like `gmail.writer`); `agent_run` note species; edge reservation of `#sase`, `#sase_plan`, `#sase_research` plus refusal under `agent.name_env`; agent links treated as decoration in derived titles (the way inline fields were kept out of split titles in `1e287d8f`); a managed `AGENT` problem child. Zero sase imports. |
| **bob-plugins** (JS) | Agent chip and glyph (mail-link-marks pattern), `#sase` request pill (task-tag-marks), Agent Card, Delegate stage in the Task Card, Agents dash section. Vectors copied byte for byte from bob-cli. |
| **sase-core** (Rust) | `external_ref` scheme guard (non-`bug:` refs preserved and excluded from mirror identity); `launch` field, approval provenance, and admission predicate with typed hold reasons; `return` field role and `close.require_evidence` validation. |
| **sase** (Python) | Same scheme guard in `bug_links` and the TUI normalizers; triage tick honors `launch: auto`; `--launch` on create/update (human-only); `-f` on close; beta flag; Bob origin glyph in the Beads pane; `sase-core-revision.txt` pin bump. |

Why `bobs-org` and not `sase-org`: the package exists only for your Bob vault. Its
contract partner is bob's JSON surface, which moves on bob's train, and sase-org
plugins appear in the public SASE plugin catalog as general-purpose. Everything
personal (routing map, writer host, caps, `public_ok`) lives in chezmoi-managed config,
not in the repo.

## Reliability contract

Test these before turning the beta flag on.

| Failure | Required behavior |
| --- | --- |
| Crash after draft, before claim | Draft stays `open` (never launches). The next tick reuses it by `external_ref`, or doctor supersedes it after one hour. |
| Crash after claim, before approve | Note is `claimed` with an `open` bead. The next tick approves. |
| Launch submitted twice | `submit_task_launch_task` reuses the active launch (G4), and the bead stays `in_progress` with the deterministic worker. |
| Task edited during settle | Digest changes and the claim waits. A digest mismatch at claim time exits 3 and retries. |
| Task edited mid-run | No effect on the run. The agent works from its snapshot, and the card shows "task changed since pickup". |
| Task moved (Ctrl+Shift+M) or merged | The link moves with the line, and `bob agents list` resolves the linker. `task:` backlinks are repaired by the move engine. |
| Vault offline, or bob write fails | Bead and evidence stay in SASE. The note is rewritten on the next success. **Delivery retries; the agent never reruns.** |
| Agent closes without a valid return | Core refuses the close. If the agent ends its turn anyway, the state is `failed`, never a confident `review`. |
| Host finalization fails after close | State `failed` with "needs attention". `review` is never shown. |
| 15 tasks tagged at once | The burst breaker claims nothing, and one SASE gate offers "launch 3 / launch all / dismiss". |
| Daily cap or review backpressure reached | `◌ held · …` with the typed reason. After 24 h it becomes an ordinary TaskTriage gate. |
| Cancelled history | Lane filter plus `enabled_since`. The 57 `[-]` `#sase` tasks never qualify (G2). |
| Two hosts run the job | Only the `agents.writer` host claims. Others dry-run and doctor warns. |
| Public store, unapproved | Refused in place with a reason. Nothing is written to SASE. |

## What not to build

- Inventory sync of your backlog, beads for prose mentions, or any whole-vault
  "#sase means everything" scan.
- Agents writing the vault, including a write-capable Bob MCP server. Read-only
  `bob query` is fine.
- Auto-`[x]`, ticking your requirement checkboxes, or lowering lanes.
- Killing agents on tag, link, or task edits.
- Any change to the GitHub mirror pass, or a tracker-provider framework with one
  consumer.
- Type-level auto-launch for agent-filed types (`bug`, `flake`, `ci`, `feature`,
  `memory`). They keep their corroboration bars.
- Live polling from Obsidian to SASE in v1 (no per-row subprocesses, no gateway
  calls). Frontmatter is the only input.
- Work Log milestones beyond the pickup line, hand-back lines, or transclusions in the
  task block. The link is the rendering.
- Inferring "simple enough" with a model, autonomous backlog selection, or recurring-task
  delegation (no per-occurrence identity yet).

## Phasing and pilot

Each phase ships alone.

1. **Phase 0 — ground (days).** Land the `external_ref` scheme guard (a standalone
   sase/sase-core bug fix, G8). Ship read-only `bob agents requests` and
   `sase bob scan --dry-run` (classify every tagged task: route, store, refusal,
   snapshot). Reserve the tag family in capture. *Exit:* tag five real tasks and the
   dry run is right about all five.
2. **Phase 1 — the loop.** `bob agents claim/update/list`, the agent note, the on-line
   link, the chip, and the bridge intake, refresh, and harvest. Launch via the existing
   submit API from the bridge (what TaskTriage's Launch does), behind bridge-side caps.
   The return is requested by the `bob` type's `body_template` (prompt-level). *Exit:*
   from the task line alone you can name the agent, see its state, and open its result.
3. **Phase 2 — make it generic and enforceable.** Core `launch: auto` plus tick
   admission (launch authority moves out of the bridge), the return contract, the
   Agent Card, review backpressure, and redo generations.
4. **Phase 3 — your real mix.** `#sase_plan` (chip tracks PlanApproval, then the epic;
   first verify that the epic's land closes the parent task bead), `#sase_research`
   (swarm → report → the existing `#ref` task, linked from the agent note), the Delegate
   stage, the Agents dash section, and personal areas opted in one at a time.
5. **Phase 4 — optional delight.** Answer gates from the Agent Card via the Tailscale
   mobile gateway, a Mac menu-bar `🤖 2` review count, and goal binding once
   `goals-host-binds` is implemented.

**Pilot metrics (after about 30 delegations):**

- accepted-on-first-return rate (below 40% → better snapshots or narrower scope)
- minutes from tag to link
- review minutes per return
- share of returns with evidence
- redo and declined share
- integrity failures (duplicate bead, wrong-task write, lost text): target zero, and
  investigate every one

## Open questions (with my defaults)

1. **Writer and bridge host** → **athena**, where `bob nightly` already runs and 11 of
   the 17 current delegations launched. apollo works equally well; pick one and pin it.
2. **Default size for `#sase`** → **`medium`** (direct, strong model, no plan). Use
   `#sase_plan` when you want the plan gate.
3. **Daily cap / burst threshold / review backpressure** → **12 per day / 5 per tick /
   8 awaiting review.** Concurrency is already bounded by `max_running_agents`.
4. **Agent note folder** → `agents/<YYYY>/<bead-id>.md`. Bead IDs are globally unique
   and name the project.
5. **`public_ok` seed** → bob-cli, bob-plugins, sase, sase-spotify, tailnet. `dev`
   follows its store's visibility (an agent today was asked to make `dev` and its
   sidecars public).
6. **Capture sugar `%a`** → optional. The reserved tag works in capture already once
   reserved, and `%o`/`#off` shows both forms can coexist.
7. **Decision records to write first** (bob-cli: the line-borne agent link and
   `agent_run` species, the `#sase` reservation, pickup raises to `[/]`; SASE:
   `launch: auto` is human approval, not gate autonomy) → write them before any writer
   emits these bytes (`decisions:task-block-anatomy` discipline).

## Recommended solution

Build **`bobs-org/bob-sase`**, a SASE plugin that turns a `#sase` tag on a Bob task into
a named, evidence-returning SASE agent, with **one gesture, one link, and one card**:

- **Gesture.** `#sase` (family: `#sase_plan`, `#sase_research`), reserved at capture,
  refused under agent signatures, and claimed only after it settles.
- **Link.** One guarded bob write replaces the tag with
  `[[agents/YYYY/<bead-id>|🤖 <bead-id>]]` on the task line, raises it to `[/]`, and
  logs the pickup. The agent's name is the bead ID is the note name. The task is never
  written again for that delegation. A chip renders live state from the agent note's
  frontmatter.
- **Card.** The agent returns through a SASE-enforced **return contract** (outcome,
  summary, verify, claims, and at least one piece of evidence). The bridge harvests
  commits, attachments, and pages into the Bob-owned agent note, and the Agent Card is
  where you accept, redo, or drop.
- **Generic launch.** A per-bead, human-only **`launch: auto`** approval honored by
  SASE's existing triage tick through runner-slot admission (deps-closed, daily cap,
  kill switch), degrading to the TaskTriage gate and never to silence. Bob is simply
  the first approval channel.
- **Ownership.** bob-cli owns every vault byte through a small `bob agents` JSON
  contract. bob-plugins only renders. sase-core and sase gain three generic
  primitives, the first of which (the `external_ref` scheme guard) is a bug fix worth
  landing this week regardless.

Start with Phase 0 and Phase 1 on `#sase` direct work in your coding projects. Judge it
after about 30 delegations on first-return acceptance and review minutes, then make
launch generic (Phase 2) and bring in plan and research modes (Phase 3), which is where
most of your delegation actually lives.

## Provenance

Sources I read or ran, all on 2026-12-14:

- **Prior research (read for context, as the request asked):**
  `bob_sase_delegation_design.md` (sase research) and `bob_task_agent_delegation.md`
  (bob-cli research), via audited `sase artifact read`. I did not open any report from
  this swarm or from the aborted 6s swarm in this directory.
- **sase:** `src/sase/bead/{work_prompt,task_launch,_task_gate_actions,cli_crud_evidence}.py`,
  `src/sase/external_mirror/*`, `src/sase/bug_links.py` (REPL reproduction),
  `src/sase/autonomy/gates.py`, `docs/reference/work-units/bead-triage.md`,
  `docs/reference/runner-slots.md`, `docs/reference/macros/directives.md`,
  `docs/reference/integrations/plugins.md`, `docs/guides/schedule-recurring-work.md`,
  and the glossary (Job, Routine, Gate, Goal, Usage Window). Decisions:
  `goals-host-binds`, `host-owned-completion`, `gates-never-block`,
  `rust-core-required`, `plugin-commands`, `corpus-before-mechanism`,
  `hold-pull-fail-open`.
- **sase-core:** `crates/sase_core/src/task_type/spec.rs` and
  `crates/sase_core/src/bead/mutation/create.rs`.
- **sase-github:** `pyproject.toml` entry points and `task_types.py`.
- **bob-cli:** `docs/{task-anatomy,gmail,mail-link-marks,capture,projects,task-move,task-relations}.md`,
  and the decisions roster (`task-block-anatomy`, `task-lanes-are-sticky`,
  `review-walk-is-tiered`, `capture-reserves-clock-tags`,
  `gmail-reply-wait-is-a-tagged-hold`, `mac-capture-is-a-thin-client`,
  `unblocked-tasks-are-offered`, `bob-cli-releases-ride-a-daily-train`).
- **bob-plugins:** `docs/task-card.md`.
- **Live data:** `bob query` (lane counts, `#sase` usage, `[/]` Work Logs, a sample
  mail note's frontmatter); `sase bead read bob-cli-rt` (bead JSON shape, `page_url`,
  a closing note); `sase agent list`, `sase chat list` (current launch prompt shapes);
  `gh repo view` (bead-store visibility); `sase project list`.
- **Figures:** rendered with Mermaid CLI 12.0.0 under the PDF-mirroring config and
  checked visually. A third ownership figure was dropped (fit 65%) in favour of the
  [ownership table](#9-repos-and-ownership).
