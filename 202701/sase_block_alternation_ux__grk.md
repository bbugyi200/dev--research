# Writing alternations and steps in a SASE block

> **Question.** What is the best way to support `%{ foo | bar }` and `---` inside SASE blocks in Obsidian and the capture panel? Is the feature worth building, and what should change in the request?

[sase-org/sase](https://github.com/sase-org/sase) `b941cbebc3` · [sase-org/sase-core](https://github.com/sase-org/sase-core) `cab7ffb6fe` · [bobs-org/sase-bob](https://github.com/bobs-org/sase-bob) `64cb95af23` · [bobs-org/bob-cli](https://github.com/bobs-org/bob-cli) `d46e723f5d` · [bobs-org/bob-plugins](https://github.com/bobs-org/bob-plugins) `9e2d447606` · [bobs-org/bob-mac-capture](https://github.com/bobs-org/bob-mac-capture) `1247101a30` · checked 2027-01-01

## Answer

Build it. The launch path already fans a block out. Obsidian and the capture panel still treat the syntax as plain text, and one of them can hide a real step break behind YAML frontmatter rules.

The beautiful version is small. One Rust scan owns the keystrokes and the ink. Both editors paint what that scan returns and show one sentence from the swarm plan that `sase bob preview` and `sase bead work --dry-run` already print. They do not grow a second grammar, and they do not grow the prompt composer's pane stack.

Three changes, in this order:

1. **Keystrokes.** Typing `%{` inserts `%{  }` with the caret in the padding. Typing `|` inside that span inserts a padded ` | `. A **Next step** command inserts a real `---` line. In the capture panel, that command first lifts a one-line recipe into a child fence, because a separator is a whole line and a one-line recipe cannot hold one.
2. **Ink.** The braces are the accent, the pipe is the same accent and quieter, branch names stay mint, and a `---` line reads as a hairline. An unclosed `%{` keeps the accent and the wavy underline.
3. **One sentence.** After typing pauses, the card and the capture footer show the preview plan, including a land agent SASE will add. A one-line fork is the case that most needs the sentence: `%{%m:opus | %m:sonnet} Fix the login check` is three agents, and the editor must say so.

Leave the ten completion rules alone. Leave `%alt(...)` completable and do not design around it. Do not insert `%wait` or a land step for the author.

## What already works

Swarm syntax in a SASE block already launches. A block may contain several steps separated by a line of `---`, and a step may fan out with `%{ ... | ... }`. The macro language server analyzes those documents with swarms allowed, so the dashes and the braces are not errors. An unclosed `%{` still is.

The same server already emits semantic tokens for the braces, the top-level pipes, and the branch names. Both clients receive them. Completion inside a branch already follows the shared ten-rule contract: the server decides the rows, and each client only narrows by the letters the author has typed. `{` and `|` are completion triggers, and outside Jinja they stay silent, so a pipe does not open a menu.

`plan_task_swarm` is the single planner for preview and launch. `task_swarm_lines` in `src/sase/bead/task_swarm_types.py` already renders the table:

```text
sase block · swarm · 3 agents · ✓ allowed
  1  opus    saves a diff
     sonnet  saves a diff
  2  land ◆  waits for opus and sonnet, commits, returns the task
◆ added by SASE, because 2 agents finish last
```

The analysis wire also carries `step_count` and `fork_count`. Those counts stop before the land agent. They are the wrong number to show.

The prompt composer is the editing bar, and it is already specified. `plan_alt_brace_pair` and `plan_alt_separator` in `src/sase/ace/tui/widgets/_alt_syntax_editing.py` are pure in-memory scans. `{` after `%` expands to `{  }` when the next character is the end of the text, whitespace, one of `)]}>`, or one of `.,;:!?`. The caret lands after the first padding space. `|` inside the innermost open span normalizes comma spacing in the current branch and inserts ` | `, with the caret after the new space. An unclosed span never crosses a line. Literal zones are ignored. Paired deletion of an untouched pair lives next to those helpers. Typed `---` in the composer stays ordinary text while editing; a loaded prompt splits on it later. That split-into-panes behavior is the part this feature should not copy.

## Where the two editors are today

**Color collapses.** Obsidian's `.bob-sase-alternation` sets one purple and is declared after `.bob-sase-parameter` and `.bob-sase-operator`, so the braces, the pipes, and the branch names become the same ink. `.bob-sase-separator` only adds bold, which makes the pipe louder than the braces. An unclosed opener also receives `.bob-sase-unknown`, and muted gray wins. The capture panel colors by token type alone: both `%{` and `|` are `operator`, which is secondary gray, while a branch name is mint. The `alternation` and `separator` modifiers are ignored. `unknown` multiplies the color by 0.5, so the error brace fades instead of staying obvious. Neither local fallback recognizes `%{`, a top-level `|`, or a `---` line. Before the server answers, a separator line in the capture panel is green because the row color looks at the first character and `-` is not `#`, `%`, or `+`.

**Nothing pairs the braces.** On-type formatting today is the `(` argument shorthand. Obsidian forwards only `(`. The capture panel does not advertise `documentOnTypeFormatting`. Editor brace plugins do not own this shorthand, and they must not start owning it: if the server inserts `}` and the editor also pairs `{`, the author gets `%{  }}`.

**The block diagnostic is the poorer sentence.** The block path says `Unclosed alternation.` The prompt path says `unclosed %{ directive: missing closing '}'`.

**A leading `---` can be read as YAML.** `is_segment_separator` accepts a line that begins with `---` and then contains only spaces or tabs, outside a fence or a disabled region. A SASE block uses that test for every such line, including the first. `leading_triple_dash_is_a_segment_separator` records `"---\n+dev\n#plan"` as two segments and an empty first segment. `frontmatter_block_len` is a different test: the first line trims to `---`, a later line trims to `---`, and the bytes through that later line are excluded. Completion and Jinja use it for every document, including a `bob_block=1` virtual document. Diagnostics do not. So this block launches as three steps, while completion treats the middle step as frontmatter:

```sase
---
%m:opus Fix it
---
%wait
Review
```

The common shape, a directive on the first line and `---` later, is unaffected. The disagreement is still a correctness bug. Prompt files should keep today's frontmatter rule. Block documents should skip it.

**The card and the footer never say who will run.** Obsidian's badges are the project, the public mark, the command-substitution gate, and an error or warning. The capture panel asks preview about routing. Neither surface renders `task_swarm_lines`. Obsidian's preview follows the saved note, so an unsaved edit can briefly wear the previous route.

## The one-line trap

A separator is a whole line. `Fix it --- %wait` on one line is one agent. Alternation does not have this problem: `%sase: %{%m:opus | %m:sonnet} Fix it` is a real fork.

Capture has two recipe shapes. An inline tail is the remainder of one physical line after `%sase:`. A child fence holds many lines. "Make recipe line" only indents a child bullet into an inline tail. Nothing lifts a tail into a fence. Return on a capture line still means submit. A step break must not steal that key.

In Obsidian the recipe is already a fence, so a line of `---` is already a step. The trap is capture-only.

## Is this a good idea?

Yes. The author can already launch a swarm from a block and cannot see it, pair it, or trust a leading `---`. Closing that gap is the feature. It is smaller than a new launch path.

A faithful port of the prompt composer would be the wrong reading of "as good as the composer." The composer's panes, parked stack, and stash exist because a prompt is a scratch buffer that splits at load. A SASE block is one opaque payload, one caret, and a thin client over bob. Panes would fight the fence and the capture grammar. A form with model dropdowns would fight them too: the text is what launch parses, and a parallel form can drift from it.

Counting agents in Swift or JavaScript would be the unreliable version of the sentence. The land agent is added because several agents finish last, and the analysis counts omit it. The editor that shows `2` for the one-line fork above is wrong at the moment the author most wants the number.

Teaching bob-cli to parse `%{` or `---` would throw away the opaque payload. The one structural rewrite below copies the recipe bytes through and does not interpret them.

## Adjustments to the request

These are changes to the request. Each one is load-bearing.

1. **"As good as the composer" means the pairing, the padding, the ink roles, and the launch sentence.** It does not mean panes, a stash, or a frontmatter panel. The composer leaves typed `---` literal during editing. A block editor should go further and paint a finished separator line in place, still as one document.
2. **Block documents skip prompt frontmatter.** A line the block scanner accepts as a separator is a step break there, including a leading one. Prompt files stay on the current rule.
3. **The block's unclosed diagnostic uses the prompt sentence:** `unclosed %{ directive: missing closing '}'`.
4. **In capture, a step is an explicit Next step command, not Return, and not a mid-line `---`.** The command rewrites an inline tail into a child fence and then inserts the separator line. Until that rewrite, the tail is one agent and must look like one agent. Return keeps its present meaning.
5. **The visible count is the preview plan, land agent included.** `step_count` and `fork_count` stay internal. The editors never insert a land step or `%wait`.
6. **Obsidian's swarm sentence follows the open fence.** The saved-note preview can keep the route badge until that refresh is widened. The sentence the author is reading has to match the text under the caret.
7. **`%alt(...)` stays completable.** Fork inserts `%{  |  }`. No new design spends itself on the long form.
8. **The ten completion rules stay frozen.** Fork and Next step are two explicit-completion rows the server adds inside a block. They get a new shared fixture. They do not appear on the `{` or `|` triggers, and clients do not grow new recipe parsing to produce them.
9. **An empty step is a hover, not a new error.** A leading `---` is legal today and produces an empty first segment. Say "Step 1 is empty" on hover. Do not refuse it in this work.

## Recommended design

One caret. The recipe text stays the source. Color explains the grammar. One sentence explains the launch. The sentence appears when preview reports a swarm, and a single agent stays quiet.

### Keystrokes

Put the composer's two planners in sase-core and call them from `textDocument/onTypeFormatting`. Lock the Rust cases to the Python ones: safe following characters, innermost span, no capture across a line, literal zones skipped, comma spacing normalized on `|`. The handlers do no I/O, start no preview, and touch no vault. They run only for a `bob_block=1` document. Prompt buffers keep the Python planners until a later unification; this task does not rewrite the composer.

The server returns the edit. The client applies it and suppresses its own brace pairing for that keystroke. When the server returns no edit, the character inserts as typed.

Paired delete is client memory of a server insertion. While the interior is still only the padding the server wrote, Backspace on the closer removes the inserted closer and the `{`, leaving `%`. Once the author has typed inside, Backspace deletes one character. A client that cannot remember the insertion skips paired delete. It must not delete a `}` the author typed.

**Fork**, on explicit completion, inserts `%{  |  }` with the caret in the first branch, under the same following-character rule as the brace pair. Typing `%` `{` remains the everyday path and does not open a menu.

**Next step**, on explicit completion, inserts a separator at the end of the caret's line, then puts the caret on the new line. It never slices a sentence. On an empty line, that line becomes `---`. Inside an Obsidian fence this is an LSP text edit. Inside a capture inline tail, bob performs one rewrite first:

```text
@life+task %sase: %{%m:opus | %m:sonnet} Fix the login check
```

becomes the item below, with the caret on the empty line after the separator. A tilde fence is the same child fence as a backtick fence:

```text
@life+task
~~~sase
%{%m:opus | %m:sonnet} Fix the login check
---

~~~
```

The payload bytes move unchanged. The tail and the fence never coexist. The rewrite is offered only by Next step. A `---` the author typed into the tail stays prose, and the row is not painted as a step.

Inside a fence, the third dash of a finished separator line needs no text edit. The token paint is the feedback. Trailing spaces are already legal on a separator; leading spaces are not, and the editor must not "fix" them into a step.

### Ink

Give `---` its own semantic-token modifier, `segment`, emitted only for separators the block scanner already records, and only in a `bob_block=1` document. Do not emit it for a `---` inside a nested fence, a disabled region, or a prompt file.

Paint modifiers, not just types:

| Role | Glyphs | Ink |
| --- | --- | --- |
| Frame | `%{` and `}` | Accent, medium weight |
| Branch break | top-level `\|` | Same accent at about 55% opacity, regular weight |
| Branch name | the scanner's name spans, including `=` | Mint or cyan, the parameter color |
| Step break | a separator line | Faint dashes, a one-pixel top border on the row, a muted gutter numeral |
| Unclosed frame | `%{` with no closer | Accent, plus the wavy error underline |

The gutter numeral is paint. It is not written into the recipe. Obsidian stops letting `.bob-sase-alternation` override parameter and operator, and stops bolding the pipe. The capture panel stops mapping every `operator` to gray and stops dimming an alternation opener because it is `unknown`. The diagnostic underline carries the error.

Before the server answers, a local fallback may mark a one-line `%{ ... }`, a top-level pipe in that span, and a separator line. It will be wrong on nested braces in quoted text. The server tokens replace it. The fallback exists so a `---` line does not flash green.

Hover, from the scan the server already has:

- On `%{`: this step forks, and the text after the group is shared.
- On `|`: this is a branch.
- On `---`: the next step starts when the block is sent, and it does not wait unless the step says `%wait`.
- On a separator whose previous segment is empty: that step is empty.
- On an unclosed `%{`: the diagnostic sentence.

### The one sentence

Ride the preview refresh both clients already run. Debounce it until typing pauses, the way the composer's agent-count border waits. While the refresh is in flight, hold the previous sentence. Never blank it, and never substitute `step_count` or `fork_count` for it.

When the plan is a swarm, show the header and the added-land line from `task_swarm_lines`, as two quiet lines under the Obsidian badges and in the capture footer:

```text
3 agents
◆ added by SASE, because 2 agents finish last
```

A disclosure on that sentence reveals the rest of the table: step, name, model, and who waits. The clients render those strings. They do not count, and they do not scrape the monospace art if the preview object grows a structured plan. Putting that plan on the preview payload is the sase-bob change. The displayed line must not require running a `$(...)` command; preview's existing gate still covers execution.

A one-agent block draws no sentence. A refusal uses the refusal line `task_swarm_lines` already returns.

Obsidian requests that plan for the fence text in the open editor. Capture already previews the live draft and only needs to show the new section.

For the one-line fork, the sentence is the whole feature the author feels:

```text
%{%m:opus | %m:sonnet} Fix the login check
```

Preview reports three agents and an added land agent. The footer says that. If the author wants a different shape, they write `%wait` themselves and the sentence changes when preview catches up.

### Who changes what

| Place | Change |
| --- | --- |
| sase-core language server | On-type edits for `{` and `\|`. `segment` tokens. Skip frontmatter when the document is a block. The prompt's unclosed sentence. Hover text from the scan. |
| sase and sase-bob | Serve the existing swarm plan on the preview the editors already poll, for the live fence text. |
| bob-plugins | Apply the edits, suppress the local pair, paint the roles, fallback ink, the two-line sentence, disclosure for the table. Build from `src/`. |
| bob-mac-capture | Advertise on-type formatting, paint modifiers, the same sentence. Meet the frozen keystroke budgets: the edit is in memory, and the sentence holds. |
| bob-cli | One rewrite, Next step only, that lifts an inline tail into a child fence and copies the bytes. |

Share the on-type edits, the token cases, and the two completion rows as fixtures both clients run, beside the existing completion-contract fixtures. A `bob_block=1` document that begins with `---` must complete directives in the following step, not YAML input types. A capture tail that contains the letters `---` must stay one step until Next step. Formatting stays an in-memory scan.

## What to leave alone

- Prompt panes, the parked stack, and the stash.
- A second recipe grammar in Swift or JavaScript.
- Bob parsing `%{` or `---` beyond the fence rewrite.
- Inserting `%wait`, a land step, or a model.
- A completion menu on `{` or `|`.
- The ten completion rules, and any redesign of `%alt(...)`.
- Launch behavior for an empty segment.
- Neovim. The same tokens would help it later; it is not this surface.
- Softening diagnostics that stay illegal inside a branch with swarms allowed, including setting the model twice and the directives the analyzer already rejects there. Hiding those from completion can be a follow-up.

## How to know it worked

Type `%` `{` in a block and see `%{  }` with the caret between the spaces. Type `|` and see ` | ` with the caret in the new branch. Backspace through untouched padding and the pair collapses to `%`. Type `a` immediately after `%{` and the brace does not pair. Put the same gestures in a fenced code span inside the block and nothing rewrites.

Write the one-line fork above. After a pause, both surfaces show three agents and the added-land line, and the recipe text is unchanged. Invoke Next step on a capture tail and get a child fence whose first line is the old tail. Press Return on a tail and the draft still submits. A line `Fix it --- %wait` stays one color and one step.

Open a block whose first line is `---` and whose third line is `---`. Complete `%m` on the middle line and get directive rows. The middle line is not frontmatter. A `---` inside a nested fence stays prose.

Unclose a `%{`. The brace stays accented, the underline is the error underline, and the message names the missing `}`.

## Figure for the lead

One picture, titled "Who decides the swarm." Four columns: the block scan (steps, forks, unclosed spans, separator lines), the on-type edit (pair, pad, next-step text), the preview plan (agents, including land), and the two painters (Obsidian card, capture footer) that only render. The caption answers who is allowed to count: preview counts, the editors paint.

## Docs handoff

This is a design for work that is not shipped. Leave the public READMEs and the highlighting pages as they are until the canonical edition of this report is published. When the work lands, the pages to update are the bob-sase highlighting notes, the capture recipe notes, and, only if the shared pairing rules change, the prompt-input reference. Those updates should link both ways with that edition. This draft does not.
