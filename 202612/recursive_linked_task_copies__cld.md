# Let copies of linked tasks name their own links

> **Research query:** Should the snapshots of linked tasks on `bob` task beads be recursive, so that every referenced
> task is copied too, with a bead reference used instead of a copy wherever a bead exists? Critique the idea, say
> whether a different approach is better, call out justified changes to the requirements, and end with a recommended
> solution that is intuitive, reliable, and beautiful.

Researcher: cld, for bead `dev-31` (`sase_bob.md#^recursive-bob-task-snapshots`), 2026-12-28. Read at sase-bob
`0707840`, bob-cli `747567317`, and sase `c3bc6d61d4`.

## Bottom line

**Build it, in a bounded form.** Copies exist today, but each one is a dead end: it never says which tasks it links to.
Give every copy a short **Links** list. Each row names a task, then its bead if it has one, else the file that copies it.

- **A bead ends the walk.** It already has its own Linked Tasks section.
- **Past the first step, follow only the links a task holds itself**, not the back-links Bob generates. Otherwise one
  bead can pull in a whole cluster.
- **Fix one slow check first.** The privacy check spends about a second on each linked task that has a `sase` block, on
  work whose result it throws away. Without that, the recursive walk is faster than today's single step.

All of the work is in sase-bob. bob-cli and sase need no change.

## What happens today

`sase-24k` shipped linked tasks on December 24. For each task that a Bob task links to, the bead gets a row. The row
names the linked task's bead, or a file `linked-<block-id>.md` when there is no bead and the task is more than a title.

It follows links **one step only**. The plan listed that as a deliberate change: nothing had checked tasks further away
against the privacy rule, so copies leave their links out. That leaves three gaps:

1. **Managed links vanish.** A copy omits Depends On, Links, and the rest, and does not say so.
2. **Links in the text lose their meaning.** They show what Bob displays, which without an alias is only a note's name.
   All 4 such links in the tasks I checked read that way, for example `sase_bob` and not which task in it.
3. **A title-only task gets no file, even when its link is the whole point.** A bead drafted
   now for `sase.md#^release-train`, the task of `sase-264`, would show this:

   ```text
   this task — mentions → “Should a nightly agent release sase, instead of PR-only mode or a dev branch?”
     ready
   ```

   That task links to `sase-261`, the bead where the question was worked on. The agent is never told.

## What the live vault shows

I crawled the links around every task that has an agent note with a bead, read-only, then ran a prototype built from
sase-bob's own finder, privacy rule, and renderer. Nothing was written to the vault, a bead, or a store.

| Fact | Count |
| --- | --- |
| Tasks with a bead that Bob could read | 182 |
| … that link to another task | 77 |
| Direct links from those: held by the task / generated back-links | 26 / 89 |
| Direct links that lead to a bead / a task with content / only a title | 29 / 17 / 69 |

### How far to walk

"Files" counts linked tasks with content and no bead. The last column asks what happens if no linked task had a bead
yet, which is closer to the moment of dispatch.

| Rule | Most tasks per bead | Most files per bead | Most files if nothing had a bead |
| --- | --- | --- | --- |
| Every link, through beads too | 25 | 4 | 11 |
| Every link, stop at beads | 9 | 4 | 11 |
| **Every direct link, then only links a task holds; stop at beads** | **6** | **2** | **8** |

The first rule puts 11 beads past today's limit of 20 tasks. With no beads, following every link puts 11 beads past
today's limit of 8 files. The recommended rule never passes it.

I also propose files for title-only tasks that lead somewhere. Counting those, the no-beads case reaches 3 direct files
and 10 further ones, and 2 beads pass the limit of 8 further files proposed below. Their last rows would say `not copied`.

### What it buys

The prototype covered 75 beads, those whose project is known on this machine:

| | Today | Recommended |
| --- | --- | --- |
| Files | 17 | 23 |
| … for title-only tasks that lead somewhere | 0 | 4 |
| … for tasks two or more steps away | 0 | 2 |
| Bead references inside files | 0 | 18 |

11 of the 75 beads would get better files. No file came near the 32 KB limit, and none held a raw link.

### What it costs

| All 75 beads | Time |
| --- | --- |
| Recursive, with today's privacy check, Bob reads already cached | 66.8 s |
| Recursive, with the cheaper check, live Bob reads | 15.5 s (slowest bead 1.2 s) |

A whole pass has 30 seconds to read linked tasks, and it holds the ledger lock meanwhile. Today one bead's direct links
alone can take 7.2 s (`bob-cli-18z`).

The cause is `LinkedTaskFinder._routes_public`. It calls `decide_sase_block` but uses only `.route`. That function
settles the route in a cheap first pass, then loads the project's whole macro catalog to work out mode, size, and
stores. Every exit after the first pass returns the same route, so stopping there cannot change the answer. All 168
tasks with a block took 0.1 s that way. The full analysis took 15.1 s for a sample of 14, with the same 14 routes.

## Critique

**The idea is good, but "recursive" is the smaller half of it.** Most of the gain comes from each copy naming its own
links: 18 bead references and 4 rescued tasks. Only 2 beads need a file from further away. Recursion is still right,
because once a copy names its links, following them is the same code. It just does not justify a depth setting, a graph
view, or new storage. sase's decision `corpus-before-mechanism` warns against exactly that.

**Preferring beads is the best part of the request.** A copy is frozen, while a bead keeps its task's text current. The
same rule keeps the walk small.

**"All references" is too broad if taken literally.** Bob mirrors every link, so each task also lists whatever points
at it. Those say what else is interested in the task, not what it needs. Following them turns "context for this task"
into "everything nearby".

**The risks are real but bounded:**

- *Privacy.* Each further step could name a private task on a public bead. The existing rule must run at every step.
- *Noise.* More files tempt an agent to read more. Files stay out of the bead's own rows, so nobody meets them without
  following a link.
- *Harm to direct links.* Tasks further away must never use up the time or file slots of direct ones.

### Other approaches

| Approach | Verdict |
| --- | --- |
| Leave it at one step | Copies stay dead ends. The gaps above are defects, not only missing features |
| Name links inside copies, but never copy further tasks | Very close, and the fallback if scope must shrink. Leaves `not copied` rows for a few lines of saved code |
| One file with every linked task in it | Tidy, and no file can name a missing one. But one refused or oversized task would lose them all |
| List every task in the bead's own section, as a tree | Makes the bead longer for everyone to help a few readers |
| Tell agents to look the task up in Bob | Needs the vault, skips the privacy rule, and leaves nothing for a later audit |
| Create beads for linked tasks | Fills triage with work nobody asked for. The first plan ruled it out too |

## Changes to the request

| You asked for | I recommend | Why |
| --- | --- | --- |
| All references have snapshots | Past the first step, only links a task holds itself: Depends On, Links, and links in its text | Back-links pull in whole clusters. `superseded by` is held by the older task, so an outdated copy still names its replacement |
| Beads preferred over snapshots | Beads **end** the walk | The bead already carries its own links |
| Non-trivial tasks get a snapshot | So does a title-only task that leads to another task | Its link is its content. This widens the `with_content` choice you made for `sase-24k` |
| Recursive | No depth setting, but at most 8 further files per bead, on top of the 8 for direct links | Keeps the worst case small and leaves direct links alone |
| Not mentioned | Links in a copy's text show the task's title and bead | The renderer already does this for the bead's own task |
| Not mentioned | Speed up the privacy check first | It helps today's beads too |
| Not mentioned | No SASE link from the bead to beads further away | They relate to the linked task, not to this one |

## Recommended solution

### What an agent sees

The bead's Linked Tasks section keeps its shape. The row from above gains a file:

```text
this task — mentions → “Should a nightly agent release sase, instead of PR-only mode or a dev branch?”
  ready · snapshot: linked-ref-nightly-release-agent.md
```

The file ends with its links:

```text
Context only. This is a copy of another task and may be out of date.

Should a nightly agent release sase, instead of PR-only mode or a dev branch?
Task: sase.md#^ref-nightly-release-agent · in sase ‹ dev ‹ root
Created: 2026-12-27

Links:
- links to → “Yet another option would be to not do any of that and start using a sase_bob to release to master…”
  in progress · bead:sase-261
```

When the next task has no bead, its row names a file instead. This is `sase-20v`:

```text
Links:
- depends on → “Fix research swarm launches!”
  done · snapshot: linked-fix-research-swarm-launches.md
```

- **Rows drop "this task".** In a file it could mean the copied task or the bead's own. Every row in a copy points
  outward, so the label can come first.
- **The same three endings everywhere:** `bead:<id>`, `snapshot: <file>`, or `not copied`. A title-only task that leads
  nowhere has just its lane, as today.
- **A link back to the bead's own task gets no row**, because the bead already shows that pair. In the text, it reads as
  that task's title.
- **No links, no list.** Such a copy is byte for byte what it is today.

### Rules

1. **Walk breadth first** from the direct links. Go on only from a task that this bead may show and that has no bead.
2. **Check every step against the bead's own project and visibility**, with the existing rule. A hidden task is counted,
   never named, and never walked through.
3. **Visit each task once**, by locator. Choose all file names before writing any file, so two tasks that link to each
   other can name each other's files.
4. **Write a file** when a task has rows, media, or at least one link to show.
5. **Never do worse than today.** Direct links are read and uploaded first, with today's limits. Further tasks have
   their own 8 files and their own 15 seconds. If a Links list would push a copy past 32 KB, drop the list and keep the
   copy.
6. **Say what is missing.** A task past a limit reads `not copied`. The bead's section is written after the uploads, so
   if a further file fails to arrive, it adds: `linked-x.md, named in a copy, did not arrive.`
7. **Copies stay frozen.** Nothing refreshes them, and a redo makes new ones.

`linked_tasks.enabled: false` still turns everything off. No new setting is needed.

### Work, in order

1. **Speed.** Split the route part out of `decide_sase_block` and use it in `_routes_public`. Remember each Bob read and
   privacy answer for the length of a pass. This ships alone.
2. **Links in copies.**
   - `linked_tasks.py`: the walk.
   - `linked_copies.py`: names first, then text, passing `bound_beads` and `linked_titles` to the renderer.
   - `linked_section.py`: the shorter row.
   - `store.py`: direct files first, and the line about a missing file.
   - Dispatch, redo, claim, and `sase bob mirror` then share it. The mirror lists each further file under the file that
     names it.
   - Update "Links are followed one step" and the copy rules in `docs/bob-contracts.md`, and `docs/dispatch.md`.
3. **Late links.** A note added after dispatch gets the same copies.
   - Add a `via` column to `linked_targets` (ledger v20) that marks files from further away. Without it, a later direct
     link to such a task looks already known and gets no row, and further files use up the limits for direct ones.
   - When that direct link arrives, its row names the file that is already on the bead.

### Tests that matter most

- Two tasks that link to each other, a link back to the bead's own task, and one task reached by two paths.
- A private task in the middle on a public bead: counted, not named, and nothing behind it appears.
- A public task that links to a private bead: no ID and no title.
- A back-link two steps away adds nothing.
- A bead with 8 direct files still gets all 8 when further tasks exist or the further time runs out.
- A further file that fails to upload: the bead is drafted, and its section says so.
- A direct link added later to a task that was already copied from further away.
- The route-only check gives the same answer as the full one, including for `+project` and `#for`.

### How to check the result

- `sase bob mirror 'sase.md#^release-train'` lists files for the two title-only reference tasks, naming `bead:sase-25w`
  and `bead:sase-261`.
- `sase bob mirror 'done/sase_bob_done.md#^fix-sase-bob-images'` lists `linked-fix-research-swarm-launches.md` under
  `linked-fix-sase-bob.md`.

### Watch out for

- **`dev-2z` changes the same section.** Its research proposes moving some reference tasks out of Linked Tasks into a
  section for reports. Whichever lands second should re-check the `sase.md#^release-train` example.
- **sase-bob's CI on `main` is already red.** Of the last five runs, four failed and one was cancelled. Record the
  failing tests before starting.

## Confidence and limits

- **High:** how the code works today, that the route is settled in the first pass, and that beads should end the walk.
- **Medium:** the limit of 8 further files. Today's beads need 1 at most. It falls short only for 2 beads in the no-beads
  case. All of this is one vault on one day.
- **Not measured:** upload time for the extra files, and whether agents open copies at all. I would build this anyway,
  because it is small and fixes real gaps, but I would not go further without that evidence.
- The counts treat tasks as they are now. Some had no bead when the bead linking to them was drafted, which is why the
  table also shows the case with none.
