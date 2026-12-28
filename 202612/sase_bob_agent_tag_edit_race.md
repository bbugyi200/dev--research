# Untagging a Bob task to edit its `sase` block can silently freeze it

[bobs-org/sase-bob](https://github.com/bobs-org/sase-bob/blob/9b63322/src/bob_sase/draft.py) · 2026-12 · Public research edition

> **Question (`bead:dev-2w`):** Why hasn't "Fix sase-bob integration!" (`bead:dev-2v`)
> been assigned to an agent yet? Is it because I modified its `sase` block after adding
> the `#agent` tag?
>
> *Checked Dec 27, 2026, about 7:05–7:15 PM EST. All times are EST.*

## Answer

**Your hunch is right, but about the task in `dev-2v`'s screenshot, not `dev-2v` itself.**

| Task | What happened | State when checked |
| --- | --- | --- |
| **The pictured task** (private project) | You removed `#agent`, edited the block, and tagged it again. The dispatcher had already reserved the first version. | **Stuck.** Held as `task changed` since 18:38:58, with no agent |
| **`dev-2v`** | Nothing went wrong. Its block never changed after it synced. | **Assigned.** Linked at 19:02:55, 2 min 25 s after its first sync, then queued for a free agent slot |

You wrote the question within seconds of creating `dev-2v`, before the dispatcher had
seen either task.

## What happened to the pictured task

![Why did the pictured task never get an agent?](sase_bob_agent_tag_edit_race__race.png)

*Figure 1. The tag came off 10 seconds before the dispatcher reserved the task, but that
edit arrived 5 seconds too late. The new tag then joined the frozen request.*

- **Removing the tag caused the hold.** The block edit synced 16 seconds after the hold.
  It would have caused one too, because a request only launches with the exact block it
  reserved.
- **Tagging again can't fix it.** A held request still counts as live, so the new tag
  joins it instead of starting a new one.
- **Nothing tells you.** The note gets no 🤖 link and no ⚠️ row. `sase bob preview` still
  says `✓ allowed`, and `sase bob doctor` reports 0 errors. Only the `held` count in
  `sase bob dispatch status` hints at it.

## Get it moving

1. **Give the task a new block ID**, such as `^my-task-2`, and keep `#agent`. The
   dispatcher then treats it as a new task and uses the current block. Update any links to
   the old ID.
2. **Close the old bead as canceled.** Otherwise it goes to triage 24 hours after the
   hold, and approving it there would run the work a second time with the old recipe.

These don't work: tagging again, undoing the edit, or launching by hand with `#bob(...)`,
which is refused while the old request is live.

## Avoid it next time

![Is it safe to edit the sase block after tagging?](sase_bob_agent_tag_edit_race__edit_window.png)

*Figure 2. Only the middle stage is dangerous, and the note doesn't show when it starts.*

**Finish the block first, then add `#agent`.** If you've already tagged the task, wait for
the 🤖 link before you touch the block. An edit between the link and the launch still holds
the request, but the agent note then says so. Changing only the task's text is safe at any
stage.

## Suggested fix for `dev-2v`

1. **Let a new tag replace a request that never launched.** When a tag returns on a
   request held as `task changed` before its claim, drop that request, cancel its unused
   bead, and reserve the task again with the current block.
2. **Show the hold.** Until then, write a row such as `⚠️ AGENT: the task changed while it
   was being picked up`, and have `sase bob preview` report it.

The first removes the trap. The second is smaller and would have answered this question in
the note.

## How sure is this?

- **Records:** the dispatch ledger, dispatch logs, and vault history agree on every time
  in Figure 1.
- **Replay:** I ran the same sequence through sase-bob's own intake, draft, and claim code
  with its test fakes, on both the deployed version (`7532733`) and the latest
  (`9b63322`). All 6 checks passed on each: the silent hold, a hold from a block edit alone,
  a safe edit before the reservation, a safe title edit, no recovery from undoing the edit,
  and recovery with a new block ID.
- **Stage lengths:** the 19–48 s in Figure 2 comes from 23 launches over 7 days. "Roughly
  the next minute" is an estimate: from reservation to launch approval, which comes just
  after the link, took 17–99 s (median 37 s).
- **Not tested:** I didn't change the stuck task, so the recovery steps are proven in the
  replay, not on the live task.
- **How common:** this is the only one of 61 requests so far held as `task changed`.

## Sources

- sase-bob at `9b63322`:
  [`draft.py`](https://github.com/bobs-org/sase-bob/blob/9b63322/src/bob_sase/draft.py)
  (the claim check that holds the request),
  [`intake.py`](https://github.com/bobs-org/sase-bob/blob/9b63322/src/bob_sase/intake.py)
  (`_decide` and `_join`),
  [`launch_gate.py`](https://github.com/bobs-org/sase-bob/blob/9b63322/src/bob_sase/launch_gate.py)
  (which holds resume, and the 24-hour handoff),
  [`claim.py`](https://github.com/bobs-org/sase-bob/blob/9b63322/src/bob_sase/claim.py)
  (`active_generation`), and
  [`docs/dispatch.md`](https://github.com/bobs-org/sase-bob/blob/9b63322/docs/dispatch.md).
- Related: [SASE blocks: a user's guide](sase_blocks_user_guide.md) ·
  [All topics](public_repositories.md)

<details>
<summary>Mermaid source: Figure 1</summary>

```mermaid
---
title: "Why did the pictured task never get an agent?"
accTitle: "Race between removing the agent tag and the dispatcher reserving the task"
accDescr: "The tag was removed on the Mac ten seconds before the dispatcher reserved the task, but the removal arrived five seconds after. The request was held as task changed, and the later re-tag joined that held request."
config:
  sequence:
    messageMargin: 24
    actorMargin: 60
    noteMargin: 8
    width: 130
---
sequenceDiagram
  autonumber
  participant M as Your Mac
  participant D as Dispatcher
  participant R as Request record
  M->>D: 18:38:00 add agent tag<br/>(arrives 18:38:10)
  Note over M: 18:38:37<br/>remove tag to<br/>edit the block
  D->>R: 18:38:47 reserve task,<br/>draft its bead
  M->>D: tag removal<br/>arrives 18:38:52
  rect rgb(253, 236, 236)
  D->>R: 18:38:58 tag is gone:<br/>HELD, "task changed"
  M->>D: 18:39:14 edited block<br/>(arrives 18:39:34)
  M->>D: 18:39:47 tag again<br/>(arrives 18:40:08)
  D->>R: 18:40:32 re-tag joins<br/>the same held request
  end
  Note over M,R: No agent link and no warning row in the note.<br/>Nothing releases the hold for 24 hours.
```

</details>

<details>
<summary>Mermaid source: Figure 2</summary>

```mermaid
---
title: "Is it safe to edit the sase block after tagging?"
accTitle: "Effect of editing the sase block at each stage after tagging"
accDescr: "Editing before the task is reserved is safe. Editing after it is reserved but before the agent link appears holds the request silently. Editing after the agent has started does not stop the run, which keeps the old recipe."
config:
  flowchart:
    rankSpacing: 30
    nodeSpacing: 36
    wrappingWidth: 260
---
flowchart TD
  S1["`**1. Settling**<br/>first 19-48 s after the tag syncs`"]
  S2["`**2. Reserved, no link yet**<br/>roughly the next minute`"]
  S3["`**3. Running**<br/>linked, and the agent has started`"]
  E1["`**Safe**<br/>the clock restarts`"]
  E2["`**Stuck, silently**<br/>held as 'task changed'`"]
  E3["`**Run continues**<br/>on the old recipe`"]
  S1 -->|"no edits"| S2
  S1 -->|"edit or untag"| E1
  S2 -->|"no edits: link, launch"| S3
  S2 ==>|"edit or untag"| E2
  S3 -->|"edit"| E3
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class S1,S2,S3 focus
  class E1,E3 outcome
  class E2 risk
```

</details>
