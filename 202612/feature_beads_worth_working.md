# Which feature proposals from the last 7 days are worth working?

2026-12-29 · bead `dev-42` · covers December 22 to 29, `dev` beads only

> **Question:** What are the most useful feature task beads that agents proposed over the last 7 days?

## Short answer

**Start with [dev-2j][dev-2j].** It lets agents set up `sase-bob` with a ready-made copy of SASE's Rust core instead of
compiling it. One agent waited more than an hour for that compile, and it never finished.

The choice is small. Agents filed five feature beads this week, out of 83 new task beads. After dev-2j, two
are cheap and worth doing, one should wait for work that is already running, and one is asleep until January 28.

I checked each open proposal against today's code. None has been built yet.

![Three proposals can start now: dev-2j, dev-3p and dev-2q. dev-23 waits for the repo move, and dev-3i wakes on January 28.](feature_beads_worth_working__order.png)

*Three can start now. Two of those are better with a small addition.*

## The five proposals

### dev-2j: use a prebuilt core when setting up `sase-bob`

- **Problem:** Setting up `sase-bob` against SASE source [always compiles the Rust core][justfile]. The agent that waited
  over an hour ended up installing a prebuilt copy from CI by hand.
- **Why it's first:** `sase-bob` is busy. It got 54 commits from 24 different beads in 7 days. Not all of them needed this
  setup, but any that tests against SASE source does.
- **Cost:** Medium. SASE's own setup already accepts a prebuilt core, so there is a pattern to copy.
- **Do it with [dev-15][dev-15].** That bead fixes a missing package in the same setup, and eight agents have reported it.
- **Limit:** CI builds the core on Linux, so this won't speed up setup on a Mac.

### dev-3p: show which machine started an agent

- **Problem:** `bob agents list` and `show` don't say which machine started a run. To find out, `sase-bob`
  [sends an update that changes nothing][owns-note] and checks whether Bob refuses it.
- **Why it's second:** It replaces that trick with a plain field. Bob already works out the answer internally.
- **Cost:** Small, but it touches two repos. Nothing is broken today.
- **My suggestion:** The bead only asks for the JSON output. Print it in the text output too, so you can see it yourself.

### dev-2q: say when finishing a task starts an agent

- **Problem:** `bob capture` tells you "starts 1 agent" when finishing a task lets a waiting agent go. `bob task relate`
  does the same thing silently.
- **Cost:** Small. The rule already exists in `bob capture`.
- **Catch:** Obsidian uses `bob task relate` when a closing label also moves dependent tasks, and
  [its message][relate-notice] wouldn't show the new information. Add that to the bead, or only command-line users benefit.

![bob capture and closing a task in Obsidian both tell you an agent starts. bob task relate does not, until dev-2q.](feature_beads_worth_working__starts.png)

*Of these three ways to finish a task, only one stays silent.*

### dev-23: link the plan reader docs and their research study

- **Problem:** The `bob-plugins` docs link to the study, but neither the study nor the research index points back to
  that page.
- **Value:** Low. It helps people who browse the research, and changes nothing in the tools.
- **Wait for [dev-3w.1][dev-3w.1].** That epic is moving the research repo to a new owner and updating the same README and
  memory note. Afterwards, do dev-23 together with [dev-y][dev-y] and [dev-o][dev-o], which edit the same memory table.

### dev-3i: check whether agents open linked research reports

- **What it is:** A measurement, not a feature. If agents open fewer than one in four linked reports, the links get removed.
- **Leave it alone.** It needs 30 days of use, so it is snoozed until January 28.

## One that just missed the cutoff

**[dev-1p][dev-1p] is 7 days and 14 hours old, and I'd rank it second if you count it.** It lets a plan ask your permission
to edit a memory note in another repo.

Today a `dev` plan can't do that for `bob-cli`, so it asks an ordinary yes/no question instead. That skips the checks that
limit an agent to the exact notes you approved. Two epics this week did this, with five such questions between them
([dev-2c.1][dev-2c.1] and [dev-35.1][dev-35.1]).

It is large and needs a design decision first, so ask for a plan rather than starting it directly.

## How sure I am

- **The order is my judgment.** I weighed how often the problem comes up, what it costs today, and the size of the fix.
- **The evidence is thin.** All five came from agents finishing an epic, and no second agent has backed any of them. The
  hour-long wait behind dev-2j is one incident.
- **I read the code but didn't build or test any proposal.** Sizes come from the beads.

## Ranked list

| Rank | Bead | What you get | Size | When |
| :-: | --- | --- | :-: | --- |
| **1** | [dev-2j][dev-2j] | `sase-bob` setup without the long compile | M | Now, with [dev-15][dev-15] |
| **2** | [dev-3p][dev-3p] | See which machine started each agent | S | Now |
| **3** | [dev-2q][dev-2q] | Know when finishing a task starts an agent | S | Now, with the Obsidian message added |
| **4** | [dev-23][dev-23] | Research and docs that link both ways | S | After [dev-3w.1][dev-3w.1] |
| – | [dev-3i][dev-3i] | Proof that report links get used | M | Leave snoozed until January 28 |

[dev-2j]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2j/README.md
[dev-3p]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-3p/README.md
[dev-2q]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2q/README.md
[dev-23]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-23/README.md
[dev-3i]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-3i/README.md
[dev-1p]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1p/README.md
[dev-15]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-15/README.md
[dev-o]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-o/README.md
[dev-y]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-y/README.md
[dev-3w.1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-3w/dev-3w.1.md
[dev-2c.1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2c/dev-2c.1.md
[dev-35.1]: https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-35/dev-35.1.md
[justfile]: https://github.com/bobs-org/sase-bob/blob/8b2a295/Justfile#L14-L36
[owns-note]: https://github.com/bobs-org/sase-bob/blob/8b2a295/src/bob_sase/bob_client.py#L783-L796
[relate-notice]: https://github.com/bobs-org/bob-plugins/blob/4dfe15f5/plugins/bob-navigation-hotkeys/src/429b-relation-move-commit.js#L119-L133
