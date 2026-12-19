# Migrating from `#agent_*` Tags to Task-Owned `sase` Code Blocks

## Bottom Line

Replacing the `#agent`, `#agent_plan`, and `#agent_research` tag family with a single `#agent` trigger tag plus an optional task-owned ```` ```sase ```` code block is a **strong architectural upgrade**. It eliminates combinatorial tag sprawl (mode × model × host × swarm options), unlocks SASE's full macro/directive/Jinja vocabulary from Obsidian and Bob Mac Capture, preserves reusable launch settings across redos, and keeps `bob-cli` strictly SASE-agnostic.

**Build it — with six deliberate adjustments to the initial requirements:**

1. **Use a bare indented fence (`\t```sase`), not a bullet-prefixed fence (`\t- ```sase`), as the canonical emitted form** (while reading `\t- ```sase` tolerantly and normalizing via `bob task tidy`) to avoid mixed tab+space indentation, CommonMark closing-fence bugs, and Obsidian Live Preview glitches.
2. **Migrate 12 of the 17 `scopes.sase` Snipstop entries to global scope — not all 17.** Five entries (`bd`, `epic`, `repic`, `s`, `wb`) depend on `#{project}`, which `snipstop --profile capture` omits and `bob-snippets` quarantines; `forw` also needs two bug fixes (`wait.chats` and `{% endfor %}`). Crucially, `bob-snippets` must carve out `sase` fences from its `"code"` AST veto or zero snippets will expand inside a `sase` block.
3. **Replace hardcoded `#research_swarm` directive rewriting with a declarative `task_dispatch:` macro contract** (and a native optional `bead_id` input on `#research_swarm`), paired with static output-store derivation and a single-owner invariant for multi-segment blocks.
4. **Expose `{{ bead_id }}` as a first-class SASE-core prompt variable and auto-wrap `#bd/work_task:{{ bead_id }}` by default** when a single-agent `sase` block contains only modifiers/directives/instructions, skipping the wrapper only when the block invokes a `task_dispatch` swarm macro or an explicit work-entry macro.
5. **Close two security boundaries up front:** extend `bob-cli`'s agent-cannot-request-agent guard so SASE agents cannot create or modify ```` ```sase ```` blocks (not just `#agent` tags), evaluate any `+project` override *before* fail-closed exposure checks (`private_sources`, `public_ok`, `dispatch_ok`), and warn/gate on `$(...)` shell substitution in vault-sourced blocks.
6. **Run one resident `sase lsp` stdio process directly in both desktop Obsidian (`bob-sase` plugin) and Bob Mac Capture** (as a peer service beside `bob-cli` and `snipstop`), extending `sase-macro-lsp` with per-document default project + `sase-block` context so one server serves the entire vault within Bob Mac Capture's frozen keystroke latency budgets.

---

## Critique of the Plan

### Why the Core Direction Is Right

The existing three-tag design (`#agent`, `#agent_plan`, `#agent_research`) was already straining under its own weight:

- **Combinatorial tag explosion:** Every new launch axis — planning tier (`#plan` vs `#tale`), research swarm flags (`gemini=true`, `image=true`, `audio=true`, `plan=true`), remote dispatch (`%dispatch:<host>`), model selection (`%m:@xlarge`), queue priority (`%q(p=...)`), or VCS rollover (`#commit`, `#pr:...`) — either requires bespoke `bob_sase` config knobs or another tag prefix.
- **Trigger vs. configuration conflation:** Today, `bob agents bind` consumes `#agent_plan` or `#agent_research` when claiming a task so it will not re-dispatch. That works cleanly for a one-bit trigger (`#agent`), but erasing the user's chosen workflow options makes re-triggering or tweaking a redo clumsy. Separating the **trigger** (`#agent`, consumed at claim) from the **configuration** (the `sase` block, preserved across bind and redo) is a much cleaner state model.
- **Respects repository boundaries:** `sase-bob`'s ownership rule states that `bob-cli` knows nothing about SASE and has zero SASE imports. A `sase` block lets `bob-cli` treat the fence body as opaque UTF-8 text (just as it already treats `bob-copy` payloads and note text), while `sase-core`, `sase-macro-lsp`, `sase`, and `sase-bob` own all SASE semantics.
- **Directly unblocks downstream work:** It eliminates the need for separate `#plan`, `#research`, or host-specific dispatch tags; remote dispatch becomes simply `%dispatch:<machine>` inside the `sase` block.

### Six Hidden Traps in a Naive Implementation

Inspection of `sase-core`, `sase`, `sase-research-artifacts`, `sase-bob`, `bob-cli`, `bob-plugins`, `bob-mac-capture`, and `snipstop` revealed six traps that would cause subtle bugs or broken UX if left unaddressed:

1. **Current `bob task tidy` and first-req scoop will corrupt fenced children under tasks.**
   In `bob-cli`'s `src/native/task_children.rs` and `src/native/task_anatomy.rs`, `markdown::fenced_lines` marks fenced lines (including `- ```lang`) as fenced, so `classify_direct_children_by_filter` skips them. In `src/native/task_block_layout.rs`, each `BlockChild`'s line extent runs until the next recognized child (`next.line_index - 1`). Consequently, a fenced `sase` block placed after a loose note is silently swallowed by `scoop_loose_notes` into `- **Notes**`, and a block placed after a managed link line is glued onto that link during `reorder`. Making `sase-block` a first-class role in `task_anatomy.rs` and `task_block_layout.rs` (required by `decisions:task-block-anatomy`) prevents this completely.
2. **Every SASE sigil collides with a Bob Capture sigil.**
   In `bob-cli`'s capture grammar (`src/native/capture_language/`), `#` names a task type or drawer, `%` names a Bob directive (`%s` is *already* Schedule, `%o` is Tag, `%p` is Priority), `+` opens the task-parent picker, and `@` routes to a note. SASE uses all four (`#macro`, `%directive`, `+project`, `@artifact_ref`). Any Capture syntax that tries to interleave SASE tokens directly onto a Bob capture line without an explicit delimiter will collide at the lexer level.
3. **Naive prompt wrapping breaks `#research_swarm` and multi-segment prompts.**
   `#research_swarm` (in `sase-research-artifacts`) has a required, defaultless `prompt` input and expands into 3–7 `---`-separated agents (`.cdx`, `.cld`, `.gem`, `.final`, `.image`, `.audio`, `.linker`, `.plan`). Prepending `#bd/work_task:{{ bead_id }}` before `#research_swarm` would attach the work macro only to the first independent researcher and tell that researcher to close the bead while `.final` is still waiting. Meanwhile, `sase`'s existing `src/sase/bead/work_research.py` hardcodes 455 lines of `%clan`/`%id` string rewriting solely for `#agent_research`. Generalizing this into a declarative macro contract avoids re-creating that fragility.
4. **An unguarded `sase` block creates a privilege-escalation hole.**
   `bob-cli`'s `src/native/agent_tags.rs` (`refuse_added_for_agent`) prevents SASE agents from adding `#agent*` tags to vault notes. However, a `sase` block contains executable macros, directives, and even `$(cmd)` shell substitution. If an agent can add or alter a ```` ```sase ```` block on a task that the user later tags `#agent`, the guard is bypassed. Similarly, if a `+public-project` tag inside a `sase` block bypassed `sase-bob`'s `private_sources` / `public_ok` checks, private vault notes could leak into a public bead store.
5. **`bob-snippets` currently vetoes all fenced code blocks, and 5 `scopes.sase` snippets use `#{project}`.**
   `bob-plugins/plugins/bob-snippets/src/010-load.js` lists `"code"` and `"formatting-code"` in `SNIPPETS_AST_VETO_NEEDLES`, blocking all snippet expansion inside ```` ```sase ```` fences in Obsidian. And `snipstop --profile capture` drops entries with transitive `required_vars` while `bob-snippets` quarantines `#{...}`, which breaks `bd`, `epic`, `repic`, `s`, and `wb` if blindly moved to global scope.
6. **Per-document project awareness in `sase-macro-lsp` and cross-host catalog freshness.**
   Today, `sase-macro-lsp` binds one `root_dir` / `project` at `initialize` time (`crates/sase_macro_lsp/src/server/initialize.rs`), whereas an Obsidian vault holds tasks spanning a dozen SASE projects in one window. In addition, Obsidian and Bob Mac Capture run on the macOS desktop workstation, while the `sase-bob` dispatch loop runs on the Linux dispatch host — meaning local `sase lsp` on macOS has full access to user config, plugin macros, models, directives, Jinja variables, and locally registered projects, but not ephemeral dispatch-host-only runtime state (such as currently running agent IDs for `%wait:<agent>`).

---

## Summary of Justified Requirement Adjustments

| # | Original requirement | Recommended adjustment | Justification |
|---|---|---|---|
| 1 | `sase` code block **task bullet** (`- ```sase`) | Emit bare indented ```` ```sase ```` directly under the task; accept `- ```sase` on read and normalize in `bob task tidy` | Avoids mixed `\t  ` tab+space indentation in a tab-indented vault, CommonMark closing-fence bugs, and Obsidian Live Preview HyperMD rendering glitches |
| 2 | Migrate **all (right?)** `scopes.sase` snipstop snippets to global | Migrate **12 of 17** (`n`, `q`, `qp`, `r`, `w`, `rs`, `rsa`, `repr`, `work`, `saf`, `sas`, plus bug-fixed `forw`); keep the 5 `#{project}` snippets (`bd`, `epic`, `repic`, `s`, `wb`) in `scopes.sase`; carve out `sase` fences in `bob-snippets` & Capture | `snipstop --profile capture` drops `required_vars`, `bob-snippets` quarantines `#{...}` and vetoes `"code"` AST nodes; `forw` currently has `{% endif %}` and legacy `wait_chats` |
| 3 | Support macro workflows like `#research_swarm` | Add declarative `task_dispatch:` macro metadata + native optional `bead_id` input on `#research_swarm`, plus explicit single-owner rule for custom multi-segment blocks | Eliminates brittle `%clan`/`%id` regex rewriting in `work_research.py` and makes any future swarm/workflow plug in cleanly with honest `harvest` tracking |
| 4 | Jinja variable holding the bob bead ID | Expose `{{ bead_id }}` as a first-class SASE-core prompt variable; auto-wrap `#bd/work_task:{{ bead_id }}` for modifier-only blocks | Keeps everyday blocks ultra-terse (`%m:@xlarge #plan`) while letting power users reference `{{ bead_id }}` anywhere without duplicating `#bd/work_task` |
| 5 | Override `+project` inside `sase` block | Resolve `+project` override *before* `sase-bob` exposure checks; extend `refuse_added_for_agent` to `sase` blocks; warn/gate on `$(...)` | Preserves `sase-bob`'s fail-closed `private_sources` / `public_ok` / `dispatch_ok` guarantees and blocks agent prompt/command injection via vault edits |
| 6 | LSP highlighting & completion in Obsidian and Capture | Run resident `sase lsp` stdio server directly in both desktop Obsidian (`bob-sase`) and Bob Mac Capture, with per-document project + `sase-block` context | Zero grammar duplication (`decisions:rust-core-required`), ~1–3 ms warm round-trips (well inside Capture's 50 ms / 16 ms budgets), keeps `bob-cli` SASE-free |

---

## Detailed Design

### 1. Ownership Boundaries Across Repositories

Each repository keeps one clear responsibility, honoring `decisions:rust-core-required` (`sase`), `decisions:mac-capture-is-a-thin-client` (`bob-cli`), `decisions:task-block-anatomy` (`bob-cli`), and `sase-bob`'s zero-SASE-imports rule in `bob-cli`:

| Repository | Responsibility in this feature | What it explicitly does *not* own |
|---|---|---|
| **`sase-core`** | `bead_id` Jinja prompt variable + `sase_block` Jinja scope; `sase-macro-lsp` per-document context (default project, `sase_block` flag); static block analyzer (leading `+project`, macro names, directives, `$(...)` presence) | Vault Markdown, Bob routing, Obsidian DOM |
| **`sase`** | `sase bead work` compilation of `sase_block` on `bob` beads; `task_dispatch:` macro frontmatter schema; runtime `bead_id` Jinja context injection; retiring `work_research.py` regex rewrites | Bob vault reads/writes |
| **`sase-research-artifacts`** | Add optional `bead_id` input and `task_dispatch:` metadata to `research_swarm.md` so `.final`/`.linker` bind `bead={{ bead_id }}` natively | Bob-specific prompt text |
| **`bob-cli`** | New `SaseBlock` task-anatomy role + Zone 3 layout + `bob task tidy` / move / merge rules + shared TA vectors; `sase_block` field on `bob agents requests`; extend `refuse_added_for_agent` to `sase` blocks; Capture `%sase:` / ```` ```sase ```` / `%sase!` grammar and vault writer; retire `#agent_plan` / `#agent_research`; `"sase block"` glossary strand | Parsing SASE macros/directives, spawning `sase lsp` |
| **`sase-bob`** | Read `request.sase_block`; call `sase_core` analyzer to extract `+project` override, output stores, and `task_dispatch` mode; run fail-closed exposure & capability checks; store `sase_block` on drafted `bob` bead; keep `sase` block on bind while consuming `#agent` | Vault file I/O (delegates to `bob`), SASE LSP |
| **`bob-plugins`** | New `bob-sase` plugin (resident `sase lsp` client, CM6 semantic highlighting, custom completion popover, diagnostics, hover, on-type formatting, compact Reading/at-rest card, mobile fallback); `#agent` capsule mark in `bob-ledger-tools`; carve out `sase` fences in `bob-snippets`; update Task Card Tags stage & copied vectors | SASE grammar reimplementation |
| **`bob-mac-capture`** | Resident `sase lsp` stdio peer client; paint LSP semantic tokens inside `bob`-reported `sase_block` spans; show LSP completion menu + diagnostics; `⌘E`/`Tab` existing-block preload & `BlockDiffCard` preview; allow snipstop expansion inside `sase_block` spans | Capture grammar parsing or vault writes |
| **`dotfiles` / `snipstop`** | Move 12 validated snippets from `scopes.sase` to global `snippets:`; fix `forw`; keep 5 `#{project}` snippets in `scopes.sase` | Plugin AST guards |

---

### 2. Vault Format & Bob Task Anatomy (`bob-cli`)

#### Canonical Syntax: Indented `sase` Fence vs. Bullet-Prefixed Fence

Three Markdown shapes were evaluated for storing a `sase` block under a `#task`:

| Shape | Example under a tab-indented `#task` | Tab hygiene | CommonMark & Obsidian Live Preview | Anatomy & folding |
|---|---|---|---|---|
| **A. Bare indented fence (Recommended)** | `\t```sase\n\t+dev %m:@xlarge #plan\n\t``` ` | Pure `\t` on every line; Enter in Obsidian keeps `\t` naturally | First-class CommonMark `<li><pre>` and Obsidian `HyperMD-codeblock` / `registerMarkdownCodeBlockProcessor` | Folds cleanly under parent task; already matches all 18 indented task fences in live vault notes |
| **B. Bullet-prefixed fence** | `\t- ```sase\n\t  +dev %m:@xlarge #plan\n\t  ``` ` | Requires mixed `\t  ` (tab + 2 spaces) on every body/close line | Closing with `\t- ``` ` breaks CommonMark (opens a new fence); HyperMD splits list-line vs codeblock styling on line 1 | Has a native list marker slot, but list dot/icon clashes with code block frame |
| **C. Named drawer + nested fence** | `\t- **SASE**\n\t\t```sase\n\t\t...\n\t\t``` ` | Pure `\t` | Clean rendering | Wastes a full vertical line on every tagged task; visually confuses executable config with prose drawers |

**Recommendation:** Make **Shape A** (bare indented fence directly under the task) the **canonical emitted form** from `bob capture` and `bob task tidy`:

```markdown
- [ ] #task Migrate from `#agent_*` tags to `sase` code block #agent ^my-task
	- 🧱 **BLOCKS:** [[#^follow-up]]
	```sase
	+dev %m:@xlarge #plan
	```
	- [ ] Support LSP syntax highlighting
	- **Notes**
		- Example syntax discussions in notes stay inert even if they contain ```sase fences.
```

**Tolerant reading:** Because users accustomed to `- ` task children may occasionally hand-type `\t- ```sase`, `bob-cli`'s direct-child scanner should **accept both Shape A and Shape B** when they are direct children of a `#task` (depth 1), and `bob task tidy` should normalize Shape B → Shape A. Any ```` ```sase ```` fence nested inside a drawer, requirement, or note (depth ≥ 2) is **ordinary note prose** and is never recognized as the task's `sase` block — so discussing `sase` block examples inside task notes never triggers execution.

*(Pre-implementation check: run a quick 5-minute Live Preview render check in Obsidian desktop verifying `\t```sase` folding and `registerMarkdownCodeBlockProcessor("sase", ...)` behavior under both top-level and nested `#task` lines before freezing the vector fixtures.)*

#### Closing the Task Anatomy Contract (`decisions:task-block-anatomy`)

Per `decisions:task-block-anatomy`, every new managed child kind requires a closed registry entry, zone placement, shared vectors, and visual identity before any writer emits it:

1. **New role:** Add `TaskChildKind::SaseBlock` in `src/native/task_children.rs` and `AnatomyRole::SaseBlock` (`role: "sase-block"`) in `src/native/task_anatomy.rs`.
   - Recognized when a direct child of a `#task` opens a fenced code block (backtick or tilde, ≥ 3 chars) whose trimmed info string is exact ASCII case-insensitive `sase` (no extra trailing info tokens).
   - Unclosed fences are not recognized as valid `sase` blocks (and surface a diagnostic / refusal if `#agent` is present).
   - Its `BlockChild` extent covers the opening fence line through the closing fence line inclusive (plus trailing blank lines), preventing any neighboring sibling from absorbing it.
2. **Zone placement (Zone 3 of 7):** Place `Zone::SaseBlock` immediately after `Zone::ManagedLinks` and before `Zone::Reqs`:
   1. Cancel Log
   2. Managed links (`DEPENDS ON`, `BLOCKS`, `MOVED`, `LINKS`, `LINKED FROM`, `Sub-projects`)
   3. **SASE block (` ```sase `)** — immediately scannable beneath task wiring, above long requirement checklists and drawers
   4. Requirements
   5. Authored rows (loose notes, wires, subtasks)
   6. Drawers (`Notes` first)
   7. Logs (`SCHEDULE`, `WORK`, `ROTTEN`, `REOPEN`)
3. **Cardinality & operations:**
   - **At most one** direct `sase` block per task. If a user hand-writes two direct `sase` blocks under one task, `bob agents requests` reports a count/flag (or both) and `sase-bob` refuses with `⚠️ AGENT: task has multiple sase blocks · merge them into one`.
   - **`first-req scoop` (`tidy.rs`):** Never scoops `Zone::SaseBlock` into `- **Notes**`.
   - **`bob task move` / `split`:** Carries the `sase` block byte-for-byte with its owning task.
   - **`bob task merge`:** Preserves target's `sase` block; adopts source's block if target has none; refuses if both have non-identical blocks unless overridden.
4. **Additive `bob agents requests` JSON contract (`schema_version: 1`):**
   - Add optional field `sase_block: Option<SaseBlockPayload>` (with `text: String` — dedented verbatim interior lines, `line: usize`, and `duplicate_count: usize` if >1) on `Request` in `src/native/agents/requests.rs`.
   - `sase_block` lines are excluded from `snapshot.notes` (never duplicated as quoted prose), while remaining part of `block_digest` and `intent_digest` (so any edit to the `sase` block triggers drift detection `Held · changed` before launch).
   - `bob agents bind` consumes `#agent` on the task line and **never strips or modifies the `sase` block**.
5. **Security guard (`agent_tags.rs`):**
   - Extend `refuse_added_for_agent` so that whenever `agent.name_env` resolves, Bob refuses any vault write that **adds or modifies** a task's `sase` block (matching the refusal for adding `#agent`), preventing agents from injecting executable macros or directives into tasks.

---

### 3. Execution, Jinja Variables, Project Override, and Macro Swarms (`sase-core` + `sase` + `sase-bob`)

#### Dispatch & Compilation Flow

[The dispatch compilation diagram](#figure-dispatch-flow) traces how `#agent`, project overrides, exposure checks, bead creation, and block-shape compilation interact end to end.

<div id="figure-dispatch-flow">

```mermaid
---
title: "How does a task's sase block compile and dispatch?"
accTitle: "SASE block dispatch and compilation flow"
accDescr: "Only #agent triggers bead creation; explicit +project overrides routing before exposure checks, then compilation selects direct, swarm, or custom launch."
config:
  layout: dagre
  flowchart:
    rankSpacing: 26
    nodeSpacing: 18
    wrappingWidth: 210
---
flowchart TD
  QTAG{{"`**Has #agent?**`"}}
  STAGED["`**Staged block**<br/>LSP only, no bead`"]
  ROUTE["`**Resolve project & stores**<br/>Block +project, else chain`"]
  QEXP{{"`**Checks pass?**`"}}
  REFUSE["`**Refusal row**<br/>No bead created`"]
  BEAD["`**Draft bead & claim**<br/>Strip #agent, keep block`"]
  QSHAPE{{"`**Block shape?**`"}}
  DIRECT["`**Direct / modifiers**<br/>Wrap #bd/work_task`"]
  SWARM["`**Declared swarm**<br/>Bind prompt + bead_id`"]
  CUSTOM["`**Explicit work**<br/>Inject bead_id`"]

  QTAG -->|No| STAGED
  QTAG -->|Yes| ROUTE
  ROUTE --> QEXP
  QEXP -->|No| REFUSE
  QEXP ==>|Yes| BEAD
  BEAD --> QSHAPE
  QSHAPE -->|"Empty or modifiers"| DIRECT
  QSHAPE -->|"task_dispatch macro"| SWARM
  QSHAPE -->|"Explicit macro"| CUSTOM

  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class QTAG,QEXP,QSHAPE decision
  class ROUTE,BEAD,DIRECT,SWARM,CUSTOM outcome
  class REFUSE risk
```

_Only `#agent` creates a bead; `+project` overrides resolve before exposure checks, and declared `task_dispatch` metadata compiles swarms without directive rewriting._

</div>

#### The `{{ bead_id }}` Jinja Variable

- **Name:** `bead_id` (type `str`, e.g. `"sase-21a"`). Short, idiomatic, and consistent with `#bd/work_task`'s `bead_id` input and the `SASE_BEAD_ID` environment variable.
- **Registration in `sase-core`:** Add `bead_id` to `crates/sase_core/src/editor/jinja/catalog.rs` with a new `JinjaAvailabilityRule::RunNeedsBead` (always available in `sase-block` LSP documents and in prompts bound to a bead; documented with examples like `sase bead read {{ bead_id }}` and `#bd/work_task:{{ bead_id }}`).
- **Runtime injection in `sase`:** Populate `"bead_id": task_id` in both pre-launch `sase` block Jinja expansion (`sase bead work`) and `_build_named_args` in `src/sase/axe/run_agent_exec.py` whenever a run is attached to a bead.
- **No bead without `#agent`:** A `sase` block on a task without `#agent` is inert. `sase-bob` never creates a bead for it, yet `sase-macro-lsp` still completes and validates `{{ bead_id }}` inside the block as known (never emitting an unknown-variable lint error).

#### Project Tag Override (`+project`) & Exposure Qualification

1. **Static analysis in `sase-core`:** Expose a deterministic `sase_core` function (`analyze_sase_block(text, catalog)`) called by both `sase-bob` (via `sase_core_rs`) and `sase bead work`. It extracts:
   - Explicit leading project tag(s) (`+dev`, `+sase`) or VCS workspace refs (`#gh:...`, `#git:...`). Multi-project clusters (e.g. `+sase +bob-cli`) are refused in a single-bead Bob task because one `bob` bead lives in one project's bead store.
   - Referenced macros/workflows (including whether any has `task_dispatch:`, `work_task_bead`, `#plan`/`#tale`/`#epic`, or `#research*`).
   - Presence of `%model`/`%m` (or model macros like `#m_opus`), `%id`, `---` segments, `%{...|...}` alternations, and `$(...)` shell substitutions.
   - Syntax/diagnostic errors (unclosed quotes/parens, unknown directives, bad choices) — surfaced immediately as a `⚠️ AGENT:` refusal row rather than crashing after drafting a bead!
2. **Effective project resolution (`sase-bob`):**
   - If the `sase` block specifies an explicit `+project` (or VCS ref), resolve it against enabled SASE projects via `find_projects`. Unknown or ambiguous tags refuse (`sase_block_unknown_project` / `ambiguous_route`) rather than falling back silently.
   - Otherwise, use Bob's existing `parent_chain` inference (`bob_sase.routes` → `sase_project:` frontmatter → note stem → `project_name_aliases`).
3. **Fail-closed output-store & exposure checks:**
   - Compute required output stores from the analyzed block:
     - Always `("beads", "agents")`
     - Add `"research"` if any `delivery_kind: research` macro (`#research_swarm`, `#research*`) is present
     - Add `"plans"` (and stamp `delegated_parent_close: true`, default bead size `large`) if `#plan`, `#tale`, `#epic`, `#if_so_plan`, or `plan=true` on `#research_swarm` is present
     - Add `"primary"` unless the block is pure research (`delivery_kind: research` with `plan=false`)
   - Run `qualify_exposure` against the **effective project** and **computed output stores**. Critically, `private_sources` still checks the task's Bob `parent_chain` against the effective project's store visibility — so a task inside a private area note cannot accidentally leak to a public repo by writing `+public-repo`.
   - Flag `$(...)` shell substitution with a refusal (or require an explicit launch gate even when `approved_launch` is on) so synced vault edits cannot run arbitrary shell commands unattended.

#### Supporting Macro Swarms (`#research_swarm`) and YAML Workflows Cleanly

This is the single highest-leverage architectural decision in the whole feature. Comparing three options:

| Approach | How `#research_swarm(gemini=true)` works | Pros | Cons |
|---|---|---|---|
| **1. Keep special-casing `#research_swarm` in `work_research.py`** | Detect `#research_swarm` by name, parse args, regex-rewrite `%clan` and `%id` | Minimal change to `research_swarm.md` | Brittle 455-line string surgery; breaks on every new swarm macro or custom user swarm; duplicates macro arg parsing |
| **2. Require users to write full raw prompts with `{{ bead_id }}`** | User writes `#research_swarm(gemini=true):: Read bead {{ bead_id }}` and manually wires `%id(..., bead={{ bead_id }})` | Zero compiler magic | Unusable ergonomics (users cannot control internal `%id` lines inside a macro body!); breaks `harvest` and canonical report verification |
| **3. Declarative `task_dispatch:` macro contract (Recommended)** | Macros opt in via frontmatter `task_dispatch:` + optional `bead_id` input; `sase bead work` injects `prompt` + `bead_id` cleanly | Zero regex rewriting; works for `#research_swarm`, any future swarm, and user-defined swarms; exact `harvest` & store visibility metadata | Requires one small additive update to `research_swarm.md` and `sase`'s macro frontmatter schema |

**How Option 3 (`task_dispatch:`) works in practice:**

1. In `sase-research-artifacts/src/sase_research_artifacts/xprompts/research_swarm.md`, add one optional input (`bead_id: { type: word, default: null }`) and a declarative `task_dispatch:` frontmatter block:
   ```yaml
   task_dispatch:
     prompt_input: prompt
     bead_input: bead_id
     delivery_kind: research
     output_stores: [research, agents]
     plan_arg: plan
     linker_args: [linker, image, diagrams, audio]
   ```
   Inside `research_swarm.md`, when `bead_id` is non-null:
   - The clan slug becomes `research.{{ bead_id | replace('.', '_') }}` deterministically.
   - The `.final` segment natively emits `%id(!research.{{ slug }}.final, bead={{ bead_id }})` (and `.linker` emits the linker bead-delivery instructions when `run_linker` is true, otherwise `.final` does).
   - **Result:** All 455 lines of regex `%clan`/`%id` rewriting in `work_research.py` collapse into a clean, general expansion path!
2. **All three ways a user invokes `#research_swarm` inside a `sase` block work seamlessly:**
   - **Bare swarm (zero boilerplate):**
     ```sase
     #research_swarm(gemini=true, image=true, grok=true)
     ```
     → Compiler detects omitted `prompt_input`, supplies the quoted Bob task brief automatically, injects `bead_id={{ bead_id }}`, prefixes `+<effective_project>` on each segment, and tells `harvest` the exact lead/linker owner names.
   - **Swarm with extra framing text (e.g. expanded via Snipstop `rs` or `rsa`!):**
     ```sase
     #research_swarm(lead_model=@xxl, gemini=true, image=true, grok=true):: Focus specifically on macOS latency and Obsidian CM6 ergonomics.
     ```
     → Compiler combines the user's framing text with the safely fenced Bob task brief into `prompt` (unless the framing text already references `{{ bead_id }}`, in which case `{{ bead_id }}` renders inline while the brief is still attached as quoted context).
   - **Swarm with `plan=true`:**
     → Static analysis sees `plan=true`, automatically adds `"plans"` to required output stores and `delegated_parent_close` to the bead!
3. **Other macro/workflow shapes:**
   - **Standard single-agent block (no `sase` block, or directives/macros/extra instructions like `+dev %m:@xlarge #plan` or `%dispatch:worker #pr:fix-cache`):**
     - Prepend `+<effective_project>` (unless block already specifies a `+project` or VCS ref).
     - Inject `%id(!<bead_id>, bead=<bead_id>)` (if user authored `%id:custom`, augment to `%id(!custom, bead=<bead_id>)` and record `claim_assignee = "custom"`).
     - Inject default `%m:@medium` (or `@large` when `#plan`/`#tale`/`#epic` is present) *only* if the block does not already set `%m:`/`%model:` or invoke a model-setting macro (`#m_opus`, etc.).
     - Prepend `#bd/work_task:{{ bead_id }}` *unless* the block already invokes a macro tagged `work_task_bead` (like `#bd/work_task`) or `#bob(...)`.
     - Render Jinja with `bead_id` in scope.
   - **Rollover YAML workflows (`#commit`, `#propose`, `#pr:name`, `#sync`):** These already carry a `prompt_part` step and behave identically to standard inline macros — they work out of the box!
   - **Standalone YAML workflows (`#!name`) without `prompt_part`:** Execute directly with `{{ bead_id }}` in scope; if no agent step binds the bead, refuse at intake unless the workflow declares `task_dispatch:` (so `harvest` never strands an unowned bead in `Checking` forever).
   - **Hand-authored multi-segment (`---`) or alternation (`%{...|...}`) blocks:** Refuse at intake unless exactly one segment binds `bead={{ bead_id }}` (or declare the final segment as the bead owner for sequential `---` chains where later segments `%wait` on earlier ones, while refusing unowned parallel `%{...|...}` fan-outs because two parallel agents cannot both own and close one bead).

#### Storing `sase_block` on the `bob` Bead

Store the task's `sase_block` text on the drafted `bob` bead (e.g., an optional `sase_block` field in `bob_task_fields` or a structured bead metadata field), replacing the rigid `mode: direct | plan | research` enum over time (keeping `mode` derived during transition for backward compatibility with older `sase` builds). This preserves the existing `launch_gate.py` → `sase bead work <bead_id>` launch contract so launching from SASE's TUI, CLI, gate approval, or `approved_launch` all compile the exact same block.

---

### 4. Obsidian Experience: `bob-sase` Plugin + Beautiful `#agent` Rendering (`bob-plugins`)

#### A. Desktop `sase lsp` Integration Is 100% Feasible — Here Is the Clean Architecture

Multiple plugins in `bob-plugins` (`bob-articles`, `bob-snippets`, `bob-command-mode`, `bob-project-tasks`, `task-status-cycler`) already spawn local CLI binaries on desktop Obsidian via Electron's `require("child_process").spawn(...)`. Running `sase lsp` directly as a **single resident stdio child process** in a dedicated new plugin — **`bob-sase`** — gives Obsidian **exact parity with Neovim and SASE's Prompt Composer** with zero duplicated SASE parser logic.

**Why a dedicated `bob-sase` plugin (rather than growing `bob-ledger-tools`)?**
`bob-ledger-tools` is already a large plugin focused on vault-local Bob rules (`bob-cli` contracts) with zero SASE dependency. Keeping `bob-sase` separate preserves the exact boundary: Bob works cleanly without SASE, and `bob-sase` layers SASE LSP intelligence onto ```` ```sase ```` blocks when `sase` is installed.

**How `bob-sase` works under the hood:**

1. **Lazy resident `sase lsp` process manager:**
   - Discovers `sase` via configurable setting → common install paths (`~/.local/bin/sase`, Homebrew) → `PATH` (mirroring `bob-snippets`'s executable resolver).
   - Spawns `sase lsp` lazily on the first note that contains a ```` ```sase ```` fence (or when the user types ```` ```sase ````). Sends standard LSP `initialize` + `initialized`, caches `semanticTokensProvider.legend` and `experimental.sase.projectTagPalette` (the 18 project accent colors!), and shuts down cleanly on `onunload` or crash-restarts with exponential backoff.
   - **Mobile & no-`sase` fallback:** When `child_process` is unavailable (Obsidian Mobile) or `sase` is not installed, `bob-sase` falls back to a tiny, zero-dependency lexical tokenizer (`+project`, `#macro`, `%directive`, `{{ jinja }}`) for clean visual highlighting, disables completion/diagnostics quietly, and never throws or blocks typing.

2. **Virtual document projection + per-document project context:**
   - Each ```` ```sase ```` fence in an open Markdown editor is projected as a virtual LSP document:
     `sase-block://<vault-relative-path>#<fence-index>?project=<inferred>&bob_block=1`
     with `languageId: "sase"`.
   - **Small `sase-macro-lsp` enhancement (in `sase-core`):** Teach `sase-macro-lsp` to read `project` and `bob_block=1` from virtual document URI params (or a `sase/updateDocumentContext` notification):
     - `bob_block=1` activates `JinjaScopeKind::SaseBlock` so `{{ bead_id }}` completes and validates alongside `root`, `wait`, `agents`, `patch_name`, `workspace_num`, `n`, `N`, filters, and statements.
     - `project=<inferred>` scopes project-local `#macros`, `@artifact_refs`, and glossary tokens to that task's inferred SASE project (automatically overridden if the block itself contains `+other_project`).
   - Interior lines are dedented by the fence's common indent when sent via `textDocument/didOpen` / `didChange`; LSP UTF-16 `(line, character)` coordinates map 1:1 back to CodeMirror 6 document offsets.

3. **Full Neovim / Prompt Composer feature parity inside ```` ```sase ```` fences:**
   - **Semantic syntax highlighting (editing + Source Mode):** `textDocument/semanticTokens/full` → CM6 `Decoration.mark` ranges using `sase-macro-lsp`'s exact token types and modifiers:
     - Macros (`#plan`, `#research_swarm`) → `function` ink
     - Directives (`%m`, `%e`, `%a`, `%q`, `%w`, `%dispatch`, `%final`) → `macro` ink
     - Arguments (`key=value`, strings, numbers, bools, unknown keys) → `parameter` / `string` / `number` / `keyword` / `deprecated`
     - Project tags (`+dev`, `+sase`) → exact `accent0..17` hue from `projectTagPalette` (with muted/warning ink for `disabled`/`unknown` tags)
     - Alternations (`%{... | ...}`) → `alternation` + `separator` operator styling
     - Artifact refs (`@plan:...`, `@research:...`) → `namespace` / `string` / `number`
     - Jinja (`{{ bead_id }}`, `{% ... %}`) → distinct Jinja delimiter & variable highlight
   - **Autocompletion popover:** Triggered on `sase-macro-lsp`'s exact trigger characters (`# ! / % . @ : ( , + < = { |`) and manual `Ctrl+Space`. Because `bob-plugins` only relies on `@codemirror/view`, `@codemirror/state`, `@codemirror/language`, and `@codemirror/commands` (not `@codemirror/autocomplete`), implement a crisp, self-contained floating CM6 popover anchored via `EditorView.coordsAtPos` matching Bob's card typography:
     - `Tab` / `Enter` accepts (invoking `spacer::ACCEPT_COMMAND` when present and activating `$1` snippet tabstops cleanly!)
     - `Ctrl+N` / `Ctrl+P` / arrows navigate; `Esc` / `Ctrl+[` dismisses (honoring `decisions:q-and-ctrl-bracket-mirror-esc`)
     - Side/footer detail shows input signature, type/choices, model alias expansion, or Jinja variable documentation!
   - **Live diagnostics:** `textDocument/publishDiagnostics` → CM6 wavy underline marks (`error` in red, `warning` in amber) + hover explanation.
   - **Hover documentation:** `textDocument/hover` on pointer hover (or keyboard command) showing macro/directive/Jinja docs.
   - **On-type formatting:** `textDocument/onTypeFormatting` on `(` so typing `(` right after accepting a macro collapses the trailing spacer cleanly (`#research_swarm (` → `#research_swarm(`), matching Neovim's `sase-nvim` behavior.
   - **Code actions:** Quick-fix command (e.g., colon-to-parens rewrite, invalid choice fix) via `textDocument/codeAction`.

4. **Beautiful at-rest & Reading View rendering (`registerMarkdownCodeBlockProcessor("sase", ...)`):**
   - When the cursor is **outside** the ```` ```sase ```` fence in Live Preview — and in Reading View / embeds / hover previews — render a **compact, refined SASE block card** instead of a tall, generic grey code box:
     - **Slim eyebrow header (or compact inline pill gutter for 1-line blocks):** Quiet `SASE` stroke icon (or subtle left violet hairline `2px solid var(--bob-agent-tag-ink)`), an **effective project pill** (solid project accent if explicitly set via `+dev`, or quiet muted `↳ dev` if inherited from the note's parent chain — immediately answering "where will this run?" at a glance!), and a tiny diagnostic dot if the LSP reported an error.
     - **Highlighted body:** Rendered with the exact same `sase-macro-lsp` semantic token CSS classes as editing mode, in crisp monospace (`font-size: 0.88em`, tight vertical padding `4px 10px` so a 1-line `#plan %m:@xlarge` block takes barely more height than a single bullet!).
     - Clicking anywhere on the card in Live Preview places the cursor inside the raw fence for instant editing with full LSP completion.

#### B. Beautiful, Concise `#agent` Tag Rendering (`bob-ledger-tools`)

Extending `bob-cli/docs/task-tag-marks.md` (`bob-task-tag-marks`) so `#agent` harmonizes with Bob's existing glyph grammar and `bob-agent-chips`:

- **Visual form:** A compact **violet-tinted capsule** (`border-radius: 999px`) containing Bob's **existing** 16×16 stroked robot-head glyph (`--bob-anatomy-glyph-agent`, `stroke-width: 1.75`, round caps/joins — already shipped in `bob-ledger-tools/styles.css` line 10403!) beside the concise small-caps word **`agent`**:
  ```text
  Before: - [ ] #task Fix cache eviction #agent ^fix-cache
  After:  - [ ] ⌗ Fix cache eviction [🤖 agent]              (violet-tinted capsule, monochrome stroked bot glyph)
  After claim: - [ ] ⌗ Fix cache eviction [🤖 sase-21a] ◌ Queued
  ```
- **Why a violet capsule instead of a bare icon (like `#hide`)?**
  - `#hide` is quiet background metadata (grey eye-off). `#agent` is an **active armed trigger** — it is only on the task line until `sase-bob` claims it (seconds later) or while refused/paused. A bare 1em icon mid-line is too easy to miss; a compact violet capsule catches the eye immediately at a glance, matches `task_tags.rs`'s `Hue::Violet` and `bob` bead's `#D7AFFF` accent, and visually transitions seamlessly into the bound `🤖 sase-21a` chip once claimed.
- **Color & contrast tokens (light + dark, legible over red Blocked `[?]` and green Next `[*]` tints):**
  - `--bob-agent-tag-ink: color-mix(in srgb, var(--color-purple, #a882ff) 78%, var(--text-normal));`
  - Fill: `color-mix(in srgb, var(--bob-agent-tag-ink) 12%, transparent);`
  - Hairline border: `1px solid color-mix(in srgb, var(--bob-agent-tag-ink) 32%, transparent);`
  - Closed tasks (`[x]`, `[-]`) fade with the exact shared resting mix (`40%` toward `--text-faint`, `opacity: 0.75`).
- **Contract parity with `docs/task-tag-marks.md`:**
  - Matches exact whole-token `#agent` (case-insensitive? Better: exact `#agent` matching `#hide`'s canonical rule, or case-insensitive matching `agent_tags.rs` — recommend case-insensitive `#agent` on task lines only, skipping inline code, code blocks, and non-task lines).
  - Live Preview: `Decoration.replace` with inclusive cursor-touch reveal (`sel.from <= absTo && sel.to >= absFrom`) so editing raw `#agent` is seamless.
  - Reading View: in-place `a.tag` annotation (`bob-agent-tag-mark`), preserving copy text, native tag search click, and Dataview `innerHTML` round trips.
  - Tasks query results: CSS-only rule under `body.bob-task-tag-marks .plugin-tasks-list-item .task-description`.
  - Tooltip (no `::`): `#agent · armed for SASE dispatch` + `Space g to toggle` (and when a `sase` block is attached under the task, appends ` · custom sase block`).
  - Controlled by the existing `Toggle task tag marks` command (`body.bob-task-tag-marks`).
  - Retired `#agent_plan` / `#agent_research` stay unstyled native pills (honest visual signal of unmigrated legacy tags).

---

### 5. Capture Panel UX (`bob-cli` + `bob-mac-capture`)

#### Capture Grammar: Zero Sigil Collisions, Minimal Keystrokes

To respect `decisions:capture-sigils-say-where-what-how`, `decisions:capture-bullets-mirror-the-task-block`, and `decisions:capture-tags-existing-tasks` without colliding with Bob's `%s` (Schedule), `#` (Type), `+` (Parent), or `@` (Route):

| Intent | Single-line shorthand (fast path) | Multiline canonical form (mirrors vault) |
|---|---|---|
| **New task + `sase` block (staged, no `#agent`)** | `@sase_bob Fix cache %sase: +dev %m:@xlarge #plan` | `@sase_bob Fix cache`\n```` ```sase ````\n`+dev %m:@xlarge #plan`\n```` ``` ```` |
| **New task + `#agent` + `sase` block (dispatch immediately)** | `@sase_bob Fix cache %o:agent %sase: %m:@xlarge #plan` | `@sase_bob Fix cache %o:agent`\n```` ```sase ````\n`%m:@xlarge #plan`\n```` ``` ```` |
| **Set or replace `sase` block on existing task (`@foo+bar`)** | `@sase_bob+fix-cache %sase: %m:@xlarge #plan` | `@sase_bob+fix-cache`\n```` ```sase ````\n`#research_swarm(gemini=true)`\n```` ``` ```` |
| **Set `sase` block + arm `#agent` on existing task atomically** | `@sase_bob+fix-cache %o:agent %sase: %m:@xlarge #plan` | `@sase_bob+fix-cache %o:agent`\n```` ```sase ````\n`%m:@xlarge #plan`\n```` ``` ```` |
| **Clear existing `sase` block on `@foo+bar`** | `@sase_bob+fix-cache %sase!` | — |

**Key grammar rules (`bob-cli`):**
1. **`%sase: <payload>` is a trailing line-tail directive:** Everything after `%sase:` to the end of that physical line is raw `sase_block` content. Bob stops scanning `@`/`#`/`%`/`+` inside that span, so `#plan`, `%m:@xlarge`, `+dev`, `@research:...`, and `{{ bead_id }}` require **zero escaping**. Putting Bob markers *after* `%sase:` is unnecessary; putting `%sase:` mid-line before task prose isn't ambiguous because the whole tail belongs to SASE.
2. **Child ```` ```sase ```` fence:** Directly beneath a new task or an explicit `@route+id` item, a fenced ```` ```sase ```` block supplies a multi-line `sase` block (supporting `---` swarms, Jinja loops, and multi-line prompts). Combining both `%sase:` and a child ```` ```sase ```` fence on the same item refuses cleanly (`duplicate_sase_block`).
3. **`%sase!` clears:** On an explicit `@route+id` target, `%sase!` removes the task's existing `sase` block cleanly (idempotent or clear diagnostic if none exists; refuses on new tasks).
4. **Target fanout & atomic writes:** Works seamlessly with existing `@a+x @b+y` target runs and extends `decisions:capture-tags-existing-tasks` to permit `%o:agent` alongside a `sase` block edit on `@route+id` in one atomic capture transaction.
5. **Typed span in `capture-parse` JSON:** `bob capture-parse` emits a `SpanKind::SaseBlockSigil` (`%sase:` / opening & closing fence) and `SpanKind::SaseBlockPayload` with exact UTF-8 byte offsets plus `inferred_route` (the resolved destination note stem/path) and — in `capture --dry-run` — any `existing_sase_block` already stored on `@route+id`.

#### Making *Changing* an Existing Task's `sase` Block Effortless in Bob Mac Capture

Setting a brand-new block is easy with `@foo+bar %sase: ...`, but **editing** an existing block should never force the user to retype it from memory:

1. **One-key preload on `@foo+bar`:** When the user targets an existing task (`@foo+bar`) that already owns a `sase` block, Bob Mac Capture's preview card displays the existing `sase` block (syntax-highlighted by `sase lsp`) with a quiet keycap hint (e.g., **`⌘E` Edit sase block**). Pressing **`⌘E`** — or typing `@foo+bar %sase:` and pressing **`Tab`** while the payload is empty — loads the task's current `sase` block directly into the capture editor (single-line `%sase: ...` if 1 line, or fenced ```` ```sase ```` if multi-line) with the cursor positioned at the end.
2. **Shift+Enter promotion:** Pressing `Shift+Enter` while the cursor is inside a single-line `%sase: <text>` automatically promotes it to a multiline ```` ```sase ```` block on the next line, preserving the cursor position and text verbatim.
3. **`BlockDiffCard` preview:** Because `bob-mac-capture` already has `BlockDiffCard.swift`, changing or clearing an existing task's `sase` block renders a crisp before/after diff right in the capture panel before `Return` commits!
4. **Full SASE completion & highlighting within latency budgets (`decisions:capture-keystrokes-have-latency-budgets`):**
   - `bob-mac-capture` runs **one resident `sase lsp` stdio peer client** (`SaseLspClient.swift`), modeled after `SnipstopCatalogStore.swift` (lazy-started on first `sase_block` span, never spawned per keystroke!).
   - When `capture-parse` reports the caret inside `SaseBlockPayload`:
     - `didChange` + `semanticTokens/full` + `completion` round-trip over local stdio pipes to the compiled Rust `sase-macro-lsp` binary in **~1–3 ms** — well inside the frozen **50 ms** menu keystroke and **16 ms** local filter budgets, with zero added cost on ordinary non-SASE capture keystrokes!
     - Completion rows reuse Bob Mac Capture's existing floating menu UI (fuzzy filter, signature detail, model aliases, project tag swatches, `{{ bead_id }}`), and LSP diagnostics render in the capture panel's inline diagnostic strip.
     - If `sase` is unavailable on a machine, `bob-mac-capture` degrades gracefully to plain monospace editing inside the `sase_block` span while `bob capture` still writes the vault normally.

---

### 6. Snipstop Migration Audit (`dotfiles` + `bob-plugins` + `bob-mac-capture`)

Answering the task's explicit question — *"migrate all (right?) snipstop snippets that are scoped to sase to global scope"* — requires auditing every entry in `scopes.sase` against `snipstop --profile capture` (`single_line: true`, drops `required_vars`, `direct_tab: false` on 1-letter word triggers) and `bob-snippets` (`SNIPPETS_QUARANTINE_RE` and `SNIPPETS_AST_VETO_NEEDLES`):

| Trigger | Current body (in `scopes.sase`) | Action | Rationale |
|---|---|---|---|
| `"n"` | `%i:` | **Move to global** | Clean 1-line directive; 1-letter trigger is safe (`direct_tab: false` in Capture) |
| `q` | `%q:` | **Move to global** | Clean 1-line directive; 1-letter trigger guarded |
| `qp` | `%q(p=$1)` | **Move to global** | Clean 1-line directive with `$1` tabstop; works in Obsidian + Capture + SASE |
| `r` | `%q:$1` | **Move to global** | Clean 1-line directive; 1-letter trigger guarded |
| `w` | `%w` | **Move to global** | Clean 1-line directive; 1-letter trigger guarded |
| `rs` | `#research_swarm:: $1` | **Move to global** | High-value shorthand in Obsidian `sase` blocks & Capture `%sase:` |
| `rsa` | `#research_swarm(lead_model=@xxl,...):: $1` | **Move to global** | High-value research swarm preset; works seamlessly with `task_dispatch` |
| `repr` | `Make sure your report... #research %m:@xlarge %q(1.5x,w=0.3) $1` | **Move to global** | Clean 1-line macro prompt |
| `work` | `Can you help me complete the work associated with $1? #plan %m:@xlarge $2` | **Move to global** | Clean 1-line macro prompt |
| `saf` | `The \`$1\` sase agent just failed... #if_so_plan ...` | **Move to global** | Clean 1-line macro prompt |
| `sas` | `Is the \`$1\` sase agent stalled? #if_so_plan $2` | **Move to global** | Clean 1-line macro prompt |
| `forw` | `{% for chat in wait_chats -%} ... {% endif %}` | **Fix bugs & move to global** | Fix `wait_chats` → `wait.chats` and `{% endif %}` → `{% endfor %}`. Works in Obsidian multiline `sase` fences & SASE (Capture omits multiline entries cleanly) |
| `bd` | `the #{project}-$1 bead` | **Keep in `scopes.sase`** | Requires `#{project}` → dropped by `--profile capture` and quarantined by `bob-snippets` |
| `epic` | `the #{project}-$1 epic bead` | **Keep in `scopes.sase`** | Requires `#{project}` → dropped/quarantined |
| `repic` | `Make sure you review #[epic] ...` | **Keep in `scopes.sase`** | Transitively requires `#{project}` via `#[epic]` → dropped/quarantined |
| `s` | `#{project}` | **Keep in `scopes.sase`** | Requires `#{project}` → dropped/quarantined |
| `wb` | `%wait(bead=#{project}-$1)` | **Keep in `scopes.sase`** *(or change to `%wait(bead=$1)`)* | Requires `#{project}` → dropped/quarantined; if changed to `%wait(bead=$1)`, it can move to global too |

**Mandatory companion edits for snippets to actually work in `sase` blocks:**
1. **`bob-plugins/plugins/bob-snippets/src/040-prose-guard.js`:** Carve out ```` ```sase ```` fenced blocks from `SNIPPETS_AST_VETO_NEEDLES`'s `"code"` / `"formatting-code"` check (and optionally allow direct-Tab for 1-letter triggers *only* inside `sase` fences while keeping prose guarded outside!). Without this carve-out, `rsa<Tab>` and `qp<Tab>` are silently vetoed inside every Obsidian `sase` block.
2. **`bob-mac-capture/Sources/CaptureCore/CaptureSnippetProseGuard.swift`:** Allow snippet expansion when the caret sits inside a `SaseBlockPayload` span.
3. **Optional follow-up:** If you later want `bd`, `epic`, `repic`, and `wb` in Obsidian/Capture too, teach `bob-snippets` and `bob-mac-capture` to bind `#{project}` from the enclosing task's inferred project (or active `+project` tag) when expanding inside a `sase` block — then those final 5 entries can move to global as well.

---

### 7. Draft `"sase block"` Glossary Strand for `bob-cli`

The task requests a new `"sase block"` glossary memory strand in `bob-cli` (`sase/memory/glossary/sase-block.md`; create via `/sase_memory_write` during implementation). Below is a publication-ready draft matching `bob-cli`'s exact glossary style (`copy-chip.md`, `command-chip.md`):

```markdown
---
title: SASE Block
aliases:
  - sase block
  - sase code block
---

A task-owned fenced code block with language `sase` (```` ```sase ````) sitting directly
under a `#task` line in Zone 3 (after managed links, before [[task-requirement|requirements]]).
It holds SASE launch configuration — project tag overrides (`+project`), directives (`%m:`,
`%a:`, `%q:`, `%dispatch:`), macros and macro swarms (`#plan`, `#research_swarm`), Jinja
expressions such as `{{ bead_id }}`, and optional framing instructions — for agents that
work that task.

A task holds at most one direct SASE block. Bob treats its interior as opaque UTF-8 text:
`bob-cli` knows no SASE syntax, never macro-expands the block, excludes it from quoted note
snapshots, carries it through `bob task move`/`tidy`/`merge`, reports it on
`bob agents requests`, and refuses SASE agents from adding or modifying it. Creating a
mirrored `bob` bead and launching an agent still happens only when the task carries the
`#agent` tag; `bob agents bind` consumes `#agent` while leaving the SASE block intact for
future redos or re-tags.

In [[capture]], trailing `%sase: <text>` writes a single-line SASE block, a child
```` ```sase ```` fence writes a multi-line block, and `%sase!` clears an existing block on
an explicit `@route+id` target. On desktop, Obsidian (`bob-sase`) and [[capture-panel|Bob
Mac Capture]] delegate syntax highlighting, completion, hover, and diagnostics inside SASE
blocks to a resident `sase lsp` server.

Not an ordinary fenced code block inside a [[note-bullet]] or [[task-drawer]] (depth ≥ 2
stays inert prose), not the `#agent` trigger tag, and not a [[copy-chip]] or
[[command-chip]].
```

---

### 8. Recommended Phased Rollout & Governing Decisions

Implement in five clean, independently verifiable stages so no repo breaks its release train or CI pins:

1. **Phase 1 — `sase-core` + `sase` + `sase-research-artifacts` (Core Language & Launch Contract)**
   - Add `bead_id` to `sase_core`'s Jinja catalog (`RunNeedsBead`) and `JinjaScopeKind::SaseBlock`.
   - Add per-document context (`project`, `bob_block`) to `sase_macro_lsp` and expose `analyze_sase_block` in `sase_core` / `sase_core_py`.
   - Ratchet `sase-core-revision.txt` in `sase`; add `task_dispatch:` frontmatter support and `sase_block` compilation in `sase bead work`; inject `bead_id` into runtime Jinja context.
   - Add optional `bead_id` input + `task_dispatch:` frontmatter to `research_swarm.md` in `sase-research-artifacts`.
2. **Phase 2 — `bob-cli` (Anatomy, Agent Contract, Guard, Capture Grammar, Glossary)**
   - Add `TaskChildKind::SaseBlock` / `AnatomyRole::SaseBlock` / Zone 3 in `task_children.rs`, `task_anatomy.rs`, `task_block_layout.rs` + shared TA vectors.
   - Add additive `sase_block` field on `bob agents requests`; keep `sase` block on `bob agents bind`; extend `refuse_added_for_agent` to forbid agents adding/editing `sase` blocks.
   - Add `%sase:`, child ```` ```sase ```` fence, `%sase!`, and `@route+id %o:agent %sase:` support to `capture_language` + `capture-parse` + `capture` (with `existing_sase_block` in dry-run JSON).
   - Add `sase/memory/glossary/sase-block.md` via `/sase_memory_write`, update `docs/task-anatomy.md`, `docs/task-tag-marks.md`, and `docs/capture.md`, and record/amend governing decisions (`decisions:task-block-anatomy`, `decisions:capture-tags-existing-tasks`, `decisions:capture-percent-o-tags-tasks`).
3. **Phase 3 — `sase-bob` (Bridge Compilation & Exposure)**
   - Read `request.sase_block`, run `sase_core` static analysis for `+project` override + dynamic output stores + diagnostics, enforce fail-closed exposure checks, store `sase_block` on the drafted `bob` bead, and support deprecated `#agent_plan` / `#agent_research` as transitional fallbacks (refusing if combined with an explicit `sase` block).
4. **Phase 4 — `bob-plugins` + `bob-mac-capture` + `dotfiles`/Snipstop (Delightful Authoring Surfaces)**
   - Ship `bob-sase` plugin in `bob-plugins` (resident `sase lsp` stdio client, CM6 semantic tokens, custom completion popover, diagnostics, hover, on-type formatting, compact at-rest/Reading card, mobile lexical fallback).
   - Ship violet capsule `#agent` tag mark in `bob-ledger-tools` reusing `--bob-anatomy-glyph-agent`.
   - Carve out `sase` fences in `bob-snippets` (`040-prose-guard.js`) and `bob-mac-capture` (`CaptureSnippetProseGuard.swift`).
   - Ship resident `SaseLspClient`, `sase_block` highlighting/completion, `⌘E`/`Tab` existing-block preload, `Shift+Enter` fence promotion, and `BlockDiffCard` preview in `bob-mac-capture`, benchmarked against `decisions:capture-keystrokes-have-latency-budgets`.
   - Migrate the 12 clean snippets (plus fixed `forw`) from `scopes.sase` to global in `snippets.yml`.
5. **Phase 5 — Retire `#agent_plan` & `#agent_research`**
   - Migrate any remaining open `#agent_plan` / `#agent_research` tasks in the vault to `#agent` + ```` ```sase ```` block.
   - Retire `#agent_plan` and `#agent_research` from `bob-cli` (`BUILTIN_TASK_TAGS`, `agent_tags.rs`, `%o:` teaching rewrites), `bob-plugins` (Task Card Tags stage), `sase-bob`, and delete the legacy regex-rewriting path in `sase`'s `work_research.py`.
