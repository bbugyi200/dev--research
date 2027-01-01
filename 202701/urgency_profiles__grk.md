# Urgency profiles

Research for bead dev-66. This recommends a design. It does not implement it.

**Verdict.** Build it. Urgency is the right layer above runner capacity: a prompt names how urgent the work is, and the machine decides what that is allowed to consume based on whether Bryan is at the keyboard. Keep `%queue` as the explicit override. Do not expand `%urgency` into frozen capacity numbers, and do not schedule `max_running_agents` itself.

## The problem that is actually worth solving

Two knobs exist today, and both scale when the machine limit changes.

- `roles.worker.capacity` in the shared SASE config is `0.75x`. On athena (`max_running_agents: 32`) that is 24 units. On apollo (`max_running_agents: 20`) it is 15 units. Workers in sase, bob-cli, and dev weigh 4, so athena runs six of them and apollo runs three. Everyone else weighs 1.
- The snipstop snippets `q0`–`q4` write fractions into the prompt: `1/1`, `7/8`, `3/4`, `5/8`, `1/2`, all with `role=worker`, and only `q0` sets a priority (`p=1`).
- Routine lanes that launch `toobig_split` and `refresh_docs` set `wait_runners: 0.5x`. The chop scaffolder turns that into a plain `%queue` line on the agent (`scaffolded_prompt` in `src/sase/axe/chop_proposal_models.py`). On athena, `0.5x` is 16 units, which is four weight-4 workers.

Raising `max_running_agents` to make room for planners also raises every one of those ceilings. Lowering it shrinks background work and the planner budget together. The hour of the day never enters. That is the rigidity the notes describe, and it is real.

Urgency splits the two questions the fractions mash together:

1. How urgent is this piece of work? That belongs on the prompt, and it should mean the same thing on every machine.
2. How much of this machine may work of that urgency occupy right now? That belongs to the machine, and it should change when Bryan is working, nearby, or asleep.

Bob's capacity pacing is a third question (which machine a new capture should name). It compares free percentage of `max_running_agents` once, at capture, and then stops. It is not a queue. This feature should leave it alone.

## What the queue already does

Admission is per launch, on each poll, under a host-wide lock. A normal agent claims 1 unit. A worker claims its weight. Occupied load plus this launch's weight must fit the launch's budget. A budget below the launch's weight is lifted to that weight. Waiters that do not fit are skipped, so a tight budget does not block a later waiter that does fit. Nothing running is preempted. Priority does not age.

Priority `10` is the default. A worse priority hesitates before taking a slot that just freed, so a successor at normal priority can park and win. The window is `min((priority - 10) * 3, 60)` seconds with the configured `runner_slots` defaults. Priority `20` hesitates up to 30 seconds. Priority `30` and worse clamp at 60 seconds. Priority `10` and better never hesitate. The hesitation resets whenever the waiter is ineligible, and it ends early when no better-priority agent is still on its way.

A multiplier or fraction is re-resolved against the live machine limit on every poll. An integer budget is not. The TUI shows the product as `cN`, with a star when it was worked out from the machine limit (`c8*` for `1.5x` of 5).

`%queue(role=worker)` (bead sase-2a0, approved plan `plan:202612/queue_role_kwarg.md`) stores settings for later turns of that role. It does not cap the planner who wrote it. A turn that borrows `worker` through a role grant ignores the line and keeps the whole machine, the grant's weight, and normal priority. Looked-up values must not be copied into the plain `queue_capacity` / `wait_priority` keys, because continuations copy those keys and the value would leak onto other roles. The lookup order, first match per field, is: an edit or the approval panel, then a plain `%queue` on this turn, then the role line, then `roles:` in config, then the default.

The Agents header already shows this machine's load as `⌂athena cap 22/32`. The color is the free-capacity gradient. Compact density keeps the word `cap`. Clicking the chip, or `,l`, opens the capacity inspector. The chip is this TUI's machine only. Focusing a remote machine tab does not retarget it. A saved limit override lives in `~/.sase/max_running_agents_override.json` and wins over the configured limit until cleared. Lowering the limit never stops a running agent.

Config merges in five layers. `~/.config/sase/sase.yml` is the shared user file. Only the `sase_*.yml` overlay whose `id.machine_name` matches `~/.sase/machine_name` merges on top. Those overlays are how athena, apollo, and hypnos already differ. `timezone` in the shared file is `America/New_York`. That is the clock this feature should use. Bob's own `timezone` is a different field and is not the one.

Directive completion is one shared matrix. The TUI composer and `sase lsp` (the macro language server the editor uses) both complete from it. A new directive added there shows up in both, including its row description.

`queue_roles` is already displayed: a planner shows `worker turns: own limit …` before any worker exists, and a worker turn shows that line as its own limit. A borrowed role hides it.

## Critique

The idea is good. The notes are right that another abstraction belongs on top of capacity, and right that the values are per machine. A few of the requirements fight the admission rules or each other. The adjustments are listed on their own, after the critique.

**Levels should name urgency. Profiles should name presence.** A level is a stable fact about the work ("this is routine", "this is an interrupt"). A profile is a fact about Bryan ("I am asleep"). Mixing those, by baking athena's `24` into a prompt, makes the prompt lie as soon as the profile or the machine changes. The `%u` directive should record the level. The profile, read at admission, turns that level into a budget.

**"Never queue" and `1.5x` are different promises.** `1.5x` on athena is 48 units, twelve weight-4 workers, which is already a burst past the limit that was lowered because agent builds were exhausting memory and disk. Past 48, further U0 work still waits. An admit-always flag with no ceiling can pile more of those builds on. Holds, `%wait`, questions, and the disk floor are also queues of a kind, and an interrupt should still honor a hold and a dependency. The useful promise is narrower: U0 starts ahead of every other level, may pass the machine limit up to `1.5x`, and waits on the runner slot only for other U0 load.

**U0 does not need two `%queue` lines.** That guess is reaching for `role=`, because that is the tool that exists. `%urgency:0` can bind the launch itself and the workers it starts. `%urgency:3` on a planner binds only the workers. The planner starts on the normal machine budget, which is what the `q*` snippets do today (`role=worker` leaves the planner alone). One directive, one meaning, with the level declaring whether the carrying launch is included.

**Silence cannot mean two things.** The brief says a level a profile omits keeps the configuration "described above it" (the base table), and also says that while sleeping every level except U4 and U5 gets full capacity. Those disagree for U2 and U3, which the sleeping profile does not list and which are not full in the base table. Inherit-from-base is the mechanism. "Full" has to be written down as rows, or the next reader will implement the wrong one.

**"Full" means the machine limit, `1.0x`, and U0 should stay a burst.** If sleeping also pulled U0 down to `1.0x`, a machine already full of U3 work would block the interrupt. Keeping U0 at `1.5x` and U1 at `1.0x` is what makes the burst still work at night. Priorities stay on the levels, not the profiles, so a tie breaks the same way in every profile. That part of the brief is right, and it matches how deference already works.

**The 11pm–midnight gap falls through to Active.** Inactive is specified as 5pm–11pm and Sleeping as 12am–6am. Anything outside those windows uses the default profile. For that one hour the machine would tighten again, then open up at midnight. That is the worst shape the gap can take.

**Apollo's sleeping U4 fills the machine.** Athena's sleeping U4 is 28 against a limit of 32, leaving 4 units (a planner, or one weight-4 worker). Apollo's sleeping U4 is 20 against a limit of 20. The parenthetical says U4 and U5 exist so they do not fill the fleet while better work still needs room. On apollo, U4 would fill it, and a planner launched in the morning waits until something exits. U0 can still burst past that. U5 on apollo at 16 does leave 4 units.

**His priorities are not just sort keys.** U4 at priority 20 hesitates up to 30 seconds. U5 at priority 30 hesitates up to 60 seconds. U1 at 5 and U2 at 8 are better than the default, so they start before U3 and do not hesitate. The `q1`–`q4` snippets set no priority, so this is new, and it is the right use of the hesitation that is already built: routine work loses the race to work he is about to launch. Keep the numbers. State the hesitation next to them so it is a choice.

**U3 on athena is today's worker cap. U3 on apollo is one worker more.** `0.75x` of 32 is 24. `0.75x` of 20 is 15, and a fourth weight-4 worker needs 16, so it does not fit. Apollo U3 at 16 is the velocity change: four workers instead of three. That is worth doing, and it is why an absolute budget is better here than retuning the fraction.

**A profile change can only admit, not evict.** The brief asks queued agents to start when the new budget fits. Running agents keep their claims. That is the rule the rest of the queue already follows, and it should stay the rule. Switching from Sleeping to Active does not kill the U5 agents that filled the night. It stops the next one.

**The TUI he looks at may not be the machine that admits.** The cap chip is local. hypnos runs the local TUI and has a limit of 4, which is one weight-4 worker. The budgets that matter are athena's and apollo's. A chip that says `sleep` on the Mac must not be readable as "the fleet is asleep." Each machine follows the schedule on its own clock, so the daily change does not require a remote write. A manual pin is local unless an existing remote command channel is reused. This feature should not invent one.

**`%urgency` has to stay live through the same doors as a role line.** Swarms, epic phases, restarts, retries, hijacks, and prompt edits all move `%queue(role=…)` today, and sase-2a0.1 is still in progress on that propagation. A second copy path for urgency will drift. Extend those helpers to carry `%u` once they exist. Resolve the numbers at the poll, and store the level id.

**Routine `wait_runners: 0.5x` would freeze the old fraction on top of U5.** It is injected as a plain `%queue`, and a plain `%queue` wins over a level. Leaving it in place means profile changes do nothing for `toobig_split`. Remove it when the routine default lands.

**hypnos must not inherit athena's units.** An absolute `24` on a machine whose limit is 4 is a `6x` burst. A machine with no overlay uses multipliers where the level has them (U0, U1) and otherwise the existing role capacity. Doctor should say so.

**Bob and sase-bob do not need a queue of their own.** Dispatched Bob tasks are ordinary SASE agents. A worker among them gets the worker default. sase-bob has no glossary. The terms belong in the sase glossary.

**No feature flag.** With no `urgency:` section, admission stays as it is. Land the schema before chezmoi gains the section, and confirm an unknown top-level key cannot fail an older binary's startup. Land `%urgency` before the snippets that emit it. An old binary rejects an unknown directive at launch.

This is a good idea because the presence schedule and the per-machine budgets cannot be expressed with fractions, and because the queue already re-resolves shares on each poll. The wrong versions are: three scheduled values of `max_running_agents` (that also throttles the planner he sits down to launch), cron that rewrites prompts, and snippets that remain the source of truth.

## Adjustments to the requirements

These are deliberate changes to the brief. Everywhere else, the brief stands.

1. **U0 waits only for other U0 runner load, up to `1.5x`.** It does not skip holds, dependencies, questions, or the disk floor, and it does not admit without a ceiling. Athena's limit was cut because overnight builds exhausted memory and disk. Twelve weight-4 workers is the burst. A thirteenth waits.
2. **One `%urgency` directive, not two `%queue` lines.** U0's level sets `bind: launch`, so the carrying agent and its workers share the level. Every other level binds workers only. A planner marked U3 is not itself capped.
3. **A profile stores deltas. Omitted levels inherit the base level, including priority.** Sleeping's "full capacity" is written as explicit `1.0x` on U2 and U3. U0 and U1 are omitted on purpose, so they stay `1.5x` and `1.0x`.
4. **Close the 11pm gap by extending Inactive through midnight.** Inactive is 17:00–00:00. Sleeping is 00:00–06:00. Active is the fallback, which covers 06:00–17:00. Sleep still starts at midnight, which is what the brief asked for. The other honest option is to start Sleeping at 23:00 instead. Bouncing back to Active for an hour is the option to reject.
5. **Apollo sleeping U4 is 16, not 20.** That leaves the same 4 units athena keeps at 28 of 32. The brief's 20 fills apollo. `sase urgency list` should show the headroom either way, so the number stays visible.
6. **Replace routine `wait_runners: 0.5x` with the routine default level.** Do not keep both. On athena the old fraction and U5 are both 16 during Active. On apollo the old fraction is 10 and U5 is 8, so routine work gets slightly tighter, which matches the brief.
7. **hypnos gets its own overlay and does not burst.** Limit 4, worker weight 4, so one worker is the whole machine. U0 is `1.0x` there, not `1.5x`. U3 and U5 are 4. The schedule is the shared one.
8. **The default indicator is absence.** The cap chip gains a word only when the effective profile is not the default, or when a pin is set. U3 is also the quiet level on an agent row: a badge appears for any other level.
9. **A manual change pins until the next schedule boundary.** A separate pin means "until I clear it." Clearing returns to the schedule. Setting the profile the schedule already chose clears the pin.
10. **Queued agents are re-resolved on the next poll. Running agents stay.** No prompt rewrite, no preemption.

## Recommended model

An **urgency level** is a rung. It has an id (`0`–`5` for Bryan; the mechanism allows any small integer id), a required description, a priority, a capacity, and a bind. Capacity is the same grammar `%queue` already accepts: a positive integer, a multiplier such as `1.5x`, or a fraction. Bind is `workers` (descendant worker turns, and this turn when this turn is already a worker) or `launch` (this turn as well, whatever its role).

An **urgency profile** is a named overlay plus optional hours. It has a required description. It may override capacity for some levels. It does not override priority. The profile marked `default` is the fallback outside every window and the one the chip stays quiet for. Hours are half-open ranges in the configured `timezone`, and they may wrap past midnight. Overlaps fail config load. A gap is legal and uses the default profile; doctor names the gap.

The **effective profile** is the pin if one is set, otherwise the window that contains now, otherwise the default. It is computed. The only stored runtime state is the pin, in a small file beside the capacity override (`~/.sase/urgency_profile.json`): the profile name, whether it lasts until the next boundary or until cleared, and when it was set. Chezmoi does not store the pin. A `chezmoi apply` must not fight the TUI.

**Resolution, per field, first match wins.**

1. An edit of this queued agent, or the approval panel.
2. A plain `%queue` on this turn.
3. A `%queue(role=…)` line for this turn's role.
4. The urgency level, if this turn is bound by one.
5. `roles:` capacity for this role.
6. The machine limit and priority 10.

A role grant skips steps 3 and 4, as it already skips a role line. Step 4 reads the level id and the effective profile on that poll. The resolved units are not written back onto the agent as an authored budget. The level id is what gets stored and copied.

Where the level comes from, first match:

1. `%urgency` / `%u` on this turn.
2. A level inherited from the session or the epic prompt.
3. The routine default, when this turn is a worker started by a routine or a standing task and no directive was injected.
4. The worker default, when this turn's role is `worker`.

Bryan's worker default is U3. His routine default is U5. A researcher or a planner with no directive has no level.

`%urgency` accepts one integer, colon form (`%u:3`) and parenthesized form (`%urgency(3)`). A second level on the same launch fails, the way a second `role=` value fails. An unknown id fails and lists the configured levels with their descriptions. The directive is stripped before the model sees the prompt, like every other `%` directive.

Inheritance follows the role-line copy paths. A planner's `%u:3` is copied onto phase and lander prompts and onto swarm members the same way a worker role line is. A member that sets its own level keeps its own. An edit of one queued worker changes that worker's budget and does not change the inherited level for its later turns. A cleared budget stays cleared.

Routine scaffolding appends `%urgency:<routine default>` when the proposal has no queue directive of its own. The lane's `wait_runners: 0.5x` comes out of the athena overlay in the same change. A job that still sets `wait_runners` keeps today's explicit budget and beats the level. That escape hatch stays.

Dispatch runs the agent on the target machine, so the level is resolved against the target's profile and the target's limit. A prompt written on the Mac that says `%u:3` means U3 on whichever machine admits it.

## Bryan's tables

Limits used: athena 32, apollo 20, hypnos 4. Worker weight in sase, bob-cli, and dev is 4, so the "workers" column is how many of those fit in an empty budget. Other projects weigh 1 and fit that many agents. Priority is shared. U0 binds the launch. U1–U5 bind workers.

Base levels, and the Active profile (no deltas):

| Level | Priority | athena | workers | apollo | workers | hypnos | What it is |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U0 | 1 | 1.5× = 48 | 12 | 1.5× = 30 | 7 | 1.0× = 4 | Interrupt. The planner starts too. |
| U1 | 5 | 1.0× = 32 | 8 | 1.0× = 20 | 5 | 1.0× = 4 | Next. The whole machine, ahead of normal work. |
| U2 | 8 | 28 | 7 | 20 | 5 | 4 | Soon. Ahead of normal work, no hesitation. |
| U3 | 10 | 24 | 6 | 16 | 4 | 4 | Normal work. The worker default. No hesitation. |
| U4 | 20 | 20 | 5 | 12 | 3 | 4 | Background. Hesitates up to 30s. |
| U5 | 30 | 16 | 4 | 8 | 2 | 4 | Routine and standing work. Hesitates up to 60s. |

Inactive, 17:00–00:00. Only the changed cells are stored. U0 and U1 stay as above. hypnos stays at 4.

| Level | athena | workers | apollo | workers |
| --- | --- | --- | --- | --- |
| U2 | 32 | 8 | 20 | 5 |
| U3 | 28 | 7 | 20 | 5 |
| U4 | 24 | 6 | 16 | 4 |
| U5 | 20 | 5 | 12 | 3 |

Sleeping, 00:00–06:00. U0 and U1 stay as in the base, so the burst survives a full machine. U2 and U3 are the explicit "full" rows. Apollo U4 is the adjustment (the brief said 20).

| Level | athena | workers | headroom | apollo | workers | headroom |
| --- | --- | --- | --- | --- | --- | --- |
| U2 | 32 | 8 | 0 | 20 | 5 | 0 |
| U3 | 32 | 8 | 0 | 20 | 5 | 0 |
| U4 | 28 | 7 | 4 | 16 | 4 | 4 |
| U5 | 24 | 6 | 8 | 16 | 4 | 4 |

Headroom is units left under the machine limit when that level is the only thing running. Zero headroom on U2 and U3 while sleeping is the point of "full." The 4 units on U4 are the room a morning planner needs.

Active is what he has now on athena (six weight-4 workers). Apollo's normal work goes from three workers to four. During the evening, athena's normal work goes to seven and the machine can fill with U2. Overnight, normal and "soon" work may use the whole box, and routine work keeps a margin.

## Config shape

Shared `sase.yml` holds descriptions, priorities, bind, the defaults, the profiles, and the hours. Multipliers that are the same on every machine live here too. Machine overlays hold absolute units and any multiplier that differs (hypnos U0).

```yaml
urgency:
  default_profile: active
  worker_default: 3
  routine_default: 5
  levels:
    0:
      description: Interrupt. Start now, and start the planner too.
      priority: 1
      bind: launch
      capacity: 1.5x
    1:
      description: Next. Use the whole machine ahead of normal work.
      priority: 5
      capacity: 1.0x
    2:
      description: Soon. Ahead of normal work, still leaving a margin.
      priority: 8
    3:
      description: Normal work. Leave room for a new planner.
      priority: 10
    4:
      description: Background. Yield the next free slot for a short while.
      priority: 20
    5:
      description: Routine and standing work. Yield longer, and take less of the machine.
      priority: 30
  profiles:
    active:
      description: At the keyboard. Keep room for new planners.
      default: true
    inactive:
      description: Nearby, not launching much. Background work may spread out.
      hours: ["17:00", "00:00"]
    sleeping:
      description: Asleep. Run almost everything. Keep a margin on background work.
      hours: ["00:00", "06:00"]
```

Athena's overlay:

```yaml
urgency:
  levels:
    2: { capacity: 28 }
    3: { capacity: 24 }
    4: { capacity: 20 }
    5: { capacity: 16 }
  profiles:
    inactive:
      levels:
        2: { capacity: 32 }
        3: { capacity: 28 }
        4: { capacity: 24 }
        5: { capacity: 20 }
    sleeping:
      levels:
        2: { capacity: 1.0x }
        3: { capacity: 1.0x }
        4: { capacity: 28 }
        5: { capacity: 24 }
```

Apollo is the same shape with 20, 16, 12, 8 in the base and the inactive numbers from the table. Sleeping U4 is 16 and U5 is 16. hypnos sets U0 to `1.0x` and U2–U5 to 4.

Deep merge already replaces scalars and merges dicts, so an overlay capacity replaces the shared one and an omitted level stays. Profiles are dicts keyed by name, not lists, so a machine file cannot accidentally concatenate a second Inactive. A missing description fails `sase doctor -C config`. A capacity that exceeds the machine limit on a level whose bind is `workers` warns. U0 is allowed to exceed it.

`roles.worker.capacity: 0.75x` comes out of the shared file in the same change. While both are present, a bound level wins over role capacity, so a half-migrated config has one policy.

Snippets, beside the old `q*` lines rather than instead of them:

```yaml
u0: "%urgency:0 $1"
u1: "%urgency:1 $1"
u2: "%urgency:2 $1"
u3: "%urgency:3 $1"
u4: "%urgency:4 $1"
u5: "%urgency:5 $1"
```

`q0`–`q4` stay until he stops reaching for them. They write an explicit `%queue`, so they beat a level. They do not map onto U0–U5 (five fractions, no priorities except `q0`, and `q3` at `5/8` is not U3).

## UX

The profile is a property of the machine, shown where capacity is already shown, and quiet when it is the ordinary case.

### The cap chip

Today: `⌂athena cap 22/32`. The color stays the free-capacity gradient. Do not repaint the chip indigo to mean "asleep." Color already means headroom.

When the effective profile is Active and nothing is pinned, the chip is unchanged.

Otherwise append a short word, dim, after the numbers:

```text
⌂athena cap 22/32  sleep
⌂athena cap 18/32  inact*
```

`sleep` and `inact` are the words. The star is the same override mark the limit already uses, and it means the pin is "until I clear it." A pin that ends at the next boundary has no star. The word uses a dim indigo for Sleeping and a dim amber for Inactive, in both themes. Compact density already drops the machine prefix. It keeps the profile word. If the row is too narrow to keep both, it drops the word before it drops `cap`.

The tooltip gains one line under the headroom line:

```text
Sleeping · scheduled, until 6:00 AM
Asleep. Run almost everything. Keep a margin on background work.
```

or, when pinned:

```text
Inactive · pinned until 5:00 PM
Nearby, not launching much. Background work may spread out.
```

The existing ",l opens the capacity inspector" line stays. There is no toast and no Telegram message when the hour rolls over. The chip changes on the next refresh. He is asleep for one of those transitions.

### The capacity inspector

`,l`, a click on the chip, and the command palette entry **Show capacity inspector** are the control. No new global key. `u` is already bound in other modes.

The profile block sits above the gauge. It is a short radio list, not a form.

```text
Profile
  ( ) Active      At the keyboard. Keep room for new planners.
                  U3 24 · U5 16 · 6:00 AM – 5:00 PM
  ( ) Inactive    Nearby, not launching much.
                  U3 28 · U5 20 · 5:00 PM – 12:00 AM
  (•) Sleeping    Asleep. Almost the whole machine.
                  U3 32 · U5 24 · 12:00 AM – 6:00 AM
      Follow the schedule · next change at 6:00 AM
```

The numbers are this machine's resolved units for the worker default and the routine default, plus U0 when it differs, so the row says what will happen without a six-column table. The full ladder is one dim line under the list, shown for the highlighted profile: `U0 1.5× p1 · U1 32 p5 · U2 32 p8 · U3 32 p10 · U4 28 p20 · U5 24 p30`. Descriptions come from config. Hours render in 12-hour form with the configured zone's clock.

Enter applies the highlighted profile until the next boundary and closes the inspector. `p` pins it until cleared. `a` follows the schedule. The footer hints are `enter apply until 6:00 AM`, `p pin`, `a schedule`. Applying the profile that is already in force by the clock clears a pin, and the footer says that.

Under the radios, one line of consequence, rewritten as the highlight moves:

```text
2 queued U5 agents fit this budget. 6 running stay running.
```

That sentence is the whole reliability story, and it uses the live queue. When the highlight would admit nobody new, say so: `Nothing queued fits U5 at 16. Running work is left alone.`

Launch Control's limit card is the sibling of this, not a second editor. The limit remains `ctrl+r` in that panel. The inspector is enough for the profile.

### Composer and LSP

`%u` completes to `%urgency`. After `%urgency:` or `%urgency(`, the menu is the levels, description included:

```text
0   Interrupt. Start now, and start the planner too.
1   Next. Use the whole machine ahead of normal work.
3   Normal work. Leave room for a new planner.
```

The description is the row's detail, the same place model rows put theirs. Accepting inserts `%urgency:3` and a trailing space. This is the shared directive matrix, so the TUI and `sase lsp` get the same rows. An empty `urgency:` section leaves `%urgency` unoffered rather than offering a bare integer.

### Agent rows, the queue, and edits

The Queue field on a worker turn that is bound by a level reads `U5 · own limit 16 · priority 30` when the level is not the worker default. U3 reads as today's own-limit line, with the level available in the detail rather than on the summary. A planner that carries a level keeps the `worker turns:` line and prefixes the level: `worker turns: U3 · own limit 24 · priority 10`.

The queue ladder may add `u5` next to `c16 p30`. On a narrow terminal, drop `u5` first.

The `w` wait modal shows the level and its description as context. Saving a new capacity there is an edit of this agent. It beats the level for this agent only. The modal does not switch the profile.

The approval panel names the source the way the role-line plan already does: `Default · U3 = 24 units (urgency)`.

`sase agent list -j` includes `urgency` and `urgency_profile` for each row that has a level. The profile is the one that was effective at the last poll, so a queued row changes with the clock.

The help sheet's agents reference gains `%urgency` beside `%queue`.

### CLI

Follow the CLI rules: a bare group with a `list` child delegates to `list` and prints the one-line notice, subcommands and options sort alphabetically, every public long option has a short alias, and color is used where it separates the active row from the others.

```text
sase urgency                 # notice, then list
sase urgency list            # profiles, the active one marked, hours, pin, this machine's ladder
sase urgency levels          # levels with descriptions, priority, bind, resolved units
sase urgency use <profile>   # pin until the next boundary
sase urgency use <profile> -p|--pin
sase urgency use auto        # clear the pin
sase urgency use <profile> -u|--until next|pin
```

`list` prints the active profile's description, then each profile. The active row is bright. Others are dim. A pinned row ends with `pinned until 5:00 PM` or `pinned until cleared`. `levels` prints the description under the id, then `priority 10 · 24 units on this machine`. `use` prints one confirmation line: `Sleeping until 6:00 AM. 2 queued agents can start.` and exits non-zero on an unknown name, listing the profiles and their descriptions.

`-m|--machine` is in the help only if an existing remote command path can run this on another enrolled machine. If it cannot, leave it out. The schedule already covers the daily change on each machine. A fleet-wide pin can be a follow-up. Do not build a new remote executor for it.

`sase doctor -C config` reports a missing description, an overlap, a level id that is not a non-negative integer, a routine or worker default that names no level, and an absolute capacity on a machine whose limit is smaller than that capacity with no overlay of its own. A pin older than seven days is a warning on `sase urgency list`, not a doctor failure. The file is runtime state.

## Glossary

Add these to the sase glossary. They are written in the same voice as Job and Routine. sase-bob does not get a copy.

**Urgency level** (`urgency-level`; aliases `urgency`, `%urgency`, `%u`)

An urgency level is a rung of runner admission. It has a description, a priority, and a capacity budget, and the active urgency profile supplies the budget for this machine. A prompt selects a rung with `%urgency` or `%u`. Worker turns with no rung use the configured worker default. Workers a routine or standing task launches use the routine default. A plain `%queue` on that turn, or a `%queue` line for that turn's role, wins over the rung. A turn that borrowed its role ignores the rung. The budget is applied when the runner slot is polled, so a later profile change admits queued work under the new budget and leaves running work alone.

**Urgency profile** (`urgency-profile`; aliases `profile`)

An urgency profile is a named overlay on the urgency levels, with a description and optional hours in the configured timezone. A level the profile does not mention keeps that level's base budget and priority. The machine uses the profile whose hours contain the clock, unless a pin is set from the CLI or the capacity inspector. The default profile is also the fallback outside every window, and the Agents cap chip stays quiet while that profile is in effect and unpinned.

Both definitions depend on the runner-slot behavior above. Link them to each other. The descriptions Bryan configures are what the composer, the LSP, the inspector, and `sase urgency list` show. The glossary text is the concept. The config descriptions are the rungs.

## Where the code goes

Shared admission, the directive parser, the completion rows, and the profile clock belong in sase-core. The Python TUI, the CLI, the docs, and the glossary stay in sase. The cap chip and the inspector are presentation. They call the same resolver the poll uses, so the number on screen is the number admission will use. Bryan's tables, the snippet lines, and the removal of `roles.worker.capacity` and the routine `wait_runners` live in the chezmoi source, applied after that code is what the machines run.

Build this on the role-line propagation from sase-2a0.1. Do not start a second copier for swarms, epics, restarts, and edits. If that epic has not landed the copier yet, wait for it. The resolver is a new step in the lookup that epic already specified, placed after the role line and before `roles:`.

Docs that have to move with the code: the `%queue` section of the directive reference, runner slots (the new lookup step, and that a profile change is the next poll), the Agents header and the capacity inspector, the CLI reference, and the configuration reference for the `urgency` section. The macro memory note gains a `%urgency` row.

## What a day looks like

At 10am the profile is Active. He types the `u0` snippet and a planner. The planner is U0, so it may use 48 units on athena and starts at priority 1. The coder it later starts is U0 too. A normal worker he launches with no snippet is U3 and fits in 24. `toobig_split` launches at U5, fits in 16, and hesitates up to 60 seconds if something at a better priority is about to park.

At 5pm the next poll resolves Inactive. A U3 agent that was queued behind a budget of 24 now fits in 28 and starts if the load allows. Agents already running keep going. The chip reads `inact`.

At midnight it resolves Sleeping. U3 and U2 may use the whole machine. U5 may use 24 on athena and 16 on apollo. He does not get a notification.

At 6am it returns to Active. Extra U5 agents keep running. The next routine agent waits for the tighter budget. The chip goes quiet.

If he sits down at 9pm and wants the evening budget held back, he opens the inspector and chooses Active. That pins until midnight, which is the next boundary. The row says when. At midnight Sleeping takes over without him clearing anything. If he is traveling and wants Sleeping through the next day, he pins it. The star stays until `sase urgency use auto` or until he chooses Follow the schedule.

## Tests that should block release

1. A planner with `%u:0` admits at `1.5x` and priority 1. Its coder does too. A planner with `%u:3` admits on the machine limit at priority 10, and its coder admits at U3.
2. A role grant on that U0 planner ignores the level for the granted turn and resumes U0 for the following coder.
3. A plain `%q:10` on a worker turn beats an inherited U3. An edit of one queued worker beats the level for that worker only.
4. With the clock forced into each window, the same queued U5 agent resolves to the Active, Inactive, and Sleeping budgets. Forcing the clock back to Active leaves a running U5 agent running.
5. A prompt with `%u:3` admitted on a fixture of apollo's overlay resolves to 16 in Active and 20 in Inactive, with no athena number involved.
6. Overlapping hours fail config load. A missing description fails doctor. hypnos without an overlay does not receive athena's 24.
7. The composer and the LSP menu show the configured descriptions. An unknown `%u:9` fails and prints those descriptions.
8. The cap chip snapshot is unchanged when the profile is the default and unpinned, and shows `sleep` when it is not. The inspector's consequence line matches a fixture queue.

## Left out on purpose

- Preempting or pausing running agents when a profile tightens.
- A new remote-execution path so the Mac can pin athena. Reuse one later if it already exists.
- Teaching Bob capacity pacing, sase-bob, or Telegram about profiles.
- Retiring `q0`–`q4` in the same change.
- Per-profile priorities, per-project urgency, and a `scope=` keyword.
- A toast at 5pm and at midnight.
- Changing `max_running_agents` on a schedule.

## Recommended solution

Ship `%urgency` / `%u` as a level id on the launch, resolved at every runner-slot poll against the effective profile of the admitting machine. Profiles are capacity deltas over a base table. Priorities live on the levels. The effective profile is the schedule in `timezone`, unless a pin says otherwise. A pin from the CLI or the capacity inspector lasts until the next boundary, or until cleared when he asks for that. The Agents cap chip grows a dim `sleep` or `inact` only when that is news. The inspector is the editor, and its consequence line says which queued agents can start and that running agents stay.

Bryan's base table is the one in this report: U0 `1.5x` at priority 1 binding the launch, U1 `1.0x` at 5, then the absolute units he named, U3 the worker default, U5 the routine default. Inactive is 5pm to midnight. Sleeping is midnight to 6am, with U2 and U3 set to the whole machine and apollo's sleeping U4 held at 16 so a planner still fits. Routine `wait_runners: 0.5x` and `roles.worker.capacity: 0.75x` leave in the same change. hypnos gets a one-worker overlay and does not burst.

That is the design I would build.
