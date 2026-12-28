[sase-bob](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/intake.py#L636-L681) · 2026-12 · Public research edition

# One Obsidian task, several agent runs

**Build it. Keep one editable recipe and give finished runs a history.** The useful moment is halfway through a task. A research swarm comes back with a good answer, I want its report beside the task, and now I need a different agent to implement the conclusion. Accept would close the task. Request changes would imply the research needs revision. Drop sounds like I am throwing the answer away. Give that third action a positive name, **Log & detach**, and keep its `d` shortcut.

The expensive part is proving the old run has ended and identifying its successor after the link disappears. The editor already understands the difference between a live recipe and a historical one. The dispatcher currently treats a missing link as a reason to refuse another run.

## What I would change in the brief

| Decision | Reason |
| --- | --- |
| Allow any number of historical SASE blocks. Keep the one-direct-block invariant. | Two active candidates make edits, ownership, approval and launch ambiguous. A swarm is one assignment even when many workers run inside it. |
| Make `d` on a return mean **Log & detach**. On a failed run with unfinished work, say **Cancel remaining work & log**. | A successful result deserves to keep its outcome. Cancel only an open Bob run bead. Never change a completed resolution to make the UI agree. |
| Separate detach from asking again. Keep Task Card `a`, then `e` for an unarmed draft or Enter to arm. | Reusing `d` to mean *create* on another screen invites a repeat key to start work. Offer **Use last recipe** explicitly. No tag on detach, no automatic successor. |
| Keep ordinary running work ineligible. Allow cleanup of confirmed failures and externally canceled runs, even if the note already says `dropped`. | A failed owner can leave children. Losing contact with an owner does not prove failure. |
| Snapshot small, stable facts in Markdown. Project the presentation, counts and optional refreshed link status. | History should still answer “what happened and how do I check it?” offline, with the plugin disabled or after a damaged note. |

Scope this to **open, anchored, dispatch-owned tasks**. Keep manual bindings without a Bob bead readable. Don't invent a bead or stop a process by display name. A returned task can remain open indefinitely. A fresh request still has to qualify at dispatch.

## What the interaction should feel like

Keep the agent card in place until it can say what happened. Use its current typography and controls, with action text that describes the effect on the task.

```text
Compare export formats                          Research · 12m
Done   CSV keeps the dates. JSON preserves time zones.
Check  Open the two fixtures in the report.

[Report ↗]  [Example ↗]                        2 items of evidence

↵ Accept & close     r Request changes     d Log & detach
                                            Keeps this task open
```

For an ordinary settled return, one press is enough. Retain the card's focus while saving. If the owner still needs to check the run, show **Finishing previous run…** with a dismiss action. Dismissing the card leaves the saved action in progress. After confirmation, restore focus to the same task, announce **Logged · task still open**, and offer **New recipe** and **Use last recipe**. If the user already left, update in place without reopening a modal or advancing the walk. Never carry a queued Enter, selected model or approval across that transition.

When cancellation is possible, show a compact second step *before* recording permission. For example, **Cancel demo-k7 and its unfinished child work? The task stays open.** Offer **Cancel run & log** and **Keep run**. Focus the safe choice. Show any known affected epic and pending launches. A change in scope needs fresh confirmation. An unavailable owner gets **Waiting for the dispatch machine** with retry details. Never display success on a subprocess exit alone.

On the task, the folded log takes one line. Reuse the existing folding affordance and count. Unfold once to scan results, then unfold one row to inspect or reuse. This is a schematic of the display, using synthetic data.

```text
[/] Compare export formats                                  ^exports
    ▸  AGENT LOG · 2
```

```text
    ▾  AGENT LOG · 2
       ▸ 14:25   Failed    Export timed out before writing a file
       ▾ 13:08   Done      CSV keeps the dates. JSON preserves time zones.
                  Check    Open the two fixtures in the report.
                  Evidence Report ↗   Example ↗
                  Research · 12m · demo-k6 ↗               Use recipe
                  ▸ Recipe
```

- Show the date for older days and the full timestamp in source and accessible text. Trim to one line only in the compact display. Wrap full text on expansion and let actions wrap before the summary on a narrow screen. Use tabular times and sentence case for outcomes.
- Reuse the archive-label style, a single monochrome history glyph and faint timeline ticks. Use ordinary text contrast for the answer. Reserve amber for thin evidence or missed edits and red for failures, always with words. No live chip, polling indicator, or row of model badges on history. No overlay over the caret.
- Respect the user's folds. Default the new log closed in plugin presentation, preserve expansion by request ID across refresh and reveal source for editing. Use native list folding where available. For a custom disclosure, support keyboard focus, Enter/Space, `aria-expanded` and announced counts. [Obsidian folding](https://help.obsidian.md/folding) and the [WAI disclosure pattern](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) describe these mechanics. Native folding can be disabled.
- **Use recipe** copies into the existing composer. Preserve multiline input as written and recheck the machine, project, visibility, model and any confirmation-sensitive content. Ask before replacing an existing draft. Never execute anything out of history. If the task has an edited draft, make **Continue draft** primary.

The existing [Task Card run panel](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-navigation-hotkeys/src/319j-task-card-agent-runs.js#L157-L231) already has `n` Run again and `e` Edit recipe. Its [edit and launch planners](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-navigation-hotkeys/src/319h-task-card-agent-session.js#L253-L270) distinguish saving without a tag from arming. Keep `n` as a shortcut to the composer. When linked, disclose the log step and route it through the same settlement check before committing a fresh run. No unattended launch after a delayed detach. Preserve `r` for explicit feedback, its automatic redo and its distinct chain. Never silently reinterpret `r` as Drop.

## Store something worth reading

This example uses tabs for structural indentation and synthetic evidence URLs. The direct recipe has gone. The block ID, checkbox, prose and other tags stay in place.

````markdown
- [/] #task Compare export formats ^exports
	- Keep the reader's local offset.
	- 🤖 **AGENT LOG**
		- *2026-12-28 13:08* — **Done** · CSV keeps the dates. JSON preserves time zones.
			- Check — Open the two fixtures in the report.
			- Evidence — [Report](https://example.org/report) · [Example](https://example.org/example)
			- Research · 12m · [[agents/2026/demo-k6|demo-k6]]
			```sase @east
			Compare both export formats with the same sample.
			```
````

The links illustrate layout only. Real evidence must pass the configured resolver and host policy. In this shape the single typed note link inside the entry identifies the record. Resolve it to the note's full `request` UUID and canonical Bob bead. Keep a matching, versioned archive receipt on that note, including the original run identity and recipe revision. No UUID on the visible task, new task-local block ID, or generated history count in source. A missing note leaves the snapshot readable and requires identity repair before reuse as dispatch proof. The entry and note together identify a particular run even when two rows have identical text and timestamps.

| What to save | Presentation and source |
| --- | --- |
| Result | One line from the original return, including `done`, `partial` or `declined`. For failure or cancellation, show the specific safe reason and “No return” when absent. Never replace a failure with the later cleanup label. |
| How to check it | Keep the whole `verify` line. This often saves more navigation than knowing the model. |
| Evidence | Retain every returned item in order, with its verified destination and readable label. Include a distinct final report when available. Show one report shortcut and a count in compact views. Keep unresolved refs as text, distinguish “not found”, explicit waiver and unreported evidence. Never fabricate a URL. |
| Run | One link to the actual agent note, mode or workflow, duration when supported by launch/end times, and the write minute. For a swarm show one collective result and the verified final report. |
| Exceptions | Show only useful differences, such as “2 edits missed”, “1 commit landed before cancellation”, host failure despite claimed success, or “named bead still open”. Clearly distinguish host facts from the agent's account. |
| Recipe | Preserve the exact submitted payload, including significant spaces and blank lines, and original machine selection. For a plain dispatch say “Default · no block”. For a canceled prelaunch request say “Never launched” if provenance supports that. |

Keep worker rosters, individual model/cost data, per-step progress, full timelines, private notes, raw prompts and logs on the agent note or in SASE. A repeated five-page payload really does cost five pages on disk. Folding reduces reading cost only. Test large tasks and avoid copying evidence files. A projection-only design loses the answer when the linked note is missing. An [Obsidian embed](https://help.obsidian.md/embeds) also tracks later edits. A full clone duplicates mutable details and can expose private notes. A bounded snapshot plus the requested full recipe and evidence list gives the best trade.

Use Bob's parsed [agent note facts](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/docs/agents.md#L89-L140) and [evidence model](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/note.rs#L68-L118), never scraped callout text or the frontmatter count. Reuse the [inert text boundary](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/note.rs#L1-L26) exactly once. Preserve checked link suffixes per [host resolution](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/evidence_links.py#L1-L19) and Bob's [allowlist and relink contract](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/docs/agents.md#L358-L371). Later corrections can be offered as “Updated in agent note” with an explicit refresh. Do not mutate the recorded answer silently.

## Where the existing workflow breaks

**1. Drop only writes the note.** The [card's action matrix](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-ledger-tools/src/142n-agent-card-model.js#L38-L55) includes queued, held and needs-you states, and omits already-dropped runs. [The action invokes Bob with an expected state](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-ledger-tools/src/271l-plugin-agent-card.js#L61-L68). [Bob's Drop writer](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/drop_cli.rs#L67-L139) writes only the agent note. [The bridge](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/reactions.py#L252-L317) explicitly leaves post-review and possibly live work open. Its [tests](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/tests/test_reactions.py#L231-L302) pin both behaviors. A new label over that path would give false assurance.

**2. Removing the link removes a safety check.** [Bind](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/bind.rs#L562-L594) normally consumes the tag, replaces existing agent spans, raises eligible lanes and adds pickup history. On a subsequent tag, [intake](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/intake.py#L548-L606) joins a live request. For a terminal one [qualification](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/intake.py#L665-L678) requires the last claimed bead in the headline. [These tests](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/tests/test_intake.py#L1138-L1175) make that distinction explicit. Deleting the guard lets a restored stale copy ask for work twice. Adding archived links to `agent_links[]` would also be wrong. [The launch gate](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/launch_gate.py#L1244-L1281) checks that the **current** claim still owns that headline.

**3. A new generation does not guarantee a bead link.** [The ledger](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/ledger/store.py#L600-L620) enforces terminal predecessor and increments a number locally. The [redo draft](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/draft.py#L1175-L1199) passes `derives_from`. The [ordinary draft](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/draft.py#L1531-L1564) does not. In [attached claims](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/claim.py#L1149-L1172) the predecessor stem also feeds bind, whose [supersede check](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/bind.rs#L323-L341) requires the old link to be present. A single “previous” parameter cannot safely mean all three things.

**4. The direct block can already be tomorrow's recipe.** The [reservation contract](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/docs/dispatch.md#L236-L263) stores exact payload plus digest on the Bob bead. The ledger retains a digest. The [live update rule](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/docs/dispatch.md#L662-L689) tracks changes without changing what launched. The digest covers the payload, while the owner is parsed separately. Bob even [distinguishes an empty machine selector](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/note_tasks/sase_blocks.rs#L15-L27) from an absent block. Cutting whatever is in today's editor risks destroying a draft and misrepresenting the past.

**5. A note can have a result before all work has stopped.** The [ledger allows failed results to be corrected](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/ledger/states.py#L79-L97). [Harvest](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/harvest.py#L378-L403) deliberately skips a dropped note. And the ordinary [cancellation desk](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/cancel.py#L195-L253) excludes terminal requests. Setting `dropped` first can hide the very work the operation needs to finish.

### A small feasibility check

I ran the unmodified [fence reader](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-sase/src/020-task-fences-twin.js#L137-L221) and [editor projection](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-sase/src/030-projection.js#L1-L30) in a Node VM with synthetic CRLF text. The historical block contained a fake tagged checkbox and a triple-backtick run inside a longer fence. I counted indexed tasks, direct candidates and editor spans.

| Input under one task | Tasks | Direct candidates | Editor recipes |
| --- | ---: | ---: | ---: |
| One logged entry | 1 | 0 | 0 |
| One direct recipe plus history | 1 | 1 | 1 |
| Two direct recipes plus history | 1 | 2 | 0 |
| One log with 100 repeated entries | 1 | 0 | 0 |

The single live recipe kept its machine and trailing spaces. In contrast, [the log classifier](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-ledger-tools/src/264-plugin-task-anatomy-model.js#L199-L243) returned `null` for the proposed marker and `work` for the existing Work Log. [The chip tokenizer](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-ledger-tools/src/142m-agent-chips.js#L113-L161) found one agent token in an ordinary historical link, even without the robot alias. This supports reusing fence ownership and adding explicit history classification and chip suppression. These were parser probes. I did not run the Obsidian UI, a real dispatch or any vault writes.

## Proposed contract

### 1. Decide from fresh facts

| Situation at action time | Card and backend behavior |
| --- | --- |
| Unclaimed tag, including waiting on another task | Existing **Take back** removes the request and keeps the draft. No fictional run, log entry or predecessor. A reservation already made must finish withdrawal. |
| Claimed, queued, held or needs input | Retain a clearly separate **Withdraw request** for proven prelaunch work. A live question stays **Answer**. Do not use archived history to bypass either. Keep deliberate stop controls distinct from ordinary logging. |
| Running, checking, unknown, unreadable, ambiguous links, superseded, redo outstanding | No normal detach or replacement. Explain what is waiting. Refresh, recover or open the note. An old card cannot act on its successor. |
| Review or thin review, including partial, or declined | Allow `d`. Keep the original outcome, thin reason and evidence. Preserve any existing close. If the Bob run bead is open, require confirmation for cancellation. |
| Failed | Reconcile the return and owner first. If a late success has arrived, refresh the action. For confirmed failure, explicitly cancel residual open work, wait for settlement, then log the failure. |
| Already dropped or canceled, still linked | Offer **Finish logging**. Verify closure and liveness independently. A historical Drop may have left work running. A matching receipt and completed entry make replay a no-op. |
| Accepted or task already closed | Leave it alone. Keep the current close rules for special tasks such as questions and mail. An open task after a special acceptance needs an explicit supported transition before reuse. |

**One run** means one claimed Bob request and its sponsored work, including a swarm, handoffs, child epic, gates and monitors. A different owner must never use the absence of a local process to infer success. Restart recovery should share the existing liveness facts with the separate resilience work. Avoid a second stale-timeout heuristic.

### 2. Make detach resumable

Use one explicit, capability-checked form of the human Drop verb, for example `bob agents drop --archive`. Keep the existing note-only contract distinct for legacy callers. Do not fall back to legacy Drop if the richer action fails. The following field names describe proposed behavior.

1. **Prepare.** Bob locks, re-resolves the current note and unique open task by block ID and backlink, and checks actor, dispatch origin, current stem, full request ID, expected state, note revision and task digest. Compare the exact headline, direct fence and pending actions against the preview. A new tag is an independent intent. Show it and require explicit withdrawal or let the user take it back first. Refuse ambiguous bindings. Use the existing human-only [actor guard](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/actor.rs#L1-L39).
2. **Record intent.** Persist a versioned `archive_request` on the agent note, keyed by request UUID plus operation ID, with expected facts and whether the person authorized cancellation. Preserve the return and keep the live link until settlement. Treat the intent as a hold on rerun, bind, redo, accept, gate submission and grant admission. Only the human action may authorize a stop. Bind cancellation consent to the observed request, proposed effect and one human action in a Bob-owned record. Protect those fields from ordinary update, capture and signed writers. Ignore unrecognized or replayed records. A log row, loose frontmatter flag or old `dropped` state never starts a stop.
3. **Settle on the original dispatch owner.** Process intents under the dispatch writer lock before normal intake and launch, including terminal rows and while intake is disabled. The [normal tick](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/tick.py#L326-L339) runs gates before reactions. The [short lane](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/lane.py#L1-L16) can launch without running reactions. Guard both, plus direct gate answers, pending grants and attached claims. Recheck ownership and cancellation scope in the store mutation. Record progress durably before each retryable effect. Do not hold the vault lock during remote work.
4. **Finalize one task edit.** The bridge supplies verified settlement and the reserved recipe to Bob via a guarded structured channel. Bob owns the Markdown transformation. Append exactly one newest-first entry, remove just the matching headline link and authorized tag, remove the matching direct recipe, and preserve the block ID, unrelated fields, notes, requirements, lane, pickup log and today's link. Keep the original result on the note with a distinct logged disposition, timestamp and receipt. A settled receipt makes the original state read-only. Exclude logged notes from pending review, [the agents dashboard](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-ledger-tools/src/244a-plugin-agents-dash-model.js#L48-L55) and action menus, including when opened directly. Guard accept, redo and failed-result correction at the writer too. No task completion, new Work Log pickup or task Cancel Log.
5. **Acknowledge and reconcile.** The [queued claim model](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/docs/agents.md#L1247-L1266) is a precedent. For enrolled machines use a versioned `archive_run` note-queue operation with stable event ID, plan against the projected note after claim, deliver after that claim, and record outcome with the write. Direct writers use Bob's guarded batch/recovery mechanism. Leave a durable pending state until delivery is proved. A read showing `queued: true` is insufficient to green-light a successor. Repair a missing note receipt or ledger acknowledgement by identity on retry without duplicating the entry. Never fall back to a direct write on timeout. A held conflict shows **Run ended · log needs attention**. Retry the edit only. Cancellation cannot be undone by rolling back Markdown.

Use the queue’s existing version negotiation and enrolled-writer policy. If task and note cannot be committed in one local batch, a matching entry plus pending note is recoverable, and a receipt without an entry must stay blocked. A duplicate key with different bytes is a conflict. Require the same current identity even after syncing a move. A queued operation may rebase unrelated prose, never overwrite changed tags, agent spans, recipe or return. An old request must be harmless after a new claim.

### 3. Cancel the correct thing

Use [`SaseBeadCancels`](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/sase_api.py#L2800-L2975) and the existing [SASE stop lifecycle](https://github.com/sase-org/sase/blob/42c5c5b8694750a41eb3722d168a8c28542ce6f9/src/sase/agent/bead_stop/__init__.py#L1-L31). On explicit confirmation, withdraw the pending gate or grant and reconcile already submitted jobs. Close the **run's Bob bead** as canceled under `bridge` origin, with the normal open-descendant handling and a static, non-sensitive reason. Let SASE preserve work, enforce the close on starts, signal covered agents and finish cleanup. This action has explicit human intent and needs no simulated `[-]` task toggle or checkbox debounce. Do not close a separate `works_on` target, cancel an earlier run, kill by name or mark the Obsidian task canceled.

- Verify [ownership](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/preclaim.py#L39-L97) again inside the mutation, including project, full canonical bead ID, task type, external reference, generation, mode, recipe and note request. The existing `withdrawal` check is for unused drafts. Add a claimed-run guard, preserving child handling. Do not use a generic agent-origin close.
- Preserve a racing `done`, `superseded` or previous cancellation. Re-read a changed outcome and refresh the card. `cancel()` returning `None` means no applicable human cancel. It does not prove no live work. Preserve landed commits. If a stop is required and unavailable, show why and block replacement.
- [Core's verdict](https://github.com/sase-org/sase-core/blob/b93cd578925d03faa613156431e31d8f96328513/crates/sase_core/src/bead/cancel/rule.rs#L14-L116) respects agent origin, keep-agents, hijacks, finishing turns and launches aware of an earlier close. [`remaining`](https://github.com/sase-org/sase/blob/42c5c5b8694750a41eb3722d168a8c28542ce6f9/src/sase/agent/bead_stop/report.py#L145-L160) covers gaps, late beads and unfinished local work. Remote agents are listed separately. The current bridge reduces the answer to remaining and commit count. Preserve remote/exception facts or check them separately before promising exclusivity. Respect exemptions, wait for actual settlement, and require positive owner confirmation when remote. For an ordinary closed result use final harvest and run-owner facts, including child work. Never infer safety from a closed bead alone.

### 4. Preserve what ran, protect what comes next

Use the verified bead’s `sase_block` and `sase_block_digest` as the source of submitted text. Extend the claim facts to capture the original explicit machine selector or its absence, plus the resolved `dispatch_host`. The default machine and an explicit selection can resolve to the same owner. Store the selector separately from the payload hash. Distinguish a machine-only block from no recipe. For legacy notes with missing facts, identify the observed owner as such. Never infer the original selector from a later edit.

- **Same payload and envelope.** Nest the block beneath the entry, then remove only that direct source span. Reuse the canonical writer with a fence longer than any closing run in the content. Round-trip the exact dedented bytes, including tabs and trailing spaces. A tolerated bullet can normalize to a bare nested fence.
- **Different, new or deleted draft.** Log the reserved block and keep the current draft exactly as found, unarmed. Say **Logged previous recipe · kept your draft**. A machine-only edit counts. Never resurrect a deleted draft. When the user has deliberately duplicated identical content, **Use last recipe** makes that recoverable.
- **Invalid direct ownership, changed preconditions, unavailable or mismatched source.** Refuse destructive edits and give a concrete remedy. A verified absence can be logged as default. An unknown recipe cannot. A truly legacy, unrecoverable recipe needs an explicit **Log without recipe** exception that preserves the live fence and marks the historical gap.

Register `agent` in [the managed log parser](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/capture/sub_bullet.rs#L637-L654), [task children](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/task_children.rs#L140-L171), [anatomy](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/task_anatomy.rs#L250-L277), agenda, tidy, transfer, and each plugin twin before enabling a writer. Use the existing [zone 4 recipe and zone 8 history](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/docs/task-anatomy.md#L179-L193) and [folded log typography](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/docs/task-anatomy.md#L258-L272). Introduce a specific marker to avoid accidentally reclassifying a user's existing bold Agent Log drawer. If there is a collision, show it before migration. Preserve historical spans across signed writes. Keep recipe editing and completion confined to direct blocks.

**No historical input in the next prompt.** [Snapshot rows](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/requests/rows.rs#L168-L194) exclude managed subtrees through parent ownership. Test attachments, task links, TODO scans, inline parts, live updates and linked-task copies independently. [The two request digests](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/requests.rs#L489-L560) currently hash much more than rendered prompts. Keep the full block digest protective. Exclude only the new managed history from semantic intent, and compare the validated predecessor separately. A history formatting edit should neither retrigger a request nor change its instructions. Readers too old to recognize this log could export a private archived recipe as a note. Deploy readers first.

Exclude history from both [editor chip decoration](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-ledger-tools/src/271j-plugin-agent-chips.js#L364-L386) and [Reading view](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-ledger-tools/src/271k-plugin-agent-chips-reading.js#L190-L216), while leaving the link usable. Keep [review attention](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/plugins/bob-ledger-tools/src/142t-task-agents.js#L110-L141) tied to live links. [Dependency waits](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/waits.rs#L586-L635) deserve an explicit decision. I would allow the latest verified, successfully returned `done` receipt to preserve an already-earned “starts after” verdict while the task is unarmed and unlinked. Otherwise logging between return and the next dispatch poll can strand a waiting task. A new tag or pending redo resets that eligibility, and a failed, partial, declined, canceled, superseded or unverifiable result never releases it. This is a **narrow change** to Bob's current wait rule. Share vectors with the client. Do not turn historical links into general-purpose live links.

### 5. Prove the predecessor without relying on the headline

Add a negotiated request fact, e.g. `previous_run`, separate from `agent_links[]`. For a logged run, Bob resolves the newest managed entry to its reciprocal archived dispatch note and checks its task backlink. Return only identity and settlement facts such as `request_id, bead_id, project, dispatch_host, visibility, receipt_id`. Do not export the row, evidence or recipe. A typed row alone proves nothing. On a moved task [residence repair](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/src/native/agents/residence.rs#L35-L88) currently follows only the headline. Extend it to validated history links, repair the note's task and parent in the same move, and keep the request UUID stable.

Separate three identities in the bridge.

| Fact | How to use it |
| --- | --- |
| Current local generation | Compare-and-set reservation, budget and replay only. Keep the current terminal request ID as `supersedes` in the ledger. |
| Last **claimed** predecessor | Use [`prior_claim`](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/preclaim.py#L212-L243) to skip proven unused withdrawals. Require the precise surviving live link or a matching settled archive receipt. Validate against the note, bead and latest owner record. |
| Stem currently on the line | Supply `bind --supersedes` only when replacing that exact linked stem. A detached successor binds normally. Store the historical relationship separately. |

Validate before reservation, freeze the predecessor in the durable request, and recheck on draft, adoption and bind. Preserve the existing linked re-tag path for compatible clients with the same settlement and lineage checks. Reject bare link deletion, mismatched, missing or stale receipts and duplicate or competing owners. A raw tag is never permission to silently cancel a prior run. For linked re-tags without `d`, log a proven settled predecessor during link replacement, keeping the incoming recipe. If cancellation would be required, hold with “Log the previous run first.” Keep redo feedback separate. For `r`, file the previous receipt at successful superseding bind, with the existing redo operation as its idempotency key. A fresh tag must not inherit it, reopen an earlier named target or join a [redo-only chain](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/ledger/store.py#L1296-L1317).

Use **new Bob bead → `derives-from` → previous Bob bead**. Reuse [target verification and idempotent link repair](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/sase_api.py#L915-L968) with a neutral “next run of the same task” reason for fresh requests. This is an [artifact relationship](https://github.com/sase-org/sase/blob/42c5c5b8694750a41eb3722d168a8c28542ce6f9/docs/reference/artifact-links.md#L22-L44), with no scheduling effect. It is independent of `works_on`, ordinary linked tasks and prompt inclusion. The current helper assumes redo and rejects any other outgoing derivation. Distinguish managed run lineage from unrelated derived research, and reject conflicting run predecessors.

Ensure the edge in the create mutation and on **every adoption path**. [Preflight recovery](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/draft.py#L1402-L1456) can return an existing bead without invoking [draft-time repair](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/sase_api.py#L1236-L1263). Confirm the final published ID, persist one edge before launch, and resume a partial publish without minting a duplicate. Apply the same rules to attached claims and redo. Never invoke the supersede writer on a link already removed.

**Moves and machine changes matter.** The [ledger is machine-local](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/ledger/__init__.py#L1-L39), keyed by anchored locator. A new host or path with no local row is not proof of first use. Resolve the full request and verified terminal receipt through the previous owner and note, independent of local generation numbering. Serialize consumption of a receipt by one successor, keyed by its request UUID. Release a reservation only for a proven unclaimed withdrawal. Consume it on a confirmed claim. For competing machines, require an owner-issued reservation or a single enrolled-writer acknowledgement before launch. Local locks alone cannot arbitrate two disconnected hosts. Until that exists, hold ambiguous handoffs and keep the draft editable.

**Project changes matter too.** Today's redo verifier looks up the target in the destination project. For a different store, verify the full canonical ID in its originating project, check visibility across the output stores, and write only the source-side edge when permitted. [Bob's other links](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/sase_api.py#L1016-L1057) and [core's directed link handling](https://github.com/sase-org/sase-core/blob/b93cd578925d03faa613156431e31d8f96328513/crates/sase_core/src/bead/mutation/links.rs#L792-L823) provide precedents. If the prior project is private and the new destination public or unknown, refuse before publishing anything. Offer a compatible destination or a separate task. Never leak a private ID, copy the previous prompt, or silently skip the required edge.

## Delivery and acceptance

Start with shared fixtures and read support. Next add the guarded intent, settlement and queue operations. Then enable the card and writer together once all participating readers can exclude the log. [The bridge accepts request schemas 3 and 4](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/src/bob_sase/bob_client.py#L100-L108). Preserve existing waits and negotiate the new capability explicitly. Test mixed versions in both directions. Keep a read-only downgrade path, and avoid mass backfill or inferred historical cancellations. Use the existing stop APIs first. General changes to cancellation semantics belong in the pinned Rust core only if the current inspection contract proves inadequate.

| Test | Pass condition |
| --- | --- |
| Research → implementation → second review, with two `d` actions | One open task, two inert entries, one current link, three distinct Bob beads and exactly two directed edges. No duplicate pickup or Today link. No return copied into the next prompt. |
| Failed swarm with running child, queued admission and finishing monitor | Explicit consent, one bridge cancellation, saved work, no new starts, no second run until settlement. A separately named bead survives. Test stop disabled, remote owner missing, preserved agent and late success. |
| Direct and queued failure injection | Interrupt after intent, close, publish, stop, task edit, note receipt, acknowledgement, next reservation, bead creation and link write. Retry twice. One row, one final outcome, one successor, no destructive replay. |
| Editing and stale cards | Change title, recipe, only machine, only trailing spaces or tag between preview and apply. Open two cards. Race accept, redo, late harvest, old claim delivery and a second machine. Preserve later work or hold safely. |
| Historical text that looks executable | Include nested fence runs, fake tasks, tags, URLs, TODOs, attachments and private sentinels. Assert zero new dispatch candidates, attachment exports, reminders, prompt fragments, chip actions or public leakage from history. |
| Transfer and recovery | Move and rename with ID collision, archive and restore, tidy twice, split and merge. History remains on its owning task or merge tombstone. No cloned identity. Merge equal receipts once and hold divergent edits in the [sync conflict flow](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/docs/vault-git-sync.md#L399-L423). |
| UX and parity | Exercise keyboard-only, click, narrow pane, light/dark, forced colors, editor, Reading view and plugins off. Verify focus, 100-entry folding, evidence waivers, broken links and waits before/after rearming. No per-row subprocess. |

Extend Bob's task-anatomy and agent-waits vectors, drop and claim tests, vault merge and queue fixtures, sase-bob's intake, reactions, withdrawal, cancellation and real-block crash suites, and the plugin's [Task Card](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/scripts/obsidian-task-card-agent-e2e.cjs) and [anatomy](https://github.com/bobs-org/bob-plugins/blob/229b939a4aa36e1b15720901ea2666c63a760e8e/scripts/obsidian-task-anatomy-e2e.cjs) checks. Coordinate failed-state correction and refresh behavior with the concurrent restart-resilience work. That work should have one source of liveness truth to share with this action.

### Vocabulary for the planner

The requested term belongs in **bob-cli's glossary**, beside SASE Block and Work Log. The implementation plan should include the explicit memory decision for `glossary:agent-log` with the original request quoted. Proposed wording follows.

> **Agent Log** · A task's newest-first history of agent assignments filed with Log & detach. One entry records one returned or stopped run, including a whole swarm, with its agent note, result, verification, evidence and the exact SASE block it used when present. The timestamp is when Bob filed it. A nested recipe is inert. A new direct SASE block is a draft until the task requests an agent. The Work Log records pickups and work summaries. The agent note keeps the full run timeline.

Keep the implementation aligned with Bob's `decisions:task-owned-sase-blocks`, `decisions:task-block-anatomy`, `decisions:task-log-entries-are-stamped-at-write`, `decisions:task-card-agent-stage`, `decisions:task-text-stays-live-on-its-bead`, `decisions:machine-owns-agent-request`, `decisions:servers-queue-note-writes`, `decisions:queued-claims-land-on-edited-tasks` and `decisions:sync-merges-task-blocks`. Review the wait change against `decisions:agents-wait-on-their-tag`. SASE's `decisions:canceled-bead-stops-agents` and `decisions:run-links-to-its-bead` govern stop scope and named targets.

Related reading · [Bob’s task anatomy](https://github.com/bobs-org/bob-cli/blob/b2cb57cf74f217ea71aa415d0fffd62f1059b614/docs/task-anatomy.md) · [Dispatch lifecycle](https://github.com/bobs-org/sase-bob/blob/a6e5caa68afd8903187c70b8ac9383aa03b13ceb/docs/dispatch.md) · [All topics](../public_repositories.md)

## Recommended solution

Ship **Log & detach** on `d` with one direct recipe, a foldable Agent Log, and a verified predecessor for the next assignment. Make the common path a single press after return. Ask separately before stopping unfinished work. Keep the next draft safe, the task open and every launch intentional. If delivery has to be staged, ship the same-owner, same-project path first with explicit holds elsewhere. The release criterion is that a user can go from research to implementation on one task, recover from an interrupted Drop and still see exactly what ran, what landed and how to verify it.
