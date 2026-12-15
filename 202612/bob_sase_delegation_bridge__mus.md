# Bob → SASE delegation bridge: design research (`mus`)

> **Research query:** Should one or more new repos (e.g. `bobs-org/bob-sase`) integrate
> bob-cli Obsidian tasks with SASE, so tagged tasks mint task beads (via bug-mirror
> infrastructure?) that generically trigger auto-launched agents, show which agent
> picked the work up on the Bob task, and render agent-stored evidence back onto the
> Obsidian task? Critique the plan, adjust requirements where justified, be ambitious
> where extra scope genuinely pays, and end with a recommended solution that is
> intuitive, reliable, and beautiful.

## Verdict

**Build it — but build a delegation bridge, not a sync engine.** The sketch's core
instincts are right (beads as the durable vehicle, generic auto-launch, visible agent
identity, mandatory evidence), and four of its six mechanisms need reshaping. The
reshape, in one sentence: delegation is an explicit human gesture that mints one bead
with one human-origin bit; one pinned conductor moves bytes between the vault and SASE
and never the reverse; only Bryan settles.

The value is not launch speed — launching agents is already cheap. The value is a
**closed loop with one identity**: request → named agent → evidence → review, with no
retyping and no lost threads. Everything below serves that loop.

## Is this a good idea?

Yes, for three reasons grounded in evidence:

1. **The walk is already a manual agent-completion sweep.** The prior bob-side
   consolidation measured it (majority-done answers in the pending-tier walk, Work Log
   lines recording agent work without naming the agent). Delegation formalizes a loop
   Bryan already runs by hand, which is the best predictor of adoption.
2. **Beads already solve the hard halves.** Lifecycle, idempotent launch, attributed
   notes, attachments, hosted pages, and — decisive for "which agent picked this up" —
   a worker whose name I verified is literally the bead ID
   (`src/sase/bead/work_prompt.py:93` emits `%id(!<bead_id>, bead=<bead_id>)`). No
   second ledger or nickname layer is needed.
3. **The generic half is independently valuable.** "Minting a bead that auto-launches"
   as a typed, budgeted, human-origin-gated policy is useful to every future SASE
   trigger (GitHub labels, scripts), not just Bob. Building it Bob-shaped would be the
   real waste.

And three risks that dictate the design (all load-bearing, all addressed below):

1. **A line of text in a git-synced file must not be an unbounded spawn trigger.**
   Tags are cheap to type, sync across three machines, and can be restored from
   `done/`. Every auto-launch path therefore needs consent-plus-gates, not just
   consent.
2. **Review capacity, not agent throughput, is the binding constraint.** Anything that
   multiplies launched agents without first proving the return-and-review path will
   produce a backlog of unread evidence, which is worse than no delegation.
3. **The vault git-syncs every ~15s across three machines.** Same-line concurrent edits
   quarantine notes into `_conflicts/`; same-point insertions merge. So the task line
   may be touched at most twice per delegation (pickup, return); all status churn must
   land in a file only the pinned writer touches.

## Critique of the sketch, point by point

**"One or more new repos (bobs-org/bob-sase?)."** Premature. Sorting the work by owner,
almost nothing is genuinely new-repo-shaped: vault writes belong in bob-cli (locks,
anatomy, journals), launch policy belongs in sase core (all triggers share it),
rendering belongs in bob-plugins. What remains — one task-type declaration, one
conductor routine, routing config — is configuration that chezmoi already distributes
as the global SASE config source, and task types are already declarable in config.
A new repo buys a third release train to carry what is, in v1, configuration. Reserve
`sase-org/sase-bob` (plugin precedent, not `bobs-org`: the sase plugin catalog is where
this thing will be discovered) for the day a Bob-specific Python entry point
(finalizer, macro, custom chop) is genuinely required. That day is not v1.

**"Tasks with a `#sase` tag."** Wrong tag. I measured the vault myself: 102 task lines
carry `#sase`, all archived/done except one open hit that is itself a quoted example
from the prior swarm's design doc stored under `.bob/ref-sources/`. In live use `#sase`
is a **topic adjective** ("this work concerns SASE", e.g. `#task #sase #read sdd/events/
research!`), including a `#sase/reads` subtag family. Reusing it as a **verb**
("put an agent on this") conflates adjective with imperative: filtering "SASE-related"
and requesting "SASE-agent" would become indistinguishable, and backfill/restores from
`done/` would mint delegations for historical topic tags. I verified the alternative
is clean: every `#agent` hit in the vault (29) sits inside `.bob/ref-sources/chat/`
snapshots — zero live uses. The gesture should name the intent, not the tool.

**"Using existing bug mirroring infrastructure."** Right primitives, wrong pass — do
not reuse the pass. `sase bead sync-external` diffs an external tracker and creates
small `open` beads for uncovered issues: it *pulls* inventory from a VCS tracker and
never launches. Bob needs the opposite direction: the vault *pushes* delegation
requests that launch. What transfers is the machinery, not the mechanism:
`external_ref` idempotency + unique index, attributed reconciliation notes,
backoff/doctor patterns, dry-run, and blocked-reason guards. One mandatory
prerequisite before any `bob:` ref exists: I read `src/sase/bug_links.py` and confirmed
`normalize_external_ref()` coerces *any* `scheme:value` input into the `bug:` namespace
(`urlsplit('bob:z-…')` yields scheme `bob` with a path, which `_split_external_url`
reduces to a bare issue id under the supplied project). A `bob:`-schemed bead in a
project with GitHub mirroring enabled would be indexed as a mirrored GitHub bead and
attract "external link is stale" notes. The scheme guard is a standalone sase-core bug
fix and must land first.

**"Update/create a bead that triggers auto-launch, generically."** Correct ambition,
wrong default if read as "ready means run". The generic mechanism must be a **launch
policy on the task type**, honored by the existing triage tick (today the only
auto-launch-shaped surface is the human `TaskTriage` gate; I confirmed there is no
`auto_launch` machinery in sase core and that the triage tick files are the admission
surface). My structural addition over both prior swarms: gate on a **human-origin bit**,
not on a list of carve-outs. A bead records whether its `ready` came from a human
gesture or from an agent/mirror; only human-origin `ready` on an `auto`-policy type is
launch-eligible. One invariant kills the entire self-authorizing-loop class (agents
minting beads that launch agents) instead of N per-type `agent_creatable: false` rules
— though the per-type flag stays as defense in depth.

**"Immediately clear which agent picked it up."** Free, by construction: the worker's
name *is* the bead ID (verified at `work_prompt.py:93`), stamped into commit footers
and the hosted bead page. The design job is only to project that identifier onto the
task line as a chip with honest states (queued / running / needs-you / returned /
failed / held-with-reason) and never a live spinner when the host is unreachable.

**"Agents store evidence → link/rendering on the task."** Right, but "some kind of
evidence" underspecifies the review contract. The unit of review is not evidence — it
is a **verdict plus a replayable check**. I require: a close note stating what changed
and how it was verified, at least one durable evidence ref (commit/PR/stitch/artifact/
bead ref/report) or an explicit no-evidence reason for pure-answer tasks, and a `--check`
one-liner ("how to verify"). Full logs stay in SASE storage; the vault gets a compact
card plus links. Beauty is omission.

## Requirement adjustments (explicit deltas)

| # | Sketch said | Adjusted to | Why |
|---|---|---|---|
| R1 | New repo(s) `bobs-org/bob-sase` | **No new repo in v1**; vault side in bob-cli, generic core in sase, rendering in bob-plugins, routing/type config in chezmoi; reserve `sase-org/sase-bob` for extraction when a Bob-specific Python entry point forces it | New-repo-shaped work does not exist yet; a third release train for configuration is pure overhead |
| R2 | `#sase` tag trigger | **`#agent` (optional `#agent/<recipe>`)**, plus a `%a` capture directive and a Task Card Delegate action | `#sase` is a live topic adjective (102 archived uses); the gesture must be an imperative with zero live collisions (verified: 0) |
| R3 | Reuse bug-mirroring infrastructure | **Reuse its primitives only** (`external_ref` + unique index, reconciliation notes, backoff/doctor, dry-run); scheme-guard fix in sase core is a hard prerequisite | The mirror pass pulls inventory and never launches; Bob pushes requests that launch — opposite directions |
| R4 | Tag ⇒ bead ⇒ launch | Tag is consent; dispatch additionally waits for: task **unblocked**, a **settle window** for editor-typed tags, caps, project allowlist, human origin | A git-synced text line must not be an unbounded spawn trigger; restores and half-typed tasks must not launch agents |
| R5 | Auto-launch, unqualified | **Type-scoped `launch` policy** (`triage` default \| `auto`), honored by the existing triage tick, gated on a **human-origin bit**, single pinned host, in-flight + daily + per-pass caps, usage windows, pending-review backpressure, batch circuit breaker, one-shot (no auto-retry on ambiguous failure), fallback to the TaskTriage gate | One admission surface; loops structurally impossible rather than enumeratively forbidden; auto degrades to triage, never to silence |
| R6 | "Some kind of evidence" rendered on the task | **Close contract**: note (what changed + how verified) + ≥1 durable evidence ref or explicit no-evidence reason + `--check` line; vault receives a compact card + links + one Work Log hand-back line, never transcripts | Review needs a verdict and a replayable check, not a paste; the task block must stay small |
| R7 | (implicit) bead done = task done | **Bead done = "ready to review."** Task stays `[/]`; only Bryan closes `[x]`/`[-]` | Preserves the human check the walk already performs; requirement ticks stay human |
| R8 | (added) make the trigger generic | Upstream five Bob-agnostic sase-core features (§Generic features): namespaced external refs, type launch policy + human-origin bit, per-type close contract, evidence JSON, `--updated-since` polling | Directly answers "generically" with machinery every future trigger reuses |

Two ordering adjustments I insist on against the obvious sequence: (a) the
**prompt-level evidence requirement ships with the manual loop, before auto-launch is
enabled** — review quality must lead volume, because auto-launch multiplies the review
queue; (b) **structural close-contract enforcement can follow auto-launch**, since the
v0 prompt requirement plus the conductor's truthful `no evidence` chip state covers the
interim honestly.

## Recommended design

### The loop in one paragraph

Bryan writes **`#agent`** (or `#agent/<recipe>`) on a task — by hand, via capture
**`%a`**, or from a Task Card **Delegate** action. On one configured launcher host, a
conductor routine (`bob sase sync`, ~60s cadence plus an immediate capture-triggered
pass) finds open, unblocked, settled `#agent` tasks, maps each to a SASE project by
root-walk + alias map against an allowlist, creates-or-adopts an agent-uncreatable
`task(bob)` bead keyed by idempotent `external_ref = bob:<note-stem>.<block-id>`, and
launches it through the existing `sase bead work` path (v0) or the type launch policy
(v1). Pickup consumes the tag into a written-once **agent wire**
(`- [[agents/2026/<bead-id>|🤖 <bead-id>]]`), parks the task `[/]`, and stamps the Work
Log. The worker's name is the bead ID everywhere (chip, TUI, commits, bead page). The
worker must close with note + evidence + check line; the conductor projects that
hand-back as one Work Log line plus an evidence card on a Bob-owned **agent note**
(`agents/<YYYY>/<bead-id>.md`). The checkbox stays `[/]` until Bryan reviews and
settles it. Removing the tag while queued withdraws; removing it mid-run is shown
truthfully but never kills work; re-adding it starts a new generation.

```mermaid
stateDiagram-v2
  direction TB
  state "Requested (#agent)" as REQ
  state "Queued (bead + wire)" as QUEUED
  state "Running (agent = bead id)" as RUN
  state "Needs you (gate)" as ASK
  state "Held or failed (gate)" as FAIL
  state "Returned ([/] + evidence)" as RET
  state "Settled by Bryan" as DONE
  REQ --> QUEUED: next tick
  QUEUED --> RUN: launch
  RUN --> ASK: asks
  ASK --> RUN: answered
  RUN --> FAIL: fails twice
  FAIL --> RUN: relaunch
  RUN --> RET: evidence + close
  RET --> DONE: verifies
  RET --> REQ: re-add #agent
```

### Trigger: why `#agent` plus two more doors

Three doors, one meaning ("put an agent on this now, against an approved route"):

- **`#agent` / `#agent/<recipe>`** — the gesture that works identically in Obsidian on
  any machine, in capture output, and in plain Markdown with plugins off. Consumed at
  pickup (the tag means "please", the wire means "taken"); re-adding it is the rerun
  gesture. Recipes name size/model presets (`quick` = small straight work; `plan` =
  xlarge with the plan-approval gate, matching the dominant measured pattern).
- **Capture `%a`** — writes canonical `#agent`; free letter (verified against
  `docs/capture.md`: `%c %f %l %n %o %p %s %t %z` taken, `%a` unclaimed), mirroring the
  `%o` → `#off` precedent. Refuses when an agent signature resolves — agents cannot
  file delegation requests through capture.
- **Task Card Delegate action** — stages project + recipe with remembered defaults;
  command chips may only run `bob`, never `sase`.

Two guards before any dispatch: a **~90s content-hash settle window** for editor-typed
tags (Mac vault sync pushes every 15s; without this, agents launch on half-typed tasks
before the requirement bullets exist — capture and Delegate skip it as complete
gestures), and **Blocked requests wait** (open dependency, future date, blocked
project): skipped each pass with a visible "waits for …" chip, dispatching when they
unblock. Scheduled delegation ("after X / on Friday") then falls out of existing Bob
semantics for free.

### Routing: walk, allowlist, fail closed

Walk the residence note's `parent` chain; first note whose stem matches an enabled SASE
project/alias or carries `sase_project:` frontmatter wins; a config map overrides;
otherwise **refuse with a visible chip — never guess, never create a project**.
v1 routes only a **coding-project allowlist**; life areas stay out until explicitly
opted in behind the private-store check (bead stores can be public repos; task text
must never land in a public store for private areas — fail closed with a "private
content — inspect before mirroring" state). Gmail/Event/MEET-sourced, `^prj`,
recurring, and dependency-blocked tasks are refused in v1 with chip reasons.

### Dispatch: one conductor, one host, one spawn path

```mermaid
sequenceDiagram
  autonumber
  participant H as Bryan
  participant B as bob
  participant C as conductor
  participant S as SASE
  H->>B: add #agent
  C->>B: scan requests
  C->>S: create bead (ready, human-origin)
  C->>B: write wire + run note
  Note over S: agent (name = bead id) works,<br/>closes with evidence
  C->>S: read bead + evidence
  C->>B: publish card, set [/]
  H->>B: verify, close [x]
```

The conductor (the `bob sase sync` routine on one pinned host — default apollo, the
always-on rendezvous box; never the laptop, which sleeps) is the **only writer on both
sides**: SASE never touches the vault, bob never calls sase, plugins are display-only.
Each pass: one `bob query` for open `#agent` tasks; resolve project; journal intent to
`.bob/agents/<host>.jsonl` (Gmail/gcal single-writer journal discipline); adopt-or-create
the bead by `external_ref`; one guarded vault write (capture-style preimage check;
failure retries next pass); launch via `sase bead work --yes-to-all` (v0, idempotent —
a crash between any two steps converges next pass) or the type policy (v1). Refresh
pass: one batched `sase bead read`, one `sase agent list -j` filtered to the lineage;
rewrite the agent note **only when the state hash changes**; Work Log lines only for
milestones (picked up, first needs-you, failed, handed back). Caps (live / per-day /
per-pass), a pause switch, and `--dry-run` are mandatory; `bob`-typed beads never sit
in the human triage pile.

### Identity and status: one identifier, honest states

The wire chip label *is* the agent name — "which agent picked this up" answered by
construction. Vault representation is **wire + inert run note**: one link-only wire
bullet under the task plus a Bob-owned agent note (`type: agent_run`, required
`parent:` frontmatter, frontmatter carrying status/agent/model/host/outcome/
evidence-count/visibility/url/request-digest, body a rendered evidence card, user-owned
`## Notes` section). This defeats the two rejected shapes on conflict math alone: a
drawer or inline fields rewrite the task block/note on every transition, maximizing
quarantine risk under 15s git-sync; the run-note design touches the task's note at most
twice per delegation (wire insert, return) while all churn lands in a file only the
pinned writer touches. New anatomy-registry `wire` entry + shared vectors must land
before any writer emits the wire (registry-first rule); the classifier generalizes
from `wire_folders: ["mail"]` to include `agents`. Chip states: `◌ queued`, `◌ held ·
reason`, `● running · Nm`, `? asks you`, `↩ returned · N evidence` (amber `no
evidence` when thin), `✕ failed` (Triage gate exists), `⚠ refused · reason`, `✓
settled`. State words accompany every mark so color is never the only signal; elapsed
time derives from `state_since` via the minute ticker — the vault is never rewritten
for a clock. Tooltip shows model, host, store visibility (🔒/🌐), start time; click
opens the run note, ⌘-click the bead page. Plugins-off Markdown reads plainly.

### Evidence: verdict, check, pointer

- **At close (generic, per task type):** note stating *what changed and how it was
  verified*, ≥1 durable evidence ref (commit carrying `SASE_BEAD=<id>`, PR/stitch,
  artifact created with `--bead`, bead ref, report) or an explicit `--no-evidence
  "<reason>"` for pure-answer tasks (the note then *is* the evidence), and a `--check`
  one-liner. Closed `done` without meeting the contract is a failed-validation state,
  never a confident success label. `canceled`/`superseded` need reasons, not fake
  evidence; `+1`s are corroboration and must never be minted as completion evidence.
- **Automatic:** the conductor harvests commits by footer, the plan/child epics,
  attached artifacts, research reports, and always the hosted bead page URL.
- **Rendered:** agent note gets the summary callout + ≤6 evidence links; the task gets
  exactly one hand-back Work Log line (`🤖 <bead-id> handed back: … · N commits ·
  [[agents/…|<bead-id>|evidence]]`). Never transcripts, never bead-note streams.
- **Publication gating:** "returned · review me" publishes only after host completion
  succeeded for that attempt — a bead-close event alone is not publication; failed
  finalization shows "needs attention". Vault-offline or write failure ⇒ `publication
  pending`, retry delivery only, **never rerun the agent**.
- **Privacy:** private attachments have no hosted URL, so for private/personal projects
  the conductor materializes small evidence files locally (size-capped) so they render
  in Obsidian at all; vault transclusions and `[[mail/…]]` links are never resolved
  into bead descriptions (prompt-injection surface).
- Each rerun is a **new bead** (`derives-from` the previous; new wire above the old,
  which fades as settled history): one bead ⇒ one snapshot, one agent name, one
  evidence set, one close.

### Completion: only Bryan settles

Return lands in `[/]` with the tag consumed; Bryan settles `[x]`/`[-]` in the review
walk he already uses (recommend the hand-back lights the day's pending attention mark).
If Bryan completes/cancels first: unclaimed bead closes with an attributed note;
running agent gets noted + flagged, never silently killed. Deleting the wire
tombstones it (never recreated); the agent is not killed. Stop is an explicit action;
tag removal is never a kill switch (an accidental delete must not destroy a run).

## Generic sase-core features to upstream (all Bob-agnostic)

| # | Feature | Why generic |
|---|---|---|
| S1 | **Type-scoped launch policy** — `launch: triage \| auto` on the task-type spec, honored when a bead becomes `ready`, submitting the same `sase bead work` proc the Triage gate's Launch branch submits; bounded attempts (default 1, then stranded + explicit retry); shared dependency predicate; per-project caps; pause switch; one enabled host | The direct answer to "how does creating/updating a bead trigger an agent, generically" — a future GitHub `agent:auto` label or script client reuses it |
| S2 | **Human-origin bit on readiness** — beads record whether `ready` came from a human gesture or an agent/mirror; only human-origin `ready` on `auto` types is launch-eligible; agents can never set it (refuse with exit 2 inside agent runs, mirroring `sase goal new`'s human-only verbs) | One invariant replaces N carve-outs; self-authorizing loops become structurally impossible |
| S3 | **Namespaced external refs** — `<scheme>:<id>` beyond `bug:`, starting with the scheme guard in `normalize_external_ref` + TUI call sites + mirror index | Hard idempotency for any external source; prerequisite, and a standalone bug fix regardless |
| S4 | **Per-type close contract** — `close.require_note`, `close.require_evidence`, explicit `--no-evidence "<reason>"` escape, outcomes vocabulary | Makes "agents must leave evidence" enforceable for every type without trusting prompts |
| S5 | **Evidence JSON** — `sase bead evidence <id> -f json` (commits, artifacts, plan/children, refs, page URL — what the bead page renders) | Any consumer renders evidence without scraping pages; the conductor needs exactly this |
| S6 | `sase bead list --updated-since` and `-P/--project` on `sase bead create` | Cheap polling and cross-project creation for any mirror or script |

## Reliability contract (test before enabling auto-launch)

| Failure | Required behavior |
|---|---|
| Two hosts see the same tag | Only the pinned writer/launcher acts; doctor warns on drift |
| Crash after bead create, before wire | Next tick finds the live bead by `external_ref` and repairs the wire; the unique index forbids a second bead |
| Crash after wire, before launch | Bead is `ready` with human origin; next tick launches |
| Launch acknowledged but outcome unknown | Recover from the reservation; never spawn a second worker while the outcome is unknown |
| Task moves / is archived mid-run | The wire moves with the block; the conductor follows it (the Gmail-watch precedent) |
| Task edited mid-run | Result judged against its snapshot; publication proceeds; drift flagged on the chip; lane change skipped if the task line changed (digest guard) |
| Vault offline / bob write fails | Bead + evidence stay durable in SASE; run note shows `publication pending`; retry delivery — never rerun the agent |
| Tag removed while queued / running | Withdraw / show `running · untagged` truthfully; never kill on an edit |
| Bryan completes first | Unclaimed: close with attributed note. Running: note + flag, keep running |
| Late event from generation N during N+1 | Append history; never regress newer state |
| Required evidence missing | Failed-validation state; never a confident success label |
| Budget / cap reached | Visible hold with typed reason + one recovery action |
| Legacy `#sase` restored from `done/` | Intake ignores tags predating `enabled_since`; `sase bob scan` lists them for triage |
| Public-store leakage | Routing decides the store; public stores need per-project opt-in; chip shows 🔒/🌐 |
| Prompt injection via task text | Snapshot is quoted data, never macro-expanded; Gmail-sourced tasks refused in v1 |

## What NOT to build

- No auto-completing the Obsidian checkbox, ever; no ticking requirements; no lane lowering; no freshness stamps.
- No new checkbox symbol, no stored waiting state, no `[sase::]` inline fields.
- No reuse of the GitHub mirror *pass*; no tracker-provider abstraction with one consumer.
- No mirroring SASE's bead backlog into the vault; no full two-way prose sync.
- No agents writing the vault — not even one child bullet, not even via a write-capable MCP. `bob` is the only writer; plugins display-only.
- No live state on the task line, no per-row subprocesses, no vault rewrites per heartbeat.
- No auto-launch of agent-filed beads, mirrored `open` beads, or every `ready` bug; type opt-in + human origin only.
- No killing workers on tag removal; no routing delegation through Blocked or `#awaiting_reply` (those holds belong to people and dates).
- No inferring eligibility from priority/freshness/word-count; no autonomous backlog selection, no ML "simplicity" estimates, no cross-host active/active dispatch, no auto-execution of email/web-imported tasks.
- No second identity or nickname layer over bead IDs; no auto-creation of SASE projects from unmapped notes.
- No due-date hijacking to manufacture urgency — the existing walk is the review surface.
- No new repo until a Bob-specific Python entry point forces one.

## Phasing and pilot metrics

Each slice shippable alone; each gate must pass before the next opens.

0. **Decision records first** (via the memory-write flow): delegation requests consumed into wires; agent notes as stored projections; bead-done-is-review; root-walk routing; type-scoped auto-launch with human origin.
1. **sase core (not gated by bob's daily train — start here):** S3 scheme guard (standalone fix), S1 launch policy, S2 origin bit, S4 close contract; prove with a fixture type. Independently valuable for non-Bob sources.
2. **Dry run, no writes:** `sase bob scan --dry-run` classifies every tagged task (eligible / refused + reason / target project / store visibility / would-be snapshot). Tag five real tasks; read the output. *Gate: zero integrity surprises.*
3. **bob-cli read-only:** `bob task show <locator> -f json|markdown` (a gap every agent benefits from immediately), `bob sase list|show`.
4. **bob-cli write path (the vault-write epic):** `bob sase sync|dispatch|stop|retry|detach|doctor`, `agents:` config + journal + agent notes, wire registry entry + shared vectors, capture `%a`, caps/kill-switches/dry-run. Acceptance: tag-to-visible-chip on the Mac within ~2 min; injected crash after `bead create` converges without a duplicate; a Blocked request waits then launches; 20-task bulk tag holds caps; plugins-off Markdown reads correctly.
5. **Manual end-to-end loop** (Triage gate stays the launch valve) **with the prompt-level evidence requirement.** *Success: you can name the agent from the Bob task without opening SASE, and open its result from the same line. Gate: ~30 delegations reviewed before auto is even considered.*
6. **Gated auto-launch** behind a default-off beta flag at ≤ small, inline fast-path launch with the tick as backstop, origin display in the TUI.
7. **Structural evidence contract + review quality:** typed evidence, `--check`, requirement claims rendered as claims, run-note card with imported images, agent close card, rerun generations with feedback, pending-cap backpressure, dash sections (working / waiting on me / needs review).
8. **Power loop (only after the loop is loved):** playbooks from task type (PLAN→plan gate, READ→report, WRITE→draft, BUILD/FIX→implement, MEET→refuse); Delegate picker; Follow-up… chained beads; `[?]`→`sase bead dep` chaining; in-Obsidian gate answers via the gateway; Telegram return notices; research reports into `bob ref`; per-recipe hosts.

**Pilot metrics (judge after ~30 delegations):** accepted-on-first-return rate (<40% ⇒
narrow scope or fix the snapshot); minutes tag→visible `●`; review minutes per return;
days at the pending cap; evidence-present-at-close and check-line usage; rerun and
`not-doable`/`already-done` share; integrity failures (wrong-target write, duplicate
bead, lost text) — target zero, investigate every one.

## Open questions with recommended defaults

1. **Trigger spelling** → `#agent` + `#agent/<recipe>` (measured: 0 live collisions vs 102 archived `#sase` topic uses).
2. **New repo?** → None in v1; extract `sase-org/sase-bob` only when a Python entry point demands it.
3. **CLI noun** → `bob sase` (Integrations group, service-named like `gmail`/`gcal`); `bob agents` as fallback if intent-naming wins.
4. **Conductor/auto host** → one host, **apollo** (always-on; never the sleeping laptop).
5. **Default recipe & caps** → `plan` default (xlarge + plan gate as the built-in checkpoint), `quick` for small; caps need Bryan's spend sign-off (suggest 3 in flight / 12 day / 3 per pass to start, pending-review cap ~10).
6. **Settle window** → 90s content-hash stability for editor tags; none for capture/Delegate.
7. **Agent-note home** → `agents/<YYYY>/<bead-id>.md`.
8. **External-ref key** → `bob:<note-stem>.<block-id>` (block IDs are note-unique); sync mints missing IDs, loudly skips ambiguous duplicates.
9. **Hand-back walk behavior** → hand-back lights the day's pending attention mark (write the decision record).
10. **Triage corroboration for bridge beads** → human gesture is the corroboration; never fabricate `+1`s.
11. **Bryan completes while open** → unclaimed: close with attributed note; running: note + flag, never auto-kill.

## Provenance: what I verified myself

Against sase master `936e015faa`, bob-cli `e805ab23` (docs) / `2f5437d2`-era tree, and
the live vault on athena — independently of both prior swarms' consolidated reports,
which I read only for context and inspiration:

1. **Worker name = bead ID** — `src/sase/bead/work_prompt.py:93`:
   `f"%id(!{bead_id}, bead={bead_id})"`. No nickname layer needed, ever.
2. **The `bob:` scheme-guard bug is real** — read `src/sase/bug_links.py`:
   `normalize_external_ref()` strips only a literal `bug:` prefix, then `urlsplit`
   routes any `scheme:path` value through `_split_external_url`, which reduces it to a
   bare issue id re-namespaced under the supplied project — i.e. `bob:z-…` becomes
   `bug:<project>#z-…`. The mirror (`external_mirror/`) and the TUI (`beads_data.py`,
   `beads_filtering.py`, `_artifacts_beads_issue_mutations.py`) all normalize through
   this function. Prerequisite confirmed.
3. **No auto-launch exists today; the triage tick is the admission surface** — no
   `auto_launch` symbol anywhere in `src/sase`; `_bead_task_triage_*.py` + `TaskTriage`
   gate present; `agent_creatable` registry present (so `task(bob)` with
   `agent_creatable: false` is expressible now). `sase bead` has `note`/`attach`/`ref`
   but no `evidence` subcommand (S5 is genuinely new).
4. **`sync-external` pulls; Bob must push** — `sase bead sync-external --help`: "Diff
   an enabled project's external tracker against its beads … create small open task
   beads." Opposite direction from delegation; confirms R3 (primitives, not the pass).
5. **`#sase` is a taken topic adjective; `#agent` is free** — vault grep: 102 task
   lines carry `#sase` (all done/archived; the single open hit is a quoted design-doc
   example inside `.bob/ref-sources/`); all 29 `#agent` hits sit in
   `.bob/ref-sources/chat/` snapshots, zero live uses.
6. **`%a` is a free capture directive** — `docs/capture.md` item/task directive
   inventory (`%c %f %l %n %o %p %s %t %z`; `%s` = schedule) has no `%a`; the `%o` →
   `#off` precedent covers a directive writing a canonical tag.
7. **The wire role is Gmail-only today** — `src/native/task_children.rs:140`:
   only `is_gmail_wire_bullet_in_folder` yields `TaskChildKind::Wire`; the anatomy
   doc (`docs/task-anatomy.md`) confirms `wire` is "the Gmail watch's direct
   link-only child". A registry entry + generalized folder setting must precede any
   agent wire (registry-first).
8. **Task-type vocabulary is ledger-themes, not delegation verbs** — `docs/task-types.md`
   catalogs Pomodoro ledger types; nothing there collides with or covers `#agent`,
   so the delegation gesture lives in tag/capture space, not type space.
