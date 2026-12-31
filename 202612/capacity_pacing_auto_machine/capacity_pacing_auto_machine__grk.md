[bobs-org/bob-cli](https://github.com/bobs-org/bob-cli/blob/main/src/native/capture_complete/machines.rs) · 2026-12 · Public research edition

# Capacity pacing

**Reader question.** When capture should pick a machine for a SASE recipe, which published number should win, when should the name be written, and how does Backspace stay a manual choice?

**Recommendation.** Build capacity pacing as an explicit capture token, `%sase:auto`, resolved once at preview and commit to the eligible machine with the greatest published **free** units. Leave that token out of the saved fence. Write `sase @<name>`. Keep the capacity glance, the MACHINE menu order, and Return-on-an-empty-slot exactly as they are.

This is a good idea. It automates the comparison the glance was added for, and it is the reopen condition already written on that decision. It is a bad idea if "auto" means a background balancer, a percentage, or a second copy of SASE's accountant inside Bob.

## What to change in the brief

These are deliberate adjustments to the requested requirements. Everything else in the brief stands.

| Brief | Adjustment | Why |
| --- | --- | --- |
| Rank by available capacity **percentage** (`free / limit`). | Rank by **free units**, the headroom SASE already publishes. Use percentage only as a phrase in prose, never as the sort key. | Percentage prefers a small idle host over a large host with more absolute room. The number people already read on the menu is room, which is derived from free units. |
| "Should the queue count?" | Show `queued`. Do not add it to the score. | A queued agent adds **0** to occupied capacity until admission. A long queue can sit beside room for a default-weight agent (own limit, hold, or priority). Subtracting the count would hide a machine that can start the task now. |
| Select `@<machine>` into the block. | Resolve at preview and at commit. The draft keeps the word `auto` until submit. The fence never contains `auto`. | The draft has to stay editable for the Backspace rule. The saved note has to name a real owner, because an unknown name is owned by the default writer, which is the wrong failure. |
| Enable, and exclude one machine, in configuration. | Two keys, both defaulting so today's behavior is unchanged: `agents.capacity_pacing` (default off) and `agents.machines[].pace` (default true). | The exclusion has to live in the shared machine catalog every capture host reads. A flag only on the excluded computer's own disk does not stop the others from choosing it. |
| One new glossary term, "capacity pacing". | Put it in the bob-cli glossary. Do not add a second "pacing" term on the SASE side. | Usage pacing already means "borrow a larger model from spare weekly allowance" inside SASE. The new behavior is a capture policy. |

No other inputs belong in the first version. Disk pressure is not in the capacity contract. Subscription usage is a real machine-local signal, and it is the wrong one to fold in here: it is a set of provider windows, SASE already applies it when the agent starts, and Bob's only capacity reader is `GET /api/v1/capacity`. Revisit usage only if paced tasks keep landing on a host whose preferred model is exhausted.

## Why this is worth building

The glance decision already says what the number is for: one digit answers whether another agent fits, so a person can choose where the next task goes. Its third claim is that room informs and never decides: no client refuses a launch, reorders machines, or changes the default because one looks full. The same decision reopens "when Bob starts choosing the machine itself."

Capacity pacing is that reopen, scoped to one token a person typed. It does not retire the glance. The menu stays in config order, default first. An empty slot still offers the default writer on Return. Tasks that omit a machine still belong to `agents.writer`. A row with `pace: false` remains a normal manual choice.

A standing rebalancer that rewrites unclaimed fences overnight would fight that ownership model. The fence is the address. The claim stamps it. A task that sits all day keeps the machine the person saw at capture, and Backspace is how they disagree.

## Where the numbers come from

SASE publishes one file, `machine_capacity.json`, about every 15 seconds. The gateway serves it at `GET /api/v1/capacity`. Bob is the only client of that route. The payload Bob already trusts is schema 1: `state`, `used`, `limit`, `free`, `room`, `queued`, and a summary. Bob turns that into the words clients draw (`6 free`, `0 free`, `blocked`) and appends a live headline to each MACHINE menu row from the local cache. The menu read does not fetch, lock, or scan the vault.

`free` is `limit - occupied`. Occupied capacity is the sum of admitted claims. The runner-slot reference is explicit that a `QUEUED` row adds 0. `room` is how many default-weight agents fit in `free`, as a whole number. `queued` is a count of waiters, not their weight. A reading older than three minutes is stale, and clients then show no number.

That split is why the score is `free` and not a new formula:

- Two machines with room 1 can have free 1.7 and 1.2. The larger free can start a heavier default-sized agent. Sort by `free`.
- A host at 8 free of 32 (25%) can take more default agents than a host at 6 free of 8 (75%). Percentage picks the second. The glance's own "can I send one there?" question picks the first.
- A host at 8 free with 12 queued can still start a default-weight agent now, because those waiters are not charged. Ranking by queue length would send the task to a tighter machine for a reason the preview would have to apologize for.

Within one capture commit, after a machine is chosen, subtract 1.0 from its free before scoring the next item in that same commit. That is a reservation of one default agent, not a new capacity model. Without it, every item in a bulk draft sees one snapshot and lands on the same host. Separate commits seconds apart can still collide, until a dispatcher claims the work, which the glance decision already accepts as "usually within a minute." Do not add a cross-process lock for that.

Bob must not parse the recipe. The payload stays opaque, so the reservation assumes weight 1.0. A recipe that asks for more can still queue on the chosen machine. That is the same limit the glance already documents: a lighter agent may start where the digit says 0, and a heavier one may queue where it says 1.

## The rule

Eligible machines are configured rows with `pace` true (the default), a live reading, and a state other than `blocked`. `blocked`, `unknown`, stale, and unavailable rows are out. So is any row with `pace: false`.

Among the eligible rows, pick the greatest `free`. If two are within a tiny float tolerance, pick `agents.writer` when it is one of them. Otherwise keep config order.

If every eligible row has `free` at or below zero, still pick the greatest `free` (the least-over host) and say so in the preview: the task needs an owner, and the least-loaded full machine is the honest queue. Refuse only when the eligible set is empty. Refusal copy names the cause and tells the person to press Backspace and pick a machine. Submit writes nothing.

`auto` is a reserved slug. Config load rejects a machine whose `name` or `hosts` entry slugs to `auto`, whether or not pacing is on, so the word cannot become ambiguous later. A hand-written fence `sase @auto` is not the capture token. With pacing on, that fence gets a teaching error. With pacing off, `%sase:auto` gets a teaching error that names the switch, rather than the ordinary "unknown machine, try this near name" hint.

Pacing off leaves `%sa`, `%sas`, `%sase`, and the `%o:agent` lead exactly as they are today.

## What the person sees

Typing stays on the cache. The word in the draft is `auto` until submit, so the choice can change as readings refresh, and the preview is what makes that visible.

With `agents.capacity_pacing` on and at least two machines configured (the same bar as today's menu):

- `%sa`, `%sas`, and `%sase`, wherever they already expand, expand to an indented `%sase:auto ` with the caret after the trailing space. That includes the child-bullet form `- %sa`, which already becomes the recipe line.
- `%o:a` still expands to `%o:agent` and then inserts the recipe lead. The lead text becomes `\n  %sase:auto ` instead of `\n  %sase:`. Same-line notes still get no lead. The existing preview fact (`existing_sase_block: absent`) still gates the lead on an existing task.
- The first Backspace deletes `auto` and its space, leaves the caret after `:`, and opens the MACHINE menu. It does not re-expand. The next Backspace follows today's lead or recipe deletion.
- Return on the empty machine slot still selects the default writer. Auto is not a new default.

Both capture lanes have to agree: `capture-complete` (the menu and `auto_apply.lead`) and `capture-rewrite` (`expand_sase_directive`). A fix in only one of them will feel random depending on which client path typed the letters.

The peel wants one additive completion field, `lead.peel`, because today's lead undo removes the whole lead in one step. Clients that do not know the field keep that coarser undo: one Backspace drops the recipe line, and submit of a draft that still says `auto` is still resolved by Bob. The Mac app and the Obsidian capture panel should both learn the finer peel so the two capture surfaces match. They stay thin clients: Bob sends the replacement, the peel caret, and the continuation that opens `sase_machine`.

Preview is the beautiful part. `bob capture --dry-run` adds one object, authored by Bob, for example:

```json
{
  "capacity_pacing": {
    "machine": "south",
    "label": "second server",
    "free": 12,
    "room": 12,
    "queued": 2,
    "line": "south · 12 free · 2 queued"
  }
}
```

Clients draw `line` in that machine's configured color, one quiet row beside the recipe. They do not rank, fetch, or invent wording. When the commit will refuse, `line` is the refusal sentence and `machine` is absent. On submit, Bob resolves again from the same cache and writes the fence info `sase @south`. The payload starts after `auto` exactly as it starts after any other machine word, so `%sase:auto #plan` saves a block whose opener is `sase @south` and whose payload is `#plan`.

A worked score, using the published fields only:

| Machine | limit | free | free / limit | queued | pace | live | Result |
| --- | ---: | ---: | ---: | ---: | --- | --- | --- |
| north, the writer | 32 | 8 | 25% | 2 | yes | yes | second |
| south | 16 | 12 | 75% | 0 | yes | yes | chosen |
| laptop | 4 | 4 | 100% | 0 | no | yes | excluded |

Percentage and free agree on south here. They disagree as soon as the small host is the idle one: 6 free of 8 beats 8 free of 32 on percentage, and loses on free. The laptop is the case the exclusion flag exists for. It can be idle and still must not win. It stays on the menu for a hand pick.

## Glossary term

Land this in the bob-cli glossary. The first sentence says what it is. The last sentences say what it is not, including usage pacing, so the shared word does not merge the two policies.

```yaml
keyword: Capacity Pacing
aliases:
  - capacity pacing
  - auto machine
summary: >-
  `%sase:auto` pins a task to the eligible machine with the most free
  runner capacity.
origin: requested
scope: project
```

Capacity pacing is the capture policy for the token `%sase:auto`. At preview and at commit, Bob chooses one configured [[machine]] that is allowed to take automatic work and writes that name on the task's [[sase-block]] (`sase @south`). The draft keeps the word `auto` until submit. Backspace removes it and opens the MACHINE menu.

`agents.capacity_pacing` turns the policy on. It is off when absent, and then `%sa` and the `%o:agent` lead open the menu as before. A machine row with `pace: false` is never chosen for `auto`. It remains in the menu and can still be typed by hand. Tasks that name no machine still belong to `agents.writer`.

Bob ranks those rows by the free units SASE published for them. SASE remains the only accountant: Bob does not count agents, measure the queue, or read the recipe. The queue count is shown beside the choice. A queued agent adds nothing to occupied capacity until it is admitted, so the count does not move the rank. Ties prefer the default writer, then config order. A commit with no fresh eligible machine writes nothing and asks for a hand pick.

Not usage pacing, which is SASE's later choice to borrow a larger model from spare weekly allowance on the machine that already owns the task. Not the capacity glance, which shows room and does not pick a machine, reorder the menu, or change the default. Not a SASE `%dispatch` directive, which Bob recipes refuse.

## Decision the implementation should record

Add one bob-cli decision, `capacity-pacing-picks-a-machine`, and mark it as superseding only claim 3 of `capacity-glance-shows-room` for this token. The rest of that decision stays: the digit is room, an untrusted reading is not a number, and clients draw Bob's words.

The new claim should say:

1. Only an explicit `%sase:auto` chooses a machine from capacity. The glance, menu order, and empty-slot Return do not.
2. The rank is greatest live `free` among rows with `pace` true, skipping `blocked` and anything stale or unknown. Ties go to `agents.writer`, then config order.
3. `queued` is preview text. It is not a term in the rank.
4. The fence receives a configured name. The token `auto` is not an owner.
5. Preview and commit read the capacity cache. They do not fetch.

Reopen the decision when most paced recipes weigh more than one unit, when people keep overriding because of the queue, or when a machine with room routinely cannot run the preferred model.

Governing decisions the plan should cite: `capacity-glance-shows-room`, `bob-reads-capacity-from-the-gateway`, `machine-owns-agent-request`, `machine-is-known-by-its-row`, `capture-edits-sase-blocks`, `mac-capture-is-a-thin-client`, `capture-keystrokes-have-latency-budgets`, and SASE's `usage-pacing` so the plan does not mix the two. The keystroke budget is the machine-menu lane (Mac p95 at or under 50 ms). The added work is a max over the cache rows that menu already loads. Commit reads that file once per submit, which is not a keystroke lane, and still does not start a network fetch.

## What the workers touch

| Repository | Work |
| --- | --- |
| bob-cli | The two config keys, the reserved slug, completion, rewrite, dry-run line, commit resolution, docs, the glossary term, and the decision. |
| bob-plugins | Peel `auto` on Backspace and draw Bob's `line` in the machine color. |
| bob-mac-capture | The same peel and the same line. |
| dotfiles | After a released Bob understands both keys, turn `agents.capacity_pacing` on and set `pace: false` on the laptop row the task names. |
| sase, sase-core, sase-bob | No change. sase-bob already dispatches the machine Bob stamped on the fence. |

Unknown keys are ignored by an older Bob, so shipping the dotfiles before that release is safe and also a no-op. Do not treat the dotfiles edit as proof that pacing is on until the capture hosts are on the release that reads the keys.

Acceptance worth pinning in the plan:

- Pacing off: `%sa` and `%o:a` snapshots match today's expansions, including the child bullet and the same-line-note case that gets no lead.
- Pacing on: those expansions end in `%sase:auto `, and the first Backspace continuation is a `sase_machine` menu with the caret after `:`.
- Commit writes `sase @<winner>` and never `auto`. A second item in the same commit sees 1.0 less free on the winner.
- A `pace: false` row can be typed by hand and cannot win `auto`.
- Stale, blocked, and unknown rows cannot win. An empty eligible set fails the commit with nothing written.
- Menu order and the default Return row are unchanged.
- A machine slug `auto` fails config load.
- Docs and examples use synthetic machine names.

## Publication

This file is one research perspective. The canonical edition, when the linker publishes it, should add a row under [bobs-org/bob-cli](../public_repositories.md) in this directory, point the bob-cli capture or agents page at that row with a full GitHub URL, and keep this report's opening line and the link below. Current docs stay the authority for behavior that has shipped. The glance still does not choose a machine until this policy lands.

## Related reading

- [Bob reads capacity from the gateway](https://github.com/bobs-org/bob-cli/blob/main/docs/agents.md) and the MACHINE menu contract in the capture JSON reference. Those pages are the behavior this policy extends.
- [What holds capacity](https://github.com/sase-org/sase/blob/main/docs/reference/runner-slots.md) states that a queued agent adds nothing to occupied capacity.
- [Usage pacing](https://github.com/sase-org/sase/blob/main/docs/reference/providers/usage.md) is the other pacing policy: model choice on a machine that already has the task.
- [All topics](../public_repositories.md)
