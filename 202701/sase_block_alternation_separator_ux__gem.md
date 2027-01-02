# Alternation (`%{ foo | bar }`) and Separator (`---`) UX for SASE Blocks in Obsidian and Bob Mac Capture

> **Task**: `dev-69` (`sase_bob.md#^alt-sase-block-support`) · **Researcher**: `gem` (`dev-69.gem`)
> **Scope**: UX design, architectural critique, defect audit, and implementation plan across `sase`, `sase-core` (`sase_core` + `sase_macro_lsp`), `bob-plugins` (`bob-sase`), `bob-mac-capture`, `bob-cli`, and `sase-bob`.
> **Prior Context**: Builds on landed swarm execution in SASE blocks (`dev-4f`, `plan:202612/swarm_blocks.md`, `research:202612/swarm_blocks_one_owner/swarm_blocks_one_owner__final.md`).

---

## 1. Executive Verdict & Critique of the Plan

### Is this a good idea?

**Yes — and it is more urgent than the task brief implies.**

The task brief frames this as a polish pass ("since alternations already work in sase blocks"). A full code audit across all six repositories shows that while *execution and validation* of `%{ ... }` and `---` landed in `dev-4f`, **interactive authoring inside alternations is actively broken or destructive today** across `sase-core`, `sase-macro-lsp`, and both clients' shared completion contract:

1. **Model completion inside `%m:%{...}` is completely dead** (`sase_core::editor::directive::context::directive_percent` binds `%` to `%{` instead of `%m:`, `sase_macro_lsp` drops `{`/`|` triggers, and both clients' whitespace-only `saseToken` never fires across the spaces inside `%m:%{ op` or `%m:%{ opus | ha`).
2. **Colon-directive completion inside `%{...}` deletes `}` and `|`** (`unterminated_body_end` scans only to ASCII whitespace, so completing `opus` in `%{%m:op}` or `%{%m:op|%m:sonnet}` overwrites the closing brace or pipe).
3. **Model shortcuts (`=alias`, `==model`) fail inside unspaced alternations** (`%{=la}`, `%{opus|=la}`, `%m:%{=la}` all fail because `shortcut_left_boundary` rejects `{` and `|`).
4. **Unspaced alternations break client completion state in both Obsidian and Capture Panel** (`%{#` defeats the bare-`#` quiet guard and dumps the full macro catalog; `%{%m:opus|%m:so` anchors the menu at column 0 and lets `Esc` silence the entire expression; `%{foo|bar` fires futile LSP requests on every prose keystroke).
5. **Visual and structural affordances are severely lopsided or missing**:
   - Capture Panel ignores the `alternation` and `separator` LSP semantic token modifiers completely (`%{`, `|`, `}` paint as muted gray text; unclosed `%{` is faint gray instead of error red) and has zero auto-pairing or `onTypeFormatting`.
   - Obsidian paints `%{` and `|` purple/bold, but its CSS rule order clobbers branch-name (`name=`) highlighting and hides unclosed-brace error styling; its offline lexical fallback misses `%{}` and `---` entirely; and its Live Preview / Reading View card (`069-card.js`) **already receives `preview.swarm`** from `sase bob preview` yet discards it instead of displaying an agent-count pill or visual step dividers!
   - Neither client — nor even the Prompt Composer — highlights `---` inline, offers `%wait:` completion for `%id:<name>` step labels defined in earlier `---` segments of the same block, or provides hover explanations for `%{`, `|`, `}`, `---`, or bare `%wait`.

Delivering first-class authoring for `%{ ... }` and `---` turns swarm blocks from a syntax power users have to memorize and hand-format into an intuitive, low-friction, visually legible workflow.

### Would I take a different approach? — 5 Explicit Requirement Adjustments

The brief asks to *"aim for as good (or, preferably, even better) support as provided by the prompt composer."* Copying the Prompt Composer literally would hurt both Obsidian and Capture Panel in subtle ways. I recommend **five explicit adjustments** to the requirements:

| # | Implicit Assumption from "Match Prompt Composer" | Recommended Adjustment | Rationale |
|---|---|---|---|
| **1** | Replicate the Prompt Composer's **multi-pane stack UI** (`PromptTextArea` per `---` segment + `g-`/`gj`/`gk`/`gJ`/`gK` pane widgets). | **Do NOT split ` ```sase ` blocks into nested multi-pane widgets.** Render `---` as a **styled inline step divider** inside the single text buffer, paired with a `Ctrl+G -` step-insertion shortcut, step-header labels, and cross-segment `%wait:` completion. | Obsidian's CodeMirror 6 buffer and Mac Capture's `NSTextView` rely on contiguous markdown text for native undo, multi-line selection, copy/paste, Vim motions, and fence boundary invariants. Prompt Composer's multi-pane widget exists because its TUI modal has no markdown document around it; inside notes and capture drafts, an inline visual divider is cleaner, safer, and *better* integrated. |
| **2** | Port **both** Prompt Composer Add-modes (`=` / `==` model Add-mode and `+` project Add-mode). | **Port Model Add-mode (`=` / `==` → `%m:%{a \| b}`) ONLY. Explicitly exclude `+project` Add-mode inside `sase` blocks.** | `sase-core` (`analyze_sase_block`) and `sase-bob` forbid multiple projects in a single `sase` block (`multiple_projects_in_sase_block`). Offering `+proj` Add-mode would help users generate guaranteed validation errors. |
| **3** | Delegate auto-pairing (`%{` → `%{  }`, `\|` spacing) to LSP `textDocument/onTypeFormatting` so clients stay maximally thin. | **Use a shared pure edit-rules twin driven by one cross-language golden contract fixture** (Rust canonical source + thin JS/Swift twins, mirroring `sase-completion-contract.json` and `020-task-fences-twin.js`) for synchronous 0 ms keystroke edits; keep LSP `onTypeFormatting` for server-knowledge edits like `(` spacer collapse. | `decisions:capture-keystrokes-have-latency-budgets` enforces tight per-keystroke Mac p95 budgets and "hold, never blank" smoothness. An async LSP round-trip on `{` or `\|` causes visible caret race/flicker during fast typing, breaks offline/while-LSP-starts, and breaks single-step undo. Even the Prompt Composer keeps `_alt_syntax_editing.py` pure and synchronous off the event loop! |
| **4** | Treat `bob-cli` as a target repo for alternation/`---` editor intelligence (the task instructions ask to explore `sase`, `bob-cli`, and `sase-bob`). | **Keep `bob-cli` changes at zero (or doc-only).** All semantic truth belongs in `sase-core` / `sase-macro-lsp`; UI/editing belongs in `bob-plugins` (`bob-sase`) and `bob-mac-capture`; `sase-bob` already returns `preview.swarm`. | `decisions:task-owned-sase-blocks` and `decisions:mac-capture-is-a-thin-client` establish that `bob-cli` treats `sase` block payloads as opaque UTF-8 (and `bob-cli`'s own tests in `tests/sase_block.rs:485-580` already verify that `---` inside child fences is safely isolated from item splits and YAML frontmatter). Teaching `bob-cli` about `%{}` or `---` would violate that boundary for zero user benefit. |
| **5** | Scope strictly to parity with the Prompt Composer. | **Surpass the Prompt Composer in 5 high-leverage, SASE-block-specific ways** that fit naturally into the existing LSP & preview stack: (a) `%wait:` completing earlier-segment `%id:<name>` step labels in the same block, (b) filtering block-forbidden directives (`%repeat`, `%dispatch`, `%clan`, `%proc`) out of `bob_block=1` completion, (c) one-keystroke `Ctrl+G -` step insertion that **auto-promotes a Capture Panel `%sase:` tail into a child ` ```sase ` fence**, (d) inline `---` visual step dividers + live swarm summary pills (`3 agents · +land`), and (e) rich hover cards for `%{`, `\|`, `}`, `---`, and bare `%wait`. | These address the exact pain points unique to writing multi-step swarms inside Bob task blocks — pain points the Prompt Composer does not solve either. Moreover, (a), (b), and (e) live in `sase-core` / `sase-macro-lsp`, so Neovim and future Prompt Composer LSP integration benefit automatically too. |

---

## 2. Ground-Truth Audit: Prompt Composer vs. Obsidian vs. Capture Panel vs. `sase-macro-lsp`

Every cell below is verified directly against current source code across all six repositories.

| Capability | Prompt Composer (`sase`) | `sase-core` + `sase-macro-lsp` | Obsidian (`bob-plugins/plugins/bob-sase`) | Capture Panel (`bob-mac-capture`) |
|---|---|---|---|---|
| **Auto-pair `%{` → `%{  }`** | Yes (`_alt_syntax_editing.py:66-102`, `_prompt_text_area_key_pairing.py:134-149`); safe before EOL, space, `)]}>`, `.,;:!?`; Jinja carve-out for `%{%`, `%{{`, `%{#`. | Not provided (`onTypeFormatting` only triggers on `(` in `server/mod.rs:212-217`). | **No** (Obsidian's generic `{}` auto-pair produces unspaced `%{}` and leaves caret cramped). | **No** (zero auto-pairing of any kind). |
| **Smart `\|` separator spacing & comma trim** | Yes (`_alt_syntax_editing.py:105-204`); normalizes trailing comma/whitespace, inserts ` \| `, skips Jinja filter zones, quotes, nested parens/brackets, unclosed cross-line openers. | Not provided. | **No**. | **No**. |
| **`}` overtype & paired Backspace on `%{  }`** | Yes (`_paired_text_editing.py:101-130`, `_prompt_text_area_key_pairing.py:85-160`). | N/A (client keystroke). | **No** (Backspace inside `%{  }` deletes only one space; overtyping `}` inserts a second `}`). | **No**. |
| **Directive/macro completion inside `%{...}`** | Via Python/Rust helpers. | **Broken**: `unterminated_body_end` eats `\|` and `}` (`directive/context.rs:413-431`). `completion.rs:153` drops `{` & `\|` triggers. | **Broken** via shared `saseToken` (`067-contract.js:6-22`): `%{#` leaks full catalog, `%{foo\|bar` spams LSP, menu anchors at `%{`. | **Broken** identically via shared `SaseCompletionRules.swift:35-65`. |
| **Model completion inside `%m:%{...}`** | Partially via `=` / `==` Add-mode; `%m:` value completion uses same `sase-core` context. | **Completely dead**: `directive_percent` (`directive/context.rs:101-106`) matches `%` of `%{`, not `%m`. | **Dead** (also `saseToken("%m:%{ op")` has no trigger char!). | **Dead** (same `SaseCompletionRules.token` gap). |
| **Model shortcuts (`=alias`, `==model`) inside `%{...}`** | Works when spaced (`%{ =la }`); fails when unspaced (`%{=la}`). | **Broken when unspaced**: `shortcut_left_boundary` (`model_alias_shortcut.rs:861-891`) rejects `{` and `\|`. | Same backend bug + menu anchor bug. | Same backend bug + menu anchor bug. |
| **Model Add-mode (`%m:opus` → `%m:%{opus \| sonnet}`)** | Yes (`Alt+F` default, `_completion_accept_hints.py`, `model_shortcut_edit_with_mode(..., Add)`). | Rust planner **exists** in `sase-core` (`model_choice.rs`, `model_alias_shortcut.rs`), but `sase-macro-lsp` (`completion_items.rs:394-455`) only calls `Replace` mode! | **No**. | **No**. |
| **Semantic highlighting: `%{`, `\|`, `}`** | Yes (`_alt_syntax_highlight.py`: `alt.delimiter`, `alt.separator`, `alt.branch_name`, `alt.error`). | Emits `operator+alternation`, `operator+separator`, `operator+alternation+unknown` (unclosed), `parameter+alternation` (`name=`) (`semantic_tokens.rs:321-383`). | **Partial/Buggy**: `035-tokens.js` decodes modifiers, but `styles.css` lets `.bob-sase-alternation` override `parameter` (`name=`) and has no unclosed-error style; `saseLexicalTokens` fallback misses `%{}` completely. | **Missing**: `SaseEditorPaint.swift` ignores `alternation` and `separator` modifiers completely (`%{`, `\|`, `}` paint plain `.secondary` gray; unclosed paints 50% gray). |
| **Semantic highlighting: `---` separator** | Rendered as dedicated `PromptStackSeparator` widget between stacked `PromptTextArea` panes. | **Missing**: `semantic_tokens.rs` emits nothing for `---` lines (even though `scan_sase_block` already computes `separators`). | **Missing** in both live editor (`065-highlights.js`) and Reading/Live Preview card (`069-card.js`). | **Missing** in both live editor (`SaseEditorPaint.swift`) and existing-block preview (`SaseExistingBlockView.swift`). |
| **Quick step insertion (`---`)** | `g-` / `Ctrl+G -` appends a new pane (`_prompt_text_area_key_g_prefix.py`). | N/A. | **No** (user types `---` manually; must maintain fence indentation). | **Painful**: `%sase:` tail requires `Shift-Return` → `---` → `Shift-Return` → `%wait` → `Shift-Return`; pressing `Return` submits the draft! `Ctrl+G` leader already exists (`CaptureKeyCommandRouter.swift:1054`) and `"-"` is unbound! |
| **`%wait:` completing local `%id:<name>` step IDs** | **No** (only live running host agents). | **No** (`directive_inventories` only reads host agent catalog). | **No**. | **No**. |
| **Hover on `%{`, `\|`, `}`, `---`, bare `%wait`** | N/A (TUI). | **Minimal/Missing**: `%{` shows generic `%alt` blurb; `\|`, `}`, `---` return nothing; bare `%wait` doesn't explain "waits on all earlier steps". | Renders whatever LSP hover returns. | No hover surface (inline panel). |
| **Live swarm / agent-count readout** | Yes (`_prompt_input_bar_launch_count.py`: debounced 400 ms `3 agents · 2 models` on border). | `analyze_sase_block` computes `BlockShape` (`scan.rs` + `model_facts.rs`), and `sase bob preview` already returns `preview.swarm` (`agent_count`, `steps`, `owner`, `owner_added`, `plans`, `asks_first`), but **no lightweight LSP summary endpoint** exists. | **Ignored**: `069-card.js` already receives `preview.swarm` from `sase bob preview` and never displays it! No live count while editing inside the fence. | **Missing**: `bob capture --dry-run` keeps payloads opaque; `SaseLspStore` doesn't surface swarm shape while editing. |
| **Block-forbidden directive filtering** | N/A (Prompt Composer allows `%repeat`, `%dispatch`, etc.). | **Missing**: `bob_block=1` completion still offers `%repeat`, `%dispatch`, `%clan`, `%proc`, which `analyze_sase_block` immediately marks as red diagnostics! | Shows forbidden directives in completion, then red-squiggles them. | Shows forbidden directives in completion, then red-squiggles them. |
| **`onTypeFormatting` (`(` spacer collapse, `%q:(`)** | Built-in key handling. | Advertises `(` trigger (`server/mod.rs:212-217`, `actions.rs:429`). | Wired (`068-completion.js` calls `onTypeFormatting`). | **Not wired at all** in `SaseLspSession.swift` / `SaseLspStore.swift`. |

---

## 3. Deep Defect Audit: The 9 Concrete Bugs Breaking Alternation & Separator UX Today

Fixing these nine bugs is the foundation of the entire feature. Every bug below was confirmed directly in source code.

### Backend (`sase-core` & `sase-macro-lsp`) — Fixes Both Clients + Neovim

#### Bug 1 — `%m:%{...}` directive value completion is dead
- **Where**: `sase-core/crates/sase_core/src/editor/directive/context.rs:101-106` (`directive_percent`) and `144-160` (`directive_arg_context`).
- **Mechanism**: For `before = "%m:%{op"` or `"%m:%{opus | ha"`, `before.rfind('%')` matches the `%` of `%{` (offset 3), not `%m` (offset 0). `directive_arg_context` splits on `{` at index 0, sees empty directive name `""`, calls `canonical_directive_name("")` → `None`, and aborts!
- **Fix**: In `directive_arg_context`, scan open `%{...}` alternations on the line (using `scan_alternations` or a backwards scan). When the caret sits inside an open `%{...}` whose `%{` is the value of a colon directive (`%<name>:%{...}`), resolve `<name>` as the active directive, slice the current branch (after `{` or last top-level `|`, trimmed of leading whitespace and optional `label=` prefix) as the active partial, clamp `arg_end` to the next top-level `|` or `}` on the line, and populate `selected_values` with the already-written sibling branches so the menu can demote or check-mark models already chosen!

#### Bug 2 — Colon-directive completion inside `%{...}` deletes `}` and `|`
- **Where**: `sase-core/crates/sase_core/src/editor/directive/context.rs:413-431` (`unterminated_body_end`).
- **Mechanism**: `unterminated_body_end` stops only at `bytes[index].is_ascii_whitespace()`. Inside `%{%m:op}` or `%{%m:op|%m:sonnet}`, `arg_end` advances right through `}` or `|%m:sonnet` to EOL/whitespace. Accepting `opus` replaces `op}` with `opus`, silently deleting the closing brace (creating a syntax error!) or deleting the pipe and next branch!
- **Fix**: When the directive starts inside an open `%{...}` (or `%(...)`) alternation, stop `unterminated_body_end` at the first unquoted, unnested `|` or `}` (or `,` / `)` for paren form) — matching what `scan_sase_block::branch_prefix` (`sase_block/scan.rs:155-169`) already does for parsing!

#### Bug 3 — Model shortcuts `=alias` and `==model` fail without spaces inside `%{...}`
- **Where**: `sase-core/crates/sase_core/src/editor/model_alias_shortcut.rs:861-891` (`whitespace_token_bounds`, `shortcut_left_boundary`) and `model_choice.rs`.
- **Mechanism**: `shortcut_left_boundary` only permits BOF, `' '`, or `'\n'` — whereas `+project` in `token.rs` already treats `{` and `|` as left boundaries. Consequently, `%{=la}`, `%{==op}`, `%{opus|=la}`, and `%m:%{=la}` fail to trigger completion, and right-scanning can include `}` or `|`.
- **Fix**: Extend left/right token boundary helpers for `=` / `==` to recognize alternation delimiters `{`, `|`, `}` (and `name=` branch label prefixes) when inside an alternation span.

#### Bug 4 — `sase-macro-lsp` drops `{` and `|` triggers unconditionally
- **Where**: `sase-core/crates/sase_macro_lsp/src/server/completion.rs:153-155`.
- **Mechanism**:
  ```rust
  if matches!(trigger_character.as_deref(), Some("{") | Some("|")) {
      return None;
  }
  ```
  This guard was written to keep `{` and `|` quiet outside Jinja tags, but it also kills completion when the user types `%m:%{` or `%m:%{opus |`!
- **Fix**: Allow `{` and `|` triggers to proceed when `directive_arg_context` detects an active directive-value alternation (e.g. `%m:%{...}` or `%effort:%{...}`), while still returning `None` for bare prose alternations like `%{ foo | bar }`.

#### Bug 5 — Model Add-mode is implemented in `sase-core` but not exposed over LSP
- **Where**: `sase-core/crates/sase_macro_lsp/src/server/completion_items.rs:394-455` (`model_alias_shortcut_completion`, `model_shortcut_completion`).
- **Mechanism**: Both functions exclusively call the `Replace` planner (`editor_plan_model_alias_shortcut_edit` / `editor_model_shortcut_edit`), never calling `model_shortcut_edit_with_mode(..., ModelShortcutAcceptMode::Add)` even though `sase-core` already has full, battle-tested support for turning `%m:opus` → `%m:%{opus | sonnet}` and appending to `%m:%{opus | sonnet}` or `%{%m:opus | %m:sonnet}`!
- **Fix**: Attach a pre-planned `addEdit` object inside `CompletionItem.data.saseAdd` (containing `{ textEdit, additionalTextEdits, status, message, alreadyIncluded }`) for every model-shortcut completion item (see §4.2 for the exact zero-extra-RPC wire design).

#### Bug 6 — No semantic token for `---` separators, no same-block `%wait:` → `%id:` completion, and forbidden directives leak in `bob_block=1`
- **Where**:
  - `sase-core/crates/sase_macro_lsp/src/semantic_tokens.rs` — `raw_alternation_tokens` handles `%{`, `|`, `}`, `name=`, but nothing emits a token for top-level `---` separator lines (even though `sase_core::editor::sase_block::scan::scan_sase_block` already produces exact `separators: Vec<SaseBlockSeparatorWire>` using `is_segment_separator`!).
  - `sase-core/crates/sase_macro_lsp/src/server/completion.rs` — `%wait:` / `%wait(...)` completion only queries host running agents, never scanning earlier `---` segments of the open document for `%id:<name>` step labels (nor explaining bare `%wait`).
  - `sase-core/crates/sase_macro_lsp/src/server/completion_items.rs` (`directive_snippet_items`) — does not filter `sase_block`-forbidden directives (`%repeat`, `%dispatch`, `%clan`, `%proc`) when `options.sase_block == true`, even though `analyze_sase_block` immediately rejects them with error diagnostics.
- **Fix**:
  1. Emit a semantic token for every top-level `---` separator line (e.g., token type `operator` + existing modifier `separator` — or a new modifier `segmentSeparator` — so clients can style `---` lines distinctly from inline `|` pipes!).
  2. When completing `%wait:` / `%wait(...)` (in both `sase_block` and regular multi-segment prompts!), scan all earlier `---` segments for `%id:<step_name>` directives via `scan_sase_block` and place them **at the top** of the `%wait` completion list (detail: `Step 1 in this block`, icon/kind distinct from live host agents, sorted above running agents).
  3. When `sase_block == true`, filter out block-forbidden directives (`%repeat`, `%dispatch`, `%clan`, `%proc`) from `%` directive completion, and keep `%id:` (for step names) while filtering out forbidden `%id` keyword clauses (`clan=`, `session=`, `tribe=`).

### Shared Completion Contract (`sase-completion-contract.json` in `bob-plugins` & `bob-mac-capture`)

#### Bug 7 — Whitespace-only `saseToken` breaks glued AND spaced alternations in BOTH clients
- **Where**: `bob-plugins/plugins/bob-sase/src/067-contract.js:6-22` and `bob-mac-capture/Sources/CaptureCore/SaseCompletionRules.swift:35-65`.
- **Mechanism**: Both copies define `token` strictly as the trailing non-whitespace run before the caret, then pick `lastTrigger` across all server trigger characters (which includes `{` and `|`). That fails in **two opposite ways**:
  - **Glued (unspaced) alternations**:
    - `%{#` → `token == "%{#"` (not `"#"`) → defeats the bare-`#` quiet rule and pops the entire macro list!
    - `%{%m:opus|%m:so` → `tokenStart` is col 0 (`%{`), so `Esc` silences the entire alternation and Obsidian's menu anchors at `%{` instead of `%m:so`!
    - `%{foo|bar` → `lastTrigger` is `|`, firing useless LSP calls on every typed prose character (`b`, `a`, `r`)!
  - **Spaced directive-value alternations** (the canonical formatting that `%{  }` and ` | ` auto-pairing produces!):
    - `%m:%{ op` → `token == "op"` → **contains no trigger character at all** → neither client even sends a completion request!
    - `%m:%{ opus | ha` → `token == "ha"` → **contains no trigger character at all** → silent unless the user hits `Ctrl+Space`!
- **Fix**: Upgrade `saseToken` and `saseRequestFor` (in lockstep across `067-contract.js`, `SaseCompletionRules.swift`, and `sase-completion-contract.json`):
  1. **Jinja-first check**: If `before` is inside an unclosed Jinja tag (`{{` or `{%` without a matching `}}`/`%}`), preserve `{` and `|` as Jinja triggers (no regression to Jinja filter/variable completion!).
  2. **Directive-owned alternation check**: If `before` is inside an unclosed colon-directive alternation (`/%[A-Za-z_][A-Za-z0-9_]*:%\{[^}]*$/` on the current line — excluding Jinja tags), treat the active branch's trailing segment (after `{` or `|`, trimmed of leading spaces and optional `name=`) as the completion token and send automatic completion with trigger `":"` (or `"{"`/`"|"` once Bug 4 is fixed) — **even after spaces**! That makes `%m:%{ ▌ }`, `%m:%{ op`, and `%m:%{ opus | ha` all auto-complete seamlessly on every keystroke!
  3. **Branch-boundary tokenization**: Everywhere else outside Jinja tags, treat `{` and `|` as token boundaries (alongside whitespace) and do **not** treat `{` or `|` as auto-triggers. Now:
     - `%{#` → token is `#` → stays quiet until first letter!
     - `%{%m:opus|%m:so` → token is `%m:so` → menu anchors right at `%m:so`, and `Esc` only silences `%m:so`!
     - `%{foo|bar` → token is `bar` → zero wasted LSP traffic!
     - `%{=la` → token is `=la` → triggers `=` immediately and anchors at `=la`!

### Client Rendering & Interaction Gaps (`bob-plugins` & `bob-mac-capture`)

#### Bug 8 — Obsidian CSS override, missing offline lexical tokens, and discarded `preview.swarm`
- **Where**:
  - `bob-plugins/plugins/bob-sase/styles.css` — `.bob-sase-alternation` comes after `.bob-sase-parameter`, overriding branch-name (`name=`) styling so `fast=opus` looks identical to `%{`, and `operator + alternation + unknown` (unclosed `%{`) has no error decoration.
  - `bob-plugins/plugins/bob-sase/src/035-tokens.js` — `saseLexicalTokens` (used offline, during LSP startup, on mobile, and by `api.recipes.paint` in Task Cards) doesn't tokenize `%{`, `|`, `}`, `name=`, or `---`.
  - `bob-plugins/plugins/bob-sase/src/069-card.js` — `saseCardBadges` ignores `preview.swarm` (already returned by `sase bob preview`!) and `saseCardBody` renders `---` as plain unstyled text (and folds 2-step blocks >6 lines down to 1 line with zero hint that it's a multi-step swarm!).

#### Bug 9 — Capture Panel ignores alternation modifiers, lacks `onTypeFormatting`, and traps `%sase:` tails before `---`
- **Where**:
  - `bob-mac-capture/Sources/BobMacCapture/SaseEditorPaint.swift` — ignores `alternation` and `separator` modifiers completely (everything in `%{ foo | bar }` renders plain `.secondary` gray; unclosed `%{` renders faint gray instead of error red).
  - `bob-mac-capture/Sources/CaptureCore/SaseLspSession.swift` — never calls `textDocument/onTypeFormatting`, so even existing server assists (`(` spacer deletion, `%q:(`) are absent in Capture Panel.
  - `bob-mac-capture/Sources/CaptureCore/SasePreload.swift` & `CapturePanelModel.swift:1309-1335` — `%sa` creates a one-line `%sase: ` tail, and `SaseCompletion.swift:97` filters out multiline completions when `payload.isTail`. Going from a one-line `%sase:` draft to a two-step `---` swarm requires a 4-keystroke dance (`Shift-Return`, `---`, `Shift-Return`, `%wait`), and accidentally pressing `Return` submits the incomplete draft!

---

## 4. Proposed UX & Visual Design ("Intuitive, Reliable, and Beautiful")

The goal is an authoring experience that feels effortless under your fingers, never fights your keystrokes, looks unmistakably crafted in both Obsidian (light & dark themes) and macOS Capture Panel (native vibrancy/AppKit), and makes swarm structure obvious at a glance.

### 4.1 Effortless Alternation Typing (Zero-Latency Local Twin + Shared Golden Vectors)

Typing `%{` and `|` should feel *identical* across the Prompt Composer, Obsidian, and Capture Panel — instantaneous (0 ms, synchronous, single-step undoable, works even while LSP is warming up or offline).

#### Exact Keystroke Contract

| Caret Context | Keystroke | Result (`▌` = caret) | Safety Rules |
|---|---|---|---|
| `...%▌` | `{` | `...%{ ▌ }` | Only auto-close when next char is EOL, whitespace, `)]}>`, or `.,;:!?`, and not inside a literal zone (code fence / inline backtick) or Jinja tag. **Suppresses Obsidian's native `{}` auto-pair** so it never double-closes into `%{  }}`. |
| `%{ ▌ }` | `%`, `#`, or `{` | `%{ %▌ }`, `%{ #▌ }`, `%{ {▌ }` | **Jinja carve-out**: never misfires Jinja `{%  %}` / `{{  }}` / `{#  #}` auto-pair when the `{` belongs to `%{`. |
| `%{ opus▌ }` | `\|` | `%{ opus \| ▌ }` | Only when inside a live single-line or bounded `%{...}` span, outside quotes, nested `()`/`[]`/backticks, and outside Jinja `{{ ... }}` filter expressions. Collapses trailing whitespace before `\|` and normalizes comma spacing in the current branch (matching `_alt_syntax_editing.py`). |
| `%{ opus,▌ }` | `\|` | `%{ opus \| ▌ }` or normalized branch spacing | Preserves exact parity with Prompt Composer's `_alt_syntax_editing.py` branch normalization rules. |
| `%{ ▌ }` (empty padded) | `Backspace` | `%▌` | Deletes the entire auto-paired `{  }` in one backspace (undo restores `{  }`). Also handles tight `%{▌}` → `%▌`. |
| `%{ opus ▌}` or `%{ opus▌ }` | `}` | `%{ opus }▌` | Overtype skips past trailing padding space + existing `}` instead of inserting a duplicate `}}`. |
| `%m:%{ ▌ }` | `o`, `p`, `Tab` | `%m:%{ opus ▌}` | Caret lands ready to type `\|` for another model or `}` to step out! |
| `%m:%{ opus \| ▌ }` | `s`, `o`, `Tab` | `%m:%{ opus \| sonnet ▌}` | `opus` is marked `✓ in set` / demoted in menu; `}` is never eaten. |
| `%{%m:op▌}` | `Tab` (`opus`) | `%{%m:opus▌}` | Replacement range clamps strictly before `}` (and `\|`). |

#### Optional Visual Polish: Delimiter Matching & Nested Depth
- In **Obsidian (CM6)**: Highlight the matching `%{` / `}` pair softly when the caret rests inside or adjacent to an alternation (subtle pill background `--background-modifier-hover` on the active `%{...}` span or matched brace underlines), and give unclosed `%{` an unmistakable red squiggle + subtle error tint (`var(--text-error)`).
- In **Capture Panel (AppKit)**: Paint `%{`, `|`, `}` with distinct native colors (see §4.5), and keep unclosed `%{` clearly tinted `.systemRed` with underline (matching how malformed syntax is painted elsewhere in `SaseEditorPaint.swift`).

---

### 4.2 Model Add-Mode: Building `%m:%{opus | sonnet}` in One Keystroke

One of the Prompt Composer's most beloved features is building a multi-model alternation without ever typing `%{` or `|` by hand:

```text
Start:   %m:opus Fix the parser
Type:    =son  →  menu highlights `sonnet`
Press:   Add key (instead of Enter/Tab replace)
Result:  %m:%{opus | sonnet} Fix the parser
```

Repeat with `=hai` + Add key → `%m:%{opus | sonnet | haiku} Fix the parser`!
And if the prompt already uses `%{%m:opus | %m:sonnet}`, Add-mode appends `| %m:haiku` cleanly — because `sase_core::editor::model_choice::model_shortcut_edit_with_mode(..., Add)` **already handles every shape** (bare `%m:a`, `%m:%{a | b}`, `%{%m:a | %m:b}`, `%m(a)` → error/hint, already-included duplicate detection, and nested-alternation preservation)!

#### Clean Zero-Extra-RPC LSP Protocol Design

Rather than adding a second async round-trip when the user presses Add (which would introduce flicker and fail Capture Panel latency budgets), have `sase_macro_lsp` include the pre-computed Add edit right inside `CompletionItem.data` for model-shortcut (`=` and `==`) items:

```json
{
  "label": "sonnet",
  "textEdit": { "range": "...", "newText": "..." },
  "additionalTextEdits": [ ... ],
  "data": {
    "saseAdd": {
      "status": "apply",
      "textEdit": { "range": "...", "newText": "" },
      "additionalTextEdits": [
        { "range": "...", "newText": "%m:%{opus | sonnet}" }
      ],
      "alreadyIncluded": false
    }
  }
}
```

When a model is already present in the block's model alternation, `saseAdd` carries `"status": "already_included", "alreadyIncluded": true, "message": "sonnet is already selected"`, allowing both menus to:
1. Show a subtle `✓` badge next to models already in the current alternation (just like Prompt Composer's included-row markers!).
2. Show a compact footer hint **only when the active menu supports Add-mode**:
   - **Obsidian**: `↵ / Tab replace · ⌥↵ add` (and support `Alt+F` / `Option+Enter` — note `Option+Enter` doesn't collide with macOS Option+letter dead-keys like `ƒ`!).
   - **Capture Panel**: `Tab / ↵ replace · ⌥↵ add` (check `NSEvent` `keyCode == .return && modifiers == .option`, which is completely free in `CaptureKeyCommandRouter.swift`, unambiguous on macOS without needing `ƒ` hacks, and also optionally bind `Option+Tab` if convenient — keeping `Alt+F` optional/secondary since macOS Option+F produces `ƒ`!).
3. Apply the Add edit synchronously in 0 ms from the already-delivered `CompletionItem.data.saseAdd`!
4. Keep `+project` strictly Replace-only inside `sase` blocks (Adjustment #2).

*(Bonus: If `sase-core` later adds a `sase/acceptMode` or Neovim wants Add-mode, the exact same `data.saseAdd` payload works everywhere with zero protocol churn!)*

---

### 4.3 First-Class Separator (`---`) Authoring & Visualization

Multi-step swarms using `---` have two very different ergonomic realities in Obsidian vs. Capture Panel, and our design should feel tailor-made for each.

#### A. Quick Step Insertion (`Ctrl+G -`) — Unified Muscle Memory Across All 3 Surfaces!

A remarkable finding from our code audit:
- **Prompt Composer** uses `g-` / `Ctrl+G -` to add a new prompt segment.
- **Capture Panel** *already* has `Ctrl+G` as its editor leader (`CaptureKeyCommandRouter.swift:1054`, `editorLeaderBindings` only binds `"u"`, `"s"`, `"t"`, `Return` — **`"-"` is completely free!**).
- **Obsidian** can register an explicit editor command `"SASE: Insert step separator (---)"` (bindable to `Ctrl+G -` or user's preferred chord, plus accessible via Command Palette and slash/completion).

What **`Ctrl+G -`** does in each surface:

1. **In Capture Panel on a one-line `%sase:` tail** (e.g. `  %sase: %{%m:opus | %m:sonnet} Research X▌`):
   - **Automatically promotes** the one-line `%sase:` tail into a child ` ```sase ` fence, inserts a clean `---` separator line at the fence's payload indent, and places the caret on the new step's first line!
   ```markdown
   - [ ] Research X #task
     ```sase
     %{%m:opus | %m:sonnet} Research X
     ---
     ▌
     ```
   ```
   - Single undoable edit! Eliminates the 4-keystroke `Shift-Return` → `---` → `Shift-Return` dance AND removes the trap of accidentally hitting `Return` and submitting an unfinished swarm!
2. **In Capture Panel inside an existing ` ```sase ` fence**:
   - Inserts `\n<payloadIndent>---\n<payloadIndent>` (trimming trailing blank lines if caret is already on an empty line, so pressing `Ctrl+G -` on an empty line writes `---\n<payloadIndent>▌` instead of an extra blank line).
3. **In Obsidian inside a ` ```sase ` fence**:
   - Inserts `\n<contentPrefix>---\n<contentPrefix>▌` (respecting list/task indentation via `020-task-fences-twin.js`'s `contentColumn`, never un-indenting out of the task's child fence!).
   - Also: when typing `---` manually on an empty payload line inside a ` ```sase ` fence and pressing `Enter`, Obsidian keeps the fence's `contentPrefix` indentation on the next line automatically.

*(Note: Never auto-trigger a completion popup on `-` or `---` — a user typing prose like `foo -- bar` or markdown bullets inside a prompt must never get hijacked by a menu! Explicit `Ctrl+G -` + visual rendering on typed `---` keeps typing 100% predictable.)*

#### B. Visual Step Dividers ("Beautiful" — Live Editor & Rendered Cards)

Today, a multi-step `sase` block looks like a flat wall of gray text with a plain ASCII `---` stuck in the middle:

```markdown
```sase
%id:research %{%m:opus | %m:sonnet} Investigate the bug
---
%wait:research #land Synthesize findings and open a PR
```
```

With semantic `---` tokens + lightweight client decorations, it transforms cleanly in **three** places without ever mutating the underlying markdown text:

1. **Obsidian Live Editor (CM6 inside ` ```sase ` fence)**:
   - While editing a `sase` fence, every top-level `---` line (identified via LSP semantic token `operator.segmentSeparator` — with an offline regex fallback in `saseLexicalTokens` for `^\s*---\s*$` outside nested fences/literal zones) receives a CM6 `Decoration.line` class `.bob-sase-separator-line`:
     - Subtle full-width horizontal rule drawn via CSS `background-image: linear-gradient(...)` centered vertically on the line, with the literal `---` muted/softly pill-badged, and a small right-aligned `::after` CSS label (`step 2`, `step 3`, … computed cheaply from the separator ordinal in the fence!) in `--text-faint` 11px monospace!
     - Because it is a **pure line decoration** (not a `Decoration.replace` widget while the cursor is editing), Vim motions, selection, backspace, and copy/paste work with **zero** cursor glitches!
     - *(Optional refinement: when the caret is NOT on the `---` line, a subtle `background` rule makes the divider look like a crisp hairline rule with a tiny centered/right pill `step 2`; when the caret moves onto the `---` line, raw `---` is fully crisp and editable.)*

2. **Obsidian Live Preview & Reading View Card (`069-card.js`)**:
   - **Header swarm badge**: `069-card.js` *already* gets `preview.swarm` from `sase bob preview` (`{ agent_count, steps, owner, owner_added, plans, asks_first }`)! Render a crisp pill in `saseCardBadges` whenever `preview.swarm` is present (or `agent_count > 1` / `steps > 1`):
     - Examples:
       - `3 agents` (single step with 3-branch alternation)
       - `2 steps · 3 agents` (multi-step swarm)
       - `2 steps · 3 agents · +land` (when `preview.swarm.owner_added` is true — instantly surfacing the implicit land-agent owner!)
     - Subtle muted accent pill matching existing project/model pills in `styles.css`.
   - **Card body step dividers**: Inside `saseCardBody`, render each `---` separator line as a clean visual divider row (`<div class="bob-sase-card-divider"><span>Step 2</span></div>` with hairline rules on each side) instead of raw `---` text!
   - **Smart folding**: When a multi-step block is folded (`is-folded`, >6 lines), the header badge (`2 steps · 3 agents · +land`) immediately communicates its swarm shape even while collapsed!

3. **Capture Panel Live Editor (`SaseEditorPaint.swift`) & Existing-Block Preview (`SaseExistingBlockView.swift`)**:
   - In `SaseEditorPaint.swift`: Paint `---` separator lines with a distinct native accent tint (e.g., muted teal/indigo or `.tertiaryLabelColor` bold monospace with subtle full-line separator tint / custom `NSLayoutManager` hairline drawing if non-intrusive, or clean colored bold `---` + muted paragraph spacing above/below) so steps jump out visually inside the compact capture sheet without breaking `NSTextView` line metrics!
   - In `SaseExistingBlockView.swift` (the read-only preview of an existing stored block when preloading): Render `---` lines as clean SwiftUI `Divider()` rows labeled `Step 2`, `Step 3` (using the same paint/segment info), and show the compact swarm summary pill if present!

#### C. Cross-Segment `%wait:` → `%id:<name>` Completion (Surpassing Prompt Composer!)

Writing multi-step blocks almost always pairs `%id:<name>` in Step 1 with `%wait:<name>` in Step 2:
```text
%id:audit %{%m:opus | %m:sonnet} Audit the module
---
%wait:▌
```
Today, `%wait:` only suggests currently running host agents from the daemon catalog — never `audit`!
- **Fix in `sase-core` + `sase-macro-lsp`**:
  1. Scan all segments strictly **before** the caret's segment (via `scan_sase_block` / `block_segments`) for `%id:<name>` (or `%id(<name>)`) directives.
  2. Emit each discovered step label at the **top** of the `%wait:` / `%wait(...)` completion list (`sortText: "00_..."`), with:
     - `label`: `audit`
     - `detail`: `Step 1 in this block` (or `Step 1 · 2 branches` if the step has an alternation!)
     - `documentation`: brief preview of Step 1's first line.
  3. Already-referenced IDs inside `%wait(audit, ▌)` are filtered/demoted via `selected_values`.
  4. Also offer a subtle documentation hint on bare `%wait` (when completing `%w` → `%wait`): *"Waits for all earlier `---` steps in this block (or pass `:name` for a specific `%id:` step)."*
- Because this lives in `sase-macro-lsp`, it works identically in Obsidian, Capture Panel, Neovim, and any future Prompt Composer LSP integration — **zero client code needed!**

---

### 4.4 Hover Documentation & Live Unsaved Swarm Summary

#### A. Rich Hover Cards (`sase_core::editor::hover`) — Obsidian & Neovim

Hovering over alternation or separator syntax in Obsidian currently gives almost nothing (`|`/`}`/`---` return `None`; `%{` returns a generic `%alt` description). Upgrading `hover.rs` (pure Rust, sub-millisecond) gives immediate, legible feedback:

- **Hover on `%{`, `|`, or `}`**:
  - Valid closed alternation:
    - Shows branch count & expanded preview, e.g.:
      > **Alternation** · 3 branches (`opus`, `sonnet`, `haiku`)
      > Expands into 3 parallel variants (Cartesian product with sibling alternations on the same step).
    - If named branches (`fast=haiku | deep=opus`), lists the branch labels.
    - If unclosed `%{`:
      > **Unclosed alternation** — missing closing `}`.
- **Hover on `---`**:
  - Shows step transition & execution semantics:
    > **Step separator** · Step 1 → Step 2 (of 3)
    > Starts a separate agent prompt in this SASE block. Use bare `%wait` on this step to wait for all earlier steps, or `%wait:<id>` for a named `%id:<id>` step.
- **Hover on bare `%wait`** (in a multi-step block):
  - Shows which earlier steps it waits on (e.g., *"Waits for Step 1 (`%id:research`)"*).

#### B. Instant Unsaved Swarm-Shape Feedback While Editing (Obsidian & Capture Panel)

`sase bob preview` gives exact post-macro-expansion swarm numbers, which is ideal for settled cards in Obsidian (`069-card.js`). While actively typing in an unsaved Obsidian fence or inside the Capture Panel, spawning a Python `sase bob preview` subprocess on every keystroke would violate Capture Panel's latency budget (`decisions:capture-keystrokes-have-latency-budgets`).

**Better architecture**: Add a tiny, pure-Rust LSP custom notification/request (e.g., `sase/blockSummary`, or attach it as a lightweight notification pushed right after `publishDiagnostics` on `bob_block=1` documents) backed by `sase_core::editor::sase_block::analyze_sase_block_with_options(..., allow_swarms: true)` — which **already runs** on every edit to compute diagnostics!

Cost: **~0 extra milliseconds** (it reuses the exact `SaseBlockAnalysisWire` already computed during diagnostics!).

Payload (~150 bytes JSON):
```json
{
  "uri": "sase-block://...",
  "version": 12,
  "isSwarm": true,
  "stepCount": 2,
  "estimatedAgents": 3,
  "exact": false,
  "hasImplicitLand": false,
  "hasAlternation": true,
  "separators": [{ "line": 1, "nextStep": 2 }],
  "errorCount": 0
}
```
*(When no macro expands hidden alternations, `exact: true` → displays `3 agents`; when a macro call's body may expand further or contains Jinja/command-sub, `exact: false` → displays `~3 agents` or `2 steps · 3+ agents` until settled `sase bob preview` confirms the exact count!)*

How each client uses it:
- **Capture Panel**: Displays a tiny, quiet footer/inline pill right beside the SASE payload indicator only when `isSwarm` is true (e.g., `2 steps · 3 agents` or `3 agents`) — zero extra subprocess, zero impact on any `bob-cli` lane budget!
- **Obsidian**: Drives instant live step-index labels (`step 2`, `step 3`) and an optional subtle inline status hint while editing inside a fence, seamlessly handing off to `preview.swarm` on the rendered Live Preview / Reading View card once the cursor leaves the fence!

---

### 4.5 Visual Token Palette (Cohesive Across Obsidian & Capture Panel)

Every token below maps cleanly from existing + one new `sase-macro-lsp` semantic token combination — zero client-side syntax parsing needed when LSP is live, plus tiny regex fallbacks in `saseLexicalTokens` (Obsidian) for startup/offline/Task Cards.

| Syntax Element | LSP Semantic Token (`type` + `modifiers`) | Prompt Composer Reference | Obsidian (`bob-sase/styles.css`) | Capture Panel (`SaseEditorPaint.swift`) |
|---|---|---|---|---|
| `%{` and `}` (closed) | `operator` + `alternation` | Accent bold | `var(--color-purple)` bold (distinct from `var(--color-cyan)` directives) | `.systemPurple` (or `.systemIndigo` in light / vibrant purple in dark) bold |
| `\|` (inside `%{...}`) | `operator` + `separator` | Accent dim | `var(--color-purple)` at 70% opacity, bold, tiny horizontal breathing room | `.systemPurple.withAlphaComponent(0.75)` bold |
| `name=` (branch label) | `parameter` + `alternation` | Success bold | `var(--color-green)` medium (must have **higher CSS specificity** than `.bob-sase-alternation` so it is not overridden!) | `.systemTeal` / `.systemGreen` medium |
| `%{` (unclosed) | `operator` + `alternation` + `unknown` | Error underline | `var(--text-error)` bold + wavy red underline | `.systemRed` bold + single red underline |
| `---` (step separator) | `operator` + `segmentSeparator` *(new modifier)* | `PromptStackSeparator` rule | Full-line `.bob-sase-separator-line` subtle horizontal rule + muted `---` + faint right `step N` label | `.systemIndigo` / `.secondaryLabelColor` bold + subtle rule/pill styling in `SaseEditorPaint` & `Divider` in `SaseExistingBlockView` |

---

## 5. Architecture & Cross-Repo Ownership

This design strictly preserves every governing architectural decision across the workspace:
- **`decisions:rust-core-required`** (`sase`): Deterministic syntax, completion context, model-add planning, hover, and block-shape analysis live in `sase-core` (Rust), never reimplemented ad-hoc in Python/JS/Swift.
- **`decisions:recipe-completion-has-one-contract`** (`bob-cli`): Both `bob-plugins` and `bob-mac-capture` share byte-identical JSON contract fixtures executed through production code.
- **`decisions:mac-capture-is-a-thin-client`** (`bob-cli`): Capture Panel never adds a second capture-language parser or SASE semantic analyzer; it runs only the thin contract-governed keystroke helpers + LSP client.
- **`decisions:task-owned-sase-blocks`** (`bob-cli`): `bob-cli` continues treating `sase` block interiors as opaque UTF-8 bytes.
- **`decisions:capture-keystrokes-have-latency-budgets`** (`bob-cli`): Local keystroke edits (`%{`, `|`, `}`, Backspace, `Ctrl+G -`) run in 0 ms synchronously; LSP summary piggybacks on existing diagnostics with zero new subprocesses or `bob-cli` lane cost.

### Repo-by-Repo Ownership Map

| Repository | Responsibility in This Feature | Touched? |
|---|---|---|
| **`sase-core`** (`sase_core` + `sase_macro_lsp`) | 1. Fix Bugs 1–6: `%m:%{...}` directive context, `unterminated_body_end` clamping at `\|`/`}`, `=alias`/`==model` `{`/`\|` boundaries, selective `{`/`\|` trigger handling, `data.saseAdd` pre-planned Add-mode edits, `operator+segmentSeparator` semantic token for `---`, same-block `%wait:` → `%id:` completion, `bob_block=1` forbidden-directive filtering, rich hover for `%{`/`\|`/`}`/`---`/`%wait`, lightweight `sase/blockSummary` payload.<br>2. Publish canonical **pure alternation-editing spec + golden vector generator** (mirroring `sase`'s `_alt_syntax_editing.py` in Rust so `sase` PyO3, Obsidian JS, and Capture Panel Swift all test against one authoritative test suite!). | **Yes (Core — Phase 1)** |
| **`sase`** | Optionally migrate `_alt_syntax_editing.py` to consume the shared `sase-core` alternation-editing helper (or lock it to the same golden vector file via a pytest parity test so Prompt Composer, Obsidian, and Capture Panel never drift!). | **Light / Parity Test** |
| **`bob-plugins`** (`plugins/bob-sase`) | 1. Update `067-contract.js` + `sase-completion-contract.json` (Bug 7: branch-boundary tokenization + directive-alternation awareness + Jinja preservation).<br>2. Add thin `067-alt-edit.js` driven by shared `sase-alternation-editing-contract.json` (0 ms `%{  }`, smart `\|`, `}` overtype, paired Backspace, suppressing Obsidian's double-`}` auto-pair).<br>3. Wire Model Add-mode (`Option+Enter` / `Alt+F`) reading `item.data.saseAdd` + menu footer hint & `✓` marker.<br>4. Add `Ctrl+G -` / command palette `"Insert SASE step separator"` respecting fence `contentColumn`.<br>5. Fix `styles.css` specificity (`name=`, unclosed error), add `---` line decoration + `step N` label, update `035-tokens.js` (`segmentSeparator` + offline `saseLexicalTokens` for `%{}`/`---`), and render `preview.swarm` pill + visual step dividers in `069-card.js`. | **Yes (Phase 2 & 3)** |
| **`bob-mac-capture`** | 1. Update `SaseCompletionRules.swift` + byte-identical `sase-completion-contract.json` (Bug 7).<br>2. Add thin `SaseAlternationEditing.swift` in `CaptureCore` driven by byte-identical `sase-alternation-editing-contract.json` (0 ms `%{  }`, smart `\|`, `}` overtype, paired Backspace).<br>3. Wire Model Add-mode (`Option+Return`) reading `item.data.saseAdd` + menu footer hint & `✓` marker in `SaseCompletionMenuView.swift`.<br>4. Bind `"-"` under existing `Ctrl+G` leader (`CaptureKeyCommandRouter.swift:1729`) to insert `---` (auto-promoting one-line `%sase:` tails into child ` ```sase ` fences!).<br>5. Upgrade `SaseEditorPaint.swift` (`alternation`, `separator`, `parameter+alternation`, unclosed `unknown`, `segmentSeparator`), upgrade `SaseExistingBlockView.swift` (`Divider` step rows), surface `sase/blockSummary` compact swarm pill, and wire `textDocument/onTypeFormatting` for `(` spacer parity. | **Yes (Phase 2 & 3)** |
| **`sase-bob`** | **No changes required** for Phase 1–3 (`sase_block.py` and `task_swarm.py` already parse/validate/expand `%{}` & `---` and emit `preview.swarm`!). Minor check: ensure `bob-navigation-hotkeys` Task Card Stage keeps its sensible lock on multi-step/alternation recipes while benefiting automatically from `bob-sase`'s improved `api.recipes.paint`. | **None (verify only)** |
| **`bob-cli`** | **No changes required.** Preserves opaque payload boundary (`decisions:task-owned-sase-blocks`). `tests/sase_block.rs:485-580` already confirms `---` isolation inside child fences. *(Update `docs/sase-recipes.md` or cross-repo contract check scripts if a second shared contract fixture is added to CI.)* | **None (contract doc only)** |

---

## 6. Key Alternatives Considered & Tradeoffs

### Tradeoff 1: Local Synchronous Alternation-Editing Twin vs. LSP `textDocument/onTypeFormatting`

| Dimension | Option A: Shared Pure Twin + Golden Vectors *(Recommended)* | Option B: LSP `onTypeFormatting` on `{` and `\|` |
|---|---|---|
| **Keystroke latency** | **0 ms synchronous** (inline with keydown / CM6 transaction) | 5–40 ms async RPC round-trip (causes caret jump if user types `%{o` fast!) |
| **Undo ergonomics** | Single clean atomic undo step | Split into 2 undo steps (character insert + delayed formatting edit) |
| **Works offline / LSP cold start** | **Yes** | No |
| **Mac Capture latency budget** | Zero lane cost; trivially passes `decisions:capture-keystrokes-have-latency-budgets` | Risks jank & revision races with `SaseCompletionMachine` |
| **Duplication risk** | Low — rules are ~90 LOC of pure string logic governed by one shared JSON golden vector suite (`sase-alternation-editing-contract.json`) run in Rust, JS, Swift, and Python tests, matching the proven `sase-completion-contract.json` pattern! | Zero client logic, but still needs client-side Backspace & `}` overtype because LSP has no "on-backspace" or "on-overtype" hook! |

**Verdict**: Option A is strictly superior. Even Option B still requires client-side keystroke logic for paired Backspace and `}` overtype, so keeping all four alternation micro-edits together in one tiny, contract-tested pure helper gives 0 ms feel and 100% parity across Prompt Composer, Obsidian, and Capture Panel. Meanwhile, wire `textDocument/onTypeFormatting` in Capture Panel *specifically* for server-knowledge edits (`(` macro spacer collapse and `%q:(`) so both clients have full LSP parity.

### Tradeoff 2: Inline `---` Step Dividers vs. Multi-Pane Stack Editor

- **Multi-pane stack** (like Prompt Composer): Requires replacing a fenced block with N nested sub-editors, synchronizing focus/undo/selection/indentation across N widgets, and breaks Obsidian Live Preview's native CM6 editing model and Mac Capture's single `NSTextView` draft model.
- **Styled inline dividers + `Ctrl+G -`** *(Recommended)*: Preserves 100% native editor ergonomics (Vim motions, multi-line yank/paste, native undo, zero widget focus traps) while still making every step boundary visually unmistakable and insertable in one keystroke.

### Tradeoff 3: Single-RPC `data.saseAdd` vs. On-Demand `sase/planModelAdd` Request

- **On-demand RPC on `Option+Enter`**: Adds an extra async round-trip after the user commits to accepting a row, forcing a pending/wait state or race if the user keeps typing.
- **Pre-computed `data.saseAdd` on `=` / `==` items** *(Recommended)*: Model catalogs are small (~10–40 entries) and `model_shortcut_edit_with_mode(..., Add)` is pure in-memory Rust taking microseconds. Shipping `data.saseAdd` alongside `textEdit` gives **instant 0 ms Add-mode acceptance** AND lets the menu display `✓` badges on already-selected models *before* the user even presses a key!

### Tradeoff 4: Auto-Promoting `%sase:` Tail on `---` Typing vs. Explicit `Ctrl+G -`

- What if a Capture Panel user types `  %sase: %m:opus Fix it` and then wants a second step?
  - Automatically promoting the moment someone types `---` mid-line on a `%sase:` tail would be dangerous (what if they wrote prose like `Fix the --- divider`?).
  - **Recommended**: Make **`Ctrl+G -`** explicitly promote a `%sase:` tail into a child ` ```sase ` fence with `\n---\n` (clean, intentional, matches Prompt Composer's `Ctrl+G -` muscle memory!). Additionally, keep existing `Shift-Return` promotion working untouched for users who prefer promoting manually first.

---

## 7. Recommended Phased Implementation Plan

Each phase is independently shippable, testable, and improves real UX immediately.

### Phase 1 — `sase-core` & `sase-macro-lsp` (Backend Fixes & Intelligence)
*Unblocks both Obsidian and Capture Panel at the root — and immediately improves Neovim too.*

1. **Fix alternation-interior completion (Bugs 1–4)**:
   - Update `crates/sase_core/src/editor/directive/context.rs`:
     - Support open `%{...}` values right after `%<dir>:` (e.g. `%m:%{op`, `%m:%{opus | ha`, `%effort:%{high | `), computing active branch token, clamped `replacement_range`, and sibling `selected_values`.
     - Clamp `unterminated_body_end` at unquoted, unnested `|` and `}` (and `,`/`)` for paren form) when inside an alternation.
   - Update `crates/sase_core/src/editor/model_alias_shortcut.rs` & `model_choice.rs`:
     - Allow `{` and `|` as valid left boundaries and stop right-bounds at `|` and `}` for `=alias` and `==model`.
   - Update `crates/sase_macro_lsp/src/server/completion.rs`:
     - Allow `{` / `|` triggers when `directive_arg_context` detects an active directive-value alternation; continue suppressing them in plain prose alternations.
2. **Expose Model Add-mode over LSP (Bug 5)**:
   - Update `completion_items.rs` (`model_alias_shortcut_completion`, `model_shortcut_completion`) to attach `data.saseAdd` computed via `model_shortcut_edit_with_mode(..., Add)` (including `alreadyIncluded` status).
3. **Add separator tokens, same-block `%wait:` completion, block-directive filtering, rich hover, and `sase/blockSummary` (Bug 6)**:
   - `semantic_tokens.rs`: Register `segmentSeparator` token modifier and emit `operator` + `segmentSeparator` for every top-level `---` span from `scan_sase_block`.
   - `completion.rs` / `completion_items.rs`:
     - When completing `%wait:` / `%wait(...)`, extract `%id:<name>` step labels from earlier segments and rank them at the top with `Step N in this block` detail.
     - When `options.sase_block == true`, omit block-forbidden directives (`%repeat`, `%dispatch`, `%clan`, `%proc`) and forbidden `%id` keyword clauses (`clan=`, `session=`, `tribe=`).
   - `hover.rs`: Add rich hover content for `%{`/`|`/`}` (branch count, labels, unclosed warning), `---` (step transition & `%wait` hint), and bare `%wait` (earlier steps targeted).
   - `server/documents.rs` (or `actions.rs`): Publish lightweight `sase/blockSummary` notification alongside diagnostics for `bob_block=1` documents (reusing the already-computed `SaseBlockAnalysisWire`, ~0 ms overhead).
4. **Canonical Alternation-Editing Contract**:
   - Port/verify pure alternation-editing helpers (`open_alt_brace`, `insert_alt_pipe`, `overtype_alt_close`, `backspace_alt_pair`) in `sase-core` and generate `sase-alternation-editing-contract.json` golden test vectors covering EOL, whitespace, punctuation, Jinja carve-outs (`%{%`, `%{{`, `%{#`, `{{ x | filter }}`), nested parens/quotes/backticks, multiline safety, and unclosed braces.
5. **Verification**: Comprehensive unit + stdio JSON-RPC integration tests in `sase-core` (`jsonrpc_stdio_alternation.rs`, `directive_completion`, `model_alias_shortcut`, `semantic_tokens`, `hover`, `sase_block`).

### Phase 2 — Shared Contracts + Core Editing & Completion Parity (`bob-plugins` & `bob-mac-capture`)
*Brings both clients to rock-solid, zero-flicker alternation & separator typing.*

1. **Upgrade shared `sase-completion-contract.json` (Bug 7)**:
   - Add test cases for `%{#`, `%{%m:opus|%m:so`, `%{foo|bar`, `%{=la`, `%m:%{`, `%m:%{ op`, `%m:%{ opus | ha`, and Jinja `{{ x | ` preservation.
   - Update `bob-plugins/plugins/bob-sase/src/067-contract.js` and `bob-mac-capture/Sources/CaptureCore/SaseCompletionRules.swift` in lockstep; keep both copies of `sase-completion-contract.json` byte-identical.
2. **Ship shared `sase-alternation-editing-contract.json` + thin client twins**:
   - Add `bob-plugins/plugins/bob-sase/src/067-alt-edit.js` (hooked into CM6 `EditorView.inputHandler` + `keymap` for `{`, `|`, `}`, `Backspace`, cleanly preempting Obsidian's built-in `{}` auto-pair inside `sase` fences).
   - Add `bob-mac-capture/Sources/CaptureCore/SaseAlternationEditing.swift` (invoked synchronously on text input / keydown inside `SasePayload` regions, single undo group).
   - Run the byte-identical `sase-alternation-editing-contract.json` suite in both JS tests and `CaptureCoreTests` (plus a parity test against `sase`'s `_alt_syntax_editing.py`).
3. **Wire Model Add-mode in both menus**:
   - Render `✓` indicator when `item.data?.saseAdd?.alreadyIncluded` is true.
   - Show compact footer hint (`↵/Tab replace · ⌥↵ add`) when any row carries `saseAdd`.
   - Handle `Option+Enter` (`Alt+Enter` in Obsidian CM6; `keyCode == .return && modifiers == .option` in `CaptureKeyCommandRouter.swift`) to apply `data.saseAdd` synchronously (and surface a quiet inline notice if `status == "already_included"` or unsupported form like `%m(...)`).
4. **Wire `Ctrl+G -` step separator insertion**:
   - **Capture Panel**: Bind `"-"` in `CaptureKeyCommandRouter.editorLeaderBindings` → new `CaptureKeyCommand.insertSaseStepSeparator`. Inside a `%sase:` tail, promote to child ` ```sase ` fence + `---\n` in one undoable edit; inside a ` ```sase ` fence, insert `---` at payload indent.
   - **Obsidian**: Register editor command `"Insert SASE step separator (---)"` respecting `contentColumn` indentation from `020-task-fences-twin.js`, and keep `Enter` after `---` properly indented.
5. **Wire `textDocument/onTypeFormatting` in Capture Panel** (`SaseLspSession.swift` / `SaseLspStore.swift`) for `(` spacer parity with Obsidian.

### Phase 3 — Visual Polish & Swarm Readouts (`bob-plugins` & `bob-mac-capture`)
*Makes alternations and multi-step blocks unmistakably clear and genuinely beautiful.*

1. **Obsidian (`bob-plugins/plugins/bob-sase`)**:
   - `035-tokens.js`: Decode `segmentSeparator` modifier; add lightweight offline regex tokens for `%{`, `|`, `}`, `name=`, and `---` in `saseLexicalTokens` (improving cold-start, mobile, and Task Card previews via `api.recipes.paint`).
   - `styles.css`: Fix selector specificity so `.bob-sase-parameter.bob-sase-alternation` (branch labels) paints green, `.bob-sase-alternation.bob-sase-unknown` (unclosed `%{`) paints red with wavy underline, and `.bob-sase-separator-line` draws a refined hairline divider with a faint right-aligned `step N` label.
   - `065-highlights.js`: Apply `.bob-sase-separator-line` with `data-step="step N"` attribute on lines carrying `segmentSeparator` (or offline fallback), plus subtle matched-brace highlight on the active `%{...}` span.
   - `069-card.js`: Render `preview.swarm` pill in `saseCardBadges` (`3 agents`, `2 steps · 3 agents`, `2 steps · 3 agents · +land`) and render `---` lines inside `saseCardBody` as clean visual horizontal step dividers (`Step 2`, `Step 3`).
2. **Capture Panel (`bob-mac-capture`)**:
   - `SaseEditorPaint.swift`: Style `alternation` (purple bold), `separator` (soft purple bold), `parameter+alternation` (teal/green medium), `alternation+unknown` (red bold + underline), and `segmentSeparator` (distinct styled divider line).
   - `SaseExistingBlockView.swift`: Render `---` lines as crisp SwiftUI `Divider` step separators (`Step 2`, …).
   - `SaseLspStore.swift` & panel status area: Subscribe to `sase/blockSummary` and show a quiet compact swarm pill (`2 steps · 3 agents`) whenever `isSwarm` is true.
   - **Performance gate**: Confirm zero new `bob-cli` lane invocations and verify Mac `Scripts/capture-perf-report` stays within frozen p95 budgets (`decisions:capture-keystrokes-have-latency-budgets`).

---

## 8. Open Questions & Edge Cases for Planning

1. **Exact Add-mode keybinding on macOS & Linux**: `Option+Enter` (`Alt+Enter`) is clean, cross-platform, and avoids macOS's `Option+F` → `ƒ` dead-key collision. Should Obsidian *also* support `Alt+F` (matching Prompt Composer's default) for muscle memory on Linux/Obsidian, alongside `Option+Enter`? Supporting both in Obsidian and `Option+Enter` (+ optional `Option+F` by physical `keyCode`) in Capture Panel is trivial and conflict-free — confirm Bryan's preference during planning.
2. **Obsidian Live Preview `---` horizontal rule collision**: Inside a fenced ` ```sase ` block, Markdown parsers treat `---` as code content, not a `<hr>` or YAML frontmatter delimiter (already verified in `020-task-fences-twin.js` and `bob-cli/tests/sase_block.rs`). However, verify during implementation that Obsidian's own Live Preview CM6 markdown decorations do not interfere with `.bob-sase-separator-line` styling on `---` lines (and check both default dark/light themes + Bryan's active theme).
3. **Paren-style `%(a, b)` alternations**: `sase-core` supports legacy `%(a, b)` alongside `%{a | b}`. The brief specifically targets `%{ foo | bar }` style; I recommend keeping auto-pairing and smart-pipe focused exclusively on `%{ ... }` (avoiding false-positive comma spacing inside normal macro calls `#foo(a, b)`!), while still letting Bug 2's `unterminated_body_end` fix safely clamp `,`/`)` when inside `%(...)`.
4. **Cross-repo contract CI guard**: Today, `sase-completion-contract.json` is kept byte-identical between `bob-plugins` and `bob-mac-capture` by convention/tests. Adding `sase-alternation-editing-contract.json` across `sase-core`, `bob-plugins`, and `bob-mac-capture` (and optionally `sase`) makes it worth adding a lightweight fixture-drift check in each repo's test suite.
5. **Version ratchet (`sase-core` → `sase`)**: Per `decisions:rust-core-required`, any `sase-core` changes consumed by `sase` / `sase-macro-lsp` require releasing `sase-core` (or bumping the pinned `sase-core-rs` / `sase-macro-lsp` binary) in Phase 1 before Phase 2/3 client integration tests run against the live LSP binary.
