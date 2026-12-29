# Resume the same bead after the run is actually over

[sase-bob](https://github.com/bobs-org/sase-bob) · [bob-cli](https://github.com/bobs-org/bob-cli) · [sase](https://github.com/sase-org/sase) · 2026-12 · Design study

This is a proposal for behavior that is not shipped. It should not be linked from those repositories' docs until a resume path lands. Current docs stay authoritative.

## Recommendation

**Build a successor run that keeps the bob task bead and replaces the agent card.** When someone asks an agent to work that bead, or to implement the plan that names it, and the previous owner is gone and the attempt did not finish, sase-bob should supersede the failed card, reassign the same bead, and harvest the new run's return onto a new note. Bryan then accepts one card, and the plan, the child epic, and the return all still name the original bead.

Do not rewind a `failed` note to `running`. Do not kill or abort a live owner. Do not mint a second bead for this continuation. Redo already mints a second bead, and it should keep doing that for a finished attempt.

![A later ask resumes the same bead only when the owner is gone, the attempt did not finish, and the ask names that bead or its plan. A live owner is refused, a finished attempt stays for redo, and a retag still starts a new bead.](bob_bead_reclaim_after_failure__grk.png)

Rendered size: 722 × 736 px; fit scale: 90.4%. Mermaid CLI 12.0.0.

## What the recording shows

The task attaches a nine-second screen recording with no audio. The only keystroke cue is a window switch. The first frame is a task whose agent card is already failed. The later frame is a coder prompt pointed at a plan file. That session's context shows the original bead as something the coder read, because the plan tells it to finish and close that bead. The coder is a different agent from the failed run, and nothing in the prompt binds the bead to the coder.

That is the hole. The work people reach for after a failure is "implement the plan" or "work this bead." Neither one makes the new agent the run whose return the card will accept.

## Is this a good idea?

Yes. A failed swarm currently leaves an open bob bead assigned to a dead owner, a plan that names that bead, and a card stuck on `failed`. The next agent can do the work and still leave Bryan with nothing to accept.

The idea goes bad if "re-claim" means any of these:

- Rewinding the same note from `failed` to `running`. bob-cli refuses that with `state_regression`: within one run, a terminal state never returns to an active one (`bob-cli/src/native/agents/note.rs`). A different `--run` on that update is treated as an older generation and does not change the state. The ledger agrees. `failed` may move only to `review`, `review_thin`, `declined`, or `dropped` (`sase-bob/src/bob_sase/ledger/states.py`).
- Killing the previous agent, or sending it an abort, as a side effect of asking someone else. A live worker can be mid-return. Drop already leaves a live worker running. `sase bead work` already refuses to launch when the owner is still alive.
- Minting a new bead the way redo does. The plan, the tale frontmatter, and `parent_bead` on a child epic all name the original bead. A second bead makes the plan close the wrong object, and the ledger cannot hold two rows with one `bead_id` (`bead_id TEXT UNIQUE` in `sase-bob/src/bob_sase/ledger/schema.py`).

A related study, [Keep the card calm while the epic is still alive](../agent_card_restart_resilience__grk.md), draws the line this proposal starts from. While an epic is still retrying, harvest should not say the run is over. Once the card is honestly failed, the run is over, the note stays terminal, and a later ask is a new run.

`decisions:run-links-to-its-bead` is a neighboring rule, not this one. It says a run that works on some other existing bead gets its own bead and a `works_on` link, and that two runs must not block one bead at the same time. Resume is sequential ownership of the bob tracking bead. It should not nest a child under that bead, and it should not add a second `works_on`.

## What the code does today

**Asking sase to work the bead moves the assignee and leaves the card.** `sase bead work` on a task reassigns `assignee` and sets `in_progress` when the former owner is not live (`sase/src/sase/bead/cli_work_task.py`). It never talks to bob. The failed note stays the task's link. Harvest skips a terminal row except for a narrow correction (`sase-bob/src/bob_sase/harvest.py`).

**That correction cannot see this coder.** It runs only when the failure is under seven days old, the reason is one of `no return`, `run failed`, or `no answer`, the row is still the current generation, the mode is not research, and enforcement is off. It then trusts the host verdict of the original worker name. A verdict of `failed` becomes a failed note before the bead's return is considered (`map_enforced_note` in `sase-bob/src/bob_sase/enforcement.py`). A coder with another name never qualifies. The plugin default for `enforcement.enabled` is false; when a deployment turns it on, this correction is skipped entirely.

**Claiming the task again mints a new bead.** A new `sase bob claim` sees a terminal generation, drafts a new bead, and binds with `--supersedes` (`sase-bob/src/bob_sase/claim.py`). That is the right shape for a new attempt, and the wrong bead for a plan that already names the old one. `assign_in_progress_in_store` will not hand an `in_progress` bead to a different assignee, so the claim path cannot adopt the old bead even if it wanted to.

**A raw coder prompt does not bind the bead.** Tale plans stamp `bead:` from the active bead when they are proposed, and epic plans stamp `parent_bead:` (`sase/src/sase/main/_plan_propose_archive.py`). `sase plan approve` can put `%id(bead=...)` on the coder it launches. The `#coder(plan)` macro itself is only "implement this plan" (`sase/src/sase/macros/coder.md`). A hand-written coder prompt, which is what the recording shows, does not read that frontmatter and does not set `SASE_BEAD_ID`.

**Redo is the finished-attempt path.** A change request on `review`, `review_thin`, `failed`, or `declined` drafts generation N+1 with a new bead and `derives-from` (`sase-bob/src/bob_sase/reactions.py`). The new bead is required by the unique `bead_id`. Keep that for review. A failed attempt that left the original bead open is a different event: the attempt did not finish, and the existing plan is the rest of the same attempt.

## Adjustments to the request

These are changes to the request as written. Each one is load-bearing.

1. **Re-claim the bead. Supersede the card.** The bead id stays, because that is what the plan and the return name. The agent note does not stay. A new note, a new request id, and `--supersedes` on the old stem keep "a terminal state never returns to an active one." The old note remains `failed`, with `next` pointing at the successor. The work log already knows how to say that someone picked up after the previous link.

2. **A live owner stops the ask.** Alive means what `sase bead work` already counts: running, waiting, sitting at a gate, or held for recovery, and also a live agent of an open child epic under this bead. The ask launches nothing and names that owner. Hijack stays the manual tool when the workspace should be kept. An automatic abort is a message the model can ignore, and a kill races a return that may be about to land.

3. **Review and accepted are not resumable.** Those cards are waiting for Bryan. Accept, drop, or redo. Redo keeps minting a new bead. Resume is for `failed`, and for `declined` when the bead is still open and someone explicitly asks to work it or its plan.

4. **A retag, or a changed task recipe, still starts a new bead.** That is how someone deliberately starts over. Resume on those paths would drag an abandoned plan back onto a task whose text changed. Resume from a plan only when that plan's `bead` or `parent_bead` is still the newest generation's bead. If a newer generation already exists, refuse the old plan.

5. **An open child epic is the work, not a second coder pass.** If the bead already has an open child epic and its agents are gone, resume the card and continue with `sase bead work` on that epic. A fresh `#coder` over the same plan would start a parallel implementation.

6. **Copy a previous partial or declined return onto the bead before the successor replaces it.** `sase bead return` replaces the stored record. The successor should still replace it. The previous outcome has to be on the bead as a note first, because this path does not draft a new description the way `previous_run` does for a new bead.

7. **Leave the seven-day correction alone.** It repairs "we marked this same run failed, and then its own return showed up." It is the wrong hook for a different agent. Widening it would blur the two studies above.

## How resume works

One operation in sase-bob, called before the new agent is launched:

1. The newest generation for the task is `failed` or `declined`, its bead is open, it has no `done` return, and no newer generation exists.
2. The owner is not alive, by the check above.
3. Release `bead_id` on the old ledger row. SQLite unique allows many nulls. Store the id in a new non-unique `released_bead_id` so history and doctor can still see it. The old row stays `failed` or `declined`.
4. Open generation N+1 on the same anchor, with the same `bead_id`, the successor's run, and the successor's assignee. Do not draft a second bead. `request_for_bead` keeps returning one row, the live one.
5. Bind a new agent note whose `bead` is that id and whose stem is new. `--supersedes` the old stem when it is still the link. If the run was logged and the line has no link, add the link instead. `preclaim.note_for` must ignore a note that already has `next`, or two notes naming one bead raise `Conflict`.
6. Reassign the open bead to the successor. `assign_in_progress_in_store` has to allow that when the current assignee is the dead owner. `sase bead work` already reassigns through its own update; the card and the assignee have to move in the same step.
7. Launch the successor with `SASE_BEAD_ID` set to that bead. Harvest of the new row writes `review` from the successor's return. The old row stays terminal and is not corrected into the new result.

Call that operation from three places:

| Ask | What resolves the bead |
| --- | --- |
| `sase bead work <bob-bead>` | The bead in the command. Resume, then the launch that already exists. |
| `sase bob claim`, or a prompt that works the vault task | The task's current bead, and only when the recipe still matches. A changed block keeps today's new bead. |
| `#coder(plan)`, `sase plan approve`, or `sase bead work <plan>` | Frontmatter `bead` or `parent_bead`, not an id mentioned in prose. Then bind `%id(bead=...)`. |

The third path is the one the recording missed. Reading frontmatter is what makes "implement the corresponding plan" mechanical. A prose mention of some other bead must not steal it.

A logged failed run is the same operation. The old note stays in the agent log. The new note is the link on the task.

## What to verify

1. A failed direct bob bead whose process is gone: `sase bead work <id>` leaves the old note `failed` with `next`, links a new `running` note, keeps the bead id, and reassigns the assignee.
2. That successor's `done` return moves the new note to `review` with the return. Accept completes the vault task. The old note stays failed.
3. `#coder` on a tale whose frontmatter `bead` is that id does the same before the coder starts, and the coder's id directive is that bead.
4. A still-running owner: both asks launch nothing and name the owner.
5. A `review` note: neither ask resumes. Redo still allocates a new bead id.
6. The ledger never has two rows with the same `bead_id`. The failed row's id is in `released_bead_id`.
7. A superseded note does not make `preclaim.note_for` raise `Conflict`.
8. An open child epic whose agents are gone continues through `sase bead work` on the epic after the card resumes.

The sase-bob real-sase end-to-end harness is the right place for the card cases. The coder case belongs next to plan-approve's `%id(bead=...)` launch.

## What this leaves alone

- The seven-day mistaken-failure correction.
- Redo, drop, and accept.
- Retag and recipe-change generations.
- In-epic retries that should never have been marked failed. That is the other study.
- `#for` / `works_on` runs, which already have their own bead and must not be folded into this one.
