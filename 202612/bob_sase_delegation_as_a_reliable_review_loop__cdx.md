# Bob → SASE: delegation that reliably comes back

Independent research by **cdx**. This report evaluates the two earlier consolidated designs named by the user against the current source and accepted project decisions. It does not consult this swarm’s other researchers or their reports. All API names, schemas, and UI examples below are **proposals**, unless explicitly identified as existing behavior.

**Recommendation:** build the integration, with one new connector repository, `bobs-org/bob-sase`. Make Bob the place to request and review work; make SASE responsible for admitting, running, and completing it. Ship a complete loop—request, attributable pickup, durable result, local evidence, review—in the first usable release. Add a small generic work-request contract to SASE, rather than making a tag or a task’s `ready` status directly executable.

The critical improvement over the previous designs is modest but foundational: **a request is durable and immutable, a worker attempt is separately identifiable, and delivering a result cannot launch work again.** These are needed on one machine as well as on several. They do not require a distributed workflow platform.

## 1. Is this worth doing?

Yes. The useful outcome is that a Bob task becomes an accountable delegation: “Who has this? What did they return? What do I need to decide?” Launching an agent is already easy. Losing the connection between the original intention, a particular execution, and its evidence is the expensive part.

The earlier Bob report describes substantial existing manual delegation and completion checking. Those measurements support the idea, but I have not independently remeasured the live vault and do not present their percentages as fresh findings. The source itself supports the opportunity: Bob has structured task blocks and guarded writers; SASE has beads, named task workers, host completion, artifact references, and attachment transport. The missing pieces are the contracts between them. [P1, P2; S1–S9]

This will disappoint if it becomes any of the following:

- A second backlog that must be groomed independently from Bob.
- A faster way to accumulate agent output that still requires opening several terminals to understand.
- An apparently reliable checkbox-to-process script whose failures silently repeat work.
- A tag language that asks the user to encode models, machines, queues, permission levels, and evidence policies.

The practical measure of success should be **minutes of human effort per accepted result**, with duplicate execution and lost authored text treated as integrity failures. Launch count is not a success measure.

External products support the distinction between ownership and delegation: Linear keeps a human assignee while assigning an agent as a delegate. Its session interface also provides a link to the agent’s execution surface. Borrow those interaction principles, not its infrastructure. [Linear’s agent model](https://linear.app/developers/agents), [agent session interaction](https://linear.app/developers/agent-interaction).

## 2. What I would retain and change from the previous research

Both earlier consolidated reports contain useful ideas: a companion note, a compact task chip, one vault writer, generic SASE admission, evidence before review, and human completion. Neither is an implementation specification I would approve unchanged. Their tradeoffs differ, and some guarantees outrun the interfaces they cite. These are my critiques, not claims about why the user rejected their associated plans.

| Earlier proposal | Assessment and adjustment |
| --- | --- |
| A single launcher plus `external_ref` deduplication makes crash recovery idempotent | It prevents some duplication, not repeated execution after an acknowledgement is lost or a worker becomes terminal. Keep the single authority; add a durable request-to-attempt receipt before unattended launch. |
| `bob:<note>.<block>` or a path plus generation is sufficient identity | Bob can rename block IDs on a move collision. Use a random request ID in a vault namespace; retain the Markdown locator as a changing address. Do not retrofit UUIDs onto every Bob task. |
| The bead ID is the agent identity | It is a useful display name. The current worker name is force-reusable. Persist the actual run/session identity too, and show the current worker supplied by the host after handoffs. |
| Re-add a consumed tag to run again | File restoration, undo, and sync can also reintroduce tags. Initial tags may request work; subsequent runs should be explicit `Retry` or `Run again` operations that create a durable command identity. |
| Start with raw `bead work --yes-to-all`, improve admission later | Use the ordinary human triage path for an early prototype. Do not advertise unattended reliability until request correlation reaches the actual spawn boundary. `--yes-to-all` also authorizes stale-owner cleanup; it is not a deduplication protocol. |
| Defer the result contract or evidence query until a later phase | The return path is the product. Include a minimal result contract, evidence read API, and local delivery in the first useful release. |
| Require any evidence reference, with a no-evidence escape | A source citation or unrelated old commit is not completion evidence. Require selected output evidence bound to the attempt; support an honest no-change outcome rather than an unqualified escape. |
| Default every delegation to xlarge planning | This is a useful optional profile, but it misses the request’s “simpler tasks” focus. Default to a bounded small task; offer a separate planning profile that uses existing plan approval. |
| Either no new repository or a SASE plugin repository | One connector repo is justified if it owns reconciliation and delivery. It is not justified merely to house a task-type YAML file. The recommended connector has real integration behavior while leaving both products’ domain rules in their existing homes. |
| Goals are not ready, so avoid them | Do not invent Bob-specific goals, but preserve the host’s existing goal binding. The accepted SASE decision now requires every LLM turn to be bound before spawn. A connector must not bypass the ordinary launch path. |

The prior SASE report correctly emphasized the external-reference scheme hazard, explicit dependency checks, and host-attested completion. These remain release prerequisites. The prior Bob report correctly emphasized that the vault should receive a readable stored projection and that model work must not be retried just because evidence delivery fails. [P1, P2]

## 3. Current ground truth, independently checked

The inspected revisions are pinned in the source index. I read source and documentation; I did not run agents, mutate the live vault, deploy plugins, or perform a production failure-injection experiment.

1. **The issue mirror is GitHub-specific.** `_issue_apply.py` requires the `github` task type, creates `small` tasks, sets an external ref, and commits under the bead-store lock. `issues.py` explicitly explains why mirrored tasks start `open`, never `ready`. Reuse its normalization boundaries, reconciliation patterns, budgets, and diagnostics—not its inventory pass. [S1]

2. **External identity already has useful core support, with an unsafe boundary around it.** `IssueWire` has `external_ref`; local validation rejects duplicates. On merging event streams, the reducer deterministically retains one materialized bead for a duplicated external ref. That convergence cannot undo two agents already launched against two formerly separate beads. Meanwhile, the GitHub mirror feeds arbitrary bead `external_ref` values to `normalize_external_ref`; that normalizer accepts arbitrary URL schemes and takes their final path component. Non-GitHub refs must be excluded before this normalization. [S2, S3]

3. **Task work is live-worker-aware, not a general permanent idempotency service.** `task_launch.py` locks submission and reuses an active launch proc. `cli_work_task.py` preserves live workers, but explicitly performs force-reuse cleanup and supports recovery from `in_progress`. `work_prompt.py` emits `%id(!<bead-id>, bead=<bead-id>)`. These are valuable existing mechanics; an acknowledged request still needs a durable correlation key that survives terminal workers. [S4]

4. **Ready tasks currently feed triage.** The triage tick handles gates, suppression, fingerprints, and launch liveness. The inspected task-work validation checks task type and status but does not establish the dependency-satisfied admission predicate that unattended work needs. A new auto path must validate blockers explicitly and share that predicate with other launch surfaces. [S5]

5. **Task types are extensible, but the desired policy is new.** The inspected Rust `TaskTypeSpecWire` includes fields, templates, size defaults, `agent_creatable`, and `triage.min_plus_ones`. It has no generic work-request, automatic dispatch, or result-policy contract. A new `bob` type can describe provenance; merely adding it cannot deliver the requested feature. [S6]

6. **Host completion is essential.** Finalizers can be required, cannot then be removed by prompt selection, and verify postconditions after the provider returns. The bead model also records structured completion failures after a close. Therefore neither an agent’s final sentence nor a closed bead alone establishes that a result is ready. Existing close/provenance and finalizer mechanisms should be extended, not bypassed. [S7]

7. **Bob tasks are structured outlines with one semantic authority.** The closed anatomy registry distinguishes requirements, wires, managed links, logs, drawers, and notes. An unknown new row becomes a note. A delegation wire needs a classifier entry and shared fixtures before being emitted. Requirements are met with their task; this integration must not tick them as progress. [S8; D1, D3]

8. **Bob’s current locator is not immutable identity.** Task moves repair links, dependency identities, and colliding block IDs. The move contract explicitly says replacements are atomic per file, not one atomic multi-file transaction, and documents partial-apply recovery. Any design promising a single atomic “task + companion note + journal” write needs an actual recovery protocol. [S9]

9. **Rendering can remain native and quiet.** Existing plugins have task-card view models, shared anatomy fixtures, and Live Preview/Reading-view marks. Add one integration to those surfaces; do not create a second Obsidian plugin framework or put network polling on every task row. [S10]

## 4. The experience to design first

### Request

A Task Card action **Delegate** opens a compact sheet only when a choice is necessary. It shows the task title, the resolved project, the work profile, and the destination visibility. If those defaults have already been configured for this note’s route, the command can submit immediately, with a brief undo affordance while queued.

Use **`#agent`** as the plain-Markdown convenience trigger for first delegation. It communicates intent better than `#sase`, and the earlier reports document historical topical use of `#sase`. I did not repeat that tag census. Reserve the capture spelling explicitly; do not assume current edge-tag or slash-tag grammar will accept it. A capture directive can be added after its parser and preview contract are designed; no recipe tag family is necessary for v1.

A standing setting authorizes automatic pickup on explicitly configured routes. After that setup, ordinary small tasks should not produce repeated confirmation dialogs. Unmapped tasks show **Choose project**, with the choice optionally remembered for that note. Never guess a code repository from a title or a loose filename prefix.

The source task and its requirements are the assignment. The UI can preview exactly what the worker will see. Existing note bullets may supply context, but complete unrelated notes, logs, backlinks, mail, and linked pages are not recursively swept into the prompt.

### Pickup

Within the source task, show one compact row. In the enhanced view:

```text
□ Fix the capture preview width                 bob-cli-k3 · Working
  ◇ Works at 80 columns
  ◇ Does not truncate the selected route
```

The label `bob-cli-k3` is the real host-provided worker name, not a fabricated friendly alias. Its tooltip exposes model, host, start time, and exact run link. A handoff changes the current worker truthfully; history preserves the first pickup. Before a worker actually starts, say **Queued**, even if a bead and reserved worker name already exist.

The underlying task has one ordinary Markdown link to a companion delegation note. The note’s stable identity carries the request; its title and frontmatter carry the current presentation. A plausible stored example is:

```markdown
- [/] #task Fix the capture preview width #agent ^preview-width
  - [[agents/request-7f21...|Agent · bob-cli-k3]]
  - [ ] Works at 80 columns
  - [ ] Does not truncate the selected route
```

The plugin decorates the wire into the task-row chip. Raw Markdown remains legible. The exact folder is configurable, and every generated note includes the vault’s required `parent` frontmatter. Persist task-note changes at meaningful transitions, not on heartbeats.

### Return

A successful return changes the same chip to **Review result**. Opening it shows the useful answer first:

```text
Capture preview now fits 80 columns
bob-cli-k3 · returned 14:32

Wrapped the route label without changing selection behavior.

Evidence      Diff · Preview image · Verification
Check         Open Capture, type a long route, resize to 80 columns.

[Complete task]   [Request changes]   [Keep open]
```

This is a design sketch, not a new modal theme. Use Bob’s existing type, spacing, keyboard behavior, and stroke glyphs. Keep the result card to an answer, selected evidence, caveats, and one check instruction. Full transcripts belong behind **Open in SASE**.

Images should be visible when they are the evidence. A screenshot of UI work or a short research conclusion is more useful than six generic artifact badges. On narrow screens, wrap the state to a second line; do not truncate the task to preserve a badge. Color supplements words. Respect reduced motion. Hover is never the only way to inspect a result.

### Attention and review

Use a small vocabulary, with detailed reasons behind the row:

| Visible state | Meaning and next action |
| --- | --- |
| Requested / Queued | Intent is recorded; waiting for admission, prerequisites, or capacity. Show the specific reason. |
| Working | An attributable live attempt exists. Open it if desired. |
| Needs you | A real SASE question or gate is waiting. Link to that gate in v1. |
| Finalizing | Model work ended; host completion has not established success. |
| Review result | The result contract and host completion succeeded, and required evidence is available here. |
| Needs attention | Failed work, ambiguous launch, changed assignment, or missing evidence. Offer the relevant repair action. |
| Stopped / Reviewed | Terminal execution or explicit human review, with history preserved. |

Freshness is separate from these states. **Working · last checked 40m ago** must not look live. Derive “last checked” from a shared connector health record so every task note need not be rewritten every minute. After the staleness threshold, surface attention; do not infer failure merely from silence.

Integrate returned results and questions into the existing review workflow. A healthy working delegation should not require a daily “still waiting” answer. This is an intentional proposed change to review attention, not a new task lane: suppress only healthy active delegated rows from routine pending review, and resurface them on return, question, failure, or stale observation. Give each surfaced result a durable attention token so refresh cannot repeatedly resurrect a dismissed notification. This needs a Bob decision and tests before changing the walk.

## 5. Clear ownership and one new repository

| Component | Owns | Does not own |
| --- | --- | --- |
| **bob-cli** | Parse/resolve tasks; prepare immutable assignments; persist delegation intent; guarded wire/note writes; task movement integration; result review actions | SASE process launch, agent policy, model selection internals |
| **bob-plugins** | Delegate action, task chip, result card, cached projections, native keyboard interactions | A second task parser or executor |
| **sase-core** | Generic request identity and transitions, admission predicates, result validation, typed errors and read contracts | Bob Markdown or Obsidian rendering |
| **sase** | Host launch/admission adapters, finalizers, completion observations, scheduler integration and public CLI/API | Vault editing |
| **NEW `bobs-org/bob-sase`** | Versioned Bob↔SASE adapter, route configuration, request reconciliation, result delivery, connector health and repair | A second queue/agent runner, task semantics, artifact blob store |
| **chezmoi configuration** | Enabled routes, selected authority host, standing policy and presentation preferences | Integration implementation |

Use an installable SASE plugin with one implementation of the connector and a mounted `sase bob` command. A standalone entry point may call the same implementation for diagnostics. The existing plugin system supports command mounts, task-type contributions, scheduler scripts, and declarative config. Installing the package alone must not enable automatic launch or activate required finalizers. [S6, S11; D6]

The connector earns a repository because it owns two versioned boundaries and a recoverable delivery loop. Keeping that behavior out of Bob avoids making its Rust task engine depend on SASE’s Python internals. Keeping it out of SASE core avoids making the generic execution system depend on this vault’s grammar. There is no need for a second new repository or a new Obsidian plugin repo.

Expose explicit JSON capabilities and schema versions. The connector should refuse incompatible write contracts with a readable diagnostic while continuing compatible read-only status. Contract tests use fake Bob/SASE endpoints and small real task fixtures. Cross-repo release ordering must be part of the change: core contract and bindings, SASE adapter/pin, Bob writer/read contract, connector, then plugin rendering. Feature activation waits for a capability handshake; it cannot be inferred from package installation.

## 6. The generic SASE feature: submit work once, reconcile it safely

### Separate task readiness from permission to execute

`ready` remains a bead lifecycle state. Automatic execution requires a **work request** attached to the bead, issued under trusted policy. Ordinary discovered bugs and GitHub mirrors continue through their existing triage behavior.

Proposed surfaces, illustrating the contract rather than prescribing final CLI spelling:

```text
sase bead work-request submit --input request.json --format json
sase bead work-request show <request-id> --format json
sase bead work-request cancel <request-id>
sase bead result submit <bead-id> --input result.json
sase bead result show <bead-id> --format json
```

`submit` supports both atomically creating a new bead with the request and attaching a request to an existing eligible bead. A trusted automation client can therefore create **or update** a bead to request work; it does not have to simulate a TaskTriage button or write `claimed` by hand. Type policy supplies eligibility/defaults, but changing a type setting must never retrospectively launch every old ready bead.

The generic request needs only a small set of facts:

```json
{
  "schema_version": 1,
  "request_id": "<opaque client UUID>",
  "source": {"kind": "bob", "namespace": "<vault-id>", "locator": "<display link>"},
  "project": "<stable project identity>",
  "bead_id": "<existing bead or absent for create>",
  "assignment_ref": "<immutable snapshot reference>",
  "assignment_digest": "<digest>",
  "profile": "small-change"
}
```

The authenticated host supplies authorization and effective policy; a JSON string saying `human_origin: true` is not authority. Snapshot publication visibility, result requirements, and scope limits come from trusted route/profile configuration. Agents may attach results or request a permitted continuation; they cannot grant themselves auto-launch permission.

For a new imported bead, `external_ref` can be `bob:<vault-id>/<request-id>`. Fix the scheme boundaries first. The exact grammar should be core-owned and opaque to the GitHub mirror. The unique external-ref index protects bead creation; request receipts independently protect execution.

### Required invariants

1. A request ID plus identical immutable payload returns the same receipt, including after completion. Reusing that ID with a different payload returns a conflict.
2. The accepted request records one bead and one current attempt. A new attempt requires an explicit retry or a host-authorized continuation transition.
3. Reserve/correlate an attempt before process spawn. Carry the request and attempt IDs through the existing launch system to its durable records.
4. An ambiguous spawn result is **unknown**, not “probably failed.” Reconcile the existing reservation/process identity. If absence cannot be established, hold for repair rather than spawning again.
5. A late observation from an older attempt can add history but cannot overwrite the current attempt or its result.
6. A completed, canceled, or withdrawn request does not become runnable because the bead is reopened, the tag reappears, the scheduler restarts, or a newer policy is enabled.
7. Evidence delivery retries never invoke launch or model retry.

These are an extension of existing bead/launch records, not a second orchestration service. Persist request mutations in the bead domain; derive the dispatch outbox from pending requests or commit a small outbox record with that mutation. Reuse the existing launch-admission journal where possible. The first engineering spike should establish exactly which receipt/correlation plumbing it already offers; do not implement another journal without inspecting that path.

A local transaction cannot atomically include an OS process spawn and a remote vault write. The useful guarantee is repeatable requests and effects, with ambiguity visible. The transactional-outbox pattern explains the lost-notification problem and the need for idempotent consumers; it does not make arbitrary external side effects exactly once. [AWS’s transactional outbox guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html).

### One admission decision

Extend the existing triage/admission reconciliation to choose between **manual triage**, **admit**, and **hold with a reason**. Reuse the ordinary task worker, workspace leases, naming, goal binding, model routing, and completion machinery. Do not use freeform job launches as a parallel bead runner.

Admission checks request authorization, current bead state, dependencies, source revision eligibility, enabled project/profile, existing attempts, and available capacity. Bob prerequisites must be satisfied by Bob’s completion semantics; a SASE result arriving is not enough to satisfy them. SASE bead dependencies also apply. Canceled or superseded prerequisites should follow an explicit dependency policy rather than being assumed successful because they are closed.

Start with one designated launch authority and two concurrent requests. Add a modest unreviewed-result cap, for example five, as a configurable pilot default. These numbers are starting choices, not measurements. Use existing SASE usage/capacity controls instead of duplicating a token accounting system in Bob. Manual triage remains available for work outside automatic policy; a temporary capacity hold should not create another approval gate.

Changing the authority host is an explicit operational transfer: stop the old authority, preserve/import its receipts, and only then enable the new one. A local file lock and a synced hostname setting are not active/active coordination. Automatic multi-host failover is outside v1.

## 7. Bob-side identity, snapshots, and mutation rules

### Request IDs, not a global task migration

Mint a random request UUID when a first delegation is prepared. Store it in a companion note and its machine-readable identity; connect the task through the recognized wire. Persist a vault namespace once in configuration. A task locator remains a user-facing address and can change.

Only delegated tasks need this identity. Bob’s move/archive/restore operations must preserve and repair the wire using their existing structural machinery. Copying a task with an existing delegation wire creates an identity ambiguity: show **Copied delegation—choose which task owns it**, and do not write results to both. No text similarity heuristic chooses the owner.

`Retry` keeps the same assignment/request and creates a new attempt after the previous attempt is terminal or explicitly resolved. `Request changes` / `Run again` creates a new request and bead linked to its predecessor, with a fresh assignment snapshot. The user sees history in one place; there is at most one active wire on the task. Old results remain linked from the current companion note instead of accumulating a row per attempt.

A retained `#agent` is a standing marker for a task already delegated, not a level-triggered command to run forever. Reintroducing it on an already known delegation does not create another request. Raw Markdown users can make an explicit new request through the CLI or capture surface. This is a deliberate adjustment from the previous re-tag-to-rerun design.

### What is frozen

Snapshot the selected task’s title, its own requirements and relevant authored notes, the resolved route/profile, and selected explicit context links. Nested independent `#task` children remain separate work, unless the user deliberately includes them. Exclude generated status, wires, logs, prior result bodies, and volatile dates from the assignment digest.

Pass the snapshot as data fetched through a reference, not text concatenated into the macro language. A task containing `%...`, `#...`, shell substitutions, or `---` must not change launch directives. Context selection never recursively expands every linked note. Agents may read additional authorized project context through normal tools; the initial task snapshot stays the record of what was requested.

A task edited while queued shows **Request changed** and holds until the user updates the request or explicitly keeps the frozen assignment. A task edited while running leaves that assignment intact; its result is marked **For an earlier version**. It can still be useful, but it is not silently treated as satisfying the edited requirements. Mechanical moves and generated projection changes do not count as assignment changes.

### Recording and delivery are recoverable operations

For raw tags, debounce the specific task assignment, not the entire note. A settle window reduces half-written requests but is not proof of human authorship. Explicit capture/Delegate submissions need no typing debounce. On initial enablement, inventory existing tags and require an explicit adoption selection; mtime or an `enabled_since` timestamp cannot reliably establish when a restored tag was authored.

Bob prepares a persistent operation record and request ID, writes the companion/request data, attaches the wire with a preimage check, then marks the request exportable. Recovery repairs the exact operation; an orphan companion note is not exportable work. The connector never submits before Bob reports the request committed. This acknowledges Bob’s documented per-file atomicity rather than claiming a multi-file transaction already exists. [S9]

All task mutations use Bob’s writer, structural classifier, sync lock, read-set validation, and partial-apply handling. The connector provides typed desired changes and expected revision, never arbitrary replacement Markdown. Active-editor races must be tested on the real Obsidian surfaces, not dismissed because a CLI lock exists. Obsidian recommends `Vault.process()` and checking the current preimage for asynchronous edits; that is useful local guidance, not a cross-host lock. [Obsidian Vault API](https://docs.obsidian.md/Plugins/Vault).

A successful delegate gesture may raise an eligible task to existing Pending `[/]`, matching the accepted intent that WIP holds swarm work. This is a **new managed raise** and needs an explicit Bob decision. Do it once, when the request is accepted, rather than on return; never lower lanes or manufacture Pomodoros. Derived Blocked still wins. A returned result changes attention and presentation, not the checkbox. [D2]

## 8. Evidence is an output contract

The agent authors a small result envelope attached to its bead:

- Request and attempt identity, supplied by the host context.
- Outcome: `completed`, `no_change`, `partial`, or `blocked`.
- A concise answer or change summary.
- Selected evidence refs with titles and purpose.
- Verification performed, its result, and known limitations.
- One concrete “how to check” instruction when applicable.
- Optional claims against the frozen requirements, with stable snapshot-local keys.

These are result outcomes, **not new global bead resolutions**. Completed/no-change can close as done after satisfying policy. Partial/blocked can end the automatic request while leaving the work bead open for a decision. A question gate is an ongoing handoff, not a final blocked result. Canceled and superseded work retain their existing resolution semantics.

Evidence uses the existing artifact, attachment, tool-run, and stitch machinery. Do not create a parallel blob store. Source refs and output refs have different roles; a bead’s arbitrary preexisting `refs` list is not sufficient. A research report can be the deliverable. A code change normally needs the actual patch/commit plus relevant verification. UI work should include visual evidence when the change can be assessed visually. A no-change result should cite a reproduction, inspection, or verification record explaining why no change was needed. No requirement forces invented tests or irrelevant screenshots.

Separate agent-authored claims from host facts. The host knows the attempt identity, actual commits, tool exit states, artifact digests, and completion result. It does not know that a screenshot proves every acceptance criterion, or that green tests prove the user’s full intention. The UI must preserve that distinction.

Enforcement has two parts:

1. Generic core validation prevents a required successful close from omitting the structured result. Validate all completion entry points, including delegated-parent completion; a CLI-only check is insufficient.
2. The host’s required completion policy validates the authored result, obtains actual post-finalization references, and emits a reviewable result only after the complete finalizer set succeeds. A prompt cannot remove this requirement. If close precedes a later finalizer failure, surface finalizing/failed completion, never reviewable success. [S7]

The exact ordering with the commit provider is an implementation gate: agents cannot be required to predict a commit SHA that the host creates later. Permit the host to fill commit/stitch evidence after commit, and publish only once all required completion has settled. This belongs in SASE’s completion contract; an ad-hoc connector callback cannot establish it.

Return a versioned result read model that includes original request, actual attempt, structured result, host completion, and evidence availability. Reuse the bead page’s association logic, but prefer recorded relationships over prefix matching on agent names. Consumers should not scrape Markdown pages or rely on private on-disk JSON layouts. [S12]

### Delivery and review are distinct

The connector projects the result into a Bob-owned companion note and copies selected supported evidence into a local vault attachment area through Bob’s writer. Small Markdown/image outputs should work on the Mac and mobile after normal vault sync; SASE-local absolute paths are not useful delivery links. Large/private/unavailable outputs get an explicit availability label and an open/download action.

Three independent facts must remain visible:

- **Result recorded** in SASE.
- **Required evidence available** on this client.
- **Reviewed** by the user.

If a result exists but required bytes have not arrived, show **Result recorded · evidence syncing**. Retry that delivery only. Mark delivery with a result ID, digest, and projection revision so duplicate or out-of-order writes are harmless. Keep authored notes outside generated regions. Deleting a projection can be repaired; detaching a delegation is an explicit tombstoned action, so the connector cannot resurrect it during reconciliation.

Human review is also recorded. `Complete task` invokes Bob’s ordinary close flow, including its requirement handling, then records acceptance of that exact result. `Keep open` marks the result seen without claiming it satisfies the task. `Request changes` creates a new explicit request with selected feedback. A user who completed the task before the result arrived did not thereby accept that later result; store it as late history.

A public bead store is a real data boundary. Route preview and standing policy must account for both the request and results. Default to private handling until a route explicitly permits publication. Do not copy private task prose, mail links, or personal note paths into public bead titles/descriptions and then assume private attachments solve the leak. This need not create a prompt on every task: an approved route can carry the policy once.

## 9. Failure behavior worth specifying before implementation

| Event | Required behavior |
| --- | --- |
| Same request delivered repeatedly, including after completion | Same bead and receipt; no new execution. |
| Crash after local request preparation, before wire | Repair or discard the incomplete local operation; do not export it. |
| Crash after SASE accepts, before Bob saves the receipt | Resubmit the same request ID and recover the receipt. |
| Crash after process starts, before acknowledgement | Query the existing attempt; hold if ambiguous; never blindly replay `bead work`. |
| Two clones independently create a bead for the same external ref | Store convergence may select one; dispatch authority must already have prevented two executions. Test both layers. |
| User moves or archives the task | Follow preserved request identity and repaired locator; keep evidence history. |
| User copies the task including the wire | Hold publication to an owner until ambiguity is resolved. |
| User removes `#agent` before admission | Withdraw the queued request after observing a valid source revision; a launch that already crossed admission is handled as running work. |
| User removes the tag while working | Stop future automatic admission; show the existing worker truthfully. Stopping the worker is an explicit action. |
| User closes/cancels the task while queued | Cancel admission and close the unstarted work as canceled, not as evidence of success. |
| User closes while work is running | Record the task closure; offer/request host-owned stop where supported; preserve already produced work and late evidence. Never overwrite the human close. |
| Agent asks a question or hands work to a successor | Preserve the request; show the real gate/current worker; do not interpret the first provider turn ending as completion. |
| Old attempt reports after retry | Attach to old history; do not regress the current attempt. |
| Host completion fails after bead close | Needs attention; no successful return badge. |
| Artifact upload or vault write fails | Delivery pending; model does not run again. |
| Companion note is stale because a host is offline | Last-observed state plus staleness; surface attention after threshold. |
| Assignment changes | Hold queued work; identify running/returned work as using the older snapshot. |
| Required capability/schema disappears | Refuse writes with a repair instruction; preserve readable history. |
| A new auto policy is enabled over old ready beads | No automatic backfill without explicit requests. |

The no-duplicate promise is scoped to the trusted authority and recorded requests. It is not a security sandbox against an agent running arbitrary code as the same OS user. `agent_creatable: false`, origin metadata, and environment detection are useful policy guardrails; they cannot prove that every line in a writable vault was authored by a human. Imported content and generated result projections must not accidentally enter the request parser.

## 10. Scope: ambitious where it removes daily friction

**Include in the first usable release:** one-click Delegate; first-request `#agent` support on configured routes; deterministic routing; immutable assignment; durable request/attempt correlation; two useful work profiles (bounded changes and research); actual worker identity; required result evidence; local result note and selected attachment delivery; Review/Request changes/Keep open; visible hold/failure states; pause and doctor commands; integration with existing review attention.

A planning profile can use the normal plan gate without making planning the default. Scheduled or dependency-blocked requests can remain queued and become eligible when Bob’s own prerequisites are truly satisfied. These are useful extensions of current semantics, not a second dependency engine.

**Add after the loop is proven:** inline gate answers through supported SASE APIs; richer visual evidence previews; selected research results promoted to Bob references; explicit batch delegation with one preview; performance-driven incremental scans; additional execution hosts behind the same authority.

**Do not build now:** an autonomous backlog selector; a general external tracker framework; a new event bus; multi-host active/active launch; a second goals system; default swarms for small tasks; model-inferred repository routing; a new task lane; full transcript mirroring; automatic task completion from bead close; dependency completion from unreviewed results; recurring-task execution without per-occurrence identity; bidirectional prose synchronization.

Scanning a task inventory is acceptable implementation work. Mirroring the entire inventory into beads is not. One bounded scan per tick plus a fast explicit submission path is enough until profiling proves otherwise. Do not postpone the entire feature for a delta-query API.

## 11. How to implement and decide whether to keep it

### A. Settle three contracts with a small executable spike

Use fixtures, not live tasks, to verify:

1. A random client request ID can be carried through existing SASE admission to a persisted attempt and recovered after a deliberately lost acknowledgement.
2. Bob can attach/move/restore a delegation wire and publish a result while preserving authored bytes, including an active editor and a partial multi-file write.
3. A required result can be validated across host commit/finalization, and a reader can distinguish finalization success from a closed bead.

Also prove that a `bob:` external ref is invisible to GitHub mirroring. These answer whether the implementation can be small. Stop and repair the contract if any fail; do not patch the connector around undocumented private state.

### B. Deliver one vertical slice

One configured route, one worker, one request, one screenshot or report, one review. The first slice may still use normal manual triage. It must already preserve request identity and deliver evidence; otherwise it tests the easiest half of the problem.

Core/bindings supply request and result rules; SASE supplies host plumbing; Bob supplies intent/projection mutations; the connector joins the APIs; the existing plugins render the result. Ship compatible capabilities before turning on unattended admission. Any feature-flag work must follow the SASE project’s actual flag workflow rather than inventing a permanent beta switch.

### C. Enable bounded auto-launch and test the hard cases

Use deterministic fault injection at the acceptance, reservation, spawn acknowledgement, finalizer, and projection boundaries. Verify repeated submissions after a terminal attempt, not just while the worker is live. Add task move/collision, duplicate wire, source edit, stale result, cancellation, dependency, schema mismatch, and private/public projection fixtures.

UI acceptance should include Live Preview, Reading view, task query results, narrow width, light/dark themes, keyboard-only use, plugin-off Markdown, and offline/stale state. No child row may migrate into Notes under tidy; no remote completion may tick Bob requirements; no per-row network process may run.

### D. Pilot on approximately 20 real delegations

Cover both research and a small code/UI change. Record:

- Delegate-to-visible-queued and pickup-to-visible-name latency.
- Whether the user can identify the worker and open useful evidence from the task alone.
- Time spent reviewing and requesting changes.
- First-return acceptance, unread-result backlog, and unnecessary escalation to planning.
- Duplicate execution, wrong-owner write, lost text, missing evidence, and stale success labels.

Candidate targets: the local action displays Requested immediately; the authority records pickup within one healthy polling cycle plus sync; ordinary healthy delivery reaches other devices within their configured sync cycle. Measure those times instead of promising sub-second remote state over Git sync. Integrity failures have a target of zero and require investigation individually.

If review is still slower than the current manual approach, improve assignment quality and the result card before increasing throughput. If typical tasks repeatedly become plans, narrow the automatic profile; keep the optional planning route for work that benefits from it.

## 12. Explicit requirement adjustments

1. **`#sase` → `#agent` plus Delegate.** A tag is a convenience surface, not the durable executable command. Current-tag migration and capture grammar are explicit work.
2. **Bead-ready → explicit work request under policy.** This still supports generic create/update-triggered launch without changing the meaning of every existing ready bead.
3. **“Which agent?” → name plus real execution identity.** Names are visible; attempt/session IDs are retained for reliable history and handoffs.
4. **“Some evidence” → a small, host-validated result contract.** Required output evidence is selected, attempt-bound, and actually deliverable.
5. **Bead completion → reviewable return, not Bob completion.** Human review closes the task and accepts a specific result.
6. **No new task status.** One explicit Pending raise is proposed at delegation, alongside a deliberate change to review attention. Both need accepted Bob decisions before implementation.
7. **One new repository.** `bobs-org/bob-sase` owns connector behavior; generic execution and Bob semantics stay in their existing repositories.
8. **One launch authority, but durable receipts immediately.** Multi-host failover is deferred; crash correctness is not.
9. **No re-tag retry ambiguity.** Retry and Run again are explicit commands. Restoring an old task cannot silently repeat its work.
10. **Evidence and visual review ship with the loop.** They are not a polish phase after automatic agents already run.

## Sources and constraints

### Earlier reports, read through `sase artifact read`

- **[P1]** SASE research sidecar: `research:202612/bob_sase_delegation_design/bob_sase_delegation_design.md`.
- **[P2]** Bob CLI research sidecar: `research:202612/bob_task_agent_delegation/bob_task_agent_delegation.md`.

These are the user-specified historical consolidated reports. Their references to earlier swarm members are historical inputs, not consultations with the current swarm. I did not open the underlying peer reports. Quantitative vault observations in them remain attributed prior evidence.

### Source revisions inspected

- SASE: `1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830`.
- sase-core: `3fcd576d58abe77a032f2f403ef7b136dae8dd9e`.
- bob-cli: `1e287d8fc9514125b787b85603621ed9ace500de`.
- bob-plugins: `ce97dbf9cb11e96001da2c751dd6f6fe70c79053`.

Pinned links below identify the inspected local source; they were not used to bypass repository-open/audited-read rules.

| ID | Checkable source |
| --- | --- |
| S1 | SASE [`external_mirror/issues.py`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/src/sase/external_mirror/issues.py), [`_issue_apply.py`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/src/sase/external_mirror/_issue_apply.py) |
| S2 | Core [`bead/wire.rs`](https://github.com/sase-org/sase-core/blob/3fcd576d58abe77a032f2f403ef7b136dae8dd9e/crates/sase_core/src/bead/wire.rs), [`events/reduction.rs`](https://github.com/sase-org/sase-core/blob/3fcd576d58abe77a032f2f403ef7b136dae8dd9e/crates/sase_core/src/bead/events/reduction.rs) |
| S3 | SASE [`bug_links.py`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/src/sase/bug_links.py), [`_issue_planning.py`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/src/sase/external_mirror/_issue_planning.py) |
| S4 | SASE [`task_launch.py`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/src/sase/bead/task_launch.py), [`cli_work_task.py`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/src/sase/bead/cli_work_task.py), [`work_prompt.py`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/src/sase/bead/work_prompt.py) |
| S5 | SASE [`_bead_task_triage_tick.py`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/src/sase/scripts/_bead_task_triage_tick.py) and S4 |
| S6 | Core [`task_type/spec.rs`](https://github.com/sase-org/sase-core/blob/3fcd576d58abe77a032f2f403ef7b136dae8dd9e/crates/sase_core/src/task_type/spec.rs); SASE [`plugin-api.md`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/docs/contribute/plugin-api.md) |
| S7 | SASE [`finalizers.md`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/docs/reference/config/finalizers.md); core [`mutation/close_remove.rs`](https://github.com/sase-org/sase-core/blob/3fcd576d58abe77a032f2f403ef7b136dae8dd9e/crates/sase_core/src/bead/mutation/close_remove.rs), S2 completion-failure wire |
| S8 | Bob [`task_block_layout.rs`](https://github.com/bobs-org/bob-cli/blob/1e287d8fc9514125b787b85603621ed9ace500de/src/native/task_block_layout.rs), [`task-anatomy.md`](https://github.com/bobs-org/bob-cli/blob/1e287d8fc9514125b787b85603621ed9ace500de/docs/task-anatomy.md); D1 |
| S9 | Bob [`task-move.md`](https://github.com/bobs-org/bob-cli/blob/1e287d8fc9514125b787b85603621ed9ace500de/docs/task-move.md), [`note_tasks.rs`](https://github.com/bobs-org/bob-cli/blob/1e287d8fc9514125b787b85603621ed9ace500de/src/native/note_tasks.rs) |
| S10 | Bob plugins [`330-task-card-view.js`](https://github.com/bobs-org/bob-plugins/blob/ce97dbf9cb11e96001da2c751dd6f6fe70c79053/plugins/bob-navigation-hotkeys/src/330-task-card-view.js); `plugins/bob-ledger-tools/src/264-plugin-task-anatomy-{model,marks}.js` and shared `task_anatomy/vectors.json` |
| S11 | SASE [`plugin-api.md`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/docs/contribute/plugin-api.md), [`artifact-references.md`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/docs/reference/artifact-references.md) |
| S12 | SASE [`associations/_lineage.py`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/src/sase/bead_pages/associations/_lineage.py), [`associations/_artifacts.py`](https://github.com/sase-org/sase/blob/1917d5d6447cdeb4aa27ddceb2c6ae78e46eb830/src/sase/bead_pages/associations/_artifacts.py) |

### Governing decisions read through `sase memory read`

- **D1:** Bob `decisions:task-block-anatomy` — classifier authority, closed roles, six writer zones, native Markdown fallback.
- **D2:** Bob `decisions:task-lanes-are-sticky` — existing Pending home for delegated work; no invented waiting status. This does not itself authorize a new managed raise.
- **D3:** Bob `decisions:task-reqs-are-met-with-their-task` — requirement checkboxes are not agent progress checklists.
- **D4:** Bob `decisions:mac-capture-is-a-thin-client` — one grammar/mutation authority, versioned client contracts.
- **D5:** SASE `decisions:rust-core-required` — shared domain rules belong in Rust.
- **D6:** SASE `decisions:plugin-commands` — plugin command mount and ownership boundary.
- **D7:** SASE `decisions:host-owned-completion`, `decisions:handoffs-end-through-host-completion` — host completion precedes adoption/return.
- **D8:** SASE `decisions:goals-host-binds` — preserve normal host goal binding for all launches.

Also read the Bob and SASE decision rosters, artifact/bead reference memory, and Obsidian operational memory. No memory files were changed. Review-attention, trigger, identity, and lane changes above are proposals requiring the normal decision process during implementation, not claims that existing decisions already cover them.

## Recommended solution

Build **`bobs-org/bob-sase` as a thin, recoverable connector**, with Bob-owned task intent and result presentation, and SASE-owned request admission, attempts, evidence, and completion. Keep the everyday interaction simple: **Delegate → named worker → reviewable result → Complete or Request changes**.

Use `#agent` for initial convenience, one request ID per immutable assignment, actual attempt identity beneath the friendly worker name, and one companion note with useful local evidence. Make generic work requests and result validation first-release SASE capabilities. Preserve human task ownership and existing Bob lanes; change review attention deliberately so active agents stop generating manual waiting work.

Do not trade away crash recovery or evidence delivery to make the first implementation look small. Trade away active/active hosts, autonomous backlog selection, extra syntax, and general-purpose frameworks instead. That is the smallest design I would expect to remain intuitive, reliable, and pleasant after hundreds of delegations.
