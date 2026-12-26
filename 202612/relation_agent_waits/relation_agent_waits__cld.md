# Relation labels that make an agent wait

> **Research query:** Should a configured relation label, starting with "starts after",
> make a task's agent wait for another task's agent? If so, how should it work across
> bob-cli, sase-bob, SASE and Obsidian so that it is intuitive, reliable and beautiful?
> Critique the idea, call out any changes to the requirements, and end with a
> recommendation.

*Researcher cld · bead dev-2c · 2026-12-26. Based on sase-bob `bae7908`, bob-cli
`d345828de`, SASE `bfc3ac45f4`, current bob-plugins and sase-core, and read-only counts
from the live vault. Everything described as new is a proposal; nothing has been built.
Task names in examples are invented.*

## Bottom line

**Build it, but don't launch a waiting agent. Leave the `#agent` tag on the task, and
launch when the other task's work lands.**

Say B "starts after" A, and you tag B with `#agent`:

- While A's work is unfinished, B keeps its tag and shows `⧗ after "A"`. No bead,
  workspace or process exists for B yet.
- When A lands, B goes through the normal dispatch path and starts within a couple of
  minutes. It reads its task text and A's results at that moment, not hours earlier.
- If A fails, B keeps waiting, and its chip turns amber to say A needs you.

This replaces the brief's suggested `%wait`. I checked that route, and it breaks in ways
you would hit: a redo of A strands B, and a research swarm mostly ignores the wait. Details
are in [Why not `%wait`](#why-not-wait).

## What you would see

![Three stages of two linked tasks in Obsidian: B waiting while A runs, B started after A lands, and B turning amber when A fails](relation_label_agent_waits__cld.obsidian_mockup_light.png)

*A mockup, drawn with the current plugin's chip styles.
[Dark version](relation_label_agent_waits__cld.obsidian_mockup_dark.png).*

Each task answers its own question without opening the other:

- **B: "Why hasn't my agent started?"** A chip after the `#agent` tag names the task it
  waits for and shows the state of that task's agent. It is violet while the wait can end
  by itself, and amber only when it can't end without you.
- **A: "What happens when this finishes?"** A quiet `↳ 1 agent next` follows A's agent
  chip. The generated "starts before" row shows which task it is.
- **After the launch,** the hourglass and the arrow both disappear. The two rows show each
  other's live agent state, so the history stays readable.

### Text for each state

| Where                              | When                                 | Text                                                     |
| ---------------------------------- | ------------------------------------ | -------------------------------------------------------- |
| B, after `#agent`                  | A's agent is queued or running       | `⧗ after "A"` with A's robot                             |
| B, after `#agent`                  | several unfinished targets           | `⧗ after "A" +1`                                         |
| B, after `#agent`                  | A has no agent and is still open     | `⧗ after "A"` with A's checkbox                          |
| B, after `#agent`                  | A failed, was dropped, or asks you something | `⧗ after "A" · needs you` (amber)                |
| B, a dispatch row under the task   | A was canceled                       | `⚠️ AGENT: "A" was canceled · remove the link to start now, or remove the tag` |
| A, after its agent chip            | B is tagged; A can still finish      | `↳ 1 agent next`                                         |
| A, after its agent chip            | B is tagged; A needs you             | `↳ 1 agent waits`                                        |
| Capture and Delegate cards for B   | before you commit the tag            | `Starts after "A" lands · running 12m`                   |
| Capture and Delegate cards for B   | A has already landed                 | `"A" has landed · starts right away`                     |
| Redo on A's card                   | B has already started                | `"B" already started from this result`                   |

There are only two controls, and both are things you already do: **remove the link to start
B now, or remove the tag to cancel.** Clicking the hourglass chip should open a small card
with those two actions and a link to A.

## The rule: when has A finished?

One rule decides everything. B starts when **every** task it "starts after" has finished.

| A's situation                                                       | B                                    |
| ------------------------------------------------------------------- | ------------------------------------ |
| A is checked off `[x]`                                              | starts                               |
| A's newest agent is in Review or accepted, with outcome `done`      | starts                               |
| A's agent is queued, running or held                                | waits                                |
| A is tagged `#agent` but not launched, or is an open task with no agent | waits                            |
| A's agent failed, was dropped, returned `partial` or `declined`, or needs you | waits, in amber            |
| You sent a change request on A and the redo isn't back yet          | waits for the redo                   |
| A was closed by "implemented by", "superseded by" or similar        | follows that link and judges the task it points to |
| A was canceled, can't be found, or the links form a loop            | refuses with a row that names the fix |

**Why Review is the right signal.** An agent note reaches Review only after the run has
settled and its bead has closed as done. The same signal covers a direct agent, a plan
whose epic must land, and a research swarm. It also works across projects and machines,
because the note lives in the synced vault. And it is the chip you already see, so B's
behavior can be predicted by looking at A.

**Why it follows closing links.** Some labels close a task because its work moved
elsewhere. If A is checked off as "implemented by C" while C is still running, a plain
`[x]` check would start B too early. This is common: labels like these have
closed 472 tasks.

## Is this a good idea?

Yes. The strongest reason isn't in the brief, though: you already have most of this
feature.

**`Depends On` sequences agents today.** Tag a blocked task and dispatch refuses it with
`⚠️ AGENT: the task is blocked`. The refusal clears itself when the dependency is checked
off, and the task then launches. What's missing is starting when A *lands* rather than when
you *close* A.

That difference is large. For 98 delegated tasks that returned `done` and were later
closed, the median gap between landing and closing was **15 hours**, and a quarter waited
more than 39. The agents themselves took a median of 2.2 hours. For a chain of agents, your
review is the slow part.

So the two links get clear jobs:

| Link            | B's agent starts when | Use it when                              |
| --------------- | --------------------- | ---------------------------------------- |
| **Depends On**  | you check A off       | you want to review A before B builds on it |
| **starts after** | A's work lands       | B can build on A without your review     |

### What to be careful about

- **Unreviewed work compounds.** If A lands something wrong, B builds on it before you
  look. Releasing only on a `done` outcome limits this, and `Depends On` is the answer when
  review matters.
- **Tightly coupled work belongs in one plan.** If you would write A and B together, a
  single `#plan` epic with ordered phases gives better shared context. This feature suits
  separate tasks that happen to touch the same ground.
- **You may not use it often yet.** Of 1,018 relation and dependency links, only 5 join two
  tasks that both had agents. "starts after" has been used 4 times, always on tasks that are
  now archived. That argues for a small build. It also means no open task changes behavior
  on the day you turn it on.
- **It reverses the label's stated meaning.** "starts after" currently says "a reminder, not
  a blocker". That stays true for you, but not for B's agent. The sentence has to change, or
  the feature will contradict its own tooltip.

## Changes to the requirements

These are my adjustments to the brief.

1. **No early launch and no `%wait`.** B's launch happens when A lands. The result is the
   one you asked for, and the wait is visible in Obsidian rather than only in SASE.
2. **B waits for A's *task*, not for a named agent.** A redo, a second attempt or a plan's
   land agent then needs no special handling.
3. **A doesn't need an agent yet.** You can link and tag both tasks in one sitting, or put
   an agent behind a task you will do yourself.
4. **Only a `done` outcome releases B.** Failed, partial and declined work keeps it waiting.
5. **"Landed" does not mean "accepted".** Use `Depends On` when you want to review first.
6. **The label keeps its current job too.** "starts after" still offers B to *you* when A is
   parked or done. While B's agent is waiting, that offer should be hidden, because an agent
   already has it.
7. **The description changes.** You would run `bob relations describe`; agents must not write
   it. Suggested text, within the 140-character limit: "Begin once the other task is out of
   your hands. A tagged agent waits until that task's work lands."
8. **The link must exist before B launches.** Adding it afterwards does nothing to the
   running agent, and the capture card should say so.

## Configuration

Add one new list to the Bob config in chezmoi:

```yaml
relations:
  successor_labels:      # existing: offers the task to you
    - starts after
  agent_wait_labels:     # new: a tagged agent waits until the linked task lands
    - starts after
```

It is empty by default, so nothing changes until you add a label.

**One trap for the implementer.** bob-cli allows one effect per label across its four
existing lists. A label found in two lists is dropped from *all* of them. If the new list
joined that check, this config would silently switch off both the offer and the wait. The
new list must be allowed to overlap with `successor_labels`. An overlap with the cancel,
complete or merge lists should still be an error, because those labels close B.

I considered an option on the existing entry (`{label: starts after, agents: wait}`).
A separate list is easier to find, and works for a label that shouldn't also offer tasks.

## Why not `%wait`

| Approach                               | Verdict      | Why                                                       |
| -------------------------------------- | ------------ | --------------------------------------------------------- |
| **Hold the tag, launch on landing**    | **Recommended** | Follows redos, works for every mode, shows its state in Obsidian, and leaves nothing running |
| Launch B now with `%wait(bead=…)`      | Fallback     | Problems below                                            |
| Launch B now with `%wait(agent)`       | No           | Agent names are local to one machine, and a redo changes the name |
| A bead dependency from B to A          | No           | Works only within one bead store. A missing target counts as satisfied, so a cross-project link would start B at once |
| Park B in the dispatch ledger as `held` | No          | Held requests are handed back to triage after 24 hours; research runs take longer than that at the 90th percentile |
| Only use `Depends On`                  | Good today   | Needs no code, but adds the median 15-hour review gap     |

The problems with launching B early on `%wait(bead=…)`:

- **A redo strands it.** If A fails and you redo it, the redo gets a new bead. B would keep
  watching the old one, which may never close.
- **It can release on the wrong outcome.** A bead that closes as canceled satisfies the wait.
- **Swarms mostly ignore it.** I compiled a research-swarm prompt with a wait above it,
  without launching anything. Only the first researcher waited; the other three would have
  started at once.
- **There may be nothing to wait on.** If you tag both tasks together, A has no bead yet.
- **B's instructions go stale.** They are written at launch, hours before the work begins.
- **Obsidian would be misleading.** B would move to In Progress, use up work-in-progress
  room, and say only "Queued".
- **Each waiting agent is a live process** that polls for hours.

`%wait(bead=…)` does have one real advantage: B would appear as waiting in the SASE
interface. If you want that, it needs a wait option for task launches in SASE that covers
every swarm member, survives a restart and follows redos. That is much more work for a
worse Obsidian experience. `sase bob dispatch status` can list waiting tasks instead.

## How to build it

The design rule is that **bob-cli decides, and everything else displays or obeys.** If the
dispatcher and the plugin each had their own idea of "finished", the chip would eventually
lie.

1. **bob-cli: config and the verdict.**
   - Read `agent_wait_labels`, with the overlap rule above.
   - `bob agents requests` already reports each task's links, with the target's lane and
     agent notes. Add `waits_for` to each request: target, label, a state of `waiting`,
     `needs_you`, `refused` or `finished`, and a short reason.
   - Leave the existing `eligible` field alone, and raise the schema version.
   - Publish shared test cases as JSON for the plugin to run as well.
2. **sase-bob: obey the verdict.**
   - After its other checks, intake leaves a waiting task alone and looks again on the next
     tick. This pattern already exists: when a host isn't ready, intake writes no row and
     "leave[s] the settled observation to retry". No ledger migration is needed.
   - Check routing, privacy and the recipe *before* the wait. A mistake then shows up when
     you tag the task, not hours later.
   - If a wait label is configured but bob-cli is too old to report `waits_for`, hold the
     task rather than launch it.
   - Restart the start-time clock when the wait ends. Otherwise long waits will trip the
     existing 90-second warning.
   - Tell B's agent that A just landed, and to read A's return first. B's bead already has a
     Linked Tasks section to carry this.
3. **bob-plugins: show it.** Add the hourglass chip, the `↳ 1 agent next` mark, the robot
   pill on the "starts before" row, and the capture, Delegate and Redo text. Hide the
   successor offer while an agent is waiting.
4. **Turn it on.** Upgrade both dispatch machines and the plugin first, and add the config
   line last. An older bob-cli ignores the unknown setting, so B would launch immediately.
   Then update the label's description and the docs.

SASE and sase-core need no changes.

### Tests that matter most

- Tag A and B together: B launches once, after A lands.
- Request a change on A before B starts: B waits for the redo.
- A fails, you redo it, and it lands: B turns amber, then violet, then starts.
- A closes as "implemented by C" while C is running: B waits for C.
- A and B run on different machines and in different projects.
- B is a research swarm: no member starts early.
- Remove the link, and separately remove the tag, during the wait.
- Restart the dispatcher during the wait: exactly one launch.
- A and B start after each other: both show the loop, and neither launches.

### Known limits

- **A redo of A after B starts doesn't affect B.** The Redo text warns you.
- **Vault sync sets the pace across machines.** If you request a change on A moments after
  it lands, B may already have started.
- **Turning the feature off releases waiting tasks.** With the config line gone, tagged
  tasks are ordinary requests and launch at once. Remove their tags first.
- **I did not check that A's commits always reach B's fresh workspace on another machine.**
  A should be closed only after its commits land, but the live test should confirm it.

## Evidence

All counts were taken on 2026-12-26 from 151 agent notes, unless stated otherwise.

| Measure                                        | Result                                             |
| ---------------------------------------------- | -------------------------------------------------- |
| Returned `done`                                | 109 of 151 (89 Review, 16 Review with no evidence, 4 accepted) |
| Run time to first Review, all modes (n=107)    | median 2.2 h, 90th percentile 21.1 h, longest 47.4 h |
| Direct (n=21)                                  | median 0.2 h, 90th percentile 2.9 h                |
| Plan (n=61)                                    | median 2.7 h, 90th percentile 18.0 h               |
| Research (n=23)                                | median 8.4 h, 90th percentile 27.9 h               |
| Landing to you closing the task (n=98)         | median 14.9 h, 75th percentile 39.2 h, 90th percentile 54.4 h |
| Links joining two tasks that both had agents   | 5 of 1,018, none across bead stores                |

Run times come from each note's own timeline and include any time spent waiting for plan
approval. The landing-to-closing figure covers only tasks that are closed now and record a
closing time.

Where the main claims come from:

- **sase-bob:** `docs/dispatch.md` (intake, blocked refusals, held requests, start times,
  harvest); `src/bob_sase/intake.py` (`_CAPABILITY_REFUSALS`);
  `src/bob_sase/linked_tasks.py`.
- **bob-cli:** `docs/task-relations.md` (label effects, successor labels, moving
  dependents); `src/native/config/relations.rs` (one effect per label);
  `src/native/agents/requests.rs`; `docs/agents.md` (note states).
- **SASE:** `src/sase/bead/wait_status.py`; `src/sase/bead/work_sase_swarm.py`
  (`_surviving_segments`).
- **sase-core:** `crates/sase_core/src/bead/read.rs` (`active_blocker_ids`: missing targets
  count as satisfied).

## Questions for you

1. **Should "Review · no evidence" release B?** I recommend yes. It is still a `done`
   return, and 16 of 109 look like this, some because the task was read-only.
2. **Should an ordinary task with no agent hold B?** I recommend yes. "Starts after"
   shouldn't mean something different depending on who does the work.

## Recommended solution

**Add `agent_wait_labels` to the Bob config with "starts after" as its first entry. A
tagged task then waits, still tagged and visibly, until every task it starts after has
landed. After that it launches through the normal path.**

- **One rule:** a task has finished when it is checked off, or when its newest agent is in
  Review with a `done` outcome. Closing links such as "implemented by" are followed.
- **One place decides:** bob-cli computes the verdict, sase-bob obeys it, and the plugin
  shows it.
- **Two visible marks:** `⧗ after "A"` on the waiting task and `↳ 1 agent next` on the one it
  waits for. Amber means you are needed.
- **Two controls:** remove the link to start now, or remove the tag to cancel.
- **Two links with separate jobs:** "starts after" waits for the work, and `Depends On`
  waits for your review.

Build it in the order bob-cli, sase-bob, bob-plugins, then config. Skip `%wait`, bead
dependencies and any SASE change. Until it ships, `Depends On` plus `#agent` already gives
you the safe, slower version.
