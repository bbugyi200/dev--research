# Task-owned `sase` blocks: one `#agent` switch, one reusable launch recipe

> **Research query:** How should the `^sase-macro-code-blocks` task in `~/bob/sase_bob.md` be designed and implemented so the feature is intuitive, reliable, and beautiful? Critique the plan in general—whether it is a good idea or calls for a different approach—explicitly call out any justified adjustments to the requirements, and conclude with a recommended solution.

![Overview infographic of task-owned sase code blocks, the #agent trigger tag, and the compilation pipeline](sase_macro_code_blocks_infographic.png)

## Bottom line

**Build it** — [phased reader-first](#phased-rollout) across `sase-core`, `sase`, `sase-research-artifacts`, `bob-cli`, `sase-bob`, `bob-plugins`, `bob-mac-capture`, and `chezmoi`, with **six deliberate requirement adjustments** called out in [§ Justified requirement adjustments](#justified-requirement-adjustments).

All three researchers independently reached **build** and converged on the core state separation: **`#agent` requests work (consumed at claim), the `sase` block describes how to run it (preserved across claim and redo), and the bound agent link records what happened.** They disagreed on seven design calls — bare indented fence vs. bullet-prefixed fence, Snipstop global migration vs. `sase`-scoped activation, the Jinja bead-ID variable spelling, declarative `task_dispatch:` macro metadata vs. hardcoded `#research_swarm` rewriting, whether Bob Mac Capture speaks `sase lsp` directly or proxies through `bob-cli`, single-line `%sase:` capture shorthand vs. multiline-only capture, and how `#agent` and at-rest `sase` blocks render in Obsidian. [§ Disagreements and the calls made](#disagreements-and-the-calls-made) resolves each with primary code and benchmark evidence.

### The recommended solution in one paragraph

Keep the simplest delegation a single `#agent` tag on the task line, and let any task optionally own at most one Zone 3 ```` ```sase ```` code fence directly beneath its managed links (`bob-cli` canonicalizes to a bare tab-indented ```` \t```sase ```` matching `bob-copy` and `bob-run`, while tolerantly reading `\t- ```sase` and repairing `markdown.rs`'s [container-aware fence scanner](#container-aware-fence-scanner) so fenced examples never leak decoy tasks or get scooped into `Notes`). `bob-cli` stays 100% SASE-free: it treats the fence interior as opaque UTF-8, includes its exact bytes in request digests, excludes it from quoted note snapshots, preserves it on `bob agents bind`, forbids signed agents from adding or editing it, and adds `%sase: <tail>`, child ```` ```sase ````, and `%sase!` to `bob capture` (with `⌘E`/`Tab` existing-block preload and `BlockDiffCard` preview in Bob Mac Capture). In `sase-core`, add first-class `{{ bead_id }}` (`RunNeedsBead` + `SaseBlock` scope), per-document project + `bob_block` context in `sase-macro-lsp`, and a pure `analyze_sase_block` binding so `sase-bob` resolves leading `+project` overrides *before* fail-closed [exposure checks](#effective-project-routing-and-fail-closed-exposure-checks) (`private_sources`, `public_ok`, `dispatch_ok`) and gates `$(...)` shell substitution. Generalize `sase`'s 455-line `work_research.py` regex surgery into a declarative [`task_dispatch:` macro contract](#declarative-macro-contract-and-prompt-compilation) (`bead_id` optional input on `#research_swarm`), while auto-wrapping `#bd/work_task:{{ bead_id }}` around modifier-only blocks (`%m:`, `%e:`, `%dispatch:`, `#plan`, `#commit`, `#pr:`). On the desktop, both a dedicated [**`bob-sase`** Obsidian plugin](#obsidian-experience-and-agent-tag-mark) and [**Bob Mac Capture**](#capture-grammar-and-bob-mac-capture-ux) run one lazy resident `sase lsp` stdio peer process (~2.5–2.9 ms warm round-trips) over dedented `sase` payloads, paired with a compact violet-washed `#agent` capsule mark in `bob-ledger-tools` and [`sase`-scope Snipstop activation](#snipstop-audit-and-integration) inside `sase` blocks.

![How does a task's sase block compile and dispatch?](sase_macro_code_blocks__final.dispatch.png)

*Figure 1. Proposed dispatch and compilation pipeline. Only `#agent` creates a bead; an explicit `+project` override resolves before fail-closed exposure and syntax checks, and compilation wraps modifier blocks with `#bd/work_task` or binds declared `task_dispatch` swarms natively without rewriting directives. Converging arrows do not occur; branches leaving each hexagon are mutually exclusive alternatives, the thick arrow marks the primary claim path, and dashed borders/arrows mark proposed compilation paths. (Mermaid CLI 12.0.0, PDF-mirroring config; 758.4 × 776 px, fit 86.1%.)*

```mermaid
---
title: "How does a task's sase block compile and dispatch?"
accTitle: "SASE block dispatch and compilation pipeline"
accDescr: "Only tasks carrying #agent enter intake. Static analysis resolves any +project override before fail-closed exposure and syntax checks, drafts the bob bead, strips #agent while keeping the sase block, and compiles modifier blocks, declared task_dispatch swarms, or explicit work macros with bead_id."
config:
  layout: dagre
  flowchart:
    rankSpacing: 28
    nodeSpacing: 14
    wrappingWidth: 240
---
flowchart TD
  QTAG{{"`**Armed with #agent?**`"}}
  DRAFT["`**Inert draft**<br/>LSP assist, no bead`"]
  ANALYZE["`**Analyze & route**<br/>+project override or note`"]
  QSAFE{{"`**Checks pass?**`"}}
  REFUSE["`**Refusal row**<br/>Hold task, no bead`"]
  CLAIM["`**Draft bead & claim**<br/>Strip tag, keep block`"]
  QSHAPE{{"`**Block shape?**`"}}
  DIRECT["`**Modifiers or empty**<br/>Wrap work_task macro`"]
  SWARM["`**Declared swarm**<br/>Bind brief + bead_id`"]
  EXPLICIT["`**Explicit work macro**<br/>Render with bead_id`"]

  QTAG -->|"No"| DRAFT
  QTAG -->|"Yes"| ANALYZE
  ANALYZE --> QSAFE
  QSAFE -->|"No"| REFUSE
  QSAFE ==>|"Yes"| CLAIM
  CLAIM --> QSHAPE
  QSHAPE -.->|"modifiers"| DIRECT
  QSHAPE -.->|"task_dispatch"| SWARM
  QSHAPE -.->|"work_task_bead"| EXPLICIT

  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3

  class QTAG,QSAFE,QSHAPE decision
  class DRAFT,ANALYZE,CLAIM,DIRECT,SWARM,EXPLICIT outcome
  class REFUSE risk
  class ANALYZE proposed
  class DIRECT proposed
  class SWARM proposed
  class EXPLICIT proposed
```

---

## Ground truth

*Lead consolidation of three independent reports (`__cdx`, `__grk`, `__gem`, in this directory) plus primary verification against the live catalog and target repositories, 2026-12-19. Components marked **proposed** do not exist today.*

**Scope examined:** Retire the `#agent_*` tag family (`#agent_plan`, `#agent_research`) in favor of a plain `#agent` trigger tag plus a task-owned `sase` code block under the task (`~/bob/sase_bob.md#^sase-macro-code-blocks`). Use `sase lsp` (or shared `sase-core` logic) for syntax highlighting, macro/directive/Jinja completion, and editor parity with Neovim and the Prompt Composer; render `#agent` concisely and beautifully at a glance; audit migrating `scopes.sase` Snipstop snippets; make setting and changing a task's `sase` block effortless from Bob Mac Capture (`@foo+bar`); support a Jinja variable for the drafted `bob` bead ID (created iff `#agent` is present), `+project` overrides defaulting to the note's inferred project, and macro workflows such as `#research_swarm`; and draft a `"sase block"` glossary strand for `bob-cli`. Critique the plan, call out justified requirement adjustments, resolve every open question with a recommended default, and end with a concrete recommended solution.

Every claim below was verified against pinned repository revisions (`bob-cli b6e0dd7c`, `sase 58138de7`, `sase-bob d65aeda5`, `sase-core b8e25f7b`, `bob-plugins 92bf1dde`, `bob-mac-capture 7087c52b`, `sase-research-artifacts b9aecfc0`, `chezmoi 26d224c1`); items marked **[lead]** were independently discovered or verified during consolidation.

| # | Verified fact | Architectural implication |
| --- | --- | --- |
| T1 | **[lead]** In `bob-cli/src/native/markdown.rs` (`fence_marker`, line 16), fence detection counts only leading `b' '` spaces up to 3 (`indentation > 3` returns `None`) and rejects any leading `\t`. Meanwhile `task_anatomy.rs` strips list markers via `list_item_body` on `- ```sase` openers without stripping indentation on non-bullet closing lines, leaving bullet fences unclosed to EOF and exposing decoy `- [ ] #task ... #agent` lines inside indented fences to `note_tasks::scan` (`cdx` probe confirmed on `bob 0.10.0+80.gae07da5`). | Neither `\t```sase` nor `\t- ```sase` is safe until `markdown.rs` gains one container-aware fence scanner shared by `note_tasks`, `task_reqs`, `task_children`, `task_anatomy`, `task_block_layout`, `agents/requests`, and `agent_tags`. |
| T2 | In `bob-cli/src/native/task_block_layout.rs`, each `BlockChild` extent runs until `next.line_index - 1`, and `decisions:task-block-anatomy` keeps a closed 6-zone role registry. Unrecognized fenced children are either swallowed into `- **Notes**` during `first-req scoop` or glued onto the preceding managed link line during `bob task tidy` (`gem`). | `sase-block` must become a first-class role (`TaskChildKind::SaseBlock` / `AnatomyRole::SaseBlock`, Zone 3 after Managed Links and before Reqs) with shared `tests/fixtures/task_anatomy/vectors.json` before any writer emits it. |
| T3 | **[lead]** `bob-plugins/plugins/bob-chips/src/020-grammar.js` (`COPY_CHIP_FENCE_OPEN_RE` and `chipSerializeWith`, lines 323 & 416–418) already serializes and scans task-owned `bob-copy` and `bob-run` block cards as **bare tab-indented fences** (`\t```bob-copy`, no `- ` bullet prefix) and renders them cleanly through `registerMarkdownCodeBlockProcessor`. | Bare indented ```` \t```sase ```` is already the established Bob block-fence idiom; tolerantly reading `\t- ```sase` and normalizing it in `bob task tidy` avoids mixed `\t  ` indentation while forgiving hand-typed bullets. |
| T4 | **[lead]** In `bob-cli/src/native/capture_language/directive.rs` (line 122), `%s` (Schedule) currently matches `token.starts_with("%s")`, and `draft.rs` (`split_capture_draft`, lines 70–88) strips `@@` lines and splits items on blank lines before item parsing. | Adding `%sase:` / `%sase!` requires pre-carving `%sase` before `%s`'s prefix matcher, and child ```` ```sase ```` fences must be scanned as bounded spans in `draft.rs` before `@@` stripping and blank-line splitting. |
| T5 | Live stdio benchmark against `sase lsp` (`0.46.12`, `cdx`): cold startup + initial token/completion took **3.37–4.25 s**, whereas **warm p95 round-trips measured 2.5–2.9 ms** across 30 `didChange` + `semanticTokens/full` + `completion` cycles on non-file URIs. | Spawning a fresh SASE CLI per keystroke would blow Bob Mac Capture's 50 ms menu budget (`decisions:capture-keystrokes-have-latency-budgets`) by ~80×. A lazy resident `sase lsp` stdio process stays ~17× inside budget. |
| T6 | **[lead]** `sase-core/crates/sase_macro_lsp` (`tests/snippets.rs`, lines 685–727) **already links `snipstop-core` directly**, serves both global and `scopes.sase` Snipstop templates as LSP snippet completions, and automatically resolves `#{project}` in `bd`, `epic`, `repic`, `s`, and `wb` from a leading `+project` tag or the document's project. | Inside `sase` blocks, `sase lsp` already knows every `scopes.sase` snippet and resolves `#{project}` without moving SASE-only triggers into global prose. |
| T7 | **[lead]** `chezmoi`'s `snippets.yml` has **113 global snippets** and **17 `scopes.sase` snippets** (`"n"`, `bd`, `epic`, `forw`, `q`, `qp`, `r`, `repic`, `repr`, `rs`, `rsa`, `s`, `saf`, `sas`, `w`, `wb`, `work`). Five are 1-character directive triggers (`n` → `%i:`, `q` → `%q:`, `r` → `%q:$1`, `w` → `%w`, `s` → `#{project}`), five require `#{project}`, and `forw` has two template bugs (`wait_chats` instead of `wait.chats`, `{% endif %}` instead of `{% endfor %}`). Meanwhile `bob-snippets` (`010-load.js` line 123) vetoes `"code"` / `"formatting-code"` AST nodes and exports `--scope obsidian`, while `bob-mac-capture` (`CaptureSnippetProseGuard.swift` line 55) vetoes fenced/code spans and non-neutral Bob spans. | Moving `scopes.sase` to global would still fail inside `sase` blocks unless the code-fence veto is lifted, would drop the 5 `#{project}` entries, and would pollute global prose pickers with `%q:`/`%w`/`%i:`. Lifting the veto on `sase` blocks and loading `--scope sase` inside `sase` spans makes all 17 work cleanly without prose pollution. |
| T8 | **[lead]** `sase-core/crates/sase_core/src/editor/jinja/catalog.rs` uses flat `snake_case` scalars for run properties (`root`, `patch_name`, `workspace_num`, `n`, `N`), `#bd/work_task` names its input `bead_id`, and runtime execution sets `SASE_BEAD_ID`. `sase_macro_lsp/src/server/initialize.rs` currently binds one `root_dir`/`project` per server at `initialize` and assigns `JinjaScopeKind::Prompt` to `languageId: "sase"` (`jinja.rs`). | Naming the variable `{{ bead_id }}` matches existing SASE conventions and benefits all bead-backed prompts; `sase_macro_lsp` needs lightweight per-document `project` + `bob_block` context so one resident server handles a multi-project vault. |
| T9 | `sase/src/sase/bead/work_research.py` (455 lines) currently hardcodes `#agent_research` (`linker` bool only, `plan=false`) and regex-rewrites `%clan(...)` and `%id(...)` across expanded `#research_swarm` segments, whereas `sase_bob.md#^better-bob` explicitly lists downstream plans to rename `#agent_*` tags and add `#<host>*` remote-dispatch tags (`[lead]`). | A declarative `task_dispatch:` contract on `research_swarm.md` (with optional `bead_id` input) unlocks all `#research_swarm(...)` flags (`gemini`, `grok`, `image`, `audio`, `plan`, `lead_model`) without regex surgery, and `%dispatch:<host>` inside the `sase` block obsoletes per-host tags in `^better-bob`. |
| T10 | `bob-cli/src/native/agent_tags.rs` (`refuse_added_for_agent`) blocks signed agents (`agent.name_env`) only from adding `#agent*` tags, `sase-bob/src/bob_sase/bob_client.py` pins `agents requests` to `schema_version: 1`, and `sase-bob` qualifies exposure (`private_sources`, `public_ok`, `dispatch_ok`) per mode's output stores (`beads`, `agents`, `primary`, `plans`, `research`). | Agents must also be blocked from adding/editing `sase` blocks; `+project` overrides must resolve *before* exposure checks; and `sase-bob` readers must upgrade before `#agent_plan`/`#agent_research` tasks migrate so an older reader never ignores `sase_block` and runs research as direct code modification (`cdx`). |

---

## Critique of the plan

### Is this a good idea?

**Yes — this is a textbook decomposition fix.** The three-tag vocabulary (`#agent`, `#agent_plan`, `#agent_research`) conflated two orthogonal things with different lifetimes:

1. **The dispatch trigger (`#agent`)** — a one-bit, single-use arming switch that `bob agents bind` consumes the moment it claims the task.
2. **The launch recipe (```` ```sase ````)** — durable, multi-dimensional configuration (`+project`, `%m:`, `%e:`, `%q()`, `%dispatch:`, `#plan`, `#tale`, `#commit`, `#pr:`, `#research_swarm(...)`, and extra framing instructions) that should survive claim so inspecting what ran or re-arming a redo never requires retyping options from scratch.

Even better, primary inspection of `~/bob/sase_bob.md#^better-bob` (`[lead]`, T9) confirms that `sase` blocks immediately collapse **two separate pending backlog items** into zero extra tag syntax: there is no longer any reason to maintain `#plan`/`#research` task tags or invent per-machine `#<host>*` tags, because `#plan`, `#research_swarm(...)`, and `%dispatch:<host>` are already native SASE grammar.

### Why alternative approaches lose

- **Growing the tag catalog (`#plan`, `#research`, `#agent_opus`, `#<host>_plan`):** Repeats the combinatorial explosion that `decisions:capture-percent-o-tags-tasks` explicitly rejected, still cannot express macro arguments (`#research_swarm(gemini=true, image=true)`) or framing prose, and destroys chosen flags whenever `bob agents bind` strips the trigger tag.
- **Structured YAML drawer or frontmatter/inline fields (`- **SASE**` / `[sase_model:: ...]`):** Invents a second configuration dialect that diverges from the SASE Prompt Composer and Neovim, forfeits `sase-macro-lsp` completion/diagnostics, and forces `bob-cli` or `sase-bob` to maintain a parallel schema translator.
- **External prompt sidecar files linked from the task:** Splits one task across two files that drift during `bob task move`, `split`, `merge`, and vault archive, making quick one-line tweaks (`%m:@xlarge #plan`) heavyweight.
- **Treating the entire task body as unquoted SASE prompt text:** Dangerous and surprising — code snippets, `#headings`, `%` text, `@mentions`, and `$(...)` inside ordinary task descriptions or notes are quoted literal data today (`bob_sase.prompt` and `work_research._fence_block`) and must never execute accidentally.

### How this goes wrong and the guard for each

| Failure mode | Concrete guard in the recommended design |
| --- | --- |
| Fenced example inside a task leaks a decoy `#agent` task or swallows real sibling reqs (T1) | Replace `bob-cli/src/native/markdown.rs` `fenced_lines` with one container-aware fence scanner handling leading `\t`, spaces, and list markers uniformly across task scan, reqs, anatomy, layout, requests, and tag guards. |
| `bob task tidy` or `first-req scoop` files the `sase` block into `- **Notes**` (T2) | Register `TaskChildKind::SaseBlock` / `AnatomyRole::SaseBlock` in Zone 3 with shared `task_anatomy` and `task_reqs` fixtures before enabling any writer. |
| Old `sase-bob` binary sees `#agent` + `sase` block (`#research_swarm`), ignores the unknown field, and launches a direct code-editing agent (`cdx`, T10) | Ship reader and compilation support in `sase-core`, `sase`, and `sase-bob` first, gated by a capability/schema check in `sase-bob`, before migrating `#agent_plan`/`#agent_research` or enabling Capture/Task Card writers. |
| Unclosed or duplicate `sase` block under an `#agent` task silently falls back to bare direct work | Never fall back on malformed executable config: `bob agents requests` marks unclosed or duplicate (`>1`) direct `sase` blocks `invalid`, and `sase-bob` writes one actionable `⚠️ AGENT:` refusal row without drafting a bead. |
| Signed SASE agent plants a sleeper ```` ```sase ```` block (with `$(cmd)` or `%auto`) on a task the user later tags `#agent` (`gem`, `cdx`, `grk`) | Extend `bob-cli/src/native/agent_tags.rs` (`refuse_added_for_agent`) to refuse creating, modifying, or deleting any direct-child `sase` block whenever `agent.name_env` resolves, regardless of whether `#agent` is present. |
| `+public-project` inside a `sase` block on a private area note leaks private task text into a public bead/research repo (`gem`, `cdx`) | Resolve `+project` override via `sase_core::analyze_sase_block` *before* `qualify_exposure`, checking the task's Bob `parent_chain` (`private_sources`) and derived output stores (`research`, `plans`, `primary`) against the effective target project. |
| Synced vault edit introduces `$(...)` shell substitution that runs unattended on the dispatch host | `analyze_sase_block` flags `has_command_substitution`; unattended `sase-bob` intake refuses (or requires explicit human gate confirmation displaying the raw `sase` block) whenever `$(...)` is present. |
| Post-approval edit to the `sase` block races launch admission (`cdx`) | Include exact `sase` block payload bytes (whitespace-preserving) in `intent_digest` and `block_digest`, and verify the approved block digest in both `launch_gate.py` and `approved_launch.py` before running `sase bead work`. |

---

## Justified requirement adjustments

| # | Original `^sase-macro-code-blocks` requirement | Recommended adjustment | Why it is justified |
| --- | --- | --- | --- |
| **R1** | Migrate to a "`sase` code block **task bullet**" (`- ```sase`) | Emit **bare indented ```` \t```sase ````** (Zone 3) as canonical syntax; **accept `\t- ```sase` tolerantly on read** and normalize `\t- ```sase` → `\t```sase` in `bob task tidy` | Matches `bob-chips`'s existing `bob-copy` and `bob-run` block cards (T3), preserves pure `\t` indentation in a tab-indented vault, and avoids CommonMark `- ``` ` closing-fence bugs while forgiving hand-typed list bullets. |
| **R2** | "Migrate **all (right?)** snipstop snippets that are scoped to sase to global scope" | **Keep `scopes.sase` as the home for the 17 SASE triggers**, fix the two bugs in `forw` (`wait.chats`, `{% endfor %}`), carve out `sase` blocks from the `"code"` AST / span veto in `bob-snippets` and Bob Mac Capture, and load `snipstop export --scope sase` (binding `#{project}` from the task's effective project) when the caret is inside a `sase` block | Answers the brief's explicit *"(right?)"*: moving to global would still be blocked inside ```` ```sase ```` fences by `SNIPPETS_AST_VETO_NEEDLES`, would drop the 5 `#{project}` snippets (`bd`, `epic`, `repic`, `s`, `wb`), and would pollute ordinary prose pickers with `%q:`/`%w`/`%i:` shorthands (T6, T7). Scoped activation makes **all 17** work on `<Tab>` inside `sase` blocks with zero prose pollution. |
| **R3** | Jinja variable holding the `bob` bead ID (created iff `#agent` is present) | Name it **`{{ bead_id }}`** as a first-class SASE-core prompt variable (`JinjaAvailabilityRule::RunNeedsBead` + `JinjaScopeKind::SaseBlock`), and **auto-wrap `#bd/work_task:{{ bead_id }}`** for modifier-only blocks | Matches SASE's flat `snake_case` Jinja catalog (`patch_name`, `workspace_num`), `#bd/work_task`'s `bead_id` input, and `SASE_BEAD_ID` (T8); works for every bead-backed SASE run while keeping everyday blocks terse (`%m:@xlarge #plan`). |
| **R4** | Support macro workflows like `#research_swarm` | Add a **declarative `task_dispatch:` frontmatter contract** + optional `bead_id` input on `research_swarm.md` (retiring `work_research.py`'s 455-line regex rewriter), while **refusing raw unowned top-level `---` and `%{...\|...}`** in v1 | Unlocks every `#research_swarm(...)` argument (`gemini`, `grok`, `image`, `audio`, `plan`, `lead_model`, plus `:: framing prose` from `rs`/`rsa`) and future workflow macros cleanly without brittle `%clan`/`%id` string surgery or stranded unowned beads (T9). |
| **R5** | Override `+project` inside `sase` block (defaulting to note's inferred project) | Resolve at most one leading `+project` (or VCS ref) **before** `sase-bob` exposure qualification, extend `bob-cli` agent write guards to `sase` blocks, and gate `$(...)` shell substitution | Preserves fail-closed `private_sources` / `public_ok` / `dispatch_ok` guarantees and closes sleeper prompt-injection via agent vault edits (T10). |
| **R6** | Use `sase lsp` (or its logic) in Obsidian and support the same completion in Capture | Run **one lazy resident `sase lsp` stdio peer process** directly in both desktop Obsidian (new **`bob-sase`** plugin) and **Bob Mac Capture** (`SaseLspClient.swift`), while `bob-cli` owns the `%sase:` / ```` ```sase ```` / `%sase!` capture envelope with zero SASE imports | Gives 2.5–2.9 ms warm LSP parity across TUI, Neovim, Obsidian, and Capture (`decisions:rust-core-required`, `decisions:capture-keystrokes-have-latency-budgets`) without coupling `bob-cli` to SASE (`decisions:mac-capture-is-a-thin-client`). |

---

## Disagreements and the calls made

| Topic | `cdx` | `grk` | `gem` | Lead resolution & evidence |
| --- | --- | --- | --- | --- |
| **1. Fence Markdown shape** | List bullet (`- ```sase`) after fixing container scan | Bare indented fence (`\t```sase`) in Zone 3 | Bare indented `\t```sase` canonically; tolerantly read `\t- ```sase` and normalize in `tidy` | **`gem` + `cdx`'s container-scanner fix.** `bob-chips` already standardizes bare `\t```bob-copy` and `\t```bob-run` fences (T3), avoiding mixed `\t  ` indent in a tab-indented vault; tolerant read + unified `markdown.rs` scanning prevents any decoy leak or user surprise (T1). |
| **2. Snipstop `scopes.sase` migration** | Migrate 0; keep `scopes.sase` and rely on LSP completion | Migrate 0; read `scopes.sase` + global inside fence | Migrate 12 of 17 to global (fix `forw`), keep 5 `#{project}` in `scopes.sase`, carve out `sase` fences in prose guards | **Synthesized (`grk` scoping + `gem` veto carve-out & `forw` fix + `[lead]` `#{project}` binding).** Keeping `scopes.sase` avoids dumping `%q:`/`%w`/`%i:` into global prose; fixing `forw`, lifting the code-fence veto on `sase` blocks, and loading `--scope sase` with `#{project}` bound inside `sase` spans makes **all 17** work on direct `<Tab>` *and* via `sase lsp` (T6, T7). |
| **3. Bead ID Jinja variable** | `{{ bob.bead_id }}` (Bob blocks only) | `{{ bob_bead }}` + `bead_id` alias (rendered pre-macro) | `{{ bead_id }}` (`RunNeedsBead` + `SaseBlock` in `sase-core`) | **`gem` (`{{ bead_id }}`) + pre-expansion & runtime binding.** `sase-core`'s Jinja catalog uses flat `snake_case` scalars (`patch_name`, `workspace_num`) and `#bd/work_task` already documents `bead_id` (T8). Avoids Bob-specific namespacing inside `sase-core`. |
| **4. `#research_swarm` & workflow compilation** | Keep `work_research.py` adapter; restrict flags to `linker` only in v1 | Keep `work_research.py` expander; allow `#research_swarm` args; forbid `%id`/`%clan`/`---` | Add declarative `task_dispatch:` macro metadata + optional `bead_id` input on `research_swarm.md`; retire regex rewrites | **`gem` (`task_dispatch:`) + `grk`'s v1 top-level `---`/`%{...\|...}` refusal.** Restricting `#research_swarm` to `linker` defeats the `rsa` snippet (`gemini=true, image=true, grok=true`, T7). Declarative `task_dispatch:` supports all `#research_swarm` flags cleanly while refusing raw unowned `---` fan-outs keeps v1 `harvest` ownership 100% deterministic. |
| **5. Bob Mac Capture completion transport** | `bob` delegates `sase` range to external SASE provider orchestrated by Swift | `bob capture-complete` serves `sase_block` rows (no LSP in Mac app) | Resident `SaseLspClient.swift` stdio peer beside `BobProcessClient` and `SnipstopCatalogStore` | **`gem` / `cdx` (resident `SaseLspClient` in Mac app over `bob`-owned spans).** `grk`'s `bob capture-complete` bridge would either violate `bob-cli`'s zero-SASE-imports boundary or pay 3.4–4.2 s per cold SASE spawn (T5). `bob-mac-capture` already orchestrates `SnipstopProcessClient` alongside `bob`. |
| **6. Capture editing syntax** | Multiline child fence + dedicated UI action buttons (`Save draft` / `Save & request`) | Multiline child fence + clickable recipe card | Trailing `%sase: <tail>` fast path + multiline child ```` ```sase ```` + `%sase!` clear + `⌘E`/`Tab` preload + `BlockDiffCard` | **`gem`.** Fits Bob Capture's keyboard-first single-input model (no mouse-only modal buttons), makes 1-line edits (`@foo+bar %sase: %m:@xlarge #plan`) instant, supports multiline fences via `Shift+Enter`, and reuses `BlockDiffCard.swift`. |
| **7. `#agent` & at-rest block visuals in Obsidian** | `[♙ Agent]` wash + collapsed 1-line summary in Reading view (open in Live Preview) | Plain blue-gray `Agent` text pill (no icon) + collapsed hairline summary | Violet-washed `[🤖 agent]` capsule (using existing `--bob-anatomy-glyph-agent` stroke mask) + compact highlighted card showing effective project pill | **`gem` with `cdx`'s folding threshold (>6 lines).** Reuses Bob's shipped monochrome stroke robot mask and violet agent hue (`docs/task-tag-marks.md`), shows the actual highlighted prompt lines at rest (1-line blocks take ~1 row) with an effective project badge (`↳ dev` vs `+dev ↗`), and folds only long blocks. |
| **8. Where `sase_block` travels to `sase bead work`** | Writer-local immutable file record keyed by digest; opaque ref on bead | Dedicated `sase_block` field on `bob` bead (outside quoted description) | Dedicated `sase_block` field on `bob` bead + exact digest recheck at launch | **`grk` / `gem` (dedicated `sase_block` field on `bob` bead) + `cdx`'s exposure & digest recheck.** Exposure checks already verify store visibility before bead creation, and storing `sase_block` on the bead lets CLI, TUI, gate approval, and remote `%dispatch` compile without depending on writer-local disk state. |

---

## Architecture and detailed design

### Ownership boundaries across repositories

![Which layer owns Bob syntax versus SASE semantics?](sase_macro_code_blocks__final.architecture.png)

*Figure 2. Repository and process ownership boundaries. `bob-cli` owns every vault byte, fenced span, capture directive, and agent write guard with zero SASE imports; desktop editors project only the dedented `sase` payload to a resident `sase lsp` server, while `sase-bob` and `sase` compile settled requests through `sase-core`. Solid arrows show Bob envelope and JSON data flow, the thick arrow marks shared Rust analysis, and dashed boxes/arrows mark the proposed desktop LSP peers. (Mermaid CLI 12.0.0, PDF-mirroring config; 598.7 × 1130.2 px, fit 79.0%.)*

```mermaid
---
title: "Which layer owns Bob syntax versus SASE semantics?"
accTitle: "Ownership boundary across Bob, desktop editors, and SASE"
accDescr: "bob-cli owns vault Markdown, container-aware fence spans, capture grammar, and agent write guards without SASE imports. Desktop editors project only the dedented sase payload to a resident sase lsp process, while sase-bob and sase compile settled requests through sase-core."
config:
  flowchart:
    rankSpacing: 30
    nodeSpacing: 18
    wrappingWidth: 200
    subGraphTitleMargin:
      top: 8
      bottom: 16
---
flowchart TB
  VAULT["`**Vault task block**<br/>Zone 3 fence + tag`"]
  CLI["`**bob-cli**<br/>Zero SASE imports`"]

  subgraph EDIT["Desktop editors (proposed LSP peers)"]
    direction LR
    OBS["`**Obsidian bob-sase**<br/>Virtual doc per fence`"]
    CAP["`**Bob Mac Capture**<br/>Bob span + peer LSP`"]
  end

  CORE["`**sase-core & sase lsp**<br/>Tokens & block analyze`"]
  BRIDGE["`**sase-bob & bead work**<br/>Exposure & compile`"]

  VAULT -->|"reads & writes"| CLI
  VAULT -->|"fence body"| OBS
  CLI -->|"payload span"| CAP
  CLI -->|"sase_block JSON"| BRIDGE
  OBS -.->|"stdio LSP"| CORE
  CAP -.->|"stdio LSP"| CORE
  CORE ==>|"analyzes"| BRIDGE

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3

  class VAULT,CLI muted
  class OBS,CAP focus
  class CORE,BRIDGE outcome
  class OBS proposed
  class CAP proposed
  style EDIT fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```

| Repository | Owns | Explicitly does *not* own |
| --- | --- | --- |
| **`sase-core`** | `bead_id` Jinja catalog entry (`RunNeedsBead`) + `JinjaScopeKind::SaseBlock`; per-document `project` + `bob_block` context in `sase_macro_lsp`; pure `analyze_sase_block` wire & PyO3 binding (`decisions:rust-core-required`) | Bob vault Markdown, note routing, Obsidian DOM |
| **`sase`** | `sase bead work` compilation of `sase_block`; `task_dispatch:` macro frontmatter contract; pre-expansion & runtime `bead_id` Jinja injection; retiring `work_research.py` regex rewrites | Bob vault reads or writes |
| **`sase-research-artifacts`** | Optional `bead_id` input + `task_dispatch:` frontmatter on `research_swarm.md` | Bob-specific prompt wrappers |
| **`bob-cli`** | Container-aware `markdown.rs` fence scanner; `SaseBlock` task-anatomy role + Zone 3 layout + `tidy`/`move`/`split`/`merge` + shared TA vectors; `sase_block` on `bob agents requests`; agent write guard on `sase` blocks; `%sase:` / ```` ```sase ```` / `%sase!` capture grammar; `"sase block"` glossary strand | Parsing SASE syntax, importing SASE crates, or spawning `sase lsp` |
| **`sase-bob`** | Reading `request.sase_block`; calling `sase_core` static analyzer for `+project` overrides, output stores, `$(...)` presence, and diagnostics; fail-closed exposure checks; storing `sase_block` on drafted `bob` beads | Direct vault file writes, SASE LSP |
| **`bob-plugins`** | New **`bob-sase`** plugin (resident `sase lsp` stdio client, CM6 semantic tokens, completion popover, diagnostics, hover, on-type formatting, compact at-rest/Reading card, mobile fallback); `#agent` capsule mark in `bob-ledger-tools`; `sase`-fence carve-out + `--scope sase` in `bob-snippets`; Task Card updates | Reimplementing SASE's macro/directive parser |
| **`bob-mac-capture`** | Lazy resident `SaseLspClient.swift` over `bob`-reported `SaseBlockPayload` spans; `⌘E`/`Tab` existing-block preload; `Shift+Enter` fence promotion; `BlockDiffCard` preview; `--scope sase` snippet activation inside `sase` spans | Parsing Bob capture grammar or writing vault files (`decisions:mac-capture-is-a-thin-client`) |
| **`chezmoi`** | Fixing `forw` in `home/dot_config/snipstop/snippets.yml`; optional Neovim Markdown tree-sitter `sase` code-fence injection | Host AST guards |

---

### Vault syntax and task anatomy

#### Canonical shape and tolerant reading

In `bob-cli`, a task holds **at most one** direct-child `sase` block in **Zone 3** (immediately after Cancel Log and Managed Links, and before Requirements):

````markdown
- [ ] #task Migrate to task-owned sase blocks #agent ^my-task
	- 🧱 **BLOCKS:** [[#^follow-up]]
	```sase
	+dev %m:@xlarge #plan
	Verify round-trip tidy behavior on {{ bead_id }}.
	```
	- [ ] Support LSP syntax highlighting and completion
	- **Notes**
		- Fenced ```sase examples nested inside drawers or notes stay inert prose.
````

- **Canonical writer output:** Bare child-indented fence (```` \t```sase ````, or a backtick/tilde run 1 character longer than any run inside the payload), matching `bob-chips`'s existing `bob-copy` and `bob-run` serialization (T3). Info string is exact trimmed `sase` (ASCII case-insensitive on read, lowercase `sase` on write, no extra info tokens). Empty `sase` blocks are omitted (or removed on `%sase!`).
- **Tolerant direct-child read & `tidy` normalization:** Direct-child bullet fences (`\t- ```sase` with body/closer indented to the opening backtick column) are recognized as the same `SaseBlock` role and normalized to bare `\t```sase` by `bob task tidy`.
- **Depth rule:** Only a direct child of a `#task` (depth 1 relative to its owning `#task`; nested subtasks own their own depth-1 children) qualifies as `SaseBlock`. Any ```` ```sase ```` fence at depth ≥ 2 (under a requirement, loose note, or `- **Notes**` drawer) is ordinary fenced prose and never executes.

#### Container-aware fence scanner

Fix `bob-cli/src/native/markdown.rs` below all callers (T1) with one single-pass container-aware fence scanner per note:

1. Recognize any fence opener `^([ \t]*(?:[-*+]|\d+[.)])[ \t]+|[ \t]*)(`{3,}|~{3,})([^\r\n]*)$` (rejecting backtick openers whose info string contains `` ` ``, per CommonMark §4.5).
2. Record `(open_line, close_line: Option<usize>, content_indent_col, marker_char, marker_len, info, owner_task_line, is_direct_child)`. Match a closer only when its indentation is compatible with the container, uses the same `marker_char` with length `>= marker_len`, and has only trailing whitespace. Do **not** strip list markers from interior body lines when scanning for closers.
3. Feed the resulting masked interior ranges into `note_tasks::scan`, `task_reqs::note_req_forest`, `task_children`, `task_anatomy`, `task_block_layout`, `agents/requests`, and `agent_tags` so fenced checklist lines (`- [ ] #task decoy #agent ^trap`) can **never** be discovered as tasks, requirements, links, or drawers at any nesting depth.
4. If an unclosed fence opens as a direct `sase` child of a task, quarantine that task's `sase_block` as `state: "invalid", code: "unclosed_sase_block"` rather than letting it swallow sibling tasks or dispatch as bare `#agent`.

[The fence-ownership diagram](#figure-fence-ownership) maps how the proposed scanner would mask fenced examples at every depth and branch into nested prose, a single direct recipe, or refused dispatch.

<div id="figure-fence-ownership">

```mermaid
---
title: "How would Bob handle an indented sase fence?"
accTitle: "Example tasks inside indented code fences"
accDescr: "Today a tab can hide the fence from the scanner and expose an example task. The proposed scanner masks the contents at every depth. Nested examples stay prose. A single closed direct child can supply a recipe, while duplicate or unclosed blocks prevent dispatch."
config:
  flowchart:
    nodeSpacing: 12
    padding: 10
    rankSpacing: 16
    wrappingWidth: 205
    subGraphTitleMargin:
      top: 8
      bottom: 14
---
flowchart TD
  subgraph NEW["Proposed scanner"]
    C["`**Indented fence**<br/>Mask example tasks<br/>at every depth`"]
    Q{{"`**Direct task child?**`"}}
    N["`**Nested example**<br/>Literal text`"]
    V{{"`**One closed block?**`"}}
    S["`**Task recipe**<br/>Needs #agent`"]
    X["`**Refuse dispatch**<br/>Duplicate or unclosed`"]
    C -.->|"check depth"| Q
    Q -.->|"No"| N
    Q -.->|"Yes"| V
    V -.->|"Yes"| S
    V -.->|"No"| X
  end
  subgraph NOW["Today"]
    A["`**Indented fence**<br/>Tab hides opener`"]
    B["`**Example task**<br/>May look real`"]
    A -->|"can expose"| B
  end
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class Q,V decision
  class C,N,S focus
  class A,B,X risk
  class C,Q,N,V,S,X proposed
  style NOW fill:none,stroke:#C0392B
  style NEW fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```

_The proposed scanner would ignore fenced examples and recognize only a single closed `sase` block directly under the task as its recipe._

</div>

#### Task anatomy, layout, requests JSON, and write guard

- **Anatomy & Zone 3 (`decisions:task-block-anatomy`):** Add `TaskChildKind::SaseBlock` (`task_children.rs`), `AnatomyRole::SaseBlock` (`role: "sase-block"` in `task_anatomy.rs`), `Zone::SaseBlock` (between `Zone::ManagedLinks` and `Zone::Reqs` in `task_block_layout.rs`), a monochrome `< >` / code-brackets stroke glyph in the shared anatomy vector set, and shared conformance vectors in `tests/fixtures/task_anatomy/vectors.json` and `tests/fixtures/task_reqs/`.
- **Block operations:** `first-req scoop` never scoops `Zone::SaseBlock` into `- **Notes**`. `bob task move` and `archive` carry it byte-for-byte; `bob task split` keeps it on the original owner; `bob task merge` keeps the target's block, adopts the source's block when the target has none, and refuses when both tasks own non-identical `sase` blocks unless explicitly resolved.
- **Requests & bind contract (`src/native/agents/requests.rs`):**
  - Bump `bob agents requests` to `schema_version: 2` (or expose `--require-sase-blocks` / capability flag while `sase-bob` upgrades first; see [Phase 2–3 rollout](#phased-rollout)) and attach structured `sase_block`:
    ```json
    "sase_block": {
      "state": "present",
      "text": "+dev %m:@xlarge #plan\nVerify round-trip tidy behavior on {{ bead_id }}.",
      "line": 18,
      "revision": "sha256:...",
      "diagnostics": []
    }
    ```
    (`state` is `"absent"`, `"present"`, or `"invalid"` with `code` in `{"unclosed_sase_block", "duplicate_sase_block", "ambiguous_sase_block_indent"}`).
  - Exclude `sase_block` lines from `snapshot.notes`, include exact `sase_block.revision` in `block_digest` and `intent_digest` (without collapsing significant interior whitespace), and leave the `sase` block untouched during `bob agents bind`.
- **Signed-agent guard (`src/native/agent_tags.rs`):** Extend `refuse_added_for_agent` so any `bob` write under `agent.name_env` that creates, modifies, or removes a direct-child `sase` block (on tagged or untagged tasks alike) is refused, while byte-identical task moves and `sase-bob`'s authorized `--origin dispatch` tag consumption remain allowed.

---

### Static analysis and macro compilation

This layer spans `sase-core`, `sase`, `sase-research-artifacts`, and `sase-bob`, covering `+project` overrides, `{{ bead_id }}`, and macro compilation.

#### Pure static block analyzer

Add `sase_core::editor::sase_block::analyze_sase_block` (exposed to Python via `sase_core_rs` per `sase-core/AGENTS.md` recipes) so `sase-bob` and `sase bead work` share one deterministic Rust analysis pass with zero regex guesswork:

- **Extracted facts:**
  - `project_refs`: all top-level project tags (`+dev`) and workspace VCS refs (`#gh:...`, `#git:...`). `>1` distinct project targets sets diagnostic `multiple_projects_in_sase_block`.
  - `macros`: resolved top-level macro invocations, including whether any carries `task_dispatch:` metadata or `work_task_bead` (`#bd/work_task`, `#bob`), or planning markers (`#plan`, `#tale`, `#epic`, `#if_so_plan`).
  - `directives`: presence of explicit `%m`/`%model` (or model-setting macros), `%id`, `%clan`, `%dispatch`, `%wait`, top-level `---` segment breaks, and `%{...|...}` alternations.
  - `has_command_substitution`: whether unescaped `$(...)` is present outside literal comments/code.
  - `diagnostics`: syntax errors, unknown directives, unknown macro input keys, or invalid enum choices.

#### Effective project routing and fail-closed exposure checks

1. **Project resolution:** In `sase-bob`, if `analyze_sase_block` reports one explicit `+project` (or VCS ref), resolve it against enabled SASE projects (`find_projects`). Unknown, disabled, or ambiguous targets hold with an actionable `⚠️ AGENT:` refusal — **never** silently falling back to the note's project or home. If omitted, use today's `parent_chain` walk (`bob_sase.routes` → `sase_project:` frontmatter → note stem → `project_name_aliases`).
2. **Derived output stores & exposure check:** Derive required stores before creating any bead:
   - Always `("beads", "agents")`.
   - Add `"research"` when a `delivery_kind: research` macro (`#research_swarm`, `#research*`) is present.
   - Add `"plans"` (and set default bead size `large` + `delegated_parent_close: true`) when `#plan`, `#tale`, `#epic`, `#if_so_plan`, or `#research_swarm(..., plan=true)` is present.
   - Add `"primary"` unless the run is pure research (`delivery_kind: research` with `plan=false`).
   Run `qualify_exposure` against the **effective project**, **derived stores**, and the task's **vault `parent_chain`** (`private_sources`), refusing private-to-public leaks and gating `has_command_substitution` against unattended auto-launch.

[The research-privacy diagram](#figure-research-privacy) maps the proposed checks from inherited project or valid override to the two additional stores required when a swarm requests a plan.

<div id="figure-research-privacy">

```mermaid
---
title: "Proposed privacy checks for a research swarm"
accTitle: "Which project and stores must a research swarm check?"
accDescr: "An absent override uses the note's project. An invalid explicit target stops intake. For either valid route, research checks beads, agents and research. Requesting a plan also requires plans and primary."
config:
  flowchart:
    rankSpacing: 22
    nodeSpacing: 22
    wrappingWidth: 240
---
flowchart TD
  ROUTE{{"`**Project override?**`"}}
  NOTE["`**Inherit**<br/>Use the note's project`"]
  VALID{{"`**One enabled target?**`"}}
  TARGET["`**Override**<br/>Use the named project`"]
  HOLD["`**Hold request**<br/>No fallback to note`"]
  PLAN{{"`**Swarm requests a plan?**`"}}
  BASIC["`**Research only**<br/>Check beads, agents<br/>and research`"]
  BOTH["`**Research with plan**<br/>Check beads, agents,<br/>research, plans and primary`"]
  ROUTE -.->|"No"| NOTE
  ROUTE -.->|"Yes"| VALID
  VALID -.->|"Yes"| TARGET
  VALID -.->|"No"| HOLD
  NOTE -.-> PLAN
  TARGET -.-> PLAN
  PLAN -.->|"plan=false"| BASIC
  PLAN -.->|"plan=true"| BOTH
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class ROUTE,VALID,PLAN decision
  class NOTE,TARGET,BASIC,BOTH focus
  class HOLD risk
  class ROUTE,VALID,PLAN,NOTE,TARGET,BASIC,BOTH,HOLD proposed
```

_For either project route, requesting a plan adds `plans` and `primary` to the usual checks on `beads`, `agents` and `research`._

</div>

#### First-class bead ID Jinja variable

- **`sase-core`:** Add `bead_id` (`str`) to `crates/sase_core/src/editor/jinja/catalog.rs` with `JinjaAvailabilityRule::RunNeedsBead`, and add `JinjaScopeKind::SaseBlock` in `sase_macro_lsp` so `{{ bead_id }}` completes first with hover documentation (*"ID of the SASE task bead bound to this run; drafted when `#agent` is present on the Bob task"*) and zero false-undefined diagnostics even while a task is an untagged draft.
- **`sase` runtime:** Bind `"bead_id": issue.id` both during pre-macro Jinja rendering of `sase_block` in `sase bead work` and inside `_build_named_args` in `src/sase/axe/run_agent_exec.py` (merged cleanly alongside `root`, `patch_name`, `workspace_num`, `wait`, and `agents`). Task title, requirements, and notes remain safely fenced outside Jinja rendering so `{{ ... }}` in vault prose stays literal text.

#### Declarative macro contract and prompt compilation

Add optional `bead_id: { type: word, default: null }` and a `task_dispatch:` frontmatter block to `sase-research-artifacts/src/sase_research_artifacts/xprompts/research_swarm.md`:

```yaml
task_dispatch:
  prompt_input: prompt
  bead_input: bead_id
  delivery_kind: research
  output_stores: [research, agents]
  plan_arg: plan
  linker_args: [linker, image, diagrams, audio]
```

When `bead_id` is passed to `#research_swarm`:
- `research_swarm.md` sets clan `research.{{ bead_id | replace('.', '_') }}` natively, emits `%id(!research.<slug>.final, bead={{ bead_id }})` on `.final`, and emits the canonical report/bead delivery instructions on `.linker` (when `run_linker` is true) or `.final` (otherwise), retiring `work_research.py`'s 455 lines of `%clan`/`%id` regex surgery.

`sase bead work` compiles `issue.task_type_fields["sase_block"]` into three clean shapes:

| Block contents | Compiled output | Constraints & guards |
| --- | --- | --- |
| **1. Empty or modifier/rollover block** (`%m:@xlarge`, `%e:high`, `%dispatch:worker`, `#plan`, `#commit`, `#pr:name`, prose instructions) | `+<effective_project>`<br/>`%id(!<bead_id>, bead=<bead_id>)`<br/>`%m:<explicit or size-default>`<br/>`#bd/work_task:<bead_id>`<br/>`<rendered sase_block without duplicate +project/#plan>` | Explicit `%m:` or model macro overrides size default (`@large` when `#plan`/`#tale`/`#epic` is present, else `@medium`). `#plan` is emitted once, never duplicated by `phase_requires_plan(size)`. |
| **2. Declared `task_dispatch:` swarm** (`#research_swarm`, `#research_swarm(gemini=true, image=true)`, or `#research_swarm(...):: Focus on X`) | Expand macro with `bead_id=<bead_id>` and `prompt=<user framing + fenced Bob task brief>` (auto-supplying `prompt` when omitted); prefix `+<effective_project>` on each segment | Refuses user `%id` or `%clan` in the block (swarm owns member identities) and refuses combining `#plan` + `#research_swarm` as separate top-level macros (use `#research_swarm(plan=true)`). |
| **3. Explicit `work_task_bead` macro** (`#bd/work_task:{{ bead_id }}` or `#bob(...)`) | `+<effective_project>` + `%id(!<bead_id>, bead=<bead_id>)` +size-default `%m:` (if unset) + rendered block | Skips auto-wrapping `#bd/work_task` so it is never invoked twice. Raw top-level `---` and `%{...\|...}` refuse in v1 with a clear teaching message. |

---

### Obsidian experience and agent tag mark

#### Dedicated bob-sase plugin

Keep `bob-ledger-tools` free of SASE dependencies by adding a focused **`bob-sase`** plugin in `bob-plugins` (`src/fragments.json` build, `≤ 1,000` lines per fragment, deployed via `bob plugins sync`) with desktop `sase lsp` integration and a graceful mobile fallback:

1. **Lazy resident `sase lsp` stdio client:** Resolves `sase` (plugin setting → `~/.local/bin/sase`, Homebrew → `PATH`), spawns `sase lsp` lazily when an open note contains a ```` ```sase ```` fence, negotiates `snippetSupport: true`, caches `semanticTokensProvider.legend` and `experimental.sase.projectTagPalette` (all 18 project accent slots), and restarts with bounded backoff on crash. On Obsidian Mobile (no `child_process`) or machines without `sase`, degrades seamlessly to a zero-dependency lexical highlighter (`+project`, `#macro`, `%directive`, `{{ jinja }}`).
2. **Per-fence virtual documents (never full Markdown notes):** Projects only the dedented interior of each direct-child ```` ```sase ```` fence as `sase-block://<vault-path>#<open-line>?project=<inferred>&bob_block=1` (`languageId: "sase"`), mapping UTF-16 `(line, character)` coordinates back to CM6 buffer offsets and re-indenting multiline completions with the fence's tab prefix.
3. **Editor parity with Neovim and Prompt Composer:**
   - **Semantic tokens:** Macros, directives, typed arguments, Jinja delimiters/variables, artifact refs, alternations, and exact 18-hue project tag accents (`project-labels-never-keys` for display labels).
   - **Floating CM6 completion popover:** Triggered on `# ! / % . @ : ( , + < = { |` and `Ctrl+Space` (built directly on `@codemirror/view` + `@codemirror/state`, no new npm dependency). `Tab`/`Enter` accepts (honoring spacer collapse and `$1` tabstops), `Ctrl+N`/`Ctrl+P`/arrows navigate, and `Esc`/`Ctrl+[` dismisses (`decisions:q-and-ctrl-bracket-mirror-esc`).
   - **Diagnostics, hover, on-type formatting, & quick fixes:** Wavy error/warning underlines, hover signature/docs cards, `(` spacer collapse (`textDocument/onTypeFormatting`), and `textDocument/codeAction` quick fixes.
4. **Refined at-rest & Reading View recipe card (`registerMarkdownCodeBlockProcessor("sase", ...)`):**
   - In Reading View and when the Live Preview caret is outside the fence, renders a **sleek, low-profile SASE recipe card** instead of a tall grey code block:
     ```text
     - [ ] ⌗ Compare cache eviction policies                          [🤖 agent]
           ⟨⟩  +dev ↗  ·  Public
           #research_swarm(gemini=true, grok=true)
           Focus on cold-cache p99 latency and memory overhead.
     ```
   - A quiet header/gutter shows the monochrome stroke `< >` mark, the **effective project badge** (muted `↳ sase-bob` when inherited from the note chain vs. accented `+dev ↗` when explicitly overridden), a `Public` visibility badge when target stores are public, and an amber/red dot if diagnostics exist.
   - Prompts of 1–6 lines stay visible in crisp semantic-highlighted monospace (`0.88em`, tight `4px 10px` padding so a 1-line `#plan %m:@xlarge` block takes ~1 bullet row); blocks >6 lines fold cleanly with a disclosure chevron. Clicking anywhere in Live Preview places the caret at that exact character in raw source.
5. **Task Card integration:** Keep `g` → `agent` in Task Card Tags (`decisions:task-card-tags-toggle-catalog`), add an **`Edit sase block`** action on Task Card Delegate that inserts or focuses the Zone 3 ```` ```sase ```` fence, and when presets (`Plan` / `Research`) are picked on a task with an existing block, preserve compatible prose/directives with an undoable preview rather than clobbering user text (`cdx`).

#### Concise agent tag mark

In `bob-ledger-tools` (documented in `docs/task-tag-marks.md`), extend `bob-task-tag-marks` so `#agent` is unmistakable at a glance while harmonizing with Bob's existing glyph family:

- **Visual form:** A compact **violet-washed capsule** (`border-radius: 999px`, `font-size: 0.8em`) pairing Bob's **existing** 16×16 monochrome stroked robot-head CSS mask (`--bob-anatomy-glyph-agent`, `stroke-width: 1.75` — already defined in `bob-ledger-tools/styles.css`) with the concise label **`agent`**.
- **Palette & lane contrast:** `--bob-agent-tag-ink: color-mix(in srgb, var(--color-purple, #a882ff) 78%, var(--text-normal))`, `12%` wash fill, `32%` hairline border — tested legible across red Blocked `[?]`, yellow WIP `[/]`, and green Next `[*]` line tints, fading `40%` toward `--text-faint` (`opacity: 0.75`) on closed tasks.
- **Reversibility & DOM safety:** Live Preview reveals literal `#agent` on inclusive cursor touch; Reading View styles `a.tag.bob-agent-tag-mark` in place (preserving copy bytes and tag-search click); tooltip reads `#agent · armed for SASE dispatch\nSpace g to toggle` (no `::` so Dataview `innerHTML` scans never misfire). Once `bob agents bind` claims the task, `#agent` disappears and hands off visually to the bound `🤖 <bead-id>` status chip.

---

### Capture grammar and Bob Mac Capture UX

#### Dual capture grammar

In `bob-cli` and `bob-mac-capture`, the grammar pairs a 1-line `%sase:` fast path with a multiline ```` ```sase ```` fence:

| User intent | Single-line fast path | Multiline fence form (mirrors Zone 3) |
| --- | --- | --- |
| **New task + staged `sase` block (draft, no `#agent`)** | `@sase_bob Fix cache %sase: +dev %m:@xlarge #plan` | `@sase_bob Fix cache`<br/>```` ```sase ````<br/>`+dev %m:@xlarge #plan`<br/>```` ``` ```` |
| **New task + armed `#agent` + `sase` block** | `@sase_bob Fix cache %o:agent %sase: %m:@xlarge #plan` | `@sase_bob Fix cache %o:agent`<br/>```` ```sase ````<br/>`%m:@xlarge #plan`<br/>```` ``` ```` |
| **Set or replace `sase` block on `@route+id`** | `@sase_bob+fix-cache %sase: %m:@xlarge #plan` | `@sase_bob+fix-cache`<br/>```` ```sase ````<br/>`#research_swarm(gemini=true)`<br/>```` ``` ```` |
| **Set `sase` block + arm `#agent` atomically on `@route+id`** | `@sase_bob+fix-cache %o:agent %sase: %m:@xlarge #plan` | `@sase_bob+fix-cache %o:agent`<br/>```` ```sase ````<br/>`%m:@xlarge #plan`<br/>```` ``` ```` |
| **Clear existing `sase` block on `@route+id`** | `@sase_bob+fix-cache %sase!` | — |

- **Zero sigil collisions (T4):** Pre-carve `%sase:` (consuming the rest of that physical line as raw `SaseBlockPayload`) and `%sase!` before `directive.rs`'s `%s` prefix matcher, and scan child ```` ```sase ```` fences in `draft.rs` before `@@` stripping and blank-line splitting. Inside `SaseBlockPayload`, `#plan`, `%m:@xlarge`, `+dev`, `@research:...`, `---`, and `{{ bead_id }}` require zero escaping.
- **Narrow guarded `@route+id` extension:** Amend `decisions:capture-tags-existing-tasks` (bumping capture grammar revision above 51 and gating via `CaptureGrammarGate.swift`) so an explicit `@route+id` item with `%sase:` / child ```` ```sase ```` / `%sase!` (optionally paired with `%o:agent`) mutates *only* the target task's Zone 3 `sase` block (and `#agent` tag when `%o:agent` is present), bypassing Ensure Next and preserving lane, status, dates, links, and daily ledger under stale-file revision checks. Combining `%sase:` and a child fence on one item refuses (`duplicate_sase_block`).

#### Effortless editing and resident LSP in Bob Mac Capture

1. **Instant existing-block preload (`⌘E` or `Tab`):** When `@route+id` resolves to a task in `capture --dry-run`, `bob` returns `existing_sase_block` and `inferred_route`. The preview card displays the task's current highlighted `sase` block with a quiet **`⌘E` Edit sase block** hint; pressing **`⌘E`** (or typing `%sase:` and pressing **`Tab`** while empty) preloads the existing block into the draft (1-line `%sase: ...` or multiline ```` ```sase ````) with the caret at the end.
2. **`Shift+Enter` multiline promotion & `BlockDiffCard` preview:** Pressing `Shift+Enter` inside `%sase: <text>` promotes it cleanly to a child ```` ```sase ```` fence; `BlockDiffCard.swift` renders the exact before/after Zone 3 diff before `Return` commits.
3. **Latency-safe `SaseLspClient.swift`:** Modeled directly after `SnipstopCatalogStore.swift`, `bob-mac-capture` lazily spawns one resident `sase lsp` stdio peer process on first `SaseBlockPayload` span. While the caret is inside `bob`-reported `SaseBlockPayload` UTF-8 offsets, `didChange` + `semanticTokens/full` + `completion` round-trip in ~2.5–2.9 ms (T5) — preserving `decisions:mac-capture-is-a-thin-client` and staying comfortably inside `decisions:capture-keystrokes-have-latency-budgets` (p95 menu ≤ 50 ms, local filter ≤ 16 ms, zero cost on ordinary capture lines).

---

### Snipstop audit and integration

Auditing all 17 entries in `chezmoi/home/dot_config/snipstop/snippets.yml` (`scopes.sase`) against live `snipstop export` behavior (T6, T7):

- **Bug fix required immediately in `snippets.yml`:** Fix `forw` (`wait_chats` → `wait.chats` and `{% endif %}` → `{% endfor %}`).
- **Why keeping `scopes.sase` + activating `--scope sase` inside `sase` blocks beats bulk global migration:**
  - Five triggers (`"n"` → `%i:`, `q` → `%q:`, `r` → `%q:$1`, `w` → `%w`, `s` → `#{project}`) are 1-letter SASE directive/variable shorthands that add noise to global prose pickers, and five triggers (`bd`, `epic`, `repic`, `s`, `wb`) require `#{project}`, which `snipstop --profile capture` drops and `bob-snippets`'s `SNIPPETS_QUARANTINE_RE` quarantines when unbound.
  - Meanwhile, `bob-snippets` (`040-prose-guard.js`) and `bob-mac-capture` (`CaptureSnippetProseGuard.swift`) currently veto **all** code fences (`"code"`, `"formatting-code"`, `isInsideCode`), which would block `rs<Tab>`, `rsa<Tab>`, and `qp<Tab>` inside ```` ```sase ```` even if moved to global!
- **Recommended clean design:**
  1. Keep all 17 entries in `scopes.sase` (with `forw` fixed).
  2. In `bob-snippets` (`040-prose-guard.js` & `050-store.js`) and `bob-mac-capture` (`SnipstopCatalogStore.swift` & `CaptureSnippetProseGuard.swift`), carve out direct-child ```` ```sase ```` fences and `SaseBlockPayload` spans from the code/syntax veto and load a cached `sase`-scoped snapshot (`snipstop export --scope sase --format json --offsets utf16`, single-line filtered only while on a `%sase:` single-line tail, multiline allowed inside ```` ```sase ```` fences).
  3. Bind `#{project}` at expansion time from the block's leading `+project` tag or the enclosing note's inferred project so **all 17** `scopes.sase` snippets (including `rs`, `rsa`, `qp`, `forw`, `bd`, `epic`, `repic`, `s`, and `wb`) expand cleanly on `<Tab>` *and* through `sase lsp` completion inside `sase` blocks, with zero leakage into ordinary prose.

---

### Draft sase block glossary strand

Create `sase/memory/glossary/sase-block.md` in `bob-cli` during implementation (via `/sase_memory_write`), matching `copy-chip` and `command-chip` house style:

`````markdown
---
title: SASE Block
aliases:
  - sase block
  - sase fence
  - sase code block
---

A task-owned fenced code block with info string `sase` (```` ```sase ````) sitting as a
direct child of a `#task` in Zone 3 (after managed links, before
[[task-requirement|requirements]]). It holds the reusable SASE launch recipe for that
task — an optional leading project override (`+project`), directives (`%m:`, `%e:`,
`%q:`, `%dispatch:`), macros and macro swarms (`#plan`, `#research_swarm`, `#commit`,
`#pr:`), `{{ bead_id }}` Jinja expressions, and framing instructions — while the task's
title, requirements, and notes remain quoted literal data.

A task owns at most one direct SASE block. `bob-cli` treats its payload as opaque UTF-8:
it imports no SASE code, excludes the fence from quoted note snapshots, includes its
bytes in request digests, carries it through `bob task tidy`, `move`, `split`, and
`merge`, and refuses signed agents (`agent.name_env`) from adding or editing it. A SASE
block without `#agent` is an inert draft that creates no bead and launches nothing;
`bob agents bind` consumes `#agent` on claim while keeping the SASE block intact for
inspection and redos.

In [[capture]], trailing `%sase: <text>` writes a single-line SASE block, a child
```` ```sase ```` fence writes a multi-line block, and `%sase!` clears an existing block on
an explicit `@route+id` target. On desktop, Obsidian (`bob-sase`) and [[capture-panel|Bob
Mac Capture]] delegate syntax highlighting, completion, hover, and diagnostics inside SASE
blocks to a resident `sase lsp` process.

Not an ordinary fenced code block inside a [[note-bullet]] or [[task-drawer]] (depth ≥ 2
stays inert prose), not the `#agent` trigger tag, and not a [[copy-chip]] or
[[command-chip]].
`````

---

## Phased rollout and governing decisions

### Phased rollout

*Rollout order: readers before writers.*

1. **Phase 1 — `sase-core` + `sase` + `sase-research-artifacts` (Language, analyzer, & `task_dispatch:`):**
   - Add `bead_id` (`RunNeedsBead`), `JinjaScopeKind::SaseBlock`, per-document `project`/`bob_block` context in `sase_macro_lsp`, and `analyze_sase_block` + PyO3 binding in `sase-core`.
   - Ratchet `sase-core-revision.txt` in `sase`; implement `task_dispatch:` frontmatter compilation, `sase_block` compilation in `sase bead work`, and `bead_id` Jinja runtime binding.
   - Add optional `bead_id` input + `task_dispatch:` metadata to `research_swarm.md` in `sase-research-artifacts`.
2. **Phase 2 — `bob-cli` (Container fence scanner, Zone 3 anatomy, requests v2, guard, capture grammar, glossary):**
   - Repair `markdown.rs` container-aware fence scanning (proving `cdx`'s decoy fixture at depth 0, 1, and 2 returns zero decoy tasks and preserves sibling reqs).
   - Land `SaseBlock` role, Zone 3 layout, shared `task_anatomy` / `task_reqs` vectors, `sase_block` on `bob agents requests`, `refuse_added_for_agent` extension, `%sase:` / ```` ```sase ```` / `%sase!` capture grammar, and [`sase/memory/glossary/sase-block.md`](#draft-sase-block-glossary-strand) (recording/amending `decisions:task-block-anatomy` and `decisions:capture-tags-existing-tasks`; riding the daily release train per `decisions:bob-cli-releases-ride-a-daily-train`).
3. **Phase 3 — `sase-bob` (Static analysis, exposure gates, & dual-read transition):**
   - Upgrade `sase-bob` to read `request.sase_block`, resolve `+project` overrides before `qualify_exposure`, gate `$(...)`, persist `sase_block` on drafted `bob` beads, and verify exact block digest at launch admission. Keep `#agent_plan` and `#agent_research` working as deprecated dual-read fallbacks (refusing if combined with a `sase` block).
4. **Phase 4 — `bob-plugins` + `bob-mac-capture` + `chezmoi` (Authoring & visual surfaces):**
   - Ship `bob-sase` plugin, `#agent` violet capsule mark in `bob-ledger-tools`, and `sase`-fence carve-out + `--scope sase` in `bob-snippets` (`bob plugins sync`).
   - Ship `SaseLspClient.swift`, `⌘E`/`Tab` preload, `Shift+Enter` fence promotion, `BlockDiffCard` preview, and `--scope sase` snippet support in `bob-mac-capture`, benchmarked before/after on the reference Mac against `decisions:capture-keystrokes-have-latency-budgets` and verified via exact-SHA macOS CI.
   - Fix `forw` in `chezmoi` `snippets.yml` (and add optional Neovim Markdown `sase` fence injection), followed by `chezmoi update -a --force`.
5. **Phase 5 — Vault migration & `#agent_*` retirement:**
   - Run a dry-run-first vault migration converting any open `#agent_plan` → `#agent` + `#plan` block and `#agent_research` → `#agent` + `#research_swarm` block (preserving `linker=true` and baseline suppression so migrated history never re-launches).
   - Retire `#agent_plan` and `#agent_research` from `bob-cli` (`%o:` teaching error showing `%o:agent %sase: #plan`), Task Card Tags, `sase-bob`, and delete the legacy regex path in `sase`'s `work_research.py`.

[The legacy-tag-transition diagram](#figure-legacy-tag-transition) traces the proposed handoff from dual-read handling and mixed-format refusal through dry-run previews of both conversions to post-retirement replacement syntax.

<div id="figure-legacy-tag-transition">

```mermaid
---
title: "What happens to a legacy agent tag?"
accTitle: "Proposed transition for #agent_plan and #agent_research"
accDescr: "While the reader supports both formats, an old tag works alone and is refused with a sase block. Migration previews conversions of open tasks before replacing old tags. After retirement, Bob rejects the old tags and shows the new syntax."
config:
  flowchart:
    nodeSpacing: 10
    padding: 10
    rankSpacing: 20
    wrappingWidth: 210
---
flowchart TD
  TAG["`**Proposed transition**<br/>#agent_plan or<br/>#agent_research`"]
  PHASE{{"`**Which stage?**`"}}
  MIX{{"`**sase block too?**`"}}
  OLD["`**Accept tag**<br/>Deprecated`"]
  STOP["`**Refuse**<br/>Mixed formats`"]
  PREVIEW["`**Open tasks**<br/>Dry run first`"]
  PLAN["`**#agent +<br/>sase block**<br/>#plan`"]
  RESEARCH["`**#agent +<br/>sase block**<br/>#research_swarm<br/>Keep linker=true`"]
  RETIRED["`**Reject tag**<br/>Show new<br/>syntax`"]
  TAG -.-> PHASE
  PHASE -.->|"Dual read"| MIX
  PHASE -.->|"Migration"| PREVIEW
  PHASE -.->|"Retired"| RETIRED
  MIX -.->|"No"| OLD
  MIX -.->|"Yes"| STOP
  PREVIEW -.->|"#agent_plan"| PLAN
  PREVIEW -.->|"#agent_research"| RESEARCH
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class PHASE,MIX decision
  class TAG,OLD,PREVIEW,PLAN,RESEARCH focus
  class STOP,RETIRED risk
  class TAG,PHASE,MIX,OLD,STOP,PREVIEW,PLAN,RESEARCH,RETIRED proposed
```

_Bob would accept a legacy tag alone during the transition, reject mixed formats and show the new syntax after retirement._

</div>

### Governing decisions

Decisions to cite in `research.7c.plan`:

- **`bob-cli`:** `decisions:task-block-anatomy`, `decisions:mac-capture-is-a-thin-client`, `decisions:capture-keystrokes-have-latency-budgets`, `decisions:capture-percent-o-tags-tasks`, `decisions:capture-tags-existing-tasks`, `decisions:capture-task-directives-are-line-owned`, `decisions:capture-sigils-say-where-what-how`, `decisions:capture-bullets-mirror-the-task-block`, `decisions:task-card-tags-toggle-catalog`, `decisions:q-and-ctrl-bracket-mirror-esc`, `decisions:bob-cli-releases-ride-a-daily-train`.
- **`sase`:** `decisions:rust-core-required`, `decisions:project-labels-never-keys`, `decisions:single-turn-agents`, `decisions:host-owned-completion`.

## Open questions and recommended defaults

Every open design choice has an explicit recommended default below so `research.7c.plan` can plan immediately without blocking:

| Open question | Recommended default | Rationale |
| --- | --- | --- |
| Canonical vault syntax vs. hand-typed `- ```sase` | Emit bare `\t```sase`; accept direct-child `\t- ```sase` on read and normalize to `\t```sase` in `bob task tidy` | Matches `bob-copy`/`bob-run`, keeps pure `\t` indentation, forgives bullet habit |
| Zone placement under `#task` | **Zone 3** (after Cancel Log and Managed Links, before Requirements) | Keeps dependencies first and launch recipe visible above long requirement checklists |
| Multiple direct `sase` blocks or unclosed `sase` fence on one task | **Refuse at settle** (`⚠️ AGENT:` diagnostic; never dispatch as bare `#agent`) | Fails closed rather than dropping user instructions or launching wrong mode |
| `scopes.sase` Snipstop entries | **Keep all 17 in `scopes.sase`**, fix `forw`, lift code-fence veto on `sase` spans, and activate `--scope sase` with `#{project}` bound inside `sase` blocks | Makes all 17 work on `<Tab>` in Obsidian & Capture `sase` blocks with zero prose pollution |
| Bead ID Jinja variable name | **`{{ bead_id }}`** (`RunNeedsBead` + `SaseBlock` in `sase-core`) | Consistent with `sase-core` flat snake_case globals, `#bd/work_task`, and `SASE_BEAD_ID` |
| Modifier-only `sase` block (`%m:@xlarge #plan`) | **Auto-wrap `#bd/work_task:{{ bead_id }}`** unless a `task_dispatch:` or `work_task_bead` macro is already invoked | Eliminates ceremony for 95% of blocks while allowing custom work entrypoints |
| `#research_swarm` argument support | **Allow full `#research_swarm(...)` inputs** (`gemini`, `grok`, `image`, `audio`, `plan`, `linker`, `lead_model`, `:: framing text`) via `task_dispatch:` frontmatter | Enables `rs`/`rsa` snippets directly and dynamically checks `plans`/`research` store exposure |
| Raw top-level `---` or `%{...\|...}` in a `sase` block | **Refuse in v1** (while allowing `task_dispatch:` macros that expand to `---`) | Guarantees a deterministic single bead/return owner for `sase-bob` harvest |
| `$(...)` command substitution inside a `sase` block | **Require explicit human launch gate confirmation** (refuse unattended auto-launch) | Prevents synced vault edits from running arbitrary shell commands unattended |
| `+project` override to an unknown or multi-project target | **Refuse (`Hold`)**; never fall back to the note's project or home | Explicit routing overrides must never be silently second-guessed |
| Obsidian plugin packaging | **Dedicated `bob-sase` plugin** in `bob-plugins` (+ `#agent` mark in `bob-ledger-tools`) | Preserves `bob-ledger-tools`'s zero-SASE boundary and degrades cleanly on Mobile |
| At-rest `sase` block folding in Obsidian | **Show 1–6 line blocks inline** in compact semantic-highlighted card; **fold >6 lines** with chevron | Keeps 1-line recipes glanceable without extra clicks while taming long prompts |
| Legacy `#agent_plan` & `#agent_research` retirement | **One dual-read transition phase**, dry-run vault migration to `#agent` + `sase` block, then **hard teaching refusal** | Prevents mixed-version mis-dispatch and avoids silent fallback to task types |
