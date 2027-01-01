# Urgency levels and profiles for SASE

> **Research query:** What is the best way to build configurable urgency levels (chosen with a new `%urgency` directive)
> and urgency profiles (switched from the CLI, the TUI, or by time of day) on top of SASE's queue capacity, so that the
> feature is intuitive, reliable and beautiful? Critique the plan in general: is it a good idea, or would you take a
> different approach? Clearly call out any justified adjustments to the requirements, and end with a recommended solution.

![Infographic titled "Urgency profiles", labeled as a SASE queue design proposal. A task keeps its urgency level, and the active profile sets how much capacity it can use. For a U3 worker on a 32-unit machine: Active, 6 AM to 5 PM, gives 24 units with 8 reserved. Inactive, 5 PM to midnight, gives 28 with 4 reserved. Sleeping, midnight to 6 AM, gives 32 with 0 reserved. Waiting agents recheck their limits and running agents keep going. One worker's wait on December 31 was 9.1 hours at a fixed limit of 20, and an estimated 2.7 hours in a U3 replay. Pick a level with %u: U0 is urgent with a 1.5x cap, U3 is the default for workers, and U5 is for routine jobs. Manual profile changes last until the next scheduled switch unless pinned.](urgency_profiles_infographic.png)

## Bottom line

**Build it.** All [four reports](#source-reports) said so, and [athena's own records](#what-the-records-show) make the
case. Three choices matter most:

1. **Save the level, never the number.** An agent records "U2". Its limit and priority are looked up each time it checks
   the queue, so a profile change reaches agents that are already waiting. See [which setting wins](#which-setting-wins).
2. **Configure the room you keep free, not the limit.** "U3 keeps 8 units free" gives 24 on athena. Each profile then needs
   one number, and all 24 capacities you listed come out exactly. See [the configuration](#configuration).
3. **Let the clock pick the profile.** No job flips a switch, so nothing gets stuck if the scheduler stops.

I would make [eight changes to your requirements](#changes-to-your-requirements), and I have
[three cautions](#three-cautions) and [four questions for you](#questions-for-you). The work is one epic with four phases:
see the [recommended solution](#recommended-solution).

## Is it a good idea?

**Yes. Fixed limits are leaving workers stuck for most of a day.**

### What the records show

![Chart of athena from 2 PM on December 31 to 2 AM. A worker with a fixed limit of 20 waited 9.1 hours. Under the new profiles it would fit after 2.7 hours as U3, 5.8 as U4 and 9.1 as U5.](urgency_profiles__final-wait.png)

*This is epic phase `dev-50.1.2`. The replay says it could start at 11:32 PM. It really started at 11:31:58.*

- **Every wait over 4 hours had a typed limit.** There were 14 on athena since December 30, when it moved to 32 units. All
  14 had a fixed limit of 16, 20 or 24.
- **Waiting is common.** From December 23 to January 1, 224 of 1,176 turns waited a minute or more, for 446 hours in total.
  Scheduled jobs were 132 of those hours.
- **The gain comes from two places.** In the chart, moving from 20 to 24 saves 3.3 hours. The evening profile saves 3.1
  more.

### Three cautions

- **U5 will still wait on busy days.** A limit counts *everything* running, not just work at that level. U5 gained nothing
  in the chart. That is what you asked for, but don't use U4 or U5 for work you want the same day.
- **Sleeping adds load at athena's worst hours.** It allows 8 four-unit workers, up from 6. On December 23–24, with at most 8
  agents, disk stalls peaked from 11 PM to 2 AM and the night missed its load target. Only 2 checks run at once, so more
  workers may not mean more finished work.
- **U0 could become a habit.** Its `1.5x` allows 12 workers on athena, half again more than the 8 agents measured on those
  nights. `1.5x` was on 588 turns from December 11 to 29, though none since.

## Changes to your requirements

These are the changes I would make:

| # | You asked for | I would build | Why |
| :---: | --- | --- | --- |
| 1 | A capacity for each level, profile and machine | **`keep_free` per level, `free_up` per profile** | Your notes say a profile decides "how much total capacity I need to preserve". This says exactly that, and it follows the machine's limit when that changes. |
| 2 | A skipped level copies "the level described above it" | **It keeps its own base setting** | Copying the level above would give U1–U3 the `1.5x` from U0 while you sleep. |
| 3 | U0 "should never queue for any reason" | **U0 may fill `1.5x` the machine.** `%hold`, `%wait` and the 1.5x ceiling still apply | No ceiling means one urgent epic could exhaust athena. |
| 4 | `%queue` twice for U0 | **The level says who it covers:** `applies_to: everyone` | One directive, and no special case for 0. |
| 5 | Levels for workers | **A typed `%u` also covers agents with no role** | Otherwise `%u:4 fix the typo` silently does nothing. |
| 6 | U5 for *workers* that jobs start | **U5 for any agent a job starts** | All four `toobig_split` agents on January 1 ran with no role. A worker-only rule would miss them. |
| 7 | Inactive 5–11 PM, Sleeping 12–6 AM | **Inactive until midnight** | As written, 11 PM goes back to Active, the tightest profile, just before bed. |
| 8 | Switch the profile by hand | **Your choice ends at the next scheduled change,** unless you pin it | You can't leave Sleeping on by accident. |

## Glossary drafts

- **Urgency Level.** A number that says how soon a piece of work should start, where U0 is the most urgent.
  `%urgency:<n>` (`%u`) picks one. A level sets the queue capacity and priority of the work's agents, never their weight.
  Workers without one use the default level.
- **Urgency Profile.** How much of a machine to keep free for new work right now, such as Active or Sleeping. A profile
  frees the same number of units at every urgency level and never changes priorities. One applies at a time on each
  machine: the one you chose, else the one scheduled for this hour, else the default.

## Configuration

![Bars for U1 to U5 on athena and apollo under each profile. Inactive frees 4 units at every level and Sleeping frees 8, up to the machine's limit.](urgency_profiles__final-staircase.png)

Shared `sase.yml`. athena needs nothing more. The descriptions are drafts for you to edit.

```yaml
urgency:
  default_level: 3 # workers that name no level
  job_level: 5 # agents that a scheduled job or standing task starts
  default_profile: active
  levels:
    u0: { description: "Drop everything. The planner goes first too.", capacity: 1.5x, priority: 1, applies_to: everyone }
    u1: { description: "Needed today. May fill the machine.", keep_free: 0, priority: 5 }
    u2: { description: "Next up, ahead of normal work.", keep_free: 4, priority: 8 }
    u3: { description: "Normal work.", keep_free: 8, priority: 10 }
    u4: { description: "When there is room.", keep_free: 12, priority: 20 }
    u5: { description: "Background upkeep.", keep_free: 16, priority: 30 }
  profiles:
    active: { description: "At my desk. Keep room for new planners." }
    inactive: { description: "Around, but launching less.", hours: "17:00-00:00", free_up: 4 }
    sleeping: { description: "Asleep. Let work fill the machine.", hours: "00:00-06:00", free_up: 8 }
```

`sase_apollo.yml` changes four numbers:

```yaml
urgency:
  levels: { u2: { keep_free: 0 }, u3: { keep_free: 4 }, u4: { keep_free: 8 }, u5: { keep_free: 12 } }
```

- **Why not plain `24`?** If you turn athena down to 16 with `Ctrl+R`, fixed limits put U2–U5 all at 16, and planners lose
  their room. `keep_free` gives 12, 8, 4 and 4. It also follows if `tailnet-41` raises the limit.
- **A limit never drops below one worker,** unless the whole machine does. So hypnos (4 units) runs one worker at a time, as
  today, with no settings of its own.
- **Keys are `u0`, not `0`.** A bare YAML number crashes the schema check. I tested it.
- **Hours use your `timezone` setting** and may cross midnight. Overlaps are refused, and so is a missing description.
- **Only your own config can define levels,** never a project's. Without an `urgency:` block, nothing changes.

### Settings to remove

**Remove three settings in the same change, or the feature will look broken:**

| Where | Setting | Why |
| --- | --- | --- |
| `sase_athena.yml`, `run_every` and `refresh_docs` | `wait_runners: 0.5x` | It counts as a typed limit, so it beats U5. These jobs would stay at 16 all night. |
| `sase.yml` | `roles.worker.capacity: 0.75x` | U3 replaces it. athena stays at 24. apollo goes from 15 to 16, which is 4 workers instead of 3. |
| snipstop | `q0`–`q4` | Add `u0`–`u5` instead. The old numbers don't line up: `q1` (7/8) is the new U2. |

## How it behaves

### Which level a turn gets

| Turn | No `%u` | `%u:2` | `%u:0` |
| --- | --- | --- | --- |
| Coder, epic phase, lander | U3 | U2 | U0 |
| Agent with no role | Machine limit, as today | U2 | U0 |
| Agent a job starts | U5 | U2 | U0 |
| Planner or researcher, even while borrowing `worker` | Machine limit | Machine limit | U0 |

### Which setting wins

**Capacity and priority are looked up separately. The first match wins:**

1. Your edit of a queued agent (`w`), or the approval panel
2. A plain `%queue` in the turn's own prompt
3. A `%queue(..., role=...)` line
4. **The urgency level, through the current profile (new)**
5. `roles:` in config, then the default

### Scope and timing

- **One `%u:2` covers the whole job:** the coder, the epic, nested epics, retries and restarts.
- **A level never changes weight.** Two different levels in one prompt are refused. An unknown level is refused with your
  list and descriptions.
- **Waiting agents react within about 2 seconds** when you switch, and within about 20 when the clock does.
- **Running agents are never stopped.** At 6 AM the limits drop, and the night's work finishes first.

## What you see

### Chip and picker

![Mock of the capacity chip in three states, the profile picker at 9:10 PM with Sleeping highlighted, and the %u completion menu with descriptions.](urgency_profiles__final-mock.png)

*This is a mock, not a screenshot.*

- **The chip stays silent on a normal day.** A choice you made is gold and shows when it ends, even if you chose Active.
- **Open the picker** with `,p` (free today), by clicking the chip, or from Launch Control (`,m`) and the capacity
  inspector (`,l`).
- **"Starts now" is a dry run of the real queue,** one agent at a time, so two agents never claim the same room.

### Commands

| Command | Effect |
| --- | --- |
| `sase urgency list` (the default) | Every level and profile with descriptions, this machine's numbers, and when the profile ends. `-j` for JSON. |
| `sase urgency set sleeping` | Until the next scheduled change. `-u 2am` sets a time and `-p` pins it. |
| `sase urgency auto` | Follow the schedule again |

### Other places

| Other place | What it shows |
| --- | --- |
| **Agent row** | `U2` instead of `c28*`, for queued agents and for any level you typed |
| **`Queue:` field** | `own limit 28 = U2 · Active`. A planner adds `worker turns: U2`. |
| **Wait editor (`w`)** | A level field. Picking one clears a typed limit and priority. |
| **Approval panel** | `U3 · Normal work · 24 units (default)`, above Capacity |
| **Editors** | The SASE language server supplies the `%u` rows, so Neovim, Obsidian and Mac Capture need no changes. |
| **`sase bead work`** | `-u/--urgency 2`, so epics keep the level |

There are no notifications. A profile change is routine.

## What the build must get right

| # | Risk | Fix | Checked |
| :---: | --- | --- | :---: |
| 1 | **The wrong agent starts first after a change.** Each agent judges the others by limits they saved up to 20 seconds ago. | Resolve every waiting agent from one table, in the same check, in `sase-core` (`waiters.rs`). | Read |
| 2 | **Saving the looked-up number** freezes an agent in an old profile. | Save the level and who set it. Save nothing for a default. | Read |
| 3 | **Researchers get slowed down.** Every agent in this swarm but the planner has no role, so `%u:4 #research_swarm` would limit them too. | Add `%role:researcher` to the research macros. The role already exists. | Measured |
| 4 | **Bob tasks become U5,** because a scheduled job dispatches them. | Give `job_level` only to agents that a job *proposes*. | Read |
| 5 | **Standing runs you review become U3.** `standing_reviewed.py` builds their recipe without the job's queue limit. | Write `%u:<job_level>` into that recipe. `sase-bob` needs no change. | Read |
| 6 | **The level gets lost** in swarms, epics, restarts or retries. | Extend the code that carries role lines. Don't write a second path. | Read |
| 7 | **A config mistake removes every limit.** | Keep the last good limit from `waiting.json`, and say so in `sase urgency`. | From cld |
| 8 | **A default U5 slows an agent that is holding others.** Those get priority 5 today. | Only a *typed* level may replace that priority. | From cdx |
| 9 | **An agent switches the profile** to get its own work started. | Refuse `set` and `auto` inside an agent. | Design |

## Where the four reports disagreed

cdx, cld, grk and gem are the [source reports](#source-reports).

| Question | Options | My choice |
| --- | --- | --- |
| How should a profile be written? | A table (cdx, grk, gem), one number (cld) | **One number.** It gives all 24. Add exceptions if you ever need one. |
| How should a level be written? | Units (cdx, grk), shares (cld), a `-8` reserve (gem) | **gem's idea, spelled `keep_free: 8`.** |
| Does `%u:4` cover an agent with no role? | Yes (cld), no (cdx, grk, gem) | **Yes,** with the [researcher fix above](#what-the-build-must-get-right). |
| Is 11 PM to midnight Active? | Yes (cdx), no (cld, grk, gem) | **No.** |
| apollo's Sleeping U4? | 20 (cdx, cld, gem), 16 to leave room for a planner (grk) | **20, as you wrote.** |
| What wakes agents at 5 PM? | A scheduler signal (gem), a timed sleep (cdx), nothing new (cld, grk) | **Nothing new.** They already check at least every 20 seconds. |
| How much does it help? | "Modest" (cld) | **More than that.** cld measured January 1, a quiet day at 38% use. |

## Questions for you

| # | Question | My default |
| :---: | --- | --- |
| 1 | Should Inactive run until midnight? | Yes |
| 2 | Is `keep_free` all right instead of the numbers you wrote? | Yes. The TUI and CLI always show the result, such as 24. |
| 3 | Should Sleeping free all 8 units from the first night? | Yes, but measure that night. If it misses a target it met before, drop to 4. |
| 4 | Should a manual choice end at the next scheduled change? | Yes, with `-p` to pin it |

## Recommended solution

**One epic with four phases, after `sase-2a0.1` closes.** Its phases are done, but its lander was still open when I looked,
and this work edits the same code. No feature flag is needed.

1. **Levels work.** In `sase-core`: parse `%u`, pick the profile, resolve a level, and judge all waiters from one table. Add
   the lookup step beside role lines (`runner_capacity/role_weight.rs`). In `sase`: the config schema, the saved choice
   (copy `runner_limit_override`), `sase urgency`, and the queue check (`run_agent_wait_slots.py`).
2. **Levels travel.** Swarms, epics, restarts, edits, jobs, standing reviews, the approval panel, and `sase bead work -u`.
   Add the researcher role.
3. **You can see and change it.** The chip, picker, rows, `Queue:` field, wait editor, Launch Control, inspector, help, and
   completion.
4. **Turn it on.** Update SASE on all three machines first, then change chezmoi. Add the docs and both glossary terms. The
   plan should name those memory edits for your approval.

**Measure the first busy night** with the steps in the fleet repo's `athena/overnight-load-2026-12.md`. Its rule is one
change at a time, so don't raise athena's limit (`tailnet-41`) in the same week.

### Tests that should block release

1. The [config above](#configuration) gives all 24 numbers, and sane ones with athena turned down to 16.
2. A queued U3 worker that doesn't fit under Inactive starts within seconds of `sase urgency set sleeping`. One that still
   doesn't fit stays queued.
3. Just after a change, two queued agents start in priority order, whichever wakes first.
4. The schedule works at 5 PM, midnight and 6 AM, and on both days the clocks change, with the scheduler stopped.
5. `%u:2 #research_swarm(plan=true)` reaches the coder and a nested epic's lander, and leaves the researchers alone.
6. A `toobig_split` agent is U5, with or without a role. A Bob task without `%u` is U3.

### Left out on purpose

- **Switching all machines at once.** Telegram's `@all` only runs read-only commands, by decision. The shared schedule
  covers normal days.
- **Weekend hours, per-level exceptions, and urgency from a Bob task's priority.** Add them when you miss them.

### If you do not build it

Raise the typed 20s to `0.75x`. That alone saves about 3 of the 9 hours in [the chart](#what-the-records-show).

## What I checked

- **Waits** come from `runner_slot_wait_s`, which 2,974 of athena's 4,520 saved turns from December 11 to January 1 record.
  Most predate the move to 32 units. A wait can include time under a `%hold`.
- **The replay** adds up saved weights minute by minute. It ignores how an earlier start would have changed the rest of the
  evening. For January 1 it averages 10.8 units. SASE's own record says 12.1, but covers only part of the day.
- **The 24 numbers** were compared by script, and all matched.
- **Code:** `sase` at `19a725486e`, `sase-core` at `b0090cb2`, `sase-bob`, `bob-cli`, chezmoi at `5b1b4278`, and `fleet`. I
  changed nothing and ran no live test. "Read" means I read the code. "From" names the report that found it.
- **Corrected:** gem says waiting agents check at least every 30 seconds. The code gives 20.
- **Not checked:** usage on apollo and hypnos.

### Source reports

[cdx](urgency_profiles__cdx.md) is strongest on races and tests, [gem](urgency_profiles__gem.md) has the fullest file
list, [grk](urgency_profiles__grk.md) explains the queue best, and [cld](urgency_profiles__cld.md) is the shortest. cdx was
first registered as `urgency_at_admission__cdx.md`.

### Background

- **The question, as the report took it up:** What is the best way to build urgency levels (`%u`), and profiles that loosen
  them while Bryan is away or asleep? Is this a good idea?
- **Builds on** "A `role=` kwarg for `%queue`" (`sase-2a0`). Read it with
  `sase artifact read -p sase research:202612/queue_role_kwarg/queue_role_kwarg__final.md "<why>"`.
