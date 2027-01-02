# Writing forks and steps in a SASE block

> **Research query:** What is the best way to add excellent support for `%{ foo | bar }` style alternations and `---` separators inside SASE blocks to Obsidian and the capture panel, so that the feature is intuitive, reliable and beautiful? The concern is the UX (auto-complete, for example), since alternations already work in SASE blocks, and the support should be as good as the prompt composer's or, preferably, better. Critique the plan in general (is it a good idea, or would you take a different approach?), clearly call out any justified adjustments to the requirements, and end with a recommended solution.

![Infographic titled "Forks and steps", labeled as a design proposal for SASE blocks: fix autocomplete first, and share the rules across both editors. The example is "Explain %{ caching | eviction }." Each branch runs one agent, and a line of three dashes starts a new step. Wait for both: with %wait, the recipe runs 3 agents, and the comparison runs after both explanations and returns the task. Start right away: without %wait, it runs 4 agents, the comparison starts immediately, and SASE adds a land agent to return the task. One language server, sase lsp, serves Obsidian and Bob's capture panel: protect the text by stopping edits at the branch edge, guide typing with paired braces, model suggestions and step labels, and trust the planner for agent totals on the saved Obsidian card.](sase_block_forks_and_steps_infographic.png)

## Bottom line

**Verdict: build it, and fix completion first.** Today, accepting a suggestion inside a compact fork [can delete the other choice](#what-goes-wrong-today). More menus would make that happen more often.

Put the logic in SASE's language server, `sase lsp`. Both editors already use it, so neither needs to learn the syntax. I'd size the work as **large**, in [five phases](#build-order). The first is useful alone and needs no change to either editor.

The [case for it](#the-case-for-and-against) is mainly safety and clarity, and I would [change parts of the request](#what-i-would-change-in-the-request). The [recommended solution](#recommended-solution) also says where to stop if you want less.

In this report, a **fork** is `%{ a | b }`, which runs one agent per branch. A **step** is the prompt after a `---` line.

## What goes wrong today

I ran these through the installed language server (0.50.0) and SASE's read-only planner. Nothing was launched. `▮` is the caret.

| You write | What happens |
| --- | --- |
| `%{%m:op▮\|%m:sonnet}`, accept `opus` | You get `%{%m:opus`. The second model and the brace are gone |
| `%{%m:opus \| %m:so▮}`, accept `sonnet` | The closing brace is deleted |
| `%m:%{opus \| ▮}`, Ctrl+Space | 206 recent files, and no models |
| `%m:%{opus \| } Fix it` | No warning. The planner assigns an agent to a model named `Fix` |
| `%{ foo`, `---`, `bar }` on three lines | No warning. The planner refuses with "This machine can't plan the block" |
| A block that starts with a `---` pair | No warning. The first step is read as frontmatter, so two steps plan as one agent |
| `---` with one space before it | The planner starts a new step. The editor still sees one step, and can report a false error |
| `%` at the start of a new step | `%wait` is row 52 of 59 |
| `%wait:▮` after a step named `%id:audit` | No rows, although `%wait:audit` works |
| `%rep▮` | Offers `%repeat`, then marks it as an error |

The first two come from [one function](https://github.com/sase-org/sase-core/blob/2391662c2037c168905972caab00dfdf5576c6f9/crates/sase_core/src/editor/directive/context.rs#L418) that looks for the end of a value at the next space and ignores `|` and `}`.

Two display gaps are just as simple. The capture panel [ignores the fork colors](https://github.com/bobs-org/bob-mac-capture/blob/53f4fabf0c392698fc2ed6c5539e1bdcc8516df7/Sources/BobMacCapture/SaseEditorPaint.swift#L18-L22) the server sends. The Obsidian card already [receives the agent plan](https://github.com/bobs-org/sase-bob/blob/64cb95af234cc36174e945f244191d99d3ed27be/src/bob_sase/commands.py#L1098) and never shows it.

## The case for and against

**Is this a good idea? Yes, but mainly for safety and clarity.** Small slips cost real runs. With the same first line, `Explain %{ caching | eviction }.`, the planner gives:

| Next lines | Agents | Who returns the task |
| --- | ---: | --- |
| None | 3 | A land agent, added by SASE |
| `---`, `Compare.` | **4** | A land agent. The comparison starts without waiting |
| `---`, `%wait`, `Compare.` | 3 | The comparison, after both explanations |

**The case against is usage.** Of about 600 existing blocks, 6 contain `%{` and none contains `---`. Multi-step blocks have only been allowed for a day, so this says little about future demand, but it argues for small phases. A plain text snippet would cover the typing for almost nothing. It would not fix [the deletions](#what-goes-wrong-today), offer models or explain a step.

## What I would change in the request

| Requested | Recommended | Why |
| --- | --- | --- |
| Support in Obsidian and the capture panel | **Build it in `sase lsp`**, with thin changes in each editor | Both editors follow [one completion contract](https://github.com/bobs-org/bob-cli/blob/d46e723f5d02c55edc5c99a0c7bf797fca794e79/sase/memory/decisions/recipe-completion-has-one-contract.md) that says they never parse recipe syntax |
| UX only, since forks already work | **Fix completion and add [three warnings](#new-messages) first** | Good menus on top of silent mistakes are not good support |
| Match the prompt composer | **Skip three of its behaviors** | It changes `1,000` to `1, 000`, splits a `\|` inside quotes, and shows steps as separate panes. Panes would break selection and undo in a note |
| `---` support | **[Name the choice](#steps): wait, or start right away** | This is the costly distinction, and three dashes don't show it |
| _Not mentioned_ | **Show agent totals only from the planner** | The editor can't see agents added by macros or by SASE |
| _Not mentioned_ | **[Amend one rule](#details-for-the-planner) of the completion contract** | A model menu has to open after ` \| `, where the rules currently forbid a request |
| `%{ … }` "style" alternations | **[Typing help](#typing) for `%{ }` only** | `%alt(…)` and `%(…)` keep their colors and checks |

## What it would feel like

![Mockup in two parts. Run two models: typing percent and brace gives a closed fork; %m:op and Tab gives opus; a pipe opens a menu of sonnet, haiku and opus marked in use; s, Tab and a closing brace finish the fork. Then add a step: Ctrl+Space at the end of a line offers a next step that waits, or one that starts right away.](sase_block_forks_and_steps__final-typing.png)

*The server closes the fork, offers the other models, and names the two kinds of step.*

![Mockup of three views. Obsidian while editing: the dashes continue as a thin rule labelled step 2, waits. Obsidian after saving: the card shows a 3 agents chip, and its details list opus, sonnet and an added land agent. Capture panel: with the caret on the dashes, the footer says step 2 has no %wait, so it starts right away.](sase_block_forks_and_steps__final-screens.png)

*Labels explain each step while you write. The agent count appears only once SASE has planned the saved recipe.*

## The design

### Typing

| Before | Key | After |
| --- | --- | --- |
| `%▮` | `{` | `%{ ▮ }` |
| `%▮word` | `{` | as typed |
| `%{ pay 1,000▮ }` | `\|` | `%{ pay 1,000 \| ▮ }` |
| `%{ "x▮y" \| c }` | `\|` | as typed |
| `%{ a \| b▮ }` | `}` | `%{ a \| b }▮` |
| `%m:opus▮` | `\|` | `%m:%{opus \| ▮}` |
| `{{ x▮ }}`, inline code, plain prose | any | as typed |

- **The last fork rule is my addition.** It turns an existing one-model recipe into a comparison with one key. The composer needs its separate Alt+F gesture for this. `%m:opus|…` has no useful meaning today, so the key is free.
- **Undo or Backspace right after the help removes only the help.** The capture panel's `%sa` shortcut [already works this way](https://github.com/bobs-org/bob-mac-capture/blob/53f4fabf0c392698fc2ed6c5539e1bdcc8516df7/docs/sase-recipes.md#L28).
- **Paste, undo and input methods never trigger it.** If you type ahead of the server, or it is off, your text stays exactly as typed.

### Menus

- **Models and effort levels open by themselves in two places:** inside `%m:%{…}` or `%e:%{…}`, and after `|` when every earlier branch is only `%m:…` or only `%e:…`. Values already used move last with a ✓, and can still be picked.
- **Nothing opens after prose.**
- **In the `%` menu,** `%{ … | … }` appears with "one agent per branch". In a later step, `%wait` comes first.
- **`%wait:` lists the `%id:` names of earlier steps.**
- **Directives that blocks refuse are hidden:** `%repeat`, `%dispatch`, `%clan` and `%proc`.

### Steps

- **Ctrl+Space at the end of a line, or on an empty one,** offers the two kinds of step. Typing `---` by hand always works and never opens a menu.
- **Ctrl+G then `-`** adds a plain `---`, as in the composer. The key is free in the capture panel, and Obsidian already has an optional [Ctrl+G leader](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-snippets/src/090-settings.js#L225) to extend.
- **A one-line capture recipe can't hold a step,** so either action first turns it into a block, in one undo step. The app already has [that conversion](https://github.com/bobs-org/bob-mac-capture/blob/53f4fabf0c392698fc2ed6c5539e1bdcc8516df7/Sources/CaptureCore/SasePreload.swift#L170).

### Color and labels

- **Forks look the same everywhere they appear:** bold braces, a lighter `|`, and normal colors inside each branch. An unclosed `%{` stays vivid and underlined instead of fading.
- **The fork color differs by app.** Obsidian uses purple. The capture panel already uses purple for `%m`, so use pink there.
- **The step label comes from the server.** It says "waits" only when it can see a `%wait`. If the step calls a macro, which could hide one, it says just "step 2".
- **The card's chip reads `3 agents`.** Its details list who runs, who waits and who returns the task. A refused recipe shows a red `Can't start` chip with the reason. It appears only when the plan [matches the current text](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/src/060-documents.js#L99).

### New messages

| New message | Level |
| --- | --- |
| `---` starts a new step, so it cuts this fork in two. Close it with `}` first. | Error |
| This `---` pair is read as frontmatter, so your first step won't run. Delete the first `---`. | Error |
| This branch is empty. | Warning, held back while the caret is in the branch |

`%{ foo }` gets no warning. It is a documented way to run once with the text and once without.

## Build order

| Phase | Where | Work | Done when |
| --- | --- | --- | --- |
| **1. Safe edits** | sase-core, then SASE's pinned version | Stop edits at the branch edge. Complete values in `%m:%{…}`, named branches and `=` shortcuts. Add the [messages](#new-messages). Make the editor's step lines match the planner's. Hide refused directives | Every row of "[What goes wrong today](#what-goes-wrong-today)" that concerns an edit or a message has a passing test |
| **2. Typing and menus** | sase-core | Edits for `{`, `\|` and `}`. Menu rows, `%wait` order and names, colors, hovers, step labels | The [typing table](#typing) is a shared test file |
| **3. Obsidian** | bob-plugins | Apply the new edits, the one-time menu request, step line, Ctrl+G `-`, agent chip | Same test file passes, with one undo per edit |
| **4. Capture panel** | bob-mac-capture | Add server edits while typing, which it lacks. Colors, footer label, both step actions | Same test file passes. Typing cost is measured on the Mac before and after |
| **5. One set of rules** | sase, bob-cli, docs | Move the composer to the shared rules. Record the contract change. Update the guides | `1,000` survives in the composer too |

Phases 3 and 4 can run in parallel. Mixed versions are safe: today's Obsidian plugin reacts only to `(`, and an older server never advertises the new keys.

### Details for the planner

- **Contract change, in one sentence:** when a server edit for a typed `{` or `|` lands, the editor asks once at the new caret with that character, and shows rows only if some come back. Obsidian [already asks again](https://github.com/bobs-org/bob-plugins/blob/9e2d44760678d853fde5a8d76e2e848a52f0bccf/plugins/bob-sase/src/068-completion.js#L353) after its `(` edit. This needs a new decision record, and both copies of the contract's test file must stay identical.
- **Caret position:** server edits carry no caret. Replace `{` with `{ ` and insert the closing ` }` as a separate edit, so the caret lands between them. One draft checked this in CodeMirror.
- **Brace pairing:** Obsidian adds its own `}` and the capture panel doesn't. The server already tracks this for `(`. Extend that to `{`.
- **Step lines:** a fork never extends past a `---`. Change the editor to match the planner, not the reverse, so no existing prompt changes meaning.
- **Step color:** send `---` as the existing `operator` type with only the `separator` modifier. Fork pipes carry two modifiers, so no new token type is needed.

## Where the drafts disagreed

The four drafts are listed under [Sources](#sources).

| Question | Decision | Evidence |
| --- | --- | --- |
| Is completion inside a fork safe? | **No**, in compact forks | Two drafts reported deletions, one called it working. I reproduced them |
| Typing rules in the server, or copied into each editor? | **Server** | Today's `(` edit took 2.8 ms at the median and 3.5 ms at p95, far less than the gap between keys. Copies would also break the contract |
| Show a live agent count? | **No** | One plan took 0.5–2 seconds, and a count from punctuation is wrong |
| Does a leading `---` start a step? | **No** | One draft said it launches three steps. The planner returns one agent |
| Does bob-cli need to convert one-line recipes? | **No** | The capture app already does it |
| Add the composer's "add model" key? | **No** | Option-Return, the proposed key, is already a newline in the capture panel. `\|` after a model covers the need |

## Open questions

| Question | Default |
| --- | --- |
| Should `\|` after `%m:opus` start a fork? | Yes. It is one rule, and easy to drop |
| Should the model menu open by itself after `\|`? | Yes. While it is open, Return picks a row instead of sending the capture, and Escape closes it. If that annoys you, keep Ctrl+Space only |
| Which kind of step is listed first? | The one that waits |
| Should Ctrl+G `-` add `%wait`? | No. It matches the composer, and the label shows the result |
| Ship phase 1 before the rest? | Yes |
| Color forks when the server is unavailable, such as on mobile? | Not now |

## Limits

- The mockups are drawings. I didn't run Obsidian or the Mac app, and I didn't build a prototype.
- The speed test ran on a busy Linux machine, not the Mac. Phase 4 must measure it there.
- The [typing rules](#typing), except `|` after a model, come from a draft whose author tested them in a prototype. I didn't rerun it.
- The capture panel work is the least certain in size.

## Recommended solution

**Build it in `sase lsp`, in [the order above](#build-order).** Ship phase 1 right away, because it stops completion from deleting text and flags recipes that would fail or misfire. Then add the typing help and menus once, and let both editors apply what the server returns.

Keep one plain text surface, name the choice between waiting and starting right away, and let only the planner count agents.

If you want less, stop after phase 2 plus the edit and menu wiring in each editor. That already beats the composer for typing. You would give up the step line, the footer label and the agent chip.

## Sources

**Question answered:** What is the best way to support `%{ a | b }` and `---` inside SASE blocks, in Obsidian and in Bob's capture panel? Is it worth doing?

**Drafts:** [cdx](sase_block_forks_and_steps__cdx.md) · [cld](sase_block_forks_and_steps__cld.md) · [grk](sase_block_forks_and_steps__grk.md) · [gem](sase_block_forks_and_steps__gem.md)

**Related:** [How any swarm ends with one owner](../../202612/swarm_blocks_one_owner/swarm_blocks_one_owner__final.md) · [How to use swarm blocks](../bob_swarm_blocks_how_to__final.md) · [All topics](../../202612/public_repositories.md)

[sase-core](https://github.com/sase-org/sase-core/blob/2391662c2037c168905972caab00dfdf5576c6f9/crates/sase_core/src/editor/directive/context.rs#L418) · 2027-01 · Public research edition
