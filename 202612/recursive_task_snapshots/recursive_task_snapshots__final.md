# Let a copied Bob task show what it links to

[Copy planner](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_copies.py) · 2026-12 · Design proposal

> **Question:** Should the copies of linked tasks on a `bob` task bead be recursive, with a bead reference used instead
> of a copy wherever a bead exists? Is it a good idea, what would you change, and what is the best way to build it?

## Verdict

**Build it, but as sections inside the files a bead already gets, not as more files.**

- **The gap is real.** A copy drops its task's Depends On and Links lines without saying so. A link in its text can
  show only a note's name, even when the linked task has a bead.
- **Naming beads is most of the value.** Of 183 dispatched tasks I could read, 11 would get better copies today. They
  gain 18 bead references, but only 2 copies of tasks further away.
- **It fits the current limits.** It needs no new setting, no ledger change, and no work in bob-cli or sase.

## What the agent would see

The example is invented. The bead's own row keeps its shape:

```text
this task — links to → “Review the card layout”
  ready · snapshot: linked-layout.md
```

Today that file ends after the first task's text. It would become:

```text
Context only. This is a copy of another task and may be out of date.
Tasks it links to are copied below, marked §.

Review the card layout
Task: theme.md#^layout · in theme
Created: 2026-12-20

Requirements:
1. [ ] Use the spacing in “Spacing guide” (bead:design-9)

Links:
- mentions → “Spacing guide”
  done · bead:design-9
- depends on → “Check contrast in dark mode”
  ready · copied below as §1

---

§1 · Check contrast in dark mode
Task: theme.md#^contrast · in theme
Created: 2026-12-21

Requirements:
1. [ ] Compare the two disabled states

Links:
- superseded by → “Audit every disabled state”
  in progress · bead:design-14

1 more linked task is private and is not shown.
```

- **One file answers the question.** The reader never has to find a second file.
- **Each row ends in one of four ways:** `bead:<id>`, `copied below as §1`, `not copied`, or nothing when the title says
  it all. A link back to a task already in the file points to it (`§1`, or `top of this file`).
- **Rows don't say "this task".** Inside a copy that could mean either task. Every row points outward, so the label can
  come first.
- **No links, no change.** Such a copy stays byte for byte what it is today, and the second intro line appears only when
  there are sections.

**What does a copy say about each task it links to?**

```mermaid
---
title: "What does a copy say about each task it links to?"
accTitle: "How a link inside a copied task is written"
accDescr: "Three questions decide whether a linked task is only counted, named by its bead, named by title, or copied once as a section whose own links are followed the same way."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 12
    wrappingWidth: 260
---
flowchart TD
  LINK["`**One link in the copied task**`"]
  SHOW{{"`**May this bead show it?**`"}}
  BEAD{{"`**Does it have a bead?**`"}}
  MORE{{"`**Is there more to say?**`"}}
  COUNT["`**Count it**<br/>Never name it`"]
  NAME["`**Name the bead**<br/>Stop there`"]
  TITLE["`**Title and status**<br/>Nothing to copy`"]
  COPY["`**Copy it once**<br/>Section in this file`"]
  LINK --> SHOW
  SHOW -->|No| COUNT
  SHOW -->|Yes| BEAD
  BEAD ==>|Yes| NAME
  BEAD -->|No| MORE
  MORE -->|No| TITLE
  MORE -->|Yes| COPY
  COPY -.->|"each link it holds"| SHOW
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class LINK focus
  class SHOW,BEAD,MORE decision
  class COUNT,NAME,TITLE,COPY outcome
```

*A bead always wins over a copy and ends the walk. A task without one is copied once, and its own links get the same
three questions. Rendered at 722 × 824 px, 90% scale on a PDF page.*

## Is it a good idea?

**For it**

- **Agents do open copies.** One machine's ledger records 7 copies on 5 beads. Its session logs show an agent opening a
  copy on all five.
- **Preferring beads is the best part of the request.** A bead keeps its task's text current while a copy is frozen, and
  stopping there keeps the walk small.
- **An outdated copy can name its replacement.** The older task holds the `superseded by` link, so the copy would show it.

**Against it**

- **Recursion itself helps rarely.** It adds 2 copies across 183 tasks today. That doesn't justify a depth setting, a
  graph view, or new storage.
- **"All references" is too much if taken literally.** Bob mirrors every link, so a task also lists everything that
  points at it. Following those pulls in whole neighbourhoods.

I crawled the live links around every dispatched task, read-only. 79 of the 183 link to another task. "No beads" treats
every linked task as not dispatched yet, which is the worst case at the moment of dispatch.

| Past the first step, follow… | Copies of further tasks today | Most tasks read for one bead, today / no beads | Beads past the limit of 20 reads, no beads |
| --- | --- | --- | --- |
| Every link | 26 | 9 / 25 | 11 |
| Every link except back-mentions and `recurred from` | 22 | 9 / 22 | 5 |
| **Only links the task holds itself** | **2** | **6 / 13** | **0** |

## Why sections and not more files

Three of the four researchers proposed one file per task. I recommend the fourth's layout, one file per direct link. I
rendered both with sase-bob's own renderer:

| | One file per task | One file per direct link |
| --- | --- | --- |
| Files, today / no beads | 23 / 100 | 21 / 46 |
| Most files on one bead, no beads | 12, over today's limit of 8 | 3 |
| Largest file, no beads (limit 32 KB) | 4 KB | 11 KB |
| Task text repeated across files, no beads | none | 3 times |
| A file can name one that never arrived | yes, so it needs ordering, re-rendering, or a warning | no |
| A further task linked directly later | needs a new ledger column to be noticed | just works |

- **Sibling names lead nowhere.** Each attachment opens from a folder of its own, so `linked-b.md` written inside
  `linked-a.md` is not a path the agent can follow.
- **Second files get skipped.** On the two beads with two copies, the one session I found for each opened only one.
- **The real risk has a cheap answer.** One refused section could cost the whole file. So if the full file is refused or
  too long, fall back to exactly the copy made today.

## Changes to your request

| You asked for | I recommend | Why |
| --- | --- | --- |
| Every reference gets a snapshot | Past the first step, only links the task holds itself: Depends On, Links, and links in its text | See the first table |
| Recursive snapshots | Sections in the direct link's file | See the second table |
| Beads preferred over snapshots | A bead also **ends** the walk | That bead lists its own links, if it was drafted since linked tasks shipped on December 24 |
| Only non-trivial tasks are copied | A title-only task also gets a file when it links onward | Its link is its content. 4 of 69 direct title-only links do this today |
| *Not mentioned* | Make the privacy check fast first | It is the slowest part, and it slows today's beads too |
| *Not mentioned* | The bead's own section stays one step deep, with no SASE links to further beads | Those relate to the linked task, not to this one |

## How to build it

All the work is in sase-bob and fits one plan with two steps.

### 1. Make the privacy check fast (ships alone)

[`_routes_public`](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L420-L436)
runs the full analysis of a linked task's `sase` block but uses only its route. The
[route is settled in a first pass](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/sase_block.py#L394-L456),
and every later exit returns that same route. I timed the first pass at 6 ms per block and the second at about 2.6 s on
a busy machine.

- Split out the first pass and use it here. In the `cld` researcher's prototype, this cut a recursive pass over 75 beads
  from 67 to 16 seconds.
- Remember each Bob read for the length of a pass.
- Look up a task's bead with the agent links in the record just read, not those in the older record that linked to it. A
  bead made in between is then found, so the copy isn't made and the bead's privacy is checked.

### 2. Add links and sections

1. **Walk separately from
   [`find`](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L299-L325).**
   Live updates call `find` after every edit and
   [never use the copies](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/live_updates.py#L546).
   Only dispatch, redo, claim, the late check, and `sase bob mirror` should walk further. Let live updates skip planning
   copies altogether.
2. **Go breadth first, visiting each task once per file.** Drop back-links *before* choosing the strongest link between
   two tasks. Otherwise a labelled back-link hides a real mention.
3. **Check every step against this bead's project and visibility,** with the
   [existing rule](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L394-L418).
   A hidden task is counted, never named, and never walked through.
4. **Render with what exists.** Pass the shown beads and titles to
   [the renderer](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/mirror.py#L608-L651),
   which already writes `“title” (bead:id)`. Share the status and bead part of a row with
   [`task_row`](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_section.py#L92-L107).
   Whole notes on the task's own Links line get a plain row, as on the bead.
5. **Name a file whenever one arrived.** `task_row` must look for the file first, so a title-only task can show one. If
   that file fails, the row reads as it does today.
6. **Keep the wiring.** The late check records only direct links, so it needs no ledger change. Keep the walk's result
   out of `LinkedTasks`, or further beads would become SASE links of this one.
7. **Show it before dispatch.** `sase bob mirror` prints each file's name and size today. Print its text too.
8. **Update** ["Links are followed one step"](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/docs/bob-contracts.md#L390-L397),
   the copy rules below it, and `docs/dispatch.md`.

### Limits: never worse than today

| Limit | Value |
| --- | --- |
| Tasks read for one bead | 20, as today. Direct links go first |
| Time | 10 seconds per pass for further tasks, inside today's 30. The rest stays reserved for direct links |
| Files and size | 8 files of 32 KB, as today |
| File too long | Drop the last sections first (`not copied`), then all of them, then use today's copy |
| Store refuses the file | Try today's copy once, through the same secret scan |
| Changes after the copy | None. Copies stay frozen, and a redo makes new ones |

`linked_tasks.enabled: false` still turns everything off.

### Tests that matter most

- Two tasks that link to each other, one task reached by two paths, and a link back to the bead's own task (no row).
- A private task in the middle on a public bead: counted, not named, and nothing behind it is read or shown.
- A public task that links to a private bead: no ID and no title.
- A labelled back-link and a real mention between the same two tasks: the mention is followed.
- A bead in the middle: named, and nothing behind it is read.
- A file one byte over 32 KB, and a refused section: the direct copy still arrives, and no row points to a missing §.
- A copy without links is unchanged. The
  [current golden test](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/tests/test_linked_copies.py#L85-L164)
  changes on purpose, because its task links to a bead.
- A further task that is linked directly later gets its own row and file.
- A live update reads no further tasks. The mirror digest doesn't change.

### How to check the result

Run `sase bob mirror` on a task that links to a task with no bead, which itself links to one task with a bead and one
without. The preview should list one file. Its text should name the bead and hold one § section.

## Open questions, with defaults

| Question | Default |
| --- | --- |
| Show further tasks as a tree in the bead's own section? | No. Every worker would pay for text that few need |
| Add a depth setting? | No. The limit of 20 reads already bounds it |
| Add a batch read to bob-cli? | Not yet. A read took 0.27 s (median), and today no bead needs more than 6. Revisit if passes hit the time limit |
| Update copies when a linked task changes? | No. The first line already says they may be out of date |
| Tell workers which command opens a copy? | No. Agents managed it on all five beads without help |
| Hide the words of a link to a private task? | No change. Copies already show what Bob displays, and the contract says so |
| If the scope must shrink? | Keep step 1 and the Links lists, and drop the sections. That keeps all 18 bead references |

## Watch out for

- **Another plan changes the same rows.** [Show a Bob task's research reports on its
  bead](../bob_task_report_links/bob_task_report_links__final.md) adds report references to them. With one shared row
  helper, copies get those too, whichever lands first.
- **sase-bob's CI is already red.** Seven of the last eight runs on `main` failed and one was cancelled. The failures I
  saw were in the planning-swarm tests, which this work doesn't touch. Record them before starting.
- **A separate small bug.** If the store accepts a copy but refuses the note that attaches it, the ledger still records
  the file as attached. Give it its own bead.

## Confidence and limits

- **High:** how the code works today, the speed fix, and stopping at beads.
- **Medium:** sections over files. The size and count results are clear, but the reading evidence is five beads on one
  machine.
- **Not measured:** how much the extra context improves an agent's work.
- My counts skip the privacy check, so they are upper bounds. The `cld` researcher's prototype did check privacy, on the
  75 beads whose project it knew. It went from 17 files to 23, with one file per task.

## Sources

- Researcher reports: [cdx](recursive_task_snapshots__cdx.md) (sections, link direction, fresh agent links),
  [cld](recursive_task_snapshots__cld.md) (live counts, speed fix, short rows),
  [grk](recursive_task_snapshots__grk.md) (preview text, one-step bead section), and
  [gem](recursive_task_snapshots__gem.md) (live-update waste, limits elsewhere in SASE).
- Code read at sase-bob `0707840`, bob-cli `7475673`, and sase `c3bc6d6`.

[sase-bob studies](../public_repositories.md#bobs-orgsase-bob) · [All topics](../public_repositories.md)
