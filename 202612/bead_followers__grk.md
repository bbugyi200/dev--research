# Bead followers

**Follow the launch. Do not add a second assignee.**

A bead already has one assignee, and a swarm already has one owner who returns the task. The missing piece is everyone else who was launched for that same bead. They should hear Bryan's notes, file one short contribution, and show up on the agent card. They should not return, close, or claim the bead.

This is a good idea. The goal "multiple co-assignees" is the right wish and the wrong mechanism. Build a follower roster instead.

## The hole

On a Bob task, `sase bead work` launches a declared swarm such as `#research_swarm`. The compiler requires exactly one member to bind the task bead (`bead=<id>` on that member's `%id`). That member becomes the assignee. For a planning swarm it is `<bead>.plan`.

Every other member is recorded only as launched *for* the bead. `agent_meta.json` stores `launch_bead_id`. It does not store `bead_id`. The comment in `sase/agent/launch_bead.py` says so on purpose: `bead_id` means the turn is assigned and drives claims and reminders; most members of a research swarm have only `launch_bead_id`.

Two consequences follow.

**Notes reach the owner and nobody else.** A reminder fires at the end of an agent's `sase` command only for the bead from `resolve_assigned_bead_id` (`SASE_BEAD_ID`, `SASE_PHASE_BEAD_ID`, or `bead_id` / `phase_bead_id` in metadata). A session record in `~/.sase/bead_changes/` is what makes a change unread. This researcher, `dev-4s.grk`, has `launch_bead_id: dev-4s` and no `bead_id`. A note Bryan adds to `dev-4s` wakes `dev-4s.plan` and does not wake `dev-4s.grk`. The same is true of `.cdx`, `.cld`, `.gem`, `.final`, `.linker`, and `.image`.

**The agent card shows the owner and a count of evidence.** The card in `bob-ledger-tools` (`142n-agent-card-model.js`) is built from frontmatter plus the timeline. "Agent says" is the outcome word and the evidence *count*. Summaries and "Check it" come from `summary` and `verify`. The card does not render an arbitrary section of the note body. A paragraph buried under the evidence list would not be what Bryan sees when he opens the card.

Cancel already treats the whole swarm as the bead's agents (`launch_bead_id` is the stop key). Reads and the Obsidian page do not.

The word "follower" is already used inside SASE for a different fact. `sase.bead.changes.followers.bead_followers()` lists sessions on *this machine* that have a change-ledger baseline for a bead. Today that is the assignee's session, and later the coder who inherited the epic. `sase-bob` uses it in `note_reads_in_store`: a task change counts as read only when every such session has read it (sessions that started too late are ignored). Extending that set without splitting it would make "read" wait on the slowest researcher.

## Critique

The four requirements are the right product. The notes under them are where the design can go wrong.

| Wish | Keep it? | Why |
| --- | --- | --- |
| One glossary term, alias "follower" | Yes | The idea needs a name. The strand has to say what the existing helper is, or the next agent will wire the wrong one. |
| Useful, short `sase bead` output | Yes | Humans scan `sase bead read`. Agents parse JSON. List rows should stay one line. |
| Sub-evidence on the bead, then Obsidian | Yes | The bead syncs. Host completion does not. Harvest already trusts the bead's return. |
| The same re-read as the assignee | Yes, per agent | Each running follower reads before *it* finishes. The owner does not wait for them. |
| Several co-assignees | No | One assignee is the owner. A second one fights the return check, takeover, and `decisions:run-links-to-its-bead`. |
| An agent follows many beads | Only a little | The swarm case is one bead, chosen by the launch. A free subscription list is how a private note leaks. |

Rejected shapes:

- **Several assignees.** `run-links-to-its-bead` reopens if one bead needs several simultaneous runs. The approved swarm plan (`plan:202612/swarm_blocks.md`) refuses a return from anyone but the owner. Takeover looks at the assignee. A co-assignee field would re-decide all three.
- **A `%follow` line in the prompt.** The launch already knows the member list. A directive can be forgotten, can name the wrong bead, and can disagree with `launch_bead_id`. Cancel and follow should be the same membership.
- **Contributions as bead notes.** A note is how Bryan talks to agents (`decisions:live-bead-not-snapshot`). Agent status in that log wakes the whole swarm and asks harvest to parse prose. A typed record does not.
- **Roster only in host completion.** That lookup is local, research-clan-shaped, and does not deliver the note text. A general swarm from a `sase` block would be invisible. The bead is the copy every machine can read.
- **Gating the owner's return on every follower reading.** One stuck image run would block the task. Each agent answers for its own unread changes. `too_late` already covers an agent that finished before the note existed.

## Adjustments

These change the request. They are the design, not optional polish.

1. **Followers are not co-assignees.** The assignee stays the single owner. Followers cannot `sase bead return`, `sase bob answer`, or close the bead. The swarm-owner refusal stays.
2. **Membership is the launch, not a prompt flag.** An agent follows the bead in `launch_bead_id` when that bead is not the one it is assigned to. It does not choose this. An explicit extra follow exists, capped, and is not the swarm path.
3. **An agent may follow more than one bead, up to three tracked beads in total** (assigned, plus the launch bead, plus one explicit). The swarm path uses one.
4. **"Return sub-evidence" is `sase bead contribute`, not `sase bead return`.** One contribution per follower, replaced by a later one from that same agent. It never closes the bead and never satisfies `close_requires_return`.
5. **The Obsidian surface is the agent card plus the agent note.** A body section alone does not show on the card. Names go in frontmatter the card already reads. Sentences go in the note.
6. **"Has read" stays the assignee's read.** Followers get the same reminder and the same recovery turn. They do not hold `task_changes_state` at `sent`. The note may say how many followers have seen the change. The pencil flips when the owner has read.
7. **A contribution is not a must-read change.** Class it with `ReturnRecorded`. Otherwise each researcher's filing wakes every other researcher.
8. **One glossary strand, and rename the private helper** from `bead_followers` to something like `change_trackers` in the same work, so "follower" means one thing. Behavior of the read check stays on the assignee until the split in adjustment 6.

## Recommended design

### The term

A **bead follower** is an agent session subscribed to a bead it is not assigned to. Subscription means three things only: it is told when the bead changes, it may file one contribution, and it appears on the bead and on the agent card. The assignee is not a follower. Assignment already does those jobs, and it alone may return the bead.

Put the strand in sase's glossary (`glossary:bead-follower`, aliases `follower` and `bead follower`). bob-cli does not need a second strand. `docs/agents.md` is the contract for the note.

Draft the strand like this:

```markdown
---
keyword: Bead Follower
slug: bead-follower
aliases:
  - follower
  - bead follower
summary: An agent that watches a bead it is not assigned to.
---

A bead follower is an agent session subscribed to a [[glossary:sase-bead|bead]]
it is not assigned to. The launch adds one for every swarm member except the
assignee. A follower is told about notes and other must-read changes, may file
one contribution with `sase bead contribute`, and is listed on the bead and on
the Bob agent card. A follower does not return, answer, or close the bead.

The assignee is not a follower. The local change ledger also tracks sessions;
that list includes the assignee and is not this term.
```

There is no `sase-bead` glossary term today. Either add a one-line bead strand in the same change, or drop the wikilink and name the bead in prose. Prefer the one-line bead strand. The word is already the center of the system and the roster does not define it. That second strand is an addition beyond the request. Call it out in the plan's memory decisions and default it off if Bryan does not want the extra term. The follower strand stands without it.

`sase_beads.md` should gain one sentence under Notes: followers are enrolled by the launch, contributions use `sase bead contribute`, and the assignee still returns. That keeps the bead note from describing a world without them.

### Who follows

At launch, after the member list is known and before any member runs, write one enrollment onto the bead:

- `owner`: the member bound to the bead (the assignee)
- `followers`: every other planned member, each with a role

Roles come from the launch, not from the agent. For a research swarm they are `researcher`, `companion` (image or audio), and `publisher` (linker). A `.final` that is not the owner is a `lead` who still may not return while a planner owns the bead. For any other swarm the role is `member` and the short name is whatever the step was given (`opus`, `sonnet`). The added land agent of a swarm block is the owner, so it is not a follower.

Store this in sase-core, next to the return record (`decisions:rust-core-required`). One event, `FollowersEnrolled`, replaced if a later launch of the same bead enrolls a new set. Enrollment is not a must-read change.

The same event is what `sase bead contribute` checks. A session may contribute only when its name is on that roster. An agent that was not launched for the bead cannot subscribe its way onto a private task.

**Explicit extra follow**, for the case Bryan asked about, is a small door, not the product:

```text
sase bead follow <bead>
sase bead unfollow <bead>
```

The running agent is the only caller. Refuse it when the agent is already assigned to that bead, when the bead is in another project, when the agent was not launched for it and the bead is not already named in its prompt, and when the agent would then be tracking more than three beads. `unfollow` removes an explicit follow only. The launch enrollment stays until the session ends. Do not add `--agent` for a human in the first version. That is a privilege to read someone else's later notes.

An agent therefore can follow more than one bead. A swarm member follows one, and it does not pick which.

Do not also auto-follow parent beads. Bob already copies task notes onto the open epic the coder is assigned to (`copy_notes` in sase-bob). A phase agent follows its phase by assignment. A second automatic edge would double the reminders.

When a new agent takes over the bead, the roster stays. The new assignee is removed from the followers if it was on the list. The previous assignee is not pushed onto it.

A member that never starts still appears, as `not started`, until the launch is dropped. Absence is a useful fact.

### The same re-read

The change ledger is already keyed by bead and session (`sessions/<bead>/<session>.json`). A session can have a record on more than one bead. The reminder only consults the assigned bead. That is the whole bug.

On boot, a turn with `launch_bead_id` and no assignment to that bead opens a session record for it, with the same baseline rule the assignee uses: events already in the stream are seen, later ones are not. The end-of-command reminder, the finish-time refusal, and the one recovery turn all run over the assigned bead and each followed bead. Same code, same `decisions:live-bead-not-snapshot` limits: a change that arrives after finishing starts is too late, a read clears the refusal, a tracking failure never holds the agent.

What does not change:

- The owner finishes even if a follower has not read.
- A follower who already settled is `too_late` and is not revived just to read a note.
- A follower's own writes are not unread for that follower.
- Cancel still stops everyone launched for the bead. Followers add nothing to that rule.

What does change in sase-bob: `note_reads_in_store` must not treat followers as the audience that flips `task_changes_state`. Split the ledger readers into the assignee session (`must_act`) and the followers (`must_see`). The pencil and `task_changes_read_at` follow `must_act`. A separate count, `task_changes_seen`, may record how many followers have read. Show it on the note as `3 of 5 others have seen it` only when the count is interesting. Do not let it hold the state at `sent`.

Cost, said plainly: a note that lands while eight members are still running can cause up to seven extra recovery turns, one per follower, plus the owner's. That is the requirement. It is bounded by the swarm, and it does not fire for members who have finished.

### Sub-evidence

```text
sase bead contribute <bead> -s "<one line, at most 160 characters>" -e <ref> [-e <ref>]
```

Rules, matching the return record where they should and diverging where they must:

| | Return | Contribution |
| --- | --- | --- |
| Who | The assignee only | A follower only |
| Closes the bead | Can | Never |
| How many | One record, replaced | One per follower, that follower may replace its own |
| Summary | ≤ 160 | ≤ 160 |
| Verify line | Required | None |
| Evidence | ≤ 12 refs | ≤ 4 refs |
| Kinds | SHA, SASE ref, `https://` with a host | The same check |
| Wakes other agents | No | No |
| Outcome | `done`, `partial`, `declined` | None |

Four refs is enough for a report, a figure, and a commit. The return's twelve refs stay the owner's bundle. A follower with nothing to cite may contribute a summary alone. An empty contribution is refused. The assignee who calls `contribute` is told to use `sase bead return`. A follower who calls `return` still gets the owner error.

The summary is the finding, not a status word. "Registered the report" is a weak contribution. "Follow is the launch bead, not a second assignee" is a useful one. The prompt for swarm members should say that, in one sentence, and should show the command. Do not make a missing contribution a failed run. Some members (a linker who only publishes, an image run) may have nothing to add beyond the roster line.

Host facts stay host facts. The agent does not get to write its model, host, or verdict into the contribution. Harvest already records those for the owner. For followers, harvest may attach the model it observed when it copies the line to Obsidian. If it cannot see that member, it copies the summary and the refs and leaves the model off. It does not invent one.

Privacy checks on the way to a public bead are the same checks a return summary already passes. A refused write leaves the bead unchanged.

### What `sase bead` shows

`sase bead list` stays one line per bead. A follower count on every row is noise.

`sase bead read` gains a line under the assignee, then a section in the same voice as `RETURN`:

```text
Assignee: dev-4s.plan
Followers: 6

FOLLOWERS
  grk      researcher · contributed
           Follow is the launch bead, not a second assignee.
           research:202612/bead_followers__grk.md
  cdx      researcher
  cld      researcher
  gem      researcher
  image    companion · not started
  linker   publisher
```

Rules that keep it short:

- Drop the shared clan prefix. `dev-4s.grk` prints as `grk`. JSON keeps the full name.
- One line when there is no contribution: suffix, role, and a state only when the state is not the boring one. `not started` is worth printing. `enrolled` is not.
- A contribution adds the summary, wrapped like a return summary, then each ref on its own indented line, in the same path style as return evidence.
- Do not print live / waiting / settled from agent artifacts. That knowledge is on one machine and goes stale in the synced store. The swarm card's `1 of 3 done` is the progress line, and it belongs to the swarm-blocks work, not here.
- Do not print read receipts in `sase bead read`. They live in the local ledger. The Obsidian count is the human view of them.

JSON adds `followers` only when the list is non-empty:

```json
"followers": [
  {
    "agent": "dev-4s.grk",
    "role": "researcher",
    "contribution": {
      "summary": "Follow is the launch bead, not a second assignee.",
      "evidence": ["research:202612/bead_followers__grk.md"]
    }
  }
]
```

Omit `contribution` when that follower has not filed. Agents reading the bead to synthesize a report should use this array, not the human section.

`sase bead contribute` prints the one roster line it just wrote, so the agent sees the sentence the card will keep.

### What Obsidian shows

The agent note is one note per run. Its stem is the bead. The card is the page Bryan opens. Both have to change, in the order Bob already uses: a count and a short line in frontmatter, the sentences in the managed region, the card reading the frontmatter.

Frontmatter, sparse, written once the roster exists:

| Key | Value |
| --- | --- |
| `also` | Inert comma-separated short names, ≤ 160 characters. `grk, cdx, cld, gem, image, linker` |
| `contributions` | How many of those filed a contribution |

Body, inside the managed region, after **Evidence** and before a change-request block:

```markdown
**Also on this run**

- grk · researcher · grok — Follow is the launch bead, not a second assignee.
  - research:202612/bead_followers__grk.md
- cdx · researcher · codex
- linker · publisher
```

The model word is added only when harvest actually observed it. Names, summaries, and refs pass through the same inert rendering as evidence, so a summary cannot become a task, a tag, or a wikilink. Research refs stay text. An `https://` ref on the evidence-link allowlist may take the same suffix evidence items already take. Nothing in this section is copied onto the task. The task keeps its recipe. The agent note is the cast list, and a logged run keeps the section because the note is what the Agent Log retains.

The card gains one row under "Agent says":

```text
Also on this run
grk, cdx, cld, gem, image, linker · 2 filed
```

Hide the row when `also` is absent. When the name line would exceed 160 characters, store `8 others` and keep every name in the body. Research swarms and the swarm-blocks cap (ask past eight) fit the line. The card does not show summaries. Open note does. That matches evidence: the card says "2 evidence items", the note has the refs.

The plugin has to learn the keys. `agentCardModel` never reads unknown body headings, and history is parsed as the timeline only. A note-only section would be invisible on the card. bob-cli owns the bytes (`src/native/agents/note.rs` rebuilds the managed region). An older bob that rewrites the note would drop a section it does not know, so the dispatch host updates with bob-cli. Do not bump the `bob:agent:begin v1` marker. A new known block inside v1 is the pattern the change-request block already used.

`bob agents update` grows `--also` and `--contributions`, plus a JSON payload for the body lines, the way `--evidence-json` carries evidence. sase-bob calls that. It does not write the vault. Agents do not call `bob agents update`.

### Fit with swarm blocks

`dev-4f` is in progress with `plan:202612/swarm_blocks.md`. Neither task waits on the other. This design uses the rule that plan already chose: one owner returns the task.

- Research swarms can gain followers before general swarm blocks turn on. They already have exactly one bead-bound member.
- When swarm blocks land, enrollment takes the planned member list and the recorded owner. It does not look at `.plan` or `.final` suffixes. The plan itself says suffix checks are wrong, because a land agent is named `<bead>.land`.
- Progress text (`1 of 3 done`) stays in that plan's track phase. This work adds names and contributions, not a second progress string.
- `#research_swarm` behavior stays. Followers do not register the canonical report and do not satisfy the publisher check in `map_research_note`.

## What not to build

- A second assignee, a co-assignee field, or a return from a follower.
- Follow as a macro argument or a `%follow` directive on the swarm path.
- Follower liveness stored on the bead.
- Revival of a finished follower so it can read a late note.
- Copying the roster onto the task body, into quoted snapshots, or into the Agent Log as a separate record.
- A new must-read channel. The change ledger is the channel.
- Making a missing contribution fail the member.

## What implementers need

The work crosses four repositories. bob-cli is required, unlike the swarm-blocks plan, because only bob-cli may rewrite an agent note.

- **sase-core.** Enrollment and contribution records, validation, and the "not a must-read" classification. No Python copy.
- **sase.** Boot the ledger record from `launch_bead_id`. Extend the reminder and the recovery turn. Render the section. Add `sase bead contribute`, `follow`, and `unfollow`. Refuse `contribute` from the assignee and keep refusing `return` from a follower. Read `cli_rules.md` before the new subcommands. After a core change, move the pin with `just ratchet-core-revision`. Rename `bead_followers` and fix `note_reads` callers. Glossary strand through `/sase_memory_write`, plus the one sentence in `sase_beads.md`.
- **sase-bob.** Enroll is sase's job at launch. Harvest maps contributions through `bob agents update`. Split read tracking into owner versus followers. Same privacy checks as a return. Do not write vault files.
- **bob-cli.** New frontmatter, the managed section, update flags, inert rendering, docs in `docs/agents.md`. No version and no changelog edit (`decisions:bob-cli-releases-ride-a-daily-train`). Mark a JSON break with `!` only if an existing key changes meaning. Adding keys is not a break.
- **bob-plugins.** One card row from `also` and `contributions`. Then `bob plugins sync` by that repo's deploy rule. If the card is left unchanged, the note still holds the cast, and the card still hides it. Do not ship that halfway.

Tests that decide it works:

1. A research member with only `launch_bead_id` is reminded of a new note and cannot finish until it reads. The assignee is reminded as today.
2. `task_changes_state` becomes `read` when the assignee has read, even if a follower has not.
3. `sase bead contribute` from a follower is on the bead and on the note. It does not close the bead. A second call from the same follower replaces the first. A call from the assignee is refused. A `return` from a follower is still refused.
4. `sase bead read` shows the short roster. `sase bead list` does not grow a column.
5. The agent card shows the name line. The note shows the sentences. A summary containing `#task` or `[[link]]` stays inert.
6. A private bead still refuses a contribution that fails the dispatch privacy checks.
7. `#research_swarm` still has one publisher, with and without a planner.

Run `sase tool run check` in each repo that changes. Do not run `just check-full`. Do not edit the Bob vault.

Decisions that govern the work: `decisions:live-bead-not-snapshot`, `decisions:canceled-bead-stops-agents`, `decisions:run-links-to-its-bead`, `decisions:rust-core-required`, `decisions:task-text-stays-live-on-its-bead`, `decisions:agent-log-keeps-earlier-runs`. The swarm owner rule is the approved plan `plan:202612/swarm_blocks.md`.

## Recommendation

Enroll every non-owner member of a swarm as a follower of the Bob task bead at launch, from the member list the launch already has. Give each follower the assignee's re-read path against that one bead. Let each file one replaceable contribution with `sase bead contribute`. Show the roster under the assignee in `sase bead read`, and show the short names on the agent card with the sentences in the agent note.

Leave the assignee as the only agent who can return the bead.
