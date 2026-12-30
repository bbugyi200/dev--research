# Handing a task to an agent from the task's own line

[bobs-org/sase-bob](https://github.com/bobs-org/sase-bob/blob/main/src/bob_sase/tick.py)
· 2026-12 · Public research edition

Tag a task in Obsidian, and the same line soon names the agent that took it. When the
agent finishes, the line shows that a result is ready to review. Starting an agent was
already easy. The hard part was finding out later which agent had the task, what it
returned, and what still needed a decision. So the design puts the agent's name, its
evidence, and the review on the task, and treats automatic launch as a convenience.

This edition keeps the decisions that sase-bob still follows and the alternatives that
lost. It was checked against the code in December 2026. The examples are invented, and the
[dispatch reference](https://github.com/bobs-org/sase-bob/blob/main/docs/dispatch.md)
describes current behavior in full.

## What the reader sees

A tagged task:

```markdown
- [ ] #task Shorten the export dialog #agent ^export-dialog
```

After pickup:

```markdown
- [/] #task Shorten the export dialog [[agents/2026/atlas-k3|🤖 atlas-k3]] ^export-dialog
	- 🛠️ **WORK LOG**
		- *2026-12-14 09:30* — 🤖 atlas-k3 picked up
```

The agent is named after its bead, SASE's record of the work, so the task line and the
bead share one name. In Obsidian, a
[chip](https://github.com/bobs-org/bob-plugins/blob/master/docs/agent-chips.md) after the
link shows the state, such as `● 12m` or `✓ review · 3`.

## One owner for each kind of write

| Codebase    | Owns                                                       |
| ----------- | ---------------------------------------------------------- |
| bob-cli     | Every byte written to the vault                            |
| sase-bob    | Routing, beads, launches, and the state of each request    |
| bob-plugins | What Obsidian displays                                     |

sase-bob reaches the vault only through
[`bob` commands](https://github.com/bobs-org/sase-bob/blob/main/src/bob_sase/bob_client.py),
and bob-cli imports nothing from SASE. Agents don't edit the vault. A question task is the
one exception: its agent records the answer through `sase bob answer`, and `bob` still does
the writing.

| Alternative                             | Why it lost                                                                                   |
| --------------------------------------- | --------------------------------------------------------------------------------------------- |
| Put the whole loop in bob-cli           | The vault tool would have to know about SASE projects, beads, and launches.                   |
| Launch directly from an Obsidian command | It leaves no durable request, and it works only on a machine that can start agents.          |
| Extend SASE's GitHub issue mirror       | The mirror pulls in drafts that never launch. This loop launches work and writes results back. |
| Sync the whole backlog into beads       | It creates a second backlog to maintain. Only tasks that someone hands over cross.            |

## The tag is a request, and the link is the record

`#agent` asks for an agent. Pickup removes it and puts the agent link in its place.

- **`#agent` won over `#sase`.** People already used `#sase` to mean "about SASE". A later
  task on that topic would have started an agent by accident.
- **The link sits on the task's own line.** The study also considered a child bullet, a
  status field, and a new checkbox status. Queries and search results show the task line but
  not its children, and the link stays readable without any plugin.
- **Later changes go to the agent note.** Progress, evidence, and the return are written to
  the note behind the link. Frequent edits to the task itself would risk sync conflicts.

A task that can't be dispatched gets one warning row that names the reason and a fix. The
row clears once the cause is gone.

## Claim first, then launch

Obsidian saves while you type, and vaults sync in the background, so a tag may be
half-typed or about to vanish.
[Intake](https://github.com/bobs-org/sase-bob/blob/main/src/bob_sase/intake.py) therefore
waits until the tag looks the same twice, and each write names the version of the task it
expects. The order of the next steps keeps a crash from leaving an agent that no task names:

1. **Draft** an `open` bead, which nothing launches yet. Its `external_ref` identifies the
   request, so a retry finds the same bead and doesn't create another.
2. **Claim** the task in one guarded write: remove the tag, add the link, move the task to In
   Progress, and log the pickup. If the task changed, nothing is written.
3. **Launch** only after approval and a fresh check of the task, its destination, and the
   bead.

If a launch was handed to SASE but never confirmed, the request is held as
`launch unproven`. Starting it again could put two agents on one task.

## Approval belongs to one request

The [launch gate](https://github.com/bobs-org/sase-bob/blob/main/src/bob_sase/launch_gate.py)
asks a person to launch or drop each request, or a batch when many arrive at once. A machine
can instead be switched to approved launch, where every claimed request gets its own grant.
A recipe that runs shell substitutions always needs a person.

The rejected alternative approved whole types of beads. That would have let any agent that
can file such a bead start more agents. Agents can't file beads of the
[`bob` type](https://github.com/bobs-org/sase-bob/blob/main/src/bob_sase/task_types.py)
themselves.

## A result is a claim until the run settles

An agent returns an outcome, a summary, a way to check the work, and evidence, or it says
why there is none. With
[enforcement](https://github.com/bobs-org/sase-bob/blob/main/src/bob_sase/enforcement.py)
on, the bead can't close as done without that return, and Review appears only after SASE
also confirms that the run finished. A closed bead alone doesn't count, because a run can still
fail while its work is being committed.

- **Only a person settles the task.** The loop never marks it done.
- **Missing evidence stays visible.** The chip says `no evidence`.
- **Asking for changes starts a new generation.** It gets its own bead, linked to the
  previous one, and the feedback travels with it. One bead always means one request and one
  return.
- **An old tag doesn't start a second run.** When a consumed tag reappears, sase-bob checks
  the task against its last request before it accepts a new one.

## Exposure fails closed

A bead store can be public, so
[routing](https://github.com/bobs-org/sase-bob/blob/main/docs/dispatch.md#routing-and-exposure)
decides who could read a task before anything is copied.

- A project named on the task wins. Otherwise the nearest parent note that names a SASE
  project sets the destination. With no match, or an ambiguous one, the task is refused.
- Public stores are refused until the owner opts in. A store whose visibility is unknown
  holds the task.
- Tasks under notes listed as private never route to a public store, whatever the other
  switches say.
- Tasks that link saved email run only in private projects.
- Task text reaches the agent as quoted data, so macro-like text in it never expands.

## What changed after the study

| The study proposed                                      | sase-bob today                                                                                            |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Separate tags for direct, plan, and research work       | One tag. A `sase` block under the task holds the recipe.                                                  |
| Recover from the vault, with no journal                 | A ledger on each machine records every step. It stores identifiers and digests, never vault text.         |
| One machine runs the loop                               | Each configured machine handles the tasks it owns.                                                        |
| Wait a fixed minute for a tag to settle                 | Two sightings with a whole vault sync between them, which usually takes less time.                        |
| An approval field on each bead                          | A gate or a grant for each request.                                                                       |
| A daily cap, and a pause when reviews pile up           | sase-bob never refuses a task for either. It limits launches per tick and asks once about a large batch.  |
| The agent works from the task as it was at pickup       | Optional live updates send later edits to the bead and tell the agent.                                    |
| Ask before stopping an agent whose task was closed      | Canceling the task stops its agents. Marking it done lets them finish.                                    |

## Related studies

- [Host-resolved evidence links](../agent_evidence_link_resolution/agent_evidence_link_resolution.md)
  explains how evidence on an agent note becomes a link you can open.
- [Copies of linked tasks](../recursive_task_snapshots/recursive_task_snapshots__final.md)
  covers how much context from other tasks an agent gets.
- [Linked research reports](../bob_task_report_links/bob_task_report_links.md) covers how a
  bead names the reports behind a task.
- [Reviewing a plan from its Agent Card](../obsidian_plan_review/obsidian_plan_review.md)
  covers reading and approving a plan in Obsidian.

[sase-bob studies](../public_repositories.md#bobs-orgsase-bob) · [All topics](../public_repositories.md)
