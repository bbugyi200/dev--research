# What does "Held · athena · launch unproven" mean?

2026-12-29 · bead `dev-3y` · about the task "Fix sase-27o!" (run bead `sase-27p`)

## Short answer

- **What it means:** SASE on athena tried to start the agent and found no sign that one ever ran. It parked the task
  rather than risk starting two agents.
- **Why it happened:** the task's `sase` block has both `%m:gpt-6.3-astra` and `#grill:agy/gemini-4-neon-xhigh`. SASE
  wrongly read the `#grill` reviewer as a second model for the worker, and refused to launch.
- **What to do:** release the failed launch, drop the run, change the block, and tag the task again.
  [The steps are below](#how-to-fix-it). It won't recover by itself.

![The chip has three parts: Held is the state, athena is the machine, and launch unproven is the reason](held_launch_unproven__chip.png)

*Figure 1. The chip gives a state, a machine and a reason. It does not give the actual error.*

## Why it happened

![Timeline: the launcher ran from 13:25:12 to 13:25:19 and exited with an error, and the chip changed from Queued to Held at 13:26:02](held_launch_unproven__timeline.png)

*Figure 2. The launcher stopped with an error before it started an agent. The start of "Queued" is approximate.*

The launcher's log on athena has one line:

```text
Error: SASE block for task sase-27p specifies both %model directive and a model-setting macro
```

**Your block was reasonable; this is a SASE bug.** `#grill` takes reviewer models, but SASE treats any macro argument of
type `model` as the worker's own model. Two settings for one worker is an error, so it stopped.

Bob then saw a launch that had ended with no agent. A failed launcher doesn't prove that nothing started, so Bob holds the
task until a person decides. Here the log settles it: no agent was started.

## How to fix it

**1. Release the launch, then drop the run.** Use an ordinary terminal on athena. SASE and Bob refuse these commands from
an agent, so I could not run them for you.

```bash
sase bead approved-launch resolve sase-27p
bob agents drop -a sase-27p
```

**2. Wait for `sase-27p` to close.** Check with `sase bead show sase-27p`.

**3. Replace the task's `sase` block.** This keeps both of your model choices by asking for the review in words:

```text
%q:6 #for:sase-27o %m:gpt-6.3-astra #plan
Don't propose your plan yourself. Once it validates, use `/sase_handoff` to have it
reviewed by `agy/gemini-4-neon-xhigh`. The reviewer should make only improvements it has
high confidence in, use `/sase_var` to set `grill_notes` to a JSON list of one-line strings
saying what it changed and why (`[]` if nothing), and then propose the plan.
```

**4. Add `#agent` to the task again.** Leave the old 🤖 link on the line, because Bob needs it to accept a second run.

The order in step 1 matters:

```mermaid
---
title: "Why resolve before you drop?"
config:
  flowchart:
    rankSpacing: 28
    nodeSpacing: 40
    wrappingWidth: 260
---
flowchart TD
  Q{{"`**Which comes first?**`"}}
  R["`**Resolve**<br/>SASE releases the launch`"]
  D1["`**Drop**<br/>Bob closes sase-27p`"]
  OK["`**sase-27o is free**<br/>A new tag can run`"]
  D2["`**Drop**<br/>Bob leaves sase-27p open`"]
  BAD["`**sase-27o stays blocked**<br/>A new tag waits`"]
  Q -->|"resolve"| R
  R -->|"then"| D1
  D1 --> OK
  Q -->|"drop"| D2
  D2 --> BAD
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class Q decision
  class R,D1,OK outcome
  class D2,BAD risk
```

*Figure 3. If you drop first, `sase-27p` stays open and keeps `sase-27o` blocked.*

## Which blocks work today

I ran each block through SASE's own block compiler without launching anything.

| Block                                | Result          | Worker's model                                    |
| ------------------------------------ | --------------- | ------------------------------------------------- |
| `%m:<model>` and `#grill:<reviewer>` | ❌ Refused      | None: this is your task                           |
| `#grill:<reviewer>` without `%m`     | ⚠️ Launches     | SASE's size default, not your `@xlarge` default   |
| `%m:<model>` and plain `#grill`      | ✅ As written   | Yours; the reviewer is always `gpt-6.3-astra`     |
| `%m:<model>` and the review in words | ✅ As written   | Yours, with any reviewer                          |

**The second row has already affected `sase-27q`** ("Stop micro-managing the `#research_swarm` macro's diagram
creation!"). Its bead asks for `@xlarge`, but its agent was created on Claude Opus through `@large`. It was still queued at 14:17,
so if the model matters, now is a cheap time to stop it and tag it again with a `%m`.

## Stopping it from happening again

I filed two bugs and changed no code:

- **`dev-3z`:** SASE should not take a `#grill` reviewer for the worker's model. With that one rule switched off in
  memory, your original block compiled as written.
- **`dev-40`:** when SASE refuses a launch before any agent starts, Bob should show the reason and release the launch.

Until `dev-3z` is fixed, don't give `#grill` a model in a Bob task.

## What I checked, and what I didn't

- **Checked:** the launch record, launcher log and Bob's dispatch record on athena; the current `sase`, `sase-core` and
  `sase-bob` code; and the exact block in step 3, which compiles with `gpt-6.3-astra` as the worker.
- **Not tested:** the resolve, drop and re-tag steps. They come from the code and
  [the dispatch guide](https://github.com/bobs-org/sase-bob/blob/main/docs/dispatch.md#the-next-run-on-a-task).
- **If you do nothing:** the guide says a held task goes to ordinary triage after 24 hours, about 13:26 on
  30 December. Approving it there would use the same block, so I expect the same error.
