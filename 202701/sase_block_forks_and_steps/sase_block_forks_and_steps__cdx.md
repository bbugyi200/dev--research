# Writing SASE swarms in Obsidian and Mac Capture

[sase-core](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/sase_block/scan.rs#L71-L106)
· 2027-01 · Public research edition

**Build this. Start by making it safe to complete a word in the middle of a recipe.** Using both
editor URI formats I could ask for `opus` in `%{%m:op|%m:sonnet}` and get an edit that deletes
the other choice. Extra suggestions would make that easier to do.

The feature should answer two questions at the point of writing. **What changes between runs?**
Put just those words between `%{` and `}`. **Does this new prompt need the earlier results?**
Give the writer an explicit choice when inserting `---`. Keep the recipe as ordinary, selectable
text in one editor. This covers live task-owned fences, Obsidian’s reading card and the Mac
capture panel. Leave examples under notes, historical runs and unrelated Markdown alone.

## The experience to aim for

Imagine asking two reviewers to explain different parts of a cache. In either surface, type `%{`
and accept **`%{ … | … }` Run both variants** with Tab. Type `caching`, Tab, `eviction`, Tab.
The caret lands after the closing brace. No example words get saved. You can also keep typing
after `%{` and write the entire thing by hand.

```text
Explain %{ caching | eviction }.
```

At the end of the line press Ctrl+Space. Two adjacent rows use the existing menu and its help
area.

| Row                     | Help under the selected row                                               |
| ----------------------- | ------------------------------------------------------------------------- |
| `---` New prompt        | Starts another prompt. It can run alongside the previous one.             |
| `---` Wait for previous | Adds `%wait`. This prompt waits for every variant of the previous prompt. |

Choose the second row, press Tab, then type the last sentence. One Undo immediately after the
insertion should take back the entire structural change.

```text
Explain %{ caching | eviction }.
---
%wait
Compare.
```

This tiny choice matters. I passed the examples below to SASE's
[read-only task planner](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/src/sase/bead/task_swarm_plan.py#L60-L86).
The examples all start with the same `Explain` line.

| What follows it                    | Agents planned | Who handles the return                                       |
| ---------------------------------- | -------------: | ------------------------------------------------------------ |
| Nothing                            |              3 | SASE adds a land agent waiting for the two reviewers         |
| `---` then `Compare.`              |              4 | The comparison has no wait. A land agent waits for all three |
| `---` then `%wait` then `Compare.` |              3 | The comparison waits for both reviewers and returns the task |

A display that draws an arrow from every prompt to the next would teach the wrong behavior. A
good editor makes the two choices equally easy and never adds `%wait` on the writer's behalf.
The
[owner and wait tests](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/tests/test_bead/test_task_swarm_plan.py#L74-L144)
cover forks, chains and loose ends.

## What I verified

I queried the installed `sase lsp` (server 0.50.0) over stdio using synthetic `sase` documents,
snippet support and both Bob URI forms, `sase-block://capture/0?bob_block=1` and
`sase-block://note#2?bob_block=1`. I sent full document changes, requested completion using the
last trigger in the current word, and inspected semantic tokens and diagnostics. For explicit
completion I used trigger kind 1.

The plan checks used SASE 0.20.0 and its installed Rust binding 0.49.0. The source links pin all
six repositories. I checked the server code against SASE’s
[pinned core revision](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/sase-core-revision.txt)
and the 0.50.0 tag. The relevant LSP code matched. These are protocol and planning results. I
did not launch agents, touch a vault, or exercise a running Obsidian or macOS UI.

### An edit can fit inside the recipe and still destroy it

`▮` marks the caret. The intervals below are zero-based, end-exclusive UTF-16 columns. The last
column shows the result of applying the returned primary edit. None had additional edits.

```text
Input                              Choice    Range     Result
%{%m:op▮|%m:sonnet}                opus      [5,18)    %{%m:opus
%{%m:opus|%m:so▮}                  sonnet    [13,16)   %{%m:opus|%m:sonnet
%{ %m:op▮ | %m:sonnet }            opus      [6,8)     %{ %m:opus | %m:sonnet }
%{x|%m:so▮}??                      sonnet    [7,12)    %{x|%m:sonnet
%{x|%{ %m:op▮|x}}                  opus      [10,16)   %{x|%{ %m:opus
```

Both URI shapes reproduced the first three cases. To replay the first, open the unmarked input
and ask for `textDocument/completion` at line 0, character 7 with
`{"triggerKind":2,"triggerCharacter":":"}`. The correct first range is `[5,7)`. A leading fox
emoji plus space moved the observed range to `[8,21)`, as expected for UTF-16, with the same
loss. In an unfinished `%{ %m:op▮|%m:sonnet`, the edit also consumed the second branch. Spacing
by hand is a temporary workaround, never a safe assumption about pasted recipes.

The reason is visible in Rust. The
[directive detector](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/directive/context.rs#L101-L125)
recognizes a directive after a compact pipe, but
[colon completion](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/directive/context.rs#L174-L216)
looks right until
[unquoted whitespace or the end of the line](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/directive/context.rs#L417-L434).
The
[Obsidian](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/src/067-contract.js#L60-L92)
and
[Capture](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/Sources/CaptureCore/SaseCompletion.swift#L38-L62)
clients validate the payload bounds, which are wider than the branch. Even the usual
[single-line range containing the caret](https://code.visualstudio.com/api/references/vscode-api#CompletionItem)
passes here.

### There is already a surprising amount to keep

| Surface              | Observed behavior and implication                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Composer             | [Brace pairing and pipe padding](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/src/sase/ace/tui/widgets/_alt_syntax_editing.py#L44-L84) make the syntax easy to type. [Jinja filters take priority](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/src/sase/ace/tui/widgets/_prompt_text_area_key_pairing.py#L138-L175). Loaded separators become panes, while [typing three dashes keeps the text in place](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/docs/reference/macros/multi-agent-prompts.md#L262-L275). |
| Language server      | `%alt` offered both a plain name and a [snippet called `%alt:...`](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/wire.rs#L781-L794) that inserts two fields with literal defaults A and B. A bare `%{` returned no rows and an unclosed diagnostic. A branch pipe returned no rows. [Those triggers currently serve Jinja](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_macro_lsp/src/server/completion.rs#L132-L160). The only advertised on-type formatting character was `(`.                 |
| Existing completions | `#pla` completed in a compact branch. `%wa` after a separator offered `%wait`. `%{a=%m:op▮ \| b=%m:sonnet}` returned no models. Neither did explicit completion at `%m:%{ op▮ \| sonnet }`. Both named branches and [whole-value alternations](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/docs/reference/macros/directive-composition.md#L213-L231) deserve first-class support.                                                                                                                                                                                                  |
| Paint                | Spaced model branches produced distinct brace, pipe and directive tokens. Compact `%{%m:opus\|%m:sonnet}` colored `opus\|%m:sonnet}` as one string. `---` had no token in either case. [Argument tokens currently outrank alternation punctuation](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_macro_lsp/src/semantic_tokens.rs#L50-L59).                                                                                                                                                                                                                         |
| Bob                  | [Bob already isolates and maps a fenced payload including `---`, CRLF, emoji, blank lines and another capture item](https://github.com/bobs-org/bob-cli/blob/d46e723f5d02c55edc5c99a0c7bf797fca794e79/src/native/capture_language/tests/sase_block.rs#L485-L562). [Completion changes hands at the payload](https://github.com/bobs-org/bob-cli/blob/d46e723f5d02c55edc5c99a0c7bf797fca794e79/docs/capture.md#L1402-L1409). This is evidence against adding SASE syntax to Bob's capture grammar.                                                                                                                     |

### A trap in drawing the separator

The
[block scanner](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/sase_block/scan.rs#L545-L562)
calls a
[predicate](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/project_tag/prompt_start.rs#L74-L92)
that requires column zero after dedenting, permits trailing spaces and tabs, and skips fences
and disabled regions. The task planner
[passes rendered text](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/src/sase/bead/task_swarm_plan.py#L332-L361)
through
[a different splitter](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/agent_launch/conditional.rs#L336-L381).
That splitter trims both ends, protects fences and
[can consume a leading frontmatter pair](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/agent_launch/fanout.rs#L298-L325).

I compared the analyzer with swarm support enabled against the task planner. `\n` represents a
newline. These are payloads after removing any host indentation.

| Payload                                                  | Analyzer step count | Task plan               |
| -------------------------------------------------------- | ------------------: | ----------------------- |
| `A\n---\nB`                                              |                   2 | 3 agents including land |
| `A\n ---\nB`                                             |                   1 | 3 agents including land |
| `A\n%macros_enabled:false\n---\n%macros_enabled:true\nB` |                   1 | 3 agents including land |
| `---\nname: draft\n---\nA`                               |                   2 | No swarm plan           |
| `A\n---\n---\nB`                                         |                   2 | 3 agents including land |
| `A\n---\n`                                               |                   1 | No swarm plan           |

The installed LSP also warned about duplicate models across a space-indented separator and
accepted the same two models across a flush-left separator. These results concern specific paths
and versions. They do not imply that every ambiguous block will launch. Earlier validation can
refuse one.

**Consequence for design.** Generate only a canonical, flush-left payload line. Use scanner
spans for authored marks. For disputed boundaries, withhold a confident divider and surface one
advisory such as “This line may split the prompt. Put --- at the start of the recipe line to
split, or fence it as code to quote it.” Cover the discrepancies with shared fixtures before
expanding recognition. Preserve existing dispatch behavior. A semantic change to disabled
regions or frontmatter needs its own compatibility decision.

## How I would build it

### 1. Share branch boundaries across completion and color

Start in `sase-core`.
[Block analysis already does most of this](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/sase_block/scan.rs#L159-L194).
It finds branch starts after `|` and `name=` and clips the parser's view at the smallest
enclosing branch end. Extract that knowledge for other editor consumers. Keep the full document
for project, literal, Jinja, segment and catalog context.

- Derive the active value from
  [the shared alternation scan](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/alternation.rs#L68-L124)
  and
  [branch values](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/alternation.rs#L130-L210).
  Also retain untrimmed bounds to handle the empty field under a caret. Recognize nested groups,
  multiline groups, named values, mid-word groups, and adjacent closers. Use the existing
  top-level splitter for quotes, backticks, brackets and `[[…]]`. A raw search for the nearest
  pipe breaks these.
- For a missing close, the published scan deliberately lacks separators. Make a
  **completion-only** view of the unfinished contents using the same splitter, bounded by the
  current editable line and known enclosing limits. Keep the unclosed diagnostic. When ownership
  is uncertain, decline a destructive edit. Do not let an opener from another line capture a
  later table.
- Classify the token within that value. For `%m:%{…}` and `%effort:%{…}` inherit the outer
  directive's value catalog when the entire value is the group. Ctrl+Space should work even
  after a space. Typing letters there cannot always auto-open under the current word-trigger
  contract. Preserve that contract. Free prose in `%{…}` gets no model list.
- Replace the **whole current token**, including its own suffix when editing in the middle. Keep
  its siblings, padding, name, delimiter and following prose byte-for-byte. Check primary,
  resolved and additional edits as one operation. Reject a row if a required edit escapes the
  active value. Avoid adding a second spacer next to existing whitespace. For example, accepting
  `#plan` at `%{ #pla▮ | x }` currently gives two spaces before the pipe.
- Apply the same bounds to
  [argument and name extraction](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/argument_spans.rs#L527-L561).
  Split an enclosing value token around structural ranges. Raising punctuation priority alone
  can discard the entire underlying argument. Retain useful inner colors and the existing
  `%alt(...)` name. Serialize through the document's byte-to-UTF-16 conversion once.

The
[composer uses shared directive completion](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/src/sase/ace/tui/widgets/directive_completion.py#L1-L36),
so include its parity tests when changing common ranges. Keep recipe-specific menus scoped to
`bob_block=1`. Exercise
[both URI shapes and a plain document](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_macro_lsp/src/server/tests/recipe_completion.rs#L1-L23).

### 2. Make the two structures discoverable

**Alternation.** In the recipe menu give the existing snippet a syntax-shaped label,
`%{ … | … }`, detail “Run both variants”, and filter text starting with `%alt`. Keep the plain
directive available. Give the snippet a stable sort key so it is visible on the first page after
`%`. On a just-typed, unambiguous empty `%{`, return that one row before the server's current
silent-trigger exit, after Jinja has had first refusal. Use only the exact caret context. If the
menu is dismissed or has yet to appear, Tab and Return keep their host meanings. The client
sends the last trigger again as a word grows, so a request tagged `{` can arrive after `%{foo`.
Leave existing contents alone.

Use the standard
[numbered tab stops and final exit](https://code.visualstudio.com/docs/editing/userdefinedsnippets#_tabstops).
For the recipe version the template is `%{ $1 | $2 \}$0` before JSON escaping. The ellipses live
only in the label. If the host has paired `{}`, replace the verified empty pair exactly once.
Never borrow a containing close. If ambiguous, offer no rewrite. Match the literal typing path,
including keeping a typed `|` quiet outside Jinja. Typing into a field or accepting `%m:opus`
must leave the next field reachable.
[Capture already nests snippet sessions](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/Sources/CaptureCore/CaptureSnippetSession.swift#L377-L412).
[Obsidian clears older stops for a second multi-stop insertion](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/src/068-completion.js#L492-L506).
Preserve or stack the remaining outer stops for a contained edit, invalidate them when the caret
leaves, and test the exit after an inner snippet.

**Another prompt.** Use Ctrl+Space at a completed top-level line end or an empty line after
content, plus explicit completion on an otherwise bare `--` or `---` line. Place the rows above
generic fallback results at these positions. Preserve specific token completion when editing a
token. Suppress both structural rows inside an argument, branch, Jinja tag, literal body,
existing empty step or uncertain boundary. No global hyphen trigger. Typing dashes, pasting or
restoring a draft should never reformat it, submit it or create another editor.

| Cursor location                                    | New prompt inserts | Wait for previous inserts |
| -------------------------------------------------- | ------------------ | ------------------------- |
| End of a complete prose line                       | `\n---\n$0`        | `\n---\n%wait\n$0`        |
| Empty next line, or replace only its `--` or `---` | `---\n$0`          | `---\n%wait\n$0`          |

Use a single-line replacement range and a multiline snippet body. Preserve one logical newline
per break and the host's indentation. Give both rows distinct labels and identities and expose
their meaning in the accessible name. On a hand-typed separator, show the same help on hover in
Obsidian and at the caret in Capture's footer. An error at the caret has priority.

**One-line Capture needs a real design decision.** The default `%sa` path
[creates an indented recipe line](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/docs/sase-recipes.md#L12-L30).
[Generic multiline edits are correctly filtered from tails](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/Sources/CaptureCore/SaseCompletion.swift#L90-L105).
Simply adding the server rows would hide the feature on this common path.

I would allow exactly these two explicit actions to use
[Capture's existing promotion routine](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/Sources/CaptureCore/SasePreload.swift#L164-L211).
Tag the two fully specified server rows with a stable, versioned action identifier in
`CompletionItem.data`, separate from human text. In
[Obsidian's resolve check](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/src/067-contract.js#L43-L59),
distinguish complete tagged actions from deferred items. Let older clients retain their existing
behavior. In Capture, accept only a fresh, recognized action at the end of a nonempty, current
tail, with no extra edits, no command and a validated single final stop. Keep every generic
multiline guard.

Build the promoted fence and apply the server's addition to the in-memory payload, then commit
**one** editor splice and caret position. Preserve the inline or indented header, explicit or
stored machine, routing, `%o:agent` if present, subsequent notes, other items, line endings and
the closing fence. Refuse unsafe fence collisions or an unresolved stored machine. When
promotion cannot be proven safe, hide the rows and explain what has to settle before using
Shift-Return. The
[existing tests](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/Tests/CaptureCoreTests/SasePreloadTests.swift#L208-L233)
show that promoting at end of line leaves the caret at the end of the old text. Do not assume a
blank line already exists. Keep the manual Shift-Return path intact. In Obsidian use the
[existing prefix-aware edit mapper](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/src/067-edits.js#L38-L81).
Avoid triggering the Markdown list continuation handler on a separator.

### 3. Give the punctuation a quiet visual hierarchy

- Keep the actual characters and their hit targets. Use a common accent for the braces, a
  slightly heavier pipe, and the existing model and macro colors inside. Give the delimiters a
  subtle background with a clear edge when the caret touches one. Use only current semantic
  spans for that accent. Avoid a different hue per branch. A named branch still reads as a name.
- Emit a three-character `operator` token with `separator` alone for a confirmed prompt break.
  Existing pipes carry **both** `alternation` and `separator`. Exclude line endings, indentation
  and trailing padding. This reuses
  [the current legend](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_macro_lsp/src/semantic_tokens.rs#L155-L200).
  Draw a fine horizontal rule after the dashes where there is room. At narrow widths the three
  dashes and text help suffice. Keep it still, without shifting the baseline, reflowing the line
  or stealing selection.
- In Obsidian use the
  [common source and card token renderer](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/src/065-highlights.js#L15-L47)
  and
  [existing purple and weight treatments](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/styles.css#L32-L44).
  Keep folding, click-to-edit offsets and issue marks. In Capture
  [operators currently share secondary ink](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/Sources/BobMacCapture/SaseEditorPaint.swift#L17-L48).
  Resolve the modifiers before the generic color and paint the same distinction in the editor
  and saved preview. Retain diagnostic underlines. Pair visual cues with words for keyboard and
  screen-reader users, following
  [W3C guidance on color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html).
- Keep feedback specific. At a missing close, highlight the opener and say “Close this
  alternation with }.” For an isolated `%{extra}`, explain “Runs with and without this text.”
  That is
  [valid syntax](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/docs/reference/macros/directive-composition.md#L349-L363).
  During a fresh empty snippet use a field hint, never a new blocking error. With the server
  absent, retain ordinary editing and existing basic colors.

## Where I would adjust the request

**Aim for fewer mistakes than the composer.** Copy its ease of entry through a visible two-field
snippet. Keep ordinary punctuation edits literal. The
[composer normalizes commas throughout the current branch](https://github.com/sase-org/sase/blob/b941cbebc31944e84c723b38c4fea5968d6d1c87/src/sase/ace/tui/widgets/_alt_syntax_editing.py#L208-L216),
which could change data like `1,000`. Two new hand-written parsers would also have to
distinguish Jinja filters, quoted pipes and Markdown. A late formatting reply that moves the
caret during fast typing is worse than one explicit Tab. This deliberately trades automatic
pairing for explicit acceptance when writing by hand. I would defer automatic padding, pair
deletion and overtyping beyond what the host already does. If trials show that extra Tab costs
too much, measure a shared, synchronous edit planner first.

**Keep one text surface.** A stack of panes would compete with the note editor, the capture item
layout, selection and native undo. A snippets-only change would be cheap but leave the
destructive edits, swallowed colors and ambiguity around waits. A full preview on every key
would know more about execution but would put project and macro work in the typing loop.

**Show exact agent totals only for a matching plan.** The analyzer's
[fork count](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/editor/sase_block/model_facts.rs#L25-L44)
counts outer groups with separators. My `Review %{performance}.` example reported zero forks yet
planned three agents. Two ordinary groups can multiply, and repeated branch names can
[correlate choices](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_core/src/agent_launch/fanout.rs#L571-L617).
Even the
[language server's diagnostics](https://github.com/sase-org/sase-core/blob/cab7ffb6feb756b5e270add5bbcd49304f958cb1/crates/sase_macro_lsp/src/server/actions.rs#L197-L210)
have no macro bodies. Never calculate agents by counting punctuation.

A useful optional addition to the saved Obsidian card is “3 agents · SASE adds land”, backed by
[the existing `swarm` JSON](https://github.com/bobs-org/sase-bob/blob/64cb95af234cc36174e945f244191d99d3ed27be/src/bob_sase/commands.py#L1078-L1148).
Show a refusal or confirmation requirement first. Require a fresh matching owner, project and
[payload digest](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/src/060-documents.js#L84-L103)
and clear it on change.
[Capture's project lookup](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/Sources/CaptureCore/SaseProjectPreview.swift#L1-L44)
reads the saved target. Its result cannot certify a new draft. Leave totals out of live Capture.
Keep launch decisions with
[sase-bob](https://github.com/bobs-org/sase-bob/blob/64cb95af234cc36174e945f244191d99d3ed27be/src/bob_sase/sase_block.py#L602-L726).

## Delivery and proof

1. **Fix ranges first.** Ship core and the language server together, then update SASE’s core pin
   and run its directive parity cases. Keep documents outside Bob free of the extra rows.
   Advertise fixed edit support in server capabilities. With an older server, decline legacy
   edits that would consume a pipe or brace in the suffix after the caret, with an upgrade hint.
   Do not guess a shorter range locally.
2. **Ship the structural rows and paint to both clients.** In Obsidian edit
   [the source fragments](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/src/fragments.json)
   and regenerate the entry point. On Mac extend
   [completion item decoding](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/Sources/CaptureCore/SaseLspModels.swift#L192),
   payload mapping, acceptance and editor paint. Compare the
   [Obsidian cases](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/scripts/fixtures/sase-completion-contract.json)
   with the
   [Capture cases](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/Tests/Fixtures/sase-completion-contract.json)
   byte for byte. They matched in this investigation. Keep Bob’s grammar, vault writers,
   dispatch and the TUI keymap unchanged. Document the two gestures alongside each client’s
   completion keys.
3. **Test edits as final documents.** Replay the observed bad ranges on both URI forms. Assert
   exact text, caret, next field and Undo after acceptance. Cover compact, padded, named,
   nested, unclosed, quoted, Jinja, emoji and adjacent groups, `%m:%{…}`, literal code, disabled
   regions and ambiguous separators. Check both the foreground and held-token paint after
   changing a delimiter. Use a fixture in which `|` is real input and the caret marker is a
   separate offset.
4. **Prove host behavior.** Cover bullet and tab fences, long fences and inert nested notes,
   Live Preview reveal, Vim insert mode, one-line and preloaded Capture, machine retention, two
   items, CRLF, IME and paste. Race an edit against a route change, stale reply, restart and
   Escape. Keep
   [the 250 ms acceptance bound](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/src/067-contract.js#L1-L32).
   Return with no visible rows or an already-complete row has its host meaning, including
   Capture submission. A timed-out accept never submits. Test that `#` still waits and `%` opens
   immediately. A compact `%{x|#` is one non-whitespace word today and the probe returned a full
   catalog. Suppress the bare macro list there on the server using branch context until the next
   letter or Ctrl+Space.
5. **Measure both hot paths.** Extend the
   [Obsidian typing benchmark](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/scripts/test-bob-sase-performance.cjs)
   and
   [Mac recipe benchmark](https://github.com/bobs-org/bob-mac-capture/blob/1247101a307d5bd42b46a064118e203ddd44812c/Sources/capture-sase-lsp-bench/main.swift).
   Reuse the warm server. No new subprocess per key. Compare before and after on the reference
   Mac, respecting the existing p95 budgets of 50 ms for type/name menu, 16 ms for local picker
   filtering and 150 ms for settled preview, and the 20% regression limit. Run portable Swift
   checks and the macOS CI gate before and after landing. Check narrow, light, dark and
   high-contrast layouts. In a short usability trial ask writers to make two variants, add a
   reviewer that waits, and predict who returns the task without coaching.

## Recommended solution

**Build branch-safe completion in the shared Rust editor first. Then make `%{` plus Tab insert
two editable fields and let Ctrl+Space add either an independent prompt or a waiting one.**
Render real punctuation consistently in both hosts, promote a one-line Capture recipe atomically
and reserve agent counts for a verified preview. The release test is simple. A writer should be
able to change the first model in a dense pasted recipe, add a comparison that waits, and undo
either change without touching a sibling, the task header or another capture.

[Related study on swarm ownership](../../202612/swarm_blocks_one_owner/swarm_blocks_one_owner__final.md)
· [All topics](../../202612/public_repositories.md)
