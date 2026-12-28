# Put the report beside the Bob task that cites it

[Bob dispatch bridge](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_section.py) · 2026-12 · Design proposal · Independent study

**Pilot the shortcut.** When a task cites
a reading task, show the exact edition the reader had, directly under the
existing Linked Tasks row. Give the worker one optional, audited way to open it.
If we cannot establish that connection safely, keep today's row unchanged.

The expensive mistake is a plausible wrong answer. A report called *Cache
invalidation* in the worker's own project might describe a completely different
cache. A second mistake is treating the report produced **by** this task as
material the task originally asked the worker to consult. Both mistakes can
survive perfect filename matching.

## What the worker sees

Suppose a task for a desktop app cites a reading task about a study published by
the Atlas project. This is a synthetic example of the existing section with two
extra lines and a single hint.

```text
Linked Tasks

Other tasks, for context. They are not part of this one.

this task — builds on → “Where the cache goes stale”
  done
  Report · Atlas · 202611/cache_age/cache_age.md
    file:explicit:0123456789abcdef01234567

this task — depends on → “Collect another trace”
  ready · bead:app-42

Optional reading · Use sase artifact read with the file ID and your reason.
```

The title answers *why*, the project and relative path answer *where*, and the
ID answers *which version*. Keep the ID intact on a line of its own. Wrap paths
at slashes in narrow views. Leave the project name in plain text and keep the
same reading order in monochrome. In a rich view, use the existing subdued
metadata style and make the ID the copy target. The ordinary row still carries
its lane, task bead or task-copy filename.

For this example the worker could independently choose to run
`sase artifact read file:explicit:0123456789abcdef01234567 "Check cache-age assumptions"`.
The actual task data should contain no runnable command assembled from note
text. Put trusted usage guidance in the bridge's fixed worker wording. The
quoted block gets just the facts and, if useful, the short explanatory hint.
A worker may skip the study. Nothing about the report creates work, settles a
dependency, or establishes that anyone read it.

Show the extra lines only for verified matches. If two tasks share a snapshot,
label the first `Report 1` and the second `Same report as 1`. Allocate these
numbers only when necessary, in first appearance order. Omit the hint when
there is no report to show. A hidden report should look the same as no report.

## What I would change in the brief

| Decision | Boundary and reason |
| --- | --- |
| “References” means one outgoing task link | Include Bob-resolved title and task-body links, authored Links and Depends On. Exclude generated Linked From and Blocks, self, indirect links, whole notes, bare PDFs, prose guesses and code examples. A follow-up or chapter qualifies only if Bob identifies that exact task as the reading task. |
| “Known” means a proven edition | Require an exact source match, an authorized research sidecar and an available explicit Markdown snapshot. This deliberately misses some historical reports and unregistered Git-only files. A false match would silently change the worker's context. |
| “Any project” means any enabled, authorized owner | Look across projects represented in the host's inventory and artifact index. Never favor the task's project to break a tie. A snapshot on another machine is a real coverage gap. |
| “Automatically” starts at new draft, claim and redo | Take a snapshot for each generation. No historical rewrites, mandatory reading, report copying, global crawler, extra vault edits or automatic mid-run reminders. Measure late arrivals before extending the window. |
| A link means a real bead reference plus an explanation | Use the bead's native `refs` for discovery and the existing quoted task row for meaning. Keep the report out of returns, evidence, the task's instructions, and the output-report verifier. |

## The evidence that changes the design

### 1. A backlink can be an output

[Obsidian's block-link syntax](https://obsidian.md/help/links) distinguishes a
note, its block and the displayed alias. Bob already resolves these distinctions.
[Request targets](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/src/native/agents/requests/targets.rs#L195-L286)
distinguish task, note, missing and ambiguous targets. Managed relations carry
origin and direction. [The capture integration](https://github.com/bbugyi200/dotfiles/blob/d06a8c2c48110e388b68dac876a47890e12fcf3c/home/bin/executable_bob_research_capture#L164-L235)
can pass the requesting task to Bob when it creates a reading task. Bob
[links the reading task back to the requester](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/docs/highlights-create.md#L108-L134).
The requester then gets a generated mirror. Treating that mirror as an input
can feed the task's own result back to its next worker.

There is a subtler failure. I passed synthetic requests through the bridge's
[actual link reducer](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L176-L247).
A labelled incoming relation and an outgoing title mention of the same target
produce **one incoming row**, exactly as an incoming-only request does.
Filtering the winning rows by direction loses genuine citations.

| Inputs for one target | Current winning row | Offer a report? |
| --- | --- | --- |
| Generated inbound relation | Incoming | No |
| Same relation plus title mention | Incoming | Yes |
| Two outgoing mentions and one outgoing dependency | Dependency | Yes, once |

Set `has_outgoing_reference` for a resolved locator if any occurrence
qualifies, before selecting a winning label. Preserve the existing strongest
label, direction, order, deduplication and cap. Intersect that bit with the
tasks that actually survive the [finder's exposure checks](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L303-L459)
and have a safe row. This also avoids using a displayed alias as identity.

### 2. The best key is already in the source record

[Bob's library](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/src/native/ref_library/mod.rs#L711-L842) has both the
selected reading task and an optional `research_ref`. The latter is a path
derived from frontmatter. A [capture regression test](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/tests/cli/highlights/create.rs#L1950-L2031)
explicitly expects ordinary Markdown capture to omit that marker. A read-only
aggregate check found that marker on fewer than 1% of pages under the
reference folder. Many pages there are unrelated to reports. The capture test
explains why relying solely on that marker would miss normal reports.

Use the equality **(resolved residence path, block ID) = (selected task path,
block ID)**. This handles older in-note trackers, moved tasks, archived readings
and project-task readers when the index selects them. [Selection](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/src/native/ref_tasks/select.rs#L72-L206)
can refuse multiple open claimants or select a particular closed one. Require
one exact reverse match and reject pending, held, ambiguous or incomplete
records. An older reading stays an older reading. Never follow the family to
the newest version. A renamed note can change its marker ID without changing
the reading task's block ID.

[Bob preserves the render input](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/src/native/highlights_ref/source_store.rs#L40-L81)
with a full SHA-256 and byte count. A newer Markdown capture can also preserve
[the Git remote, relative path and HEAD](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/src/native/highlights_ref/local_links.rs#L1327-L1338).
A remote may be missing. HEAD alone cannot establish that a working file was
committed. Preserve the distinction between content and location. A producer
byline is weaker still, since the capture script can credit a lead for a
linker's publication.

**Feasibility check.** I compared explicit Markdown metadata for October and
November 2026 with saved-source pointer prefixes returned by read-only Bob
queries. I included month-root and matching topic-folder reports, filtering
out double-underscore drafts and common companions. **254 of 319** candidate
snapshots (80%) shared a 12-hex digest prefix with at least one Bob pointer.
The overlap spanned six projects. Of all candidates, 69 were month-root files.
Seven project/path pairs had multiple snapshots. Each candidate had a distinct
digest prefix in that sample.

This measures candidate overlap in one index. It does not measure true matches,
how often a dispatched task needs a report, coverage on other machines or
permission to publish. No report body was needed for that probe. The pointer
prefix only estimates feasibility. It must never authorize a link.

### 3. Discovery and reading have different semantics

I exercised the SASE CLI reference resolver against two temporary synthetic
project roots, one shared index and a second absent index. The same relative
path had different contents in each project.

| Probe | Observed result |
| --- | --- |
| Resolve the unqualified document from the consuming project | `exact` for the consuming project's unrelated file |
| Move that local file to a different month | `drifted` to that same unrelated file |
| Resolve the foreign explicit ID from either project with the shared index | `exact` for the same intended snapshot |
| Resolve that ID against an absent index | `missing` |
| Delete the snapshot while retaining its index row | `exact` still returned the recorded path |

I tested resolution in isolation. I did not dispatch a real task. A metadata
check on a historical foreign ID also resolved from the consuming project.
[Document roots](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/artifact_ref_context.py#L74-L166) are project-scoped.
[File resolution](https://github.com/sase-org/sase-core/blob/1b483da5d7955f3479cf8abeb241b94d7bbeda0a/crates/sase_core/src/artifact_ref/mod.rs#L880-L940)
consults an index by ID. An explicit ID is distinct from the content digest.
Check availability separately from resolution status.

[Evidence resolution](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/sdd/_evidence_resolution_targets.py#L18-L80)
does something else again. It favors a local path hit, searches elsewhere only
after a confirmed miss, and can return an unverified URL. Its
[Git check](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/sdd/evidence_resolution_documents.py#L80-L175)
can fetch and verifies path existence at a tip. It does not promise the edition
the reader saw. The [audited reader](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/artifact_cli/references.py#L83-L132) uses
the caller's context and has no equivalent project selector.
A pinned web URL helps a human. Only an audited read produces the
[read and consumption records](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/artifact_cli/read.py#L96-L141).

The strongest alternative is a portable, project-scoped audited read of a
specific published revision. That would also serve unregistered reports and
workers without the originating index. It requires an owner-aware identity
through resolution, authorization, audit and graph publication, plus an exact
version check that rules out drift. Pursue it if the trial shows a substantial
portable-read gap. A new document spelling in a prompt cannot provide that
behavior on its own.

## Implementation boundaries

### Bob owns the reading-task join

Add an optional, read-only batch projection to Bob's reference library.
One possible internal JSON contract is `bob ref sources -f json` with request
rows on stdin. This is a proposal. Leave existing request envelopes, their
digests, and ordinary reference listings alone.

- Send only already eligible linked task locators and their observed task
  digests. Keep the original order and a correlation index. Reject excess
  input. Recheck the task at the same location. A changed task yields no hint.
- Use one [read-only index](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/src/native/ref_library/mod.rs#L174-L264) for
  the batch. Build a multimap by the selected task tuple. The existing
  [reverse helper](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/src/native/ref_tasks/walk.rs#L326-L343) returns the first
  path and line match. That alone cannot establish uniqueness or cover all
  legacy rows. Never infer a ref by removing a prefix from its block ID.
- For each unique match, use the [guarded source reader](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/src/native/ref_library/store.rs#L10-L45)
  and [digest validation](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/src/native/highlights_ref/source_store.rs#L750-L875).
  Check containment including symlinks, object size and catalog consistency.
  Bob can verify its saved source internally. Return **only metadata**.
  Avoid [the existing code export](https://github.com/bobs-org/bob-cli/blob/f46f69ceb355f627e9c417cb6c56e33c4bfcd9a5/src/native/ref_library/code.rs#L98-L125)
  as transport because it includes source text.
- Return a versioned envelope with a row per input. A hit needs the input
  index, full digest and length, optional credential-free repository identity
  and relative path, optional revision and an optional normalized legacy path.
  All other results carry a closed reason code. No local origin, title, URL
  credentials, source pointer, source text, highlights or other tasks. A
  caller that cannot parse an answer drops the affected enrichment.

A conservative first cut may require a valid catalog. If a source was attached
later or lacks repository metadata, its full digest can still locate a
candidate. Make the host prove that candidate's origin. Do not add a second
editable project field to the vault or bulk rewrite past captures.

### SASE owns the snapshot and the proof

Use one host query over [explicit indexed Markdown](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/core/artifact_file_query_facade.py#L38-L93)
when the batch contains a usable digest. Narrow to report labels, disable the
default listing limit, and group by full digest and length. Use
[registration metadata](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/core/artifact_file_explicit.py#L72-L126)
for IDs, owners and paths. Use the enabled project directory and
[repository inventory](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/sase_client.py#L259-L282) to
identify actual research sidecars. Retain canonical project keys internally
and use display names in the row.

1. Reject mismatching bytes, unknown owners, malformed IDs and unsupported
   kinds. Parse and round-trip IDs with SASE. Accept only clean canonical
   paths such as `202611/cache_age.md` and `202611/cache_age/cache_age.md`.
   Enforce the [publication exclusions](https://github.com/sase-org/sase-research-artifacts/blob/53857e6330bdfeffd8ccd77ad3dd3c0e9449c34c/src/sase_research_artifacts/provider.py#L43-L70)
   for drafts, intermediate finals, assets, image companions, scripts and
   diagram manifests. A report listing can contain drafts. The
   [swarm completion predicate](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/enforcement.py#L245-L262)
   accepts only the nested layout. I tested both layouts against it. Give
   input discovery its own publication filter and leave completion checks
   untouched.
2. Require the exact authorized owner, role and path. Compare safe normalized
   remote identities using host rules, including SSH and HTTPS spellings.
   Treat frontmatter, labels, absolute source names, producer names and Git
   HEAD as claims. A conflict with recorded source provenance disqualifies
   the match. A missing remote can be recovered by a unique full-digest match
   **only if** the host independently establishes the sidecar and path.
   Compare only against configured repositories. Never fetch a remote
   supplied by a note.
3. Bind the candidate to publication. A useful proof is a trusted local
   remote-tracking revision for that registered sidecar with a regular blob
   at the exact path whose object ID matches the saved bytes. Bob could
   supply the standard Git blob ID for those bytes alongside the SHA-256
   when this check is needed. The host can then compare tree metadata
   without opening report bodies. An existing recorded equivalent proof is
   sufficient. Reject symlinks, arbitrary unreachable commits and unsupported
   formats. If the captured commit is available and verified in published
   history, a later move need not invalidate it. Otherwise skip. The
   [prompt capture policy](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/core/prompt_capture_provenance.py#L23-L70)
   illustrates the strength of evidence required for public bytes. Its
   implementation depends on a live source checkout, so reuse the proof
   standard and avoid a dependency on an old workspace.
4. Require exactly one surviving identity. Collapse repeated rows for the
   same ID only when consistent. Different projects, paths or snapshot IDs
   still tied after all checks yield no result. Require a readable regular
   file in the managed snapshot store, with matching recorded length and
   exact resolution on the worker host. A missing worker index, an unknown
   execution host or an unavailable verifier means no promise of access.
   Index metadata cannot detect same-size corruption. Require the audited
   reader to check the full digest before emitting bytes where storage cannot
   guarantee integrity. Treat that check as a release prerequisite in those
   environments. No fallback to a same-named document.
5. Enforce disclosure separately. The existing
   [task policy](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/scan.py#L521-L585) remains mandatory.
   Verify the **source research store**, actual destination bead store and
   every exposed output of the chosen mode, including agent prompts and
   plans. [Store visibility](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/visibility.py#L144-L196)
   distinguishes the individual and aggregate answers. A public destination
   requires a public source, publication proof for this version and the
   existing public opt-in. Permit private sources only within an explicitly
   authorized private audience. Two private projects alone do not prove
   shared access. Start with same-project private use and public sources
   across projects where no cross-project access policy exists. Unknown,
   changed or stale evidence drops the hint. Never expose even a hidden
   project's name, report count or file ID on the bead.

For the pilot, use existing host facades through the bridge's
`sase_api.py` adapter. Keep a local metadata check bounded and read-only.
If a new shared proof operation is needed, put its deterministic contract in
`sase-core` and expose it through SASE. Avoid copying a Git resolver into the
bridge. SASE's architecture decisions `rust-core-required` and
`project-labels-never-keys` govern that boundary.

**Example decision.** Suppose two snapshots share the name and path in the
mockup. If only Atlas has the right digest and a verified publication at that
path, offer Atlas. If both projects published identical bytes, a verified
recorded remote may distinguish them. Without it, omit the pointer. Filter
for visibility only after disambiguation so a hidden match cannot silently
make another candidate look unique.

### The bridge owns presentation and timing

Enrich the allowed tasks in [`prepare_task_mirror`](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/draft.py#L585-L636)
after `project_task` and before `prepare_projection` freezes the copy plan.
This covers intake, explicit claims and redo. The live update path calls
`project_task` independently. Keep discovery out of that frequent path.
No eligible outgoing row means zero extra calls. An older Bob, a disabled
`linked_tasks.enabled` switch, an error or a timeout keeps the old projection.

Carry one immutable, sanitized report value on the eligible linked task.
[`task_row`](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_section.py#L92-L116) renders it and
[the copy upload rerender](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/store.py#L395-L416) must preserve
it. Validate extra text separately so a bad report cannot erase a valid task
row. Bound lengths, reject controls, markup, traversal and template syntax,
and never turn a title, label or path into an executable prompt citation.
[Swarm briefs](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/bead/work_sase_swarm.py#L169-L246) fence quoted
sections, including Linked Tasks. Keep the usage hint independent of
executable examples in fences. Check the manual-claim owner sees a pointer
to the section too.

Derive a deduplicated tuple of visible file IDs from the same result and pass
it through `BeadDraft` to [`project.create(refs=...)`](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/bead/_project_mutations_crud.py#L40-L66)
in [the existing draft transaction](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/sase_api.py#L1230-L1301).
[Core normalizes the list](https://github.com/sase-org/sase-core/blob/1b483da5d7955f3479cf8abeb241b94d7bbeda0a/crates/sase_core/src/artifact_ref/list.rs#L36-L56)
and [records the initial references](https://github.com/sase-org/sase-core/blob/1b483da5d7955f3479cf8abeb241b94d7bbeda0a/crates/sase_core/src/bead/mutation/create.rs#L240-L273).
Prevalidate before creating. If validation fails, omit both
projections.
On an uncertain commit use existing external-reference recovery, never blindly
create again. Adoption keeps the generation's first snapshot. Preserve any
manual refs. A manual removal wins on retry. Treat the section as the
historical context at draft time. Leave the bead-to-bead writer unchanged.
Avoid a second mutating command and any graph edge claiming use.

Leave the mirror digest and request identity unchanged. A redo recomputes
context. The current [hourly late check](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/late_links.py#L358-L453)
looks for new targets and bead changes. It misses a newly registered report
on an already known target. Do not imply eventual repair. A later extension
could use a separate per-generation set of attached IDs and recheck unresolved
targets within that pass. [Reference events](https://github.com/sase-org/sase-core/blob/1b483da5d7955f3479cf8abeb241b94d7bbeda0a/crates/sase_core/src/bead/changes/unread.rs#L134-L175)
do not force a running agent to reread, while new notes and relevant field
edits can. A silent late ref also cannot change an already delivered prompt.
Wait for evidence that the extra machinery matters.

These boundaries follow Bob's `reference-ids-follow-file-stems`,
`reference-sources-are-preserved-write-once` and
`task-text-stays-live-on-its-bead` decisions. SASE's
`live-bead-not-snapshot`, `machine-link-writes-off-primary` and
`corpus-before-mechanism` decisions inform the timing and trial.

## How to decide whether to ship

Start with a counts-only trial. Include the existing 20-task cap, one Bob
batch per eligible draft and at most one lazy artifact-index load per pass.
Use the remaining linked-task budget and a shorter hard deadline covering
subprocesses and I/O. A suggested initial cap is two seconds per eligible
draft. Use local evidence and skip on exhaustion. No fetch, clone or retry
under the ledger lock. Measure cold and warm runs. Keep counters local and
coarse. Count eligible outgoing targets, valid reading joins, proven accessible
reports, reasons for omission, elapsed time and late-only opportunities. In a
second stage, expose the shortcut to a small set of eligible workers and
measure voluntary audited reads separately. Observe how many **distinct
dispatches** benefit. The historical overlap estimate cannot answer that.
Turning off only report lookup should leave ordinary task links and copies
working. Keep the existing Linked Tasks switch as the outer control.

| Release test | Required observation |
| --- | --- |
| Same path in two projects, old and new editions, renamed reference, v1 tracker, archived or reread task | Exact selected bytes and owner or silence. Never the nearest or newest match. |
| Incoming-only return link, inbound plus mention, repeated mentions, self, code, follow-up and queued task | Only qualifying outgoing reading tasks enrich. Winning relationship stays unchanged. |
| Public bead and private report, mixed output visibility, unauthorized private pair, stale audience, hostile strings | No additional text, ref, attachment, diagnostic with identifying data or prompt expansion. |
| Disabled option, old clients, ambiguous targets, absent index, missing file, timeout | Original dispatch still succeeds. No spurious hold, retry loop or change to scope. |
| A copy upload, manual claim, direct work, plan, swarm, redo and crash recovery | Each new generation presents the same IDs in its quoted section and native refs. Recovery adds no duplicate. Input research cannot satisfy delivery checks. |
| Hermetic two-project dispatch and audited read | Zero consumption during discovery. A chosen read yields the intended body and audit event. An audit-write failure yields no body. The other project remains clean. A same-size tampered copy never reaches the agent. |

Use the bridge's existing [linked-task end-to-end suite](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/tests/e2e/test_linked_tasks.py)
and a real SASE sandbox for the last row. Verify human and JSON bead reads,
the generated page and the actual worker prompt. The [local CLI](https://github.com/sase-org/sase/blob/c2ae808a120f36837be62d2cc97089c5e19f9787/src/sase/artifact_ref_lists.py#L103-L124) may show its
own resolved paths in the generic Refs display. Never persist those paths in
the section or publish them. Check that adding the shortcut does not double
the noise in the human view.

## Recommended solution

**Pilot one optional, verified report pointer beside each directly cited reading
task, with the same explicit snapshot ID in the bead's native refs.** Let Bob
identify the reading, SASE prove and resolve the edition, and the bridge decide
whether this audience may see it. Ship by default under Linked Tasks only after
the trial shows recurring useful matches, no misattribution or disclosure in
the adversarial cases, and tolerable latency. If most useful reports lack
proof, improve provenance at publication first. If qualifying dispatches are
rare, stop at an on-demand lookup. A general cross-project search engine or a
background rewrite of old beads would cost more than this evidence supports.
