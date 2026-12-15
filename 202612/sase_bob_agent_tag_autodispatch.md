# `#agent` doesn't launch anything yet: the dispatch loop for `^answer-sase-bob-qs` hasn't been built

> **Research question:** The `^answer-sase-bob-qs` task in `~/bob/sase.md` ("Collect and
> answer all open questions regarding sase-bob") carries the `#agent` tag. Will a SASE
> agent work it automatically? If not, why not? If so, when and how?
>
> *Researched Tue Dec 15, 2026, about 1:15 PM EST, on apollo, against the installed
> sase-bob 0.1.0, bob 0.9.1+17, the `bobs-org/sase-bob` repo at `bf9585d`, the cron data, and
> the scheduler (`sase axe`) config.*

## Answer

**No, not yet.** The `#agent` tag is reserved and recognized, but nothing acts on it.

- **Only a by-hand preview reads the tag.** `sase bob scan --dry-run` reports what
  *would* happen and launches nothing. Without `--dry-run` the command refuses, with exit
  code 2: *"this release only classifies; pass --dry-run (dispatch arrives with the
  #agent loop)"*.
- **Nothing runs it on a schedule.** No cron job on any machine and no `sase axe`
  routine calls `sase bob`.
- **The task qualifies.** The dry run marks it **✓ would launch**: it routes to `+sase`
  (from the note name `sase`), it isn't blocked, and its public bead store is allowed by
  your `public_ok` list. When dispatch ships, this task needs no changes.
- **When:** after **Epic 2, "the dispatch loop"**, is planned, built, and installed on
  athena. There's no date, because Epic 2 has no plan, bead, or code yet. Planning it is
  sub-item 3 of your `^bob` task, and work on `^bob` is still on sub-items 1–2.
- **Until then**, launch an agent on the task yourself ([see below](#do-it-now-by-hand)).

![What happens to an #agent task: today vs. after Epic 2?](sase_bob_agent_tag_autodispatch__today_vs_epic2.png)

*Figure 1. Today, the tag stops at a dry-run preview. The planned Epic 2 bridge would turn
the same tag into a bead, an agent link on the task line, and a launched agent. (Mermaid
CLI 12.0.0; 570 × 902 px, fit 99%.)*

## What I checked

| Check                                    | Result                                                                                                                                  |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `sase bob scan --dry-run`                | `🌐 sase · agent · medium · ✓ would launch`, so 1 tagged, 1 launchable, and 0 refused                                                   |
| `sase bob scan` (without `--dry-run`)    | Refused with exit code 2: *"dispatch arrives with the #agent loop"*                                                                     |
| `bob agents requests --task …`           | Lane `next`, mode `agent`, eligible, no blocking reason, no agent link yet                                                              |
| `cronctl list`                           | 6 jobs, none of which runs `sase bob` (`bob-tick` on the Mac only runs Bob's own intake steps)                                          |
| `sase axe routine list` / `job list`     | No bob or dispatch routine                                                                                                              |
| Epic 1 bead `beads-2`                    | Closed **done** 2026-12-15 15:33 UTC (named agents via `#bob`, plus the scan dry run)                                                    |
| Epic 2                                   | Exists only as a list of follow-ups in the Epic 1 plan: no bead, no plan file, and no code                                              |

## How it will work once Epic 2 ships (planned)

The Epic 1 plan lists Epic 2's parts, and the original design report expands on them:

1. **A bridge routine on athena** (pinned through an `agents.writer` host setting) polls
   `bob agents requests` every tick.
2. **Settle:** the task is claimed only after its text stays unchanged for two ticks at
   least 60 s apart. That way it never grabs a task you're still editing.
3. **Draft bead:** a `task(bob)` bead keyed `bob:req:<digest12>` goes into the route's
   bead store. For this task that store is the public `sase-org/sase--beads`.
4. **Claim:** a guarded `bob agents bind` removes the `#agent` tag, puts
   `🤖 <agent>` on the task line, raises the task to `[/]`, and stamps a Work Log line.
5. **Approve and launch** through SASE's normal launch path, with limits of 12 launches a
   day, 5 per tick, and 8 waiting for review.
6. **Return:** the agent ends with a `bob-return` block, a refresh routine records it,
   the Obsidian chip reads `✓ review`, and **only you** settle the task.

The design report expects about **one vault-sync round plus ~2 minutes** from tag to
link. Each tag gets its own epic:

| Tag               | What it should launch                         | Ships in |
| ----------------- | --------------------------------------------- | -------- |
| `#agent`          | "Do it" agent, size `medium`, no plan         | Epic 2   |
| `#agent_plan`     | Plan first (size `xlarge`, plan gate, epic)   | Epic 4   |
| `#agent_research` | Research swarm that feeds the `#ref` flow     | Epic 4   |

![What must land before this task runs on its own?](sase_bob_agent_tag_autodispatch__path_to_auto.png)

*Figure 2. Automatic pickup is at least four steps away, and the next step, planning
Epic 2, hasn't started. (Mermaid CLI 12.0.0; 458 × 1006 px, fit 89%.)*

## Do it now (by hand)

The `#bob` macro already works. It binds the agent to the task, removing the `#agent`
tag and raising the task to `[/]`. It also quotes the task into the prompt and records the
agent's return on the task line:

```sh
sase run "+dev #bob(sase:answer-sase-bob-qs) Answer the open questions on this task."
```

I suggest `+dev` because the sase-bob plans and research live in dev's sidecars. The
agents on `^bob` run in `+dev` too.

## Caveats

- **Epic 2 is still a list of follow-ups, not a plan.** The athena host, the settle rule,
  and the caps can all change when the epic is planned.
- **A manual launch doesn't risk a second launch later.** `bob agents bind`, which
  `#bob` calls, removes the `#agent` tag as it binds. That takes the task off
  `bob agents requests`, so a future dispatch loop won't see it.
- **Privacy:** once dispatch runs, this task's text, including its Google Keep link,
  will be copied into the **public** `sase-org/sase--beads` store. Your `public_ok` list
  allows `sase`.
- **Routing is per note:** every `sase.md` task routes to `+sase`. The only overrides
  (`bob_sase.routes`, `sase_project:`) apply to the whole note, not to one task.

## Sources

- `bobs-org/sase-bob` at `bf9585d`: `README.md`, `docs/commands.md` (scan, refusals,
  "the dispatch loop will run it as a routine"), `docs/bob-contracts.md`,
  `src/bob_sase/cli.py` (scan refuses without `--dry-run`).
- `plan:202612/bob_sase_agent_identity.md` (Epic 1 plan, section *Follow-up epics*).
- `research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md` (gesture, settle,
  pickup protocol, phasing).
- `plan:202612/bob_handoff_chain_dev.md` (the `^bob` sub-items and their order).
- Live commands on apollo: `sase bob status`, `sase bob scan [--dry-run]`,
  `bob agents requests --task sase:answer-sase-bob-qs`, `bob agents list`,
  `bob agents bind --help` (bind removes the `#agent` tag),
  `cronctl list`, `sase axe routine list`, `sase axe job list`,
  `sase bead read beads-2`.

<details>
<summary>Mermaid source: Figure 1</summary>

```mermaid
---
title: "What happens to an #agent task: today vs. after Epic 2?"
accTitle: "Today versus planned dispatch of an #agent Bob task"
accDescr: "Today the #agent tag is only read by a manual dry-run scan and nothing launches. After Epic 2, a bridge routine on athena would settle, draft a bead, claim the task, launch an agent, and record its return."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 28
    wrappingWidth: 260
---
flowchart TD
  TAG["`**#agent on the task**<br/>sase.md ^answer-sase-bob-qs`"]
  T2["`**sase bob scan --dry-run**<br/>by hand: 'would launch'`"]
  T3["`**Nothing launches**<br/>no routine, no cron job`"]
  P1["`**Bridge routine on athena**<br/>reads bob agents requests`"]
  P2["`**Settle**<br/>unchanged 2 ticks, 60s+ apart`"]
  P3["`**Draft task(bob) bead**<br/>in sase-org/sase--beads`"]
  P4["`**Claim the task**<br/>tag becomes agent link`"]
  P5["`**Approve and launch**<br/>under caps: 12/day`"]
  P6["`**Agent returns**<br/>chip shows review`"]
  TAG -->|"today (sase-bob 0.1.0):<br/>read only by"| T2
  T2 -->|"then"| T3
  TAG -.->|"after Epic 2<br/>(planned, not built)"| P1
  P1 -.-> P2
  P2 -.-> P3
  P3 -.-> P4
  P4 -.-> P5
  P5 -.-> P6
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3
  class TAG,T2 focus
  class T3 risk
  class P1,P2,P3,P4,P5,P6 muted
  class P1,P2,P3,P4,P5,P6 proposed
```

</details>

<details>
<summary>Mermaid source: Figure 2</summary>

```mermaid
---
title: "What must land before this task runs on its own?"
accTitle: "Milestones before automatic #agent dispatch"
accDescr: "Epic 1 has landed. The ^bob task's sub-items come next, the third of which plans Epic 2. Epic 2 must then be built and installed before the bridge's first tick picks up the task."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 16
    wrappingWidth: 260
---
flowchart TD
  M1["`**Epic 1 landed 12-15**<br/>#bob macro, scan --dry-run`"]
  M2["`**^bob sub-items 1-2**<br/>rename, bead names`"]
  M3["`**^bob sub-item 3**<br/>plan Epic 2`"]
  M4["`**Build and land Epic 2**<br/>bridge, bead type, caps`"]
  M5["`**Install on athena**<br/>routine starts ticking`"]
  M6["`**First ticks pick up task**<br/>if #agent still on it`"]
  M1 -->|"now in progress"| M2
  M2 -->|"next in the<br/>handoff chain"| M3
  M3 -.->|"no plan yet"| M4
  M4 -.-> M5
  M5 -.->|"vault sync<br/>+ about 2 min"| M6
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3
  class M1 outcome
  class M2 focus
  class M3,M4,M5,M6 muted
  class M3,M4,M5,M6 proposed
```

</details>
