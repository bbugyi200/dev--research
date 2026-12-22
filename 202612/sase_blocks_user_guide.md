# SASE Blocks: A User's Guide

Bob · SASE · December 2026 · Public research edition

A **SASE block** is a reusable recipe for a Bob task. Use it to pick a project or
model, ask for a plan or send a question to several researchers. Add `#agent` to
the task line when you're ready to request a run.

[Recipes](#choose-a-recipe) · [Obsidian](#obsidian) · [Capture](#bob-capture) ·
[Launch flow](#when-does-it-run) · [Troubleshooting](#troubleshooting)

## Try it on one task

**1. Save a draft.** In a note called `inbox`, start with an open task like this one.
Replace `+demo` with an enabled project, or omit it to use the note's route.
Without `#agent`, saving the block creates no work item and launches nothing.

````markdown
- [ ] #task Investigate the cache regression ^cache-regress
	```sase
	+demo %m:@large
	#plan
	Compare the cold and warm paths before proposing a fix.
	```
	- [ ] Reproduce on a cold start
````

Indent both fence markers and the recipe **one tab** under the task. Keep one
block per task, after the Cancel Log and managed links and before requirements
(Bob's Zone 3). Fences under notes or requirements stay ordinary Markdown.
Bob also accepts tilde fences and a bullet before the opener. `bob task tidy`
normalizes the fence and preserves the recipe text.

**2. Preview the saved task.** You can check the destination and visibility before
adding the tag.

```bash
sase bob preview --task '[[inbox#^cache-regress]]'
```

Here, `demo` is private and allows planning.

```text
→ demo 🔒
  via sase_block from inbox
  sase block · plan · large · stores beads,agents,plans,primary · ✓ allowed
```

> [!TIP]
> The `sase block` row describes your recipe. The separate `#agent` row can say
> `medium` even when your recipe requests a `large` planning task.

**3. Arm the task.** If the preview looks right, add `#agent` before `^cache-regress`
on the task line. When dispatch claims it, Bob moves the task to In Progress,
replaces the tag with a 🤖 link and logs the pickup. The recipe stays intact.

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

Follow the 🤖 link to check progress. A claim can still be waiting for approval.

## Choose a recipe

For the default worker, add `#agent` and skip the block. To customize the run,
put one of these examples inside the `sase` fence.

| Goal | Recipe | Preview mode | Task size |
| --- | --- | --- | --- |
| Give one worker instructions | `Add a regression test first.` | `direct` | `medium` |
| Pick a model and effort | `%m:opus %e:high` | `direct` | `medium` |
| Plan before coding | `#plan` | `plan` | `large` |
| Compare approaches with multiple agents | `#research_swarm` | `research` | `medium` |
| Plan from the findings | `#research_swarm(plan=true)` | `research` | `large` |

Bob uses `medium` by default and `large` for planning. **Model choice is separate.**
Even `%m:@xlarge` alone leaves the task at `medium`. A planning swarm needs **both**
research and plan modes enabled.

### Give the swarm a question

Put optional instructions after `)::` to send them to the swarm ahead of the
quoted task brief. This example adds Gemini and Grok to the default researchers
and requests an infographic.

```text
#research_swarm(gemini=true, grok=true, image=true):: Compare the two caching designs.
```

To get an implementation plan after research, put `plan=true` in the call.

```text
#research_swarm(plan=true):: Find the cheapest safe migration path.
```

### Fine-tune a worker

| Write | Effect |
| --- | --- |
| `+demo` | Override the note's project. Put one override first. |
| `%m:@large` or `%m:opus` | Choose one model alias or model. Skip `%m` if a macro already chooses the model. |
| `%e:high` | Set reasoning effort for a model that supports it. |
| `%q:2` | Set a queue capacity budget of 2. Use `%q(2, p=1)` to set priority too. |
| ` ```sase @<machine> ` | Run on a configured machine by naming it on the opening fence. In Capture, write `%sase:<machine>`. A `%dispatch` line in the recipe is refused. |
| `{{ bead_id }}` | Insert the SASE work item ID, e.g. `demo-k3`, at launch. |

<details>
<summary>How SASE chooses a worker or swarm</summary>

| What's in the block | What starts |
| --- | --- |
| Instructions, directives or modifiers such as `#plan` | One worker named for the bead, using the project's default task macro. |
| An explicit worker such as `#bd/work_task:{{ bead_id }}` | That worker once. It must target this task. |
| One complete top-level swarm call | The macro defines the group. For `#research_swarm` on `demo-k3`, `research.demo-k3.final` leads and owns the bead. |

For a `large` or `xlarge` **single-worker** task, SASE adds `#plan` unless the recipe
already contains `#plan`, `#tale`, `#epic` or `#if_so_plan`. Swarms control their own
planning.

SASE checks the recipe again after filling in `{{ bead_id }}`. Templates can fill
a value inside a directive, but can't add or remove directives or rewrite a literal
one. The task title, requirements and notes stay quoted as data.

</details>

## Obsidian

### Edit or arm from the Task Card

With `agent_card.delegate: true`, put the cursor on **one open task without an
agent link**. In Vim normal mode, press `Space` → `d` to open **Delegate**.

| Key | Action |
| --- | --- |
| `e` with an empty filter | Edit or insert the block without changing tags. Works offline. |
| `1` **Do** | Arm the recipe as written, including any planning or research. |
| `2` **Plan** | Add or switch to `#plan` and arm. |
| `3` **Research** | Add or switch to `#research_swarm` and arm. |

Wait for a desktop preview and check the destination and visibility. All three
presets add `#agent` and remove legacy request tags. If switching would discard
arguments or text, compare **Before** and **After**. Press `Enter` to confirm or
`Esc` to go back.

**Disarm before dispatch** from the task line with `Space` → `g` (Tags) → `g`
(toggle `#agent`) → `Enter`. If shortcuts overlap, select the `#agent` row instead.
The recipe stays.

### Read and edit the recipe card

In Live Preview, click a character to edit there. Expand recipes longer than six
lines with the chevron. `↳ demo` means an inherited project and `+demo ↗` means an
override. An orange or red dot flags a warning or error. Hover over the underline
while editing to see the message and any **Quick fixes**.

> [!NOTE]
> **Public** warns of public output. **Launch gate** flags command substitution.
> Both badges need a preview matching the saved recipe. If the preview is stale or
> offline, missing badges tell you nothing about visibility or approval.

With desktop completion available, press `Ctrl+Space` or type `#`, `%`, `+` or `{`.
Use `↓`/`↑` or `Ctrl+N`/`Ctrl+P` to select, `Tab` or `Enter` to accept and `Esc`
to dismiss. With Bob Snippets, `Tab` expands a `sase` snippet when completion is
closed. Project snippets use the leading override or the task's cached project.

## Bob Capture

Type these in Capture or pass one quoted item to `bob capture`. To edit an
existing task, target one open `@route+id`. The edit keeps its lane.

| Goal | Capture text |
| --- | --- |
| Create a task with a draft | `@work^preview Fix preview %sase: #plan` |
| Replace the recipe | `@work+preview %sase: +demo #plan` |
| Replace and arm together | `@work+preview %o:agent %sase: +demo #plan` |
| Clear the recipe | `@work+preview %sase!` |

> [!IMPORTANT]
> Put `%o:agent` **before** `%sase:`. After one optional space the rest of the
> line belongs to the recipe, including trailing spaces. **Clearing a recipe leaves
> `#agent` in place.** Remove the tag first if you want to prevent dispatch.

For multiple lines, put a standalone `sase` fence below the item header instead of
using `%sase:`. To inspect the saved recipe, use an empty tail in a dry run.
Submitting that empty tail fails.

```bash
bob capture --dry-run -f json '@work+preview %sase:'
```

**Mac Capture.** Let `@work+preview` resolve, then press `⇧⌘E` to load the saved
recipe. After an empty `%sase:`, `Tab` loads it too. Use `⇧Return` in a nonempty
tail to convert it to a fence. Review the diff before submitting.

## When does it run?

Dispatch starts disabled. Once enabled, it checks every minute by default. It
must see the same request twice, at least 60 seconds apart. Edits restart that
wait. After dispatch reserves the recipe, even adding a space can
[put the run on hold](#held-as-changed).

![Dispatch checks an armed task, reserves the recipe and claims the task. Work can start automatically, through a launch gate or after individual confirmation.](sase_blocks_user_guide__lifecycle.png)

_Figure 1. In `gate` mode you choose Launch or Drop, sometimes for a batch. In
`approved` mode work can start automatically. A recipe with `$(...)` always gets
its own confirmation. [SVG](sase_blocks_user_guide__lifecycle.svg) · Mermaid CLI
12.0.0 · 815.1 × 1048 px · 80.1% fit._

<details>
<summary>Mermaid source</summary>

```mermaid
---
title: "When does a SASE recipe run?"
accTitle: "From draft to launch on a Bob task"
accDescr: "Add #agent to request dispatch. A failed check leaves a warning. SASE reserves the exact recipe before Bob replaces the tag with an agent link. A recipe change before launch holds the request. Command substitution always needs individual confirmation. Otherwise launch follows gate or approved mode."
config:
  flowchart:
    rankSpacing: 14
    nodeSpacing: 16
    wrappingWidth: 230
---
flowchart TD
  DRAFT["`**Draft recipe**<br/>No #agent, no launch`"]
  CHECK{{"`**Can dispatch proceed?**`"}}
  REFUSE["`**Refused**<br/>Check the task warning`"]
  RESERVE["`**Reserve the request**<br/>Keep this exact version`"]
  CLAIM["`**Claim the task**<br/>Agent link replaces #agent`"]
  HELD["`**Held as changed**<br/>Launch stops`"]
  GATE["`**Launch gate**<br/>Choose Launch or Drop`"]
  CONFIRM["`**Individual gate**<br/>Review the command`"]
  RUN["`**Start work**<br/>One worker or a swarm`"]
  DRAFT -->|"Add #agent"| CHECK
  CHECK -->|"No"| REFUSE
  CHECK ==>|"Yes"| RESERVE
  RESERVE --> CLAIM
  RESERVE -.->|"Recipe edited<br/>before launch"| HELD
  CLAIM -->|"Gate mode<br/>without $(...)"| GATE
  CLAIM -->|"Approved mode<br/>without $(...)"| RUN
  CLAIM -->|"$(...) in<br/>either mode"| CONFIRM
  GATE -->|"Launch"| RUN
  CONFIRM -->|"Launch"| RUN
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class DRAFT,RESERVE,CLAIM,RUN focus
  class CHECK,GATE,CONFIRM decision
  class REFUSE,HELD risk
```

</details>

> [!CAUTION]
> `$(...)` can run a shell command. At the individual gate, read the raw recipe
> and check the destination before choosing **Launch**.

## Troubleshooting

**Nothing happening?** Run `sase bob doctor` and check the
[dispatch settings](https://github.com/bobs-org/bob-sase/blob/main/docs/dispatch.md#config).
Check that the job and intake are enabled, the project is in `dispatch_ok` and
Bob's writer is configured. If the tag was there when dispatch first started,
remove it for one full check, then add it again.

**Refused?** Look for `⚠️ AGENT:` under the task. Add `-f json` to the preview
command for a code. To see all refusals on tagged tasks, run
`sase bob scan --dry-run -f json`.

| Code | What to do |
| --- | --- |
| `duplicate_sase_block` | Merge the two direct fences into one. |
| `unclosed_sase_block` | Close with the same marker, at least as long, in the opening marker's column. |
| `ambiguous_sase_block_indent` | Indent the entire block one level under the task. |
| `unresolved_project_override`, `sase_block_unknown_project` | Use an enabled project or remove the override to inherit the note's route. |
| `multiple_projects_in_sase_block`, `multiple_leading_overrides`, `misplaced_project_override` | Keep one `+project` at the start. |
| `later_epic` | Check that the requested mode is enabled. A planning swarm needs both modes. |
| `private_source` | Choose a project where **all** outputs are private, or remove the tag. |
| `user_identity_directive`, `sase_block_forbidden_directive` | Remove `%id`, `%clan` and `%repeat`. SASE names the agents. |
| `raw_segment_separator`, `raw_fan_out` | Remove top-level `---` and alternations like `%{a \| b}`. |
| `competing_workers`, `sase_block_competing_workers`, `sase_block_multiple_swarms` | Keep one worker or one swarm. |
| `planner_with_dispatch_macro`, `sase_block_invalid_composition` | Remove any separate planner or worker from a swarm recipe. To plan, use `#research_swarm(plan=true)`. |
| `sase_block_unresolved_controls` | Use literal values for launch settings, such as `plan=true`. |
| `retired_agent_tag` | Replace `#agent_plan` or `#agent_research` with `#agent` and put `#plan` or `#research_swarm` in the block. Neither old tag runs, with or without a block. |

`sase_block_analyzer_unavailable` means dispatch is waiting for a compatible SASE
installation. Upgrade SASE and check `sase bob doctor`. This can happen without a
warning on the task.

### Held as changed

Adding, removing or editing a recipe between reservation and launch can trigger
this hold. Adding `#agent` again while the request is live won't start another.

To run the edited recipe **after a claim**, keep the 🤖 link.

1. Choose **Drop** on the held agent's card (requires `agent_card.actions: true`).
2. Wait for dispatch to process the drop.
3. Preview the saved recipe and add `#agent` again on the task line.

**Request changes** (redo) is available only for `review`, `review_thin`, `failed`
or `declined` runs. Each new redo uses the recipe saved when SASE reserves it.

## Rollout on 2026-12-22

| Surface | Status |
| --- | --- |
| Bob CLI, SASE, research swarm and dispatch | ✅ Landed. Recipe capture needs grammar 52 or later. Dispatch needs Bob requests schema 3. |
| Obsidian | ✅ Recipe cards, Delegate, the `#agent` indicator and snippets deployed. |
| Bob Mac Capture | ✅ Editing, `⇧⌘E` from a bare target and diff preview landed. Install a build that includes them. |
| Old tags | ✅ Retired. Capture and dispatch refuse `#agent_plan` and `#agent_research` and name the replacement recipe. |

## Sources

- **Bob CLI** · [Glossary](https://github.com/bobs-org/bob-cli/blob/12682e39a40b907fd6a17181406385dbde64318b/docs/reference/glossary.md#L1755) ·
  [Task layout](https://github.com/bobs-org/bob-cli/blob/12682e39a40b907fd6a17181406385dbde64318b/docs/task-anatomy.md#zones-and-note-homes) ·
  [Capture](https://github.com/bobs-org/bob-cli/blob/12682e39a40b907fd6a17181406385dbde64318b/docs/capture.md#L1211) ·
  [Requests](https://github.com/bobs-org/bob-cli/blob/12682e39a40b907fd6a17181406385dbde64318b/docs/agents.md#L445) ·
  [Drop and redo](https://github.com/bobs-org/bob-cli/blob/12682e39a40b907fd6a17181406385dbde64318b/docs/agents.md#L384)
- **SASE** · [Task launches](https://github.com/sase-org/sase/blob/ff4ca2e262da8603fb1d517b008c7b9d28da9830/docs/reference/work-units/bead-work.md#task-launches) ·
  [Directives](https://github.com/sase-org/sase/blob/ff4ca2e262da8603fb1d517b008c7b9d28da9830/docs/reference/macros/directives.md) ·
  [Remote dispatch](https://github.com/sase-org/sase/blob/ff4ca2e262da8603fb1d517b008c7b9d28da9830/docs/reference/macros/directive-syntax.md#remote-dispatch) ·
  [Templates](https://github.com/sase-org/sase/blob/ff4ca2e262da8603fb1d517b008c7b9d28da9830/docs/reference/macros/templating.md) ·
  [Task dispatch](https://github.com/sase-org/sase/blob/ff4ca2e262da8603fb1d517b008c7b9d28da9830/docs/reference/macros/fields.md#task-dispatch-field) ·
  [Worker compiler](https://github.com/sase-org/sase/blob/ff4ca2e262da8603fb1d517b008c7b9d28da9830/src/sase/bead/work_sase_block.py) ·
  [Swarm compiler](https://github.com/sase-org/sase/blob/ff4ca2e262da8603fb1d517b008c7b9d28da9830/src/sase/bead/work_sase_swarm.py)
- **Research** · [Swarm options and defaults](https://github.com/sase-org/sase-research-artifacts/blob/6d1b34cef48a53d95a0b25e1ee0e8e187fa92a0f/src/sase_research_artifacts/xprompts/research_swarm.md)
- **sase-bob** · [Block checks](https://github.com/bobs-org/bob-sase/blob/490f3ba8d5c2a87dab4e6216b08cad7bcd2ec6bb/docs/dispatch.md#sase_block-dispatch) ·
  [Preview and refusals](https://github.com/bobs-org/bob-sase/blob/490f3ba8d5c2a87dab4e6216b08cad7bcd2ec6bb/docs/commands.md#refusals) ·
  [Card actions](https://github.com/bobs-org/bob-sase/blob/490f3ba8d5c2a87dab4e6216b08cad7bcd2ec6bb/docs/dispatch.md#card-reactions) ·
  [Retired tags and requests schema](https://github.com/bobs-org/sase-bob/blob/82414522a83cd3dde803c149efb0446ee3281477/docs/dispatch.md#sase_block-dispatch)
- **Obsidian** · [Bob SASE](https://github.com/bobs-org/bob-plugins/blob/b524bc36def6b0f678508be6ffafba87cb0315ec/docs/bob-sase.md) ·
  [Delegate](https://github.com/bobs-org/bob-plugins/blob/b524bc36def6b0f678508be6ffafba87cb0315ec/docs/task-card.md#delegate) ·
  [Snippets](https://github.com/bobs-org/bob-plugins/blob/b524bc36def6b0f678508be6ffafba87cb0315ec/docs/bob-snippets.md#task-recipes) ·
  [Agent card](https://github.com/bobs-org/bob-plugins/blob/b524bc36def6b0f678508be6ffafba87cb0315ec/docs/agent-chips.md)
- **Mac Capture** · [Recipes](https://github.com/bobs-org/bob-mac-capture/blob/28d9bff1317a8b09c9ed4a6133dc3bf806891dbd/docs/sase-recipes.md) ·
  [Keyboard shortcuts](https://github.com/bobs-org/bob-mac-capture/blob/28d9bff1317a8b09c9ed4a6133dc3bf806891dbd/docs/keyboard.md) ·
  [Loading a saved recipe](https://github.com/bobs-org/bob-mac-capture/blob/e706c6413f9e9c1cabb1fed6b949bbc435b8cce8/docs/sase-recipes.md)

[Design background](sase_macro_code_blocks/sase_macro_code_blocks.md)

## Change History

| Date | Author | Change |
| --- | --- | --- |
| 2026-12-21 | Claude (Opus 5.5) | First draft, based on the landed docs and code listed in Sources |
| 2026-12-21 | Codex (gpt-6.3-astra) | Reorganized the guide around a draft, preview and claim. Added navigation, clarified fence placement and showed which preview row gives the recipe’s size before arming. |
| 2026-12-21 | Codex (gpt-6.3-astra) | Paired recipes with modes and sizes, tested `::` framing and clarified model, queue, remote and automatic planning rules. Cut generated prompts to keep the focus on writing recipes. |
| 2026-12-21 | Codex (gpt-6.3-astra) | Corrected Delegate prerequisites and shortcuts, distinguished editing from arming, and clarified stale badges, completion, Capture clearing and Mac preload so edits have predictable results. |
| 2026-12-21 | Codex (gpt-6.3-astra) | Added dispatch timing and redrew the lifecycle to show reservation, automatic launch and individual confirmation. Updated Mermaid, PNG, SVG and caption measurements together. |
| 2026-12-21 | Codex (gpt-6.3-astra) | Matched fixes to preview codes, separated setup holds from refusals and corrected Drop, re-tag and redo advice because a held request is still live. Marked migration in progress and linked the reviewed revisions. |
| 2026-12-22 | Claude (Opus 5.6) | Marked the old tags retired, replaced their refusal code, corrected the Mac preload steps and updated the rollout table to the landed schema versions. Replaced `%dispatch` with the machine name on the fence. |
