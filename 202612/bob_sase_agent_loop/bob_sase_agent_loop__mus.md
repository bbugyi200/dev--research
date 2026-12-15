# Bob task to SASE agent delegation: lead design

> Research query: should one or more new repos integrate bob-cli Obsidian tasks
> with SASE so tagged tasks mint task beads (via bug-mirror-like machinery),
> auto-launch agents, show which agent picked up the work on the task, and render
> agent evidence back onto the task? Critique the plan, adjust requirements, and
> recommend an intuitive, reliable, beautiful design. Prior input: the two
> rejected-swarm consolidations
> `bob_sase_delegation_design.md` (sase research sidecar) and
> `bob_task_agent_delegation.md` (bob-cli research sidecar).

## Bottom line

**Build it, but build the smallest bridge that closes the loop.**

Both prior consolidations reach "build" and agree on the load-bearing insights.
My verification supports them. The value is not launch speed. It is one durable
identity from request to review: Bob task to task bead to named worker to
required evidence to your review, without retyping prompts or losing track of
who did what.

Build it as a **delegation bridge**, not a product, not a vault scanner, and not
a second task manager. Three reshapes from the prior swarms stand:

1. Delegation is an explicit human gesture. Only tagged tasks cross. Nothing
   scans the whole backlog into beads.
2. Auto-launch is a generic, type-scoped SASE launch policy evaluated by the
   existing triage tick, default-off and hard-capped. Ready never means run.
3. Only you settle. An agent close is a claim with evidence. The checkbox,
   lanes, and requirement ticks stay human.

Ship the manual loop first (tag to named agent to evidence to review), then turn
on bounded unattended admission once replay and crash behavior are proven.

## Is this a good idea?

Yes, with the scope guards below. The dominant cost in the current workflow is
not typing a launch command. It is the open loop: a hand-typed prompt template,
a Work Log line that names a host instead of an agent, TUI polling on the right
machine, and a morning evidence hunt across tools. A bead already solves the
durable half (identity, lifecycle, idempotent launch, recovery, attachments,
hosted page, deterministic worker name). The vault solves the review half
(Pending walk, chips, notes). The bridge only needs to connect them without
creating a third system to babysit.

It is a bad idea in exactly the shapes the sketch risks: whole-vault mirroring,
tag-means-instant-spawn, reusing the GitHub mirror pass verbatim, agents writing
the vault, bead-done-means-task-done, and a new repo before there is a new
runtime. Every one of those turns a quiet bridge into inventory sync, a spawn
amplifier, or a conflict generator. The recommendation below refuses all of
them.

A different approach I considered and rejected: skip beads and launch agents
directly from the vault watcher. It is faster to demo and worse to live with.
It loses idempotency, recovery, the Triage gate, the hosted page, commit
footers, and the evidence contract. Keep the bead. It is the cheapest durable
record available.

## What the two prior designs got right

Treat these as settled. Both consolidations converge here and my checks agree:

- One task bead per delegated task. The bead is the delegation record.
- The worker name is the bead ID. That answers "which agent picked this up" by
  construction in the TUI, commit footers, and the hosted page.
- Reuse mirror primitives, not the mirror pass: `external_ref` idempotency with
  a unique index, attributed reconciliation notes, backoff, doctor checks,
  blocked-reason guards.
- Generic auto-launch belongs in SASE core as a policy honored by the existing
  triage tick, submitting the same `sase bead work` path the Launch button
  runs. One admission surface.
- Agents never write the vault. One pinned writer host. Every vault write goes
  through `bob` under its lock.
- Never auto-complete the checkbox or tick requirements. Bead close means
  "ready to review".
- Evidence is required to close a bridge bead, and the vault gets a pointer,
  never a pasted transcript.
- Phase it: dry run, manual loop, gated auto-launch, polish.

## Requirement adjustments

| Sketch said | Adjusted to | Why |
|---|---|---|
| Tasks with `#sase` result in a bead | `#agent` (optional `#agent/recipe`) is the request; accept `#sase` as a deprecated alias during cutover with an `enabled_since` guard | `#sase` has about 100 historical topical uses (all archived) while `#agent` is free; `#agent` names intent, survives capture grammar, and matches the agent-note folder |
| Use bug mirroring infrastructure | Reuse its ideas only: namespaced `external_ref` plus unique index, capped passes, attributed notes, doctor | The mirror pulls GitHub `int`-keyed issues into never-launching `open` drafts; Bob pushes explicit requests that must launch |
| Update or create a bead triggers auto-launch, generically | Type-scoped `auto_launch` policy in SASE core with a human-only per-bead override, evaluated in the triage tick, default-off beta, one pinned host, dependency-closed predicate, in-flight plus daily plus per-pass caps, usage windows, pending-review backpressure, batch circuit breaker, single-shot attempts, fallback to the Triage gate | A line of text in a synced file must never be an unbounded spawn trigger |
| Immediately clear which agent picked it up | The task line shows a wire link plus a chip carrying the bead ID, which is the agent name; hover shows model, host, start time; states cover queued, held, running, needs-you, returned, failed, refused, settled | Identity without a nickname layer to drift |
| Agents store evidence, rendered onto the task | Agents must close bridge beads through an evidence contract; the conductor (not the agent) renders it into the run note and a compact hand-back line; publication requires host completion; vault-offline means retry delivery, never rerun | A close event alone is not proof the result is reviewable |
| Implicit completion | Return lands in Pending with the tag consumed; only you settle; close card guards closing over live runs; re-adding the tag starts a new generation | Preserves the human check behind the review walk |
| One or more new repos (`bobs-org/bob-sase`?) | No new repo in v1; vault side in `bob-cli`, generic primitives in SASE core, rendering in `bob-plugins`, type plus routine as config; extract a small plugin package only when a Bob-specific Python entry point forces it | A new repo in v1 adds a third release train to carry what is configuration |
| Unstated scope | v1 refuses visibly: unmapped notes, mail and event tasks, `^prj` tasks, recurring tasks, tasks with open dependencies, oversize requests, public-store projects without opt-in | Every refusal carries a chip reason and one recovery action |

## Recommended design

### Request: one gesture, three doors

- `#agent` on an open task is the request. `#agent/quick` picks the fast
  recipe; bare `#agent` picks the default recipe. The tag is consumed at pickup
  into a written-once agent wire, exactly as a Gmail link becomes the watch.
  The tag means please, the wire means taken.
- Capture `%a` writes canonical `#agent` onto the new task, mirroring `%o` to
  `#off`. It refuses when an agent signature resolves, so agents cannot file
  delegation requests through capture. `%a` is free in the capture grammar.
- A Task Card Delegate action stages project plus recipe with remembered
  defaults and writes the same tag through a `bob` command. Command chips may
  only run `bob`, never `sase`.
- Settle rule: a tag arriving from an ordinary editor save dispatches only
  after the task block content hash holds stable for about 90 seconds, because
  vault sync pushes every 15 seconds and half-typed tasks must not launch
  agents before their requirement bullets exist. Capture `%a` and Delegate skip
  the settle: a submitted draft and an explicit action are complete gestures.
- Blocked requests wait. A `#agent` task whose derived state is Blocked (open
  dependency, future date, blocked project) shows a "waits for" chip and
  dispatches when it unblocks. "Delegate this after X" falls out of existing
  Bob semantics for free.
- Removing the tag or wire stops new launches and projection. It never kills a
  running worker. Stop is an explicit `bob sase stop` closing the bead as
  canceled. Tag removal as kill would race with sync and plugin deploys.

### Recipes: plan by default, quick on demand

Default recipe is `plan` (xlarge, pauses at PlanApproval). `quick` (small) is
the straight-work path for genuinely small tasks. The dominant measured pattern
is xlarge-with-plan delegation, so the plan gate, not a size cap, is the safety
mechanism there. Keep a hard rule underneath: medium always gates through
Triage, large and xlarge outside the plan recipe are refused toward the
plan factory with a pointer. Caps live beside recipes: 8 live, 30 per day,
3 per pass, plus a pending-review cap that holds new launches when review
backs up.

### Dispatch: bob owns the loop, SASE owns admission

Run `bob sase sync` on one pinned host (default the always-on rendezvous
server; never a sleeping laptop). Each pass:

1. `bob query` finds open, unblocked, settled `#agent` tasks in one call.
2. Resolve the SASE project: nearest note up the root walk with
   `sase_project:` frontmatter wins, else a stem and alias match against
   enabled SASE projects, else a config-map override. No match fails closed
   with a visible problem child. Coding projects are allowlisted in v1; life
   areas stay out until explicitly opted in behind the private-store check.
3. Journal intent, then adopt or create the bead keyed by idempotent
   `bob:<note-stem>.<block-id>` external ref. Title comes from the task line,
   description from the task-block snapshot (never the whole note file).
4. One guarded vault write with a preimage check: consume the tag, park the
   task in Pending, insert the wire, create the agent note, stamp the Work Log.
5. Launch through the existing path (`sase bead work <id>`) while manual, or
   birth the bead `ready` under the core `auto_launch` policy once flagged on.
6. Refresh pass: one batched bead read plus one agent list filtered to the bead
   lineage; rewrite the agent note only when the state hash changes; Work Log
   lines only for milestones (picked up, first needs-you, failed, handed
   back).

Why bob owns the loop: every vault byte must be written by `bob` (locks,
anatomy, journals, tidy). SASE never parses Obsidian. SASE core only adds
generic primitives: namespaced external refs, the type-scoped launch policy,
and the close contract. That split is also the crash story: a crash between
any two steps converges next pass because the external-ref unique index
forbids a second bead and bead-work is idempotent.

### Identity and status on the task: wire plus run note plus chip

Stored Markdown stays plain and plugins-off readable:

```markdown
- [ ] Make Alt+F work in every terminal #agent ^alt-f
  - [[agents/2026/sase-2ab|agent sase-2ab]]
  - [ ] Works in kitty
  - [ ] Works inside tmux
```

- The worker name is the bead ID. The wire chip label is the agent name, so
  the task, the TUI, commit footers, and the hosted bead page share one
  identifier with no nickname layer to drift.
- Agent note `agents/<YYYY>/<bead-id>.md` is the stored projection of the
  bead: Bob-owned frontmatter (task, bead, project, recipe, host, model,
  state, state-since, evidence count, bead URL) plus a Bob-owned marked
  summary region plus a user-owned notes section. File-local updates never
  conflict with the task line, and the note syncs to every device.
- The chip is display-only, painted from the metadata cache with zero
  subprocesses per row: `requested`, `queued`, `running 12m`, `needs you`,
  `review`, `failed`, `canceled`. Elapsed time derives from frontmatter
  through the minute ticker. The vault is never rewritten for a clock.
- Beauty rules: monochrome stroke glyph in the existing family, color never
  the only signal, state words beside every mark, static under reduced motion,
  hover previews the agent note, click opens it, modifier-click opens the bead
  page. The chip also appears in Tasks query results and the dash. All agent
  text renders escaped and inert so stray tags, fields, or template syntax in
  agent output cannot become live vault markup.
- Anatomy first: the agent wire needs a registry entry, shared vectors, and a
  mark before any writer emits it, and the wire classifier must generalize
  beyond its current single-folder shape. Lanes and the ledger stay
  untouched; Pending plus the chip carries delegation state.

### Evidence contract: required, typed, host-gated

- At close the worker owes a note saying what changed and how it was
  verified, plus at least one durable evidence ref (commit, PR or stitch,
  artifact created with the bead attached, bead ref, report) or an explicit
  no-evidence reason for pure-answer tasks. Enforce structurally with a
  per-type close contract, not a prompt reminder. Prompts decay; the contract
  does not.
- Auto-collect what the host already knows: commits bearing the bead footer
  (including epic children), the plan and child epics, attached artifacts,
  research reports, and always the hosted bead page URL. Agents record only
  judgment calls, and requirement claims tie evidence to the snapshot numbered
  requirements as claims rendered in the run note, never ticked in Bob.
- Publication requires host completion. A bead-close event alone never
  publishes "ready to review". Failed finalization shows needs-attention.
  Private attachments have no hosted URL, so for private projects the sync
  materializes small evidence files locally under a size cap so they render in
  Obsidian at all. Task text never lands in a public bead store for
  private-only projects, and vault transclusions and mail links are never
  resolved into bead descriptions. Fail closed with a visible private-content
  state.
- Rendered footprint stays small by design: the agent note gets the summary
  dossier plus up to about six evidence links, and the task gets exactly one
  hand-back Work Log line with a link to the note. Never transcripts, never
  bead-note streams. Beauty is omission.
- Projection distinguishes result recorded, evidence available on this
  machine, and accepted. A ref is not proof the bytes are reachable here. An
  uploading or remote-only attachment renders as such and retries delivery,
  never by rerunning the agent.

### Completion: bead done means ready to review

Bead closed `done` leaves the checkbox in Pending for your review walk, with
the hand-back making the task due that day so it lights the attention mark.
Only your gesture completes or cancels the task. If you complete or cancel
first, the sync closes an unclaimed bead with an attributed note; for a
running agent it notes the bead and flags instead of killing mid-commit work.
Deleting the wire tombstones it and it is never recreated. Each rerun is a
new bead generation linked `derives-from` the previous, so one bead keeps one
snapshot, one agent name, one evidence set, and one close; the new wire goes
above the old one, which fades as settled history, and the next generation
carries your intervening notes plus the prior outcome as feedback.

### Generic SASE features to upstream

All Bob-agnostic, independently useful:

- S1: type-scoped auto-launch policy (max size, human-origin only, bounded
  attempts defaulting to one, shared dependency predicate, per-project caps,
  pause switch, one enabled launcher host, dry run). Any source (Bob, a label,
  a script) can mint a bead that launches and must hand back evidence.
- S2: namespaced external refs beyond the single existing scheme, keeping the
  unique index. Hard idempotency for any external source. Ships with the
  scheme-guard fix the prior lead reproduced: scheme-aware normalization in
  the mirror index and the TUI paths before any new-scheme refs exist.
- S3: per-type close contract (`require_note`, `require_evidence`, explicit
  no-evidence escape, one-line `--check` verification line, outcomes).
- S4: evidence JSON (commits, artifacts, plan and children, refs, page URL).
  Ship in v1, not v2: every renderer needs it and scraping pages is not a
  contract.
- S5: public launch feedback plus per-type work macro and model defaults
  (promote the hidden launch-feedback path to a typed surface).
- S6: bead list filtered by update time for cheap polling by any mirror.
- S7: project-scoped bead creation without changing checkouts.

A fuller typed dispatch-request API with idempotency receipts and fencing
tokens is the right long-term shape if this ever becomes multi-writer or
multi-host, and is deliberately deferred: one launcher host plus
external-ref dedupe plus idempotent bead-work covers the single-user case.

### Repository layout: no new repo in v1

| Area | Owns |
|---|---|
| SASE core | Launch-policy wire fields and admission predicates with typed hold reasons, evidence and close-contract validation, namespaced external-ref normalization with the scheme guard |
| SASE | Triage tick honors the policy, stays the single admission surface, origin display for bridge beads in the bead views |
| New code, no new repo | The `bob` task type (`agent_creatable: false`), conductor scheduler jobs pinned to one host, routing plus public-store opt-in config, contract tests against a fake `bob` |
| `bob-cli` | `#agent` edge reservation plus `%a` directive, generic system-neutral agent verbs, agent-wire anatomy registry entry plus vectors plus glyph, run-note species, close-guard predicate, single-writer pin |
| `bob-plugins` | Chip, wire glyph, run-note card, Delegate and Retry and Stop and Open-evidence actions, dash queries |
| Home config | Note-to-project routing map, writer host, recipes, caps |

Extract a small plugin package only the first time a Bob-specific Python entry
point (finalizer, macro, custom chop) becomes genuinely necessary. If that day
comes, default to the SASE plugin shape, since the connector is structurally
identical to the existing service connectors. Until then a new repo buys a
third release train for what is configuration plus two small generic core
features.

### Reliability contract

Test these before enabling unattended launch. Target zero integrity failures
and investigate every one.

| Failure | Required behavior |
|---|---|
| Two machines see the same tag | Only the pinned host acts; doctor warns on drift |
| Crash after bead create, before wire | Next tick finds the live bead by external ref and repairs the wire; the unique index forbids a second bead |
| Crash after wire, before launch | Bead is `ready` under the auto policy; next tick launches |
| Launch acknowledged but outcome unknown | Recover from the reservation; never spawn a second worker while the outcome is unknown |
| Task moves or is archived | The wire moves with the block; the conductor follows it |
| Task edited mid-run | Judge against the snapshot; publish with a drift flag; never overwrite human text |
| Vault offline or write fails | Bead plus evidence stay durable; run note shows publication pending; retry delivery only, never rerun |
| Tag removed while queued or running | Withdraw or show running-truthfully; never kill on an edit |
| You complete the task during a run | Withdraw or follow the close card; late evidence lands as history, never overwrites the close |
| Late event from an older generation | Append history; never regress newer state |
| Required evidence missing | Failed validation, never a confident success label |
| Budget or attempt cap reached | Visible hold with a typed reason and one recovery action |
| Legacy tag restored from archive | Intake ignores tags predating the cutover; a scan command lists them |
| Public leakage risk | Routing decides the store; public stores need one-line opt-in; chip shows visibility |

Adversarial passes that matter most: replay one request many times and expect
one bead and one live worker; crash at every journal, create, write, and
launch boundary and expect convergence without duplicates; edit, move,
complete, and untag while queued and while running and expect human text
preserved with no silent kill and no stale launch; finish the worker but fail
host finalization and expect no review state; fail evidence upload or vault
writeback and expect delivery retry without rerunning the agent; render in
light, dark, reduced-motion, plugins-off, and mobile widths.

## What not to build

- Agents writing the vault, including a write-capable vault MCP; read-only
  query context is fine.
- Whole-vault scanning, backlog inventory mirroring, beads for prose mentions,
  or mirroring the bead backlog into the vault.
- Auto-launch for mirrored tracker, bug, flake, CI, feature, or memory types;
  they keep triage and their corroboration bars.
- Auto-complete of the checkbox, ticking requirements, editing dependencies,
  freshness stamps, or any lane lowering.
- Two-way status sync beyond return-to-Pending and task-closed-to-settle.
- Automatic chaining of dependents when a prerequisite returns; successors are
  offered, not pulled.
- A second spawn path, job-proposed launches as the bead launch path, or a
  file watcher spawning runners.
- Recurring-task delegation before per-occurrence identity exists, goal
  creation from tasks, model-chosen routing, semantic dedup, automatic plan
  decomposition, and failover clusters. Defer until usage demands them.

## Phasing and metrics

0. Decision records first: requests are consumed into wires, agent notes are
   stored projections, bead-done is review-not-done, tasks map to projects by
   root walk, auto-launch is type-scoped and trust-bounded. Add the Bob
   anatomy, tag reservation, return-lane, and run-note records before any
   writer emits them. Land the external-ref scheme guard and run a dry-run
   scan classifying every tagged task (eligible or refused, reason, target
   project, visibility, would-be snapshot).
1. SASE core generics (S1, S2, S3) proved with a fixture type. Independently
   valuable for non-Bob sources. Start here; it is not gated by any daily
   release train.
2. `bob-cli` read-only: task show as JSON and Markdown plus list and show for
   the new noun group. Useful to every agent immediately.
3. Home config: the `bob` task type, recipes, caps, routing map, and the
   scheduler routine.
4. `bob-cli` write path: sync, dispatch, stop, retry, detach, doctor, journal,
   agent notes, wire entry plus vectors, capture `%a`, kill switches, dry run.
   Acceptance: tag-to-pickup visible within about two minutes; injected crash
   after create converges without a duplicate; a Blocked request waits then
   launches; caps hold under a bulk-tag storm; plugins-off Markdown reads
   correctly.
5. Rendering: chip, wire glyph, run-note card, Delegate with Retry, Stop, Open
   evidence, Open bead page, all through `bob` commands only.
6. Evidence quality plus review loop: typed evidence, close contract,
   requirement claims, imported images, close card, generations with feedback,
   needs-you surfacing, dash sections, review-walk surfacing and a status bar.
   Power loop only after the loop is loved: recipe picker, deferred
   delegation, in-note gate answering, return notifications, chained
   follow-ups, dependency chaining on landed evidence.

Judge after about 30 delegations: accepted-on-first-return rate, minutes from
tag to visible running chip, review minutes per return, days at the pending
cap, evidence present at close and check-line usage, rerun and not-doable
share, and integrity failures. Review capacity, not agent throughput, is the
binding constraint.

## Open questions with defaults

1. Tag spelling: `#agent` plus `#agent/recipe`; accept `#sase` as a deprecated
   alias through the cutover.
2. New repo: none in v1; extract a plugin package only on a real Python entry
   point.
3. CLI noun: `bob sase` under Integrations (service-named like the mail and
   calendar groups).
4. Launcher host: the always-on rendezvous server; per-recipe hosts deferred.
5. Default recipe and caps: `plan` default, `quick` fast path; 8 live, 30 per
   day, 3 per pass, plus a pending-review cap you confirm for spend comfort.
6. Settle window: about 90 seconds of content-hash stability for editor-added
   tags; none for capture or Delegate.
7. Agent note home: `agents/<YYYY>/<bead-id>.md`.
8. External-ref key: `bob:<note-stem>.<block-id>`; sync mints missing block
   IDs and loudly skips ambiguous duplicates.
9. Hand-back walk behavior: hand-back makes the task due in that day pending
   walk and lights the attention mark.
10. v1 project allowlist: coding projects only; life areas opt in later behind
    the private-store check.
11. You complete while the bead is open: unclaimed bead closes with an
    attributed note; running worker gets noted and flagged, never auto-killed.
12. v0 launch path: the sync calls bead-work directly; migrate dispatch
    authority to the core policy in v1.
13. Verify in the first spike: new-scheme external-ref handling in core, the
    exact lineage and evidence JSON available before S4, whether type config
    fully covers registration, and that a child epic land agent reliably
    closes its parent task bead.

## What I checked myself

I opened the research sidecars and read both prior consolidations in full. I
verified the mechanism surface without touching peer output from this swarm: the
bead command surface including create, work, ready, and external sync help; the
effective task-type catalog (bug, CI failure, feature, flake, memory, all
agent-creatable builtins); bead creation flags including external-ref, fields,
size, reason, and model; the work launch flags including dry run, JSON, and
yes-to-all; the project sidecar config; the vault query engine help for
Dataview and Tasks queries; and capture grammar evidence that `%a` is free
while `%o` to `#off` is the precedent for a directive writing a canonical tag.
Where both priors agreed with file-level citations (worker name equals bead
ID, triage as the only admission surface today, mirror creates never-ready
drafts, beads already carry notes plus refs plus attachments plus pages), I
treat those as established. I did not re-probe the live vault tag counts; the
bob-side lead verification (about 100 archived `#sase` uses, zero open, zero
`#agent`) is recent and specific, and my tag recommendation rests on it. If you
want belt and suspenders, rerun those two tag counts before reserving the tag.

## Inputs

- `bob_sase_delegation_design.md` and `bob_task_agent_delegation.md`: the two
  prior-swarm consolidations, read in full from the opened research sidecars.
- Live command surface in this checkout: `sase bead` families, task-type list,
  sidecar config, `bob query` help, capture grammar excerpts.
- Deliberately not consulted: any peer report from this swarm and its
  transcripts or summaries.
