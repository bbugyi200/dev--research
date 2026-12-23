[Bob Ledger Tools](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js#L432-L598) · 2026-12 · Public research edition

# Read the plan from its approval card in Obsidian

**Build it. Let the reviewer open the plan by clicking its filename and return
with Escape.**
An approval card asks someone to authorize work. At present it tells them the
proposal's filename, then offers actions that can immediately start that work.
The card should make the proposal as easy to read as it is to approve.

Add a **Read plan** row and a read-only sheet. The paired gateway already
serves the Markdown the gate is reviewing. Give that attachment an explicit
identity and a content digest. A link to a plans repository may lead to an
older file or nowhere at all while approval is pending.

## What the reviewer should see

The reference screenshot puts a red outline around the filename in a bold
sentence. Directly below it sit three equally prominent buttons, including
**Tale**, which can submit an approval. **Open note** takes the reviewer to the
Agent Note. A fourth button in the same style would make reading look like
another answer. Keep the filename exactly where
the eye already goes. This sketch uses synthetic data.

```text
  Gate                                             Tale · revision 2

  ▤  validate_imports.md                               Read plan  ›
  ──────────────────────────────────────────────────────────────────
  [        Tale        ]   [   Reject   ]   [    Send Feedback    ]

  [d  Drop]   [o  Open note]    [esc  Close]              ▸ History
```

Make the whole line **one native button** with an accessible name such as
“Read plan, validate_imports.md, revision 2”. Use Obsidian's file-text icon,
a medium-weight filename and an accent-colored verb. Show a faint
`--background-modifier-hover` fill on hover and a visible focus ring. Use a
quiet rule and a clear gap before the decision buttons. Keep the surrounding
card, source labels and history in place. Replace the repeated approval
summary only when structured data can supply this row. Keep any additional
gate instructions. Leave the diagnostic IDs in their existing secondary role.

- Use the display filename when safe, otherwise **Proposed plan**. Preserve
  the extension on narrow windows, let the label wrap, and stack the verb
  if needed. Never parse a link or resource ID out of the English sentence.
- Support Tab followed by Enter or Space. A scoped **p** shortcut is useful if it follows
  the same handler and ignores composition, repeats, modifiers and typing.
  No new global key. Keep **o** for the Agent Note.
- Do not require opening, checking a box or scrolling to the end to approve.
  Reviewers may already have read this version elsewhere. Opening, closing
  and reading never answer a gate or advance the agent walk.

```text
  ‹ Back to gate       validate_imports.md           Reading   Source
  ───────────────────────────────────────────────────────────────────
  Tale · revision 2                                  Agent proposal

  Validate imports before replacing the data
  Keep the previous dataset available if any row fails validation.

  ▸ Plan details

  What changes
  Read each batch once. Keep the staged rows separate until every
  required column has passed validation.

  Verification
  ☐  Try a missing header and check that the prior data survives.
  ☐  Retry with a corrected batch.
```

**Open a second [Obsidian modal](https://docs.obsidian.md/plugins/ui/modals)**
above the Agent Card. Bob already does this for [feedback](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271l-plugin-agent-card.js#L395-L422).
The parent stays mounted and inert. A separate sheet gives proposals a useful
line length without squeezing them into the [36em card](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/styles.css#L11191-L11227),
moving the decision buttons under the pointer, or leaving behind a workspace
tab with an expired review. No approval or drop controls in the reader.

Use one scrolling body, a compact sticky header, and the
[existing snapshot typography](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/styles.css#L21211-L21250) of 42rem maximum
text width, `--font-text` and 1.6 line spacing. Start around
`min(94vw, 52rem)` wide and at most `88vh` high. Keep the header in view,
wrap prose, let wide tables and code scroll within their blocks, and avoid
animation. Use theme colors, text plus shape for state, and visible focus
in light, dark and forced colors. Test [reflow at 320 CSS pixels](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html).

Focus the top heading with `tabindex="-1"`, keep Tab inside the sheet,
and announce only short loading/error messages. Move no focus when bytes
arrive. Back, Escape, **q** and `Ctrl+[` close just this layer. Restore
the trigger, the card's scroll position and any unsent feedback. Preserve
the reader's position per revision during this card visit. Follow the
[WAI dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/),
[Obsidian's modal scope](https://github.com/obsidianmd/obsidian-api/blob/3dd534d82a0bba0cc383657c95d83fa351646d72/obsidian.d.ts#L6552-L6618) and
[Bob's close helpers](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/241xc-plugin-card-close-keys.js#L37-L111).
Keep the document outside the gate's `aria-live` section.

## Which copy deserves the reviewer's trust?

| Copy | What it means during approval | Design consequence |
| --- | --- | --- |
| Proposal origin | The file the author named. An unsuccessful edit may leave a draft there. | Use its safe basename as a label only. |
| Gate bundle's `plan.md` | The current proposal presented for approval. A successful edit advances the review revision, resource digest and request hash. | Render these bytes and bind them to the displayed gate version. |
| Archived project plan | A publication that may happen later, in several possible storage layouts. | Offer a verified permalink separately after publication if useful. |

This follows from the [plan builder](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/plan_gate.py#L185-L266),
[origin edit contract](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/_plan_gate_metadata.py#L22-L48),
[accepted edit handling](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/notification_gates/edits.py#L85-L197) and
[request hashing](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/notification_gates/durability.py#L54-L81). The [notification builder](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/notification_gates/service_assembly.py#L93-L160)
projects the bundle resource into the files list. The user-facing slug in
the notification and the generic attachment name can legitimately differ.

**A sidecar link can fail when the reviewer needs it most.**
For a tale with Commit selected, the host publishes during approval. Epic
and legend archival happens through the subsequent work launch. Local,
in-tree, separate-repository and split layouts all exist. See
[SASE storage and publication](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/docs/reference/work-units/plans.md#L40-L113).
A guessed month, repo, branch or slug cannot establish that a file exists or
matches. [Obsidian URI](https://help.obsidian.md/uri) opens a file in a
known vault. A remote server's filesystem path is unusable for that purpose.
Mirroring proposals into vault notes would introduce sync, retention,
permissions, indexing and stale-copy problems just to preview a document.

There is already a good home for historical links in
[harvest's evidence enrichment](https://github.com/bobs-org/sase-bob/blob/e315fd70baf9b835b2cd1a2a9652a8d215ef7d24/src/bob_sase/harvest.py#L2719-L2750).
Keep that separate. A host-verified pinned link can say **Open archived plan**
after publication. An attachment token must never become a user-visible link.

## The integration is mostly there

1. **The Agent Note points to a notification.**
   [sase-bob](https://github.com/bobs-org/sase-bob/blob/e315fd70baf9b835b2cd1a2a9652a8d215ef7d24/src/bob_sase/gateway.py#L36-L73) publishes a single,
   unambiguous pending notification ID when `bob_sase.gateway.gate_id` and
   the required capabilities are available. [Bob CLI](https://github.com/bobs-org/bob-cli/blob/0ef190b3391db767ff582c0393fd40a00a46a5d1/docs/agents.md#L250-L272)
   stores it as sparse `gate_id` while the dispatch is `needs_you`. Several simultaneous gates
   can leave the pointer empty. Never select the latest plan for an agent.
2. **The UI lives in `bob-ledger-tools`.** The [`bob-sase` badge](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-sase/src/069-card.js#L139-L148)
   concerns launch confirmation. The [Agent Card gateway](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/docs/agent-chips.md#L437-L504)
   already uses desktop `agent_card.gateway_answers`, a device-local pairing
   and the note's `dispatch_host` with its existing legacy default rule.
   Keep the separate `agent_card.actions` switch independent. Mobile's fallback
   makes zero requests. No change to notes, Bob CLI, dispatch or vault sync is needed.
3. **GET `/api/v1/notifications/{notificationId}` already returns the action
   and attachments.** [The Rust wire](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_core/src/notifications/mobile.rs#L232-L259) exposes
   `plan_approval` for a tale and `epic_approval` for both epic and legend.
   The [action builder](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_core/src/notifications/mobile.rs#L863-L902) takes `plan_file` from the
   first file. The [manifest builder](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_gateway/src/routes/support.rs#L446-L555) visits
   files first, normalizes the home prefix in `display_name` and adds other
   candidates. Today's first plan is typically `att_000`. Index, display text,
   “first .md” and direct string equality with an absolute path are brittle
   selection rules.
4. **GET `/api/v1/attachments/{token}` already returns bytes.** The
   [gateway](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_gateway/src/routes/mobile_handlers.rs#L862-L942) authenticates the paired
   device and checks the canonical file and size. Defaults are
   [five minutes](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_gateway/src/routes/support.rs#L180-L182) and
   [20 MiB](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_gateway/src/routes/state.rs#L46). The [token record](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_gateway/src/routes/state.rs#L404-L448)
   stores path and size, so a same-length edit between the two GETs can pass
   these checks. This is a content consistency issue even for ordinary edits.
5. **Answers have a separate identity.** Route the POST using the notification
   ID. Send `action.gate_id` as `expected_gate_id` and `action.gate_version`
   as `expected_version`, with the established idempotency key. The
   version is [derived from the request hash](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_core/src/notifications/mobile.rs#L659-L714).
   [SASE verifies the request on answer](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/integrations/_mobile_notification_actions.py#L48-L121).
   That protects a later POST from an already changed request. It cannot
   tell the viewer which bytes were previously displayed.

## What I verified

I reviewed the supplied screenshot and traced the pinned code above. I ran
the existing [Agent Card](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/scripts/test-ledger-tools-agent-card.cjs),
[gateway](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/scripts/test-ledger-tools-agent-gateway.cjs) and
[version sheet](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/scripts/test-ledger-tools-snapshot-version-sheet.cjs)
tests with the repository's hermetic Node harness. **64 passed, zero failed or
skipped.** These are baseline tests. I also exercised the exported helpers in
memory with synthetic inputs.

| Probe | Observed behavior | Consequence |
| --- | --- | --- |
| Available plan with a Markdown manifest, then the same response without it | Deeply equal `ready` views. Epic also becomes generic `kind: "gate"`. | Preserve the original action kind and a separate read model before normalization. |
| Only structured branch, then a dismissed gate | `fallback` drops the identity fields. Dismissal gives `already_answered`. | A live but unsupported answer can still allow reading. Settled requests cannot. |
| Conflicting `notification.id` and `action.identity.notification_id`, with the latter matching the card | The existing classifier returned `ready`. | Require all identities to agree before offering the plan. |
| Mock HTTP 200 Markdown whose JSON getter throws | `agentGatewayRequestJson` returned `body: null`. | Use a binary response path. Never try to decode the plan as JSON. |
| Synthetic epic with YAML, a query fence, task, embed, link, markup and table | Inert headings and code, no live anchors, images, inputs or HTML. Properties folded, table preformatted, trailing block ID hidden. | Reuse this renderer. Provide **Source** to inspect every line. |

A sizing check repeated a synthetic section with a heading, prose, three list
items and a fence in the same fake DOM. After one warm-up, median construction
over seven runs took 3.4 ms at roughly 32 KiB, 15.4 ms at 128 KiB, and 36.2 ms
at 512 KiB. The last created 11,510 top-level children. This excludes browser
layout, transfer and paint. Treat the numbers as a reason to bound work.
I did not open a live approval, send an answer, change the vault or measure
Electron rendering.

## Implementation I would choose

### One additive field on notification detail

A plugin-only prototype could select the first eligible bundle attachment
and re-fetch detail after download. It would be quick to demonstrate. It
depends on an undocumented ordering rule and a second request which still
cannot verify the downloaded content. A bespoke plan service would duplicate
device pairing, ownership and attachment access. The middle option is a
small **optional `plan_review` object** on the existing detail response.
The proposed shape below uses a placeholder for the digest.

```json
{
  "plan_review": {
    "attachment_id": "att_000",
    "sha256": "<64 lowercase hex digits>",
    "revision": 2,
    "tier": "tale",
    "filename": "validate_imports.md",
    "decision_count": 0
  }
}
```

Keep the token in its existing manifest and the
gate ID/version on the action. The extra field carries no URL, host path,
commands or plan body.

- **Core and gateway.** Extend the private [envelope projection](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_core/src/notifications/mobile.rs#L408-L444)
  for `kind`, `notification_id`, `review_revision` and `hashes.resources`.
  Derive plan identity, branches, revision and descriptor from **one envelope
  read**. Today [branch extraction](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_core/src/notifications/mobile.rs#L1007-L1051) and identity
  load the envelope separately. Check kind, request and notification IDs,
  declared `payload.plan_resource` and its unique owned file. Join the
  validated resource to the exact manifest when [assembling detail](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_gateway/src/routes/mobile_handlers.rs#L745-L785).
  Use the already recorded resource SHA-256, **never a fresh digest of
  whatever is currently on disk**. Take tier and decision count from the
  frozen payload, and only a safe display basename from the original filename.
  Distinguish a missing legacy field from malformed metadata. Treat a
  malformed descriptor or failed resource join as a verification failure.
  Omit the object on older envelopes that cannot supply the fields. Keep ownership
  and path checks on the host. Never accept a client-supplied path.
- **Compatibility.** Use optional serde defaults and skip absent fields.
  Update the [gateway contract](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_gateway/src/contract.rs#L823-L830), its
  [committed snapshot](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_gateway/contracts/api_v1/mobile_api_v1.json)
  and fixture coverage. Check older clients tolerate the additive response
  before releasing. Keep the current v6 action body. Roll out the gateway
  first. Previously deployed gateways still support the current card with
  directions to read in SASE. No guessed file fallback.
- **Bob.** Factor the common live identity checks in the
  [pure classifier](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/142o-agent-gateway-model.js#L635-L799) ahead
  of branch filtering. Derive reading and answering independently. Require
  a paired owner, a live available plan kind, both notification identities
  equal to the note's `gate_id`, a well-formed gate ID/version and exactly one
  referenced manifest for that notification. Check Markdown kind,
  `path_available`, `downloadable`, `download_requires_auth`, `can_inline`,
  a positive bounded integer size and a safe opaque token. Keep the token
  in a private record keyed by the current view, such as a WeakMap. Only a presentation model
  goes to the DOM. No plan control for a question, launch, custom or HITL
  gate, even one with a Markdown attachment.

### Read once on demand

Add a byte reader alongside [`agentGatewayRequestJson`](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js#L86-L154)
over the same [Obsidian `requestUrl`](https://docs.obsidian.md/Reference/TypeScript%20API/requestUrl)
transport. Fix the origin to the paired owner and append one validated,
encoded token segment to the constant attachment route. The credential stays
in the Authorization header. Use `throw: false`, the existing bounded GET
timeout and the [response ArrayBuffer](https://github.com/obsidianmd/obsidian-api/blob/3dd534d82a0bba0cc383657c95d83fa351646d72/obsidian.d.ts#L7944-L7979).
Check status and actual byte count, then compare
[SHA-256 of those exact bytes](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto/digest)
to the descriptor before [strict UTF-8 decoding](https://developer.mozilla.org/en-US/docs/Web/API/TextDecoder/fatal).
Keep the source intact across line-ending differences. If verification is
unavailable, offer the host review route. Don't put errors containing URLs,
tokens, file paths, document content or raw response bodies in notices or logs.

A card open still costs one detail GET. The first read adds one attachment
GET. Deduplicate double clicks and retain one verified copy only in the open
card. Key it by paired origin and device, notification ID, gate ID, version,
manifest ID and digest. Invalidate on target or pairing change, refresh to a
new version, answer, close or unload. Guard **each await** with the card's
[request sequence and current view](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js#L500-L550)
plus a reader generation. Close the child if its owner goes away. A timeout
alone cannot prevent a late response from updating another view.

### Make the plan legible without running it

Reuse [`snapshotInertRender`](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/241tqa-plugin-snapshot-inert-markdown.js#L146-L237)
and [its sheet's rendering pattern](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/241tqb-plugin-snapshot-version-sheet.js#L222-L237).
Use a small plan-specific wrapper. The sheet's vault snapshot lookup,
diffs and command runner are unnecessary. Bob and other plugins
[register executable code block processors](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-sase/src/070-plugin.js#L36-L42).
Sending agent Markdown through the live note renderer adds behavior the
reviewer never requested. Use text nodes throughout, consistent with
[Obsidian's plugin guidelines](https://docs.obsidian.md/plugins/releasing/guidelines).

- `snapshotInertSplitFrontmatter` already separates the YAML. For display
  only, use a bounded YAML parser. Accept scalar title and goal and a short
  ordered list of phase titles and dependencies. Render the title and goal
  above the body, omit a duplicate first heading in Reading, and expose
  **Plan details** with the full original frontmatter. Show **Phases (N)**
  for epic and legend. These fields follow [SASE's plan schema](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/docs/reference/work-units/plan-format.md#L20-L83).
  Never turn YAML into configuration, resolve links or
  derive answer behavior from it. Preserve decision callouts and both sides
  of a choice. If parsing fails, show source with an explanation.
- Give the shared renderer an optional context for plan-specific captions
  so “kept version” does not leak into this screen. Keep its text-only
  handling of links, query fences, images and tasks. **Source** is selectable
  monospace text with the entire Markdown. For long plans, a simple
  **Jump to section** menu can target the headings the renderer actually
  produced. A fenced heading should never appear in that list.
- Start with a proposed 128 KiB formatted-view budget and a 2 MiB fetch cap.
  Use Source above the first threshold or for extreme line counts or lengths.
  Refuse above the second before downloading and explain how to read in SASE.
  Revisit these budgets after real desktop profiling. Never silently truncate.

Implement the reader and byte client as new fragments in
[`src/fragments.json`](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/fragments.json#L531-L542). Wire a distinct
`gateway-read-plan` event into [the painter and dispatcher](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js#L536-L701).
Give it no option ID, POST callback or entry in `gateRenderedSelections`.
Opening the child must leave the parent DOM alone. Repainting the gate
replaces its children, and [a normal refresh clears feedback](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271m-plugin-agent-gateway.js#L501-L512).
Also guard the [parent's letter shortcuts](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/271l-plugin-agent-card.js#L338-L356)
with `bobCardTypesText` and child state. Test typing “drop” in feedback.
Scope the CSS to the sheet. Keep each fragment within 1,000 lines and
regenerate `main.js` with `npm run build`.

## Recovery and changes to the brief

| Situation | Behavior |
| --- | --- |
| No eligible gate, disabled desktop integration, mobile or unpaired device | Keep today's behavior and pairing guidance. No new network traffic. Never try a different machine. |
| Live plan but only structured or terminal answers | Offer **Read plan** with the existing owner-specific answer directions. Reading has its own eligibility check. |
| Gateway lacks review metadata | Show “Read this plan in SASE” as guidance, with the old gate flow. Avoid a disabled link that suggests a download is possible. |
| Slow request, offline, expired pairing | Show “Loading plan…” immediately. Keep Back usable. Offer Retry for transient failures and Pair again for 401/403. Never auto-retry a POST. |
| Attachment `410 attachment_expired` | Fetch fresh detail once in the background of the reader. Compare owner, notification, request, version, attachment and digest. Retry once only if unchanged, without repainting the card. |
| Changed version, wrong source, wrong size/digest or conflicting identity | Discard bytes. Mark the old controls stale. Show “This plan changed. Review the new version.” or “Couldn’t verify this plan.” Offer **Refresh gate**. Never transfer a selected answer or send a previous draft against the new revision. |
| Answered or dismissed elsewhere | On detection close the reader, remove actions and show the existing waiting-for-harvest state. A cached page is a labeled revision. There is no claim of live updates or polling. |

**Explicit scope adjustments**

1. Target the existing **paired desktop** feature first, with both plan
   approval transports and all three tiers. No new remote capability on
   mobile. Defer independent read-only pairing, editing, annotations, archive
   browsing and durable copies. This limits rollout to users who already
   enabled the gateway.
2. Add the small gateway field despite the availability of a plugin-only
   shortcut. It removes selection guesses and catches same-length changes.
   Distinguish [attachment token expiry](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_gateway/src/routes/errors.rs#L126-L139) from a stale gate.
   Refresh to a new version explicitly. Preserve feedback on the same version.
   If a change invalidates a draft, let the reviewer select and copy it locally
   before discarding it.
3. **Avoid silent decisions.** The [plan format](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/docs/reference/work-units/plan-format.md#L158-L174)
   requires approval to reflect visible values. The builder compiles
   [decision fields into `input_schema`](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/plan_gate.py#L373-L425).
   The [mobile option](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_core/src/notifications/mobile.rs#L368-L384) exposes `inputs`, while
   [Bob checks that array](https://github.com/bobs-org/bob-plugins/blob/2c921f90c6022b1ecb4f597e87601f5772840a84/plugins/bob-ledger-tools/src/142o-agent-gateway-model.js#L501-L505).
   An empty array does not establish the absence of decisions. On a positive
   `decision_count`, show the proposal and a visible “Review 2 decisions in
   SASE” cue using the actual count. Route answering there until Bob can
   render the [authoritative decision sheet](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_core/src/plan/decisions/sheet.rs#L53-L104).
   This conservatively narrows inline answering for those gates. Never infer
   accepted values from prose, YAML or the notification's second line.

One implementation risk merits a specific concurrency test. The mobile adapter
compares the version before calling [the executor](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/notification_gates/executor.py#L147-L190).
[Acceptance](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/notification_gates/decision.py#L156-L201) and
[execution](https://github.com/sase-org/sase/blob/ef744258fc9603596fa3a7faf65b30b022929524/src/sase/notification_gates/executor.py#L253-L281) load the envelope again under
different locks. The viewer check alone cannot establish atomicity across
a concurrent edit and an answer. Pause after the initial check in a synthetic
test, accept an edit, then resume. Require a stale result before any acceptance
or command for the replacement. If needed, carry the submitted request hash
through acceptance and serialize edit publication with that check. I found
this risk by inspection and have yet to reproduce it in a running system.

## How to tell whether it works

- **Contract test.** Feed a synthetic gate created by SASE through the real
  Rust detail and attachment handlers into the Node classifier. Use different
  notification and request IDs, a generic `plan.md` bundle name, a friendly
  slug, several attachments and a nondefault owner. Cover tale, epic, legend,
  an older detail and a decision-bearing plan. Assert the exact bytes.
- **Failure tests.** Replace the plan with equal-length content, expire a
  token, switch pairings, close mid-download, settle on another device and
  return a late success. Check invalid UTF-8, missing manifests, an oversized
  file and a stale version. Assert zero answer requests from all reader actions.
  Check that no plan or token reaches persistence, logs or notices.
- **Desktop walkthrough in a disposable test vault.** Use a short tale,
  a long epic with dependencies, an active-looking query and a wide table.
  Verify keyboard-only use, light/dark themes and narrow width. Type feedback,
  open Source, return, and confirm the draft and cursor remain. Confirm a
  deliberate submit still posts the original option vector once, including
  the tale's paired approve-and-commit IDs. Verify the Markdown triggers no
  other requests or note mutations.
- **Release checks.** Extend the three existing test suites and
  [gateway handler tests](https://github.com/sase-org/sase-core/blob/7d6e2daffbfafda23f0396afb8f7765ede0a8290/crates/sase_gateway/src/routes/tests/notification_handlers.rs#L345-L452).
  Regenerate the plugin from source, check build parity, and run the
  repository's unit and documentation checks. Review card and sheet
  screenshots with synthetic content before deployment.

Related reading includes [host-resolved evidence links](../agent_evidence_link_resolution/agent_evidence_link_resolution.md)
and [All topics](../public_repositories.md).

## Recommended solution

**Turn the filename into a single Read plan button in Bob Ledger Tools.** Open the
revision in a read-only Obsidian sheet, using the existing authenticated
attachment route, a small review descriptor and Bob's inert Markdown renderer.
Keep **Source** one click away. **Back** should return to the same card and
draft. Let SASE handle decisions the card cannot faithfully show, and reserve
sidecar permalinks for published history.
