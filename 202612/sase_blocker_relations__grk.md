# Relation labels that park the next agent

Bob · SASE · December 2026 · Design recommendation

A configured relation label should arm the next agent, then park it until the earlier task is truly landed. The checkbox stays open, the recipe stays the author's, and both notes say so in the same words.

[Verdict](#verdict) · [What already exists](#what-already-exists) · [Adjustments](#adjustments-to-the-request) · [Launch rule](#launch-rule) · [What each note shows](#what-each-note-shows) · [How it is built](#how-it-is-built) · [Checks](#checks)

## Verdict

Build this. The gesture people already use — link a later task with `starts after`, then tag it `#agent` — is the right gesture. The mechanism in the bead title is the wrong one. This is not a second Bob blocker, and it is not a bead dependency. It is a launch-time SASE wait, painted on both ends of a relation that already means "best begun once the other task ends."

I would keep the human successor offer exactly as it is. I would add one orthogonal flag, `relations.agent_wait_labels`, allowed to overlap successor labels only. The first shipped label is `starts after`, listed in both places in the home Bob config. Bob publishes a verdict on the request. sase-bob turns that verdict into a park or a hold. The SASE compiler writes the wait beside `%id`, outside the authored fence, on every segment of the launch. Obsidian shows **Waiting**, in the same quiet circle family as Claimed and Queued, and the agent walk leaves it alone.

![What happens when the later task is tagged for an agent?](sase_blocker_relations__grk.launch.png)

*What happens when the later task is tagged for an agent? A failed, canceled, or cyclic predecessor holds the launch. A finished predecessor launches with nothing to wait for. A predecessor that still has a live landing agent launches and parks. An open predecessor with no live agent holds, and the chip says why. Rendered with mermaid-cli 12.0.0. SVG 627.718×944 px, fit 94.6 percent against a 892.8 px page height.*

## What already exists

Three programs already divide the work, and the design should stay inside that split.

Bob writes every vault byte and knows nothing about SASE. sase-bob routes `#agent`, calls only `bob` verbs, and never writes the vault. The Obsidian plugin draws chips from what Bob publishes. Personal label lists live in the home Bob config, not in any of those three repos.

### Relations are history, and one of them is already `starts after`

`docs/task-relations.md` is blunt. A relation never flips a checkbox to `[?]`, never changes schedule or status, and never fires when the link is committed. A link that needs to block is a dependency (`&` or `b`). Decision `task-deps-are-depends-on-links` is the same line.

`starts after` is already the configured successor label in the home Bob config, and the docs use that label as the worked example (section 20, SU1). An accepted edge offers the source as a human Pomodoro successor when the target is parked or done. The offer never auto-links, and it never blocks. The inverse `starts before` is painted on the generated Linked From line. Storing `starts before` does nothing. Decision `unblocked-tasks-are-offered` is this offer. Decision `relation-labels-carry-descriptions` is why the sentence people read can change without a config edit: `bob relations describe` writes the label journal.

The home config's comment on `successor_labels` already says the offer never blocks and never auto-links. The label sentence people see still describes a reminder. That sentence should grow an agent clause. The checkbox clause stays.

### One label, one effect, and overlap deletes the effect

`LabelEffect` in bob-cli is four values: Cancel, Complete, Merge, Successor. A key that appears in more than one of those lists is removed from all four (`relations.rs`, the overlap retain). Putting `starts after` on a new exclusive fifth list, or moving it off `successor_labels`, would delete the human offer the docs promise. An agent wait has to be a flag that is allowed to sit beside Successor and is still dropped when it overlaps Cancel, Complete, or Merge.

### A Bob block cannot be the wait

A Blocked task is visible to `bob agents requests` and ineligible. sase-bob's claim path refuses a blocked or ineligible task, and `sase bead work` refuses an active bead dependency before it does any work. Either of those would prevent the launch the request describes. The later agent has to start, and then park. Parking is a runner concern. Decisions `single-turn-agents`, `gates-never-block`, and `handoffs-end-through-host-completion` already say a wait is not a sleep inside the turn. The host holds the next turn. The agent does not poll.

### The recipe is the author's, and the wrapper is the machine's

Decision `task-owned-sase-blocks` keeps the fence opaque. Bob stores a `sha256:` of the payload bytes. `#agent` arms dispatch; a fence without the tag launches nothing. The compiler in `compile_sase_block_task_prompt` adds `%id(!…, bead=…)`, the model line, and sometimes `#plan` as lines around the body. The body stays the rendered recipe. `%id`, `%clan`, and `%repeat` are forbidden inside the authored block. `%wait` is legal there, which is a trap: if the feature writes it into the fence, the recipe digest changes, the reservation goes stale, and the author's text is no longer the author's text.

`intent_digest` is the other trap. It ignores refusal rows, filed refusal copies, the answer, the task line's trailing block id, and agent links. Any other child line changes it. A generated "waiting for …" bullet, or an edit to the LINKS line that stuffs an agent name into the task, invalidates a live reservation. Chips drawn by the plugin do not. Decision `task-text-stays-live-on-its-bead` is the matching runtime fact: a link change reaches the bead on the hourly check and does not stop the running agent. A changed fence waits for the next run. So a relation edited after launch applies to the next generation, and the chip has to say that.

`snapshot.relations` already carries each label, its sentence, and targets with agent stems, locator, lane, and archived. sase-bob already resolves a linked task's newest bead from those stems. Bob should add a flag it computed. sase-bob should not grow a vault parser, and the list should not be copied into SASE config where it can drift.

### `%wait` is close, and two of its defaults are wrong for this job

`docs/reference/macros/directive-launch.md` is the contract.

- An agent wait defaults to the whole session and to `for_epic=true`: successful completion, then the epics that agent launched. A `--plan` row releases at plan submission and never follows. Explicit `for_epic=true` on that row is an error.
- `bead=<id>` waits until the owning store shows the bead closed. A full id may name another enabled project. A missing or ambiguous id parks forever. Reopening does not re-park.
- `%wait(build, bead=<id>)` requires both the successful agent and the closed bead. Several agent waits accumulate. Several `time=` waits take the max.
- A failed dependency stays blocked. Nothing expires it.
- Hood waits snapshot members that already exist at launch. Later members do not extend the wait. An empty hood releases immediately.

`wait_status.py` answers bead waits from the closed-id set. It does not read the close resolution. A bead closed canceled releases a bead-only wait.

That pair of defaults is why "wait for the agent that lands the target" needs a precise meaning. In sase-bob, `swarm_owner.py` binds a research swarm once: `<clan>.plan` when the swarm has a planner, otherwise `<clan>.final`. The planner's report is the first stage. An epic the planner proposes nests under the sponsoring bead, and closing the child epic does not close the parent. The delivery signal is the sponsoring bead closed done, after its return. Waiting only for the planner name can release when that session ends at plan approval. Waiting only for the bead can release on cancel.

### The parked agent would look like a question

Bob publishes twelve agent states. None of them means "waiting on another agent." `held` is `◌ Held` and stays off the agent walk, and it means the launch is unproven. `needs_you` is `? Needs you`. Decision `review-is-read-from-the-agent` defines REVIEW as tasks whose agent is waiting on Bryan.

sase-bob's harvest maps an unenforced direct `waiting.json` onto note state `needs_you` with reason `waiting`. A predecessor park that used that path would join the `]a` walk. Research planners waiting on their own lead are special-cased and shown as research progress. An external wait is not that case; harvest would fall through to the plan mapping. A plugin that does not know a new state word shows no status. The state, the plugin, and the harvest mapping ship together or the feature looks broken on the day it lands.

## Adjustments to the request

The request is right about the user-visible story and wrong about four mechanisms. These are deliberate changes.

1. **Keep the human offer and add the agent wait.** `starts after` stays on `successor_labels`. A new `agent_wait_labels` list may contain it too. Overlap with cancel, complete, or merge still drops the label everywhere. The label sentence, updated through `bob relations describe`, says the checkbox is not blocked and that an `#agent` on the source waits for the agent landing the target.

2. **Do not Block the source, and do not add a bead dependency.** Those refuse the launch. The park is a SASE runner wait.

3. **Do not edit the fence, and do not add a managed child line.** The compiler emits the wait as its own wrapper line, next to `%id`, never glued onto a `::` payload where a macro could absorb it. The recipe digest stays the author's. The wait targets live on the waiter bead.

4. **Do not call the park Needs you.** Add a note state the agent walk ignores. Suggested word: `waiting_on`, callout `[!info] ◌ Waiting`. `held` keeps its current meaning: the launch has not been proven. Human gates and questions stay `needs_you`.

5. **The tag stays armed.** `#agent` means "launch when the rule allows," not "launch in this instant or never." A held request is re-resolved on each dispatch pass. When the earlier task later gains a live landing agent, or lands successfully, the same reservation launches. Removing the tag clears the hold. This stays valid only because the predecessor's agent link is excluded from `intent_digest` and is not copied into the task subtree.

6. **Launch with no wait when nothing is left to wait for.** A predecessor a person already finished, or an agent already landed successfully, is not a park. Emitting a wait against a finished bead would be noise, and a bead-only wait that is already closed releases immediately anyway.

7. **Hold when the predecessor is open and has no live landing agent, when that agent failed or was canceled, when the target is missing or ambiguous, or when the agent-wait edges cycle.** Do not emit `%wait` against an unresolved name. Those park forever. Do not launch anyway: a silent ignore makes the configured label a lie.

8. **The wait is successful landing of the predecessor's own bead.** Name the landing agent (bead assignee, else the recorded owner, else `.plan` or `.final` by the swarm rule, else the single agent) and the full bead id. Default epic-follow stays on, so a planner that has only submitted a plan does not release the waiter. Add an optional `resolution=done` on bead waits, default unchanged, so a cancel does not release them. If today's `%wait(agent, bead=)` cannot express "closed done" — and `wait_status.py` shows it cannot — that keyword is part of this feature, not a follow-up. The acceptance test is the one that would have failed: the later agent does not start at plan approval, and it does not start when the earlier bead is canceled.

9. **Every segment of the launch carries the predecessor wait.** A swarm's researchers must not start at t=0 while only the owner is parked. Sibling waits the swarm compiler already emits stay, and they combine by conjunction. Do not use a hood wait for this. A hood misses members launched later and releases when empty.

10. **v1 labels are successor labels that also opt into the agent wait.** No second list in SASE config. Bob does not import SASE. The Mac capture client shows Bob's verdict and adds no policy of its own. Direct agent-wait targets only: if B is itself parked on C, B's bead is not done until C is, so the chain holds together without a graph walk.

11. **A relation edited after launch does not retarget the running agent.** Re-resolve immediately before launch so a redo does not pin a dead name. After launch the pin stays. The chip says the edge is pinned. The next generation reads the new edge. Decision `task-text-stays-live-on-its-bead` is why this is honest rather than a bug.

12. **A predecessor canceled after the waiter has already parked stays parked.** v1 does not auto-cancel the waiter. The chip names the cancel, the walk still skips it, and a person drops or relaunches. Auto-fail here would surprise.

I would not auto-launch the source merely because the target was parked by a person with no agent. That moment stays the existing successor offer.

## Launch rule

The later agent starts after every earlier agent-wait task is done, or it parks on the live agent that is still landing an unfinished earlier task. It does not launch while any of those tasks is open with no landing agent, open under a failed or canceled landing agent, canceled, missing, ambiguous, or part of a cycle.

| Earlier task, at the moment of the pass | What the later `#agent` does |
| --- | --- |
| Done, by a person or by an agent that closed the bead done | Launch, no wait line |
| Open, live landing agent, bead not closed done | Launch, then park on that agent and that bead |
| Open, no agent yet | Hold. Chip: waiting for an agent. Same tag launches on a later pass |
| Open, landing agent failed or canceled | Hold. Chip: earlier agent failed. No launch |
| Canceled, missing, ambiguous, or in an agent-wait cycle | Hold. Chip names which. No launch |

Several predecessors are a conjunction. One hold holds the launch. One still-running predecessor parks the launch even when the others are done. The pin is a list of `{agent, bead}` on the waiter bead, written at draft and refreshed on the last pass before launch.

## What each note shows

The stored edge is one line on the later task's LINKS row. The earlier task's LINKED FROM row is generated, as it is today. The plugin decorates both from Bob's verdict. The recipe bytes do not change. The agent name is not written into either task.

![What does each task show while one agent waits?](sase_blocker_relations__grk.tasks.png)

*What does each note show while one agent waits? The earlier note, "Parse the grammar," keeps its landing agent and paints Linked from as `starts before · holds`. The later note, "Write the guide," paints Links as `starts after · waits` and its agent chip as `Waiting · after that task`. The dotted edge is the same stored relation. The recipe is unchanged. Subgraph titles sit close to the frame; the node text is the label to read. Rendered with mermaid-cli 12.0.0. SVG 628.695×402 px, fit 100 percent.*

| Moment | Later task, Links | Earlier task, Linked from | Later task, agent chip |
| --- | --- | --- | --- |
| `#agent` on, no predecessor agent yet | `starts after · waiting for an agent` | `starts before · will hold an agent` | none yet |
| Predecessor running, later parked | `starts after · waits` | `starts before · holds` | `◌ Waiting · after “Parse the grammar”` |
| Predecessor failed, launch held | `starts after · held` | `starts before · failed` | `◌ Held · earlier agent failed` |
| Predecessor landed, later running | `starts after · landed` | `starts before` | the ordinary running chip |
| Cycle | `starts after · cycle` | `starts before · cycle` | none |

Waiting uses the info callout and the circle glyph already used by Claimed, Queued, and Held. It does not use the question glyph. The `]a` walk counts `needs_you`, `failed`, `review`, and `review_thin`. It does not count `waiting_on`.

Two predecessors read `starts after · waits · 2`. The agent chip names the earliest still-open title. The rest sit in the chip detail, not in a new panel. When the predecessor has landed and the later agent is running, the hold word drops to a quiet `landed` and then disappears once the later task itself is done. A finished chain should look like ordinary history.

The authoring moment uses the consequence strip relations already have. Capture and the link stage show one of these, in Bob's words, before the note is written:

- `↪ waits for “Parse the grammar”`
- `✓ already landed`
- `◌ held · no agent on “Parse the grammar” yet`
- `◌ held · cycle`

After launch, a relation edit paints `starts after · waits · pinned` on the running task. The work log adds a suffix to the existing picked-up stamp, `picked up · waiting for <agent>`, and does not add a child line.

The earlier task's own questions stay Needs you on that task. The later task stays Waiting. The two walks do not merge.

## How it is built

Five slices, one release for the three that share the new state word. The planner owns the plan; this is the shape those workers need.

**Bob.** Add `relations.agent_wait_labels`. A label may appear there and in `successor_labels`. A label that also appears in cancel, complete, or merge is dropped from every list, including the new one, with the existing overlap warning. On each relation target in the requests snapshot, add `agent_wait: true` when the label qualifies, and omit the field otherwise. Publish the short verdict strings above for chips and capture. Do not write the verdict into the task body. Add note state `waiting_on`, non-terminal, dispatch-written, walk-ignored, callout `[!info] ◌ Waiting`. Prove that an agent-link-only change on the predecessor leaves `intent_digest` unchanged.

**SASE.** Accept an optional `resolution=done` on `bead=` waits. Omitted, behavior stays "any close," so existing prompts do not move. Present, the bead must be closed done; cancel, decline, and an open bead keep the waiter parked. Reopen still does not re-park once released. Teach `compile_sase_block_task_prompt` and `compile_sase_block_swarm` to prepend one wrapper line per pinned `{agent, bead}`:

```text
%wait(<owner>, bead=<full-id>, resolution=done)
```

The line sits with `%id`, on its own line, before the authored body, on every direct launch and every swarm segment. Authored waits and sibling waits stay after it and still have to resolve. The wrapper is not part of the recipe digest.

**sase-bob.** From the requests snapshot, classify each agent-wait target: landed, live, missing, failed, canceled, ambiguous, cycle. Store the pin list on the waiter bead at draft. Re-resolve on the pass that launches. Hold instead of launching in every hold row of the table. Harvest maps a predecessor agent/bead wait to `waiting_on`. It keeps human gates and questions on `needs_you`. The research special case that treats "planner waiting on its own lead" as progress must not treat this external wait as "the planner has started."

**Plugin.** Draw the Links and Linked From suffixes and the Waiting chip from the published fields. Unknown `waiting_on` must not ship ahead of this drawing, or the note shows no status.

**Home config.** Add `starts after` to `agent_wait_labels` beside the existing `successor_labels` entry. Update the label sentence with `bob relations describe` so it mentions the agent wait and still says the checkbox is not blocked. That sentence is a journal write, not a line in the config file.

Bob still emits no `%wait`. SASE still reads no vault. The plugin still invents no policy.

## Checks

- A successor label also listed as an agent-wait label keeps both effects. The same label listed as a cancel label is dropped from all of them.
- Changing only the predecessor's agent link does not change `intent_digest`.
- A direct prompt contains `%wait(<owner>, bead=<full-id>, resolution=done)` before the body, and the body equals the authored block.
- Every swarm segment has that line, and an internal sibling wait is still present.
- A failed predecessor does not launch. A missing agent holds and launches on a later pass once an agent is live. A cycle holds both ends.
- An already-landed predecessor launches with no wait line.
- A parked waiter does not start when the predecessor's planner submits its plan, and it does not start when that bead is canceled.
- The needs-you count is unchanged while a waiter is parked. A question on the earlier task still counts there.
- A relation added after launch does not appear in the running prompt. The chip says pinned.

## Limits

A redo of the predecessor after the waiter is already parked does not move the pin. The chip says who it is waiting for. Retargeting a live wait is a later feature.

v1 does not auto-cancel a parked waiter when the earlier task is canceled. The person drops it.

Agent-wait labels that are not also successor labels are out of scope. The config warning is the whole feature for that case. A non-successor label with a blocking meaning would reopen the "relations never block" contract this design is careful to leave closed.

## Recommendation

Ship `starts after` as both the successor offer it already is and an agent-wait label. On `#agent`, launch immediately when every such predecessor is done, park on the live landing agent and the full bead id with `resolution=done` when one is still landing, and hold with a named reason otherwise. Draw `starts after · waits` and `starts before · holds` from that verdict, and draw the parked agent as `◌ Waiting`, off the needs-you walk. Leave the fence, the checkbox, and the human offer untouched.
