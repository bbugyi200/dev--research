[sase-bob](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/harvest.py#L1290) · 2026-12 · Public research edition

# Letting a new agent take over a failed Bob task

**Build it, but not as an agent instruction.** Make SASE tie the new agent to the bead when it launches, and make the Bob card follow whoever holds the bead. Never kill the earlier agent automatically: if it is still working, refuse the new launch.

Start with one small fix in `sase-bob`. When a different agent finishes the bead, the card should believe it. Today it says Failed forever.

## What goes wrong today

I checked the incident in the task's recording against the host's own records, and found a second one from the same morning. In both, the run crashed and someone typed `#coder:<plan>` to replace it.

| | Incident A | Incident B |
| --- | --- | --- |
| Original run | Its coder crashed about 100 seconds after starting | Crashed while reviewing its plan, before any coder started |
| Replacement | One agent, 14 minutes later | **Two agents, minutes apart** |
| Tied to the bead? | No | No, neither |
| Result | Work done, return recorded, bead closed `done` | One landed it. The other built the whole plan again over about 2.5 hours, then threw it away |
| Bob card afterwards | Still **Failed** | Still **Failed** |

**Both crashes had the same cause:** SASE was updated while the agent was running, and an import broke. SASE's automatic restarter saw both and declined both. Fixing that would remove some of the need for rescues, but it is separate work. Agents will still fail for other reasons.

Three details from incident A shape the design:

- **The card turned Failed 68 seconds after the replacement started.** It then invited Bryan to run the task again while an agent was working on it.
- **The automatic restarter judged the crash 4 seconds after the replacement launched.** It declined because the first coder had already used its model turn. Otherwise two coders would have been on one plan.
- **The replacement first read the bead 72 minutes in.** An instruction in the bead, or a skill, would have come too late to prevent a duplicate.

### How common it is

- Bob has 19 Failed cards from dispatched runs. Three say `run failed`, and **another agent had finished two of those three**.
- For 13 of the 19, the bead is still unfinished and has no return. Some of those are plans that were rejected, not crashes.

### Reproduced on current code

I ran `sase-bob`'s own test harness in a scratch copy:

| Situation | Card shows | Should show |
| --- | --- | --- |
| Another agent closes the bead `done` with a return | Failed | Review |
| The bead was already `done` when harvest first saw the failure | Failed, plus an alert | Review |
| The same agent name is relaunched and running | Failed until it finishes | Running |

The existing [late-correction tests](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/tests/test_harvest.py#L532) only cover the original agent finishing late. None has a different agent finish.

## Why it happens

The plan file already names its bead and project, so the link is never missing. It gets dropped in four places.

1. **`#coder:<plan>` ignores the bead.** The [macro](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/macros/coder.md) is one sentence of text. `sase plan approve` does [read the bead from the plan](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/main/plan_direct_approval_placement.py#L143) and launches with [`%id(bead=…)`](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/main/plan_direct_approval_prompt.py#L27).
2. **Tying the agent to the bead would fail anyway.** The runner [stops with an error](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/axe/run_agent_runner_bead.py#L107) when a bead is in progress under another name, even if that agent is dead. The only exception is SASE's own [strand recovery](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/axe/run_agent_runner_bead.py#L180).
3. **The card asks only about the first agent.** Harvest looks up [the original worker](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/harvest.py#L3500), hears "failed", and [writes Failed again](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/harvest.py#L1290). SASE stores [who recorded the return and in which run](https://github.com/sase-org/sase/blob/6806c5d59e26edbc86684fff73aa095b33fb0549/src/sase/bead/model.py#L302), but `sase-bob` [drops both](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/sase_api.py#L510).
4. **Failed cannot go back to Running.** The [ledger](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/ledger/states.py#L96) and [`bob`](https://github.com/bobs-org/bob-cli/blob/78fd7e28dab5a62bf9d2ad770e5fa7989f56a6a5/src/native/agents/note.rs#L1036) both refuse it.

The existing `sase bob claim` does not fill the gap. While the request looks active it refuses with [`active_generation`](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/claim.py#L1087). Once the card is Failed it drafts a **second** bead, but the plan still names the first.

## Changes I would make to the requirements

| You asked for | I recommend | Why |
| --- | --- | --- |
| Agents automatically re-claim | **SASE claims at launch.** Agents claim only when asked in prose | The host knows the bead before the agent starts. In incident A the agent looked 72 minutes later |
| Kill or dismiss the previous agent if alive | **Never automatically** | It may hold uncommitted work, or be waiting for your approval |
| Or tell the agent to abort | **Yes, but the new one, and before it starts** | This would have stopped the duplicate in incident B |
| Re-claim the Bob task bead | **Keep the same bead, card and request** | A new bead leaves the plan pointing at the old one |
| *(not asked)* | **Refuse a finished bead** | A dry run of `sase plan approve` still offered a new coder for incident A's finished plan |
| *(not asked)* | **Believe a return from any agent that finished properly** | It repairs existing cards and helps even when a claim was missed |
| Bob beads | **Put the launch rule in SASE for every task bead** | Nothing about it is specific to Bob |

## Kill the old agent, or abort?

Abort the new one. The rule needs three questions:

```mermaid
---
title: "May this launch take over the bead?"
accTitle: "Takeover rule for a bead that already has a worker"
accDescr: "Four checks decide whether a new launch is refused or takes over a bead from its previous worker."
config:
  flowchart:
    rankSpacing: 22
    nodeSpacing: 26
    wrappingWidth: 260
---
flowchart TD
  L["`**New launch**<br/>names a bead, or a plan with one`"]
  Q1{{"`**Bead already done?**`"}}
  Q2{{"`**Last worker alive?**`"}}
  Q3{{"`**Is its end proven?**`"}}
  R1["`**Refuse**<br/>show who delivered it`"]
  R2["`**Refuse**<br/>name the worker or its gate`"]
  R3["`**Refuse**<br/>a person may override`"]
  T["`**Take over**<br/>same bead, new assignee`"]
  L --> Q1
  Q1 -->|Yes| R1
  Q1 -->|No| Q2
  Q2 -->|"Yes, or waiting on you"| R2
  Q2 -->|No| Q3
  Q3 -->|"No, or other machine"| R3
  Q3 -->|"Yes, failed or ended"| T
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class Q1,Q2,Q3 decision
  class T outcome
  class L,R1,R2,R3 focus
```

*A new launch takes over only when SASE can prove that the last worker ended. Every other case stops before any model runs.*

| Last worker | What the new launch does |
| --- | --- |
| Running | Refuses, and names the worker. To replace it, stop it with `sase agent hijack <name>`, which keeps its workspace, then launch again |
| Waiting on a plan approval or a question | Refuses, and points to the gate. Approving the plan is the launch |
| Failed, or ended without a return | **Takes over**, and tells the new agent where any saved work is |
| Failed while committing | Refuses. Finished work may be waiting to land, so recover it first |
| Unknown, or on another machine | Refuses unless a person overrides |

**The old agent cannot sneak back in.** Taking over changes the bead's assignee. Strand recovery already checks that the stranded agent is still the assignee, and a restart under the old name meets the same guard. From reading the code, both would then be refused while the new agent is alive. This needs a test.

## Options I considered

| Option | Verdict |
| --- | --- |
| Tell agents to re-claim through a skill | Keep for prose requests only. It depends on the model remembering, and acts too late |
| Draft a new bead for each rescue | Reject. That is what Run again and Request changes are for |
| Kill the old agent and continue | Reject as automatic behavior |
| Only teach people to use `sase plan approve` | Not enough. If the planner's session was dismissed, it falls back to a new agent name and should hit the runner error above |
| Only fix how the card reads returns | Good first step. It shows no Running state and allows duplicates |
| **Claim at launch, and follow the assignee** | **Recommended** |

## Recommended solution

Ship in this order. Each step is safe without the next.

### 1. Believe the return (`sase-bob`, small)

- Keep `recorded_by` and `run` when reading a bead's return.
- If the original worker failed but the bead is closed with a return from another agent, look up **that** agent. If it settled, use the normal Review rules.
- Keep every existing check: evidence, answers to questions, declined returns, and the seven-day correction window.

My prototype moved the stuck card to Review with no extra alert and no false-Review trip. It stayed Failed when the other agent was still running, had failed, or could not be found. Both incidents' cards would repair themselves if this ships within their seven days.

### 2. Follow the bead's assignee (`sase-bob` and `bob-cli`, medium)

- For direct and plan runs, look up the bead's current assignee, provided that agent is tied to this bead. Research swarms already work this way.
- Add one guarded repair from Failed to Running, Queued or Needs you. It must be for the same request, and only on a card nobody has dropped, logged, accepted or sent back.
- Add a history line such as "taken over by `<agent>`".

In the prototype, a takeover before the card failed went Running, then Review, with no alerts. After the card failed, it stayed Failed until the work was done, which is why the repair is needed.

**This must ship before step 3.** Run again on a Failed card [cancels the bead](https://github.com/bobs-org/sase-bob/blob/1050fb8d0b23e97f88c98a117a1f08710ec3ff01/src/bob_sase/logged_runs.py#L72), and SASE then stops every agent launched for it. Once replacements are tied to the bead, a wrongly Failed card would offer a button that stops the live one.

An earlier study of [cards that stay Failed after a phase retry](../bob_agent_status_after_phase_retries__cdx.md) needs the same repair. Build it once.

### 3. Claim at launch (`sase`, medium)

- Make `#coder:<plan>` use the same bead lookup as `sase plan approve`. Do it in the launch code, not the macro text: an approved coder already carries an `%id(…)`, and a second one is an error.
- Replace the runner's blanket refusal with the rule above. Core can already [reassign an in-progress bead](https://github.com/sase-org/sase-core/blob/e83db1f5a12f062c96940c61e861e89cce5b8895/crates/sase_core/src/bead/mutation/claims.rs#L59) in one atomic write.
- Check before launch as well, so a person sees a clear message instead of a crashed agent. Keep the runner's check to settle races.
- Apply the finished-bead check to `sase plan approve` too.

### 4. Cover prose requests (`sase-bob`, small)

- Let `sase bob claim` accept a bead ID and apply the same rule, so "finish bead X" works in an agent that is already running.
- Update the `/bob_claim` skill to cover a named bead or its plan.

### Tests that matter

- Incident A end to end: crash, bare `#coder:`, card shows Running, then Review.
- Incident B: two launches at once. Exactly one starts.
- A planner waiting for approval is never replaced.
- An automatic restart after a takeover is refused.
- A card that was dropped, logged or superseded never comes back.
- A return from an agent that is still running, or failed, does not produce Review.

### Leave out for now

- **Epics.** `sase bead work <epic>` already resumes them.
- **Research swarms.** Relaunch the swarm. Its report must come from its own publisher, so one outside agent cannot stand in for it.
- **Takeover from another machine.** The task's own machine owns the card and cannot see agents elsewhere.
- **Relaunching failed work automatically.** This feature makes a rescue safe. Starting one stays your choice.

## Decision for you

**What should happen when the typed project differs from the plan's?** In incident A the replacement ran in a different project from the bead's. The bead claim looks in the launch project's store, so it would not find the bead. I recommend running in the plan's project and saying so in the launch preview. The alternative is to refuse and show the corrected command.

## Until this ships

Use `sase plan approve <plan>` instead of `#coder:<plan>` to retry a failed coder. It refuses while the earlier coder is running, and joins the original session when that session has not been dismissed. Check first that the bead is still open.

## How sure I am

- **Confirmed:** both incidents, from run metadata, bead records and agent notes. The card states and both prototypes, from the test harness with fake hosts.
- **From reading code, not run:** the runner refusing a dead owner, the fencing of automatic restarts, and the Run again hazard.
- **Limits:** the counts are one day's snapshot. For bare `#coder:` launches this month, one machine had two whose plan named a bead, and neither was tied to it. About a third of its turns had no saved prompt to check.

Code read at `sase` `6806c5d59e`, `sase-bob` `1050fb8d0b`, `bob-cli` `78fd7e28da` and `sase-core` `e83db1f5a1`.

## Related

- [When a phase restarts, the task should still tell the truth](../bob_agent_status_after_phase_retries__cdx.md)
- [The Bob and SASE agent loop](../bob_sase_agent_loop/bob_sase_agent_loop.md)
- [All topics](../public_repositories.md)
