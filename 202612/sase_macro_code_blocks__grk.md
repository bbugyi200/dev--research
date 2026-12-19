# The sase fence: the task keeps one launch recipe

> **Research question.** The `sase-macro-code-blocks` brief asks to retire the
> `#agent_plan` and `#agent_research` tags, keep a plain `#agent` tag as the
> "run this" switch, and put every other macro and directive in a `sase` code
> block on the task. The block should highlight and complete like the prompt
> composer and Neovim, be easy to set from the capture panel by targeting a
> task, render `#agent` so it is obvious and quiet, default the project from
> the note and allow an override, and offer a template variable for the bob
> bead id. Is that a good design, and what should the implementation be?
>
> *Researched 2026-12-19 against `sase-org/sase`, `bobs-org/bob-cli`, and
> `bobs-org/sase-bob` as checked out for this study, plus the installed
> Snipstop catalog's scope counts.*

## Recommendation

Build a **sase fence**: one fenced code block, info string `sase`, owned by the
task as its own zone. `#agent` on the task line remains the only launch
switch. The fence is the launch recipe — project, model, effort, rollover,
and at most one workflow — and it is lifted out of the task snapshot before
anything runs. The title, requirements, and notes stay quoted data, which is
how a bob bead's description works today.

```markdown
- [ ] #task Fix the parser #agent ^fix-parser
	```sase
	+bob-cli %m:opus %e:high
	#commit
	Prefer the existing recursive descent. The bead is {{ bob_bead }}.
	```
	- [ ] Keep the error on the token, not the line
```

A task with `#agent` and no fence keeps today's direct launch. A fence with
no `#agent` is a highlighted draft and launches nothing. That split is the
whole feature.

![What runs when a task carries a sase block?](sase_macro_code_blocks__grk.launch.png)

*Figure 1. Proposed. The fence launches only while `#agent` is on the line.
Research keeps its brief quoted inside the swarm expander that already exists.
Plan and direct quote the task text and then add the host work macro. Dashed
boxes are the new machinery; the solid draft is a fence that is stored and
not launched. Arrows out of a decision are alternatives. (Mermaid CLI 12.0.0;
765.9 × 650 px, fit 85.2%.)*

## Why this is worth doing

The three tags are a closed vocabulary sitting on top of an open prompt
language.

`#agent` drafts a medium bob task bead and `sase bead work` renders one
prompt: the inferred project tag, `%id(!<bead>, bead=<bead>)`, a size-derived
model, and `#bd/work_task:<bead>`. `#agent_plan` is that same prompt at size
`large`, which also appends `#plan`. `#agent_research` does not use that
prompt. It expands `#research_swarm` through `build_research_task_prompt_plan`,
quotes the bead as the brief, and rewrites `%id` and `%clan` so only the
`.final` member binds. Plan and research are already macros. The tags exist
because a task body cannot say them safely.

`bob_sase.prompt` and `bead_description` both wrap the vault text in a fence
longer than any backtick run inside it, and they say why: fenced code is a
literal zone, so `#name`, `%` directives, and `$(...)` in the task must not
run. Typing `#research_swarm` into the title would be quoted, not executed.
A dedicated executable region is the smallest way to let a task carry a real
prompt.

Adding more tags does not scale. Bob's capture decision
`capture-percent-o-tags-tasks` already rejected a letter per tag: the `%`
letters ran out, each tag copied the whole completion stack, and a closed
catalog is what turns a typo into a teaching error. `%dispatch`, `%m`, `%e`,
`%auto`, `#commit`, `#pr`, and `#research_swarm(linker=true)` are the prompt
composer's job. Re-encoding them as `#agent_opus` or `#apollo` would repeat
the decision the catalog exists to avoid.

So the brief is right about the shape. The adjustments below are about
keeping that shape from breaking quoting, capture latency, snippet scope, and
the research and plan contracts that already exist.

## Adjustments to the brief

These are deliberate changes to the written requirements.

1. **Leave sase-scoped snippets in the `sase` scope.** The brief says to move
   every sase-scoped Snipstop snippet to global, because the fence and the
   capture panel will want them. The installed catalog has 17 snippets in
   `scopes.sase`, 16 of them one line, and several triggers are one or two
   characters. Global snippets expand in every Snipstop client. A one-letter
   trigger on the capture line would rewrite ordinary words. The fence, the
   capture sheet, and Neovim should read `scopes.sase` plus the global list.
   Multi-line sase snippets expand inside the fence. The main capture line
   keeps skipping multi-line globals, which is the badge the snippet docs
   already show.

2. **Render one launch-time template context, not a second language.** The
   brief asks for a Jinja variable holding the bob bead id, completed
   alongside the variables agent prompts already have. Do that by rendering
   the fence with the existing runtime template context plus `bob_bead`, set
   to the drafted bead id. Also bind `bead_id` to the same string, because
   `#bd/work_task` already documents that name. Render the fence *before*
   macro expansion, so the id is concrete text by the time a macro body sees
   it. `bead_id` inside an expanded macro still means that macro's own input.
   Unknown names fail the settle check with one refusal row. Full `{% %}`
   comes along because this is the same renderer the composer uses; the
   completion menu leads with `bob_bead`, and the glossary says control tags
   are rarely the right tool in a fence.

3. **Keep `#plan` and `#research_swarm` as the workflows, and retire the
   extra tags by rewriting them into a fence.** For one release, a line that
   still says `#agent_plan` or `#agent_research` launches as it does today,
   and a migration rewrites it to `#agent` plus a fence (`#plan`, or
   `#research_swarm` with `linker=true` when the bead field already says so).
   After that rewrite, new uses of the two specialized tags refuse with a
   teaching error that shows the fence. A later wish to rename the family to
   `#agent`, `#plan`, and `#research` *tags* should be dropped. Plan and
   research are macros. A different machine is `%dispatch` in the fence, with
   the dispatch writer's host as the default.

4. **Decouple model from workflow.** Today `#agent_plan` means both "run
   `#plan`" and "use the large-size model." After this, `#plan` in the fence
   still selects size `large` and the plan enforcement gate, and a `%m:` in
   the fence overrides only the model. Someone who wants a stronger model on
   an ordinary task writes `%m`, not `#plan`.

5. **The host still owns identity and binding.** The fence must not set
   `%id` or `%clan` next to `#research_swarm`; the research expander rewrites
   those, and a hand-written pair would fight the lead-only bind. The fence
   must not include `#bob` or `#bd/work_task`; the host appends the work
   macro on direct and plan launches. A top-level `---` refuses. The fence is
   one fragment. It is not a hand-authored swarm.

6. **Agents cannot write the fence.** The existing rule is that an agent
   signature cannot add an `#agent` family tag. Extend that refusal to
   creating or editing the fence. The fence is executable prompt text,
   including `$(...)`, on the dispatch host. The task body is not.

## What the task should look like

The task sentence stays the loudest line. Two quiet signals sit on it.

**The pill.** While `#agent` is on the line, reading view replaces the raw
tag with a small trailing chip, one word, `Agent`, in the same blue-gray as
Bob's other chips, placed before the block id. No icon. The chip means "this
will launch." When bind removes the tag and writes the agent link, the chip
goes away with it; the link is then the signal, which is already the
contract. A refusal row stays the existing `AGENT:` line under the task. The
chip does not grow a second error.

**The recipe card.** A non-empty fence collapses, in reading view, to one
hairline line under the title: project display name, model if set, workflow
name if set. `bob-cli · opus · research` is the whole card. A chevron reveals
the fence. An empty recipe has no card, so a plain `#agent` task looks like
today's task plus the pill. Project labels use the display name, never the
directory key (`project-labels-never-keys`).

Source mode always shows the fence, indented as a child of the task, so the
cursor can sit inside it. The info string is `sase` and nothing else. The
text inside should look like a prompt you would paste into the composer,
because that is what it is.

### Where the bytes live

The fence is a zone, not a loose note and not a drawer full of bullets.

Task-block order stays: Cancel Log, managed links, then the fence, then
requirements, authored notes, drawers, logs. Cancel Log remains first. The
fence sits above the work and below `BLOCKS` / `DEPENDS ON`, so the
dependency is still the first thing under the title and the recipe is the
next. `bob task tidy` recognizes a `sase` fence and only repairs its
indentation. It does not file the fence into Notes, does not treat its lines
as requirements, and does not sort it among authored children. The first-req
scoop ignores it. Merge, split, move, and archive carry it with the task.
An empty fence is omitted, the same way an empty drawer is omitted.

The intent digest includes the fence bytes. Editing the recipe restarts the
settle clock, exactly as editing the title does.

An unclosed fence, or a `sase` fence that is not indented under exactly one
task, is a refusal at settle. It does not attach to a neighbor and it does
not count as "no recipe."

Bob's snapshot used by the bead description — title, requirements, notes —
excludes the fence. If the fence leaked into notes it would be quoted and,
separately, executed. The extractor removes it once.

The raw fence is also stored on the bob bead as its own field, not inside the
quoted description. `sase bead work` reads that field. The vault is the
source until the request is reserved. A later vault edit that changes the
digest holds the request as changed intent, which dispatch already does.

## Capture

Targeting a task is the edit gesture, and it must not pick up a second
meaning by accident.

- A marker-only `@route+id` still means Ensure Next.
- `@route+id` plus a `sase` fence, and no other operation, writes only the
  fence. Status, dates, children, links, and lane stay put. That is the same
  guarantee `%o:<tag>` already gives a marker-only target
  (`capture-tags-existing-tasks`).
- On a new task, the fence is written with the task, in the zone above.

The capture panel keeps its one-line grammar for the task itself
(`capture-task-directives-are-line-owned`,
`capture-keystrokes-have-latency-budgets`). The prompt catalog is queried
only while the caret is inside the fence, and only after the keystroke
settles. Outside the fence, completion stays the capture catalog it is today.

Inside the fence, completion is the prompt composer's catalog: macros,
directives, `+` projects, snippets from global and `scopes.sase`, and the
`{{` names that render in a launch, with `bob_bead` first. The Mac app does
not speak LSP. It is a thin client (`mac-capture-is-a-thin-client`): `bob
capture-complete` gains a `sase_block` context whose rows come from the same
editor helper bridge the language server uses. The panel paints those rows
and submits one `bob capture` call.

A resolved `@route+id` shows the recipe card under the draft. Opening the
fence from that card is the easy path; typing the fence is the power path.
Both write the same bytes.

## Highlighting

Use the language server for truth, and a small editor grammar for color when
the server is down.

Obsidian's plugin host can spawn `sase lsp`, but pointing that server at a
whole vault note would mix the note's Markdown with prompt grammar. The Bob
plugin opens a virtual document whose text is the fence body alone and whose
language id is `sase`. Completion, hover, and diagnostics come from that
session. A CodeMirror grammar colors directives, macro names, project tags,
and template braces so the fence is readable with the server stopped. Those
colors are presentation. Settle trusts the server's diagnostics, not the
grammar.

That split follows `rust-core-required`. Completion and diagnostics already
live in the Rust language server so the TUI, Neovim, and a third frontend
agree. The plugin does not grow a third macro parser. Capture does not
either.

The plugin change belongs in the plugin source repo and deploys with the
plugin sync. The copy inside the vault is not the source.

Neovim already has the server. A Markdown injection that sets the `sase`
filetype on a fence with info string `sase` is the whole editor change, so
the same fence highlights in a vault buffer and in a prompt buffer.

## What the fence is allowed to say

| Fence contents | Launch |
| --- | --- |
| Empty, or no fence | Direct. Medium. Host prefix, `%id`, `#bd/work_task`. |
| Directives only (`%m`, `%e`, `%auto`, `%dispatch`, `#commit`, `#pr`, prose) | Direct, with those directives spliced in front of the host suffix. `%m` wins over the size model. |
| `#plan`, plus any of the above | Plan. Size large, plan enforcement gate, `#plan` kept. `%m` still overrides the model. |
| `#research_swarm`, plus arguments such as `linker=true` | The existing research expander. Enforcement and "macro installed" gates stay. The brief is the quoted task. User prose in the fence is instruction outside that quote. `%id` and `%clan` in the fence refuse. |
| Both `#plan` and `#research_swarm`, or a second workflow, or a top-level `---` | Refusal row. Nothing launches. |

One workspace reference in the fence — `+name`, `#gh:`, or `#git:` —
overrides the note chain and is resolved *before* the bead store is chosen.
If the fence has none, the host prefixes the project inferred the way scan
already infers it: a route override, then `sase_project:`, then the note
stem, then an alias. Two references refuse. An unknown reference refuses and
does not fall through to the note, because an explicit route is never
second-guessed. That is the same rule `sase_project:` uses today.

`%dispatch` changes where the agent runs. It does not change where the bead
is stored.

The user's prose in the fence is a real instruction. Prose in the title,
requirements, and notes is data. `$(...)` in the fence is launch-time command
substitution, as it is in the composer. `$(...)` in the task body stays
inside the quote.

`{{ bob_bead }}` is empty while you are typing. Hover says it becomes the
bead id when the bead is drafted, which happens only if `#agent` is on the
line. A fence that mentions it and a task with no `#agent` is still a valid
draft; the name is checked when the task actually settles for launch.

## Migration and the glossary

Ship the reader before turning off the old tags.

1. Bob learns the zone, the digest, the capture context, and the agent
   refusal. Sase learns the fence field on `render_task_prompt` and
   `build_research_task_prompt_plan`. Old tags still launch.
2. A vault migration rewrites `#agent_plan` and `#agent_research` into
   `#agent` plus a fence, preserving linker. Dry-run first. The digest
   changes, so a task that had already settled settles again. That is the
   safe outcome.
3. New specialized tags start refusing, with the fence shown in the error.

When that lands, add one bob-cli glossary strand, `Sase Block`, aliases
`sase fence` and `sase code block`, through the memory-write path. The strand
should say, in the glossary's own voice: the fence is the launch recipe,
`#agent` is the switch, the pill is the glance signal, the card is the
summary, and the task text is data. It should name the capture gesture and
the `bob_bead` variable. It should not be a second copy of this report.

## What I would not build

- A free-form prompt that replaces `sase bead work`. Research delivery,
  plan gates, the deterministic agent name, and the lead-only bind are host
  contracts. The fence selects among them.
- Highlighting by aiming the language server at the whole note.
- An LSP session inside the menu-bar app.
- Moving sase snippets to global scope.
- New tags for model, host, or workflow.
- Putting the recipe in the bead description. That field is quoted on
  purpose.

## Tests that decide it

- Fence bytes are in the intent digest; editing them restarts settle.
- Tidy does not file the fence into Notes and does not parse it as
  requirements. The first-req scoop leaves it in place.
- An unclosed fence, and a fence not under exactly one task, refuse.
- An agent signature cannot create or edit a fence.
- The bead description's quoted body does not contain the fence, and the
  bead field does.
- `#research_swarm` still binds only the lead. A fence `%id` beside it
  refuses.
- `{{ bob_bead }}` in the fence equals the drafted id in the rendered
  prompt. The same token written in the title is unchanged, because the
  title is quoted.
- Capture completion inside the fence returns a macro row. Completion
  outside it does not call the prompt catalog.
- `+other` in the fence selects that project's bead store. A second `+`
  refuses. A fence with no project tag uses the note chain.

## Sources

- `bobs-org/bob-cli` `docs/capture.md` (reserved agent tags, `%o:<tag>` on a
  marker-only target) and `docs/task-requirements.md` (zone order, Notes
  scoop, tidy).
- `bobs-org/bob-cli` decisions `capture-percent-o-tags-tasks`,
  `capture-tags-existing-tasks`, `capture-task-directives-are-line-owned`,
  `capture-keystrokes-have-latency-budgets`, `mac-capture-is-a-thin-client`.
- `bobs-org/sase-bob` `docs/dispatch.md` and `docs/commands.md` (settle,
  route chain, plan and research gates, sizes). `src/bob_sase/prompt.py` and
  `draft.py` quote the vault text so macros inside it do not run.
- `sase-org/sase` `src/sase/bead/work_prompt.py` (`render_task_prompt`,
  `#plan` at large/xlarge, `vcs_launch_prefix`) and
  `src/sase/bead/work_research.py` (the research expander and the quoted
  brief). `docs/reference/macros/templating.md` and
  `docs/reference/macros/cli-and-editor.md` (template context, `sase lsp`,
  snippet scopes). `docs/reference/tui/snippets.md` (`scopes.sase` versus
  global, and capture skipping multi-line globals).
- `sase-org/sase` decision `rust-core-required`, and the display rule
  `project-labels-never-keys`.

<details>
<summary>Mermaid source: Figure 1</summary>

```mermaid
---
title: "What runs when a task carries a sase block?"
accTitle: "Proposed path from a sase fence to one launch"
accDescr: "The fence launches only when the task line has the agent tag. It is lifted out of the snapshot. One workflow is chosen. Research keeps its brief quoted inside the existing swarm expander. Plan and direct keep the task text quoted and then add the host work macro."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 28
    wrappingWidth: 230
---
flowchart TD
  Q1{{"`**#agent on the line?**`"}}
  DRAFT["`**Stored draft**<br/>highlighted, not launched`"]
  LIFT["`**Lift the fence**<br/>out of the snapshot`"]
  Q2{{"`**Which workflow?**`"}}
  RESEARCH["`**Research expander**<br/>brief stays quoted`"]
  PLAN["`**Plan launch**<br/>quoted task, then #plan`"]
  DIRECT["`**Direct launch**<br/>quoted task, work macro`"]
  Q1 -->|No| DRAFT
  Q1 -->|Yes| LIFT
  LIFT --> Q2
  Q2 -->|"`#research_swarm`"| RESEARCH
  Q2 -->|"`#plan`"| PLAN
  Q2 -->|directives only| DIRECT
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class Q1,Q2 decision
  class LIFT focus
  class LIFT proposed
  class DRAFT,RESEARCH,PLAN,DIRECT outcome
  class RESEARCH,PLAN,DIRECT proposed
```

</details>
