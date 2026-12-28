# Why didn't the MacBook pick up your bob-cli question?

2026-12-28 · bead `dev-38` · state as of 18:14 New York time

> **Question:** Why was the "depends on / blocks" question not picked up by sase-bob on my MacBook yet?

## Short answer

**The Mac did pick it up, at 16:35, but it can't start any bob-cli task.** Before it starts an agent, it has to open
bob-cli's beads. It does that in a spare copy of the repo, and that copy has been broken since 2 December.

On that day the main bob-cli clone on the Mac was deleted and cloned again. The spare copy was borrowing git data from
the old clone, so four of its old branches now point at commits that no longer exist. Every `git fetch` there fails.

**You saw no warning because sase-bob hides this failure.** It puts the task off, tries again about once a minute, and
reports that all is quiet.

## Get it running

Pick one:

1. **Repair the Mac (recommended).** This also fixes every later bob-cli task there. Run it on the Mac:

   ```bash
   cd ~/"Library/Application Support/sase/workspaces/bobs-org/bob-cli/bob-cli_10"
   git remote prune origin && git fetch origin
   ```

   The Mac should then start the task by itself within a few minutes. You don't need to tag it again.

2. **Change `@mac` to `@apollo` on the task.** You did this with the next bob-cli task at 18:06, and apollo picked it up
   at 18:07.

I tested the repair on a throwaway copy: the fetch failed before it and worked after it. I haven't run it on the real
one, so the task is still stuck.

## What happened today

![Timeline of 28 December. Three other Mac tasks started 2 to 3 minutes after their tag arrived. This question was tagged at 16:34 and had 96 failed tries by 18:12. The next bob-cli task was stuck too, until it moved to apollo at 18:06 and was picked up at 18:07.](mac_bob_task_not_picked_up__timeline.png)

*The Mac was awake and working. Only bob-cli tasks got stuck, and these two are the first it has been given.*

## Why it got stuck

```mermaid
---
title: "Where did your task get stuck on the Mac?"
accTitle: "Why the Mac never started the task"
accDescr: "On 2 December the main bob-cli clone was deleted and cloned again. Four branches in SASE's spare copy lost their commits, so every fetch there fails. On 28 December the Mac reserved the task, but could not open the bob-cli beads, because that needs a fetch. It put the task off without a warning and tried again, so no agent started."
config:
  layout: dagre
  flowchart:
    rankSpacing: 30
    nodeSpacing: 40
    wrappingWidth: 280
---
flowchart TB
  A["`**2 Dec: main clone replaced**<br/>deleted, then cloned again`"]
  B["`**4 old branches break**<br/>in SASE's spare copy`"]
  C["`**Every git fetch fails**<br/>in that spare copy`"]
  T["`**28 Dec: you tag it @mac**<br/>16:34`"]
  R["`**The Mac reserves it**<br/>16:35`"]
  S{{"`**Do bob-cli's beads open?**`"}}
  D["`**Put off, no warning**<br/>status says quiet`"]
  L["`**Agent starts**<br/>never reached`"]
  T --> R
  R --> S
  A -->|"commits gone"| B
  B --> C
  C ==>|"opening needs a fetch"| S
  S -->|"No"| D
  D -->|"try again"| S
  S -.->|"Yes"| L
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3
  class T,R,S focus
  class A,B,C,D risk
  class L muted
  class L proposed
```

*The broken spare copy makes the answer "No" every time, so the task goes round the loop on the left and never reaches
an agent.*

## How I know

| What I checked | What it showed |
| --- | --- |
| The Mac's dispatch records | The task was reserved at 16:35:50 and still is. Every pass reports one store that failed to open |
| `git fetch` in the spare copy | `fatal: bad object refs/remotes/origin/ci/precommit/0a64…` |
| The Mac's shell history | `rm -rf bob-cli` on 2 December at 18:49:50, then `git clone` at 18:50:15 |
| Another job that uses the same copy | The same git error 650 times, first on 3 December at 04:25 |
| All 55 SASE git copies on the Mac | Only this one is broken. Athena (311) and apollo (164) have none |

**It wasn't any of these:** the Mac being asleep, vault sync, the `@mac` tag, or dispatch being off. All four were fine.

## Why nothing warned you

| Where you might look | What it says | Why it misses the problem |
| --- | --- | --- |
| The task in Obsidian | Nothing | A put-off task gets no warning line |
| `sase bob dispatch` | `reserved 2`, `reason=quiet` | A failed store doesn't count as an error |
| `sase bob doctor` | 0 errors | It never checks whether the stores open |
| `sase bob scan --dry-run` | "would launch" | It doesn't open the store |
| `sase workspace repair -n` | "in sync" | It doesn't look for missing commits |

## Fixes I filed

- **`dev-3a` (sase-bob):** warn on the task, and in `doctor`, when a project's beads won't open. Do this one first,
  because it covers any cause.
- **`dev-39` (sase):** when a spare copy has dead branches, remove them and fetch again.

Until `dev-39` is done, deleting and re-cloning a project's main clone can cause this again.

## In the code

- sase-bob [puts the task off](https://github.com/bobs-org/sase-bob/blob/957d0c5218ea0c677f8d5e24a754de962ed4cae6/src/bob_sase/draft.py#L2063)
  and [calls the pass quiet](https://github.com/bobs-org/sase-bob/blob/957d0c5218ea0c677f8d5e24a754de962ed4cae6/src/bob_sase/tick.py#L674).
- sase [fetches without removing dead branches](https://github.com/sase-org/sase/blob/3ac0a510de77117c1f9fc8d513e57fbbfb1b9b07/src/sase/workspace_provider/_lease_git.py#L181)
  and [doesn't try another copy](https://github.com/sase-org/sase/blob/3ac0a510de77117c1f9fc8d513e57fbbfb1b9b07/src/sase/workspace_provider/lease.py#L147)
  when that fails.

The Mac runs slightly older versions of both. I checked that they behave the same way.
