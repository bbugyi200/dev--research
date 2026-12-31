# Bead followers: let the whole swarm hear you, and see what each agent did

> **Research question:** Every agent in a swarm launched from a SASE block should
> "follow" its Bob task bead. What is the best way to build that, and is it a good idea?
>
> *Researched Wed Dec 30, 2026, for bead `dev-4s`. I read the `sase`, `sase-core`,
> `sase-bob`, `bob-cli`, `bob-plugins` and `sase-research-artifacts` repositories and one
> machine's agent records. I built nothing and ran no tests. All example output below is a
> mockup.*

## Short answer

**Yes, build it. But make a follower a reader and contributor, not a co-assignee.**

- **The gap is real.** Today only the assigned agent is told when you change a task. In a
  research swarm that is one agent of eight, and it usually starts last.
- **Most of the tracking exists.** SASE already records what each agent has read, reminds
  it, and gives it one extra turn if it tries to finish without reading. It only does this
  for the assigned agent.
- **You should never have to ask for it.** Launching a swarm from a SASE block makes every
  member except the owner a follower. There is nothing to type.
- **One agent still returns the task.** Each follower adds one line and its evidence as a
  *part*. A part can never replace the return.
- **Two traps to avoid.** If followers are simply added to today's records, one idle helper
  can leave your Agent Card stuck on "sent". And a change made between launch and an
  agent's start is already missed today, even by the assigned agent.

## Is it a good idea?

### What goes wrong today

SASE [starts tracking](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/session.py#L219)
only for an agent with an *assigned* bead. The other swarm members carry the bead only as
the one they were
[launched for](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/agent/launch_bead.py#L6-L8).
The docs for
[SASE](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/docs/reference/work-units/bead-changes.md?plain=1#L32)
and
[sase-bob](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/docs/dispatch.md?plain=1#L923)
both say that other members are not told. I am an example: I have no reading record for
`dev-4s`, so a note you added while I worked would not have reached me.

I checked the 22 research swarms launched from beads since December 23. Each had seven
helpers and one owner, the planner.

| Swarm | When you edited the task | What happened |
| --- | --- | --- |
| `sase-264` | Twice, while all four researchers were working | None of them read the bead after either edit. They worked on the old text for about 10 more minutes. |
| `sase-25r` | Once, as the researchers finished | Three had finished. The fourth had made its last tool call five seconds earlier. |
| The other 20 | No edit that agents are meant to read | Nothing was missed. |

So this is a real problem but not a frequent one: **2 of 22 swarms**. That argues for a
small, automatic feature, not a large subscription system.

### What I would change about the plan

The goal "allow multiple co-assignees" is the part I would drop. Being assigned means
three things in SASE: you must read changes, you own the outcome, and you can close the
bead. Helpers need only the first. Giving several agents the other two brings back the
question that the [swarm blocks work](#order-of-work) is settling: who returns the task?

GitHub draws a similar line. It separates threads you
[participate in, such as by being assigned](https://docs.github.com/en/subscriptions-and-notifications/get-started/configuring-notifications),
from ones you only watch, and labels each notification with
[a reason](https://docs.github.com/en/rest/activity/notifications).

| | Owner (assigned) | Follower |
| --- | --- | --- |
| Must read your changes | Yes | Yes |
| Can add a result | The task's return | Its own part |
| Can answer, keep or close the task | Yes | No |
| Blocks others if it misses a note | As today | Never |
| How many | One | Any number |

### Requirement changes

| # | You asked for | I recommend | Why |
| --- | --- | --- | --- |
| 1 | A "bead follower" glossary strand | **Keep.** [Draft below.](#glossary-strand) | An existing module already uses "followers" for "every agent with a reading record". Its docs need one clarifying line. |
| 2 | Rich follower data in `sase bead` | **Keep, but it must also remove lines.** | Swarm beads already show about 8 "read by" entries from their own agents, at about 3 lines each. |
| 3 | Followers return "sub-evidence" | **Change.** SASE collects the evidence. The agent adds one sentence. | All 133 finished helpers I checked had already registered a report or image. |
| 4 | The same re-read requests as assignees | **Change.** The same, but only for changes made by *people*. | With 8 agents, telling each about the others' notes is noise, and it would break the researchers' independence. |
| 4 | (not stated) | **Add.** A follower that ignores a change never fails its run. | One failed helper would stop everything that waits for it. |
| 4 | (not stated) | **Add.** Count changes from launch, not from the agent's start. | See [the start-time gap](#close-the-start-time-gap). |
| – | Possibly follow several beads | **Allow it in the data; launch sets one.** | Reading records are already kept per agent *and* bead. No current case needs two. |

## How it should work

### Specifying a follower

**Launch decides.** When a SASE block, or `sase bead work`, starts a swarm for a bead,
SASE writes the followed beads into each member's launch record. Later turns of the same
agent copy them, as they already do for the launch bead.

- **Write it down; don't infer it.** "Launched for this bead but not assigned to it" looks
  like the right rule and is wrong. Two coder turns (`sase-296--code` and
  `sase-297--code`) match it, yet they closed their beads correctly.
- **Assignment wins.** A follower that takes over the bead becomes its owner.
- **Store a list, with a small limit such as 5.** This avoids a format change later.
- **Phase workers don't follow the original task.** Notes on a task are already copied to
  its open epic for the agent that lands it. Workers have their own beads.
- **Add `sase bead follow <id>` and `unfollow` last,** once a real case appears. Don't add
  a prompt directive. It would be one more thing to remember, for something launch knows.

### Hearing about changes

A follower gets the same experience as an assignee: a reminder after its next `sase`
command, a refusal if it tries to finish without reading, and one extra turn at the end.
Four rules make this safe for a group:

1. **Only people's changes count.** This means your notes and task edits, including those
   synced from Obsidian. The core already has
   [a switch for this](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/changes/unread.rs#L227).
2. **A follower's run never fails over an unread change,** even if you later turn on strict
   enforcement for owners. The miss is shown instead.
3. **Finished agents are not run again.** They are marked "finished before note 2", so the
   lead knows which reports used the old text.
4. **The reminder says what to do:** "The task changed. Read it, and update your report
   only if this affects it."

### Close the start-time gap

The task text is copied into every member's prompt at launch. Tracking starts later, when
each agent starts. A change between the two is counted as already known, although the
prompt has the old text.

This happened in `sase-264`. Its prompts were written at about 22:45, you edited the task
at 22:51 and 22:56, and the planner started at 23:28. SASE counted both edits as known to
the planner. It saw them only because it chose to read the bead.

**Fix:** at launch, save which changes the prompt already includes, and start tracking from
that list. The launch record already carries one event ID for a similar reason. This also
fixes the bug for today's assigned agents, so it is worth doing even if nothing else here is
built.

Don't create the reading records themselves at launch. Agents that are still waiting would
then look like agents that had missed your note.

### Returning a part

A follower runs the command it already knows:

```text
$ sase bead return demo-7 -o done -s 'Build it, with one owner' -e research:202612/demo__cld.md
✓ Saved cld's part of demo-7. plan still returns the task.
```

- **SASE picks the slot from the role saved at launch.** The owner's return goes where it
  goes today. A follower's goes in its own slot, and sending it again replaces only that.
- **SASE fills in missing evidence** from the reports, images and commits the agent
  registered. A missing sentence is shown as missing. It is never an error.
- **Parts notify nobody.** They are results, not instructions.
- **"Not assigned" does not mean "may not return".** In a swarm with a linker and no
  planner, [the linker records the task's return](https://github.com/sase-org/sase-research-artifacts/blob/9891ee5b51ef1497e6a53216f6541271b3420c6f/src/sase_research_artifacts/xprompts/research_swarm.md?plain=1#L387).
  The launch record must therefore name the returning agent.

**Keep research independent.** Researchers are told
[not to consult each other's reports](https://github.com/sase-org/sase-research-artifacts/blob/9891ee5b51ef1497e6a53216f6541271b3420c6f/src/sase_research_artifacts/xprompts/research_swarm.md?plain=1#L228).
But a reminder sends them back to the bead, where the other parts would now be. While a
follower is working, show it the others' names and states, and hide their results unless it
waits for them. The owner, later agents and people see everything.

**Save parts as a new kind of bead event.** I considered two cheaper options:

- **An extra field on today's return event.** An older SASE would ignore the field and show
  a helper's part as the task's return.
- **Ordinary notes.** Agents must read notes, so every part would interrupt the swarm.

The cost of a new kind is that an older core
[refuses to read](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/jsonl.rs#L925)
a bead that contains it. So every machine must be able to read the event before any machine
writes one.

## How it should look

### `sase bead read`

One section, next to the return. One line for each agent, and extra words only for
exceptions:

```text
FOLLOWERS (7)  4 done · 1 working · 2 waiting

  ✓ cdx     12m  gpt     Build it, but limit notices to people      research:202612/demo__cdx.md
  ✓ cld     13m  opus    Build it, with one owner                   research:202612/demo__cld.md
  ✓ gem     11m  gemini  (no summary)                               research:202612/demo__gem.md
  ✓ grk     11m  grok    Start with notices; add parts later        research:202612/demo__grk.md
  ● final    4m  opus    has not read note 2
  ○ image                waits for final
  ○ linker               waits for image

  Finished before note 2: cdx, grk
  plan owns this task and will return it.
```

Three existing parts of the output get shorter:

| Today | With followers |
| --- | --- |
| Each note lists every tracking agent on its own line | `Read by 2 of 8 · finished before it: cdx, grk · 4 still to read` |
| Adding a note prints one sentence for each agent | `4 working agents will see this now. 4 will see it when they start.` |
| "Referenced by" lists each member's own reads | Left out for this swarm's members. Reads by others stay. |

- **JSON** gets the same facts as `followers[]`: agent, state, model, duration, unread and
  missed notes, and part. Agents should not need to parse the text above.
- **The terminal app** should use the same shortened wording.
- **`sase bead list`** stays as it is. A badge there would repeat what the detail view says
  better.

### Obsidian agent page

Add one managed section after **Evidence**. A list works better than a table on a phone:

```markdown
**Agents (8)**
- ◆ **plan** · opus · 15m · returned this task
- **cdx** · gpt · 12m · Build it, but limit notices to people · [report ↗](https://example.com/cdx)
- **cld** · opus · 13m · Build it, with one owner · [report ↗](https://example.com/cld)
- **final** · opus · 12m · Combined the four reports · [report ↗](https://example.com/final)
- **image** · gpt · 3m · [figure ↗](https://example.com/figure)
- …
```

- **Reuse the existing link checks.** The code that turns the return's evidence into
  [verified links](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/evidence_links.py#L99)
  can do the same for parts. Leave out links that the main evidence already shows.
- **Keep agent text inert,** as [the page body](https://github.com/bobs-org/bob-cli/blob/094292b5eb0808b98d64021f0c7594f768bbfb48/docs/agents.md?plain=1#L249)
  already does.
- **Write rarely.** Each vault write is a commit. Update the section when the page is being
  written anyway, and once more when the last follower finishes.
- **On the Agent Card,** add only a count, such as "8 agents". The page has the details.
- **For an epic,** show one row with its phase count, not one row per worker.

### Keep the card's "read" state about the owner

sase-bob marks a note as read only when
[every tracked agent has read it](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/sase_api.py#L2265).
That is correct while one agent is tracked. With followers, one idle helper would hold the
card at "sent".

So the shared API must first say whether each agent is the owner or a follower, and sase-bob
must count only the owner. **This has to ship before the first follower record is written.**

### Glossary strand

Draft for the SASE glossary, to go through the normal memory-writing steps:

```markdown
---
keyword: Bead Follower
aliases:
  - follower
---

A bead follower is a sase agent that must read what people change on a bead without being
assigned to it. Every member of a swarm launched for a bead follows that bead, except the
one assigned to it.

A follower is reminded of new notes and edits exactly as the assigned agent is. It may add
one **part** to the bead: a sentence and its evidence. It never returns, answers, keeps or
closes the bead; the bead's owner does. Phase workers are not followers of the task their
epic came from.
```

## Alternatives I considered

| Option | Good | Why not |
| --- | --- | --- |
| Tell researchers in the swarm prompt to re-read the bead before finishing | One line. Would probably have caught `sase-264`. | Depends on each agent obeying, covers one swarm type, and can't show who missed what. **A good stopgap.** |
| Let several agents be assigned | Matches "co-assignees" | Several agents could then return or close the task |
| Have the owner pass your notes on | No new role | The owner usually starts last |
| Show only live agent records, with no saved parts | No new event | The results vanish when old agent records are cleaned up, and other machines can't see them |
| A new `sase bead contribute` command | Explicit | A second command for "here is my result". A clear confirmation message does the same job. |

## Order of work

The epic for "Swarms in SASE Blocks" (`dev-4f.1`) is still changing how swarms launch,
return and appear on cards. Phases 1 and 2 below overlap with it only where launch saves
each member's role. Phases 3 and 4 should wait for it. That epic also plans to refuse returns from helpers. Phase 3 turns that
refusal into a saved part.

| Phase | Delivers | Repositories |
| --- | --- | --- |
| 1. Hear | Roles in the reader API, owner-only read state on the card, then follower records, reminders and the start-time fix | sase, sase-bob |
| 2. See | The followers section, shorter note and "referenced by" output, JSON, glossary, docs | sase |
| 3. Contribute | The new event: first reading it everywhere, then writing it. Parts, and evidence filled in by SASE | sase-core, sase |
| 4. Show | The Agents section and card count, used only where the installed `bob` supports it | bob-cli, sase-bob, bob-plugins |
| 5. Later | `sase bead follow` and `unfollow`, if a case appears | sase |

**You can stop after phase 2.** By then every agent hears you, and you can see who did what
from live records. Phases 3 and 4 make that permanent and bring it to Obsidian.

### How to know it works

1. Add a note while four researchers work. Each is told once, and none finishes without
   reading it or being marked as having missed it.
2. Edit the task after launch but before the planner starts. The planner is told.
3. Add a note as an agent. No follower is interrupted.
4. Let one helper ignore a note. Its run still succeeds, the lead still starts, and the
   Agent Card still says "read" once the owner has read it.
5. Have a follower run `sase bead return`. The task's return is unchanged and the bead stays
   open.
6. Run a swarm with a linker and no planner. The linker's return is the task's return.
7. As a working researcher, read the bead. Other researchers' results are hidden.
8. Compare `sase bead read` on a finished swarm before and after. It should not be longer.
9. Open the page on a phone with eight agents. Every row can be read without scrolling
   sideways.

## Questions for you

Each has a default, so none of them blocks a plan.

1. **Should agents' notes also interrupt followers?** Default: no, only people's changes.
2. **Should a finished researcher run again when you add a late note?** Default: no. The lead
   sees who missed it and handles the difference.
3. **Is "part" the right word for a follower's result?** Default: yes. "Sub-evidence" leaves
   out the sentence, which is the most useful piece.

## What I checked, and what I did not

- **Swarm counts** come from one machine's records for about a week. The edit times come
  from bead histories, compared with the agents' own tool calls and bead reads.
- **"133 of 133"** covers the 19 finished swarms. I excluded records that SASE creates for
  itself.
- **"About 8 read entries"** is the average for those swarm beads (7.7).
- **Not checked:** how often agents act on a reminder, what an extra turn costs, and how the
  Obsidian section looks on a real phone.
- **Code versions:** sase `fe07150`, sase-core `75afad7`, sase-bob `2f6b54f`, bob-cli
  `094292b`, sase-research-artifacts `9891ee5`.

## Recommended solution

**Build bead followers as an automatic role that launch assigns, in the order above.**

1. **Following is automatic.** Every member of a swarm launched for a bead follows it, except
   the owner. SASE saves the role at launch, in a list that can hold several beads.
2. **Followers hear people, not each other.** They get the same reminders and the same single
   extra turn as the owner, counted from launch. They never fail a run over a missed note.
3. **One agent still returns the task.** `sase bead return` from a follower saves its part:
   one sentence, with evidence that SASE fills in.
4. **`sase bead read` gains one followers section and loses more lines than it adds.**
5. **The Obsidian page gains one Agents section,** with the owner marked and one line and one
   link for each agent.

Start with phase 1. It fixes the problem you described, and it also fixes the start-time gap
that affects assigned agents today. Within it, change how sase-bob reads the "read" state
before creating any follower record.
