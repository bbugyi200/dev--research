# Editing alternations and `---` steps in SASE blocks

> **Question.** What is the best way to give `%{ a | b }` and `---` excellent editing support inside SASE blocks, in Obsidian and in the capture panel?

[bob-plugins](https://github.com/bobs-org/bob-plugins) · [bob-mac-capture](https://github.com/bobs-org/bob-mac-capture) · [sase-core](https://github.com/sase-org/sase-core) · [sase](https://github.com/sase-org/sase) · checked 2027-01-01

## Short answer

Build it, but build most of it in `sase lsp`, not in the two editors. Both editors already talk to that server and already have a contract that says they never parse recipe syntax. One planner there serves Obsidian, the capture panel, the prompt composer and Neovim.

Matching the composer is too low a bar. It pads braces and pipes, but it offers no models inside `%m:%{opus | …}`, gives `---` no live help, and its pipe rule changes your text: `1,000` becomes `1, 000`. Fix those at the source, and don't copy them.

The most valuable parts, in order:

1. Typing help for `{`, `|` and `}`.
2. A model menu inside an alternation.
3. Errors for alternations that will fail or start an extra agent.
4. A visible step line for `---`, and an agent count on the Obsidian card.

## What happens today

I sent 43 recipes to the installed server (0.50.0) through the same `sase-block://…?bob_block=1` documents the editors use. I then ran the tricky ones through the real launch planner. Nothing was launched.

| You type | Today | Problem |
| --- | --- | --- |
| `%{` | Obsidian may add `}`. The capture panel adds nothing | No padding, and no help with `\|` or `}` in either editor |
| `%m:%{opus \| ▮}` | No rows. Ctrl+Space offers prose words or recent files | This is the form the composer's own Alt+F writes |
| `%m:%{opus \| sonnet}` | `%{opus` is one string color, `sonnet` has none | Directive arguments beat alternation colors (`ALTERNATION_PRIORITY`, `semantic_tokens.rs:59`) |
| Ctrl+Space in an empty branch | 206 recent files | Noise |
| `%` | Lists `%alt`, never `%{` | The form everyone uses can't be discovered |
| Any alternation, capture panel | Delimiters are plain gray | `SaseEditorPaint.swift` ignores the `alternation` and `separator` modifiers |
| `---` | No color, hover or message | Looks like stray text |
| `%{ foo`, `---`, `bar }` on three lines | Reported clean | The launcher splits at `---` first, then refuses the block with "This machine can't plan the block" |
| `%{ foo \|  }` | Reported clean | Starts a second agent with nothing in that branch, plus `land` |

Completion for `%m:`, `#` and `+` already works in a plain branch such as `%{ %m:opus | %m:h▮ }`.

The card in Obsidian also misses something it already has. `sase bob preview` returns a `swarm` object with the agent count, steps, waits, owner and any refusal. The plugin caches that whole reply for each block, and the card never reads `swarm`.

## Is this a good idea?

Yes, with a caution about size.

**For it.** Swarm blocks have been on by default for one day, and mistakes cost real agent runs. A stray `|` adds one. A missing `}` stops the task.

**Against a big build.** Of about 580 SASE blocks in the vault, one task recipe uses a hand-written alternation and none uses `---`. Macros such as `#m_opus_sonnet` already cover the common forks. A two-line snippet, `%{ $1 | $2 }$0` in the `sase` scope, would give tab stops in both editors for almost no work.

The snippet is the honest baseline. It can't offer models, leave the group on `}`, or catch a split alternation, so the feature still earns its place. But it is why I cut the scope below.

### Changes I would make to the request

| Change | Why |
| --- | --- |
| **Put the logic in sase-core**, not "in Obsidian and the capture panel" | The brace and pipe rules already exist twice, in Python and Lua. Doing it in the editors makes four copies |
| **Add correctness checks** | Good completion on a recipe that silently starts an extra agent is not excellent support |
| **Drop the composer's comma rule** | It turns `1,000` into `1, 000` and `%m(opus,small=haiku)` into `%m(opus, small=haiku)`. It also splits a `\|` inside double quotes |
| **Don't auto-insert anything for `---`** | The composer leaves typed `---` alone too. Three keys need no help; the meaning does |
| **Amend the completion contract** | Rule 9 says whitespace sends no request. A model menu after ` \| ` needs one narrow exception |
| **Leave the agent count out of the capture panel for now** | A count needs the real planner: about 1 second per plan, and 5 seconds for the one full preview I timed. Show it on the card after saving |
| **Only support `%{ }`** for typing help | `%(…)` and `%alt(…)` keep their colors and checks |

## The design

### Typing

The caret is `▮`. One undo takes back the added help and leaves the character you typed.

| Before | Key | After |
| --- | --- | --- |
| `%▮` | `{` | `%{ ▮ }` |
| `Which is %▮?` | `{` | `Which is %{ ▮ }?` |
| `%▮word` | `{` | as typed |
| `%{ %m:opus▮ }` | `\|` | `%{ %m:opus \| ▮ }` |
| `%{%m:opus▮}` | `\|` | `%{%m:opus \| ▮}` |
| `%{ pay 1,000▮ }` | `\|` | `%{ pay 1,000 \| ▮ }` |
| `%{ "x▮y" \| c }` | `\|` | as typed |
| `%{ a \| b▮ }` | `}` | `%{ a \| b }▮` |
| `%{ a \| %{ b \| c▮ } }` | `}` | `%{ a \| %{ b \| c }▮ }` |
| `{{ x▮ }}`, `` `%▮` ``, prose | any | as typed |

`}` is new. The composer only steps over a brace that touches the caret, so its own padding defeats it: `}` at `b▮ }` gives `b} }`.

I prototyped these rules on top of the shipped `alternation_scan` and ran 34 cases, including nesting, emoji, quotes, inline code and Jinja. The scanner needs no changes. One case needs an extra rule: stop at a `---` line, because the launcher does.

### Completion

Two keys should be enough to add a model:

```text
%{                 →  %{ ▮ }
%m:op  Tab         →  %{ %m:opus▮ }
|                  →  %{ %m:opus | ▮ }
                         ┌────────────────────────────────┐
                         │ sonnet      %m:          model │
                         │ haiku       %m:          model │
                         │ opus      ✓ in use       model │
                         └────────────────────────────────┘
s  Tab             →  %{ %m:opus | %m:sonnet▮ }
}                  →  %{ %m:opus | %m:sonnet }▮
```

Twelve keys write 24 characters.

- **Inside a directive's value.** `%m:%{▮}` and `%m:%{opus | ▮}` list models, and `%e:%{…}` lists efforts. Each branch is its own token.
- **After a branch that is only `%m:` or `%e:`.** The next branch offers the same directive's values and inserts the whole `%m:sonnet`. Models already used move to the end with a `✓`. They stay available, because two attempts on one model is a real use.
- **Anywhere else,** `{` and `|` open nothing. Prose alternations never pop a menu.
- **In the `%` menu,** add `%{ … }` with the words "one agent per branch". It inserts `%{ $1 | $2 }$0`.
- **In a step after `---`,** put `%wait` first in the `%` menu. Without it, the step starts at the same time as the one before.
- **Ctrl+Space in an empty branch or step** lists these rows before recent files.

### Color and the step line

Alternations use one look everywhere: bold purple `%{` and `}`, a lighter `|`, and branch names such as `sec=` in the property color. Alternation tokens must win inside directive values, and each branch value keeps its own color.

While you edit in Obsidian, `---` becomes a quiet rule with a label. The dashes stay as real, editable text:

```text
%{ %m:opus | %m:sonnet }
--- ───────────────────────────────── step 2 · waits
%wait
Pick the smaller diff that has a regression test.
```

`waits` appears when the step has a bare `%wait`. Use the word "step", which the preview and the guides already use. This is a standard LSP inlay hint, so the server writes the label.

The capture panel's text editor can't draw inline labels. There, dim the `---` and show the same label in the footer when the caret is on that line, where error text already goes.

### What will start

The card header gets a chip from the cached preview:

```text
< >  ↳ demo   3 agents
%{ %m:opus | %m:sonnet }
```

Hovering the chip lists the agents: `1 opus · sonnet`, then `2 land · waits for both · returns the task`. Nine or more reads `9 agents · asks first`. A refused block shows a red `Can't start` chip with the planner's message. Like the Public and Launch gate labels, the chip waits for a preview that matches the text.

**Only the planner may say "agents".** Live editor help says "2 branches" or "step 2". The editor can't see that SASE will add `land`, so a live "2 agents" would be wrong for the most common recipe.

### Messages

| Recipe | Level | Text |
| --- | --- | --- |
| An alternation with a `---` line inside | Error | `---` starts a new step, so it cuts this alternation in two. Close it with `}` first. |
| Blank branch beside a `\|` | Warning | This branch is empty, so one variant runs with nothing here. |
| No closing `}` | Error | Exists today. Add a quick fix that inserts `}` |

`%{ foo }` gets no warning. SASE documents it as a with/without split. Hover should say so: "2 variants: one with this text, one without it."

## Where the logic should live

| Option | For | Against |
| --- | --- | --- |
| **A. `sase lsp`** (recommended) | One planner and one scanner for every editor. Follows the existing contract. Old clients ignore it | Needs the server to be running |
| B. Copies in JavaScript and Swift | Instant, works offline | Four copies of a grammar that has already drifted once |
| C. Snippets only | Nearly free | No models, checks, `}` or step line |
| D. A form for picking models | No syntax to learn | A second way to write recipes. Could come later in the Task Card's Agent stage |

The usual objection to A is delay, so I measured it. With 150 requests on an 18-line recipe, sending the edit and getting an on-type reply took **1.7 ms at p50 and 2.2 ms at p95**. That is far below the gap between keys. If you do type ahead, the client drops the late edit and your text stays as typed.

If the server is off, starting or on mobile, you get plain characters. Padding is optional to SASE, so the recipe still works.

### Two details that will bite the implementer

**Caret placement.** LSP text edits carry no caret. Obsidian keeps the caret before text inserted at it, so returning `"  "` gives `%{▮  }`. Replace `{` with `{ ` and insert the second space as a separate edit, and the caret lands at `%{ ▮ }`. I checked this in CodeMirror for all three keys. The existing `(` edit relies on the same rule. Write it into the shared contract file so the Swift side follows it.

**Who typed the `}`?** Obsidian pairs braces and the capture panel doesn't. The server already tracks this for `(` (`recent_paren_insertion`). Extend it to `{`, or nested groups gain a stray brace.

## Build order

| # | Repository | Work |
| --- | --- | --- |
| 1 | sase-core, sase | Edit planner for `{`, `\|`, `}` and its binding. Advertise the new on-type triggers. Token priority, `---` token, two messages, quick fix. Switch the composer to the shared planner |
| 2 | sase-core | Model and effort rows inside alternations, the `%{ … }` row, `%wait` first, hovers, step labels |
| 3 | bob-plugins | Send on-type requests for every advertised trigger, not just `(`. Step line, labels, agent chip |
| 4 | bob-mac-capture | Add on-type formatting, which it lacks today. Alternation colors, footer label |
| 5 | bob-cli, docs | New decision record for the contract change, user docs, and Neovim's move to the server planner |

Phases 3 and 4 can run in parallel once 1 and 2 are released. The order is safe: today's plugin checks only for `(`, and a new client with an old server sees no new triggers.

**The contract change.** Add one rule: *a formatted `{` or `|` asks once.* When the server's edit lands, the client requests rows at the new caret with that character, even though the token is empty. It shows them only if some come back. Everything else in rule 9 stays. Both copies of `sase-completion-contract.json` change together and must stay byte-identical.

### Done means

- The typing table above is a shared fixture that runs in Rust, JavaScript and Swift.
- The composer passes the same cases, including `1,000` and the quoted pipe.
- Each edit undoes in one step. Paste, undo and input methods never trigger one.
- No client file contains a rule about `|`, `---` or `%{`.
- The capture panel reports its keystroke cost before and after, as its latency decision requires.
- For every recipe in "What happens today", the editor and the planner agree on whether it can start.

## Risks

- **The menu after `|` could surprise you.** While it is open, Return picks a row instead of sending the capture. It opens only after a branch that is purely `%m:` or `%e:`, and Escape closes it. If it annoys you, drop that rule and keep Ctrl+Space.
- **Color changes reach Neovim too**, which has its own alternation highlighter and a smoke test.
- **The card's count arrives late.** It follows the save by several seconds, as the other preview labels do.

## Limits of this research

- I read the Mac code but didn't build or run it. Phase 4's size is the least certain.
- The CodeMirror check used the plain packages, not Obsidian's own brace pairing.
- The 5-second preview is one run on a busy machine.
- I didn't try the snippet baseline.

## Recommended solution

Extend `sase lsp` with one alternation planner, and let Obsidian and the capture panel apply what it returns. Ship in this order: typing help with the two missing checks, then models inside alternations, then the step line and the agent chip.

Keep `---` simple: show what it means and insert nothing. Keep agent counts on the card, where the real planner supplies them. Leave out the live count in the capture panel, the model-picking form, and typing help for `%alt(…)` until someone misses them.

If you want less, phase 1 plus its client wiring is a good place to stop. It reaches composer parity, adds `}`, and stops the two mistakes that waste agents.

## Evidence

- Source read at bob-plugins `9e2d4476`, bob-mac-capture `1247101a`, sase-core `cab7ffb6`, sase `b941cbeb`, sase-bob `64cb95af`, bob-cli `d46e723f`.
- Composer rules: sase `src/sase/ace/tui/widgets/_alt_syntax_editing.py` and `_prompt_text_area_key_pairing.py`.
- Scanner and server: sase-core `editor/alternation.rs`, `sase_macro_lsp/src/semantic_tokens.rs`, `server/actions.rs`, `server/completion.rs`.
- Clients: bob-plugins `plugins/bob-sase/src/050-client.js`, `068-completion.js`, `069-card.js`; bob-mac-capture `SaseEditorPaint.swift`, `SaseLspStore.swift`.
- Step splitting: sase-core `agent_launch/fanout.rs`, `split_multi_prompt_segments`.
- bob-cli decisions: `recipe-completion-has-one-contract`, `mac-capture-is-a-thin-client`, `capture-keystrokes-have-latency-budgets`.
- Background: [How to use swarm blocks](../bob_swarm_blocks_how_to__final.md).
