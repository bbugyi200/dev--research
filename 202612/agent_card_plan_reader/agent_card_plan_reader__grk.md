# Read the plan in the Agent Card

> **Research question.** Bead `dev-1t` asks for excellent Obsidian support for
> viewing a SASE plan file from an Agent Card gate (`sase_bob.md#^plans-in-obsidian`).
> Rendering the plan in the card is the wish. A link to that project's plans
> sidecar is the offered fallback. Is this a good idea, what should change in
> the requirements, and what should the implementation be?
>
> *Researched 2026-12-23 against `sase-org/sase`, `sase-org/sase-core`,
> `bobs-org/bob-plugins`, and `bobs-org/sase-bob`, plus the `dev-1t` screenshot
> `image-1.png` and a read-only look at the vault note. The vault was not edited.*

## Recommendation

Build a **Plan sheet** on the desktop Agent Card. When a plan gate is ready,
the card already asks the owning machine's gateway for the gate. That same
response carries the reviewed bytes as a short-lived attachment. Download
that attachment and show it in a second column, beside the buttons that
already exist. Leave the vault alone.

The sheet is the review surface ACE already has, brought to the card Bryan
actually opens from a daily note: a pinned rail for the verdict, and a
scrolling page for the plan. Agent prose in that page stays text. Tale,
Epic, and Legend keep the labels the gate already uses.

This is worth building. The card currently asks for approval of a document
it does not show, while the gateway already has the document and ACE already
reads it. The pipe is there. The card's view model throws `attachments` away.

A sidecar link should not be the design, even as the fallback. At the moment
the card is open, that copy has not been written.

![Which plan copy can the card read?](agent_card_plan_reader__source.png)

*Figure 1. The card can read the gate bundle through the owning machine's
gateway. The plans sidecar is written only when Tale commits, and a vault
copy would race note sync. The thick arrow is the review path. Arrows out of
a question are alternatives. (Mermaid CLI 12.0.0; 640.878 × 810 px, fit 100%.)*

![What should the plan sheet look like?](agent_card_plan_reader__sheet.png)

*Figure 2. Proposed layout, drawn as a static study. The left rail keeps the
Agent Card's gate chrome from the `bob-cli-153` screenshot: the bead, the
Needs-you pill, the filename, and Tale / Reject / Send Feedback. The task
sentence and every sentence in the right column are stand-in text so the
layout can be judged. They are not the plan under review. The purple buttons
are a sketch of emphasis. The implementation should keep the card's existing
button styles and Obsidian's own colors.*

## Critique

**Yes. Build the reader. Do not build a second copy of the plan, and do not
treat a sidecar link as the review surface.**

The screenshot on `dev-1t` is the whole argument. The card for `bob-cli-153`
says "Needs you · apollo", "Tale ready for review", and the filename
`notes_carry_task_edits.md`, then offers Tale, Reject, and Send Feedback.
The filename is plain text. Nothing on that card is the plan. Approving from
there means trusting a title.

ACE already solved the reading problem on the host. `load_neutral_plan_modal_data`
reads `notification.files[0]`, which the plan envelope sets to the bundle's
`plan.md`. The modal is two panes: a rail of actions and a docked Verdict,
and a scrolling document whose decisions are folded out of the YAML. The
Obsidian card stops at the rail, and the rail is 36em wide.

The wish in the task note is the right product. The fallback in the same
note is the wrong file at the wrong time:

- The reviewed bytes are the bundle resource `plan.md` (`PLAN_RESOURCE_PATH`).
  The envelope's `host_files` is that bundle file. `original_plan_file` is
  stored on the action payload, and the attachment candidate keys include
  `plan_file` but not `original_plan_file`, so the workspace draft is not
  what the gateway offers.
- `archive_plan_for_approval` runs on the way out of an accepted gate.
  `_response_requires_host_plan_archive` writes the plans sidecar only when
  the persisted action is `commit` or `tale`, the response action is
  `approve`, and `commit_plan` is true. Tale is that path. Epic and legend
  approval set `plan_archive_owner` to `none` and `plan_archive_state` to
  `not_requested`.
- A host path fails when Obsidian is not on the gateway machine. The
  screenshot's run is on apollo. The card is often on the Mac. The card
  already refuses to talk to any gateway except the note's machine.

Copying the plan into the vault note is a worse fallback. The card's own
rule is that answering a gate writes no vault file. Note writes are queued
for the one enrolled writer. A plan pasted into the dispatch note would race
that sync and become a second source of truth.

I would not take a different product approach than "show the plan in the
card." I would refuse the approaches that look like shortcuts: a wikilink,
an iframe, a PDF, Obsidian's `MarkdownRenderer`, and a decision editor in
this pass.

## Requirement adjustments

| # | Task note | Adjusted to | Why |
|---|---|---|---|
| A1 | Render the plan, or else link the plans sidecar | **Render the bundle `plan.md` from the gateway attachment.** A sidecar link is out of v1 | The sidecar file does not exist while the gate is open. Epic and legend never request that archive |
| A2 | (implicit) the existing buttons stay as they are | **Keep Tale / Reject / Send Feedback for a plan with no decisions.** When the plan has decisions, show the page and withhold Tale, Epic, Legend, and Send Feedback. Reject stays | The mobile wire drops `input_schema`, so today's card can offer Tale on a decision plan. The decisions contract says the primary action approves the values on display. Obsidian cannot display those values yet |
| A3 | (implicit) Obsidian renders markdown | **A private renderer.** No `MarkdownRenderer`, no `href`, no embed, no vault resolve | Agent prose must not become a link or an action. Reading postprocessors run Tasks, Dataview, wikilinks, and bob-sase fences |
| A4 | (implicit) the plan might live on the note | **No vault write, no new frontmatter, no harvest change** | Answering already writes nothing. Servers queue note writes. The dispatch note stays a sparse `gate_id` |
| A5 | (implicit) wherever the card runs | **Desktop only.** Mobile keeps today's zero-network fallback | `agentGatewayIsMobile` never calls the network. Plan bytes must not create the first exception |
| A6 | (implicit) the card's 36em width | **Widen only this mode** to `min(72rem, 94vw)` | A plan page in 36em is a scrolled ribbon. Other gates stay narrow |
| A7 | Show the plan file | **The filename in the rail is the ready-note basename.** The page title is frontmatter `title`, else "Plan" | The attachment `display_name` is a home-normalized host path of `plan.md`, which is the wrong name to show |
| A8 | (implicit) match the card's current text | **Match ACE's two-pane review**, with the verdict pinned and the document scrolling | The quality bar is the review Bryan already trusts in ACE |
| A9 | (implicit) a new setting if needed | **No new config key.** Reading lives under `agent_card.gateway_answers` | A second switch would show a plan the buttons cannot answer, or buttons for a plan the card refused to fetch |
| A10 | (implicit) download whatever the gateway allows | **Inline at most 1 MiB.** The gateway's own cap is 20 MiB | A 20 MiB parse on the UI thread would stall the modal. Plans are small |

## Ground truth

1. **The card is a short modal of one run.** `docs/agent-chips.md` describes
   a top-to-bottom read: identity, task, outcome, a solid box of
   host-attested facts, a dashed box of what the agent says, then actions.
   `report_artifact` is inert text. "Nothing an agent wrote is ever a link
   or an action." `.bob-agent-card` is `max-width: 36em`. History is
   collapsed. Actions call `bob agents` verbs.
2. **Gateway answers are off by default** (`agent_card.gateway_answers`).
   When a dispatch note has a sparse `gate_id` and state `needs_you`, the
   desktop card GETs `/api/v1/notifications/{gate_id}` on that note's
   machine (`dispatch_host`, else the default). It never tries another
   machine. The bearer lives in device-local storage
   (`bob-ledger-tools:sase-gateway-auth:v2`). Answers POST
   `/api/v1/actions/gate/{id}` with the expected gate id, version, and an
   idempotency key. Pairing is `sase mobile gateway pair`.
3. **The view model never reads attachments.** `agentGatewayViewFromResponse`
   builds the headline from `notes_summary` or `body.notes[0]`, truncated
   to 240 characters, with `gh_*` keys stripped. The detail line is the
   rest of that same note, or `action_summary.label` ("Plan approval").
   `attachments`, `action.plan_file`, and `notes` beyond the first item are
   ignored.
4. **The ready note is the display name.** `plan_gate.py` sets
   `plan_name = plan_file.name` and the first note to
   `"Tale ready for review: "` (or Epic, or Legend) plus that basename.
   A second note, only when the plan has decisions, is
   `"N decisions · 🧠 M"`. `notes_summary` on the wire is the first note
   only, so the card today drops the decision count.
5. **Tale is a group label.** `TALE_PLAN_SUBMIT_GROUP` labels the
   approve-and-commit branch `"Tale"`. The approve option's own label is
   "Launch coder agent", and commit's is "Commit plan file to the plans
   sidecar". The card uses the group submit label, which is why the
   screenshot says Tale. Epic and legend have no group, so their button
   is the option label, "Epic" or "Legend". Reject and Send Feedback are
   their own branches.
6. **The reviewed file is the bundle `plan.md`.** Presentation `files` is
   `PLAN_RESOURCE_PATH` (`"plan.md"`). `host_files` is
   `bundle_path / "plan.md"`. ACE reads `notification.files[0]`.
7. **The gateway already serves those bytes.** The bridge builds
   `MobileAttachmentManifest` with `token=None` and a home-normalized
   `display_name` (`~/…` under the owner home). Detail responses mint a
   token prefixed `att_`. `GET /api/v1/attachments/{token}` with the bearer
   returns `text/markdown` (the gateway test writes `# Plan\n` and reads it
   back). `default_attachment_token_ttl` is five minutes.
   `DEFAULT_MAX_ATTACHMENT_BYTES` is 20 MiB. Missing, oversized, directory,
   traversal, symlink-named, and unknown-risk files are not downloadable.
   Symlinked ancestors such as macOS `/tmp` do not, by themselves, disqualify
   a file.
8. **Plan decisions do not arrive as button inputs.** Options carry
   `input_schema`. Decision values are `decision_<id>` properties on that
   schema, for approve, commit, and feedback. `GateOptionWire` in sase-core
   has `inputs: Vec<…>` and no `input_schema` field, so the mobile projection
   leaves `inputs` empty. `agentGatewayOptionHasInputs` therefore does not
   see the decisions, and the Tale button still appears. On submit,
   `normalize_plan_option_inputs` resolves those properties from
   `option_inputs`. An Obsidian post sends none. v1 must not keep offering
   Tale once the card can see that the plan has decisions.
9. **The decisions contract is already written.** `plan-format.md`: "Every
   surface shows the decisions next to the plan with their current values
   filled in, and the primary action always approves exactly the values on
   display." ACE folds the YAML to
   `decisions: N · answered in the Decisions panel` and edits the values in
   the Decisions panel. Up to five decisions, each with `ask` and `default`.
10. **Harvest publishes the pointer, not the plan.** sase-bob maps a pending
    plan gate to note state `needs_you` and reason `plan approval`, with a
    sparse `gate_id`. The plan bytes never land on the note.
11. **bob-snippets already refuses `MarkdownRenderer` for untrusted preview**
    ("Plain-DOM only"). bob-sase's hover path does use `MarkdownRenderer`,
    which runs Reading postprocessors. The plan page must follow the
    snippets rule.
12. **The governing decisions already pick the machine and the writer.**
    The plan lives on the dispatch host, and the card already talks only to
    that machine's gateway. Servers queue note writes, and one enrolled
    machine applies them. Project labels are display names, never `gh_*`
    keys or host paths.

## The Plan sheet

One mode of the existing card. It appears only when all of these hold:
desktop, gateway answers on, the detail state is `ready` or a plan-specific
fallback described below, and the detail body has a downloadable markdown
attachment whose `display_name` ends in `/plan.md`, `\plan.md`, or is
exactly `plan.md`. If several match, take the first. If none match, the
card stays the card it is today.

### Rail

The left column is today's card, unchanged in order and in meaning.

- Bead, state pill, task sentence, project, mode, size, host.
- The gate label, then the ready line ("Tale ready for review").
- The filename, parsed from the first note with
  `^(Tale|Epic|Legend) ready for review: (.+)$`. Reject the capture if it
  contains a slash, a backslash, or starts with `~`. That leaves
  `notes_carry_task_edits.md` and drops every host path.
- Chips for the tier word from that prefix, and for frontmatter `size`
  when the download has already parsed. Omit a chip the card cannot prove.
- The buttons the gate already returned, with the exceptions in
  [Decisions](#decisions).
- The keys the card already owns: `d` Drop, `o` Open note (the agent note,
  not the plan), `Esc` Close. Add no new shortcut.

The rail stays pinned while the page scrolls. On a narrow window the page
stacks under the rail, and the buttons stay with the rail so a long plan
cannot scroll the verdict away.

### Page

The right column is a page, not a second card.

- Header: frontmatter `title`, then `goal` as the lede. If the frontmatter
  will not parse, the title is "Plan" and the body is the escaped text.
- A sticky outline of the H2 headings. Activating one scrolls the page
  only. Heading text goes through the same `gh_*` strip the card already
  uses. The outline is reader chrome we drew, not an agent-authored control.
- The body, in a measure of about 66 characters.
- Frontmatter is folded. `tier`, `title`, `goal`, and `size` become the
  header and the chips. The rest of the YAML is not dumped.
- For an epic or a legend, a short phase list above the body when the
  frontmatter `phases` value is a list of maps: id, title, size, and
  `depends_on`. If that parse fails, show the body and skip the list.
- A quiet footer: "Links in the plan stay text."

The page is visually the agent's writing. It does not sit in the solid
host-attested box. The rail is where the host's buttons live.

### Decisions

Detect decisions from either source:

- `notes[1]` matches `^(\d+) decisions? · `.
- The downloaded frontmatter has a top-level `decisions` map.

When either is true:

- Render the page. Fold the decisions map to one line,
  `N decisions · answer in ACE`. Render a decision callout
  (`> [!decision]`) as a tinted note whose text is inert.
- Withhold Tale, Epic, Legend, and Send Feedback. Those options carry
  `decision_<id>` in `input_schema`, and this card cannot show or post the
  values.
- Keep Reject. Its schema does not carry decision properties.
- The rail says "N decisions · answer in ACE" in place of the withheld
  primary button.

A decision-free plan keeps Tale (or Epic, or Legend), Reject, and Send
Feedback exactly as today. Do not add a decision editor in v1. ACE and
Telegram already edit the values, and the mobile wire does not carry
`input_schema`, so an Obsidian editor would be a new gateway contract.

### Renderer

Emit a whitelist of DOM nodes from our own parse: paragraphs, headings,
lists, `pre`/`code`, blockquotes, emphasis, thematic breaks, and simple
tables. Then stop.

- Raw HTML is escaped text.
- A wikilink or embed shows its inner text. It does not resolve against
  the vault and it is not an `href`.
- A markdown link shows its label and, in muted text, its destination.
  No anchor.
- A `plan:` ref, a `sase` fence, and any other info-string fence are text.
- Code does not run and has no copy button. A copy button would be an
  action on agent prose.
- An image becomes its alt text in a quiet placeholder. Do not fetch it.
- A Mermaid fence stays a labeled fence in v1 (`Diagram`). A bad diagram
  must not break the sheet. A later pass can render with Mermaid
  `securityLevel: strict` if it still cannot execute or navigate.

If the renderer throws, replace the page with the same bytes as escaped
plain text and keep the footer. Buttons follow the decision rules above,
not the renderer's luck.

### Fetch, tokens, and failure

Immediately after a successful detail response, if the chosen attachment
is downloadable and `byte_size` is at most 1 MiB, GET
`/api/v1/attachments/{token}` with the same bearer. If `byte_size` is
missing, accept the body only when its length is at most 1 MiB and discard
anything larger. Refuse a response whose final host is not the paired
gateway.

Hold the markdown in the modal. Drop the token. Do not write it to the
note, to `localStorage`, to `data.json`, or to the config file. A Retry
refetches the detail and therefore mints a new token. The five-minute TTL
is then irrelevant, because the token is used at once and forgotten.

Failure copy, with the machine name the card already uses:

- Over 1 MiB: "This plan is too large to read here. Answer in SASE on apollo."
  Decision-free buttons stay.
- Download or parse failure: "Couldn't read the plan from apollo. The
  buttons still work." Plus Retry. Decision-free buttons stay.
- Decisions detected from `notes[1]` while the download failed: still
  withhold Tale and Send Feedback. The page shows the failure line and
  "N decisions · answer in ACE".
- Unpaired, stale, unauthorized, and disconnected stay the states the card
  already has. No attachment request runs unless detail succeeded.

A download failure must not disable a decision-free Tale. The buttons
already work without the page. The page is how Bryan checks his own click.

### Width and motion

```css
.bob-agent-card.is-plan-review {
  max-width: min(72rem, 94vw);
}
```

Add `is-plan-review` only when a plan attachment was selected, including
the too-large and couldn't-read states, so the modal does not jump when
the download settles. Every other gate stays 36em. The card does not
animate today. The sheet does not start.

### Where the code goes

All of v1 is `bobs-org/bob-plugins`, plugin `bob-ledger-tools`:

- `plugins/bob-ledger-tools/src/142o-agent-gateway-model.js` grows the view:
  the chosen attachment (id, token, byte size, kind), the basename, the
  decision count from `notes[1]`, and whether the primary button is withheld.
- `plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js` fetches the
  bytes and paints the page.
- `plugins/bob-ledger-tools/styles.css` holds the two-column layout.
- `docs/agent-chips.md` section `#agent-card-gateway` records the sheet,
  the 1 MiB cap, and the decision withhold.
- `scripts/test-ledger-tools-agent-gateway.cjs` already has `READY_BODY`
  with `attachments: []`. Extend it. Do not hand-edit generated `main.js`.

No sase-core change. No sase-bob change. No vault change.

### Tests that define done

- A ready plan detail whose attachment `display_name` is a `~/` path ending
  in `/plan.md` yields a plan sheet. The headline and the filename node
  contain `notes_carry_task_edits.md` and do not contain `~/` or `plan.md`
  as the visible title.
- `READY_BODY` with `attachments: []` still paints the narrow card and the
  Tale / Reject / Send Feedback buttons.
- `notes[1]` of `2 decisions · 🧠 1`, or a downloaded `decisions:` map,
  yields a page and no Tale or Send Feedback button. Reject remains.
- `byte_size` above 1 MiB does not call the attachment URL.
- The renderer emits no `href`, no `<script>`, and no widget for a
  wikilink, an embed, a raw HTML script, a `sase` fence, and a `plan:` ref.
- A forced download error leaves decision-free buttons enabled and shows
  Retry.
- The mobile fallback still performs zero network requests.

## What this leaves out

- **A decision editor.** It needs the mobile wire to carry the decision
  fields and their current values, and the post to round-trip
  `decision_<id>`. That is a gateway contract, and it has to honor the
  "values on display" rule. It is the right second project, after the page
  exists.
- **A sidecar or GitHub link after approval.** Tale's archive path is a
  fine inert line on a later surface, the way `report_artifact` is inert.
  It is not available at the decision, and it is not a wikilink.
- **Opening `original_plan_file` on the Obsidian machine.** That path is
  on the owner, and the attachment list does not include it.
- **Mermaid rendering, image fetch, and a copy-code button.** Each one is
  a way for agent text to do something.
- **A new config key, a vault embed, or a PDF snapshot.**

## What Bryan should see

On a paired desktop, with gateway answers on, open a Needs-you plan chip.
The card widens. The rail still says Tale, Reject, and Send Feedback for a
plan that has no decisions. The page shows the plan's title and body, and
nothing in the page navigates or runs. Tale still approves that plan.

Open a plan whose gate note says "N decisions". The page is there, the
decisions are one line, and Tale is gone. Reject remains. ACE remains the
place those values are answered.

On mobile, the card still says to answer in Telegram or SASE on the
desktop, and it still sends nothing. The dispatch note in the vault is
unchanged.

```mermaid
---
title: "Which plan copy can the card read?"
accTitle: "Which plan copy exists when the Agent Card asks for approval"
accDescr: "The gate bundle is downloadable through the owning machine gateway. The plans sidecar copy is written when Tale commits. A vault copy would race the one-writer note rule."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 14
    wrappingWidth: 220
---
flowchart TD
  OPEN["`**Agent Card**<br/>opens the plan gate`"]
  WHICH{{"`**Which copy?**`"}}
  BUNDLE["`**Gate bundle**<br/>plan.md on the owner`"]
  SIDE["`**Plans sidecar**<br/>archived copy`"]
  VAULT["`**Vault note**<br/>a second copy`"]
  EXISTS{{"`**Written yet?**`"}}
  TOKEN["`**Detail token**<br/>five idle minutes`"]
  SHEET["`**Plan sheet**<br/>read-only in the card`"]
  LATE["`**Not yet**<br/>Tale writes it`"]
  RACE["`**Sync race**<br/>servers queue writes`"]
  OPEN --> WHICH
  WHICH -->|"review bytes"| BUNDLE
  WHICH -->|"after commit"| SIDE
  WHICH -->|"copy into notes"| VAULT
  BUNDLE --> TOKEN
  TOKEN ==> SHEET
  SIDE --> EXISTS
  EXISTS -->|No| LATE
  VAULT -->|"writes a note"| RACE
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  class WHICH,EXISTS decision
  class OPEN,BUNDLE,TOKEN,SHEET outcome
  class SIDE,VAULT,LATE,RACE muted
```
