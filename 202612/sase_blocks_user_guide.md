# SASE Blocks: A User's Guide

[bob-cli](https://github.com/bobs-org/bob-cli) ·
[sase-bob](https://github.com/bobs-org/bob-sase) ·
[bob-plugins](https://github.com/bobs-org/bob-plugins) ·
[bob-mac-capture](https://github.com/bobs-org/bob-mac-capture) ·
[sase](https://github.com/sase-org/sase) · 2026-12 · Public research edition

A **SASE block** is a small ` ```sase ` fence that sits under a Bob task and says
_how_ an agent should work on it: which project to use, which model, whether to plan
first, and whether to run a research swarm. Adding `#agent` to the task line tells SASE
to _start_. This guide covers writing, checking, arming, and fixing blocks.

> [!TIP]
> **Mental model.** `#agent` is the **trigger**. The ` ```sase ` block is the
> **recipe**. The `🤖` agent link is the **receipt**. Claiming a task removes the
> trigger but keeps the recipe, so redos and later runs reuse it.

## 1. The three pieces

| Piece | Where it lives | What it does | Lifetime |
| --- | --- | --- | --- |
| `#agent` | Task line | Arms the task for dispatch | Removed when an agent claims the task |
| ` ```sase ` block | One indent level under the task | Holds the launch recipe: project, model, macros, and framing text | Kept through claim, redo, `tidy`, `move`, and `archive` |
| `[[agents/…\|🤖 name]]` | Task line | Records which agent ran | Added when an agent claims the task |

**Before.** You write this:

````markdown
- [ ] #task Investigate the cache regression #agent ^cache-regress
	```sase
	+demo %m:@large
	#plan
	Compare the cold and warm paths before proposing a fix.
	```
	- [ ] Reproduce on a cold start
````

**After the claim.** Bob consumes `#agent`, binds the agent, and keeps the recipe
byte for byte:

````markdown
- [/] #task Investigate the cache regression [[agents/2026/demo-k3|🤖 demo-k3]] ^cache-regress
	```sase
	+demo %m:@large
	#plan
	Compare the cold and warm paths before proposing a fix.
	```
	- [ ] Reproduce on a cold start
	- 🛠️ **WORK LOG**
		- *2026-12-21 10:05* — 🤖 demo-k3 picked up
````

> [!NOTE]
> A block **without** `#agent` is an inert draft. It creates no bead and launches
> nothing. You can write it today and arm it next week.

## 2. From recipe to running agent

![What happens between writing a recipe and an agent running?](sase_blocks_user_guide__lifecycle.png)

_Figure 1. A recipe does nothing until `#agent` arms it. sase-bob then checks the
block. If the block fails, sase-bob writes a refusal and starts no agent. If it
passes, sase-bob claims the task, waits for a launch gate (always a separate
confirmation for `$(...)`), and passes the recipe to `sase bead work`. Editing the
recipe after the claim holds the request. (Mermaid CLI 12.0.0; 840 × 1008 px, fit
77.7%.)_

<details>
<summary>Mermaid source</summary>

```mermaid
---
title: "What happens between writing a recipe and an agent running?"
accTitle: "SASE block dispatch lifecycle"
accDescr: "A sase block without #agent stays an inert draft. With #agent, the sase-bob tick checks the block, refusing malformed or unsafe recipes. A passing task is claimed: a bob bead is drafted, #agent is consumed, and the recipe is kept. A Launch gate, or a stricter confirmation gate when the block contains $(...), precedes sase bead work, which compiles the recipe into one worker or a swarm. Editing the recipe after claim holds the request."
config:
  flowchart:
    rankSpacing: 14
    nodeSpacing: 14
    wrappingWidth: 240
---
flowchart TD
  WRITE["`**1 · Write the recipe**<br/>sase fence under the task`"]
  DRAFT["`**Inert draft**<br/>no bead, nothing launches`"]
  TICK["`**2 · Dispatch tick**<br/>sase-bob checks the block`"]
  Q2{{"`**Does the block pass?**`"}}
  REFUSE["`**Refusal row**<br/>malformed, bad +project,<br/>or unsafe exposure`"]
  CLAIM["`**3 · Claim**<br/>bob bead drafted,<br/>#agent consumed,<br/>recipe kept`"]
  GATE["`**4 · Launch gate**<br/>Launch or Drop`"]
  CONFIRM["`**4 · Confirm gate**<br/>raw block + digests`"]
  HELD["`**Held as changed**<br/>recipe edited after claim`"]
  RUN["`**5 · sase bead work**<br/>compiles recipe,<br/>starts the agents`"]
  WRITE -->|"no #agent"| DRAFT
  WRITE -->|"#agent armed"| TICK
  TICK --> Q2
  Q2 -->|"No"| REFUSE
  Q2 ==>|"Yes"| CLAIM
  CLAIM -->|"no $(...)"| GATE
  CLAIM -->|"has $(...)"| CONFIRM
  CLAIM -.->|"digest drift"| HELD
  GATE --> RUN
  CONFIRM --> RUN
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class WRITE,TICK,CLAIM,GATE,CONFIRM,RUN focus
  class Q2 decision
  class DRAFT,REFUSE,HELD risk
```

</details>

Three details matter in practice:

- **Dispatch ships switched off.** sase-bob's `#agent` intake and its 60-second tick start
  disabled, and `dispatch_ok` starts empty, so no project accepts dispatch. Turning them on is a deliberate
  rollout step in your `sase.yml`. See
  [dispatch config](https://github.com/bobs-org/bob-sase/blob/main/docs/dispatch.md#config).
- **Approval mode decides who clicks Launch.** In `gate` mode each claim gets a
  **Launch <bead>?** gate. In `approved` mode SASE launches automatically, except for
  blocks that contain `$(...)`. Each of those always waits for its own
  **Confirm $(...) launch <bead>?** gate, which shows the raw block and both digests.
- **The approved recipe is locked.** Each check before launch compares the live
  block's `sha256:` revision with the reserved one. If you edit an armed recipe after
  the claim, the request is held as `changed` and nothing runs with stale text.

## 3. Writing a recipe

### Placement rules

- **One block per task.** Indent it one level under the task line, below the Cancel
  Log and managed links and above requirements. Bob calls this slot "Zone 3."
- **The info string is `sase`** (case-insensitive). Any fence length works, and so do
  tilde fences. Bob writes a tab-indented fence that is longer than any backtick run in
  the payload.
- **Hand-typed `- ```sase` works too.** `bob task tidy` normalizes it to the bare
  form.
- **Deeper fences are ordinary Markdown.** A ` ```sase ` fence under a note bullet or
  requirement is not a recipe.
- **Bob treats the payload as data.** The task title, requirements, and notes reach the
  agent as quoted data. They are never evaluated as SASE syntax or Jinja.

### What can go inside

| Write | Meaning | Example |
| --- | --- | --- |
| _(nothing extra)_ | Default worker for the task | an empty block or prose only |
| `+project` | Override the destination project. Use it **first**, **once**, and name an enabled project | `+demo` |
| `%m:` / `%model` | Model | `%m:@xlarge`, `%m:opus` |
| `%e:` / `%effort` | Reasoning effort | `%e:high` |
| `%q:` / `%queue` | Queue budget and priority | `%q:2` |
| `%dispatch:` | Run on an enrolled remote machine | `%dispatch:buildbox` |
| `#plan` · `#tale` · `#epic` · `#if_so_plan` | Plan first. The bead size becomes `large` | `#plan` |
| `#research_swarm(...)` | Start a multi-model research swarm | `#research_swarm(grok=true)` |
| Other macros | Any macro your project defines | `#commit`, `#pr:…` |
| `{{ bead_id }}` | The task bead's ID, filled in at launch | `Mention {{ bead_id }} in the commit.` |
| Plain text | Framing instructions for the agent | `Keep the old path working.` |

### What the block refuses in v1

| Don't write | Why | Do this instead |
| --- | --- | --- |
| Two `+project` overrides, or one that is not first | The route would be ambiguous | Use one leading `+project` |
| `%id`, `%clan`, `%repeat` | SASE owns agent identity and fan-out | Remove them. The task's bead names the agent |
| Top-level `---` or `%{a \| b}` alternation | The block launches one worker or one swarm | Use a macro that declares its own swarm |
| `#plan` **and** `#research_swarm` | The swarm already owns delivery | `#research_swarm(plan=true)` |
| Two `%model` lines, or `%model` plus a model-setting macro | The model would be ambiguous | Pick one |
| `#agent_plan` / `#agent_research` **with** a block | Legacy tags conflict with recipes | Use plain `#agent` with `#plan` or `#research_swarm` in the block |

> [!CAUTION]
> `$(...)` shell substitution is allowed but never runs unattended. It always waits for
> an individual confirmation gate, even in `approved` mode.

## 4. Recipe cookbook

Each snippet below is the **payload** that goes inside the indented ` ```sase ` fence.

**Just do it.** Arm the task with no block and SASE starts the default worker at
`medium` size.

**Bigger model, more thought**

```text
%m:@xlarge %e:high
Keep the public API unchanged; add a regression test first.
```

**Plan before coding** (size becomes `large`; the agent proposes a plan)

```text
#plan
Sketch two options and recommend one.
```

**Send it to another project**

```text
+demo
Port the fix from the parent note's project into demo.
```

**Research swarm with extras**

```text
#research_swarm(gemini=true, grok=true, image=true):: Compare the two caching designs.
```

**Research that ends in a plan**

```text
#research_swarm(plan=true):: Find the cheapest safe migration path.
```

**Refer to the bead**

```text
Commit with "Bead: {{ bead_id }}" in the message body.
```

<details>
<summary>What does SASE actually launch? (three compile shapes)</summary>

`sase bead work` checks the block twice: once with the authored text and again after
it fills in `{{ bead_id }}`. Rendering may not add, remove, or rewrite a directive. The
block then compiles into one of three shapes:

| Your block contains | SASE launches | Prompt sketch |
| --- | --- | --- |
| No worker or swarm macro (modifiers and prose only) | One worker named after the bead | `+demo` · `%id(!demo-k3, bead=demo-k3)` · `%m:` _(yours or the size default)_ · `#bd/work_task:demo-k3` · _your block_ |
| An explicit worker macro, e.g. `#bd/work_task:{{ bead_id }}` | One worker, not wrapped a second time | `+demo` · `%id(…)` · `%m:` (only when unset) · _your block_ |
| One complete top-level call to a `task_dispatch:` macro (`#research_swarm(...)`) | A clan named `research.<slug>` whose lead is `.final` | The macro receives `bead_id` plus your `::` text followed by the fenced task brief |

`large` and `xlarge` single-worker tasks get `#plan` automatically unless the block
already requests planning. Reference:
[Task launches](https://github.com/sase-org/sase/blob/master/docs/reference/work-units/bead-work.md#task-launches)
and the
[`task_dispatch` field](https://github.com/sase-org/sase/blob/master/docs/reference/macros/fields.md#task-dispatch-field).

</details>

## 5. Where to write blocks

### Obsidian (Bob SASE plugin + Task Card)

At rest, each recipe renders as a compact card. Recipes of six lines or fewer stay
fully visible. Longer ones collapse behind a chevron. Click a character to edit at that
spot.

| Card mark | Meaning |
| --- | --- |
| `↳ demo` | The task inherits its note's project |
| `+demo ↗` | The recipe overrides the project |
| **Public** | Output goes to a public store |
| **Launch gate** | The block contains `$(...)` and needs confirmation |
| 🟠 / 🔴 dot | Language-server warning or error. Open the block to see underlines |

> [!NOTE]
> **Public** and **Launch gate** appear only after a matching preview. On an offline or
> stale card, a missing badge means "unknown," **not** "private" or "safe."

**Editing.** A resident `sase lsp` provides highlighting, hover docs (400 ms), and
completion. Type `#`, `%`, `+`, or `{`, or press `Ctrl+Space` to open completion. Use
`Ctrl+N`/`Ctrl+P` or the arrow keys to move through the list. Press `Tab` or `Enter` to
accept, and `Esc` or `Ctrl+[` to dismiss and stay in Vim insert mode. Obsidian's
tag suggester stays closed inside recipes. Snipstop's `sase` snippets expand with
`Tab`. For example, `bd` becomes `the #{project}-$1 bead`. `#{project}` comes from
the leading `+project` or the task's project. Run `snipstop list --scope sase` to see
the full set.

**Task Card Delegate** (`Space` → `d`, enabled with `agent_card.delegate: true`):

| Key | Action |
| --- | --- |
| `e` | Edit the recipe, or insert an empty fence in Zone 3 |
| `1` **Do** | Arm `#agent` and keep the recipe as written |
| `2` **Plan** | Arm `#agent` and add `#plan` or switch the mode marker to it |
| `3` **Research** | Arm `#agent` and add `#research_swarm` or switch the mode marker to it |

Delegate shows the destination and visibility before arming. Check for
**Private stores** or **Public bead store**. When a switch would drop macro arguments
or framing text, Delegate shows **Before/After** first. To **disarm without losing the
recipe**, press `Space` → `g`, toggle `#agent` with `g`, and press `Enter`. Armed tasks
show a small violet `#agent` capsule.

### Bob Capture (CLI and Mac app)

| Goal | Capture text |
| --- | --- |
| New task with a one-line draft recipe | `@work^preview Fix preview %sase: #plan` |
| Replace a recipe **and arm** an existing task | `@work+preview %o:agent %sase: +demo #plan` |
| Write a multi-line recipe | Item header, then a child ` ```sase ` fence below it |
| Clear the recipe (keeps any `#agent`) | `@work+preview %sase!` |
| Inspect the current recipe | `bob capture --dry-run -f json '@work+preview %sase:'` |

> [!IMPORTANT]
> Put `%o:agent` **before** `%sase:`. Everything after `%sase:` is recipe text,
> including trailing spaces. Use one tail **or** one fence per item. To edit an
> existing task, give one explicit open `@route+id` target. The edit keeps the lane
> and skips Ensure Next.

**Mac Capture extras.** After `@route+id` resolves, append ` %sase:` and press
`⇧⌘E` or `Tab` at the empty tail to load the saved recipe as one undoable edit.
`⇧Return` turns a one-line `%sase:` into a fence. Before you submit, the preview shows
an exact before/after diff of Zone 3. **Settings › SASE** controls the language server.

## 6. Check before you arm

```bash
sase bob preview --note inbox.md --line 14   # one task: route, visibility, mode, digest
sase bob preview --task '[[inbox#^cache-regress]]' -f json
sase bob scan --dry-run                      # every #agent task and why each would refuse
sase bob doctor                              # host readiness, including the block analyzer
```

`preview` reaches the same decision as dispatch. It shows the derived mode
(`direct`, `plan`, or `research`), size, output stores, visibility, and
`requires_cmdsub_gate`, without printing raw block text or project keys.

## 7. When it refuses

Refusals appear as a `⚠️ AGENT:` row under the task and in `scan` and `preview`.

| Code | What went wrong | Fix |
| --- | --- | --- |
| `duplicate_sase_block` | Two direct ` ```sase ` fences | Merge them into one |
| `unclosed_sase_block` | Missing closing fence | Add the closer at the same indent |
| `ambiguous_sase_block_indent` | Bob can't tell which task owns the fence | Indent with exactly one tab under the task |
| `sase_block_unknown_project` | `+project` names no enabled project | Fix the name, or enable the project |
| `multiple_projects_in_sase_block` | More than one `+project` | Keep one leading override |
| `private_source` | The override would move private-note work to a public store | Route to a private project |
| `sase_block_forbidden_directive` | `%id`, `%clan`, or `%repeat` | Remove it |
| `sase_block_competing_workers` / `…_invalid_composition` | Swarm plus worker or planner, or two swarms | Use one macro; for a planning swarm, pass `plan=true` |
| `legacy_tag_with_sase_block` | `#agent_plan` or `#agent_research` used with a block | Switch to `#agent` and put the mode in the block |
| `sase_block_analyzer_unavailable` | The installed `sase` is too old | Upgrade `sase`; `sase bob doctor` confirms |
| _held_ `changed` | Recipe edited after the claim | Redo from the agent card, or re-tag `#agent` and keep the `🤖` link |

## 8. Rollout status (2026-12-21)

| Surface | State |
| --- | --- |
| bob-cli: Zone 3 anatomy, capture grammar 52, `agents requests` schema 2 | ✅ Landed |
| sase / sase-core: analyzer, `{{ bead_id }}`, block compilation, `task_dispatch:` | ✅ Landed |
| sase-research-artifacts: `#research_swarm` accepts a task bead | ✅ Landed |
| sase-bob: block-aware dispatch, `preview`, refusals, `$(...)` gate | ✅ Landed |
| Obsidian: Bob SASE plugin, Delegate presets, `#agent` capsule, snippets | ✅ Landed and deployed |
| Bob Mac Capture: recipe editing, LSP assist, diff preview | 🟡 Landed; one bare-target `⇧⌘E` preload/hint fix still open |
| Retire `#agent_plan` / `#agent_research` and migrate the vault | 🟡 Pending. The legacy tags still work on their own (dual-read) |

## Sources

Current docs remain authoritative. This guide summarizes the docs below as of these
revisions:

- bob-cli `12682e39`:
  [SASE Block glossary](https://github.com/bobs-org/bob-cli/blob/master/docs/reference/glossary.md#sase-block),
  [Capture SASE recipes](https://github.com/bobs-org/bob-cli/blob/master/docs/capture.md#sase-recipes),
  [Agent requests](https://github.com/bobs-org/bob-cli/blob/master/docs/agents.md#requests)
- sase `ff4ca2e262`:
  [Starting bead work](https://github.com/sase-org/sase/blob/master/docs/reference/work-units/bead-work.md),
  [Templating](https://github.com/sase-org/sase/blob/master/docs/reference/macros/templating.md),
  [Macro fields](https://github.com/sase-org/sase/blob/master/docs/reference/macros/fields.md#task-dispatch-field),
  `src/sase/bead/work_sase_block.py`, `work_sase_swarm.py`
- sase-bob `490f3ba`:
  [Dispatch](https://github.com/bobs-org/bob-sase/blob/main/docs/dispatch.md#sase_block-dispatch),
  [Commands](https://github.com/bobs-org/bob-sase/blob/main/docs/commands.md)
- bob-plugins `b524bc36`:
  [Bob SASE](https://github.com/bobs-org/bob-plugins/blob/master/docs/bob-sase.md),
  [Task Card Delegate](https://github.com/bobs-org/bob-plugins/blob/master/docs/task-card.md#delegate),
  [Bob Snippets](https://github.com/bobs-org/bob-plugins/blob/master/docs/bob-snippets.md)
- bob-mac-capture `28d9bff1`:
  [SASE recipes](https://github.com/bobs-org/bob-mac-capture/blob/master/docs/sase-recipes.md)
- Design background:
  [Task-owned SASE code blocks](sase_macro_code_blocks/sase_macro_code_blocks.md)

## Change History

| Date | Author | Change |
| --- | --- | --- |
| 2026-12-21 | Claude (Opus 5.5) | First draft, based on the landed docs and code listed in Sources |
