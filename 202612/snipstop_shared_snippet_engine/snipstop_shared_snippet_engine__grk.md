# Share one snippet language across SASE and capture

**Question.** What should the `^snippy` task build, and which of its requirements should change before implementation starts?

**Answer.** Build a small embedded snippet engine and a command-line tool named `snippy`, in a public `bbugyi200/snippy` repository. Move the user trigger map out of SASE configuration and into one snippy file. Keep SASE's prompt composer and the Mac capture panel as two hosts of that engine. Leave macro-derived snippets, project lookup, the prompt panels, and editor completion inside SASE.

This is a good idea. The live catalog is already a personal writing language used to brief agents. Capture is the other editor where those briefs are written. A second copy of the catalog would drift, and teaching the capture app to shell out to SASE would tie a notes panel to an agent runner for a text transform. The engine is already isolated behind a Rust boundary, which is the right seam to cut.

The idea goes bad if snippy becomes a system-wide text expander, a Swift rewrite of tabstops, or a subprocess on the capture typing path. Those three choices fight the catalog, the capture grammar, and the capture latency budget.

![Who owns a snippet after the split?](snippy_shared_snippet_engine__grk.owners.png)

*Figure 1. Follow the thick arrow from the user file into the engine, then out to each Tab. The dotted arrow is SASE's optional macro overlay. Solid arrows into a Tab are combined: the engine's text, that host's project value, and, for capture, the prose-marker step. (Mermaid CLI 12.0.0; 586 × 1087 px, fit 82%.)*

## What the snippets are

SASE prompt snippets are Tab expansions in the prompt composer. A trigger is the alphanumeric or underscore word before the caret. The template may contain `$1`, `$2`, … and a final `$0`. Tab inside a template walks those stops, and Shift-Tab walks back. A trigger typed at a stop expands and nests, instead of advancing. Continuation lines inherit the indent of the trigger line. After the user map is merged with macro-derived snippets, a template may splice another trigger with `#[trigger]`, `#[trigger(value)]`, or `#[trigger:value]`. Each explicit trigger also grows a runtime-only initial-capital alias. `#{project}` is filled when the snippet expands, from the prompt's project, and an unknown `#{name}` is left untouched.

That contract is documented in [Snippets](https://github.com/sase-org/sase/blob/master/docs/reference/tui/snippets.md), [Macro fields](https://github.com/sase-org/sase/blob/master/docs/reference/macros/fields.md), and [`sase snippet`](https://github.com/sase-org/sase/blob/master/docs/reference/cli/snippet.md). The session math already lives behind `apply_snippet_session_event`. Composition, alias generation, and cycle detection already live behind `compose_snippet_catalog`. Python treats both as a typed facade over Rust (`src/sase/core/snippet_session_facade.py`, `src/sase/snippet/catalog.py`).

The user map itself is `ace.snippets` in `sase.yml`, or the file named by `ace.snippet_config_path`. `sase snippet add` and `delete` write only that user layer. Macro-derived entries are visible and are edited in the macro source. A macro opts in with `snippet: true` or `snippet: "<trigger>"`. Its `{{ input }}` placeholders become tabstops. User entries win on a name collision.

The composed catalog in use is a personal abbreviation layer for agent briefs, with a few macro-derived entries on top. The mechanisms that matter for the split, all of which the public contract already has, show up in that catalog:

- Ordinary prose templates, including multi-line ones.
- `#{project}` and `#[trigger]` composition.
- Templates whose expansion is SASE prompt syntax, including `%id` / `%i`, `%queue` / `%q`, `%wait` / `%w`, and research-swarm markers.
- One-letter triggers, and clusters of triggers that share a stem.
- A handful of macro-derived triggers whose source is a macro file, not `ace.snippets`.

Capture does not have this language. Its Tab key already has a job: while a type-expansion lead is untouched, Tab keeps that lead; otherwise Tab turns `--` into an em dash, indents a continuation bullet, or moves focus. That order is in the [Mac capture keyboard reference](https://github.com/bobs-org/bob-mac-capture/blob/master/docs/keyboard.md). Type expansion is capture grammar for configured task types. It is a different feature from these prose snippets.

## Critique of the plan

The task asks for four things: a general-purpose tool factored out of SASE snippets, the same snippets in the Mac capture app, a snippy-specific config file, and a standalone `snippy` command that can manage, view, and expand them, with strong docs, CI, and releases, probably in `bbugyi200/snippy`.

The direction is right. The catalog is the asset. The prompt panels, the language-server completion, the chezmoi save flow, and the macro converter are SASE products that happen to use the catalog. Pulling the engine and the user file out lets capture speak the same abbreviations without importing SASE. Keeping `sase snippet` as a SASE-facing view lets the macro overlay stay where the macro files are.

Several readings of "general-purpose" would waste the work:

- A system-wide expander, in the style of espanso or [snipt](https://github.com/snipt/snipt), would fire one-letter triggers in every app. Those triggers are safe only because Tab and a word boundary gate them inside one editor.
- A snippet manager in the style of [BarbUk/snippy](https://github.com/BarbUk/snippy), [heilaaks/snippy](https://github.com/heilaaks/snippy), or the [crates.io `snippy` package](https://crates.io/crates/snippy) solves search, clipboard, and notes. This catalog's hard part is nested tabstops, composition, and host variables.
- Reimplementing that hard part in Swift, so the capture app can avoid a dependency, will drift from SASE the first time alias or composition rules change.
- Calling `sase snippet` from the capture app on Tab pulls an agent runner into a panel that today talks to `bob`, and it spends a process start on a key the latency budget treats as precious.

The [capture keystroke budget](https://github.com/bobs-org/bob-cli/blob/master/docs/develop/decisions.md) freezes a Mac p95 of 50 ms for a type or name menu keystroke, with at most one process per lane per keystroke, and it forbids per-keystroke work that scales with the vault. Snippet Tab is a new lane. It has to be an in-memory lookup against a catalog loaded at panel warm and on file change.

There is a grammar trap the task does not mention. In capture, a `%` token at either edge of a physical line is a directive. Anything other than the known capture directives is `unknown_directive` and the capture is refused. A backslash-percent at an edge is how the draft stores a literal percent. The rule is in [Capture › Directives](https://github.com/bobs-org/bob-cli/blob/master/docs/capture.md). Several current templates expand to SASE prompt directives that sit at a line edge. Inserted raw, they are illegal capture syntax. Inserted with the existing escape, the saved task contains the characters the agent brief needs. That escape is a capture-host step. It is not something the shared engine should know about.

`#{project}` has the same shape. SASE resolves it from the prompt. Capture can resolve it only from a route already written in the draft, and only when that route names one project. Otherwise the token stays, and the panel says so. The engine should accept a variable map and understand no projects of its own.

## Adjustments to the requirements

These are deliberate changes to the task as written.

1. **Ship an editor engine and a command, and stop there.** Snippy does not hook the keyboard globally, does not run a daemon, and does not sync machines. Chezmoi already distributes the config file. A long-lived helper is a second product with a stale-process failure mode.
2. **Tab matches the whole word or it does not match.** Unique-prefix lookup stays on `show` and `delete`, which is what `sase snippet show` does today. The catalog has many triggers that share a stem. Prefix expansion in the editor would pick the wrong one.
3. **Keep `sase snippet`.** Point it at the snippy file for the user layer, and keep composing the macro overlay on top. Deleting the SASE command in the first cut throws away a working view of that overlay.
4. **Leave macro-derived snippets out of the snippy file.** Their source is the macro. SASE projects them in at runtime, as it does now. Move an individual macro into the shared file only when capture should expand that text and the macro is not also invoked as a `#name` workflow. That is a content edit, done one macro at a time, after the engine move.
5. **Share the user layer with capture by default.** Authors opt a trigger out with `surfaces: [sase]` when the expansion is meaningless in a task draft. There is no hand-maintained denylist. One-letter triggers stay shared. They remain exact-match and Tab-gated, which is what makes them safe.
6. **Capture files expanded edge markers as prose.** The host escapes edge `%` and edge `#` that an expansion introduces, using capture's existing literal-marker rules, before `bob` parses the draft. Version 1 has no per-snippet "run this as capture grammar" switch. A capture directive is typed as a capture directive.
7. **`#{project}` is a host variable.** Snippy stores the token and substitutes a value the host passes in. An unresolved known variable is kept and reported. Unknown `#{name}` forms pass through, matching SASE today.
8. **Keep the name `snippy`.** It matches the task, and it is the right length. Do not publish it to crates.io or PyPI under that name. Those names are already taken, by unrelated projects. Install from tagged GitHub releases of `bbugyi200/snippy`. The README names [BarbUk/snippy](https://github.com/BarbUk/snippy), [heilaaks/snippy](https://github.com/heilaaks/snippy), and [crates.io/crates/snippy](https://crates.io/crates/snippy) so bug reports land in the right place.
9. **The command grows `check`, `edit`, and `import`, plus a `session` protocol for editors.** `list`, `show`, `add`, `delete`, and `expand` are the human surface the task asked for. Version 1 does not add a second browser TUI. SASE already has one, and it should keep it.
10. **Budget capture Tab at the type-menu number: p95 ≤ 50 ms, no process spawn, catalog already in memory.** State that budget in the capture change that adds the lane.

## Recommended design

### The cut

`snippy` is a Rust library and a `snippy` binary.

The library owns trigger validation, catalog merge, `#[trigger]` composition, cycle and missing-target diagnostics, initial-capital aliases, indent of continuation lines, and the tabstop session. The session events stay the ones SASE already sends: `plan`, `expand`, `advance`, `retreat`, `apply_edit`, and `clear`. Editors also need a `match` against the word before the caret. Variables arrive as a string map on `plan`. The library returns text with the markers removed and offsets for the stops. It never writes `$1` into the document.

SASE links that library and keeps the current PyO3 names as wrappers, so the prompt composer, the language server, and `sase snippet` change their dependency rather than their behavior. The capture app links the same library through a C ABI that takes the same JSON events. The CLI's `snippy session` speaks those events on stdin for an editor that cannot link Rust. SASE and the capture app do not use that process on the key path.

### The file

One user file, YAML, because that is the map being moved.

```yaml
version: 1
snippets:
  fix: "Can you help me fix this?"
  bug:
    template: "Bug in $1:\n\nExpected: $2\nActual: $3\n$0"
    description: "Bug report with three stops"
    surfaces: [sase, capture]
```

A string value is the whole entry. Metadata is optional. `surfaces` defaults to both hosts. Triggers stay non-blank and alphanumeric or underscore.

Resolution order, low to high:

1. `~/.config/snippy/snippets.yaml`, or `$SNIPPY_FILE` when that is set.
2. `snippets.d/*.yaml` beside that file, in lexicographic order. A later file overrides a trigger and the diagnostic names both sources.
3. The host overlay, held in memory. SASE's overlay is the macro-derived catalog and any snippet saved in the running prompt session before the file on disk has caught up. Capture's overlay is empty.

`snippy add` writes the main file unless `--target` names another path. Aliases are computed, never written. `snippy check` refuses a cycle, a missing `#[trigger]` target, a bad trigger, and a `surfaces` value outside the known set. `snippy import` reads an `ace.snippets` mapping and writes the new file. It prints a dry-run diff first.

While both files exist, SASE loads the snippy file as the user layer and warns, once, that `ace.snippets` is ignored. The prompt save panel and the snippets panel write the snippy file. `ace.snippet_config_path` remains only as a migration pointer for one release. After `snippy check` reports that the old key is unused, remove it.

### Capture behavior

The capture app loads the catalog when the panel warms, and again when the file changes. A keystroke does not read the disk and does not start a process. An in-flight session keeps the template it expanded, even if a reload changes that trigger underneath.

![What should Tab do in the capture panel?](snippy_shared_snippet_engine__grk.tab.png)

*Figure 2. An active type lead wins, then an exact trigger, then a live session, then today's em dash, indent, and focus behavior. Yes at "Exact trigger?" nests when a session is already open. (Mermaid CLI 12.0.0; 774 × 934 px, fit 84%.)*

Shift-Tab retreats a live session before it outdents a bullet. Escape, Ctrl-[, and Ctrl-Tab keep hiding the panel and keep the draft. The session is part of the draft, so the stops are still there when the panel returns. Discard clears both.

A trigger the capture profile does not admit is not a match, so Tab falls through. Admission is `surfaces` containing `capture`, which is the default.

The expansion is drawn, not printed as markers.

- The active stop is a soft well in the panel's accent, large enough to see before any text is typed, and quiet enough that it does not look like an error selection.
- Stops already visited are ordinary text.
- The footer gains one chip in the same voice as the existing `⌃↩ Open` chip: `⇥ 2/4`.
- A multi-line expansion grows the panel downward. The input's first line stays on the eye line the panel already promises.
- An unresolved `#{project}` stays in the text. The footer names it once, in the panel's existing warning style.
- A cycle or a missing splice target does not expand. The trigger stays, and the footer names the diagnostic.

When the route in the draft names a single project, capture passes that name as `project`. With no route, or with more than one, it passes nothing.

Before the draft is parsed, the app escapes edge `%` and edge `#` characters that this expansion introduced, using capture's literal-marker spelling. Mid-line percents, which capture already treats as prose, stay as the engine emitted them. Bob remains the authority on what the draft means. The app only edits text, which it already does for the em dash.

### What stays only in SASE

| Piece | Where it lives |
| --- | --- |
| User trigger map | Snippy file, both hosts |
| Match, compose, aliases, tabstops | Snippy library |
| `#{project}` value | The host that is expanding |
| Macro `snippet:` entries | SASE overlay, until an author promotes one |
| Prompt panels, save picker, language-server completions | SASE, reading the shared catalog |
| Chezmoi apply after a confirmed save | SASE's existing save flow, aimed at the new file |
| Type leads, em dash, indent, capture grammar | Capture, around the new Tab step |
| Edge-marker escaping | Capture host |

Nothing in the user file is SASE-only unless its author sets `surfaces: [sase]`. The practical candidates are templates that only make sense inside a running prompt session. Agent-brief boilerplate, including the directive-shaped templates, belongs in capture too, filed as prose.

### The command

```text
snippy list [pattern]
snippy show <trigger>
snippy add <trigger> <template>
snippy delete <trigger>
snippy edit <trigger>
snippy expand <trigger> [--var project=demo]
snippy check
snippy import <sase-config>
snippy session          # editor protocol, one JSON event per line
```

`list` and `show` print the effective user-file entry: trigger, template, stops, surfaces, source file, callers, and diagnostics. Generated aliases are metadata on that row. `expand` writes the planned text and does not pretend to walk stops interactively. `session` is the escape hatch for a future editor. Humans are not asked to drive it.

`sase snippet` keeps its current verbs. Its catalog is the snippy user layer plus the SASE overlay. Its add and delete write the snippy file.

### Docs, CI, and releases

The README opens with the fifteen-second story: type a word, press Tab, fill the stops, and see the same word do the same thing in a second editor. One figure shows the host split. A reference page restates the rules SASE already publishes, so the muscle memory transfers: word boundary, stop order, nesting, composition, aliases, and variables.

CI on every push runs format, clippy with warnings denied, and the contract tests. Those tests are the ported cases: an explicit capitalized trigger wins over the generated alias, composition renumbers stops, a positional splice fills `$1` before the splice, continuation lines inherit indent, a nested session is visited first, an edit moves later stops, and a cycle is a diagnostic rather than a recurse. A release is a tagged GitHub Release with built binaries. `just check` is the local gate. A documentation site can wait until the command surface stops moving.

### Migration order

1. Extract the library behind the current Rust entry points. SASE's tests stay green before any file moves.
2. Add the file, `snippy import`, and the "snippy file wins" loader. Retarget the prompt writers.
3. Add the capture lane: warm catalog, Tab chain, stop rendering, project variable, literal edge markers, and a bench line against the 50 ms budget.
4. Promote individual macro snippets into the shared file only where capture should grow them. Then drop `ace.snippets` and `ace.snippet_config_path` in a later SASE release, once `snippy check` shows they are unused.

## Approaches that lose

**Leave the map in SASE and have capture call `sase snippet`.** One catalog, and no new repository. Capture gains a dependency on SASE, a cold process on Tab, and the macro overlay whether the draft wants it or not. The latency decision and the thin-client split both get worse.

**Put the map in bob.** Capture already talks to bob, so the app could stay a thin client of a new `bob` snippet command. The abbreviations are not vault grammar. A future editor, including SASE itself, would then depend on bob for a text transform. Bob should keep deciding what a draft means. Snippy should keep deciding what a trigger expands to.

**Rewrite the session in Swift.** The app would avoid a native library. Every future change to nesting, aliases, or composition would have to be made twice, and the second copy would be the one people notice first.

**Expand on a unique prefix, or expand without Tab.** Both feel helpful in a demo. The real catalog makes the first one ambiguous and the second one dangerous. Tab plus a whole-word match is the rule people have already learned in the prompt composer. Capture should use that rule, under the type-lead priority the panel already has.

**Build the global expander anyway, and embed it in the two apps.** The global tool wants a daemon, a match-as-you-type model, and triggers that are unambiguous in a browser. This catalog wants the opposite. Using one project for both produces a daemon the editors must not call and a file the daemon must not read.

## Recommended solution

Create `bbugyi200/snippy`. Put the current Rust snippet engine in it, and give it a YAML user file at `~/.config/snippy/snippets.yaml` plus a `snippy` command for `list`, `show`, `add`, `delete`, `edit`, `expand`, `check`, and `import`. Distribute it by GitHub release, under that repository name, and document the unrelated projects that already use the word snippy.

Point SASE's user layer and its prompt writers at that file. Keep `sase snippet`, the macro `snippet:` overlay, the prompt panels, and language-server completion in SASE. Pass `#{project}` in from the host.

In the Mac capture panel, link the same library. On Tab, keep an active type lead, then expand an exact admitted trigger, then advance a live snippet session, then keep today's em dash, indent, and focus behavior. Draw the stops. Keep the session with the draft when the panel hides. Escape edge markers from the expansion so bob stores them as prose. Fill `#{project}` from a single route in the draft. Hold the lane to 50 ms with the catalog already in memory.

Default every user snippet to both hosts. Opt out per trigger. Promote macro snippets one at a time, and only when capture should expand them.

That is the whole feature: one file, one engine, two editors that already know how to be careful with Tab.
