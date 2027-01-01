# Urgency levels and profiles for SASE

> **Research query:** What is the best way to build urgency levels (`%u`), and profiles that loosen them while Bryan is
> away or asleep? Is this a good idea?
>
> Builds on "A `role=` kwarg for `%queue`" (`sase-2a0`), whose four phases have landed. Read it with
> `sase artifact read -p sase research:202612/queue_role_kwarg/queue_role_kwarg__final.md "<why>"`.

## Answer

**Build it, with a smaller design than the task describes.** Three choices do most of the work:

1. **Save only the level.** An agent records "U2". Its limit and priority are looked up each time it checks the queue, so a
   profile change reaches agents that are already waiting. Today's `q0`–`q4` snippets can't do that, because the number is
   fixed when you launch.
2. **Make each profile one number.** All 24 capacities you listed come from one rule: *your Active number, plus 4 units for
   Inactive or 8 for Sleeping, up to the machine's limit.* You don't need a table per profile and machine.
3. **Let the clock pick the profile.** Each queued agent works out the profile from your config, the time, and any choice
   you made by hand. No job has to flip a switch, so nothing gets stuck if the scheduler stops.

## Is it a good idea?

**Yes, but expect a modest gain.** The machine is often not full. On January 1, athena used 38% of its capacity over the
8.7 hours measured, and three agents queued, for 58 minutes in total.

Profiles mostly help scheduled work at night. This is how often a 4-unit worker would have fit on athena, December 11–31:

| Worker | Time of day | With today's limit | With the new profile |
| --- | --- | ---: | ---: |
| U5, scheduled jobs | 12–6 AM | 68% of minutes (limit 16) | 89% (24) |
| U3, everything else | 12–6 AM | 89% (24) | 99% (32) |
| U3 | 5–11 PM | 68% (24) | 77% (28) |
| U3 | 6 AM–5 PM | 76% (24) | 76% (24, no change) |

*This is a model: I gave past turns today's weights. Treat it as a guide, not a forecast.*

**Two things to watch:**

- **The defaults matter more than the menu.** From December 22 to 31 you typed only 9 launches, while 164 tasks started
  from beads. Few of those will carry a `%u`, so U3 and U5 will do most of the work.
- **U0 can become a habit.** Of the 461 launches you typed from December 11 to 31, 334 asked for `1.5x`. If that
  returns as U0, U0 stops meaning anything.

## Changes I would make to your requirements

| # | You asked for | I would build | Why |
| :---: | --- | --- | --- |
| 1 | A capacity table per profile and machine | **One number per profile:** `extra_capacity: 4` and `8` | It gives all 24 of your numbers. apollo then needs four lines of its own, and athena none. |
| 2 | U2–U5 in units on athena | **Shares in the shared file:** `7/8`, `3/4`, `5/8`, `1/2` | They equal 28, 24, 20 and 16 on athena, and they also work on hypnos, which your task doesn't mention. apollo keeps your units, because shares give 18, 15, 13 and 10 there. |
| 3 | U0 "never queues for any reason" | **U0 may fill 1.5x the machine.** `%hold` and `%wait` still apply | 1.5x is a limit, so it can queue in theory. In the model, athena never got near it: the peak was 37 units, and a U0 worker starts up to 44. |
| 4 | `%queue` twice for U0 | **The level says who it covers:** `applies_to: everyone` | No second directive, and no special case for 0. |
| 5 | Levels for workers | **A typed `%u` also covers an agent with no role** | Otherwise `%u:4 fix the typo` does nothing. 51 of the 128 agent turns since December 31 had no role. |
| 6 | Inactive 5–11 PM, Sleeping 12–6 AM | **Inactive until midnight** | As written, 11 PM goes back to Active, the tightest profile. You started 1 of 164 tasks in that hour. |
| 7 | Switch the profile by hand | **A choice lasts until the next scheduled change,** unless you say longer | You can't leave Sleeping on by accident. Thermostats call this a [temporary hold](https://filterbuy.com/resources/smart-thermostat/permanent-hold-vs-temporary-hold-thermostat/). |
| 8 | Levels set capacities | **Only a share above `1x` may pass the machine's limit** | A plain "28" would let seven workers onto hypnos, and would ignore you turning athena down with `Ctrl+R`. |

## How it behaves

**Who a level covers:**

| Turn | No `%u` | `%u:2` | `%u:0` |
| --- | --- | --- | --- |
| Coder, epic phase, lander | U3, or U5 if a job started it | U2 | U0 |
| Agent with no role | Machine limit, as today | U2 | U0 |
| Planner, researcher | Machine limit | Machine limit | U0 |
| Planner that asks for `worker` | Machine limit | Machine limit | U0 |
| Epics and nested epics | Same as their session | Same | Same |

**What wins.** Capacity and priority are looked up separately, and the first match wins:

1. Your edit of a queued agent (`w`), or the approval panel
2. A plain `%queue` in the turn's own prompt
3. A `%queue(..., role=...)` line
4. **The urgency level, read through the current profile (new)**
5. `roles:` in config, then the default

- **A level never changes weight.** A worker still needs 4 units.
- **Picking a level in `w` or the approval panel clears a typed limit and priority,** because it is your latest choice.

| You write | Result |
| --- | --- |
| `%u:2 #plan` | The planner starts as usual. Its coder or epic is U2. |
| `%u:4 %q(p=5, role=worker)` | U4's capacity with priority 5 |
| `%u:2 %u:3` | Refused: an agent has one level |
| `%u:9` | Refused, with your levels and descriptions listed |
| `%u:2` before a swarm | Reaches every member |
| `%u:2` on a `%proc` | Refused: a proc has no role |

**When the profile changes:**

- **By hand:** waiting agents check again within about 2 seconds.
- **By schedule:** within about 20 seconds, the longest a waiting agent sleeps between checks.
- **Running agents are never stopped.** At 6 AM the limits drop, but overnight workers finish first. Half of workers run
  longer than 47 minutes, so Active takes about an hour to settle.

## Configuration

Shared `sase.yml`. The descriptions are drafts for you to edit.

```yaml
urgency:
  default_level: 3 # workers that name no level
  job_level: 5 # workers that a scheduled job starts
  default_profile: active
  levels:
    u0: { description: "Drop everything. The planner skips the line too.", capacity: 1.5x, priority: 1, applies_to: everyone }
    u1: { description: "Needed today. May use the whole machine.", capacity: 1x, priority: 5 }
    u2: { description: "Next up. Leaves a little room for planners.", capacity: 7/8, priority: 8 }
    u3: { description: "Normal work.", capacity: 3/4, priority: 10 }
    u4: { description: "Nice to have. Waits for a quiet moment.", capacity: 5/8, priority: 20 }
    u5: { description: "Background upkeep, such as scheduled jobs.", capacity: 1/2, priority: 30 }
  profiles:
    active: { description: "At my desk. Keeps room for new planners." }
    inactive: { description: "Around, but launching less.", hours: "17:00-00:00", extra_capacity: 4 }
    sleeping: { description: "Asleep. Work can fill the machine.", hours: "00:00-06:00", extra_capacity: 8 }
```

`sase_apollo.yml` changes only what differs:

```yaml
urgency:
  levels: { u2: { capacity: 20 }, u3: { capacity: 16 }, u4: { capacity: 12 }, u5: { capacity: 8 } }
```

- **Keys are `u0`, not `0`.** A bare YAML number breaks SASE's schema check (I tried it). Maps also merge cleanly across
  files, while lists in a machine file are appended.
- **Hours use the existing `timezone` field.** They may cross midnight. Overlapping hours are refused.
- **Only your own config can define levels,** never a project's. With no `urgency:` block, nothing changes for other SASE
  users, and `%u` explains how to set it up.
- **A level or profile without a description is refused,** and the message names it.

**Three existing settings must change, or the feature will look broken:**

| Where | Now | Change to | Why |
| --- | --- | --- | --- |
| `sase_athena.yml`, `run_every` and `refresh_docs` | `wait_runners: 0.5x` | Remove | It counts as a typed limit and beats U5, so `toobig_split` would stay at 16 even at night. |
| `sase.yml` | `roles.worker.capacity: 0.75x` | Remove | U3 replaces it. athena stays at 24. apollo goes from 15 to 16, which is 4 workers instead of 3. |
| snipstop `q0`–`q4` | `%q(7/8, role=worker)` and so on | `%u:0` to `%u:5` | **Your numbers shift by one:** today's `q1` is the new U2. |

## What you see

### The header chip

It sits beside the capacity it explains, and stays hidden on a normal day.

| State | Chip |
| --- | --- |
| Active, by schedule | `⌂athena cap 16/32` (as today) |
| Inactive or Sleeping, by schedule | `⌂athena cap 16/32 · ◐ Inactive` in a quiet color |
| Chosen by you, **even if it is Active** | `⌂athena cap 16/32 · ● Active → 12 AM` in the gold of other overrides |

Click it, or press `,p` (free today), to open the picker.

### The picker

It shows what will happen before you choose:

```text
╭─ Urgency profile · athena ──────────────────────────────────────────╮
│                                       U2   U3   U4   U5             │
│   ● Active     default                28   24   20   16             │
│ ▸ ◐ Inactive   5 PM – 12 AM           32   28   24   20             │
│   ☾ Sleeping   12 AM – 6 AM           32   32   28   24             │
│                                                                     │
│   Around, but launching less.                                       │
│   2 queued agents fit: sase-2c1.3 (U3), toobig-9f (U5)              │
│                                                                     │
│   Lasts until 5 PM, when the schedule takes over                    │
│   enter use · t until a time · K keep · a follow schedule · esc     │
╰─────────────────────────────────────────────────────────────────────╯
```

### The command line

```text
$ sase urgency
Urgency · athena · Inactive until 12 AM (schedule) · limit 32 units

LEVEL  PRIORITY  ACTIVE  ▸INACTIVE  SLEEPING
U0         1       48        48        48     Drop everything. The planner skips the line too.
U1         5       32        32        32     Needed today. May use the whole machine.
U2         8       28        32        32     Next up. Leaves a little room for planners.
U3        10       24        28        32     Normal work.  · default
U4        20       20        24        28     Nice to have. Waits for a quiet moment.
U5        30       16        20        24     Background upkeep, such as scheduled jobs.  · jobs
```

| Command | Effect |
| --- | --- |
| `sase urgency list` (the default) | The table above. `-j` for JSON. |
| `sase urgency use sleeping` | Until the next scheduled change |
| `sase urgency use active -u 2am` | Until a time. `-k/--keep` means until you change it. |
| `sase urgency auto` | Follow the schedule again |

### Everywhere else

| Place | What it shows |
| --- | --- |
| **`%u:` completion** | `2 · Next up. Leaves a little room for planners.` with `28 units · priority 8`. The SASE language server supplies the rows, so Neovim, Obsidian and Mac Capture all get them. The TUI prompt needs the same rows. |
| **Agent row** | `U2` instead of `c28*`, for queued agents and for any level you typed |
| **`Queue:` field** | `own limit 28 = U2 · Active profile`. A planner adds `worker turns: U2`. |
| **Wait editor (`w`)** | An urgency field with the same menu |
| **Approval panel** | An **Urgency** row above Capacity: `U3 · Normal work · 24 units (default)` |
| **Launch Control (`,m`)** | A row under `max runners`, with `o` and `x` as for other overrides |
| **Capacity inspector (`,l`)** | The profile and when it ends, in the headline |
| **`sase agent list -j`, other machines' rows** | The level and where it came from |
| **`sase bead work`** | `-u/--urgency 2` |

No notifications. A profile change is routine.

## Glossary drafts

- **Urgency Level.** A number that says how soon a task's work should start, where U0 is the most urgent. `%urgency:<n>`
  (`%u`) picks one. A level sets the queue capacity and priority of the task's workers, never their weight. Workers
  without one use the default level.
- **Urgency Profile.** How much of a machine to keep free for new work right now, such as Active or Sleeping. A profile
  adds capacity to every urgency level and never changes priorities. One applies at a time on each machine: the one you
  chose, else the one scheduled for this hour, else the default.

## What the build must get right

| # | Risk | Fix | Checked |
| :---: | --- | --- | :---: |
| 1 | **Saving the looked-up number** freezes the agent in an old profile. | Save `urgency: 2` and who set it. Save nothing for a default, so later config changes apply. | Read |
| 2 | **Just after a change, the wrong agent can start first.** Each agent judges the others by limits they saved up to 20 seconds ago. | Save the level in `waiting.json`. Resolve every waiting agent from one table in the same check, in `sase-core`. | Read |
| 3 | **Bob tasks get U5 by mistake,** because a scheduled job dispatches them. | Give `job_level` only to agents that a job *proposes*, not to everything its process starts. | Read |
| 4 | **The level gets lost** in swarms, epics, restarts, retries, hijacks, or epic recovery. | Carry it with the code that `sase-2a0.1` built for role lines. Don't write a second path. | Read |
| 5 | **A config mistake opens the floodgates.** Today an unreadable role limit means the whole machine. | Keep the last good limit from `waiting.json`, and log it. | Read |
| 6 | **A saved choice names a deleted profile.** | Ignore it, follow the schedule, and say so in `sase urgency`. | Design |
| 7 | **An agent switches the profile** to get its own workers started. | Refuse `use` and `auto` inside an agent. | Design |
| 8 | **Machines disagree after a manual switch.** You are asleep everywhere, but the choice is per machine. | The shared schedule covers normal days. See "Left out". | Read |

## Alternatives I considered

| Option | Verdict |
| --- | --- |
| Keep the `q0`–`q4` fractions | **No.** The limit is fixed at launch, and fractions round badly on apollo. |
| Change `max_running_agents` by the hour | **No.** It limits planners too, and can't tell urgent work from upkeep. |
| A full table per profile | **Not yet.** It is 24 numbers instead of 2. Add per-level exceptions if a profile ever needs one. |
| A job that switches profiles | **No.** It fails silently when the scheduler is down. |
| Fewer than six levels | **Optional.** On apollo, U1 and U2 have the same capacity in every profile. They still differ in priority, so I kept your six. |

Other schedulers use the same split. Slurm lets a job pick a named
[quality of service](https://slurm.schedmd.com/qos.html) that carries its limits. Kubernetes
[priority classes](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/) have a number, a
description, and one default. Kubernetes doesn't update existing pods when the default changes. This design does, on
purpose.

## Questions for you

| # | Question | My default |
| :---: | --- | --- |
| 1 | Is 11 PM to midnight meant to be Active? | No. Inactive runs until midnight. |
| 2 | Is one number per profile enough? | Yes. It gives every number you listed. |
| 3 | Should a manual choice end at the next scheduled change? | Yes, with `-k` to keep it. |

## Recommended solution

**One epic with four phases, after `sase-2a0.1` closes.** Its phases are done, but its final check was still running when I
looked, and this work edits the same code. No feature flag is needed: nothing changes until a config has an `urgency:`
block.

1. **Levels work.** In `sase-core`: parse `%u`, work out the profile, and resolve a level. Add the lookup step beside role
   lines (`runner_capacity/role_weight.rs`) and judge all waiting agents from one table (`waiters.rs`). In `sase`: the
   config schema, the saved choice (copy `runner_limit_override`), `sase urgency`, and the queue check
   (`run_agent_wait_slots.py`).
2. **Levels travel.** Swarms, epics, nested epics, restarts, edits, job proposals, the approval panel, and
   `sase bead work -u`. Extend the role-line helpers.
3. **You can see and change it.** The chip, picker, rows, `Queue:` field, Launch Control, inspector, wait editor, and
   completion in the TUI and language server.
4. **Turn it on.** Your chezmoi config, the three changes above, the snippets, docs, and both glossary terms. Requirement 1
   asks for those memory edits, so the plan should name them for approval.

**Tests that should block release:**

1. The config above gives all 24 of your numbers on athena and apollo.
2. A queued U3 worker that doesn't fit under Active starts within seconds of `sase urgency use sleeping`. One that still
   doesn't fit stays queued.
3. Just after a change, two queued agents start in priority order.
4. The schedule works at 5 PM, midnight and 6 AM, and on both days the clocks change, with the scheduler stopped.
5. `%u:2` before `#research_swarm(plan=true)`, and in a Bob task, reaches the coder and a nested epic's lander. The planner
   keeps the machine limit.
6. With athena turned down to 2, a U3 worker waits under every profile.
7. A `toobig_split` agent is U5. A Bob task without `%u` is U3.

**Left out on purpose:**

- **Switching all machines at once.** Machines can start, stop, retry or fork each other's agents today, but can't change
  settings, so this needs a new route. Until then, a custom Telegram command that runs
  `sase urgency use sleeping` could work from your phone.
- **Different weekend hours,** and **setting urgency from a Bob task's priority,** which is about when you plan to do a
  task.

## What I checked

- **Code:** `sase` at `d88eac3e81`, `sase-core` at `b0090cb2`, `sase-bob` at `84c89e1`, `bob-cli` at `3d9c40b61`, and
  chezmoi at `5b1b4278`. I changed nothing and ran no live test. "Read" means I read the code. "Design" means nothing
  exists yet to check.
- **The 24 numbers:** a short script compared the rule with your table, and every one matched.
- **Usage:** 5,988 saved turns on athena from December and January 1. Launch times are for December 22–31, and modeled load
  is for December 11–31. I found workers by role or by name, so some may be misfiled.
- **Not checked:** usage on apollo and hypnos.
- **Weakest source:** the thermostat comparison comes from a third-party guide.
