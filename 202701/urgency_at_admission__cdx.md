# Urgency profiles that change the queue at the right time

[SASE runner admission](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/axe/run_agent_wait_slots.py)
· 2027-01 · Independent design study for dev-66

**Build this as a live setting on the existing runner queue.** Type `%u:2` once. The work keeps
U2 through planning, coding and recovery. The machine decides what U2 means each time it
considers starting a worker. Changing the profile should preserve the prompt, the original queue
time and every running claim.

**The first release should answer one question well.** “If I step away now, what work can start,
and what will still be waiting when I return?” Show that answer in the profile picker, before
Enter. It is more useful than a second gauge or six colors of badge.

## Why the change is worth making

Take the two target configurations in the order given in the brief. I call them **32** and
**20** by their normal runner budgets. All numbers below are capacity units. A typical worker in
the three sampled projects costs four. A planner usually costs one. Weight remains a property of
the turn.

I checked the
[snippet definitions](https://github.com/bbugyi200/dotfiles/blob/5b1b4278ab0446d255a7bdb8bce6b253fb10a85c/home/dot_config/snipstop/snippets.yml#L155-L161),
applied SASE's
[round-up rule](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/queue_directive.rs#L605-L632),
then divided by four, rounding down for the last two columns. These are maximum simultaneous
four-unit workers on an otherwise empty machine. They describe possible concurrency. Actual
completion rates still need measurement.

| Current shortcut | Budget on 32 | Budget on 20 | Workers on 32 | Workers on 20 |
| ---------------- | -----------: | -----------: | ------------: | ------------: |
| q0 · 1/1, p1     |           32 |           20 |             8 |             5 |
| q1 · 7/8         |           28 |           18 |             7 |             4 |
| q2 · 3/4         |           24 |           15 |             6 |             3 |
| q3 · 5/8         |           20 |           13 |             5 |             3 |
| q4 · 1/2         |           16 |           10 |             4 |             2 |

On 20, q2 and q3 allow the same number of these workers from empty. Their difference matters
only with a mixed load. The
[current configured `roles.worker.capacity`](https://github.com/bbugyi200/dotfiles/blob/5b1b4278ab0446d255a7bdb8bce6b253fb10a85c/home/dot_config/sase/sase.yml#L55-L61)
is `0.75x`. **Active U3 buys one extra four-unit worker on 20 immediately** (15 → 16), while
keeping the six-worker maximum on 32. Inactive U3 adds another worker on each. Sleeping adds
another on 32 only. That is a plausible gain for long queues. More concurrent compilers can also
lengthen each run. Commit count alone would conflate task size, batching and retries.

The trade-off is real. Under Sleeping, U2 and U3 can fill a machine just before 06:00. Active at
06:00 prevents further starts above its ceilings, but a planner can still wait for one running
worker to finish. A ceiling limits **total occupied units after admission**. It reserves no
dedicated slots and gives no start-time guarantee. Likewise a steady stream of interactive work
can starve U5. Measure before adding aging, preemption, an earlier wind-down or adaptive
profiles.

Static snippets fail the midnight case. Raising the global runner limit would also raise the
ceiling for other launches and distort the capacity reading used for placement. A new scheduler
would duplicate priority, holds, and claim accounting. The existing
[first-fitting order](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/runner_capacity/waiters.rs#L44-L126)
already matches the useful part of
[Kueue's BestEffortFIFO](https://kueue.sigs.k8s.io/docs/concepts/cluster_queue/#queueing-strategy).
[Kubernetes non-preempting classes](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#non-preempting-priorityclass)
also distinguish being next from being able to run. Keep SASE's own lower-number-first
convention.

## The vocabulary to ship

**Urgency level** (U0, U1, …). A number attached to a piece of work that says how soon its
workers should start. Smaller numbers mean more urgent. At each new claim, the machine's urgency
profile supplies the level's queue priority and the most total load it will admit. The worker's
weight is what it costs. For example, a four-unit U3 worker with a limit of 24 fits when 20
units are in use.

**Urgency profile** (Active, Inactive, Sleeping). The named policy a machine uses right now to
translate urgency levels into queue settings. A schedule or a manual choice selects it. When it
changes, queued work keeps its level and place among equals, and the machine checks what fits
again. Running work keeps its claim. For example, switching to Inactive can let that same U3
worker start at 24 units in use.

These are candidate SASE glossary entries for `urgency-level` and `urgency-profile`. Link them
to each other. Keep the numeric policy in configuration so the glossary remains useful on other
machines.

## The policy I would install

Each pair gives the ceiling on 32 followed by the ceiling on 20. The slash in this table
separates hosts, unlike the fraction syntax in a prompt. A multiplier follows the live machine
limit. Priority stays constant across these profiles. The descriptions are the copy to use in
completions.

| Level | Priority | Active  | Inactive | Sleeping | When to use it                                                 |
| ----- | -------: | ------- | -------- | -------- | -------------------------------------------------------------- |
| U0    |        1 | 1.5x    | 1.5x     | 1.5x     | Unblock me now. Planner and worker may exceed normal capacity. |
| U1    |        5 | 1x      | 1x       | 1x       | I am waiting for this. Use the full machine.                   |
| U2    |        8 | 28 / 20 | 32 / 20  | 1x       | Start ahead of everyday work.                                  |
| U3    |       10 | 24 / 16 | 28 / 20  | 1x       | Everyday work. Leave room for new requests.                    |
| U4    |       20 | 20 / 12 | 24 / 16  | 28 / 20  | Fill spare capacity after everyday work.                       |
| U5    |       30 | 16 / 8  | 20 / 12  | 24 / 16  | Routine upkeep. Let other work go first.                       |

**Adjustments and interpretations**

1. **Replace “never queue for any reason” with bounded urgent admission.** On 32, U0 permits up
   to 48. At load 44 a four-unit worker fits. At 45 it waits. On 20 the ceiling is 30, so a
   four-unit worker at 27 waits. Even p1 can trail an authored p0 or an older p1. Dependencies,
   time floors, explicit holds, cancellations, invalid accounting, workspace and tool
   constraints still apply. A burst of parallel U0 workers makes an unlimited bypass especially
   risky. If “never wait” is essential, a separate “start now or report the blocker” action
   could refuse before submission. It would give up eventual execution. I would keep the work
   queued.
2. **Sleeping keeps U0's burst.** I read “full capacity” as at least the regular limit for
   U0–U3. Capping U0 at 1x would weaken emergency work at midnight. U2 and U3 use the live 1x
   even if the normal limit changes. Inactive U2 on 20 intentionally ties U3 in capacity and
   wins by priority. Active U1 and U2 on 20 also share a ceiling.
3. **Use the base level of the same number for every missing field.** Sleeping never inherits
   Inactive. Do not copy the previous numbered level. A capacity override replaces the entire
   capacity expression. It cannot silently keep an old multiplier.
4. **A manual change targets this machine and expires at the next automatic transition by
   default.** The same schedule runs independently on both. This avoids leaving Sleeping on
   tomorrow and avoids promising a simultaneous cross-machine transaction. Offer an explicit
   duration and Auto. Keep the implied one-hour return to Active from 23:00 to midnight.
5. **Avoid repurposing q0–q4.** Their numbering, target role, priorities and tab stops differ.
   Add `u0` through `u5` expanding to `%u:0` through `%u:5` followed by one space and the caret.
   Keep `q` and `qp` for precise exceptions.

## Start with what the user sees

### At the prompt

Offer `%urgency` and `%u`. Accept one configured, unsigned decimal positional value, e.g. `%u:0`
or `%urgency(3)`. Treat zero as present everywhere. Keep the usual remote dispatch restrictions,
and resolve any supported remote launch at the destination. Accept repeated equal levels from
nested macros. Reject two different levels on one unit and report both locations. Reject empty,
signed, fractional, unknown and keyword forms before reservation. Strip the directive from model
text and preserve quoted examples. A standalone `%proc` has no agent role. Refuse a directly
authored level on it and skip procs when distributing an inherited level.

The menu after `%u:` should put the digit and the decision first. Show source and numbers to the
right when the execution host is known. On 32 during Active, three of the rows would look like
this.

```text
3   Everyday work. Leave room for new requests.     default    ≤24   p10
4   Fill spare capacity after everyday work.                   ≤20   p20
5   Routine upkeep. Let other work go first.         jobs       ≤16   p30
```

Insert only the numeric argument. Support both aliases, both forms, partial tokens and UTF-16
edit ranges. Keep the description visible in the menu, with the full rule and any U0 warning in
detail or hover. On an editor machine with no runner policy enabled, still offer the shared
catalog. Without a known target, omit all live numbers and say “Resolved on the run machine.” A
remote recipe must never advertise the editor's local limit as the destination's.

Extend the
[core directive contract](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/editor/directive/metadata.rs)
and
[completion candidates](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/editor/completion/directive_candidates.rs).
`u` is free in that registry. Unlike the static role suggestions, levels must come from config.
Feed a small versioned catalog of digits, descriptions and applicability to both the
[Textual composer](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/ace/tui/widgets/_directive_completion_candidates.py)
and
[Rust LSP](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_macro_lsp/src/server/completion.rs),
using the
[launcher catalog pattern](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/integrations/macro_lsp.py#L305-L357).
Refresh on config changes or LSP restart, never by starting SASE or scanning the queue per
keystroke. Check the actual Obsidian and Mac menus for visible descriptions, including clients
that show only the label. Respect Bob's `decisions:recipe-completion-has-one-contract` and keep
insertion independent of display text.

### On the Agents tab

Keep the normal header calm. Beside the existing machine gauge, show `cap 24/32 · Inactive` when
scheduled away from Active, or `cap 24/32 · Active until 23:00` during a manual override. In a
narrow window shed the time before the name, then use a short text label with a manual marker
and accessible full name. Always show the machine name, current profile, source, description and
next change inside the capacity inspector, including Active. Reserve warning color for actual
overcommit or a broken policy. Keep the level and reason readable without color.

Use the
[inspector's existing entry points](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/ace/tui/widgets/agent_load_indicator.py#L501-L510)
(capacity click and the Agents leader's `l` by default). Add a focusable **Urgency profile** row
and a **Change urgency profile** command.
[Launch Control](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/ace/tui/modals/models_panel.py#L118-L145)
can open the same picker beside its Limit control. Keep `Ctrl+R` for the machine limit, `u` for
provider usage and `P` for usage pacing. Update help and any configurable bindings.

```text
Urgency profile                                 This machine · 24/32 used
  Auto       Active now                         Next · Inactive at 17:00
  Active     Keep room for interactive starts
› Inactive   Let more workers run while I am away
  Sleeping   Use full capacity for regular work overnight

U3  24 → 28     U4  20 → 24     U5  16 → 20
Next to fit    build-docs · U3 · 24 + 4 = 28
Still held     index · U2 · held by review
Duration       Until 17:00                      America/New_York
Enter Apply    Esc Cancel                       Change duration
```

The example is a preview at 16:00. Auto resumes at 17:00 and will then also be Inactive. Arrow
keys or `j/k` move the highlight. Highlighting is read-only. Use one preview built from the
current queue and proposed policy, showing the **first** eligible candidate and a representative
blocker. Two workers that separately fit may want the same four units. Avoid “N will start” and
avoid hiding an explicit hold behind capacity math. On stale data, show “Preview unavailable” or
the reading age. Revalidate the selected host, profile and expiry at Apply. Show one receipt
with the resulting policy and an Auto action. Escape leaves state untouched.

Put `U3 · Inactive · 24 + 4 ≤ 28 · p10` in the selected agent's Queue field and the level in the
queue ladder. Use `worker turns · U3` on an unaffected planner, `p5 from %q` on a priority
override, and `limit 16 from approval` on a fixed capacity. Surface the level in plan approval,
epic summaries, job previews, dry runs, agent JSON and fleet rows from the owning machine. Never
recompute remote rows locally. In the
[`w` wait editor](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/ace/tui/modals/wait_modal.py#L40-L126),
separate **Follow profile** from a fixed value. Opening and saving untouched fields must not
freeze their previews. Clearing a typed limit suppresses both the old prompt value and the role
line for that turn, then falls through to live urgency and configured defaults. Make any queued
edit local to this turn. Keep the old queue time.

### In the shell

| Proposed command                  | Effect                                                                                                                                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `sase urgency`                    | Follow the existing bare-group convention and delegate to `list`.                                                                                                                                                  |
| `sase urgency list -j`            | Stable JSON. Include host, zone, source, effective and scheduled profiles, expiry, next change, descriptions, configured expressions and resolved numbers. Text `list` leads with status and a compact comparison. |
| `sase urgency set inactive`       | Set a temporary override and print previous → new, host, expiry and the next automatic state.                                                                                                                      |
| `sase urgency set sleeping -d 2h` | Hold for two elapsed hours, even across a schedule boundary.                                                                                                                                                       |
| `sase urgency auto`               | Clear immediately and report what the schedule selects now. Safe to repeat.                                                                                                                                        |

Use `-j/--json` and `-d/--duration`. Provide profile-name shell completions with descriptions.
Offer `-p/--pin` to stay on a profile until Auto. Require a duration or pin if no automatic
transition exists. A selected profile equal to the automatic one is still a manual choice when
it extends past a change. The picker and CLI call the same mutation and return the same status.
Reject unknown profiles with available names. A remote tab must identify the local target
clearly or disable the action.

## One catalog, two machine overlays

This is proposed syntax. Keep descriptions, defaults, priorities and clock rules in the existing
shared `sase.yml`. Use string keys to survive the YAML → JSON boundary. `enabled` is a lasting
host preference. The common catalog is valid for authoring with admission disabled. Require the
complete matrix after merging on an enabled machine.

```yaml
urgency:
  enabled: false
  worker_level: 3
  automated_worker_level: 5
  default_profile: active
  levels:
    "0":
      description: Unblock me now. Planner and worker may exceed normal capacity.
      capacity: 1.5x
      priority: 1
      roles: [worker, planner, default]
    "1": {description: I am waiting for this. Use the full machine., capacity: 1x, priority: 5}
    "2": {description: Start ahead of everyday work., priority: 8}
    "3": {description: Everyday work. Leave room for new requests., priority: 10}
    "4": {description: Fill spare capacity after everyday work., priority: 20}
    "5": {description: Routine upkeep. Let other work go first., priority: 30}
  profiles:
    active:
      description: Keep room for interactive starts.
    inactive:
      description: Let more workers run while I am away.
    sleeping:
      description: Use full capacity for regular work overnight.
      levels:
        "2": {capacity: 1x}
        "3": {capacity: 1x}
  schedule:
    - {profile: inactive, start: "17:00", end: "23:00"}
    - {profile: sleeping, start: "00:00", end: "06:00"}
```

In the existing `sase_<machine>.yml` for 32, add this block.

```yaml
urgency:
  enabled: true
  levels:
    "2": {capacity: 28}
    "3": {capacity: 24}
    "4": {capacity: 20}
    "5": {capacity: 16}
  profiles:
    inactive:
      levels:
        "2": {capacity: 32}
        "3": {capacity: 28}
        "4": {capacity: 24}
        "5": {capacity: 20}
    sleeping:
      levels:
        "4": {capacity: 28}
        "5": {capacity: 24}
```

Use this block on 20.

```yaml
urgency:
  enabled: true
  levels:
    "2": {capacity: 20}
    "3": {capacity: 16}
    "4": {capacity: 12}
    "5": {capacity: 8}
  profiles:
    inactive:
      levels:
        "2": {capacity: 20}
        "3": {capacity: 20}
        "4": {capacity: 16}
        "5": {capacity: 12}
    sleeping:
      levels:
        "4": {capacity: 20}
        "5": {capacity: 16}
```

The
[merge implementation](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/config/merge.rs#L10-L86)
recurses through maps while overlay lists can concatenate. Keep the schedule in one place. The
[existing chezmoi ignore rules](https://github.com/bbugyi200/dotfiles/blob/5b1b4278ab0446d255a7bdb8bce6b253fb10a85c/home/.chezmoiignore#L3-L14)
already separate machine files. Use the host-only config view, e.g.
[`load_merged_config_for_local_path(None)`](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/config/_sources.py#L323-L356)
cached by host source identity. Ordinary project-local keys can otherwise take precedence. A
project must not change the profile that everyone sharing the lock sees. Retain project roles
for weight and the existing `0.75x` worker capacity as fallback for work without urgency. No
catalog means unchanged launches. Reject an explicit level on a disabled or unconfigured
destination before starting, and explain how to enable it.

Require unique canonical digit strings, nonblank descriptions for every base level and profile,
existing default and override references, valid roles, and a positive capacity plus nonnegative
queue priority for every enabled combination. Reject unknown fields, duplicate IDs and malformed
ranges with the config path. Reuse the queue parser for fixed units, positive multipliers and
fractions. A profile can override priority even though these three leave it alone. A level's
roles and description stay fixed. Include a resolved matrix in diagnostics so the installed
overlays can be checked without launching anything.

### Time and overrides

Use the existing top-level `timezone`, already `America/New_York`. Do not key the schedule to
the shell, Bob's clock, or the UTC wall clock on a server. The
[existing timezone helper](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/core/time.py#L59-L80)
caches its first answer. Scope the schedule's parsed zone to the host configuration revision.
Follow the system-zone fallback when absent, and report an explicitly invalid zone. A single UTC
instant determines the local clock and the profile for the entire decision.

Use local half-open intervals. Active covers [06:00, 17:00) and [23:00, 24:00). Split
crossing-midnight ranges for validation. Reject equal endpoints, overlap and invalid `HH:MM`.
Allow adjacent ranges. Resolve manual override first, then matching range, then default. Expiry
is an exclusive absolute instant. Compute “next” as the first future instant at which the
automatic answer actually changes, skipping adjacent equal answers. Never add a fixed 24 hours
to a local deadline. On a spring gap the clock jumps into the applicable interval. During a fold
the same wall minute gets the same answer each time. Test both occurrences and transitions
caused by the clock jumping backwards.
[Chrono's local-time mapping](https://docs.rs/chrono/latest/chrono/offset/enum.LocalResult.html)
explains the ambiguity. As a reference, scan ahead by UTC minutes to find a change. Bound the
search, skip it for a constant schedule and cache it outside the lock.

I checked these ranges minute by minute with New York time. Sleeping lasted six hours on January
1, 2027, five on March 14 and seven on November 7. Inactive lasted six hours and Active twelve
on all three days. That is the intended effect of using the local clock.

## Whose urgency applies

- **Default at the launch boundary.** Capture the level and why it was chosen once for the work.
  A new assigned worker defaults to U3. Workers from actual routine proposals and standing runs
  default to U5. A planner can carry that intent to its future workers without changing its own
  admission. Explicit `%u` beats the inherited level, which beats origin defaults. Store the
  number even for implicit defaults, so a later change of defaults affects new work only.
- **Match the assigned role.** Omitted `roles` means `[worker]`. U0 additionally applies to a
  planner. I added `default` to U0 so a plain `%u:0 fix this` actually gets urgent treatment.
  U1–U5 on a plain, unplanned `default` agent are worker settings only. Show “Applies to future
  workers” in preview and suggest `%role:worker` if the author meant this turn. Researchers
  retain their normal limits. If a U0 swarm fans out into an epic, every matching worker can use
  the burst. Make that visible at approval. One directive on a planner covers the coder too. No
  duplicate `%q` lines.
- **Preserve the linked design.** I checked the approved `sase-2a0` plan, _Queue settings for
  one role_, and its linked study, _A role= kwarg for %queue_. The
  [role lookup order](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/docs/reference/runner-slots.md#L296-L326)
  is the starting point. The sampled tree already has role resolution, swarm copying, edit
  handling and Queue rendering. Epic transport and the final budget-lift rule must be checked
  against the landed version before implementation.
  [Borrowed roles](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/runner_capacity/role_weight.rs)
  skip role-line and urgency settings, even on a staged grant. A planner borrowing worker
  capacity gets ordinary grant rules. Its later assigned coder gets the saved level. An
  equal-weight continuation can reuse a live claim. Do not force a second queue entry.
- **Resolve fields separately.** For capacity use a queued edit or approval, then a plain queue
  value for this turn, then an exact role line, then applicable urgency, then configured role
  and machine fallback. For priority keep those first three, then explicitly selected urgency,
  then an armer's implied p5, then automatic urgency, then p10. This protects an implicit U5
  hold armer from unwittingly delaying the work it holds. Preserve explicit urgency provenance
  when inherited. An authored `%q(p=5)` fixes priority alone. An authored `%q(12,role=worker)`
  fixes worker capacity alone. Never change weight based on urgency.
- **Constrain overcommit.** For regular urgency use the queue's round-up and weight floor,
  capped at the live machine limit including a temporary override. For U0 allow the configured
  burst up to `ceil(1.5 × live limit)`, even on a reduced machine, and never lift that ceiling
  again for a heavier worker. Warn visibly about the exception. Raw queue settings retain their
  own semantics. Neither a configured role cap that always clamps U0 nor an authored integer
  that can silently exceed a temporary limit is an adequate representation for all six levels.
- **Carry intent through the existing paths.** Extend
  [typed launch parsing](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/agent_launch/typed_units.rs),
  prompt reconstruction, Python directive extraction and `agent_meta.json`. Use the same reach
  as role lines for
  [swarm expansion](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/agent/macro_swarm.py),
  [Bob task swarms](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/bead/work_sase_swarm.py#L390-L409),
  session attach, coder, monitor, gate, retry, restart, hijack restore, manual and auto
  approval, phase, lander, nested epic and recovery. Include the symbolic level and provenance
  in the saved launch specification and resume command. Do not turn an automatic U5 into an
  explicit U5 in transit. Update the YAML schema, directive reference, role and queue help, and
  `sase doctor` alongside the parser. Detect conflicts within one expanded unit. An unrelated
  launch starts fresh.

### Keep the two kinds of background dispatch separate

**The configuration change most likely to be missed** is removing `wait_runners: 0.5x` from the
`run_every` and `refresh_docs` routine entries on 32 when enabling this policy.
[Proposal scaffolding](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/axe/chop_proposal_models.py#L88-L98)
turns that fallback into an authored queue directive. Its 16-unit limit would win over U5's 20
and 24 in the evening and overnight. Migrate these two settings deliberately, audit the other
jobs in those groups, and leave explicit limits elsewhere intact. Diagnose a shadowed urgency
field in previews.

The
[split job](https://github.com/bbugyi200/bugyi-chops/blob/369e5331a93663c4e34b8dc49d6f1edf6a307f74/src/bugyi_chops/toobig_split.py#L491-L527)
already asks the
[jobs SDK](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/chops/sdk.py#L302-L309)
for the worker role.
[Documentation refresh](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/scripts/sase_chop_refresh_docs.py#L70-L87)
uses the same convention for default prompts. Attach automation origin at structured proposal
preparation and
[standing launch](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/axe/standing_launch.py),
including manual starts and recovered batches. Preserve `%if`, inhibition, previous-member
waits, daily limits and skip behavior. A worker from a standing run gets U5 even if a human
started that run.

A human Bob request also passes through a scheduled job. Classifying by parent process, job
name, or `origin=api` would misclassify it.
[Bob keeps the recipe opaque](https://github.com/bobs-org/bob-cli/blob/3d9c40b610c87f572ba3a6997dd4c1180ccecf0a/src/native/agents/requests.rs#L1-L15)
and
[chooses placement at capture](https://github.com/bobs-org/bob-cli/blob/3d9c40b610c87f572ba3a6997dd4c1180ccecf0a/src/native/agents/capacity/pick.rs).
[sase-bob uses SASE's two-pass analyzer](https://github.com/bobs-org/sase-bob/blob/84c89e1d73fbc02f69039ea144d76617975daee8/src/bob_sase/sase_block.py#L1-L18)
and
[submits the task by bead ID](https://github.com/bobs-org/sase-bob/blob/84c89e1d73fbc02f69039ea144d76617975daee8/src/bob_sase/sase_api.py#L3927-L3946).
Treat normal Bob work as interactive. For `#for`, distinguish
[a resolved standing target](https://github.com/bobs-org/sase-bob/blob/84c89e1d73fbc02f69039ea144d76617975daee8/src/bob_sase/for_bead.py)
from a generic `works_on` link. Validate the recipe in the shared analyzer on the owning machine
before claiming. Never mine the quoted task text for directives. No new Bob parser, vault
metadata, capacity endpoint or routing algorithm is needed. A machine with room for one planner
can still queue a U3 worker.

## Make the first poll after a change correct

**Adversarial example.** At 23:59 there are 28 units occupied on 32. A U2 and a U3 worker each
need four. Both wait because their limits are 28 and 24. At 00:00 both limits become 32. If U3
wakes first and refreshes only itself, it sees U2's stale 28, claims four, and strands the
higher-priority U2. Correct behavior is U3 seeing U2's **new** 32, yielding to p8 and staying
queued after U2 fills the machine. No amount of waking processes faster fixes a stale
comparison.

The existing
[claim loop](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/axe/run_agent_wait_slots.py#L169-L355)
looks up the candidate's role before taking the lock.
[Other waiters](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/core/runner_slots/_admission_capacity_records.py#L57-L143)
can be represented by values from their last markers. The
[Rust capacity record](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/runner_capacity/wire.rs#L34-L109)
has numeric fields and a role-cap flag. It needs sufficient data to re-resolve urgency. The fix
belongs before
[snapshot ordering](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/runner_capacity/snapshot.rs#L17-L95),
for **all records and the separate candidate**.

1. **Save intent separately.** Add a typed record such as
   `{level: 3, source: worker_default, assigned_role: worker, borrowed: false}`, plus the origin
   of each capacity and priority field. Preserve explicit edits, clears and typed values. Keep
   derived numbers, profile and policy revision in an explanation snapshot, separate from
   authored keys. A poll must never convert a preview into a permanent explicit number. Persist
   the actual verdict at claim for history. An old record without intent keeps its old behavior.
   Preserve the original source of a pinned priority equal to 10, too. Its number alone cannot
   distinguish it from a default.
2. **Resolve once per decision.** Compile the host catalog in Rust on config change outside the
   lock. Under
   [`runner_slots.lock`](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/core/runner_slots/_admission_lock.py#L1-L21),
   recheck the source revision and sample one time, override, live limit and active holds. Retry
   outside if the config changed. Project the same rules onto every relevant record, including
   unparked priority competitors. Resolve before sorting, fit, deference and queue-order checks.
   Send the deference settings even if the polling candidate's old priority was ≤10.
   [Today that choice depends on the caller](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/axe/run_agent_wait_slots.py#L320-L346).
   Preserve request timestamps. Respect
   [continuous eligibility](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/runner_capacity/waiters.rs#L285-L310)
   and reset its timer on loss of eligibility. At p20 and p30 the default conditional windows
   are at most 30 and 60 seconds. They apply only with a higher-priority unparked contender.
3. **Use the normal winner and claim.** Hold checks, cancellations, capacity validation, serial
   reuse, first-fitting priority/FIFO, and final ownership publication remain intact. A profile
   change never claims a slot itself. Re-evaluate at each actual claim because the occupied
   count may have changed. Share the projection with
   [claim growth](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/runner_capacity/growth.rs),
   [proc queue comparisons](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/agent/proc_capacity_admission.py),
   agent list, machine report and preview. Preserve the separate proc and grant rules. Keep
   shared logic in `sase-core` under `decisions:rust-core-required`. Update PyO3, Python wire
   readers, scan schema, fleet projections, version checks and the SASE core pin together. An
   unsupported reader must not silently downgrade U0 or strip holds.
4. **Serialize the change.** Follow the
   [temporary runner limit store](https://github.com/sase-org/sase-core/blob/b0090cb22b2755923c154d6d5a057840965c036b/crates/sase_core/src/runner_limit_override.rs)
   for versioning, atomic replacement, source and expiration. Use a separate host-local profile
   record and the same admission lock for switching and claiming. Respect lock order. A failed
   write leaves the previous choice intact. Revalidate a preview's revision before changing
   state. A corrupt override or one naming a deleted profile should yield a visible diagnostic
   and a return to a valid schedule. Invalid policy should refuse new affected launches and park
   unresolved level-bearing claims with an actionable reason until repaired. Never silently give
   those jobs full capacity.
5. **Wake without a scheduling service.** On manual change or Auto, bump the
   [existing slot token](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/core/runner_slots/_signal.py)
   once.
   [Backoff](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/axe/run_agent_wait_slot_poll.py#L11-L96)
   probes it approximately every two seconds but can otherwise sleep up to 20 seconds with the
   current base. Bound sleep by the nearest schedule or override expiry and return immediately
   on a changed revision even if it changed just before sleep. Recheck the wall clock after
   resume or clock changes. Recompute from the current instant if several boundaries passed. No
   cron action or bulk rewrite of `waiting.json` is needed. The token is a wake hint. The locked
   verdict is authoritative.
6. **Keep the UI live.** Include the profile revision and next boundary in
   [capacity revalidation](https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/ace/tui/actions/event_refresh/_auto_refresh_capacity_probe.py).
   Repaint on a time change even if occupancy stayed constant. Use the existing off-pump refresh
   machinery and cache the catalog. Keep reads out of row rendering. Preserve stale and unknown
   states. A profile switch should be visible on the next refresh even with no agents.

## What would convince me to enable it

I parsed the three proposed YAML blocks, merged each overlay into the shared map, and checked
all 36 combinations against the matrix. This was an independent calculation using Python and the
proposed schema. The code observations come from source inspection and the approved role design
with its linked research. I did not run live dispatch or benchmark throughput. The sampled SASE
revision was `d88eac3e81`, with core pin `3e1fb94a`. The inspected core tip `b0090cb2` had no
diff from the pin in `runner_capacity`. Recheck outstanding role work before coding.

| Check                                                        | Required result                                                                                                                                                                                                                                    |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Both overlays, all 36 profile × level × machine combinations | Match the table, including priority-only distinctions. A third unconfigured machine retains role behavior. Invalid names, blank descriptions, overlaps and missing cells fail clearly.                                                             |
| 16:59 → 17:00 on 32 with 24 used                             | A four-unit U3 moves from blocked to fitting. U4 still waits. A fixed limit of 24 still waits. An active hold still blocks. No TUI or scheduler is running.                                                                                        |
| Midnight race above, both polling orders                     | Only U2 gets the last four units. Repeat with a profile that reverses priorities, an equal-priority FIFO pair, and a higher-ranked worker too heavy to fit.                                                                                        |
| 06:00 contraction while over the new budget                  | Nothing running is killed. No new affected claim until it fits. Test manual set versus claim, Auto racing an edit, expired and corrupt state, restart, lost token and both DST transitions.                                                        |
| U0 worker, planner and temporary grant                       | First two get p1 and bounded burst. The grant uses its own rules. Check p0 ahead, over-burst refusal to admit, hold, cancellation and lowered limit.                                                                                               |
| Realistic launch paths                                       | Test direct worker, same-weight coder, heavier coder, nested epic, resumed command, role-line conflict, edited priority, monitor, job retry, Bob single and swarm, standing and ordinary `#for`. Check that quoted `%u:0` never launches anything. |
| Display parity                                               | Compare CLI JSON, projected waiters and TUI before and after a switch. Check completion edits, descriptions, narrow and colorless views, expired preview, remote host and no-profile state.                                                        |

## Recommended solution

Ship a symbolic `%u:N` on top of the completed role-queue contract, with one host policy
resolved for the whole queue in Rust. Give U0 bounded priority access, make U3 and U5 automatic
by origin, and use the two overlays above. Put a preview and Auto in the capacity inspector and
expose the same operation through `sase urgency`. Roll out the catalog and consumers before
enabling admission. Drain or relaunch old runner processes, migrate the two routine limits, and
enable one machine first.

Compare a week of similar hours and project weights before and after. Track time from becoming
runnable to starting for planners and U0–U2, U3 worker completions per hour alongside runtime
and retries, oldest U5 wait, over-limit time and morning backlog. Keep the policy if more work
finishes without worse interactive waits. If mornings get slower, end Sleeping earlier before
adding scheduler complexity. If U5 piles up, adjust its overnight ceiling first.
