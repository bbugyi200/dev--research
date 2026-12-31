# Bead followers: everyone hears you, one agent answers

> **Research query:** Should every agent in a swarm launched from a `sase` block "follow" its Bob task's bead, and what
> is the best way to implement that so it is intuitive, reliable and beautiful? The task asks for a "bead follower"
> glossary strand, useful follower data in `sase bead` output, "sub-evidence" that reaches Obsidian, the same re-read
> requests that assignees get, and the best way to say which bead (or beads) an agent follows. Critique the plan in
> general, say whether you would take a different approach, clearly call out any justified adjustments to the
> requirements, and end with a recommended solution.

![Infographic titled "Bead followers: One owner. The whole swarm gets your edits", labeled as a SASE design proposal. 2 of 32 swarms had mid-run edits, and in both cases the owner started later and missed the alert (one machine, December 21 to 30, 2026). Start tracking at launch: each agent tracks one task automatically, and only human edits trigger follower alerts. An edited task sends arrows to a group of followers and to one owner. For followers, SASE saves each agent's outcome, commits, diffs and reports, and a short summary is optional. Only the owner returns the task, and the Agent Card shows "read" when the owner reads the edit. The sase bead command shows follower status and missed edits, and Obsidian shows Contributions below Evidence.](bead_followers_infographic.png)

## Bottom line

**Verdict: build it.** The idea is good and [the gap is real](#the-gap). I would change one thing about the goal: a
follower should not be a co-assignee. It hears your edits and leaves a contribution, and one owner still returns the task.

I'd size the work as **large**, in [four steps](#order-of-work). The first step solves the main problem on its own, and
also fixes [a bug that affects assigned agents today](#what-went-wrong).

The [changes to the request](#changes-to-the-request) and [four traps](#four-traps) are called out below, and the report
ends with the [recommended solution](#recommended-solution).

## The gap

![Timeline of a real eight-agent swarm over 56 minutes. Two edits land at minutes 5 and 11, while the four researchers cdx, cld, grk and gem are working and the other four agents are waiting. None of the seven helpers is told. The owner, plan, starts at minute 42 with both edits marked as already known. The final agent happens to read the bead at minute 31.](bead_followers__final-timeline.png)

*`sase-264`, from its run records. [Scalable version](bead_followers__final-timeline.svg)*

### What went wrong

Two separate things went wrong:

- **Helpers are never told.** SASE tracks only the assigned agent, and
  [its docs say so](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/docs/reference/work-units/bead-changes.md?plain=1#L32).
- **The owner wasn't told either.** The task text is
  [copied into every prompt at launch](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/work_sase_swarm.py#L173),
  but tracking [starts when the agent does](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/session.py#L219).
  Any edit in between counts as already known, although the prompt has the old text.

### How often it happens

You edited the task mid-swarm in 2 of the 32 swarms I found from December 21 to 30. Both times, the
owner had not started and its record hid the edit. So this is worth fixing, but it calls for a small automatic feature
and not a general subscription system.

## How it should work

![The proposal in three parts. Hear: you edit the task, one note goes on the bead, and it reaches the followers and the owner. Contribute: followers leave a contribution, with one sentence plus commits, diffs, reports and outcome, while the owner leaves the return. See it in Obsidian: the agent page shows the return and its evidence, then a folded list of contributions with one entry per agent.](bead_followers__final-flow.png)

*A mockup with made-up data. [Scalable version](bead_followers__final-flow.svg)*

### Following

Launch decides. When SASE starts a swarm for a bead, it writes `follows: [<bead>]` into the run record of
every member except the owner. You type nothing, and no recipe changes.

- **Should an agent follow more than one bead? Not yet.** Each agent tracks one bead: the one it is assigned to, or else
  the one it follows. Store a list, so that this can grow without a format change.
- **Write it down; don't infer it.** "Launched for this bead but not assigned to it" looks like the right test and is
  wrong. Two coder turns, `sase-296--code` and `sase-297--code`, match it, and they are their task's owner.
- **Following grants nothing.** Who may return the task is decided by the owner check that the
  [swarm blocks](../swarm_blocks_one_owner/swarm_blocks_one_owner__final.md) epic is building now. That check already
  allows for a linker that returns a research task.

### Hearing

A follower gets the owner's reminders, its refusal to finish with an edit unread, and its one extra turn.

- **Tracking starts at launch**, for the owner too. Launch saves which edits the prompt already contains, and the agent's
  first turn starts from that list.
- **An ignored edit never fails a follower.** A failed member stops the whole swarm, so a missed note would cost far more
  than it is worth. The miss is shown instead.

### Contributing

When a follower finishes or fails, SASE saves its outcome, model, time, commits, saved diffs and
registered reports on the bead. The agent can add one sentence:

```text
$ sase bead contribute demo-7 -s 'Order by creation date'
Saved. It goes on demo-7 when you finish. demo-7.plan returns the task.
```

- A contribution never wakes another agent, closes the bead or changes the return. A missing sentence is not an error.
- SASE also accepts one after the bead closes, because an image agent can finish last.
- **Research stays independent.** A working follower sees every member's name and state, but only the results of agents
  it waits for. The owner, later agents and people see everything.

## What you would see

### In the terminal

`sase bead show` and `read` gain one section next to the return:

```text
FOLLOWERS (6)   3 done · 1 working · 2 waiting
  ✓ cdx      gpt       6m   Order by creation date
                            research:202612/demo/demo__cdx.md
  ✓ cld      opus     13m   Equal dates need a rule
                            research:202612/demo/demo__cld.md
  ✓ gem      gemini    9m   (no summary) · 2 tries
                            research:202612/demo/demo__gem.md
  ● final    opus      4m   has not read note 2
  ○ image                   waits for final
  ○ linker                  waits for image
  Finished before note 2: cdx
```

It should also remove lines, or an eight-agent bead becomes unreadable:

| Today | With followers |
| --- | --- |
| Each note lists every tracked agent on its own line | `Read by 2 of 6 followers · 1 finished before it · the owner has not started` |
| Adding a note prints a sentence per agent | `1 agent will see this now, 3 when they start.` |
| "Referenced by" lists members' own reads, about 18 lines on `dev-4f` | Left out for this swarm's members |

- **A follower's own `read`** opens with `You follow demo-7. demo-7.plan returns it.`
- **JSON** gets the same facts as `followers[]`, with full names, times and refs, and the same hiding rule.
- **`sase bead list`** stays as it is.

### In Obsidian

The agent page gets a folded *Contributions* callout below Evidence, and the Agent Card gets a count such
as `8 agents`. Update the page with the return, and once more when the last member finishes, because every write is a
vault commit.

## Changes to the request

This is what I would change in the request.

| Requested | Recommended | Why |
| --- | --- | --- |
| Several "co-assignees" | **One owner, any number of followers** | Assignment also means the right to return and close. Two owners would bring back the question that swarm blocks just settled. |
| Followers *return* sub-evidence | **SASE collects it, and the agent adds a sentence** | Asking every agent for a second closing step would miss the failed ones, which you most want to see. |
| The same re-read requests as assignees | **The same, for changes made by people** | With eight agents, waking each for the others' notes is noise, and it leaks findings between independent researchers. |
| *Not mentioned* | **[Tracking starts at launch](#hearing)** | Otherwise waiting agents miss edits even once they follow. |
| *Not mentioned* | **The card's "read" means the owner has read it** | See the [first two traps](#four-traps) below. |
| Glossary strand | **[Keep](#suggested-glossary-strand)** | Rename the internal `bead_followers()`, which today [means every tracked agent](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/followers.py#L123), owner included. |

## Four traps

I reproduced the first three with the current code, in a sandbox.

| If you simply… | …then | Do this |
| --- | --- | --- |
| Track followers like owners | One idle helper [holds the card at "sent"](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/sase_api.py#L2251) after the owner has read the edit | Give each reader a role, and count only the owner |
| Track followers like owners | The card says "read" **before the owner has even started**, once the running helpers have read it | Same fix. Ship it before the first follower is tracked. |
| List followers under Evidence with dashes | An older `bob` [takes them for evidence](https://github.com/bobs-org/bob-cli/blob/094292b5eb0808b98d64021f0c7594f768bbfb48/src/native/agents/note.rs#L730): one item became three | Use a callout. Its lines start with `>`, so an older `bob` ignores them. |
| Save contributions as a new bead event | An older core [refuses to read that store](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/jsonl.rs#L925) | Update every machine to read it before any machine writes one |

## Where the four reports disagreed

All four said to build it, keep one owner and enroll followers at launch. These are my calls on the rest.

| Question | Proposals | My call |
| --- | --- | --- |
| **How is a contribution saved?** | Automatic (cdx, gem), `contribute` (grk), or reuse `return` (cld) | **Automatic, plus an optional `contribute`.** The swarm epic is making `return` refuse helpers, so giving it a second meaning would confuse agents. |
| **Whose changes wake followers?** | Everyone's (cdx, grk, gem) or people's (cld) | **People's.** In 32 swarms, agents wrote three notes mid-run, all after the researchers had finished. Nothing useful is lost, and the core [already has the switch](https://github.com/sase-org/sase-core/blob/75afad7c7fe9ff905bd0162de05e8ffa60d61557/crates/sase_core/src/bead/changes/unread.rs#L227). |
| **When does the card say "read"?** | All agents (cdx, gem) or the owner (cld, grk) | **The owner.** Follower counts go in `sase bead`. |
| **How many beads can one agent follow?** | One (cdx), three (grk), five (cld), or eight with a `%follow` directive (gem) | **One.** No current case needs two, and a directive is one more thing to forget. |
| **How many new event types?** | One to three | **One, the contribution.** Run records already show who is working. The cost: another machine sees only the members that have finished. |

## Order of work

| Step | Delivers | Where |
| --- | --- | --- |
| **1. Hear** | In this order: tracking from launch, reader roles with an owner-only "read", then following | sase-core, sase, sase-bob |
| **2. See** | The followers section, the shorter output, JSON, glossary and docs | sase |
| **3. Contribute** | The event (reading first, writing later), automatic collection and `contribute` | sase-core, sase |
| **4. Show** | The callout, the card count and links | bob-cli, sase-bob, bob-plugins |

- **You can stop after step 2.** Everyone hears you by then, and you can see who did what while run records last. Steps 3
  and 4 make that permanent and bring it to Obsidian.
- **Swarm blocks come first for steps 2 to 4.** Two unfinished phases of that epic supply the owner check (`dev-4f.1.9`)
  and the list of a swarm's members (`dev-4f.1.12`). Reuse them. Step 1 changes the same launch code, so rebase with care.
- **Plans that become an epic need nothing new.** An edit the planner hasn't read is already copied to the epic. With an
  owner-only "read", that rule stays correct.
- **Repair moved links in step 4.** The lead moves each researcher's report, so its first link breaks. Both drafts I tried
  from the last swarm no longer resolve. Look in the final report's folder, and show no link if that fails too.

### Acceptance checks

**It works when:**

1. An edit reaches four working researchers once each, and none finishes without reading it or being shown as missing it.
2. An edit made after launch reaches an owner that starts later.
3. The card says "read" when the owner has read the edit, whatever the helpers do.
4. A helper that ignores an edit still succeeds, and the agents waiting for it still start.
5. An agent's note wakes no follower.
6. A contribution leaves the return, the bead's status and every other agent untouched, also after the bead closes.
7. A working researcher cannot see another's result, in text or in JSON.
8. A research swarm whose linker returns the task still works, and so does a coder turn that closes its task.
9. An older `bob` never turns a contribution into evidence.
10. Showing a finished eight-agent bead takes no more lines than today.

### Suggested glossary strand

Suggested strand for the sase glossary, to go through the usual memory approval:

> **Bead Follower** (alias: follower). An agent that is told when people change a bead, without being assigned to it.
> When a swarm is launched for a bead, every member except its owner follows that bead, starting at launch.
>
> A follower can leave one *contribution*: a sentence, plus the commits, diffs and reports that SASE collects when it
> finishes. Following gives no right to return, answer, keep or close the bead. A bead has one owner and any number of
> followers. The phase workers of an epic do not follow the task that the epic came from.

## Open questions

| Question | Default |
| --- | --- |
| Should other agents' notes wake followers too? | No. It is one argument to change later. |
| Should a finished agent run again after a late edit? | No. The owner sees who worked from the old text. |
| Should there be a `sase bead follow` command? | Not until a real case needs one. |
| How much evidence per follower? | Store up to 12 refs, as for a return. Show four, then `+N more`. |
| Is there a cheaper stopgap? | Yes. A line in the swarm prompt, "read the bead again before you finish", would catch most missed edits. It depends on each agent obeying and can't show who missed one. |

## Evidence and limits

- **Ran in a sandbox:** a helper with only a launch bead is not tracked; an edit before the first turn is hidden, and is
  reported once tracking starts from launch; both wrong card states; and the evidence mix-up, with the installed `bob`.
- **Counted from one machine's records:** 32 swarms with at least two helpers. One of the four reports counted 22 of
  them separately and found the same two edited swarms.
- **Read but not run:** the older core's refusal, and an older `bob` dropping the callout when it rewrites a page. The
  next update from `sase-bob` would restore it.
- **Not known:** how often an agent acts on a reminder, what an extra turn costs, and how the callout looks on a phone.
- `follows`, `contribute` and the output above are proposals.

## Recommended solution

**Build followers as a role that launch assigns, starting with [step 1](#order-of-work).**

1. **Every member except the owner follows the bead**, automatically, one bead per agent.
2. **Tracking starts at launch for everyone.** This also fixes [the bug](#what-went-wrong) that hid both edits from
   the owner.
3. **Followers hear people, not each other**, and never fail over a missed edit.
4. **The owner alone returns the task and turns the card to "read".** SASE collects each follower's [contribution](#contributing),
   and the agent may add a sentence.
5. **`sase bead` gains [one section](#in-the-terminal) and loses more lines than it adds.** The Obsidian page gains
   [one folded list](#in-obsidian).

## Sources

**The question this report answers:** Should every agent in a swarm launched from a `sase` block follow its Bob task's
bead? If so, what is the best way to build it?

**The four reports:** [cdx](bead_followers__cdx.md) · [cld](bead_followers__cld.md) · [grk](bead_followers__grk.md) ·
[gem](bead_followers__gem.md)

**Related:** [Running any SASE swarm from a Bob task](../swarm_blocks_one_owner/swarm_blocks_one_owner__final.md) ·
[All topics](../public_repositories.md)

[sase](https://github.com/sase-org/sase/blob/fe07150ea672dbb042218cbae15e053bb08564c8/src/sase/bead/changes/session.py#L219) ·
[sase-bob](https://github.com/bobs-org/sase-bob/blob/2f6b54f54c0ed24219dc5a7cdf92f4e601f13dee/src/bob_sase/sase_api.py#L2251)
· 2026-12 · Public research edition
