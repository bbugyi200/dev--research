# Why did dev-4g ask you to approve its launch?

2026-12-30 · bead `dev-4h`

## Short answer

- **You're right: it should have launched by itself.** Automatic launches are on, and Bob had already approved this one.
  A bug made Bob withdraw that approval.
- **What went wrong:** a SASE update restarted SASE while Bob was saving `dev-4g`. The bead was saved in one copy of the
  bead store but not shared with the others. When Bob next looked, it couldn't find the bead, took that to mean "the bead
  changed", and asked you.
- **"Swarms in SASE Blocks" won't fix this.** It's a separate, medium-sized bug in `sase-bob`, which I filed as
  **`dev-4i`**. I'd fix it first.

![Timeline: dev-4f is shared at 15:31:28 and launches by itself at 15:32:10. dev-4g is created at 15:31:36 during a SASE restart and is not shared until 15:33:43. Bob withdraws its approval at 15:33:12 and asks for a person at 15:34:38](bob_launch_lost_auto_approval__timeline.png)

*Figure 1. You tagged both tasks together. `dev-4f` was shared just before the restart cut off `dev-4g`.*

You clicked Launch at 15:41, so the bug cost about 7 minutes. `dev-4g` has since finished and needs nothing more.

## Why Bob couldn't recover by itself

There are two mistakes, and fixing either one would have avoided this gate:

1. **Bob didn't finish sharing the bead.** After the restart, Bob found the half-saved bead and carried on without
   sharing it. It already has a step for this, but runs it only for tasks that use `#for`.
2. **Bob treats "can't find it" as "it changed".** SASE itself waits and looks again in this case. Bob withdraws the
   approval, and SASE never renews a withdrawn approval, so only your click could start the agent.

```mermaid
---
title: "Bob is about to launch. Can it find the bead?"
accTitle: "What Bob does when it cannot find a bead before launch"
accDescr: "A bead that is found unchanged launches by itself. A changed bead is held. A missing bead loses its approval today; the proposed fix keeps the approval and looks again."
config:
  flowchart:
    rankSpacing: 40
    nodeSpacing: 34
    wrappingWidth: 260
---
flowchart TD
  Q{{"`**Can Bob find it?**`"}}
  HOLD["`**Held for you**<br/>The right answer`"]
  BAD["`**Approval withdrawn**<br/>You must click Launch`"]
  WAIT["`**Approval kept**<br/>Bob looks again`"]
  GO["`**Launches by itself**`"]
  Q -->|"yes, but it<br/>changed"| HOLD
  Q -->|"no<br/>(today)"| BAD
  Q -.->|"no<br/>(proposed)"| WAIT
  Q -->|"yes,<br/>unchanged"| GO
  WAIT -.->|"found"| GO
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class Q,HOLD decision
  class GO,WAIT outcome
  class BAD risk
  class WAIT proposed
```

*Figure 2. The fix changes one branch: a bead that Bob can't find keeps its approval while Bob looks again.*

## How often does this happen?

**3 of the 169 launches approved automatically since 19 December** ended this way: `sase-24w` and `sase-24x` on
26 December, and `dev-4g` today. The first two had no restart. Their beads were shared normally, but Bob was probably
using a list of beads it had read a few seconds too early. The second fix covers that case too.

## What to do

**1. Approve `dev-4i` when SASE asks about it.** It covers both fixes and their tests.

**2. Decide about large swarms when you review the `dev-4f` plan.** Three of its four research drafts would add a *new*
approval for any block that starts more than eight agents. I'd keep that one, because it guards against an expensive typo.
If you want no approvals at all, say so in the plan review.

After the fix, Bob should ask before a launch only in these cases:

| When                                                 | Why it asks                                            |
| ---------------------------------------------------- | ------------------------------------------------------ |
| The `sase` block contains `$(...)`                   | It would run a shell command, so Bob always asks       |
| The task, its bead or your settings really changed   | The approval was for something else                     |
| A launch has been held for 24 hours                  | Bob hands it to the normal triage question             |

Approving a *plan* is separate, and still happens for tasks that use `#plan`.

## What I checked, and what I didn't

- **Checked:** Bob's launch records, the service logs and the bead's history on athena. Nothing wrote to the `dev-4g` bead
  between its creation and your click. Its sharing log stops partway, and GitHub first received the bead at 15:33:43.
- **Reproduced:** in `sase-bob`'s own test setup, one failed lookup turned an approved launch into a manual one. A store
  that couldn't be read at all kept its approval.
- **Inferred:** the logs don't say which copy of the store Bob read at 15:33. A copy without `dev-4g` is the only
  explanation I found that fits. The cause of the 26 December cases is also my best reading, not proven.
- **Not done:** I changed no code. I searched the four swarm drafts for anything about launch approval, but did not
  review them in full.

<details>
<summary>Where this is in the code</summary>

All `sase-bob` links are to commit `b56aa12`.

- Sharing is skipped unless the task uses `#for`:
  [`draft.py`](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/draft.py#L1475-L1479)
- A missing bead becomes `bead changed`:
  [`launch_gate.py`](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/launch_gate.py#L1302-L1309)
- Bob withdraws the approval:
  [`harvest.py`](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/harvest.py#L1406-L1411)
- The next pass asks a person:
  [`launch_gate.py`](https://github.com/bobs-org/sase-bob/blob/b56aa123ed40d2d6e81b570cd450f67037689b38/src/bob_sase/launch_gate.py#L683-L765)
- The rule is described under
  [Approved launch](https://github.com/bobs-org/sase-bob/blob/main/docs/dispatch.md#approved-launch).

</details>
