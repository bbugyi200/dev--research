# Viewing Plan Files from Obsidian Agent Card Gates: Architecture Critique & Design

> **Independent Design Study (`gem`)** · 2026-12 · Target repositories: `bobs-org/bob-plugins` (`bob-ledger-tools`), `sase-org/sase`, `sase-org/sase-core`, `bobs-org/sase-bob`, `bobs-org/bob-cli`

## Executive Summary & Verdict

**Build it — and do not settle for the sidecar-link fallback.** Rendering plan files directly inside Obsidian from the Agent Card is not only the best user experience, it is actually **simpler and more reliable than linking to the `plans` sidecar repo**, because:

1. **A `plans` sidecar link does not exist at gate time.** In `sase`, proposed plans live exclusively on the dispatch host (`~/.sase/plans/YYYYMM/<name>.md` and `<bundle_path>/plan.md`) while `PlanApproval` or `EpicApproval` is pending. Archiving and pushing to the project's `plans` sidecar repo happens **only after approval** (`sase/src/sase/_plan_approval_side_effects.py` → `archive_approved_plan`). Settling for a sidecar link would either miss the exact moment a reviewer needs to read the plan or force SASE to push unapproved drafts into public/private sidecar git history before review.
2. **The backend transport is already built and shipped.** When Obsidian's Agent Card fetches a pending gate (`GET /api/v1/notifications/{gate_id}`), `sase_gateway` (`sase-core`) **already** inspects `notification.files`, validates `<bundle_path>/plan.md`, mints a 5-minute device-bound download token inside `body.attachments[]`, and streams the raw UTF-8 Markdown bytes from `GET /api/v1/attachments/{token}`. Today, `bob-ledger-tools` (`142o-agent-gateway-model.js`) simply discards `body.attachments`.
3. **V1 requires zero changes to `sase`, `sase-core`, `sase-bob`, or `bob-cli`.** The entire V1 experience ships inside one repository — `bobs-org/bob-plugins` (`plugins/bob-ledger-tools/`) — riding the existing `agent_card.gateway_answers: true` opt-in with zero new config keys, zero vault writes, and zero new network endpoints.
4. **Security demands an inert DOM renderer, never `MarkdownRenderer.render`.** Plan files are agent-authored Markdown. Calling Obsidian's `MarkdownRenderer.render` on untrusted Markdown runs every installed code-block processor (`dataviewjs` = arbitrary JavaScript execution with Node/fs access, `dataview`, `tasks`, `bob-*`) and activates `obsidian://` URIs and `![[...]]` vault embeds. Fortunately, `bob-ledger-tools` **already has an established inert DOM Markdown pattern** (`241tqa-plugin-snapshot-inert-markdown.js`). Extending that pure-DOM approach with semantic tables, Obsidian-styled callouts (including `> [!decision]` branch tinting), diff/code polish, and a structured frontmatter header delivers native Obsidian beauty with zero XSS/RCE surface.
5. **Layout matters as much as transport.** Expanding `AgentCardModal` in place into a **two-column Plan Review Studio** (following `bob-conflicts`'s `.is-comparing` precedent) keeps the rendered plan scrollable on the left while `[Tale]` / `[Epic]` / `[Reject]` / `[Send Feedback]` — and the live feedback textarea — stay docked on the right.

---

## 1. Critique of the Original Proposal

### What is genuinely right about this idea

Today's inline gate flow (`bob-ledger-tools` Epic 5, `plugins-card-gateway`) solves half of the review loop and breaks on the most important half:

- The Agent Card modal shows `Tale ready for review: example_plan.md` as dead plain text directly above live `[Tale]`, `[Reject]`, and `[Send Feedback]` buttons.
- That forces an uncomfortable choice: either approve blind (unsafe), or leave Obsidian, switch to a terminal/SSH session on the worker host (or Telegram), read the plan there, and answer it there — making the Obsidian buttons unused for the highest-value gate kind in SASE.
- Closing that loop turns `]a` (`decisions:agent-walk-counts-waiting-tasks`) → Open Agent Card → `p` (View plan) → Read → Approve or Send Feedback → `Esc` into a cohesive, keyboard-first review flow entirely inside Obsidian.

### Where the original proposal's fallback breaks down

The task notes suggest:

> *"It would be great if we could render and view the plan file right there in Obsidian, but I'd be willing to settle for a link to the appropriate plan file (e.g. in that project's plans sidecar repo)."*

Code inspection across `sase`, `sase-core`, and `sase-bob` reveals why the sidecar-link fallback is a trap rather than a cheaper MVP:

| Fact Verified in Source | Location | Consequence |
| --- | --- | --- |
| Proposing a plan stages it only locally on the dispatch host (`~/.sase/plans/YYYYMM/<name>.md` + `<bundle_path>/plan.md`) | `sase/src/sase/llm_provider/_plan_utils.py` (`adopt_plan_into_sase`), `sase/src/sase/plan_gate.py` (`PLAN_RESOURCE_PATH`) | No URL exists in `<project>--plans` while the gate is pending. |
| Archiving to the `plans` sidecar runs only during terminal approval (`commit_plan=True`) | `sase/src/sase/_plan_approval_side_effects.py` (`archive_plan_for_approval`), `sase/src/sase/_plan_archive_approval.py` (`archive_approved_plan`) | A sidecar link cannot help decide whether to approve, reject, or request revisions. |
| Post-completion `plan:` evidence links are already handled | `sase-bob/src/bob_sase/evidence_links.py`, `bob-cli/src/native/agents/note.rs` | Once a run finishes and cites `plan:YYYYMM/foo.md` in evidence, `sase-bob` already resolves and pins a GitHub link in the Agent Note. |
| Pushing unapproved drafts to `<project>--plans` would be harmful | `sase/src/sase/_plan_archive_approval.py` | Pollutes sidecar git history with rejected drafts, leaks unreviewed plans to public sidecars, adds SSH push failure modes to proposal creation, and still forces a browser context switch. |
| The dispatch host's `sase_gateway` already serves `<bundle_path>/plan.md` | `sase-core/crates/sase_gateway/src/routes/mobile_handlers.rs` (`notification_detail`, `download_attachment`), `support.rs` (`build_attachment_manifests`) | Direct rendering in Obsidian requires **zero backend work** for V1 and works for both public and private projects across every configured worker machine. |

### Hidden gaps and safety bugs uncovered in the existing stack

Inspecting the actual code surfaced five non-obvious issues that must shape the design:

1. **Plan Decisions are currently invisible on the Agent Card (`142o-agent-gateway-model.js`).**
   - In `sase/src/sase/plan_gate.py`, plans with frontmatter `decisions:` put `"2 decisions · 🧠 1"` in `notes[1]` and compile `decision_<id>` into `options[].input_schema` — **not** into `options[].inputs`.
   - Because `sase-core` (`crates/sase_core/src/notifications/mobile.rs`) populates `GateOptionWire.inputs` only from `options[].inputs`, `bob-ledger-tools` sees `inputs: []` and enables `[Tale]`/`[Epic]` while displaying only `notes[0]` (`notes_summary`).
   - Clicking `[Tale]` submits `option_inputs: null`, which causes `sase/src/sase/plan_gate_decisions.py` (`normalize_plan_option_inputs`) to silently accept every decision's default (or error if a decision cannot resolve). Surfacing `notes[1]` on the card and rendering the frontmatter `decisions:` block clearly at the top of the plan closes this blind spot immediately — and prepares cleanly for interactive decision picking in Phase 2 (`POST /api/v1/actions/gate/{prefix}` already accepts `option_inputs`!).
2. **Gateway attachment `display_name` exposes host paths and internal files.**
   - `sase-core/crates/sase_gateway/src/routes/support.rs` (`build_attachment_manifests`) sets `display_name` to `normalize_home_path(&raw_path)`, which for v3 plan gates is `~/.sase/notification_gates/<id>/plan.md` — exposing the host path and hiding the human plan stem (`example_plan.md`, which sits in `notes[0]` and `action_data["original_plan_file"]`).
   - Worse, `attachment_candidates` also includes `action_data["agent_project_file"]` (`*.gp`, which contains `gh_*` project keys violating `decisions:project-labels-never-keys`) and `plan_request.json` (`*.json`). The client **must** select only the primary viewable Markdown/diff attachment and derive its human display label from `notes[0]` (falling back to the sanitized basename), never rendering raw host paths or `.gp` / `*_request.json` internals.
3. **Token TTL (5 minutes) and edit-in-place size checks will bite long reviews.**
   - `sase_gateway` mints attachment tokens with a 5-minute TTL (`default_attachment_token_ttl`) and rejects downloads with `400 invalid_request` if `metadata.len() != record.byte_size` (e.g., if the plan was edited in SASE TUI via `e` while the Agent Card was open) or `410 attachment_expired` if the user waited >5 minutes before clicking "View plan".
   - The client must handle both codes cleanly by performing **one automatic detail refresh** (`GET /api/v1/notifications/{gate_id}`) to obtain a fresh token + updated `gate_version`, retrying the download once, and surfacing a calm notice if `gate_version` changed.
4. **Content-Type omits `charset=utf-8`.**
   - `classify_attachment_display_name` in `sase-core/crates/sase_core/src/notifications/mobile.rs` returns `"text/markdown"` (pinned by `notification_handlers.rs` tests) without `; charset=utf-8`. Decoding `response.arrayBuffer` with `new TextDecoder("utf-8")` (falling back to `response.text`) guarantees Unicode/box-drawing/emoji never corrupt without touching `sase-core`.
5. **Fallback and already-answered gates discard attachment manifests today.**
   - `agentGatewayViewFromResponse` (`142o-agent-gateway-model.js`) returns early without attachments when a gate is `fallback` (e.g., `requires_tty` or structured inputs) or `already_answered`. A reviewer still wants to read the plan in both states! Attachment extraction must run independently of branch answerability.

---

## 2. Explicit Requirement Adjustments

The table below calls out every adjustment recommended to the original brief and why each is justified:

| # | Original Assumption | Recommended Adjustment | Justification |
| --- | --- | --- | --- |
| **A1** | Sidecar-repo link as acceptable fallback | **Drop the sidecar link at gate time; build direct gateway rendering as V1.** | Plans do not exist in `<project>--plans` before approval. Gateway attachment streaming already exists, making direct rendering *faster* and *safer* to ship than pre-pushing drafts. |
| **A2** | Scope across `sase`, `bob`, and `sase-bob` | **V1 lives solely in `bob-plugins` (`bob-ledger-tools`); keep `sase`, `sase-core`, `sase-bob`, and `bob-cli` untouched in V1.** | All required backend endpoints and metadata (`gate_id`, `GET /notifications/{id}`, `GET /attachments/{token}`) are already live. Defer additive gateway polish (`plan_summary`, clean attachment roles, interactive decisions) to Phase 2. |
| **A3** | "Render and view the plan file right there in Obsidian" | **Use an extended pure-DOM Inert Markdown Renderer — never `MarkdownRenderer.render`, never temp vault files.** | Enforces Bob's core trust boundary (*"Nothing an agent wrote is ever a link or an action"*), prevents `dataviewjs` RCE / `obsidian://` URI invocation / `![[...]]` transclusion, and avoids polluting `~/bob/` or triggering vault-sync. |
| **A4** | Plan viewer as a generic popup or link | **Expand `AgentCardModal` into a side-by-side Plan Review Studio (with narrow-screen stacking).** | Lets the reviewer scroll, copy quotes, inspect phases/decisions, and type grounded `Send Feedback` *while* reading the plan, without losing context or adding tab clutter. |
| **A5** | Only `PlanApproval` | **Support `PlanApproval` (Tale), `EpicApproval` (Epic & Legend), plus any other gate carrying a downloadable Markdown preview (`LaunchApproval`, `CustomGate`, `HITL`).** | Same exact `body.attachments` contract; `PlanApproval`/`EpicApproval` get first-class frontmatter header + Phase/Decision cards while `LaunchApproval` and `CustomGate` previews work out of the box. |
| **A6** | Unspecified behavior for unanswerable gates | **Enable read-only plan viewing in `ready`, `fallback`, and `already_answered` states.** | Even when a gate requires SASE TUI to answer (`requires_tty` / structured inputs) or was just answered pending harvest, reading the plan in Obsidian remains valuable. |
| **A7** | Unspecified platform scope | **Desktop Obsidian only in V1; preserve mobile's calm zero-network fallback.** | Matches existing `agent_card.gateway_answers` scope (shared Bob YAML config is desktop-only; Telegram owns mobile gate answers). |
| **A8** | Plan Decisions unmentioned | **Surface `notes[1]` (`N decisions · 🧠 M`) on the compact card and render a structured Decisions summary at the top of the plan in V1; wire interactive selection in Phase 2.** | Prevents accidental silent acceptance of default choices (especially memory decisions) when approving from Obsidian. |

---

## 3. Architecture & Alternatives Comparison

### End-to-End Data Flow (Recommended V1)

**Reader question:** Where does a pending plan live at gate time, and how does Obsidian fetch and render it safely without touching the vault or the plans sidecar?

```mermaid
---
title: "How does Obsidian view a pending plan without touching the vault?"
accTitle: "Pending plan data flow from dispatch host to Obsidian"
accDescr: "A pending plan lives in the dispatch host gate bundle, streams over the existing authenticated SASE gateway attachment endpoint, and renders through an inert DOM pipeline inside the Obsidian Agent Card; the plans sidecar receives it only after approval."
config:
  flowchart:
    rankSpacing: 28
    nodeSpacing: 24
    padding: 18
    subGraphTitleMargin:
      top: 6
      bottom: 14
    wrappingWidth: 280
---
flowchart TB
  subgraph HOST["Dispatch host (worker machine)"]
    direction TB
    BUNDLE["`**Gate bundle**<br/>Editable plan.md on host`"]
    GW["`**SASE gateway**<br/>Existing detail + attachment API`"]
    SIDECAR["`**Plans sidecar repo**<br/>Archived only after approval`"]
    BUNDLE -->|"streams raw bytes"| GW
    BUNDLE -.->|"commits on approval"| SIDECAR
  end
  subgraph OBS["Obsidian desktop (bob-ledger-tools)"]
    direction TB
    CARD["`**Agent Card modal**<br/>Fetches detail + 5m token`"]
    INERT["`**Inert plan renderer**<br/>Text nodes only, no vault write`"]
    STUDIO["`**Expanded review studio**<br/>Plan pane beside gate buttons`"]
    CARD ==>|"GET attachment token"| INERT
    INERT ==>|"paints inert DOM"| STUDIO
  end
  GW ==>|"HTTPS + Bearer token"| CARD
  STUDIO -->|"POST gate action"| GW
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3
  class BUNDLE,GW focus
  class SIDECAR muted
  class CARD focus
  class INERT,STUDIO outcome
  class INERT proposed
  class STUDIO proposed
  style HOST fill:none,stroke:#3B78C2
  style OBS fill:none,stroke:#2E7D4F
```

*Caption: A pending plan lives only in the dispatch host's gate bundle until approval, so Obsidian fetches it over the existing authenticated gateway attachment endpoint and renders it through an inert DOM pipeline without writing to the vault or waiting on the plans sidecar.*

### Alternatives Evaluated

| Approach | Works at Gate Time? | Zero Vault Writes? | Safe Against Agent Prompt Injection? | Keeps Gate Buttons Visible? | Repos Changed (V1) | Verdict |
| --- | :---: | :---: | :---: | :---: | --- | --- |
| **1. Gateway Attachment + Expanded Inert Review Studio (Recommended)** | **Yes** | **Yes** | **Yes** (pure DOM text nodes) | **Yes** (sticky right rail) | **1 (`bob-plugins`)** | **Recommended** |
| 2. Link to `<project>--plans` sidecar on GitHub | **No** (archived only after approval) | Yes | Yes (external browser) | No (leaves Obsidian) | 3 (`sase`, `sase-bob`, `bob-cli`) | **Reject** — broken at gate time unless drafts pollute sidecar git |
| 3. Write temp `.md` into vault & open normal note | Yes | **No** (triggers vault-sync, pollutes indexes) | **No** (`dataviewjs`/plugins run live) | No | 1 (`bob-plugins`) | **Reject** — violates Bob vault ownership & security |
| 4. Gateway Attachment + `MarkdownRenderer.render` + sanitizer | Yes | Yes | **Risky** (runs all Obsidian code-block processors before DOM sanitize) | Yes | 1 (`bob-plugins`) | **Reject** — `dataviewjs` executes *during* render before post-sanitization |
| 5. Stacked separate modal (`ProseSnapshotVersionModal` style) | Yes | Yes | Yes (if inert) | **No** (hides `[Tale]`/`[Send Feedback]` behind second modal) | 1 (`bob-plugins`) | **Inferior UX** — forces modal juggling when writing feedback |
| 6. Virtual `ItemView` tab only (no modal expansion) | Yes | Yes | Yes (if inert) | Partial (must duplicate card/gate controls in leaf) | 1 (`bob-plugins`) | **Great Phase 2 "Pop out to tab" addition**, too heavy as sole V1 path |

**Why Option 4 (`MarkdownRenderer.render` + post-DOM sanitizer) is a dangerous illusion:**
In Obsidian, `MarkdownRenderer.render` synchronously invokes every registered `MarkdownCodeBlockProcessor` (such as Dataview's `dataviewjs` evaluator) *during* the `render()` call — **before** the returned promise resolves and before any post-render DOM walk can run. Pre-filtering fenced info strings reduces risk, but Markdown edge cases (indented code inside blockquotes/lists, tilde vs backtick nesting, inline Dataview `` `= ...` `` expressions, HTML comments/tags, plugin post-processors) make blacklisting brittle. By contrast, extending `bob-ledger-tools`'s existing `241tqa-plugin-snapshot-inert-markdown.js` builds every element via `createElement` + `createTextNode` — making script execution, vault transclusion, and link navigation **structurally impossible**.

---

## 4. Detailed UX, Visual, and Interaction Design

### 4.1 Compact Agent Card (Before Expanding)

Keep the default `AgentCardModal` calm, compact (`max-width: 36em`), and fast — preserving the "20-second read of one run" principle from `bob-plugins/docs/agent-chips.md`.

Inside the existing `section.bob-agent-gateway`, replace the bare filename text with a **tactile, unmistakable Plan Document Row**:

```text
┌──────────────────────────────────────────────────────────┐
│ bob-cli-153                        [ ? Needs you · host ]│
│ plan approval                                            │
│ Fix captures so `%o` and `%sase` work with note bullets  │
│ bob-cli 🌐 · Plan · large · host                         │
│                                                          │
│ ┌─ Host-attested ──── Nothing attested yet ────────────┐ │
│ ├─ Agent says ─────── Nothing returned yet ────────────┤ │
│                                                          │
│ ┌─ Gate ───────────────────────────────────────────────┐ │
│ │ Tale ready for review                                │ │
│ │ Plan approval · 2 decisions · 🧠 1                   │ │
│ │                                                      │ │
│ │ ┌──────────────────────────────────────────────────┐ │ │
│ │ │ 📄 example_plan.md · 4.8 KB       [ p View plan ]│ │ │
│ │ └──────────────────────────────────────────────────┘ │ │
│ │                                                      │ │
│ │ [    Tale    ]  [   Reject   ]  [  Send Feedback  ]  │ │
│ │ gate 6a4934dd-d01… · v3:5e9453b0d5ed6449e773a        │ │
│ └──────────────────────────────────────────────────────┘ │
│                                                          │
│ [ d Drop ]  [ o Open note ]  [ esc Close ]               │
│ ▸ History                                                │
│ p view plan · d drop · o open note · h history · esc …   │
└──────────────────────────────────────────────────────────┘
```

**Design details for the compact trigger:**
- **Zero extra network calls on card open.** The compact row renders immediately from the `GET /api/v1/notifications/{gate_id}` response already fetched by `agentGatewayRefresh()` — using `notes[0]` for the clean plan filename (`example_plan.md`), `notes[1]` for the decisions count subtitle when present, and `attachments[i].byte_size` for the human-formatted size (`4.8 KB`).
- **On-demand fetch on expand.** Clicking the plan row (or pressing **`p`**) triggers `GET /api/v1/attachments/{token}` and expands the modal. (If the user opens the card only to check status or press `d Drop`, zero plan bytes are downloaded.)
- **Clear unavailable states.** If `attachment.downloadable === false` (e.g., missing on host, oversized > 20 MB, or symlinked), the row degrades cleanly to an inert muted line explaining why (*"Plan file unavailable on host"* / *"Plan file too large to preview"*), never a dead button.
- **No `gh_*` leaks, no raw host paths.** The filename is extracted from `notes[0]` (stripping `"Tale ready for review: "` / `"Epic ready for review: "` / `"Legend ready for review: "`), falling back to the sanitized basename of `display_name` (passing through `agentGatewaySafeText` to guarantee no `gh_*` project key can ever appear).

### 4.2 Expanded Plan Review Studio (Side-by-Side)

Clicking the document row or pressing **`p`** toggles `.is-plan-open` on `.modal.bob-agent-card-modal`, smoothly widening it from `36em` to `min(78rem, 94vw)` with bounded height `min(86vh, 58rem)` (matching `bob-conflicts`'s `.is-comparing` pattern, with zero animation under `prefers-reduced-motion` and honoring `bob-agent-card-modal`'s existing `animation: none`).

```text
┌───────────────────────────────────────────────────────────────────────────────────────────────┐
│                                 Modal: .bob-agent-card-modal.is-plan-open                     │
├──────────────────────────────────────────────────────────────┬────────────────────────────────┤
│ 📄 example_plan.md   [Tale] [medium] · 4.8 KB                │ bob-cli-153  [? Needs you · …] │
│ [ ≡ Outline ▾ ]  [ y Copy ]  [ ↻ Refresh ]  [ p Collapse ]   │ Fix captures so `%o` and …     │
├──────────────────────────────────────────────────────────────┤ bob-cli 🌐 · Plan · large      │
│ ╔═ Decisions (2 · 🧠 1 memory) — defaults apply on approve ╗ │                                │
│ ║ • grouping: By pane, matching footer hints  [default]    ║ │ ┌─ Gate ─────────────────────┐ │
│ ║   Why: keeps the footer's order             Jump to ↓    ║ │ │ Tale ready for review      │ │
│ ║ • 🧠 update_docs: Keep existing note text    [default]   ║ │ │ Plan approval · 2 decisions│ │
│ ║   Answer in SASE on host to change choices               ║ │ │                            │ │
│ ╚══════════════════════════════════════════════════════════╝ │ │ [          Tale          ] │ │
│                                                              │ │ [         Reject         ] │ │
│ # Fix `%o` and `%sase` with note bullets                     │ │ [      Send Feedback     ] │ │
│                                                              │ │                            │ │
│ ## Problem                                                   │ │ (When Send Feedback active)│ │
│ Today `parse_item` rejects a note bullet when...             │ │ ┌────────────────────────┐ │ │
│                                                              │ │ │ Feedback (required)    │ │ │
│ ## Changes                                                   │ │ │ Revise Phase 2 to...   │ │ │
│ ┌──────────────────────┬──────────────────────────┐          │ │ │                        │ │ │
│ │ File                 │ Change                   │          │ │ └────────────────────────┘ │ │
│ ├──────────────────────┼──────────────────────────┤          │ │ [ Send answer ] [ Cancel ] │ │
│ │ `src/capture/ast.rs` │ Allow note + sase blocks │          │ │                            │ │
│ └──────────────────────┴──────────────────────────┘          │ │ gate 6a4934dd… · v3:5e94…  │ │
│                                                              │ └────────────────────────────┘ │
│ ┃ DECISION · grouping = pane (default)                       │                                │
│ ┃ Group bindings by pane to match the footer hints.          │ ▸ Host-attested / Agent says   │
│                                                              │ ▸ History                      │
│ ```rust                                           [Copy]     │                                │
│ // Clean monospace block with optional diff tinting          │ [ d Drop ] [ o Open note ]     │
│ ```                                                          │                                │
├──────────────────────────────────────────────────────────────┴────────────────────────────────┤
│ j/k scroll · Space/u page · p collapse · y copy markdown · esc back out                       │
└───────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Why this layout feels effortless and beautiful:**
1. **Generous reading ergonomics.** The left pane scrolls independently (`overflow-y: auto; overscroll-behavior: contain`) with a centered reading measure (`max-width: 44rem` / ~70ch inside the pane), `font-family: var(--font-text)`, `line-height: 1.65`, and `user-select: text` — matching `bob-prose-snapshot-page` and native Obsidian Reading view.
2. **Feedback *while* reading.** Clicking `Send Feedback` opens the feedback textarea right inside the sticky right rail while the plan remains open and scrollable on the left. You can read a file path or phase description, highlight and copy a phrase straight from the plan, and type concrete feedback without switching screens.
3. **Structured Frontmatter Header (zero YAML wall).** Raw YAML frontmatter is parsed safely (`parseYaml`) and promoted into scannable UI rather than a wall of monospace text:
   - **Tale:** Tier badge (`Tale`), size pill (`xsmall` / `small` / `medium`), optional `model:` override badge, optional `expect_commit: false` pill.
   - **Epic / Legend:** Tier badge (`Epic` / `Legend`), phase count (`5 phases`), optional `research:` refs (as inert monospace pills), and a collapsible **Phases** table listing each phase's `id`, `size`, `depends_on`, `model`, and `description`!
   - **Decisions Banner:** Rendered only when frontmatter contains `decisions:`. Shows each decision's `ask`, choices (badging the `default` choice), `why`, memory 🧠 mark, and a smooth scroll jump button to its first `> [!decision]` callout in the body — plus an honest callout that approving in Obsidian uses defaults (until Phase 2 adds interactive decision toggles).
   - **Raw Properties disclosure:** A collapsed `<details>Properties</details>` toggle stays available at the bottom of the header if the reviewer wants to inspect exact YAML keys.
4. **Native-feeling Obsidian Callouts — rendered purely inert.**
   - Standard callouts (`> [!note]`, `> [!tip]`, `> [!warning]`, `> [!important]`, `> [!caution]`) map to styled `.bob-plan-callout[data-callout="<type>"]` containers using Obsidian's own CSS theme variables (`--callout-info`, `--callout-tip`, `--callout-warning`, `--callout-error`), inheriting the user's light/dark theme automatically.
   - **SASE Decision callouts (`> [!decision] <id> = <key>`)** get special treatment mirroring SASE TUI's `classify_callout` (`plan_decision_document.py`):
     - The branch matching the decision's `default` gets a clean accent border + `default` pill.
     - Alternative branches render slightly muted with a dashed border (`opacity: 0.78`) — never hidden, immediately distinguishing what runs by default from the alternative!
5. **Real GFM Tables, Code Blocks, and Diff Highlighting.**
   - Tables (`| col | col |`) parse into real semantic `<table><thead><tbody>` with column alignment (`:---`, `:---:`, `---:`) wrapped in an `overflow-x: auto` container so wide tables scroll locally without breaking the page layout.
   - Fenced code blocks display a subtle top header bar with the language label (`python`, `rust`, `diff`, …) and a pure-text **Copy** button; executable Obsidian languages (`dataview`, `dataviewjs`, `tasks`, `query`, `base`, `sase`, `bob-*`) carry the dashed inert treatment and caption (`dataviewjs · inert preview`).
   - `diff` / `patch` fences get clean line-level tinting (`+` green/bold left bar, `-` muted red/dashed left bar, `@@` hunk header accent) — pure `<span>` + `createTextNode`, zero `innerHTML`.
   - Optional best-effort syntax tokenization: if `window.Prism?.tokenize` is available for an allowlisted safe grammar, emit pure `span.token.<type>` elements via `createTextNode` (never `Prism.highlight` HTML strings!), degrading seamlessly to plain monospace when absent (including in Node unit tests).
6. **Lightweight Outline Jump (`≡ Outline ▾`).**
   - Plans longer than ~3 headings populate a compact outline popover/dropdown in the plan toolbar listing every `H1`–`H3` (and each Epic phase heading), allowing one-click jump within the scroll pane — especially valuable for 400-line Epic plans.
7. **Responsive Narrow Layout & Accessibility.**
   - Below `@media (max-width: 900px)`, the two columns stack vertically: scrollable plan pane on top, compact sticky Gate action bar at the bottom (`border-top`, max-height ~35vh), so smaller laptop windows remain fully usable.
   - **Monochrome-first & forced colors (`@media (forced-colors: active)`):** Shape and words always carry state (solid vs dashed borders for default vs alternative decision callouts, explicit labels on pills, `CanvasText`/`Highlight` outlines).
   - **Reduced motion (`@media (prefers-reduced-motion: reduce)`):** `scroll-behavior: auto`, zero transitions/animations.

### 4.3 Keyboard Choreography (`decisions:q-and-ctrl-bracket-mirror-esc`)

Every Bob panel follows `decisions:q-and-ctrl-bracket-mirror-esc` (`Esc`, `q`, and `Ctrl+[` back out one layer and then close, through Esc's own dispatch, with `q` typing normally inside text controls):

| State | `Esc` / `Ctrl+[` | `q` (outside textarea) | `p` (outside textarea) | Navigation / Utility Keys (outside textarea) |
| --- | --- | --- | --- | --- |
| Compact Agent Card | Close modal | Close modal | Expand plan studio | `o` open note · `h` history · `d` drop |
| Expanded Plan Studio | Collapse back to compact card (one layer back-out!) | Collapse back to compact card | Collapse back to compact card | `j`/`k` scroll line · `Space`/`d`/`u` half-page · `g`/`G` top/bottom · `y` copy Markdown · `r` refresh plan (when `request-changes` isn't active) |
| Expanded Plan Studio + Feedback textarea open | Cancel feedback (stay in expanded studio!) | Types literal `q` in textarea | Types literal `p` in textarea | `Ctrl/Cmd+Enter` submit feedback |

*Note on `g`/`G` and `d`:* When the plan studio is expanded, `d` should **not** accidentally trigger `Drop` while reading! Scope plan-scroll keys cleanly: keep `j`/`k`/`PageDown`/`PageUp`/`Space`/`Shift+Space`/`Home`/`End` (and `Ctrl+d`/`Ctrl+u` for vim half-page scroll!) so bare `d` never collides with the card's `d Drop` shortcut, and keep `p` (toggle plan) and `y` (copy Markdown) completely collision-free!

---

## 5. Protocol, Caching, and Reliability

### Request & Recovery Sequence

**Reader question:** What happens when a reviewer opens a plan, when the 5-minute attachment token expires or the plan is edited on the host, and when they submit their gate decision?

```mermaid
---
title: "Fetch, recover, and answer a plan gate"
accTitle: "Plan gate fetch, recovery, and answer sequence"
accDescr: "Obsidian fetches notification detail, downloads the plan attachment on demand, retries once if the 5-minute token expired or file size changed, and posts the gate answer with expected_version."
config:
  sequence:
    mirrorActors: false
    diagramMarginX: 12
    diagramMarginY: 8
    actorMargin: 28
    width: 140
    messageMargin: 22
    boxMargin: 6
---
sequenceDiagram
  autonumber
  participant C as Obsidian Card
  participant G as SASE Gateway
  participant B as Gate Bundle
  C->>G: GET notifications/{id}
  G->>B: Stat plan.md, mint 5m token
  G-->>C: Branches + attachment token
  C->>G: GET attachments/{token}
  alt Token valid, size intact
    G->>B: Verify path and size
    G-->>C: 200 UTF-8 Markdown
  else 410 expired or 400 resized
    G-->>C: Typed error
    C->>G: Refresh notifications/{id} once
    G-->>C: Fresh token + gate_version
    C->>G: Retry attachments/{token}
    G-->>C: 200 latest Markdown
  end
  C->>G: POST actions/gate/{id}
  G->>B: Apply answer + expected_version
  G-->>C: 200 answered (card locks)
```

*Caption: Obsidian downloads the plan only on demand using the detail response's short-lived attachment token, automatically refreshes once if the token expired or the host file changed size, and pins the final gate answer to the matching `gate_version`.*

### Attachment Selection Rules (Pure, Deterministic)

Given a `MobileNotificationDetailResponseWire` (`body`):

1. **Collect candidate attachments** from `Array.isArray(body.attachments) ? body.attachments : []`.
2. **Exclude internal/host-only noise** by basename (case-insensitive):
   - Any `*.gp` file (`agent_project_file`)
   - `plan_request.json`, `question_request.json`, `hitl_request.json`, `launch_request.json`, `request.json`, `response.json`
3. **Select the primary document**:
   - For `action.kind` in `["plan_approval", "epic_approval"]`:
     - Prefer the attachment whose normalized path matches `action.plan_file` (when present) and `kind === "markdown"`, else the first attachment with `kind === "markdown"`.
     - Derive `displayLabel`: strip `"<Tier> ready for review:"` prefix from `notes[0]` (validated through `agentGatewaySafeText`, rejecting `gh_*`), else sanitized basename of `display_name` (`"plan.md"`).
   - For `launch_approval`, `hitl`, `custom_gate`:
     - Prefer the first non-excluded attachment with `kind === "markdown"`, else `"diff"`, else `"text"`.
     - Derive `displayLabel` from sanitized basename only (never full host path).
4. **Validate downloadability**:
   - `downloadable === true`, `path_available !== false`, `typeof token === "string" && /^[A-Za-z0-9._:-]{1,256}$/.test(token)`.
   - Enforce a client render cap: `AGENT_PLAN_MAX_RENDER_BYTES = 512 * 1024` (512 KB). Typical SASE plans are 3–40 KB; files over 512 KB (up to the gateway's 20 MB limit) display a safe warning banner with byte size instead of risking UI stall in Electron.

### Edge Cases & Failure Modes Matrix

| Failure / Race Condition | Gateway Signal | Client Behavior |
| --- | --- | --- |
| **Token expired (> 5 min idle before clicking View)** | `410` (`code: "attachment_expired"`) | Silently refresh `GET /api/v1/notifications/{gate_id}` **once** to mint a fresh token, then retry `GET /api/v1/attachments/{token}`. If retry fails, show error + `Retry` button. |
| **Plan edited on host (`e` in SASE TUI) while card open** | `400` (`code: "invalid_request"`, size changed) or `gate_version` changed on refresh | Refresh `GET /api/v1/notifications/{gate_id}` **once**; update stored `gateVersion` and `branches` AND download latest Markdown. Show subtle top banner: *"Updated on `<machine>` — showing latest revision."* |
| **Gate answered elsewhere while reading plan** | Refresh returns `already_handled` / `dismissed`, or `POST` returns `409` | Keep the already-loaded plan readable in the left pane (so the user isn't yanked away mid-sentence!), lock right-rail gate buttons to *"Already answered · waiting for harvest"*. |
| **Gateway unreachable / timeout (5 s)** | Network error / timeout | Plan pane shows calm inline message (*"`<machine>` gateway disconnected — could not load plan"*) + `Retry` button. Gate buttons remain untouched/safe. |
| **Session expired (`401` / `403`)** | HTTP `401` / `403` | Transition gate view to `unauthorized` (*"`<machine>` session expired — pair again"*) + `Pair again` button. Never leak bearer token (`agentGatewayRedact`). |
| **Modal closed mid-download** | In-flight promise resolves after `onClose()` | `planRequestSeq` single-flight guard + `this.closed` check discards late response cleanly with zero DOM writes. |
| **Repeated open/collapse in same modal session** | None | Cache fetched Markdown in memory keyed by `(gateId, gateVersion, attachmentToken)` so collapsing and reopening `p` is instantaneous (0 ms, 0 network requests). Clear cache on `Refresh` or modal close. |
| **Plan contains malicious Markdown (`dataviewjs`, `<script>`, `obsidian://`, `![[secret]]`)** | Raw bytes delivered | Pure inert DOM renderer builds every node with `createElement` + `createTextNode`: zero script execution, zero plugin post-processors, zero vault transclusion, zero clickable links. |
| **Plan has malformed YAML frontmatter or huge lines** | Raw UTF-8 text | Frontmatter parser catches errors and falls back to rendering body as-is; `overflow-wrap: anywhere` and `overflow-x: auto` on tables/code prevent horizontal blowout. |
| **Multiple machines (`host-a` vs `host-b`)** | `dispatch_host` on Agent Note | Attachment download uses the exact same `this.gateTarget` and credential resolved for `GET /api/v1/notifications/{gate_id}` — never sends `host-b`'s attachment token to `host-a`'s gateway. |

---

## 6. Recommended Solution & Implementation Blueprint

### 6.1 V1 (Ship Immediately — Single Repository: `bobs-org/bob-plugins`)

All V1 work lives in `plugins/bob-ledger-tools/` following the repo's fragment architecture (`AGENTS.md`: committed source fragments in `src/`, each ≤ 1,000 lines, listed in `src/fragments.json`, built via `npm run build` and verified with `npm test` + `bob plugins sync`).

#### Proposed Fragment Layout

1. **`src/142o-agent-gateway-model.js`** *(small targeted extension)*:
   - Add pure helper `agentGatewayPrimaryDocument(body)` extracting `{ id, token, label, kind, byteSize, downloadable, unavailableReason }` from `body.attachments`, `body.notes`, and `body.action` — filtering out `.gp` and `*_request.json`, sanitizing `gh_*`, and running for `ready`, `fallback`, and `already_answered` states.
   - Surface `notes[1]` (e.g., `"2 decisions · 🧠 1"`) as a safe `subtitle` / `decisionsHint` on the view model when present.
   - Add `agentGatewayAttachmentPath(token)` validating token charset before building `/api/v1/attachments/{token}`.
2. **`src/142oa-agent-plan-model.js`** *(new pure fragment, ~250–350 lines, zero Obsidian imports)*:
   - Frontmatter extractor + structured plan metadata parser:
     - `tier` (`tale` | `epic` | `legend`), `size`, `model`, `expect_commit`, `research[]`
     - `phases[]` (`id`, `title`, `size`, `depends_on[]`, `model`, `description`, `expect_commit`)
     - `decisions[]` (`id`, `kind`, `ask`, `choices[]`, `default`, `why`, `isMemory`)
   - Heading outline extractor (`H1`–`H3` + anchor slugs) for the Outline jump menu.
   - Decision callout classifier (`> [!decision] <id> = <key>` → `"default"` | `"alternative"` | `"unknown"`), mirroring SASE's `classify_callout`.
   - `formatByteSize(bytes)` helper (`4.8 KB`, `1.2 MB`).
3. **`src/142ob-agent-plan-inert-render.js`** *(new pure DOM fragment, ~350–450 lines, zero Obsidian imports, zero `innerHTML`)*:
   - Reuses or extends the proven `241tqa-plugin-snapshot-inert-markdown.js` text-node-only discipline:
     - Real semantic GFM `<table>` parser with alignment & horizontal scroll wrapper.
     - Nested Obsidian callout parser (`> [!type] title`) supporting paragraphs, lists, and code fences inside callouts, plus `decision` branch highlighting (`data-decision-state="default|alternative"`).
     - Fenced code blocks with language badge, inert warning caption for query/plugin languages (`dataview`, `dataviewjs`, `tasks`, `query`, `base`, `sase`, `bob-*`), diff `+`/`-`/`@@` line styling, pure-text Copy button, and optional zero-`innerHTML` `Prism.tokenize` syntax coloring.
     - Safe inline formatting (inline code, bold, italic, strikethrough, highlight, inert wikilinks/links with hover URL/target tooltip, inert embed placeholders `⧉ name`).
     - Structured Plan Header DOM builder (tier/size/phase pills, collapsible Phases table for Epics/Legends, Decisions summary banner with jump buttons, collapsed raw `Properties` `<details>`).
4. **`src/271m-plugin-agent-gateway.js`** *(transport + modal studio wiring — or split studio DOM into `src/271ma-plugin-agent-plan-studio.js` to stay well below the 1,000-line fragment cap!)*:
   - Add `agentGatewayFetchAttachmentText(token, options)` using `obsidianRequestUrl` (with `TextDecoder("utf-8")` on `arrayBuffer`, fallback `response.text`, `AGENT_GATEWAY_GET_TIMEOUT_MS` timeout, bearer token redaction, and `AGENT_PLAN_MAX_RENDER_BYTES` cap).
   - Add `AgentCardModal.prototype.agentPlanToggle()` / `agentPlanLoad({ forceRefresh })` with single-flight `planRequestSeq`, in-modal cache keyed by `(gateId, gateVersion, token)`, one-shot auto-recovery on `410 attachment_expired` / `400` size-changed, and `y` copy-Markdown handler.
   - Update `AgentCardModal` layout wrapper so `.is-plan-open` shifts cleanly into the two-column grid (`.bob-agent-plan-pane` left + `.bob-agent-card-rail` right), keeping `Send Feedback` live in the right rail.
   - Wire layered `Esc` / `q` / `Ctrl+[` via `bobCardWireCloseKeys`: feedback open → cancel feedback; plan expanded → collapse plan; compact card → close modal.
   - Add `p` keybinding to `agentCardOnKeyDown` (when a viewable document exists and not typing in a text control) and update the dynamic hint line (also fixing the existing minor duplicate `esc close` hint if convenient).
5. **`styles.css`** & **`docs/agent-chips.md`**:
   - Add `.modal.bob-agent-card-modal.is-plan-open`, `.bob-agent-plan-*` layout, callout, table, code-block, decision-banner, narrow-screen responsive stack (`@media (max-width: 900px)`), `@media (forced-colors: active)`, and `@media (prefers-reduced-motion: reduce)` rules.
   - Update `docs/agent-chips.md` under `#agent-card-gateway` documenting plan viewing, hotkeys (`p`, `y`, layered `Esc`/`q`/`Ctrl+[`), and the inert rendering trust boundary.

### 6.2 Phased Roadmap

| Phase | Scope | Repositories | Effort | Value |
| --- | --- | --- | --- | --- |
| **Phase 1 (V1 — Ship First)** | Expandable Plan Review Studio in `AgentCardModal`, on-demand `GET /api/v1/attachments/{token}` fetch + 410/400 recovery, upgraded pure-DOM Inert Markdown Renderer (tables, callouts, diff/code, frontmatter header, Epic phase table, read-only Decisions banner), layered `Esc`/`q`/`Ctrl+[` & `p`/`y` hotkeys, full unit tests | `bob-plugins` (`bob-ledger-tools`) | **M** (1 PR, ~1,100 LOC + tests) | Solves 95% of the pain immediately with zero backend risk |
| **Phase 2 (Interactive Decisions & Gateway Hygiene)** | (a) Expose additive `plan_summary` (human filename, tier, counts, frozen decision definitions) on `MobileActionDetailWire::PlanApproval` / `EpicApproval` and exclude/tag internal `.gp` attachments in `sase-core`; (b) Make Decisions rows interactive in the Obsidian Plan Studio (live callout re-tinting + sending `option_inputs: { approve: { decision_<id>: ... } }` to the already-supporting gateway endpoint); (c) Add a **"Pop out to tab"** (`ItemView`) button for deep side-by-side comparison against vault notes | `sase-core`, `bob-plugins` | **M** | Brings Obsidian close to full SASE TUI parity for decision-bearing plans and long Legends |
| **Phase 3 (Optional Post-Approval Companion)** | When a Plan/Epic gate is approved and archived to `<project>--plans`, let `sase-bob` record the verified `plan:` archive link on the Agent Note / Agent Card so reviewers can revisit the approved plan on GitHub even after `gate_id` clears | `sase-bob`, `bob-cli`, `bob-plugins` | **S–M** | Nice continuity after the gate closes (complements `evidence_links.py`) |

---

## 7. Verification & Acceptance Test Plan

### Automated Unit Tests (`bob-plugins` Node suite, `npm test`)

1. **Pure model & attachment selection (`142o`, `142oa`)**:
   - Picks `plan.md` over `*.gp` and `plan_request.json`; never leaks `gh_*` project keys or host `~/` paths into UI labels.
   - Extracts clean filename from `Tale ready for review: …`, `Epic ready for review: …`, `Legend ready for review: …`, and falls back safely to basename.
   - Retains viewable attachment on `ready`, `fallback` (`requires_tty` / structured inputs), and `already_answered` responses.
   - Parses Tale, Epic (with `phases[]`), Legend (with `research[]`), and `decisions:` (choice, toggle, memory 🧠) frontmatter; survives malformed YAML without throwing.
   - Rejects malformed tokens, non-downloadable manifests, and oversized byte counts (> 512 KB cap).
2. **Inert renderer security & fidelity (`142ob`)**:
   - **Security adversarial vectors:** Assert rendered DOM contains **zero** `<script>`, `<iframe>`, `<img>`, `<object>`, `<embed>`, `<form>`, `<style>`, `<a>`, or `on*` attributes when fed `<script>alert(1)</script>`, ```` ```dataviewjs\nrequire('fs')...``` ````, `![[Private Note]]`, `[click](obsidian://bob-ref?...)`, `[x](javascript:alert(1))`, and `![px](https://evil.example/track.png)`.
   - **Fidelity vectors:** Semantic `<table>` with alignment; nested `> [!note]` and `> [!decision] id = key` callouts (verifying `default` vs `alternative` styling); fenced `diff` line classes; inline code/emphasis/links with hover title; heading outline extraction.
3. **Transport, recovery, and modal state (`271m`, `271l`)**:
   - On-demand fetch: opening `AgentCardModal` calls `GET /notifications/{id}` only; `GET /attachments/{token}` fires only on `p` / click.
   - Caching: collapse + reopen reuses cached Markdown with zero extra requests.
   - Single-shot recovery: stub `410 attachment_expired` and `400` size-changed → assert exactly one `GET /notifications/{id}` refresh + one retry + updated `gateVersion` used on subsequent `POST /actions/gate/{id}` + revision-updated banner shown.
   - Double-tap / stale close safety: closing modal mid-fetch discards late payload; token never appears in notices/DOM (`agentGatewayRedact`).
   - Layered close keys (`decisions:q-and-ctrl-bracket-mirror-esc`): `Esc` / `Ctrl+[` / `q` cancels feedback → collapses plan studio → closes modal; `q` and `p` type literally inside feedback textarea.
   - Mobile invariant: zero network calls on mobile (`Platform.isMobile === true`).
   - Run `npm run build:check && npm test && npm run docs:check`.

### Manual End-to-End Verification (Live Obsidian + Worker Gateway)

1. Trigger a real `PlanApproval` gate (Tale) and an `EpicApproval` gate (multi-phase Epic with `decisions:`) on a remote paired worker host.
2. Walk to the task with `]a` → open Agent Card → confirm compact card shows the document row (`example_plan.md · N KB`) and decisions subtitle with zero plan download yet.
3. Press `p` → confirm smooth expansion into the two-column studio, structured frontmatter header, phase table / decisions banner, crisp tables/code/callouts, and `user-select: text`.
4. Click `Send Feedback` → confirm feedback box opens in the right rail while the plan remains scrollable on the left; press `Esc` to cancel feedback (staying in studio), `p` or `Esc` to collapse, `Esc` to close.
5. Wait >5 minutes (or edit the plan in SASE TUI) and click `Refresh` / `View plan` → confirm automatic token refresh and updated plan text without error.
6. Approve (`Tale` / `Epic`) or send feedback directly from the expanded studio → confirm gate executes cleanly on the remote host and the card locks to *"Answered · waiting for harvest"*.
7. Resize Obsidian below 900px and test dark mode, light mode, and forced-colors high contrast.

---

## References & Governing Decisions

- **Obsidian Agent Card & Gateway:** `bobs-org/bob-plugins` — `plugins/bob-ledger-tools/src/142n-agent-card-model.js`, `142o-agent-gateway-model.js`, `271l-plugin-agent-card.js`, `271m-plugin-agent-gateway.js`, `241tqa-plugin-snapshot-inert-markdown.js`, `241xc-plugin-card-close-keys.js`, `plugins/bob-conflicts/styles.css`, `docs/agent-chips.md`.
- **SASE Gateway Attachment & Gate Wire Contracts:** `sase-org/sase-core` — `crates/sase_gateway/src/routes/mobile_handlers.rs`, `routes/support.rs`, `routes/state.rs`, `host_bridge.rs`, `contract.rs`; `crates/sase_core/src/notifications/mobile.rs`.
- **Plan Lifecycle, Decisions & Post-Approval Archiving:** `sase-org/sase` — `src/sase/plan_gate.py`, `src/sase/plan_gate_decisions.py`, `src/sase/_plan_approval_side_effects.py`, `src/sase/_plan_archive_approval.py`, `src/sase/llm_provider/_plan_utils.py`, `src/sase/notification_gates/service_assembly.py`, `src/sase/ace/tui/modals/plan_decision_document.py`.
- **Bob ↔ SASE Bridge & Agent Note Contract:** `bobs-org/sase-bob` (`src/bob_sase/gateway.py`, `evidence_links.py`), `bobs-org/bob-cli` (`docs/agents.md`, `src/native/agents/note.rs`).
- **Governing Decisions:** `bob-cli` `decisions:q-and-ctrl-bracket-mirror-esc`, `decisions:agent-walk-counts-waiting-tasks`, `decisions:machine-owns-agent-request`; `sase` `decisions:gates-never-block`, `decisions:project-labels-never-keys`, `decisions:rust-core-required`.
