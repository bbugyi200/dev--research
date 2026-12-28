# Keep the card calm while the epic is still alive

> **Research query.** Make agent cards, notes, and chips resilient to failures and restarts. Critique the idea, adjust the requirements where that is justified, and recommend a solution that is intuitive, reliable, and beautiful. The work has to sit beside a parallel design for several SASE blocks on one Obsidian task (an agent log, drop, then a new block).

[bobs-org/sase-bob](https://github.com/bobs-org/sase-bob) · [bobs-org/bob-cli](https://github.com/bobs-org/bob-cli) · 2026-12 · Design study

This is a proposal for behavior that is not shipped. It is not a public-design link target until the harvest rule and the chip change land. Current docs stay authoritative.

## Bottom line

**Build a smaller thing than the title suggests.** Keep today's rule that a terminal `failed` note never returns to `running`. Stop writing `failed` while the epic, a retry, or the host's recovery window is still open. While that is true, the note stays `running` (or `needs_you` when Bryan is actually blocking it) and harvest projects a clearable `trouble` fact. The task-line chip stays the quiet running chip, with one trailing word, `retrying`. The red `✕ Failed` chip, the red robot, the review walk, and the failure notification appear together, once, when the run is actually over.

That is the whole product. A new state, a retry button, and a second launch from the card would each make the screenshot worse.

## What the two pictures are showing

The pictures are one split, seen from two seats.

In the SASE TUI the epic is still in the Running group. One phase row reads `(DONE) ×5` plus the phase id. `×5` is the folded step count, from the TUI help ("N steps (collapsed)"). A retry would be `↻N`, and that glyph is absent. A finished phase inside a live epic is a normal TUI row.

On the same open task, the Obsidian chip reads `✕ Failed`, then the dispatch host, then `phase failed`. The checkbox is still `[/]`. The chip contract in bob-cli's agents doc is exactly that sentence: a dispatch `reason` joins `failed`, and a configured machine is named on the chip. Clicking it opens the Agent Card. The agent note's callout is `[!failure] ✕ Failed`.

So the TUI is narrating a live epic that has already finished some phases. Bob has declared the whole run dead because one phase's host verdict was `failed` and, on that tick, nothing else was `running`.

## Is this a good idea?

Yes. The card is the place Bryan decides whether a run needs him. A red card that is still working steals that decision. It also puts the task on the agent walk and in the REVIEW lane, because both count `failed` as waiting on him (`decisions:agent-walk-counts-waiting-tasks`, `decisions:review-is-read-from-the-agent`). He is asked to drop, redo, or accept a run the epic has not finished.

The idea goes bad if "more resilient" means any of these:

- Letting `failed` become `running` again inside one note. bob-cli refuses that with `state_regression`. The ledger agrees: `failed` may move only to `review`, `review_thin`, `declined`, or `dropped` (`bob_sase/ledger/states.py`). Reopening it would break accept, drop, redo, and the seven-day correction path that already promotes a mistaken failure to review.
- A Bob-side retry button that launches another agent. Harvest already trips on two live workers for one request. SASE is the component that retries.
- A new note per attempt. The parallel agent-log design is for when Bryan drops a finished or abandoned run and writes a new SASE block. Using it as the retry mechanism would make every phase failure a new task.

The durable part of the current design is worth keeping. One run, one note, one chip. Terminal means "this run is over." Red means "your turn." Those two sentences are why the card is readable. The bug is that harvest says "over" too early.

## What the code does on purpose

Harvest's plan mapper in `bob_sase/harvest.py` walks the epic in this order: a child question, then any `running` verdict, then the first `failed` or `finalizer_failed` verdict. A live sibling beats a known failure. The tests pin that:

- `test_open_plan_genuine_live_work_beats_a_known_failure` leaves the note `running` when one phase is `failed` and another is `running`.
- `test_open_plan_epic_phase_failure_is_reported` and `test_open_plan_phase_failure_beats_inactive_land_observations` write `failed` / `phase failed` when the epic is still open, a phase is `failed`, and the lander is settled, missing, unknown, or only waiting.

The second pair is the screenshot. Waiting phases and a waiting lander are not `running`, so they lose to the failed phase. The reason string is chosen in the same function: `finalizer failed`, `land agent failed`, or `phase failed`.

Writing `failed` transitions the ledger to `FAILED`. The next tick skips a terminal row unless a narrow correction is due. Correction, `_correction_due`, allows only the reasons "ended without a return", "run failed", and "no answer", only for seven days, and only toward review or declined when the bead actually has a return. It cannot restore `running`. `_hold_failure_for_recovery` is the other grace: thirty minutes, and only for "ended without a return" or "run failed", and only while host `recovery` is `pending`, `active`, or `unknown`. `phase failed` is not in that set. `test_finalizer_failure_is_never_held_for_strand_recovery` pins that a finalizer failure is written immediately even when recovery is pending.

A direct bind that ends with no response is the same latch from the other door. The `#bob` macro's failure step marks the note `failed` with "run ended without a return", and the macro doc says a failed note is terminal so a later `sase bob refresh` cannot add the real error.

The TUI is already richer than the card, and this study does not ask to rebuild it. Retry lineage, `FAILED (RETRIED)`, `↻N`, and folded `×N` live on the agent row. The card collapses all of that to one terminal word.

```mermaid
---
title: "When should a phase failure turn the card red?"
accTitle: "Phase failure stays quiet until the run is over"
accDescr: "A question for Bryan becomes Needs you. Any live phase, an open epic, or an open recovery window stays Running and records trouble. Only a closed epic whose recovery window is shut becomes the red Failed card."
config:
  flowchart:
    rankSpacing: 28
    nodeSpacing: 16
    wrappingWidth: 220
---
flowchart TD
  Q0{{"`**Waiting on Bryan?**`"}}
  Q1{{"`**A phase or the lander live?**`"}}
  Q2{{"`**Epic still open?**`"}}
  Q3{{"`**Recovery window open?**`"}}
  YOU["`**Needs you**<br/>Question wins`"]
  RUN["`**Running**<br/>Project trouble, stay calm`"]
  FAIL["`**Failed**<br/>Red chip, one notice`"]
  Q0 -->|Yes| YOU
  Q0 -->|No| Q1
  Q1 -->|Yes| RUN
  Q1 -->|No| Q2
  Q2 -->|Yes| RUN
  Q2 -->|No| Q3
  Q3 -->|Yes| RUN
  Q3 -->|No| FAIL
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class Q0,Q1,Q2,Q3 decision
  class YOU,RUN focus
  class FAIL risk
```

*Figure. A phase failure keeps the running chip while the epic is open or the host is still recovering. The red Failed card is the state after those are both gone. Arrows are exclusive: the first yes wins.*

![When a phase failure stays off the red card](agent_card_restart_resilience__grk.svg)

Rendered with Mermaid CLI 12.0.0. Size 687.3 × 958 px; fit scale 93.2%.

## Adjustments to the request

These are changes to the one-line task. Each one is load-bearing.

1. **Resilience means a late `failed`, not a reversible `failed`.** The card, the note, and the chip all read one Bob state. Making that state flap forces a contract break in bob-cli, the ledger, and every plugin twin. The adjustable part is the moment harvest chooses the state.
2. **A live sibling must not hide the setback, and a waiting sibling must not kill the card.** Today the first case writes `("running", "")` and the second writes `failed`. Both are wrong in opposite directions. The note stays `running` in both, and `trouble` names the failed phase.
3. **`trouble` is recomputed every tick.** It is a projection of the current phase graph, cleared when the graph no longer supports it. A sticky trouble flag is the same bug at a lower volume.
4. **Do not add `recovering` to the twelve state words.** `queued` means not started. `unknown` means the run was given up. `failed` means it is over. A thirteenth word would have to be taught to the chip, the robot, the walk, the REVIEW lane, redo, and drop. `running` plus a fact already has a chip, a callout, and a walk rule.
5. **The review walk does not gain a stop for `trouble`.** Because the state stays `running`, `decisions:agent-walk-counts-waiting-tasks` and `decisions:review-is-read-from-the-agent` stay true without an edit. Red continues to mean "Bryan's turn."
6. **No second launch, and no retry verb on the card.** Drop remains the way to abandon a run that is still retrying. That is also the gesture the parallel agent-log work uses to archive the SASE block and cancel the bead. The two features meet at drop, and nowhere earlier.
7. **The task line stays one clause.** Phase ids, attempt lists, and error text belong on the Agent Card and in the note timeline. The chip gains one word.
8. **A host gap follows the epic, then the existing thirty minutes.** While the epic bead is open, a missing worker is `trouble: restarting`, not `unknown` and not `failed`. After the epic is closed, keep today's thirty-minute hold, and extend it to a finalizer failure whose host `recovery` is still `pending` or `active`. A finalizer failure with `recovery: none` still fails the card immediately.
9. **Do not restyle the TUI in this change.** The circled `(DONE) ×5` row is a finished folded phase, which is allowed inside a running epic. Changing fold status would paint honest completions as failures. A later check can ask whether a folded parent can hide a failed step under a DONE label. That is a separate bug, and this study did not prove it from the row that was marked.

## Recommended solution

### One projection, three surfaces

Harvest remains the only writer that decides the note. Each tick it classifies the plan graph:

| Situation | Note state | `trouble` | Chip |
| --- | --- | --- | --- |
| A phase or the lander is `running`, or the epic is open and any phase is `failed` while others are waiting, queued, or done | `running` | `phase failed` plus the phase id, or empty when no phase is failed | `● Running on <host> · 2h · retrying` |
| The worker disappeared and the epic bead is still open | `running` | `restarting` | `● Running on <host> · 2h · retrying` |
| The epic is closed, host `recovery` is `pending` or `active`, and the age is inside thirty minutes | `running` | `restarting` | same running chip |
| A child question or gate is actually waiting on Bryan | `needs_you` | kept, so the setback is not forgotten | `? Needs you` wins; trouble stays on the card |
| Epic closed, recovery shut, a phase or the lander failed, no return | `failed` | cleared | `✕ Failed · <host> · phase failed` |
| Settled return | `review` or `review_thin` | cleared | today's review chip |

`needs_you` keeps today's priority. A question is the one in-flight state that really is Bryan's turn. Trouble rides along as a fact so the card can still say a phase failed, and the chip does not grow a second sentence.

The visible word is **retrying** for a failed phase with an open epic, and the stored fact can still say `restarting` when the worker itself is missing. The chip uses one word, `retrying`, for both, so the task line does not teach two new vocabularies. The card shows the precise fact.

### The chip

Bob Ledger Tools already draws the chip from frontmatter only. Shape carries the state and color only tints. Keep that.

The running chip gains a trailing `· retrying` when `trouble` is non-empty. The dot stays the running dot. The word is dim, the same quietness as the age. The tooltip carries the whole fact, including the phase id, the same way the tooltip already carries a long `reason`.

Several failed phases collapse on the chip to `· retrying`. The card says `2 phases`. A count on the task line competes with the TUI's `×N` and `↻N`, which mean different things.

The red chip is unchanged, and it becomes rarer. When it appears, it is true: this generation will not run again. The robot mark follows the same split. It turns red when the note is `failed`, and it stays the running pip while `trouble` is set. A done owner line still shows no chip. A canceled line still shows `◌ stopping` until the dispatch run is finished.

`◌ Checking · seen 26m ago` stays the stale-sighting form. Writing trouble on a tick that actually observed the graph refreshes `observed_at`, so an active retry does not look abandoned. A tick that preserves the last sighting through a lookup gap still does not refresh it. That rule already exists for inconclusive reads.

### The note

The callout follows the state, so a retrying run stays `[!info] ● Running`. Under it, when trouble is set:

```text
> **Progress:** Epic · 4/8
> **Trouble:** phase failed · phase 1.4
```

Progress stays the fraction it is today. Trouble is a separate line so a failure cannot be mistaken for the fraction.

The timeline is the memory. Harvest appends one line when trouble appears or its text changes, and one line when it clears (`recovered`). Bob already drops a repeated timeline line. A same-state update must be able to set and clear `trouble`. Today's `reason` is the wrong field: it is replaced on a state change, the chip joins it onto `failed`, `declined`, and `dropped`, and a running note already uses it for `waiting`. A sparse `trouble` key, cleared by an explicit empty value on a `running` update, keeps those meanings apart.

The managed region stays Bob's. Nothing in the SASE block moves. Signed agents still cannot edit the block (`decisions:task-owned-sase-blocks`).

### The Agent Card

`a` on the Task Card still opens the Agent stage, and Enter still opens the card (`decisions:task-card-agent-stage`). The card keeps answer, accept, redo, and drop. No new verb.

The hero is the state word, the machine, the age, and the epic fraction. Under it, one amber strip when `trouble` is set: the fact, the phase id, and "still running" or "restarting". The strip is a status, not a second title. Below that, the last three timeline lines that mention trouble or recovery, with older lines collapsed. That is the attempt list. It is a view of the timeline, not a second store.

Drop on a retrying run is the escape hatch. It cancels the bead, which stops the agents (`decisions:canceled-bead-stops-agents` on the SASE side, and the existing card Drop on the Bob side). The parallel agent-log work can then archive the SASE block. Until that work lands, Drop already leaves the task in place without a live agent. This change does not depend on the agent log, and it does not write one.

### What stays failed

These still turn the card red on the tick that proves them:

- The epic is closed, the lander or a phase failed, and host recovery is `none` or older than thirty minutes.
- The epic was canceled or superseded (`epic canceled` today).
- A direct run ended without a return and the recovery hold has expired.
- A finalizer failure whose recovery is `none`.

The failure notification fires on the transition into `failed`, once, as `test_one_notification_per_failure` already requires. Trouble does not notify. A card that flashes red and then goes quiet has failed the design.

### How this sits with several SASE blocks

The parallel design wants one agent at a time, a `d` drop that moves the block into an agent log, a link to the note, the evidence, and the return summary, then a new block when Bryan is ready. Failed and canceled runs are in scope for that drop.

Use this division:

- While harvest says `running` or `needs_you`, the block on the task is the live recipe. Trouble is not a log entry. Bryan should not need `d` to survive a phase failure.
- When harvest says `failed`, drop is honest: the run is over, canceling the bead stops leftovers, and the log entry can quote the timeline, including the trouble lines that preceded the failure. That makes the log useful without making it the recovery mechanism.
- A new block creates a new bead generation. The ledger already has one request row per generation. The new bead links to the previous one, which is that design's requirement. This design does not add that link. It only guarantees the previous note is in a terminal state before drop archives it, so the log is not filing a run that is about to move again.

If the agent-log work ships first and treats every `failed` chip as "offer d", it will offer drop on the screenshot's card while the epic is running. The harvest change should land first, or the log work should key off the note state after this rule, not off the current `phase failed` string.

### Rejected shapes

- **Un-terminal `failed`.** Matches the feeling of the screenshot and breaks the state machine, the walk, and redo's "the run came back" rule.
- **A `recovering` state.** Honest, and expensive in every client. The chip table, the callout table, and the walk would all grow a row that means "running, but worried."
- **Store the setback only in the TUI.** Bryan meets the run on the task line. The card is the product the previous agent-loop study centered, and the screenshot shows the card is the surface that lied.
- **Copy attempt history into the note body in full.** The TUI already has `attempt_history`. Duplicating it into the vault will drift. The timeline lines harvest appends are enough, and the card reads those.
- **Auto-drop and re-dispatch on phase failure.** That is a second agent on the same task, which the parallel design explicitly waits to allow, and which harvest treats as a duplicate.

## What the workers need

Three repos, in this order. bob-plugins is the Obsidian display repo named in the sase-bob README. Open each with `sase repo open` from the workspace that will edit it.

1. **sase-bob.** Change `_map_plan` so an open epic with a failed phase and no live verdict writes `running` and sets `trouble`, including when the lander is only waiting. Recompute and clear `trouble` when the failed verdict is gone. Keep the red path for a closed epic. Extend the thirty-minute hold to finalizer failures with `recovery` in `pending` or `active`. Do not notify on trouble. Replace these tests on purpose, and say so in the commit: `test_open_plan_epic_phase_failure_is_reported`, `test_open_plan_phase_failure_beats_inactive_land_observations`, and `test_finalizer_failure_is_never_held_for_strand_recovery` for the pending-recovery case only. Add a two-tick test: a waiting lander plus a failed phase, then a later `running` sibling, and the note is `running` both times with trouble present, then cleared when the failure disappears. `test_open_plan_genuine_live_work_beats_a_known_failure` should start expecting trouble instead of an empty reason.
2. **bob-cli.** Add the sparse `trouble` fact. A dispatch-origin update may set it on `running` and `needs_you`, and an empty value clears it without a state change. `state_regression` stays. The chip doc gains the `· retrying` suffix and the tooltip rule. The agent walk and the REVIEW lane stay keyed off state alone. Add a glossary strand for the fact through the memory-write path, not by hand-editing a memory file. Decisions that govern the work and should be cited in the plan: `decisions:task-card-agent-stage`, `decisions:agent-walk-counts-waiting-tasks`, `decisions:review-is-read-from-the-agent`, `decisions:machine-owns-agent-request`, `decisions:task-owned-sase-blocks`. On the SASE side the plan should cite `decisions:canceled-bead-stops-agents` and `decisions:single-turn-agents`: a retry is a new turn the host starts, and the card only watches it.
3. **bob-plugins.** Render the suffix, the tooltip, the amber card strip, and the collapsed timeline. The robot turns red only for `failed`. No new key binding. The Agent stage does not grow a retry control.

Verification Bryan can do without reading code: start a plan whose epic stays open, fail one phase while another is waiting, and watch the task. The chip stays `● Running` with `· retrying`, the task does not join the agent walk, and the card names the phase. When a later phase is actually running, the chip stays running. When the epic closes and nothing recovers, the chip turns `✕ Failed` once and the walk picks the task up. Restarting the host mid-epic leaves the chip on `retrying` rather than `? Unknown`.

Leave the TUI fold rule alone in this work.

## Related reading

- [Bob to SASE delegation](bob_sase_agent_loop/bob_sase_agent_loop.md), the study that made the chip and the Agent Card the review surface.
- [All topics](public_repositories.md).
