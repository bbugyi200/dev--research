# Reviewing a plan from its Agent Card in Obsidian

[Bob Ledger Tools](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js#L536) · [plan reader docs](https://github.com/bobs-org/bob-plugins/blob/master/docs/agent-plan-reader.md) · 2026-12 · Public research edition

> **Research query:** Lead the design for giving Agent Card gates in Obsidian excellent
> support for viewing plan files, so that it is intuitive, reliable, and beautiful, and
> help decide the best way to implement it: ideally the plan is rendered right there in
> Obsidian, though a link to the plan file (for example, in the project's plans sidecar
> repository) would be acceptable. Is this a good idea, or would you take a different
> approach? Call out any justified changes to the requirements, and end with a
> recommended solution.

## Bottom line

**Build it, and widen the goal from viewing the plan to deciding on it. Turn the file name
into a Read plan row that widens the card into a reader: the plan on the left as inert
text, and its decisions and answer buttons on the right.**

- **Render the plan inside the card.** The card already asks the SASE gateway for the live
  gate, and the reply already includes a download token for the exact plan under review.
  The card ignores it. Download the gate's own copy through the existing gateway, send
  exactly the values on screen, and let the gate version catch any edit in between. The
  [reliability rules](#reliability-rules) spell this out.
- **Put the plan's decisions beside it, editable, in the first release.** Most plans that
  reach a person carry decisions, and reviewers often change one; the
  [counts](#why-decisions-belong-in-the-first-release) are below. A read-only viewer would
  send them back to the terminal.
- **Drop the link fallback.** The plans repository gets a plan only after approval, so the
  link would be dead exactly when it is needed. Do not build the plans-repository link as
  a fallback.
- **All the work fits in one repository, `bob-plugins`.** Build it entirely there. I
  [ran the read and answer path](#what-i-tested) against the installed gateway, and it
  needs no server change.

![The reader: the plan on the left; its decisions, answer buttons, and outline on the right](obsidian_plan_review__final__reader.png)

*Proposed reader. The plan text is synthetic. It was painted by the plugin's own
text-only renderer plus the [fixes listed below](#rendering); the frame around it is a static drawing.*

## The question

An Agent Card in Obsidian can approve an agent's plan but shows only the plan's file name.
How should it let the reviewer see the plan? The task asks for the plan to be rendered in
Obsidian, or failing that, a link to the project's plans repository.

## Why decisions belong in the first release

A plan can ask the reviewer up to five questions, each with a default. I counted the 1,134
plan gates stored on one machine:

| Measure | Count |
| --- | --- |
| Plans answered by a person | 404 |
| Of those, plans with decisions | 303 (75%; 87% since October) |
| Approved plans with decisions | 293 |
| Of those, approvals that changed at least one default | 84 (29%) |

Today the card hides all of this. It drops the gate's "2 decisions" note, and its approve
button (**Tale** or **Epic**) sends no values, so SASE
[fills in every default](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/plan_gate_decisions.py#L43).
That breaks SASE's own rule that the primary action
["always approves exactly the values on display"](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/docs/reference/work-units/plan-format.md#L160-L163).

On that machine, nobody has used the card for a plan yet: all 33 plans answered by a person
since card answers shipped on December 19 were answered in the terminal UI. Not being able to read
the plan is a likely reason, but the data does not prove it.

## Changes to the requirements

| # | Asked for | Change | Why |
| --- | --- | --- | --- |
| 1 | View the plan file | Read the plan, set its decisions, and answer in one place | See the [counts above](#why-decisions-belong-in-the-first-release). |
| 2 | A link as the fallback | No link during review | The file is [archived on approval](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/_plan_approval_side_effects.py#L105). |
| 3 | "Right there" | The card widens into a reader on request | The median plan is about 2,200 words, and one in ten exceeds 5,500. The card is 36em wide. |
| 4 | Not mentioned | A plan with decisions is approved only from the reader | The compact card cannot show the values being approved. |
| 5 | Not mentioned | The plan is drawn as inert text, not by Obsidian's renderer | Obsidian's renderer runs installed plugins' code blocks, including `dataviewjs`. |
| 6 | Not mentioned | Desktop only | The card makes no network requests on mobile, by design. |
| 7 | Not mentioned | Fix two existing answer bugs | Longer reviews make both worse. See [Fix along the way](#fix-along-the-way). |

## Design

### Compact card

![The compact card: a plan row with a Read plan button, then Reject and Send Feedback](obsidian_plan_review__final__card.png)

*Proposed compact card for a plan with decisions. History is omitted from the drawing.*

- The file name becomes a row with one highlighted action, **Read plan** (`p`). It shows
  the decision count and size, both of which are already in the gate reply.
- A plan with decisions shows **Reject** and **Send Feedback** but no approve button. A
  plan without decisions keeps it, for a reviewer who has already read the plan.
- **Send Feedback** opens the reader with the feedback box focused.
- Other kinds of gate look the same as today.

### Reader

- **Size:** the same window grows to about `min(78rem, 94vw)` by `88vh`, following the
  [`bob-conflicts` comparison view](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-conflicts/styles.css#L36).
  There is no animation. Below about 900px, the side panel moves under the plan.
- **Plan:** title and goal as a header, then the body at a 42rem measure. Epics and legends
  add a short phase list. The raw properties stay available, collapsed.
- **Side panel:** decisions, answer buttons, then an outline of the plan's headings. The
  buttons stay pinned while the rest of the panel scrolls, because some plans have five
  decisions.
- **Decisions:** Yes/No for toggles, a list for choices, with the default always marked.
  Changing one updates its highlighted passage in the plan. Memory decisions show 🧠, the
  note they would change, and the request the agent quoted.
- **Buttons:** only the approve button is highlighted, and it states what it sends, such as
  "Tale · 1 of 2 decisions changed".
- **Keys:** `j`/`k` and Space scroll, `y` copies the Markdown, and `p` returns to the card.
  `esc`, `q`, and `Ctrl+[` back out one layer at a time: feedback box, reader, card. The
  card's `d` (Drop) and Enter shortcuts are off while reading. No single key approves.

### Rendering

Extend the existing
[inert renderer](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/241tqa-plugin-snapshot-inert-markdown.js#L146)
with options, so note snapshots keep their current look:

1. Join hard-wrapped lines into paragraphs.
2. Draw tables as tables (43% of plans have one).
3. Draw callouts, with the selected decision branch highlighted (35% have decision
   callouts).
4. Keep a trailing `^word`. The renderer removes it as a block ID, which cut one plan's
   sentence.
5. Do not treat a line that starts with inline triple backticks as an opening code fence.
6. Replace the "kept version" captions.

Mermaid can wait: 2 of 1,134 plans use it.

### Reliability rules

1. **Fetch the gate, then the plan, and answer with that gate's version.** Any later edit
   then fails safely.
2. **Always send the values on screen,** even when they are all defaults, for every
   selected option that takes decisions. Send none with **Reject**.
3. **Read decisions from the downloaded plan's own properties,** and compare the count with
   the gate's "N decisions · 🧠 M" note. If they differ or a decision does not parse, show
   the plan and say "Answer in SASE". SASE still validates every value.
4. **Pick the attachment by rule:** a plan or epic gate, with exactly one downloadable
   Markdown file named `plan.md`. Take the display name from the gate's note, because the
   attachment's own name is a path on the agent's machine.
5. **Reading and answering are separate.** A gate the card cannot answer can still show its
   plan.
6. **Keep the plan in memory only.** Never store or log the text or the token.

| Situation | What the reviewer sees |
| --- | --- |
| Plan download fails | "Couldn't load the plan" and **Retry**. Plans without decisions can still be answered. |
| Plan edited during review | "This plan changed", buttons locked, **Reload**. Feedback text is kept; decisions reset to the new plan's defaults. |
| SASE refuses a value | SASE's reason, with the buttons still active |
| Answered elsewhere | "Already answered"; the text stays readable |
| Plan over 1 MiB, or no usable attachment | "Read this plan in SASE" |
| Gateway down or not paired | The card's existing messages |

### Fix along the way

- **A failed submit loses typed feedback.** The card
  [clears the draft](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js#L710-L711)
  before it looks at the result. Keep it until the answer succeeds.
- **A refused answer reads as an outage.** Every unrecognized error status is
  [shown as "disconnected"](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/142o-agent-gateway-model.js#L679).

## Where the four reports disagreed

All [four reports](#source-reports-and-related-reading) recommended downloading the gate's own copy, an inert renderer, no vault writes,
and desktop only. They split on these points:

| Point | Positions | Resolution |
| --- | --- | --- |
| Plans with decisions | Send to SASE (cdx); hide the approve button (grk); approve at defaults (cld, gem) | **Make them editable now.** The first two block about 75% of real reviews. The third is wrong for 29% of approvals. The gateway [already accepts the values](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_core/src/notifications/mobile.rs#L467). |
| Gateway change first | Yes, add a plan descriptor with a digest (cdx); no (others) | **No.** An edit made mid-review is already refused at answer time, as [tested below](#what-i-tested). The digest would only cover the instant when SASE is checking an edit that it then rejects. |
| Layout | Second window without answers (cdx); second window with answers (cld); card always opens wide (grk); card widens on request (gem) | **Card widens on request.** One window keeps one set of answer buttons and one submit lock, and feedback can be typed beside the text. |
| When to download | On click (cdx, gem); with the gate (cld, grk) | **With the gate.** Plans are small, the reader opens at once, and the five-minute token cannot go stale before use. |
| Size limit | 512 KB to 2 MiB | **1 MiB.** The largest stored plan is about 100 KB. |

## What I tested

I ran the installed gateway (0.47.0) on a private port with throwaway state and a
synthetic plan that had two decisions.

| Probe | Result |
| --- | --- |
| Download the plan with the token from the gate reply | Bytes match the hash SASE recorded for the gate |
| Edit the plan to the same length after the card loads | The old token returns the *new* text, and an answer carrying the old version is refused (`410 gone_stale`) |
| Send an invalid value or unknown decision | Refused (`400`); the gate stays open and a corrected answer works |
| Send feedback with both decisions changed | Accepted as a human answer; both values are saved in the response and the plan |
| Check the approve-and-commit shape without running it | Values sent for both options pass; conflicting values are refused; **Reject** must carry none |
| Give the captured replies to the plugin's own code | It drops the attachment and the decision note, and shows the `400` as "Gateway disconnected" |

I also ran the plugin's inert renderer, with prototype fixes, over all 1,134 plans. Every
table became a real table, the median render took 1.4 ms and the worst 39 ms (excluding
browser layout), and two plans lost a few characters. Both causes are listed under
[Rendering](#rendering).

**Not tested:** an approval sent over HTTP, because it would launch an agent; anything
inside Obsidian itself; and the other machine's gate history.

## Alternatives rejected

| Option | Why not |
| --- | --- |
| Copy the plan into the vault | Adds sync traffic and a second copy; the plan's tasks and tags could appear in queries |
| Obsidian's own renderer, with filtering | Needs a blocklist that keeps up with every installed plugin |
| Open the plan in a tab | A saved tab outlives its gate. Reconsider if reviewers want notes beside the plan. |
| Push drafts to the plans repository | Publishes rejected and unapproved plans |

## Implementation shape

### Steps

One epic in `bob-plugins`, in three steps. Use new source fragments: the card and gateway
model files are near the repository's 1,000-line limit.

1. **Model and transport.** Attachment choice, decision parsing, the answer body with
   `option_inputs`, a text download beside the
   [JSON-only client](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js#L85),
   and the [two fixes above](#fix-along-the-way).
2. **Renderer options.** The [six changes above](#rendering).
3. **Card row, reader, decisions, keys, styles, and docs.** Keep the plan outside the gate
   section, which is repainted on every state change and
   [announced to screen readers](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js#L472).

### Done when

It is done when:

- A real plan with decisions can be read, changed, and approved in Obsidian, and SASE
  records the values that were on screen.
- An edit between opening and answering is refused, and typed feedback survives.
- A plan containing `dataviewjs`, an embed, a remote image, HTML, and an `obsidian://` link
  shows all of them as text and makes no extra request.
- No characters are lost across a sample of stored plans.
- Mobile still makes no network request, and no vault file changes.

### Later work

**Later, only if the reader is used:**

- Have the gateway send SASE's own decision definitions, a clean file name, and the plan's
  hash. This removes the client-side parsing. It would also show when SASE turned a memory
  default off because it could not verify the request, which has happened in 0 of 1,032
  stored decisions.
- Pass the reviewed revision into SASE's
  [mobile answer path](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/integrations/_mobile_notification_actions.py#L120),
  as the terminal UI does. The version is checked just before the answer runs, so an edit
  in that moment could slip through. I found this by reading the code and did not
  reproduce it.
- Link the archived plan from the agent's note after approval.

SASE records card answers with the source `mobile`. If few plan gates show it a few weeks
after release, skip the later work.

## Open questions and defaults

| Question | Default |
| --- | --- |
| Must the reviewer open the reader before approving? | Only when the plan has decisions |
| New setting? | No. It follows the existing `agent_card.gateway_answers`. |
| Should note snapshots get the renderer fixes too? | Not in this work |
| Should questions, launches, and other gates get a reader? | No. Plans, epics, and legends only |
| One release or three? | Land the steps separately; nothing but the two fixes is visible until the third |

## Source reports and related reading

- [cdx](obsidian_plan_review__cdx.md): trust boundaries, content identity, accessibility
- [cld](obsidian_plan_review__cld.md): usage data, corpus measurements, mockup
- [grk](obsidian_plan_review__grk.md): SASE's decision contract, two-pane layout
- [gem](obsidian_plan_review__gem.md): widening the card, recovery cases, layered close keys
- [Host-resolved evidence links](../agent_evidence_link_resolution/agent_evidence_link_resolution.md)
- [All topics](../public_repositories.md)
