# One live recipe, and an agent log for every run before it

File a finished or failed SASE run into a new **agent log** on the same Obsidian task, clear that run off the headline, and let the next `#agent` start a new bead that derives from the previous one. Keep the rule that a task owns one live recipe. Do not run two agents for the same task at once.

This is a good idea. Sequential runs are already possible, and they already fail the test the request sets: after a few attempts, the task no longer shows what was asked or what came back, and Drop on a failed run does not stop the agents. The fix is a managed log plus a sharper Drop, not a second live SASE block.

This is one researcher's recommendation for the planning swarm. It describes a design to build. It is not the canonical public edition of how these repositories work today.

## Recommendation

Pressing `d` on the Agent Card after a run has returned, or after it has failed, files that run and disarms the task. The task then looks idle: no `#agent`, no robot link, no direct `sase` fence. The run sits in an agent log entry that is one quiet line until it is opened. From there, a new fence and a new `#agent` are a deliberate next attempt. Task Card **Run again** (`n`) files the same way and then puts the recipe back for editing, so the history is not skipped when the next run starts immediately.

The next bob task bead always gets a `derives-from` link to the previous run's bead. A clean return closes that previous bead as `superseded`. A failed or stuck run cancels it the way canceling the task already does, which stops its agents.

## Is this a good idea?

Yes. A task that takes more than one attempt should read as a short history of those attempts. The agent note remains the place for the timeline, the gate, and the raw return. The task should carry enough that opening the note is the exception.

I would not build a pile of live SASE blocks, and I would not keep every past robot link on the title. Dispatch, tidy, merge, and the digest all assume one direct fence (`decisions:task-owned-sase-blocks`). A fence nested under a log is already inert. That is the right place for a recipe that has finished.

I would also not replace **Request changes** (`r`). That path is "run this same recipe again with this feedback." Filing is "this attempt is over; the next recipe can be different, and it might not start today." Both belong on the card. Enter stays **Accept**.

What I would change in the request is listed under [Adjustments](#adjustments). The ones that matter most: do not cancel a successful return, do not let `d` interrupt a run that is still going, and do not let filing steal a recipe that was edited for the next attempt.

## What the code does today

A task has one direct `sase` fence, in the zone between managed links and requirements. Fences at depth 2 or more, including under a log, are prose. Bob stores the payload as opaque text, and `bob agents requests` reports a `sha256:` over those bytes. Bind consumes `#agent` and leaves the fence in place so the run can be inspected or redone. A fence with no `#agent` launches nothing.

Dispatch turns one settled `#agent` into one ledger generation, one `bob` bead, and one agent note. Another generation is allowed only by naming the terminal generation it supersedes. Intake refuses a re-tag whose headline does not still link the previous bead (`retag_needs_link`: "this request already ran · keep its 🤖 link and tag again, or remove the tag"). The ledger chain lives in the dispatch database on the owning machine. The durable bead link `derives-from` is written for a redo and for `sase bob claim` when a prior stem is passed. The ordinary dispatch draft does not write it. **Run again** therefore starts generation N+1 in the ledger and does not link the new bead to the old one.

The Task Card already has the sequential gesture. On a task whose agents have all ended, `n` opens the recipe and Enter launches again. The old robot link stays until the new agent picks the task up, and then the new link replaces it. `e` edits the recipe for that next run. `x` takes back a tag that nobody has picked up and keeps the recipe. Request changes is the other re-run, and it already mints a bead that derives from the previous one.

Drop does not do any of this. `bob agents drop` sets the note to `dropped` and does not touch the task. The card offers it from `needs_you`, `queued`, `held`, `review`, `review_thin`, `failed`, and `declined`. It is absent while the note says `running`, and it is absent for `accepted` and `unknown`. After Review, including `failed` and `declined`, the bridge marks the bead `left_open` and does not close it. Before launch, it closes the bead only when it is sure no worker is live, through `close_in_store`, which records a machine cancel. A person's cancel is a different call: `cancel_in_store` stamps bridge origin, closes the bead as `canceled`, and `stop_bead_agents` stops the agents. That is the path canceling the Obsidian task already uses. `decisions:canceled-bead-stops-agents` says a cancel stops agents only when the close origin is `human` or `bridge`, and that a `done` or `superseded` close stops nobody.

So the holes are specific. The recipe and the return leave the headline with no copy on the task. The next bead is unlinked on the normal path. Drop on a failed run leaves the bead open and leaves any leftover agents running.

## What `d` should do

```mermaid
---
title: "What should D do with this run?"
accTitle: "Agent card D by run state"
accDescr: "D leaves a live run alone, abandons a request that was never picked up, files a clean return, and files plus stops agents when the run failed or is stuck."
config:
  flowchart:
    rankSpacing: 28
    nodeSpacing: 16
    wrappingWidth: 220
---
flowchart TD
  Q1{{"`**Has this run ended?**`"}}
  Q2{{"`**Clean return?**`"}}
  LIVE["`**Leave it**<br/>D stays off`"]
  DROP["`**Abandon request**<br/>Keep the recipe`"]
  FILE["`**File the run**<br/>Supersede the bead`"]
  STOP["`**File and stop**<br/>Cancel as the person`"]
  Q1 -->|Still running| LIVE
  Q1 -->|Not picked up| DROP
  Q1 -->|Ended| Q2
  Q2 -->|Yes| FILE
  Q2 -->|No| STOP
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class Q1,Q2 decision
  class LIVE,DROP muted
  class FILE outcome
  class FILE proposed
  class STOP risk
  class STOP proposed
```

D files a finished or failed run into the agent log and clears that run off the headline. A request that has not been picked up is still only abandoned, and a run that is still going is left alone.

Arrows are exclusive: one answer leaves each question. Solid boxes are today's behavior. Dashed boxes are the new filing behavior.

Rendered with Mermaid CLI 12.0.0. Rendered size: 757.9 × 538 px; fit scale: 86.1%.

| Note state | `d` | Task | Bead |
| --- | --- | --- | --- |
| `running` | Hidden | Unchanged | Unchanged. Cancel the task to stop the run |
| `needs_you`, `queued`, `held` | **Drop**, as today | Recipe and link stay | Unchanged when a worker is live. Otherwise the existing pre-launch cancel |
| `review`, `review_thin` | **File run** | File, then clear this run | `superseded`, this bead only |
| `declined`, and no agent still live | **File run** | File, then clear this run | `superseded` |
| `failed`, `unknown` | **File run** | File, then clear this run | Person's cancel, which stops agents |
| `declined` while an agent is still live | **File run** | File, then clear this run | Person's cancel |
| `accepted` | Hidden | The task is already closed | Already settled |

"No agent still live" means the same check the bridge already uses before it will close a bead on Drop: the bob bead is not in progress, and no named agent for that generation is live. An unknown answer is treated as live, so the file takes the stop path rather than a superseded close that would leave a worker behind.

Filing is one bob transaction, owner-checked, human-only, same actor rule as Drop today. The card writes the note to `dropped` and the task edit together. The bridge, on a later tick, settles the bead. The keypress does not wait for agents to stop. The cancel desk already retries that stop.

Clearing this run means:

- Remove the robot link only when it points at the note being filed.
- Remove `#agent` only when it still belongs to this generation. A tag that dispatch has already reserved for a newer generation stays.
- Remove the direct fence only when its digest is still the digest this generation reserved. Otherwise leave the fence. It is the next draft.

The fence stored in the log is the recipe frozen on the bead at draft (`sase_block` on the bob task, which live updates do not replace). When the live digest matches, bob moves those bytes into the log. When it does not, the bridge supplies the frozen payload and bob inserts that. If the frozen payload cannot be read, the entry is still written, with one inert line `Recipe kept on the bead`, and the live fence stays.

A second `d` on an already dropped note stays a no-op, including when the log already has an entry for that bead.

While a child epic of this bead is open, or any named agent for it is live, a `review` file is refused with the same reason Run again is dimmed: the run has not ended. `failed` and `unknown` are the exception. They use the person's cancel, which already closes open children and stops their agents.

## The agent log

Add one managed log, `🤖 **AGENT LOG**`, as the last log header so Cancel, Schedule, Work, Rotten, and Reopen stay where they are. Entries are newest first, minute-stamped at write, and append-only. The header is born with the first entry. Plugins-off, the bytes are ordinary Markdown. In Live Preview and Reading view the header takes a quiet robot stroke from the same family as the other log marks, each entry takes the faint timeline tick, and the entry's children start collapsed. The caret line shows the source, as with every other mark.

The visible row is the stamp, the state word, the duration when both start and end are known, the mode when it is not `direct`, and the agent-note link. The painter clips the first child onto that row after an em dash, and appends an evidence count when it is not zero. The bytes keep a short header so the source stays a log line. The summary is not copied into the header.

````markdown
- [/] #task Fix images from Google Keep! ^gkeep-images
	- The image should be rendered and Z should work on that line.
	- 🤖 **AGENT LOG**
		- *2026-12-28 18:40* — Review · 18m · [[agents/2026/bob-cli-k3|bob-cli-k3]]
			- Render embedded images the way a clip does, and make Z work on that line.
			- Check: open the task and press Z on the image line.
			- Evidence · [open ↗](https://github.com/bobs-org/bob-cli/commit/example)
			- ```sase
			  +bob-cli
			  Render embedded images and make Z work on that line.
			  ```
	- 🛠️ **WORK LOG**
		- *2026-12-14 18:33* — 🤖 bob-cli-k3 picked up
````

The real fence is indented under the entry, and its backtick run is longer than any run inside the payload, which is the rule bob already uses for a live fence. The sample above is the shape, not the fence-length algorithm.

| Child, in order | When it is present | Why it is here |
| --- | --- | --- |
| Summary, or the dispatch reason when there is no summary | The note has one | The sentence that makes the note unnecessary. Agent text, escaped with the same inert rules as the note, so it cannot become a task, a tag, or a link |
| `Check:` plus the verify line | The return has a verify line | How to judge the run without opening the note. Same inert rule. One line, the 240-character return field, not a pasted report |
| Evidence | The note has rendered evidence | The links the note already validated. At most five, then `N more on the note`. No raw evidence text |
| Quiet facts | Only when nonzero | `missed N edits`, `N commits`, `report <ref>`. A failed plan or swarm also keeps its last progress, such as `4 of 6` |
| The recipe fence | The frozen payload was readable | The block that actually ran |

State words match the chip: `Review`, `Review · no evidence`, `Declined`, `Failed`, `Unknown`. Duration is launch to end. `Plan` or `Research` is written on the header. `direct` is omitted. The link is the lead note, which is the note the headline already had. Member notes stay one hop from that note. The bead id is written on the header only when it is not already the link stem, so a normal run does not say the same name twice.

The summary is a projection. The return fields are already one line each (`summary` at 160 characters, `verify` at 240). Copying the note body, the timeline, the prompt, the model string, or the machine name would clutter the task with things the chip and the Work Log already showed, or with things only the note can keep honest. The model and the host stay on the note. The Work Log pickup line stays as it is. Filing does not add a second Work Log row.

The idempotency key is the bead id, recovered from the link stem when they match and from the header when they do not. A retried file that finds that id in the log writes nothing.

Sync, move, archive, split, and merge treat the log as they treat the Work Log: byte for byte, header keyed, entries newest first. Split leaves the log on the original task, with the live fence. A signed agent cannot create or edit the log, the same refusal that already protects the live fence.

Filing does not remind the agent. A returned run is finished, and logs, agent links, and the block id are already outside the live-update set. Removing a fence after return belongs to the next run.

## The next run, and the bead

After a file, the task has no headline link and no `#agent`. Intake's re-tag rule must accept that. Record `archived` on the ledger generation when the file lands. A new settled `#agent` whose current generation is that archived generation reserves N+1 even though the bead id is not on the headline. Any other missing link still refuses with today's row. Do not infer the exception by reading the log. A hand-edited log must not unlock a re-tag, and a sync race must not either.

The new bead's draft sets `derives-from` to the previous generation's bead id. Redo already does this. Ordinary dispatch and Run again should do it too. The ledger supersede chain remains the machine-local guard. The bead link is the record other machines can see. One link type is enough. Do not add a second relation.

Run again (`n`) calls the same file, then copies the frozen recipe back into the live zone and puts the caret there, with `#agent` applied when Enter launches. The copy is a new draft. The log keeps the bytes that ran. Take back (`x`) and Request changes stay as they are. Request changes does not file. The recipe is still the live one, and the redo bead already carries the lineage.

A clean file closes the previous bead as `superseded` with a reason such as `filed for another run`. That close does not use bridge-cancel, does not pass `force` down through open children, and stops nobody. A failed, unknown, or still-live declined file calls `BeadCancels.cancel`, the same person's cancel the task-cancel desk uses, with a reason such as `filed from the card`. An older SASE that cannot stop agents still files the task. The note reason then says the agents were left running, which is the desk's existing fallback, and the bead is not pretended closed.

## Adjustments

These depart from the request as written. Each one is a change I would keep.

1. **`d` files only after the run has ended or failed.** Before pickup, `d` stays Drop and leaves the recipe on the task. Filing a request that never ran would throw away the draft the user is about to fix. The card label follows the state: `Drop` before pickup, `File run` after. The key stays `d`.

2. **`d` stays hidden while the note says `running`.** Stopping a live healthy run remains canceling the task, which already waits out a status key that only passes through canceled. A file key that also kills a running swarm is too easy to hit, and it fights the request's own "wait until it returns."

3. **A clean return is `superseded`, not `canceled`.** Review, thin review, and a quiet decline close that way. The return stays a return, a finishing host completion is left alone, and an open child epic is not torn down. Cancel is reserved for `failed`, `unknown`, and any ended note that still has a live agent. Those are the runs the request wants killed, and only the person's cancel actually kills them. Today's Drop close does not.

4. **`unknown` can be filed.** The card currently offers no `d` for it. A run whose state never resolved is exactly the one that needs a file-and-stop. `accepted` stays without `d`. Reopen the task before starting again.

5. **The summary is a projection.** Store the return's summary line, its check line, up to five already-rendered evidence links, and only the nonzero facts in the table above. Store the full recipe. Do not paste the note.

6. **Run again files too.** Otherwise `n` keeps replacing the headline link and editing the only copy of the recipe, and the log exists only for people who remember to press `d` first. Run again copies the recipe back into the live zone so the user does not retype it.

7. **The log fence is the recipe the run reserved, not whatever is on the task now.** Moving the live fence unconditionally would steal an edit meant for the next attempt.

8. **The re-tag exception is a ledger fact, not a sentence in the log.** After filing, a new `#agent` may omit the old headline link. Every other re-tag still needs that link.

9. **Do not add a Work Log line for the file.** The pickup line is already there. A second stamp for the same attempt splits one story across two logs.

10. **One open attempt at a time stands.** `decisions:run-links-to-its-bead` says simultaneous runs on one bead would reopen that decision. This design never does that. The next generation waits until the previous one is terminal.

## Glossary strand

Add this to the bob-cli glossary, beside Work Log, through the memory-write path. Keyword `agent-log`. Aliases: agent log, run log.

> An **agent log** is a task-local history of SASE runs. It is one direct child, `🤖 **AGENT LOG**`, with newest-first entries stamped at the minute they are written. Each entry is one run that has left the headline: a link to that run's agent note, the return summary and the check line as inert text, the evidence links that note already rendered, and the recipe fence that generation reserved. The fence is nested under the entry, so it is not a second live SASE block. The task headline keeps the live run only. The log is not the Work Log, which records pickup and human work, and it is not the agent note, which keeps the timeline and the uncut return.

## What the implementing plan has to carry

The plan cites these decisions and extends the two anatomy records with the new log kind, rather than quietly growing a seventh role.

| Decision | What the work owes it |
| --- | --- |
| `decisions:task-owned-sase-blocks` | One direct fence. The filed fence stays at depth ≥ 2. Tidy must not hoist it |
| `decisions:task-block-anatomy` | A new log kind needs a registry entry, shared vectors, and a glyph before any writer emits it |
| `decisions:task-log-entries-are-stamped-at-write` | Minute stamp, newest first, no backfill |
| `decisions:task-text-stays-live-on-its-bead` | Filing must not remind a finished run |
| `decisions:canceled-bead-stops-agents` | Stop only through a person's cancel. Supersede stops nobody |
| `decisions:run-links-to-its-bead` | Lineage is a bead link. The design stays sequential |
| `decisions:task-card-agent-stage` | Verbs stay on the Agent Card. Run again shares the file. No second Accept |
| `decisions:machine-owns-agent-request` | The file is owner-checked on the machine that owns the task |
| `decisions:agent-tasks-land-in-today` | Re-arming `#agent` links the task into today again, once a day, as it does now |

Repos, and the piece each one owns:

- **bob-cli.** The file transaction on `bob agents drop` (or a sibling verb the card calls), the anatomy role, inert text, idempotency, docs in `docs/agents.md` and `docs/task-anatomy.md`, and the glossary strand.
- **bob-plugins.** The log mark, collapsed children, the clipped summary on the row, and the card label. Task Card `n` calls the same file. Vectors stay byte-identical with bob-cli.
- **sase-bob.** The `archived` generation flag, the re-tag exception, `derives-from` on every later dispatch draft, superseded close for a clean file, and `BeadCancels.cancel` for a failed or stuck file. Refuse a clean file while a child epic or named agent is still live.
- **sase.** No new stop rule. The person's cancel and the superseded close already exist. Change sase only if a superseded close of one bead cannot be expressed without closing open children.

Tests that pin the design:

- A fence under the agent log is not a `sase-block` row, and tidy leaves it there.
- File from review writes one entry, removes this note's link, removes a matching fence, and a second file writes nothing.
- File does not remove `#agent` or a fence whose digest is newer than the generation.
- Drop from `held` does not move the fence.
- `d` is absent while `running`.
- File from `failed` cancels with bridge origin and stops agents. File from `review` supersedes and stops nobody.
- A new `#agent` after an archived generation reserves N+1 without a headline link. A missing link on any other generation still refuses.
- The new bead's `derives-from` target is the previous bead, including a Run again that is not a redo.
- A signed agent cannot write the log.
- Merge, split, and move carry the log byte for byte.

A damaged note that shows `⋯ no status` still has no `d`. Making the card recoverable in that case is the open resilience work, not this feature. Filing assumes the note has a state in the table.

## What I would not build

A second live fence on the task. A drawer or a callout per run. Those fight the outliner, and the anatomy record already rejected them for managed rows. A full copy of the agent note under the task. Parallel runs. A new bead-link relation beside `derives-from`. A Drop that both files and launches. Launch stays Enter, on the Task Card, after the task is idle or after Run again has put the recipe back.

The shape to aim at is the answer row the vault already has: one stamped line, a link, and quiet detail underneath. The agent log should feel like that, not like a second agent note glued to the task.
