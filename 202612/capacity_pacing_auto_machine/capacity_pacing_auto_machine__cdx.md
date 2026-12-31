[bob-cli](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture_language/sase_block.rs#L1109-L1209) · 2026-12 · Public research edition

# Capacity pacing for Bob Capture

**Build it as a choice made when Bob saves a task.** Let the user type a recipe right
away. Show which machine would get it now, keep Backspace as the way to choose by
hand, and save one ordinary machine name. The benefit is one fewer decision on a
routine capture. The risk is silently assigning a task to a machine that cannot take
it, then leaving it there.

I would change the proposed ranking in one important way. Prefer machines with room
for a default agent before comparing free percentages. For example, 0.75 free out of
2 beats 1 free out of 4 by percentage. Only the second can fit a default agent. Use
the queue to break ties and when every candidate would queue. A waiter count cannot
tell us how much capacity those waiters need.

## What it should feel like

Suppose the user types `Fix retries @work^retries %o:a`. Bob completes the tag and
adds the same indented recipe line it uses today. The caret is `▏` below. Each
example uses invented machine names.

```text
Fix retries @work^retries %o:agent
  %sase:auto ▏

Auto → Pine   3 of 4 free · 1 queued                ⌫ Choose machine
```

Typing `#plan` goes straight into the recipe. One Backspace **immediately after
expansion** instead leaves the draft below and opens the existing MACHINE picker.

```text
Fix retries @work^retries %o:agent
  %sase:▏

MACHINE
  Pine     default · 3 free                         p
  Oak      4 free                                   o
  Birch    manual only                              b
```

The rows keep their usual order, default selection and Return behavior. The first
row is still the configured default, even when Auto preferred someone else. `%sa`
alone takes the same route to the recipe, without adding `%o:agent`. Saving that
recipe alone stores an inert draft with a concrete owner. It does not ask for a run.

**Use the existing machine preview line.** Give `Auto` a neutral tint and put the
configured hue on the destination name or dot. Keep the name, numbers and action
legible without color. Align counts with tabular numerals. At narrow widths drop
the queue detail first, then the counts. Keep the machine name and shortcut. Use the
hint only while that Backspace gesture still works. A disclosure or tooltip can
explain “Pine has 75% free, Oak has 50%. Checked again when you save.” Avoid a
second dashboard, changing the manual default, or announcing every refresh. These
choices follow the accessibility principles of [redundant color
cues](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) and
[non-disruptive status updates](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html).

| State | Copy in the same space | Consequence |
| --- | --- | --- |
| Cached suggestion | `Auto → Pine · 3 of 4 free` | The draft still says `auto`. A manual selection pins a name. |
| No trustworthy cached sample | `Auto · checks when you save` | Allow typing and submitting. Never preview the default as a substitute. |
| All usable choices tight or full | `Auto → Oak · may queue · 1 waiting` | A busy fleet can still accept work. |
| No trustworthy choice at submit | `Can’t choose a machine. Retry or choose one.` | Keep text and caret. Offer a targeted edit back to the picker, preserving the recipe. |
| Success | `Saved for Oak` or `Recipe saved for Oak` | Use the actual result in the success summary and accessibility announcement. Never claim it started. |

The panel already [hides on success and retains a failed draft](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/docs/capture-panel.md#L570-L577).
If the winner changes after preview, report the saved name in the ordinary success
feedback and on the stored task. For example, if Pine wins when the user saves
`#plan`, Bob writes this child block under the task tagged `#agent` (indentation omitted).

````markdown
```sase @pine
#plan
```
````

If the destination matters more than available capacity, select it manually.

## Where the decision belongs

| Existing responsibility | Evidence and consequence |
| --- | --- |
| SASE measures runner capacity | The [publisher](https://github.com/sase-org/sase/blob/1ab73f4d58e4974644a8472745ca6f86dc587a5b/src/sase/axe/capacity_publisher.py#L21-L23) normally publishes every 15 seconds with a 30-second rescan interval. The [file projection](https://github.com/sase-org/sase/blob/1ab73f4d58e4974644a8472745ca6f86dc587a5b/src/sase/core/runner_slots/_capacity_file.py#L38-L77) carries effective `limit`, weighted `used` and `free`, whole default-agent `room`, state and `queued`. [Room already includes numerical tolerance](https://github.com/sase-org/sase/blob/1ab73f4d58e4974644a8472745ca6f86dc587a5b/src/sase/core/runner_slots/_capacity_view.py#L193-L201). |
| The gateway supplies age and counts | [sase-core](https://github.com/sase-org/sase-core/blob/363b4b9944dd5ec5cc0e0766de39ff9e0705660c/crates/sase_gateway/src/capacity.rs#L57-L94) checks the versioned file and calculates age on that machine's clock. A successful HTTP response can still contain an old reading. No new route or credentials are needed. |
| Bob knows machines and writes the task | [MachineRouting](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/agents/ownership.rs#L118-L157) maps aliases to one row, assigns unaddressed work to the writer and leaves an unknown name for one machine to refuse. The [capture writer](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture/batch.rs#L1052-L1098) already supports a machine-only change and keeps the existing payload for an empty named tail. |
| The Mac edits and presents | [Machine presentation](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/CaptureCore/SaseMachinePresentation.swift) already distinguishes a new destination from a retained one. [MachineCapacityStore](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/BobMacCapture/MachineCapacityStore.swift#L119-L164) warms Bob's cache outside typing. The Capture panel is the native app. The Obsidian Task Card is a separate explicit picker. |
| sase-bob dispatches an owned request | [Intake partitions owned and foreign tasks](https://github.com/bobs-org/sase-bob/blob/4d28a4508859daf8119e5403176e53d637581d9d/src/bob_sase/intake.py#L467-L506). [Scan refuses unknown owners](https://github.com/bobs-org/sase-bob/blob/4d28a4508859daf8119e5403176e53d637581d9d/src/bob_sase/scan.py#L344-L365). A [machine-only fence](https://github.com/bobs-org/sase-bob/blob/4d28a4508859daf8119e5403176e53d637581d9d/src/bob_sase/models.py#L1503-L1522) runs like plain `#agent` on that machine. [The tick and shorter sync lane](https://github.com/bobs-org/sase-bob/blob/4d28a4508859daf8119e5403176e53d637581d9d/src/bob_sase/default_config.yml#L115-L170) operate after capture. |

This makes **Bob's Rust capture planner** the right place to choose. Two dispatchers
reading `sase @auto` from synced notes could choose different owners from different
samples. With existing software the unknown name can instead be refused. Resolving
in Swift would omit CLI and bulk capture. Choosing at expansion would freeze an
estimate while someone writes a long prompt or stashes it overnight. A central
dispatcher with leases could make stronger promises at a much higher cost.

A useful design precedent is the separation of filtering, scoring and reserving in
the [Kubernetes scheduling framework](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/).
Use the first two here. **Only SASE grants a slot.** Leave admission, project checks,
exposure checks, holds, swarms, gates, and model selection where they are. In
particular, [usage pacing](https://github.com/sase-org/sase/blob/1ab73f4d58e4974644a8472745ca6f86dc587a5b/docs/reference/config/llm-provider-behavior.md#L139-L147)
spends a provider allowance when selecting a model. Capacity pacing picks a host.

## What I verified

I used a temporary empty directory, private test configuration and isolated state
with the installed `bob 0.10.0+391.g896af0d` reporting grammar 68. This build is an
ancestor of the inspected Bob revision. I exercised parse, completion and rewrite,
then used a fake `BOB_AGENTS_CURL` with a fixed `BOB_NOW`. No real gateway requests,
vault changes or launches were involved.

- With two rows, `Fix @work^id %sa` replaced bytes `[13,16)` with `\n  %sase:` and
  placed the caret at byte 22. `%o:a` returned `%o:agent`, overtype `gent` and a
  **separate** insertion. On `@work+id` that insertion required proof of an absent
  stored block. The direct `%sa` rewrite had no such requirement.
- `%sase:auto #plan` gave `unknown_sase_machine` with two ordinary rows, became
  plain payload `auto #plan` without machine configuration, and matched a real
  row with `hosts: [auto]`. A space before `auto` kept it in the payload. With a
  machine called `ash`, completion at `%sase:a` proposed `ash ` immediately.
- The fake Pine reported 3/4 free at age five seconds. Five seconds later a forced
  refresh failed for Pine and succeeded for Oak (4/8 free). Bob still reported
  Pine as `live`, and the manual picker still said `3 free`. Its cache entry had
  `last_error = unreachable`. At age 180 seconds it became stale. Ranking only
  the public display rows would pick the very machine that just stopped responding.

The last behavior is intentional for a glance. See [cache merging](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/agents/capacity/mod.rs#L117-L160)
and [the display contract](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/docs/agents.md#capacity-cache). A router needs the
latest fetch outcome as well as the last good sample.

## A routing rule a person can predict

**1. Filter before ranking.** Only include canonical rows explicitly open to Auto
with a valid gateway, a successful latest fetch, a trustworthy `as_of` and usable
numbers. Start with **under 60 seconds** of sample age measured on Bob's clock. This
is a proposed limit, four nominal publishes, more conservative than the three-minute
display window. Never accept a future timestamp, a changed endpoint, missing or
nonfinite capacity, a nonpositive limit, or inconsistent room and verdict. Accept
`ok` for room, `tight` and `full` for waiting. Leave `over`, `blocked` and `unknown`
out, even if their last known counts look attractive. A machine set below one default
unit cannot fit the assumed job at that limit. Exclude it from automatic placement.

A working gateway cannot prove the dispatcher is enabled, the project is installed,
or a particular swarm can run. Opt in only interchangeable destinations, with the
bridge and relevant projects enabled. Keep the explicit path for specialized work.
A machine that goes down **after** the save keeps its request. Do not fail it over
automatically. That would require a transfer protocol for already observed work.

**2. Compare machines that can fit one default agent.** Take the highest unrounded
`free / limit` among those with `room ≥ 1`. On a tie pick fewer queued agents, then
the first eligible row in config order. Never use the displayed gauge, a rounded
percent or the whole `room` digit as the percentage. [The gauge](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/agents/capacity/model.rs#L514-L529)
rounds and gives even tiny fractions a minimum visible fill.

**3. If none fits but some are trustworthy**, choose the shortest queue, then the
largest remaining fraction, then config order. Warn that the task may queue. If the
eligible set is empty after a bounded refresh, refuse the whole save with a reason
and a manual choice. In particular, never use the writer as an automatic fallback.
A user can still name it explicitly.

**4. Spread a batch.** Use one immutable snapshot. Walk the items in draft order,
charging one *estimated* default unit for each earlier request this batch arms on
a known destination, including concrete choices. A recipe saved without arming a
request costs zero. With `n` earlier such requests for a row, rank using

```text
fits       = room > n
fraction   = max(0, free - n) / limit
waiting    = queued + max(0, n - room)
```

Use the supplied `room` and a checked or saturating count. The extra waiting count
only covers this batch's overflow. A pair of empty machines with limits 2 and 8 in
that order gets `ABBBBABBBB` for ten identical armed items. Ten independent reads
of the same unchanged tie would all choose A. Reset the counters on a planning
replay, reuse the snapshot, and discard both at invocation end. This cannot spread
two simultaneous saves from different panels. Measure that problem before adding a
ledger that would need expiry, cancellation, deduplication and reconciliation with
SASE's later counts.

### How much should a queue matter?

The [SASE file](https://github.com/sase-org/sase/blob/1ab73f4d58e4974644a8472745ca6f86dc587a5b/src/sase/core/runner_slots/_capacity_file.py#L65-L77) publishes
the length of a list. [The underlying waiters](https://github.com/sase-org/sase-core/blob/363b4b9944dd5ec5cc0e0766de39ff9e0705660c/crates/sase_core/src/runner_capacity/waiters.rs#L44-L141)
have weights, priorities, individual admission limits and blockers. Some are parked.
Two queued agents could be light, blocked, or heavier than the entire remaining
budget. Bob also cannot see all tagged tasks awaiting uptake in that number. So
subtracting one slot **per observed waiter** invents a cost. The estimate above
is limited to new work assigned together and invisible in that snapshot.

I enumerated all pairs of synthetic machines A and B with limits 2 and 8, free
capacity from zero through each limit in quarter units and queue lengths 0 through 4.
That is `9 × 33 × 5 × 5 = 7,425` pairs. Exactly 7,025 had at least one fit. I used
exact fractions, `room = floor(free)` for these fixtures and broke equal scores by
fewer waiters then A. The grid weights each case equally. It says nothing about
real fleet frequencies or actual latency.

| Rule | Picks a non-fitting host despite a fit, out of 7,025 |
| --- | ---: |
| Highest `free / limit` | 345 |
| Highest `(free − queued) / limit` | 505 |
| Fit first, then highest `free / limit` | 0 by construction |

The test measures one failure only. A 51% free machine with many waiters can still
beat a 50% free idle machine under this rule. There is no evidence here that it
will start sooner. If these cases dominate actual delays, ask SASE for a
default-agent admission estimate or eligible weighted demand before tuning a
penalty. Likewise, [Envoy's least-request strategy](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers#weighted-least-request)
uses active requests. Its load signal is different from this queue of heterogeneous
waiters. Randomly sampling a small fleet would also obscure why a visible winner
was skipped.

## Requirements I would adjust

### Use an opt-in machine pool

Proposed additions to Bob's shared `agents` configuration, shown with synthetic
rows. The actual source is the chezmoi-managed `home/dot_config/bob/config.yml`.
Edit the existing rows in place during implementation.

```yaml
agents:
  capacity_pacing:
    enabled: true
  writer: pine
  machines:
    - name: pine
      label: Pine
      color: blue
      gateway_url: https://pine.invalid
      allow_auto: true
    - name: oak
      label: Oak
      color: orange
      gateway_url: https://oak.invalid
      allow_auto: true
    - name: birch
      label: Birch
      color: green
      gateway_url: https://birch.invalid
      allow_auto: false
```

- **Change from an exclusion list.** Both switches default to false. Mark the
  intended servers true and the existing laptop row explicitly false. A newly
  registered machine stays manual until reviewed. No hostname list to synchronize,
  and no alias, tie, stale cache, batch or fallback can re-admit an excluded row.
  The laptop can still originate captures, show capacity, receive a deliberate pin
  and run its own dispatch loop. No per-host SASE capacity edits are required.
- Extend [Bob's `agents` loader](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/config/agents.rs#L165-L266) and the
  fast block reader consistently. Validate booleans strictly. Require a configured
  writer and at least one opted-in row with a usable URL for Auto. Invalid pacing
  settings must explain the problem without disabling unrelated manual operations.
  Use the normal multi-machine shortcut behavior only with at least two **total**
  rows, so Backspace has a real menu. One permitted row among many works. With a
  single configured row, keep today's shortcut and accept deliberate `%sase:auto`
  if enabled. This is a small exception to “iff enabled.”
- The global switch governs syntax and shortcut proposals. When off, preserve
  today's shortcuts, explicit names, aliases, default and capacity display. Refuse
  a restored or pasted `%sase:auto` as disabled unless `auto` is already a real
  manual name or alias. Forbid enabling Auto on such a collision, case-insensitively.
  Reserve the glued token even with an unset machine list so an old draft cannot
  silently launch as text. That changes one legacy no-config interpretation. Teach
  `%sase: auto …` for literal prose. Document the migration and follow the project's
  breaking-change convention if shipping that change.

### Keep the shortcut reversible

The two input paths need separate tests. [Bob's shared expansion proof](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture_language/sase_expand.rs#L365-L435)
requires a still-empty marker with exactly `Need::SasePayload`. A machine-only
recipe is complete, so replacing a string constant would break the proof.
[The tag lead](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture_complete/machines.rs#L366-L421) uses this same
proof, then supplies its own offsets, hint and conditional requirement.
[Swift's direct rewrite validator](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/CaptureCore/SaseDirectiveExpansion.swift#L59-L128)
and [tag lead validator](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/CaptureCore/CaptureTypeExpansion.swift#L247-L309)
both restrict the accepted bytes. An old client can discard the new shape.

**Proposed protocol.** Keep the validated colon edit on both paths. Attach an
optional Bob-authored `auto_choice` edit to the rewrite response and to
`auto_apply.lead`, computed against the result of that edit. Send it only under
valid enabled policy at a proven site. Bob supplies insertion, caret, hint, and
the inverse edit. Reparse the combined draft, confirming identical item boundaries,
one Auto selector, empty payload, no unrelated need or new error. Advance the
capture grammar from the inspected 68 to the next free revision. Keep JSON
schema 1 additive. Rewrite currently [has its own response shape](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/CaptureCore/CaptureModels.swift#L4169-L4194),
so gate that path by the validated optional field, independently of parse version.
Older clients ignore the extension and still receive the manual edit. New clients
with older Bob get no proposal.

For the tested `Fix @work^id %sa`, offsets in UTF-8 bytes would be

```text
colon edit     replace [13,16) with "\n  %sase:"      caret 22
auto_choice    insert "auto " at 22                   caret 27
Backspace      delete [22,27)                         caret 22
```

When a separator already exists, insert and remove only `auto` and move across
that original space on expansion. On peel leave the space **after** the caret.
Combine the forward changes into one native edit per shortcut or lead, without
flashing a menu between them. Keep tag and lead as distinct Undo steps.

- Bind the inverse to the exact draft bytes, collapsed caret, item, generation
  and client. First Backspace consumes that one gesture, cancels stale completion,
  suppresses immediate re-expansion and explicitly requests `sase_machine`. A
  second untouched Backspace follows today's path, restoring the original `%sa`
  or bullet, or keeping `%o:agent` by removing its lead. Preserve native Undo,
  Escape, CRLF, Unicode offsets and following lines. Typing recipe text, moving,
  selecting, paste, IME composition, stash restore and undo must never arm a
  fresh destructive Backspace.
- Preserve `gent` overtype and one separator. Continuing a literal `%sa` with
  `se:` should yield the explicit colon and picker, `se!` the clear operation.
  Prevent an auto-applied machine prefix from swallowing a typed `auto`. While
  enabled, defer automatic acceptance on `a`, `au` and `aut` when they compete
  with the keyword. Keep the physical rows selectable, allow explicit acceptance,
  and reflect any lost one-key shortcut in the hints. No fake machine row.
- In [the panel model](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/BobMacCapture/CapturePanelModel.swift#L7183-L7250),
  branch before waiting for the MACHINE menu. Do not submit a Return queued while
  the expansion was unresolved. A fresh Return after settling behaves like a
  named machine. Backspace needs precedence over both [whole-lead removal](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/BobMacCapture/CapturePanelModel.swift#L7285-L7323)
  and [direct restoration](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/CaptureCore/SaseDirectiveExpansion.swift#L177-L187).
- **Protect existing targets.** Preserve the tag lead's absent-block requirement.
  On `%sa` for an existing target use Auto only with settled same-target proof
  of absence. Otherwise retain the manual edit and the existing preload affordance.
  Do not delay editing for a vault read. At save recheck the preimage. For the
  first release refuse Auto that would retarget a stored block or an already
  armed request. Explain how to keep the recipe or name a machine deliberately.
  Ordinary named edits still use the existing preservation rules.

## Implementation boundaries

**Parse intent without reading capacity.** In [`SaseBlockSet` and
`resolve_set_machine`](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture_language/sase_block.rs#L166-L195),
distinguish `Unspecified | Named(row) | Auto`. Match the entire glued token
case-insensitively, adjust the machine range and payload start just as for a name,
and accept a machine-only Auto in strict and editor modes. Keep `%sase: auto`
literal and diagnose `%sase:auto#plan` with an insert-space fix. Keep protected
text, escaped markers and payload bytes opaque. Update marker source maps, the
[editor spans](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture_parse.rs#L3025-L3046), and the [agent task
shape comparison](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture/agent_needs.rs#L244-L258) so Auto survives a
home or block-ID repair and a split without becoming an unaddressed task.

**Small syntax extension.** Accept `sase @auto` only as an unresolved selector in
a **capture draft’s** child fence. [Shift-Return promotion](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/CaptureCore/SasePreload.swift#L163-L194)
carries the machine into the fence, so omitting this case can lose intent or force
an early pin. Preserve Auto through promotion and multiline editing. Never copy it over a stored
recipe during preload.
The ordinary vault reader must never perform selection. A hand-written vault
`@auto` remains an unknown machine under normal configuration.

**Resolve in the existing batch planner.** Use the [parsed items](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture/plan.rs#L485-L563)
before [`requested_machine` and item planning](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture/plan.rs#L1382-L1417).
Keep the original parsed intent for reparses and identity checks. Pass a resolved
copy to both new and existing task writers. Make the write boundary accept only a
concrete name or an explicitly unaddressed intent. Auto can never lower to null.
The [outer capture scope](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture/mod.rs#L492-L501) spans
[planning probes and replays](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture/pull_in.rs#L8-L45). Cache the
immutable observation there, lazily and only for batches containing Auto.

| Phase | Work and safeguards |
| --- | --- |
| Parse, rewrite, complete, split | Config and draft only for the new behavior. Keep manual completion's existing lock-free capacity decoration. Zero new subprocesses or network. |
| Settled preview | One lock-free cache read. Per item return an optional `capacity_pacing` object with mode, suggested canonical name, label, hue, reason, sample time, expiry and Bob-authored copy. If cold, return a pending preview with no invented owner or final fence. Keep routing and ID prompts usable. Trigger one fresh preview after the app's already-running refresh settles, guarded by draft generation. |
| Submit | Reload policy and check endpoint identity. Reuse a covering cache generation younger than 20 seconds with eligible readings. Otherwise refresh once via the existing capacity service. Check the outcome again. Resolve all Auto items before writes. |
| Commit | Recheck policy identity and sample expiry before the guarded write. A conflicting config, changed note or expired choice stops the batch for retry. Use the existing [preimage checks](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/capture/commit.rs#L60-L99) and signed-agent prohibition. Return the concrete `machine` plus the final explanation. |
| After save | Only `sase @pine` or another ordinary opener reaches storage. Preserve payload bytes, revision calculation, request ownership and `dispatch_host`. Reopening or retrying dispatch never rerolls an existing owner. |

Refactor [`collect_capacity_in`](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/agents/capacity/mod.rs#L40-L115)
to expose its raw result internally before display projection, including an
in-memory result when the cache cannot be written. Respect [name and URL
matching](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/agents/capacity/cache.rs), the existing single-flight lock
and [parallel two-second fetch timeout](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/src/native/agents/capacity/fetch.rs).
On a lock timeout, use only a qualifying fresh generation. Keep the whole-fleet
cache intact. A partial refresh must never stamp other rows fresh. For a first
release I would reuse the full fetch and explicitly test the cost of an offline
manual-only host. It can still be polled for the display. The three-second lock
wait and a slow fetch can hurt cold submission, so show “Checking machines…”
only on an actual wait and coalesce duplicate Return. If that delay is common,
give a subset refresh per-row timestamps before optimizing away those calls.

Keep optional preview data separate from the final owner, and teach the
[existing preview line](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Sources/CaptureCore/SaseMachinePresentation.swift#L62-L100)
to prefer the tentative copy. Never read a name back from text painted in the UI.
If the winner changes before save, use the new choice. If a client loses the
acknowledgment after save, inspect the saved task before any retry. The [AWS retry guidance](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
explains why identical text can also represent a new request.

## Glossary copy

> **Capacity pacing** is Bob's way of choosing an agent machine when you save
> `%sase:auto`. It favors a machine with room for one more default agent, then
> the largest share of capacity free. A shorter queue breaks a tie or guides the
> choice when every machine is busy. Bob writes the winner into the task's SASE
> block. Press Backspace just after expansion to choose a machine yourself.
> Only `#agent` requests a run. SASE still decides when it can start.

Place the entry at `glossary:capacity-pacing` in Bob, beside Agent Machine and
SASE Block, with links to `[[machine]]`, `[[capture]]` and `[[sase-block]]`.
Keep one authoritative definition.
The related policy change deserves its own decision. Bob's
`decisions:capacity-glance-shows-room` expressly reopens when Bob starts choosing.
Make explicit Auto the sole exception to the rule that room only informs. Preserve that rule
for every manual surface, `decisions:capacity-stays-out-of-the-footer`, the one
reader in `decisions:bob-reads-capacity-from-the-gateway`, and the ownership
rules in `decisions:machine-owns-agent-request` and `decisions:machine-is-known-by-its-row`.
Record each proposed memory change separately for review.

## What would convince me to enable it

1. **Policy tests.** Fix the clock and use fake fetches. Exercise stale and future
   samples, exactly 20 and 60 seconds, the 180-second display boundary, failed
   latest fetch with retained good data, invalid or changed endpoints, bad schema,
   no writer, one machine, aliases, all excluded, an excluded writer, all full,
   over-limit, and tied machines. Assert no excluded row can ever win. Include a
   batch replan, mixed explicit and inert items, and failure of one item leaving
   zero writes.
2. **Editor parity.** Extend [Bob's recipe tests](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/tests/cli/capture/sase_blocks.rs)
   and [shortcut tests](https://github.com/bobs-org/bob-cli/blob/5155b95a10aaab48b58fc57600885e90ee40c6d5/tests/cli/capture/sase_shortcut.rs). Replay identical
   JSON in [Mac machine tests](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Tests/BobMacCaptureTests/SaseMachineHostedTests.swift)
   and [shortcut tests](https://github.com/bobs-org/bob-mac-capture/blob/15ec1918795e8054cfda83b79dea040e385d21e5/Tests/BobMacCaptureTests/SaseShortcutHostedTests.swift).
   Cover off/on, both client-version directions, one reused space, child bullets,
   multiple items, selection and IME, rapid typing, held Return, full spelling,
   late replies, Backspace twice, undo, stored block races and promotion. Include
   a screen-reader pass and a narrow panel in both appearances.
3. **One owner end to end.** Compare automatic and named captures selecting the
   same host in isolated fixtures. Assert equal saved bytes, identical recipe
   revision and owner fields, and no unexpanded selector in the opener. Feed
   both hosts' request views through [sase-bob's two-machine tests](https://github.com/bobs-org/sase-bob/blob/4d28a4508859daf8119e5403176e53d637581d9d/tests/test_machine_routing.py).
   Only one may claim. Change capacity, repeat intake, and confirm ownership is
   unchanged. No new requests schema, gateway contract or SASE binding should
   be necessary.
4. **Responsiveness and benefit.** Follow `decisions:mac-capture-is-a-thin-client`
   and `decisions:capture-keystrokes-have-latency-budgets`. Compare before and
   after with `scripts/dev/bench_capture` and `Scripts/capture-perf-report`.
   Keep Mac p95 menu input within 50 ms and settled preview within 150 ms.
   Block a budget miss or regression over 20% pending a new decision. Verify
   portable Swift and hosted macOS CI. Measure cold submit separately. Track
   manual overrides, no-choice errors, queue warnings and host changes after
   preview using aggregate counts. [The bridge's seven-day start times](https://github.com/bobs-org/sase-bob/blob/4d28a4508859daf8119e5403176e53d637581d9d/src/bob_sase/start_times.py#L1-L90)
   cover arrival through admission for qualifying launches. They omit time before
   sync and after admission, so they cannot prove capture-to-start improvement
   alone.

Ship Bob's contract and docs first with pacing off, then the Mac client, then
enable it in shared configuration after verifying each destination's dispatch
readiness. Roll back with the single enable switch. Existing saved tasks keep
their owners. None of the proposed behavior has been deployed or timed here.

## Recommended solution

**Ship opt-in, capture-time routing with one-key manual override.** Prefer a
default-agent fit, maximize free percentage among fits, and use queue length as
a tie-breaker or a guide when saturated. Show a cached suggestion, check it at
save, and persist one named machine. Keep the laptop manual-only. If no machine
can be trusted, preserve the draft and make choosing by hand immediate. Defer a
distributed scheduler until measured waiting times justify it.

[Why the bridge claims a task before launching](../bob_sase_agent_loop/bob_sase_agent_loop_public_design.md) · [All topics](../public_repositories.md)
