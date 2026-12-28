[sase-bob](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_copies.py) · 2026-12 · Public research edition

# Follow the references inside a Bob task snapshot

**Build this in the snapshot writer.** A reader should be able to open one file and
tell which task supplied each detail, where the live work lives, and what could not
be included. Keep the bead's own **Linked Tasks** section focused on its immediate
neighbors. A reader who never opens an attachment should see the same scope of work.

## A reader's first minute

Suppose “Ship the theme” links to “Review the layout.” The layout task names a spacing
guide with a bead and depends on a contrast check that has only a Bob task. Today the
bead points to `linked-layout.md`. Inside that file the guide can read simply “the
guide.” The managed dependency disappears altogether.

Keep the familiar two-line entry on the bead.

```text
this task — links to → “Review the layout”
  ready · snapshot: linked-layout.md
```

Here is the proposed file, abbreviated to show the reading order. The warning stays
first. The task text is quoted. Only the headings and references belong to the writer.

````markdown
Context only. This is a copy of another task and may be out of date.

```text
Review the layout
Task: theme.md#^layout · in theme

Notes:
- Use the guide (bead:design-9) for spacing.
```

## References

- Depends on “Check contrast” · §1
- Mentions “Spacing guide” · bead:design-9

### §1 · Check contrast

```text
Requirements:
1. [ ] Compare the two disabled states in dark mode.
```

- Mentions “Spacing guide” · bead:design-9
- Links to “Review the layout” · back to this snapshot

1 further reference withheld.
````

The destinations are plain text. A search for `§1` works in a terminal or downloaded
Markdown. No path assumptions, color cues, folded panels or network fetches are
required to read the contrast requirement. The inline alias keeps the sentence
natural. The short list makes managed links visible and lets readers skim past long
notes. A repeated reference gets another line and shares the same destination. An
unbound task with just a title gets a line by itself. Show omission counts only
where they occur.

## What is already there

| Layer | Verified behavior | Consequence for this proposal |
| --- | --- | --- |
| [Bob target resolution](https://github.com/bobs-org/bob-cli/blob/74756731720ac0de9f80b5db054b547463b9425e/src/native/agents/requests/targets.rs#L188-L291) and [single-task reads](https://github.com/bobs-org/bob-cli/blob/74756731720ac0de9f80b5db054b547463b9425e/src/native/agents/requests.rs#L1127-L1149) | Bob distinguishes tasks from ordinary blocks, notes, missing and ambiguous targets. It returns a stable locator and agent stems. A targeted read also covers untagged and archived tasks. | Reuse `bob agents requests --task` through the existing client. No vault traversal, regex extraction or new Bob endpoint. |
| [Managed relations](https://github.com/bobs-org/bob-cli/blob/74756731720ac0de9f80b5db054b547463b9425e/src/native/agents/requests/targets.rs#L67-L121) and [inline parts](https://github.com/bobs-org/bob-cli/blob/74756731720ac0de9f80b5db054b547463b9425e/src/native/agents/requests/parts.rs#L292-L311) | The wire distinguishes origin, direction, labels, links, URLs and embeddings. [Bob's relation model](https://github.com/bobs-org/bob-cli/blob/74756731720ac0de9f80b5db054b547463b9425e/docs/task-relations.md#L320-L343) mirrors authored edges. | Follow Bob's typed task targets. An arbitrary block identifier need not designate a task, and an incoming mirror does not express intent by the current author. [Obsidian block links](https://obsidian.md/help/links) and [backlinks](https://obsidian.md/help/plugins/backlinks) explain both distinctions. |
| [Plugin finder](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L299-L376) and [bead selection](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L448-L486) | One hop. A pass lazily lists agent notes, follows `next` with cycle protection, favors the last linked stem with a bead and falls back to the local claim ledger. | Preserve this policy at every hop. Never look up a task by title or treat a visible ID as permission. |
| [Copy eligibility](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L115-L133), [copy writer](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_copies.py#L53-L112) and [section rows](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_section.py#L92-L107) | A safe title plus rows or attachments earns a file when there is no bead. The writer uses the bead renderer with media labels, supplies no child title or bead maps and emits no managed relations. | Direct bead preference exists. The gap is inside the file. Simply enabling the inline title map would still lose managed dependencies. |
| [SASE section quoting](https://github.com/sase-org/sase/blob/c3bc6d61d412d185af52f2585c02620c602fadb3/src/sase/bead/work_sase_swarm.py#L169-L195), [task fields](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/task_types.py#L222-L246) and [SASE attachment staging](https://github.com/sase-org/sase/blob/c3bc6d61d412d185af52f2585c02620c602fadb3/src/sase/bead/attachments/_task_import_staging.py#L108-L162) | The main Bob Task field is mutable. Linked Tasks is quoted context. Safe file naming, media verification and scanning occur on the attachment path. | No new SASE field, relation type, viewer or scheduling behavior. Keep the existing attachment path and protect the contents of the file independently. |

### What I tested

I used the plugin's [in-memory vault](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/tests/fakes/linked_world.py), actual finder,
renderer and copy planner. I also tried a small breadth-first traversal in memory
over those same inputs. The traversal was a design experiment. It did not change
the shipping code. Counts below exclude the initial read of the task being dispatched.

| Synthetic input | Observation | Design implication |
| --- | --- | --- |
| Layout mentions a task with a public bead, depends on an unbound task, and has a private incoming link | Today's plan read only Layout. Its single file contained “Use the guide.” Running the existing finder on Layout separately and passing its scoped maps to the renderer produced “Use the guide (bead:sase-9).” The plain digest stayed equal. | The renderer already supports the key interaction. Appending that result to the root instead produced a spurious root-to-guide link through [`_draft_links`](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/draft.py#L1058-L1069). |
| Two direct tasks share a child. The child links back to one parent and to the root. One parent also names a task with a bead and a denied task. Each of those has a child. | Five distinct targeted reads, one agent listing, four visible targets, both paths to the shared child retained. Neither branch continued past the bead or the denied task. | Keep edges per source, cache lookups by full locator. Seed the root in the visited set. |
| One direct task has 50 generated backlinks before one inline mention | Walking both directions exhausted 20 reads and missed the mention. Restricting deeper edges to authored references reached it in two reads total. | Backlinks can consume the entire budget. |
| A labelled incoming edge and an outgoing inline mention join the same pair | The existing strongest-link reduction kept only the incoming edge. Filtering generated edges first preserved the mention. | Apply direction and origin **before** deduplication, below the first hop. |
| A chain of 30 title-only tasks joined by authored relations | Current planner made zero files. An iterative walk stopped at 20 reads. | A title with outgoing task references can carry real context. A title-only leaf still needs no file. |

I ran 173 existing tests across the linked-task, copy, section and late-link suites,
37 selected tests across dispatch, claim, redo, mirror and link handling, and 10
[attachment and recovery contract cases](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/tests/test_sase_api.py#L3667-L3745) on
temporary SASE stores. **220 passed.** The contract run needed the SASE executable
in its test environment and a compatible Rust binding. The checkout's packaged
0.44.2 binding rejected `bead_create(origin=…)`. I reran with 0.47.4, which accepts
it. These numbers establish the baseline only. No live vault, remote publication or
production latency was tested.

## Requirements I would change

1. **“All” means every reachable, eligible authored task reference within a shared
   budget.** Keep today's direct list including incoming edges and whole-note rows.
   Within a copy follow authored `depends-on`, authored `links`, and typed task links
   in the title and row parts. Ignore generated `blocks` and `linked-from` below the
   root, raw strings, inherited instructions, recipe fences, wait metadata, URLs,
   embedded files and whole notes. A subtask stub alone is no edge. This honors Bob's
   distinction between a dependency and its generated reverse view.
2. **An allowed binding ends that branch.** Show the full `bead:<id>` and the safe
   title when available. An authorized ID can stand alone if no title is safe. Never copy the bound body, open the bead to crawl it, create
   a bead for a child, or convert its dependencies into launch conditions. This also
   means an older terminal bead might omit further context. A bead reference follows
   live work and provides no historical guarantee about its contents.
3. **Let a title-only task lead somewhere.** When it contains an outgoing task reference
   worth showing, let it carry a compact list. Give a direct task like this a file if
   there is room after today's body-bearing copies. Preserve the bare row when nothing
   usable remains. Keep a nested title-only leaf on one line. Update the row formatter
   to consult the selected copy plan so the current `needs_copy` rule cannot hide a
   newly assigned file.
4. **Freeze context when a file is made.** Gather again for a new generation and a
   newly eligible late copy. Do not monitor the descendants of old snapshots, rewrite
   existing files, or backfill historical beads. Promote a later **direct** binding
   through the existing late-link mechanism. Changes deeper in an old file wait for
   the next snapshot. This preserves the distinction between live task text and
   supplemental context in Bob's `decisions:task-text-stays-live-on-its-bead` and
   SASE's `decisions:live-bead-not-snapshot`.

## The safety checks belong before rendering

**A link can be stale at the moment it is followed.** I captured a fake target with
no agent stems, then added a private binding before the targeted read. The fresh task
reported that stem. [The current lookup](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L357-L376)
used the earlier empty list and planned a file for a public destination. Repeating
the lookup with the fresh stems returned one private omission. This is a synthetic
race, with no evidence of an actual publication.

Compare the requested and returned full locators, plus the link's ordered agent stems
and the fresh [`AgentRequest.link_stems`](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/models.py#L1306-L1310).
On conflicting identity or binding evidence, withhold this target for the pass.
Never downgrade an unknown or forbidden binding to “no bead, copy it.” A known
interactive note without a bead is different from a missing agent record. Preserve
the newest-generation and ledger rules for consistent evidence. Apply this check
to direct and nested reads. Skip an unmatched archive move until a fresh Bob
resolution establishes identity. Identical block IDs across notes are common enough
to have [their own test](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/tests/test_linked_copies.py#L215-L231).

For every candidate, enforce [the existing destination check](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L394-L442)
against the **original** project and reserved audience. Public output still needs
owner opt-in, permitted source ancestry, a non-mail task, public routing by notes
and any recipe, and public binding visibility where applicable. An unknown store,
unreadable target, failed listing with unresolved evidence, unsafe label or
inconsistent record ends that path. Never inspect the children of an excluded task.
A cached request saves a read. Every new edge still needs its own validation. Validate before queuing a node, and keep any failed edge
out of that parent’s maps even if another parent can safely name the same child.

**Omitting a row alone does not hide a reference.** In a separate fixture a private
binding disappeared from the section but its inline display alias survived, consistent
with [current display policy](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/mirror.py#L230-L250). Bob can derive
that display from the note stem. For snapshot files, substitute a generic placeholder
for denied, ambiguous, unreadable or unexamined task links, including inside titles
used on other rows. Use a link renderer for copies that wraps `SurgicalLinks`. Allow
authored aliases and safe, single-level titles only on approved edges. Keep mail and
private-source redaction. Avoid any fallback render that reintroduces the original
label. Do not change the live root's digest or import a child's instructions.

No hidden title, path, label, ID, raw error or traversal trace should appear in
diagnostics, preview data, counts or logs. Quote task prose with a fence longer than
its longest backtick run. Escape or flatten control characters and formatting in
writer-generated headings and labels. Keep [media placeholders](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_copies.py#L104-L112),
`unlinked`, the final [`leaks_links` check](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/mirror.py#L838-L867), and
the attachment secret scan. A relative Markdown link to a sibling file triggered
that check in my experiment. Plain `§1` and `bead:design-9` avoid this issue.

## How I would implement it

### Gather once per root, render once per file

Leave `LinkedTasks` as the direct result. Keep the nested graph transient, separate
from `_draft_links`, root title maps, inherited instructions, the mirror digest and
the [ledger's direct targets](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/ledger/store.py#L1070-L1118).
A descendant that becomes direct next week must still be recognized as new.

1. In `linked_tasks.py`, expose the ordered link iterator with an authored-only
   option. Filter before the existing strongest-per-pair rule. Collect direct results
   first, including failed lookup outcomes for the budget. Seed the cache with the
   root and those outcomes. Keep the source-specific label, sentence and direction
   on each edge, separate from destination facts.
2. Start a FIFO queue with eligible direct copies in stable order. Process one depth
   at a time, alternating parents within a depth for wide sibling lists. Resolve each
   new full locator at most once through the same finder. Keep positive, denied and
   failed results for this root and audience only. Reuse the pass's listing and
   clocks. Stop on a bead, an omission, or a leaf. For a repeat, retain the edge
   without another expansion. A return to the root reads “back to the owning task.”
   Its final bead ID may not exist yet.
3. In `linked_copies.py`, keep planning free of I/O. For each direct file, project
   only its reachable approved edges. Render inline bead references with the
   [existing mirror interface](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/mirror.py#L608-L651) and include the
   managed edges in the reference list. Assign local section numbers in first-seen
   order to retained bodies. Emit each body once per file, point cycles and diamonds
   back to it, and leave no reference to a section that was dropped. The same
   descendant can occur in two independent files. This deliberately trades a bounded
   number of duplicate bytes for portability and independent upload failures.

### Keep direct copies within the existing limits

Keep [20 targeted reads, 30 seconds of gathering and 30 seconds of copying](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L52-L88)
and [eight files per bead, 32,768 bytes per file](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_copies.py#L24-L34).
The read allowance covers direct and nested attempts combined for a planning operation,
including failures. Retain the lifetime limits on direct rows and attached files for
late work. Inline sections consume bytes, never new file slots or direct-row slots.
At most 262,144 bytes of linked files fit on one bead. No fresh allowance per parent
and no arbitrary depth cutoff are necessary. Bound retained edges by deduplicating
each source-target pair and aggregating overflow as it is encountered.

Time limits today stop the next step. They cannot interrupt a running call. The
[Bob client default](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/bob_client.py#L63) is 60 seconds. Give optional
nested reads a timeout no greater than the remaining gather and late-pass time.
Leave a share of the pass for later roots, for example cap optional work per root
at five seconds initially and measure cuts before tuning. Preserve direct results on
timeout. A deep walk must never delay the next bead by a fresh 30 seconds per hop.

Pack the complete safe direct body first. Add compact references, then whole deeper
sections nearest first. Measure the final UTF-8 bytes including headings, fences,
separators, counts and any rewritten aliases. Recompute the local destinations after
packing. Prefer a short “2 more references omitted at the size limit” to a clipped
requirement or a dangling number. Drop enrichment before sacrificing a direct file
that used to fit. If even the direct body fills the budget, keep that body and
report the cut in the preview. If the direct body alone is oversized, retain today's
`not copied` behavior. A scan refusal discards the affected file. Never retry with
the refused content through another channel.

### Integrate at file creation

| Entry point | Required behavior |
| --- | --- |
| [Dispatch](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/draft.py#L1442-L1469), [claim](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/claim.py#L1666-L1709), [redo](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/reactions.py#L690-L766) | Use one helper to enrich the copy plan only for fresh files. Gather before the final destination and task rechecks. Preserve host versus agent uploaders. Skip recursive work for adoption, missing section support, disabled linked tasks and no available slots. |
| [Live updates](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/live_updates.py#L430-L451) | Do not make `find()` recursive by default. Live updates also call `project_task` and `prepare_projection`. Use an explicit copy-planning mode or move enrichment to the new-file callers so ordinary refreshes incur no nested reads. |
| [Mirror preview](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/commands.py#L1199-L1224) | Run the same gatherer while the read-only ledger is open. Retain `linked_tasks.files[]` with planned names, sizes and audience. Add per-file counts for bead references, included bodies and omissions. Label them as planned. Upload nothing. |
| [Late links](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/late_links.py#L362-L506) | Enrich only newly admitted direct copies. Pass the current root locator, reserved scope, remaining deadline and existing filenames into the same helper. Keep the hourly, append-only check through three days after the run. Bead links may arrive while running. Defer notes during the run and recheck whether it started before appending. |
| [Publication](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/store.py#L395-L443) | Keep direct attachments first. Recheck the actual audience at upload time, including late work where the callback currently returns a captured value. Validate each descriptor, upload and confirm it before naming it. Never hold the root for optional context. |

**One reliability fix is worth including.** A confirmed upload and an attached file
are two different events. [`_attach_copies`](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/sase_api.py#L991-L1013)
can replace a refused attachment note with a warning, returning no success signal.
[`record_linked_targets`](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/draft.py#L1924-L1939) infers attachment
from the draft's intended wires. Return the attached names from the adapter through
`DraftResult`. Record the direct row but no file for a refusal. Preserve the warning
because the section has already been created. Keep the note's identifying first line
and [recovery exclusion](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/sase_api.py#L400-L415). For late retries,
keep [exact-note deduplication](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/sase_api.py#L1654-L1697) and verify
the stored manifest before assuming regenerated bytes match an earlier note with
the same names.

## Alternatives and release test

| Option | Advantage | Deciding cost |
| --- | --- | --- |
| Only substitute vetted bead IDs | Small change | A managed dependency or unbound grandchild still vanishes. |
| Flatten all descendants into Linked Tasks | Easy to scan one list | Misstates parentage and can create false derived relations, suppress later direct additions and grow every worker's prompt. |
| Separate attachment per unique task | Deduplicates shared bodies and isolates scan failures | Consumes the eight slots quickly. Cross-file references require handling partial uploads, cycles, late names and missing notes. |
| One file per direct copy, with a flat appendix | Local references survive an unrelated upload failure. Existing root rows and attachment accounting still work. | Shared bodies can repeat across files. A scan refusal can cost the whole file. |

Before release, update the [one-hop contract](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/docs/bob-contracts.md#L390-L397),
[dispatch explanation](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/docs/dispatch.md#L1123-L1146) and
[preview documentation](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/docs/commands.md#L337-L348). Change the
[existing second-hop golden expectation](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/tests/test_linked_copies.py#L85-L164)
deliberately. Keep the [direct title test](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/tests/test_linked_section.py#L135-L150)
to prevent deeper names leaking into the root. Extend the
[end-to-end fixtures](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/tests/e2e/test_linked_tasks.py) with the example above.

- **Readability.** Check the raw Markdown at 80 columns and in the attachment viewer.
  Verify each local number resolves once, each visible managed label has the right
  source, and no destination appears in the root solely through a child.
- **Completeness.** Exercise a three-hop chain, title-only bridge, shared child,
  explicit cycle, return to root, generated mirror stronger than a real mention,
  duplicate block IDs, archived target and newest bead generation. Assert exact
  task-read counts, stable order and identical bytes for identical inputs.
- **Privacy.** Put unique canaries in a forbidden child's name, alias, body, label,
  instructions and descendants. Check public file bytes, headings, preview, event
  text, logs and ledger. Assert no traversal beyond a denied node, no media export,
  no prompt expansion and no writes from preview.
- **Resilience.** Inject lookup drift, timeouts, an audience flip, a refused scan,
  failed verification, failed note attachment, crash and retry, and a multibyte
  boundary at 32,768 bytes. Check unchanged root digest and recovery, existing
  direct copies winning scarce slots, zero optional reads with the switch off,
  and a later direct link to a previously nested child still appearing once.

Compare one-hop and enriched plans in read-only preview first. Measure added reads,
elapsed time, omitted sections and file refusals using counts only. Review public
examples before enabling deeper publication there. Keep the existing
`bob_sase.linked_tasks.enabled` kill switch. Consider a batched Bob read only if
targeted subprocess time routinely prevents useful coverage.

## Recommended solution

Ship a bounded, breadth-first walk in **sase-bob**. Keep direct relationships on
the bead. Inside each direct snapshot, stop at every authorized bead and give
each remaining substantial task one local section. Protect direct context first,
make omissions visible, and treat uncertain visibility as a reason to stop.
This gives the reader a useful answer to “what did this task depend on?” without
turning a reference into another assignment.

---

[Bob CLI studies](../public_repositories.md#bobs-orgbob-cli) ·
[sase-bob studies](../public_repositories.md#bobs-orgsase-bob) ·
[All topics](../public_repositories.md)
