# Recursive Bob task snapshots

**Question.** When a Bob task bead links to another non-trivial task, sase-bob already attaches a snapshot file. Should that walk continue through every further reference, and how should a bead id win over another copy?

**Answer.** Yes. Keep the page sase-bob already writes, and keep walking. On every hop, a task that already has a bead is named with `bead:<id>` and the walk stops. A task with no bead gets one snapshot file on this bead, and that file names the next hop the same way. The walk is the closure of tasks that have no bead, bounded by the budgets the feature already has.

This is a sase-bob change. bob-cli already returns one task and its link targets. SASE already stores a bead field and text attachments. Bob's cabinet Snapshots are a different feature and stay as they are.

## Recommendation

Route every linked task with one rule. The same rule runs again for each reference written on a new snapshot page.

**Reader question:** What should a linked task attach?

**Caption:** A task this bead may show is either a bead id, a title row, or one snapshot file. A bead id stops the walk. Each reference on a new page is routed with the same rule.

![What a linked task should attach](recursive_bob_task_snapshots__route.svg)

Rendered size: 861.1 × 1022 px; fit scale: 75.8%. Mermaid CLI 12.0.0. The PNG beside this report is the same figure.

```mermaid
---
title: "What should a linked task attach?"
accTitle: "How a bead attaches context for a linked task"
accDescr: "A linked task is counted and skipped when this bead may not show it. A task with a bead is named and the walk stops. A task that needs a page gets one snapshot file, or points at a file already planned, and each reference on that page is routed the same way."
config:
  flowchart:
    rankSpacing: 14
    nodeSpacing: 12
    wrappingWidth: 220
---
flowchart TD
  START["`**One linked task**`"]
  QSHOW{{"`**May this bead show it?**`"}}
  HIDDEN["`**Count it**<br/>Do not name it`"]
  QBEAD{{"`**Does it have a bead?**`"}}
  BEAD["`**Name the bead**<br/>Stop the walk`"]
  QPAGE{{"`**Does it need a page?**`"}}
  ROW["`**Title row only**`"]
  QSEEN{{"`**Page already planned?**`"}}
  POINT["`**Point at that file**`"]
  PAGE["`**One snapshot file**<br/>Walk its references`"]
  START --> QSHOW
  QSHOW -->|No| HIDDEN
  QSHOW -->|Yes| QBEAD
  QBEAD -->|Yes| BEAD
  QBEAD -->|No| QPAGE
  QPAGE -->|No| ROW
  QPAGE -->|Yes| QSEEN
  QSEEN -->|Yes| POINT
  QSEEN -->|No| PAGE
  PAGE -.->|each reference| START
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class START focus
  class QSHOW,QBEAD,QPAGE,QSEEN decision
  class BEAD,ROW,POINT,PAGE outcome
  class HIDDEN risk
```

A page is needed when the task has rows or media, or when it points at something this bead may show. A page that was already planned for this bead is named again, so a diamond becomes one file. The dotted edge is the recursion.

The root bead's Linked Tasks section stays one level deep. Deeper context lives in the files, in the same row voice the section already uses.

## What the code does today

sase-bob already does the first hop, and it says so.

`bob_sase.linked_tasks` follows links one step. A link counts on a managed Depends-On, Blocks, Links, or Linked-from line, and inside the title, a requirement, or a note. The strongest link wins. `docs/bob-contracts.md` under "Linked tasks" states the same limit: "Links are followed one step."

For each task the bead may show, the row is already the right sentence:

```text
this task — links to → “Plan the beds”
  ready · bead:sase-9
```

or, when that task has no bead and has rows or media:

```text
this task — links to → “Plan the beds”
  ready · snapshot: linked-beds.md
```

`LinkedTask.needs_copy` is that second case: a title, no bead, and at least one row or attachment. `plan_copies` writes at most 8 files, 32 KB each. A file that is too long, still contains a raw link, or falls past the cap is left out, and the row says `not copied`. The file opens with "Context only. This is a copy of another task and may be out of date." Media are named and marked `not copied`. Managed lines of the copied task are left out of the file. Links inside the file are flattened to the words Bob displays. The module comment says why: those tasks are a second step away, and nothing has checked whether this bead may name them.

`sase bob mirror` already plans those files and returns their names and sizes on `linked_tasks.files`. It does not return the file text.

The late check, once an hour until three days after the run ends, only adds. A new bead link is written immediately. A new snapshot waits until the run is over, because a new note makes a running agent stop and read the bead (`decisions:live-bead-not-snapshot` in sase). Existing rows and files are never edited. `decisions:task-text-stays-live-on-its-bead` in bob-cli sends a link to another task through that hourly check, and it does not treat the link as a change to what the task asks for.

The bead id of the task being dispatched is assigned after the snapshot files are uploaded (`with_linked_copies`, then `beads.draft`). A file therefore cannot know this bead's id while it is being written.

Derived SASE links (`implements`, `supersedes`, `related`) are written for direct beads only.

The mirror digest ignores linked tasks, so a richer snapshot does not make the task look edited.

`bob_sase.linked_tasks.enabled: false` turns the whole feature off: no links, no section, no files.

bob-cli's request JSON is one task. Link targets carry a locator and `agent_stems`. sase-bob loads each linked task with `request_for_task` and finds its bead from the agent notes, or from the local ledger when the note does not exist yet. Nothing in bob-cli returns a closure.

SASE stores the `linked_tasks` field and the text attachments as ordinary bead data. It does not interpret `snapshot:` names.

Bob's cabinet Snapshots (`decisions:snapshots-top-the-cabinet-stack`) are the history drawer on a property card. They are not these files.

The gap the request names is real. A task two hops away survives only as display text inside the first snapshot. A depends-on that lives only on a managed line of that task does not survive at all. The second hop is also the hop whose names were deliberately not privacy-checked.

## Is this a good idea?

Yes. An agent asked to carry out a task should be able to open the task that task points at, and the task after that, until it reaches a bead that is already the live document. The depth-1 design is the right document shape. It stops one hop too soon.

Three other shapes lose something the current pages already got right.

**Paste the whole tree into one file.** One outline is easy to open and hard to trust. It hits 32 KB in the middle of a sentence, it cannot share a task that two parents both name, and the late check cannot add one page without rewriting the outline. The current per-task file already reads as that task's own bead. Keep that.

**Copy a task even when it has a bead.** The bead is the live text (`decisions:task-text-stays-live-on-its-bead`, `decisions:live-bead-not-snapshot`). A second copy on this bead goes stale on purpose, which the intro already admits, and it can put another project's task body onto this bead's audience. Naming the bead is the preference the request asks for. The other bead already has, or will have, its own snapshots.

**Mint a context bead for every linked task so every reference is a bead id.** That creates beads nobody asked to run, and it fights the rule that an unclaimed `#agent` tag is a wait, not a dispatch. Bead ids stay the preferred reference. They are earned when a task is actually dispatched.

The walk below is the depth-1 rule continued, with the privacy check the second hop never got.

## Adjustments to the request

These are deliberate changes to a literal reading of "make every reference recursive, with no bound." Each one is load-bearing.

1. **Stop at a bead.** A referenced task that has a bead is named and not copied. Its children are that bead's closure, not this one's. "All references" means the closure of tasks that have no bead.

2. **Keep the existing budgets, and share them across the whole walk.** Twenty task reads, 8 files, 32 KB per file, 30 seconds to gather, 30 seconds to upload. The walk is breadth-first, so the direct pages written today keep their slots before a deeper page takes one. A depth cap of 6 is only a backstop. A task that already uses all 20 reads does not also walk grandchildren. Inside a snapshot, the leftover line says "past this bead's limit of 20 linked tasks," so the number is the bead's budget.

3. **A title-only task gets a page when it points at something this bead may show.** Otherwise a pointer task with an empty body hides the task behind it. A title-only task with nothing further to show stays a title row, as it does today. This widens "non-trivial" by that one case. The extra page counts toward the 8 files. When the bead is out of slots, the row stays a title and the onward reference is counted, not named.

4. **A transitive bead id is written inside a snapshot file. It does not become a SASE link on the root bead.** Bryan drew the direct links. The derived `implements` / `related` links stay direct. The graph of beads stays the graph of those links.

5. **Snapshot files are never rewritten.** When a copied task later gains a bead, the late check still adds `bead:<id>` on the root row if the link is direct, and the old file stays. The intro already says the copy may be old. Harvest does not edit files today. Rewriting attachment bytes to swap a snapshot name for a bead id is a second protocol, and this design does not add it.

6. **The root Linked Tasks section stays one level.** Grandchildren appear inside the snapshot that names them. The bead field stays a short list of the links Bryan actually wrote.

7. **A reference back to the task on this bead says `this bead's task`.** The bead id does not exist until after the files are uploaded. "This bead's task" is also the clearer phrase for an agent that is already on the bead.

8. **No new switch.** `bob_sase.linked_tasks.enabled` already disables links, the section, and the files together. Two snapshot behaviors would need two test worlds for a difference agents were never promised. Copies already say they may be out of date. Adding pages is additive.

9. **The first implementation stays in sase-bob.** bob-cli keeps returning one task. SASE keeps storing fields and attachments. Cabinet Snapshots are out of scope.

## The page

A snapshot file should look like a small bead: the ask, then the same context section the bead uses. `this task` inside the file means the copied task.

```text
Context only. This is a copy of another task and may be out of date.
A bead named here is the live task. A snapshot named here is another file on this bead.
If that file is missing, it did not arrive.

Plan the beds
Task: peers.md#^beds · in peers

Requirements:
1. [ ] Leave room for “The far task” (bead:sase-9)

Notes:
- See image-1.png (not copied)

Other tasks, for context. They are not part of this one.

this task — depends on → “The far task”
  ready · bead:sase-9

this task — links to → “Label the shed”
  ready · snapshot: linked-label-the-shed.md
```

The row shape does not change: link sentence, the label's sentence when it has one, then lane, then `bead:<id>` or `snapshot: <file>` or `not copied`. Inline mentions use the parentheses the bead renderer already uses for bead ids, with a snapshot filename in the same place when there is no bead. A bead id wins when both exist. Words that would still be a raw `[[` link or a forbidden scheme are reworded, and a file that still leaks is not uploaded.

The managed lines stay out of the task body. They appear once, in the section. That is how the bead itself separates `bob_task` from `linked_tasks`.

The three intro sentences are the whole lesson. An agent who has read one page can read the next page, or open the bead, without a new vocabulary.

## The walk

Plan in two passes, then upload. Rendering during the walk cannot name a file that has not been planned yet.

1. Breadth-first from the root task's direct links, in the order used today: managed lines, then links in the text. Skip the root locator. A locator already seen is a cycle or a diamond.
2. For each locator, spend one read (`request_for_task`, then the bead lookup that already exists). Apply `_may_show` against **this** bead's project and visibility. A failure increments the private count and does not enqueue children. A bead id records `bead:<id>` and does not enqueue children. A read the budget or the clock refuses increments unreadable and does not enqueue children.
3. A task with no bead needs a page when it has rows or attachments, or when step 2 found a showable reference. Assign `linked-<block-id>.md` with the current collision suffix. Pages past 8 files, or past 32 KB once rendered, or whose text still leaks, are `not copied` and their children are not walked.
4. Render every admissible page with the name map in hand. A page names only pages in that admissible set. A reference to the root says `this bead's task`. A reference to a locator already given a page names that page.
5. Upload as today. The root section is rendered after upload and names a direct file only when it arrived. The commit note still starts with "Linked tasks copied from Bob, for context." and lists the attachments that arrived.

An upload that fails after the bytes were rendered can leave a snapshot name with no attachment. That is rare next to the local rejections (size, raw link, cap), which happen before a name is written. The third intro sentence covers the miss. Do not rebuild uploaded bytes to chase it. The root row for a direct task still says `not copied` when its own upload fails, because that row is written after upload.

Privacy is the part the current second hop got wrong. Only a target that passes `_may_show` contributes a title, a bead id, or a filename. A hidden target stays a display string or `[private link]` inside prose that was already going to be shown, and it gets no row. The check uses the root bead's audience at every hop. A public bead does not learn a private grandchild's name because an intermediate task was allowed to see it.

The late check calls the same planner. Files already on the bead count toward the 8, and their names stay taken. New pages follow the running-agent rule already in `late_links`: bead links may be added during the run; snapshot notes wait until the run has ended. Nothing in the late check edits a file or a row it wrote before.

`sase bob mirror` should return each planned file's text next to its name and size. The bytes are already in memory, and the preview is the place Bryan looks. The mirror digest stays on the task body alone.

## Where the work lives

| Repo | Role in this design |
| --- | --- |
| sase-bob | The walk, the page, the late check, `docs/bob-contracts.md` ("Linked tasks" and "Copies of linked tasks"), and `sase bob mirror` |
| bob-cli | One task per read. No closure API |
| sase | Stores the field and the files. A running agent re-reads notes, so new snapshot notes stay off the running path |

The code to extend is `LinkedTaskFinder`, `plan_copies`, `render_linked_tasks`, and the late check's call into `plan_copies`. `test_a_copy_reads_as_the_tasks_own_bead_would` is the spec of today's flattened file. It should change on purpose: a second-hop task with a bead becomes `(bead:…)` and a row, once the fixture actually resolves that task.

Tests worth writing with the existing `LinkWorld`:

- A chain of two non-trivial tasks with no beads produces two files. The first file names the second and does not paste its requirements.
- The middle task has a bead. One row says `bead:<id>`. The task behind that bead is not read and not copied.
- Two parents name one child. One file, and both pages name it.
- A cycle back to the root says `this bead's task`. One file.
- A public bead counts a private grandchild and does not write its title, bead id, or filename.
- Nine direct pages fill the 8 slots before any grandchild file. The ninth direct row says `not copied`.
- A later bead for a copied task adds a root bead link when the link is direct, and the file bytes stay.

Workers should respect `decisions:task-text-stays-live-on-its-bead`, `decisions:live-bead-not-snapshot`, and `decisions:machine-owns-agent-request` (the machine that owns the request still writes). They should not treat `decisions:snapshots-top-the-cabinet-stack` as guidance. Update the contract doc in the same change: replace "Links are followed one step" with this walk, and show a snapshot page that contains a bead row and a snapshot row.

One epic is enough. Two phases keep the review small: first the pure planner and the page, with the unit tests above; then the late check, the mirror text, and the contract doc.

## How to check

Run `sase bob mirror` on a task that links to a non-trivial task with no bead, which itself links to a beaded task and to another non-trivial task with no bead.

- The preview's Linked Tasks section has one row for the direct task, with `snapshot:` and a filename.
- `linked_tasks.files` has two files, and each file's text is in the preview.
- The first file's section names the beaded task with `bead:<id>` and the other task with `snapshot:` and the second filename.
- The first file does not contain the second task's requirements.
- There is no third file, and there is no derived SASE link to the transitive bead.
- Repeat with the grandchild in a private project on a public bead. The first file counts it and does not name it.

## Recommended solution

Extend the snapshot sase-bob already attaches. Walk every reference breadth-first under the current budgets. Write `bead:<id>` and stop when the referenced task has a bead. Otherwise write one `linked-<block-id>.md` page that reads like a small bead, and route that page's references with the same rule. Share one page across parents. Leave the root section one level deep. Do not rewrite pages, do not add SASE links for transitive beads, and do not add a bob-cli or SASE feature to do it.

## Publication

This file is one researcher's design. A canonical edition that explains the shipped behavior belongs in the sase-bob section of `202612/public_repositories.md`, with a contextual link from `docs/bob-contracts.md` beside "Copies of linked tasks." The examples above are synthetic. Cabinet Snapshots and the live-bead rules stay the authorities for their own features.
