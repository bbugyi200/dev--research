# Reading a plan from its Agent Card gate in Obsidian

> **Research question (bead `dev-1t`):** How should Agent Card gates in Obsidian let Bryan
> view the plan they ask about? Is it a good idea, and would a different approach be better?
>
> *Researched Wed Dec 23, 2026 on apollo, against bob-plugins `2c921f90`, sase-core
> `7d6e2daf`, sase `ef744258fc`, and bob-cli `0ef190b33`. Plan counts come from the 1,133
> plan gates stored on apollo. Athena was not measured.*

## Answer

**Build it, and render the plan in Obsidian. No server change is needed for the first
version.** The card already asks the SASE gateway for the live gate, and that reply
already includes a short-lived download token for the exact plan under review. The card
ignores it and prints the file name from the gate's note.

Recommended design:

1. **The card says what the plan is.** On a plan gate, the Gate section shows the plan's
   title, goal, decision count, and length, plus a **Read plan** button (`p`).
2. **Read plan opens a full-height sheet over the card.** It has an outline, the rendered
   plan, and the same answer buttons at the bottom, so you read and answer in one place.
3. **The plan is drawn as inert text.** Nothing in it can run, link, or load. The plugin
   already has a renderer that does this.
4. **Nothing is written to the vault.**

A link to the plans sidecar should *not* be the fallback during review. The plan is not
there yet (see [The link fallback does not work](#the-link-fallback-does-not-work)).

![Mockup: the Agent Card gate with a Read plan button, beside the plan sheet with outline, plan text, and answer buttons](agent_card_plan_view__cld__mockup.png)

*Mockup built from the real plan in the task's screenshot (`bob-cli-153`). The plan text
was painted by the plugin's existing inert renderer, with one proposed fix: hard-wrapped
lines are joined. The frame around it is a static drawing, not a working build.*

## Is this a good idea?

Yes. The card offers **Tale** and **Reject** but not the thing being judged.

- **The card's buttons are not being used for plans.** Card answers shipped on Dec 19.
  Since then, people answered 32 plan gates on apollo, all 32 from the TUI. The
  screenshot's own gate was answered in the TUI 19 minutes after it was sent. This fits
  "I can't read the plan here", though it does not prove it.
- **The card hides decisions.** 416 of the 1,133 plans (37%) carry decisions, up to five
  each. The gateway sends a second note line, such as "1 decision · 🧠 1", but the card
  shows only the first line. Pressing **Tale** accepts every decision at its default
  without saying so. That is a small safety gap today, and it matters more than the
  missing file link.

The part I would change is the framing. "Show the file" is the mechanism. The job is
"decide on this plan without leaving Obsidian", which needs the decisions and the answer
buttons next to the text.

## Changes to the requirements

| # | Asked for | Proposed | Why |
| --- | --- | --- | --- |
| 1 | Render the plan "right there" | A sheet over the card, not inside it | The median plan is 2,090 words and one in ten exceeds 5,061. That does not fit a card meant to be read in 20 seconds. |
| 2 | Settle for a sidecar link | No link during review; add one *after* approval | The sidecar gets the plan only once it is approved. |
| 3 | (not mentioned) | Show decisions, and name them on the approve button | Approving currently accepts them silently. |
| 4 | (not mentioned) | One highlighted button at a time; **Reject** is never highlighted | All three answers are the same purple today. On the card the highlight moves to **Read plan**; in the sheet it goes to **Tale**. |
| 5 | (not mentioned) | Desktop only for now | The card makes no network requests on mobile, by design. Changing that is a separate decision. |

## What already exists

| Piece | State | Where |
| --- | --- | --- |
| Gate ID on the agent note | Working | `gate_id` key, bob-cli `docs/agents.md` |
| Live gate fetch, pairing, answers, error states | Working | bob-plugins `142o-agent-gateway-model.js`, `271m-plugin-agent-gateway.js` |
| Plan attached to the gate reply, with a token | Working, ignored by the card | sase-core `routes/support.rs`, `build_attachment_manifests` |
| Plan download | Working and tested with a `PlanApproval` row | `GET /api/v1/attachments/{token}`; test `notification_detail_mints_short_lived_download_tokens` |
| Inert Markdown renderer | Working, used for note snapshots | bob-plugins `241tqa-plugin-snapshot-inert-markdown.js` |
| Reading sheet with keys and close behavior | Working, used for note snapshots | bob-plugins `241tqb-plugin-snapshot-version-sheet.js` |

I ran SASE's attachment builder over the 24 plan gates still in apollo's notification
store. In all 24 the first attachment was `plan.md`, marked as Markdown and downloadable.
Across all 1,133 stored plans the median is 16 KB and the largest is 100 KB.

### You approve what you read

The gate's version is a hash that covers the plan file's own hash. The card sends that
version back with each answer. If the plan is edited in the TUI after you open it, the
version changes and the gateway refuses the answer as stale. SASE also re-checks the
plan's hash before it acts.

This holds if the sheet follows one rule: **fetch the gate first, then the plan, and
answer with that gate's version.** Any later edit then fails safely.

## The link fallback does not work

The plans sidecar receives a plan when it is approved, not when it is proposed. For the
screenshot's plan:

| Event | Time (UTC, Dec 23) |
| --- | --- |
| Gate sent | 18:53:06 |
| Approved | 19:12:14 |
| Committed to `bob-cli--plans` | 19:12:18 |

During review, a sidecar link would lead to a missing page. Pushing drafts earlier would
fix the link but would publish unapproved and rejected plans into Git history. The link
is still useful *after* approval, when the gate is gone and you want to recheck what an
agent was told to do.

## Options compared

| Option | Works during review? | Main problem | Verdict |
| --- | --- | --- | --- |
| **Gateway download + inert sheet** | Yes | Needs the paired gateway to be reachable | **Recommended** |
| Same download, Obsidian's own Markdown renderer | Yes | Agent text could run code (below) | Reject |
| Link to the plans sidecar | No | Plan is not there until approved | Use after approval |
| Copy each plan into the vault as a note | Yes | Vault writes and sync traffic; plan checkboxes and tags could surface in Tasks and Dataview | Reject |
| Read the file from disk, or over SSH | Not from the Mac | Plans live on athena or apollo | Reject |
| Open the plan in its own Obsidian tab | Yes | Must handle a saved tab whose gate has expired | Revisit if you want notes open beside the plan |

### Why not Obsidian's own renderer?

It would give tables and code colors for free, but it hands agent-written text to every
installed plugin. This vault has `enableDataviewJs: true`, so a `dataviewjs` block in a
plan would run as code inside Obsidian. A plan can quote text an agent found on the web,
so this is a real path for injected code.

No stored plan contains `dataviewjs`. But a few contain `tasks`, `bob-plan`,
`bob-stats-strip`, or `bob-period-parts` blocks, which plugins could draw as live widgets
instead of the text you are meant to review. Filtering them means keeping a blocklist in
step with every plugin you install. The inert renderer builds the page from text only, so
there is nothing to filter. It also keeps the card's documented rule: nothing an agent
wrote is ever a link or an action.

### Is the inert renderer good enough?

I ran it, unmodified, over all 1,133 plans:

- **Speed:** 1.1 ms median, 16 ms worst case. That excludes Obsidian's own layout time.
- **Nothing important lost:** 2 plans lost words, 5 words in total. One is a line that
  opens with triple-backtick inline code. I did not trace the other.
- **Two gaps to fix:**
  - Tables show as raw `|` text, and 463 plans (41%) have one.
  - It keeps hard line wraps, which makes paragraphs ragged.

Both fixes belong in the shared renderer as options, so note snapshots keep their look
unless you want them to change. Code coloring can wait.

## Design details

### Card

- Applies to `plan_approval` and `epic_approval` gates only. Other gates look the same.
- The card opens at once with what it shows today. Title, goal, and counts fill in when
  the plan arrives. Reserve their space so the buttons do not move under the pointer.
- `p` is free on the card. Answers stay available there for plans you have already read.

### Sheet

- **Header:** agent, project, tier, size, length, title, goal. Then one row per decision
  with its question and default.
- **Outline:** second- and third-level headings, with the current one marked. The median
  plan has 10 headings and the 90th percentile has 20. Hide it on narrow windows.
- **Body:** about 43rem wide, scrolling on its own.
- **Footer:** the gate's own buttons. The approve button reads "Tale · 1 decision at its
  default" when there is one.
- **Keys:** `j`/`k` scroll, `[`/`]` previous or next section, `y` copy Markdown, `esc`
  back to the card. No single key approves; that stays a deliberate press.
- **Feedback:** typing opens in the footer so the plan stays visible. Keep the draft if
  the sheet closes and the gate has not changed.

### When something goes wrong

| Situation | What you see |
| --- | --- |
| Plan still loading | Card as today, with **Read plan** disabled |
| Gate loads but the plan does not | "Couldn't load the plan", **Retry**, and the file name. Answers still work. |
| No usable `plan.md` attached, or it is over 1 MB | "Read this plan in SASE on apollo" |
| Plan edited while you read | "This plan changed while you were reading", **Reload**, answers locked |
| Answered elsewhere | "Already answered"; the text stays readable |
| Gateway down or not paired | The card's existing messages |

### Implementation notes

- Choose the attachment by rule: kind `markdown`, file name `plan.md`, downloadable, with
  a token. Never show its `display_name`, which is a host path.
- `agentGatewayRequestJson` drops any reply that is not JSON. Add a text version with the
  same timeout and token redaction.
- Keep the plan in memory only while the card is open. Tokens expire after five minutes,
  so download right after the gate loads instead of on click.
- Reuse the card's existing answer path. A second copy could lose its double-tap lock.
- Source fragments are capped at 1,000 lines, so use two new ones: a pure model and the
  sheet.

## Recommended solution

**Phase 1 — one plan, in bob-plugins only.** The card summary, **Read plan**, the sheet,
the decision rows, button emphasis, the two renderer fixes, and an update to
`docs/agent-chips.md`. This delivers the whole request. It is done when:

1. The screenshot's plan can be read and approved without leaving Obsidian.
2. A plan containing `dataviewjs`, an embed, a remote image, HTML, and a wikilink shows
   all of them as text and makes no extra request.
3. An edit between opening and answering is refused, with **Reload** offered.
4. The renderer loses no words across a sample of stored plans.
5. Mobile still makes no network request, and no vault file changes.

**Phase 2 — optional, only if Phase 1 gets used.**

- **Answer decisions in the sheet.** SASE should send the decision definitions with the
  gate. Phase 1 reads defaults from the plan's own header, and SASE can lower a "yes"
  default to "no" when it cannot verify a memory request. That has happened in 0 of 1,027
  stored decisions, so Phase 1 is safe to ship without this.
- **Fix a stale file name in the gateway.** It looks for `plan_request.json`, but current
  gates store `request.json`.
- **Link the approved plan.** Record its sidecar reference on the agent note so the card
  can offer it after the gate closes.

**How to tell it worked:** SASE records where each answer came from. Card answers are
logged as `mobile`, and today that count is zero on apollo. If it is still near zero a few
weeks after Phase 1, skip Phase 2.

## What I did not check

- I did not pair a device or download a plan through the live gateway. The evidence is the
  gateway's own test, its source, and SASE's attachment builder run on real gates. The
  gateway on apollo is up and reports version 0.47.0; I did not match that build to the
  source I read.
- I did not run the design in Obsidian. The mockup was drawn in headless Chromium.
- Athena's gates and answer history may differ.
- A title-level search of bob-cli's 157 decision records found none about gateways or
  rendering agent text. If this ships, "agent-written text is always drawn inert" is worth
  recording as one.
