# Snipstop · One snippet library for SASE and Bob Capture

Design study for `^snippy` · 18 December 2026 · Independent proposal

**Build the extraction.** Give people the same abbreviations wherever they write, but
let each editor decide when insertion makes sense. The shared product is a file, a small
Rust library and a useful standalone command. Capture should work perfectly with none of
them installed.

> **What I would ship first**
>
> Move all 124 text definitions out of SASE configuration. Offer 102 in Capture,
> preserve all 130 effective triggers in SASE, and leave the existing em dash alone.
> Start with a searchable **Insert Snippet…** card and a short, explicitly chosen list
> for direct Tab expansion.

In the catalog I tested, an editor can offer **204 spellings** without loading a SASE
project, interpreting a macro, or asking a process to run on every keystroke. The hard
part is keeping ordinary writing uneventful. A code fence that looks like one blank
snippet can become **two capture items with no diagnostic**.

[Catalog evidence](#what-the-catalog-actually-needs) ·
[Interaction](#what-using-it-should-feel-like) ·
[Architecture](#build-one-engine-with-small-adapters) ·
[Cutover](#cutover-without-a-lost-editor) · [Recommendation](#recommended-solution)

## What I would change in the brief

| Decision                                                                                                    | Reason                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rename the proposed public repo and binary to **`bbugyi200/snipstop`** and **`snipstop`**.                  | The [Rust package `snippy`](https://crates.io/crates/snippy) exists at 0.2.2, and a [Python snippet manager](https://pypi.org/project/snippy/) uses the same name. Snipstop suggests snippets and tab stops. The crates.io API returned 404 for [snipstop](https://crates.io/api/v1/crates/snipstop) and [snipstop-core](https://crates.io/api/v1/crates/snipstop-core) on the study date. Recheck before publishing. This says nothing about trademarks or repository availability. Offer a personal `snippy` alias only on request. |
| Separate _available in Capture_ from _takes over Tab_.                                                      | Short words like `as`, `can` and `help` are ordinary writing. Bare `x` is a Bob action. Allow the full reviewed set in the picker and make direct expansion a smaller opt-in.                                                                                                                                                                                                                                                                                                                                                         |
| Move the six macro-to-trigger bindings too.                                                                 | A literal reading of “no snippets in SASE config” should survive a grep. Keep the original macros callable by name. Derive their snippet views in SASE without copying their bodies.                                                                                                                                                                                                                                                                                                                                                  |
| Limit Capture v1 to single-line, context-free insertions with editable stops.                               | This covers the proposed shared set. Whole drafts, multi-item operations and repeated capture forms already have a good home in Bob. Keep multiline and nested sessions in the library and SASE.                                                                                                                                                                                                                                                                                                                                      |
| Defer a TUI, daemon, clipboard history, shell interpolation, sync service and global keyboard interception. | These add installation, privacy and recovery costs unrelated to the two editors. SASE already has an authoring UI. Plain files already travel with dotfiles.                                                                                                                                                                                                                                                                                                                                                                          |

A `sase snippet export` prototype could prove the picker quickly. Shipping it as the
product would make SASE a prerequisite for non-SASE users and leave both editing and
freshness unresolved. A Swift port would also give us two parsers to maintain.
Standalone management justifies a dedicated library now.

## What the catalog actually needs

I compared the checked-in personal configuration at `33012325` with
`sase snippet list -f json`. Two project selections returned identical raw maps. The
counts describe one installation. The **124 explicit texts and six macro projections**
had no shadowed definitions or diagnostics. The Rust editor loader and the CLI-derived
catalog agreed on all 260 trigger-to-template pairs, counting initial-capital aliases.
The aliases are generated at load time and never become additional definitions on disk.

### Recommended first migration

This is a complete exclusion list for this snapshot. The other 102 explicit texts go
into `[shared]`. A fresh migration should review a new or changed body, even when the
trigger is familiar.

| SASE only                      |  Count | Why                                                                                                                                                                            |
| ------------------------------ | -----: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `bd epic repic s wb`           |      5 | Require the current SASE project. `repic` inherits that dependency through `#[epic]`.                                                                                          |
| `n q qp r w`                   |      5 | Prompt directives. All five produced Bob directive diagnostics in isolation.                                                                                                   |
| `repr rs rsa saf sas work`     |      6 | Instructions containing live SASE macros, workflow invocations or model directives. Some parse as ordinary text once filled. That does not give them useful Capture semantics. |
| `cb cbb forw`                  |      3 | Multiline fences or template source. Review separately before supporting insertion into Bob drafts.                                                                            |
| `hi logp rctxp`                |      3 | Personal paths or environment-specific instructions. Keep private by default.                                                                                                  |
| `bea beau nvim perf prs rchat` |      6 | Read-only projections of macros. `prs` is bound to `prs/compare` and has inputs. The others look simple enough to share if deliberately converted to standalone prose later.   |
| **Total**                      | **28** | **22 authored texts plus six bindings. 102 of 130 effective triggers shared, about 78%.**                                                                                      |

Share vocabulary about SASE when it is useful in notes. `atrp`, `gsnn`, `sact` and
`scrr` compose other portable snippets. `dir`, `tx` and `xp` describe syntax in inline
code. A blanket ban on the characters `#` and `%` would lose them. Conversely `saf` can
parse cleanly and still be a poor choice for the shared library. Scope is a publishing
decision, with compiler checks for things a human might miss.

**Why editable stops belong in the first release.** Of the 102, 66 have no
positive-numbered stop, 31 have one, four have two and one has three. Three of the 66
acquire just a final `$0` through composition. Eight have a last field at the same
position as the exit. A static string dump would compromise more than a third of the
shared set, and blindly visiting every offset would make Tab appear stuck.

### Experiments and limits

| Probe                                                                                                 | Observed result                                                                                                                                                                              | Implication                                                                                                       |
| ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Recompose only the 102 shared raw templates with the installed Rust engine                            | All 204 spellings matched their full-catalog expansion, with zero graph diagnostics.                                                                                                         | A closed shared catalog is viable today.                                                                          |
| Round-trip an in-memory TOML candidate through Python `tomllib`                                       | All 124 raw strings and six binding identities survived. Reinserting the existing six projections reproduced the complete Rust composition result, including aliases, graph and diagnostics. | No flattening is necessary. The Rust writer and macro adapter still need implementation tests.                    |
| Parse each original trigger, its empty expansion and a sample-filled version                          | `x` alone means `pomodoro_close`. Both empty code fences produced two items. Filling their fields gave `invalid_child_line`. Some prompts failed only while their fields were empty.         | Test the immediate insertion as well as the final draft. Checking only for errors misses structural changes.      |
| Parse the proposed shared set in three positions, empty and filled                                    | **1,224 of 1,224** returned task mode, no diagnostic, no outstanding need, no extra items or semantic spans.                                                                                 | Good starting coverage. This does not certify arbitrary user input, vault destinations, preview behavior or undo. |
| Serialize compact illustrative rows with trigger, text and stops before adding the full wire metadata | 13,633 UTF-8 bytes for 204 rows.                                                                                                                                                             | Try one warm in-memory snapshot before adding a service. Latency needs a separate measurement.                    |

To reproduce the parser check, take the composed templates including aliases from
`compose_snippet_catalog`. For the first pass use `apply_snippet_session_event` with an
empty v1 state and a `plan` event, empty indent and no variables. For the second replace
positive markers with `demo` and remove `$0` in this corpus. Place each result alone,
inside `Check … today`, and after `Check this` plus a newline and `- `. Pipe each draft
to `bob capture-parse -f json`. Inspect `mode`, `needs`, `diagnostics`, `items` and
`spans`. Do not require byte-identical normalized body whitespace. No capture was
submitted.

The probe used SASE `0.19.0+666.gb672085dd`, `sase-core-rs 0.46.9` and Bob
`0.10.0+55.ge4fcad5`, grammar 51. Tests with `demo` intentionally say little about
hostile or context-sensitive fills. For example, the synthetic draft `Task %f` produced
a freshness span. Always let Bob preview the actual edit.

## What using it should feel like

### Capture · a quiet editor with a fast way in

Use the existing **Ctrl-G** footer. It already advertises **U** for line case and has a
single-key dispatch table. Add **S** for Snippets, plus **Insert Snippet…** in the
editor menu. Show the shortcut there and in Settings. No new typed sigil. Bob already
gives punctuation contextual meanings. Keep Ctrl-T for
[saved draft templates](https://github.com/bobs-org/bob-mac-capture/blob/25a0677aa43c3570ea5ecc62c461650a783828a6/docs/saved-templates.md).

Here is a proposed interaction with synthetic text. The top line is the draft.
Everything beneath it stays in the existing auxiliary area.

```text
  Next step — ▏

  Snippets                                      2 matches
  Search    pai│
  ───────────────────────────────────────────────────────
  › pair     Compare ‹1› with ‹2›                  2 fields
    paint    Refresh the color samples

  ↑ ↓  Choose             ↵  Insert             esc  Back
```

```text
  Next step — Compare logs with │

  pair    Field 2 of 2              ⇧⇥ Back   ⇥ Finish   esc Done
```

- **Find.** Keep the draft and insertion point anchored. Search in a separate field.
  Rank exact matches, then trigger prefixes, then body matches, with a stable
  alphabetical tie-break. Collapse aliases into one row and show the exact casing about
  to be inserted. Preserve selection by identity across filtering. Show up to five rows
  and scroll. Never rearrange as a result of background usage counts.
- **Insert.** Return, Tab or a click on the selected row inserts once at the anchored
  caret and closes the card. Return in this card can never submit. Pasting into search
  only filters the list. No result means no edit. Display “No matching snippets” with a
  clear-search action. Escape restores focus and selection unchanged. A stale anchor,
  lost responder or pending marked text cancels insertion. Restrict v1 to a collapsed
  caret in the main draft.
- **Finish.** Only the expanded text enters the draft. The field marks are preview
  typography. Put the field count in the existing footer, keeping Bob's live destination
  and error preview visible. Tab advances, Shift-Tab goes back, Escape leaves the text
  and ends navigation. A final stop coincident with the last field ends the session
  without an extra dead key. Never assume final means end of line. Keep ordinary Return
  behavior once back in the editor. Field hints should never appear in copied or
  submitted text.
- **Fast path.** For someone who knows the triggers, make `gha⇥` as fast as in SASE.
  Enable a spelling with `snipstop tab add gha` or the config. Offer `gha ghr iow tdd`
  as a first set to try. Leave the list empty until the user chooses. Match the entire
  exact whitespace-delimited token, including a right boundary or end of draft. No
  suffix, prefix, fuzzy, paste or space activation. Each spelling is explicit. Reject
  single-letter direct bindings in v1. Keep `x` available by choosing its expansion
  directly in the card, without typing the action into the draft.
- **Look and sound.** Keep the input at its fixed eye line. Use the existing adaptive
  accent on one selection bar, monospaced triggers, normal text for previews and subdued
  numbered fields. Avoid new grammar colors, toasts on success and a second row of
  permanent badges. Use a leading chevron and field counts independently of color. Let
  VoiceOver announce the selected trigger, preview and field position. With large text
  or a narrow window, wrap the selected preview and drop secondary hints before
  truncating the trigger. Respect Reduce Motion.

In the absence of a catalog, the explicit card can say **“No shared snippets yet”** and
offer setup help. A broken config should identify its line and offer **Retry**. Avoid
persistent error chrome in an unrelated capture.

### Protect the editor's existing contracts

The
[key router](https://github.com/bobs-org/bob-mac-capture/blob/25a0677aa43c3570ea5ecc62c461650a783828a6/Sources/BobMacCapture/CaptureKeyCommandRouter.swift)
routes many keys before it ever calls an editor assist. Keep that ordering. Extend
[`applyTabEditorAssist`](https://github.com/bobs-org/bob-mac-capture/blob/25a0677aa43c3570ea5ecc62c461650a783828a6/Sources/BobMacCapture/CapturePanelController.swift)
and the corresponding reverse path, leaving the local
[em dash resolver](https://github.com/bobs-org/bob-mac-capture/blob/25a0677aa43c3570ea5ecc62c461650a783828a6/Sources/BobMacCapture/CaptureSnippetResolver.swift)
independent.

| State                                                                                                                                      | Key owner                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| IME composition, unrelated responder, picker, record field, type lead, visible completion, reopen chip, submitted draft or pending rewrite | Existing guards and routing win. Do not open a competing list or apply a stale edit.                                                                                                                     |
| Snippet card already open                                                                                                                  | Search, arrows or Ctrl-N/P, insert, cancel. Suppress Return variants that could reach submission.                                                                                                        |
| Live field in ordinary draft                                                                                                               | Its stop navigation wins over new word expansion and bullet indentation. Do not recursively expand the word the user just entered. Suspend for higher-priority UI. Cancel if the edit cannot be tracked. |
| Ordinary draft                                                                                                                             | Keep `--⇥`, then try the approved exact trigger, then normal bullet indentation and focus traversal. Shift-Tab outside a session still outdents or traverses.                                            |
| No hit, older helper, unsupported data                                                                                                     | Existing behavior. No swallowed keys, delayed insertions or replayed keystrokes.                                                                                                                         |

Use one `NSTextView.insertText(_:replacementRange:)` through the existing controller,
bounded by typing-coalescing breaks. Set and scroll the selection. Undo immediately
after insertion must restore the literal trigger or the pre-picker draft in one step.
Feed actual storage edits into an ephemeral list of anchored ranges. A field edit shifts
later anchors by the UTF-16 delta. Discard the session on untrackable replacement,
out-of-field navigation, undo/redo, hide, stash, successful submit or switching drafts.
Preserve the draft itself. Programmatic insertion should reparse normally, without
replaying per-key aliases. Never write to the vault or submit as part of expansion.

This respects Bob's `decisions:mac-capture-is-a-thin-client` and
`decisions:capture-keystrokes-have-latency-budgets`. The
[capture panel](https://github.com/bobs-org/bob-mac-capture/blob/25a0677aa43c3570ea5ecc62c461650a783828a6/docs/capture-panel.md)
owns editing.
[Bob](https://github.com/bobs-org/bob-cli/blob/e4fcad51d36e2c4e694cd61ab0b10a84efcc799d/docs/capture.md)
still supplies every syntactic judgment, preview and eventual single aggregate capture.
If we later want snippets only in particular semantic spans, add that eligibility to
Bob's response first.

## Build one engine with small adapters

```text
                     snipstop/snippets.toml
                              │
                   snipstop-core  (Rust)
                    ╱                   ╲
             snipstop CLI             sase-core
              │       │               │       │
          terminal    │             PyO3     Rust LSP
                  snapshot            │
                      │           composer, CLI, editor helper
                Mac Capture
                      │
               ordinary draft → Bob preview → user submits
```

**The key trade.** SASE already ships Rust in process. Its
`decisions:rust-core-required` rules out a parallel Python engine. Capture already owns
one local substitution. Give it precomputed edits via an optional executable. This
avoids making Mac users install SASE, linking a new FFI library into the app, and
spawning on every keystroke. It does introduce version skew. The small snapshot contract
below is the price worth paying. Keep `bob-cli` out of the snippet distribution path.

### Where extraction gets tricky

1. **Lift the deterministic code.** Start from
   [catalog](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_core/src/snippet_catalog.rs),
   [variables](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_core/src/snippet_variables.rs)
   and
   [session planning](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_core/src/snippet_session.rs).
   Preserve upstream license notices and confirm publication rights before moving code.
   Keep the SASE wire types and binding names as adapters. The dependency points from
   `sase-core` to the small published crate. Reverse it and a text tool inherits the
   SASE workspace and its unrelated dependencies.
2. **Uncouple call parsing deliberately.** Composition calls
   [private macro argument helpers](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_core/src/editor/macro_args.rs).
   Extract the shared bracket, boundary and argument primitives once. Keep macro
   namespace rewrites on the SASE side. The installed engine accepts `a__b` as a trigger
   yet resolves `#[a__b]` as `a/b` and reports a missing target. Freeze that as a
   regression vector. Prefer literal trigger identity in the new dialect, flag any
   legacy differences before conversion, and never silently reinterpret a live config.
3. **Preserve the useful language.** ASCII letter, digit or underscore triggers.
   Explicit names outrank generated initial-capital aliases. Keep escaped dollars,
   numbered stops in numeric order, explicit or implicit final `$0`, multiline
   indentation, positional `#[name(arg)]` and `#[name:arg]` calls, child-stop
   renumbering, source spans, backlinks and cycle diagnostics. Bind `#{project}` at
   expansion using the SASE display name. Never infer it from a Bob route. Preserve
   SASE's unknown-variable behavior and unresolved-project warning. SASE keeps nested
   sessions and existing Tab priority.
4. **Constrain portable output.** Resolve shared calls solely against shared entries,
   including aliases. Validate the transitive graph before rendering. Reject missing,
   cyclic, cross-scope or excessive expansion with the call chain, including an alias's
   canonical owner. Check both scope and identity before expanding. A shared caller of
   an excluded helper must fail even if the helper’s final text looks safe. Limit
   recursion, total work and emitted bytes before allocating large fragments. Accept
   only single-line, context-free plans with supported stop ordering in Capture v1.
   Report omissions in `check --surface capture`. Never silently strip syntax. Treat
   values as data. No commands, environment reads or clipboard interpolation.

A familiar syntax is helpful, but importing another engine wholesale changes semantics.
[VS Code](https://code.visualstudio.com/docs/editing/userdefinedsnippets#_tabstops)
links fields with repeated numbers. SASE's planner visits the first occurrence once and
removes the other markers. [Espanso](https://espanso.org/docs/matches/basics/) offers
word boundaries and case propagation, but its cursor hint is single-position and uses
simulated navigation. Both inform the UI. Neither supplies SASE's composition graph and
native multi-stop editing contract.

### One authoring format

Use `snipstop/snippets.toml` under the user's XDG config directory, with the standard
`.config` fallback on both systems. Support an explicit `--config`. Keep the schema
small enough to teach in one screen. This example is illustrative.

```toml
version = 1

[shared]
pair = 'Compare $1 with $2'
paint = 'Refresh the color samples'
topic = 'the $1 guide'
docs = 'Read #[topic(installation)]'

[sase]
ticket = 'Review #{project}-$1'

[bindings.sase]
review = 'review/change'

[tab]
capture = ['docs']
```

- **`shared`** is the standalone default and the only source exported to Capture.
  **`sase`** is still ordinary snippet text, visible with an explicit surface. Keep the
  two maps disjoint in one file. **`bindings.sase`** maps trigger to macro identity. The
  standalone tool can inspect the binding and report that the host is required. Only the
  SASE adapter resolves macros using the
  [existing bridge](https://github.com/sase-org/sase/blob/f3c0e1ad8917c8b1e726f41e581044b5e9d9b283/src/sase/macro/snippet_bridge.py),
  including default inputs and complex-template rejection. No general plugin runtime.
  **`tab.capture`** selects direct spellings from the validated shared set.
- SASE composes its effective raw map after applying precedence. Macro projections rank
  below authored text. Preserve source order among authored layers, from defaults and
  plugins through user, machine and project, then pending saves. Display shadowed
  definitions and any difference from the shared preview. A project override must never
  flow back into Capture. SASE may supply explicitly resolved companion TOML files for
  existing overlays. No repository discovery by the standalone CLI or the Mac app. This
  sample needs only one user file.
- TOML costs one conversion but supports literal strings for dollars and backslashes,
  multiline text and typed metadata.
  [`toml_edit`](https://docs.rs/toml_edit/latest/toml_edit/) can preserve comments and
  order in ordinary tables. It has dotted-key ordering and final-newline limitations.
  Use simple tables and preview the actual diff. Keeping YAML would ease initial copy,
  but we would still need to replace or adapt the indentation-sensitive
  [writer](https://github.com/sase-org/sase/blob/f3c0e1ad8917c8b1e726f41e581044b5e9d9b283/src/sase/macro/snippet_config_yaml.py).
  A database adds a second export and sync story.
- All writers share one mutation API. Read with a content digest, validate the whole
  proposed result, preview, lock a stable sibling, recheck the digest, write a private
  sibling temp file, sync and atomically replace. Preserve permissions. Reject a changed
  target, unsupported version, duplicate or unintended shadow. Show inbound calls and
  the newly exposed winner before deletion. Keep an undo patch or backup and never
  overwrite a changed file during restore. A failed save keeps the draft open.
- When chezmoi manages the file, edit its resolved **source** with the same writer and
  offer scoped apply. Show source and deployed status separately, with a retry when they
  differ. Support an explicit source path for the standalone CLI. Refuse to rewrite a
  template or silently redirect to an unmanaged copy. No implicit commit or push.

### A CLI worth installing on its own

```sh
snipstop                             # list, one row per explicit trigger
snipstop list guide --body           # include raw and composed text in search
snipstop show docs                   # source, expansion, calls, callers, aliases
snipstop expand pair --arg 1=red --arg 2=blue
snipstop expand pair --json          # insertion plan for an editor
snipstop add greet 'Hello $1' --scope shared
snipstop edit greet                  # edit a scratch copy, validate and diff
snipstop delete greet --dry-run
snipstop check --surface capture     # explain exclusions and invalid Tab entries
snipstop export --surface capture --json
```

The two-argument expansion writes exactly `Compare red with blue`. Raw expansion goes to
stdout without an added newline, styling or diagnostics. For unfilled numbered fields,
plain output should fail with a useful hint to pass arguments, choose `--allow-empty` or
request a plan. Bound values are literal and cannot introduce fields or calls. Accept
multiline content from stdin. Provide `snipstop tab list`, `tab add` and `tab remove` to
manage direct expansion without editing by hand. Keep JSON versioned, deterministic and
free of ANSI. Send diagnostics to stderr and distinguish absent, ambiguous, invalid and
conflicting edits with documented status codes.

Allow prefix lookup for inspection. Expansion accepts exact triggers and generated
aliases. Mutations require the explicit identity, resolved destination and a positive
decision to overwrite. Preserve the existing
[`sase snippet`](https://github.com/sase-org/sase/blob/f3c0e1ad8917c8b1e726f41e581044b5e9d9b283/docs/reference/cli/snippet.md)
interface and output contracts during migration, including legacy lookup behavior. A
SASE-authored snippet defaults to SASE scope with a **Share with Capture** choice and
live eligibility explanation. Never broaden a definition's audience on edit.

### A wire contract that cannot accidentally run a prompt

Fetch `snipstop export --surface capture --json` directly from a configured or verified
executable, off the main thread. Pass no draft, vault data or shell command. A
representative response for one entry follows.

```json
{
  "schema_version": 1,
  "surface": "capture",
  "revision": "example-generation",
  "entries": [
    {
      "trigger": "pair",
      "canonical": "pair",
      "text": "Compare  with ",
      "fields_utf16": [8, 14],
      "exit_utf16": 14,
      "direct_tab": false
    }
  ]
}
```

These are zero-based insertion boundaries relative to the replacement. The second field
and exit coincide. Rust supplies final text, ordered fields and exit separately,
deriving them while planning. Keep existing scalar offsets for SASE and byte spans for
source diagnostics.
[Swift's UTF-16 view](https://docs.swift.org/latest/documentation/swift/string/utf16view/)
matches `NSString` indexing. For `🧭 $1 → $2.` the engine reported scalar positions
`[2, 5, 6]`. AppKit needs `[3, 6, 7]`. Validate bounds and composed-character boundaries
against the actual resulting string. Never use `String.count` as an `NSRange` offset.

Refresh at launch, on explicit recheck and after changes to the deployed file or binary,
coalescing events and marking hidden panels dirty. Watch the parent for atomic
replacement. Use one in-flight refresh and a generation check. Validate schema, surface,
unique spellings, sizes and offsets before swapping the immutable snapshot. Ignore
unknown additive fields and reject unsupported major versions. A late response cannot
mutate a newer draft. Keep already inserted sessions pinned to their original plan. On
invalidation keep old rows visible only as stale, disable their insertion and let normal
Tab work. Use a bounded process timeout, retry on next show, and keep bodies and drafts
out of logs. Distinguish a missing helper from a valid empty library in Settings. No
per-key filesystem access or process start.

## Cutover without a lost editor

1. **Characterize first.** Freeze synthetic fixtures for the current composer, CLI,
   editor helper, native Rust loader and LSP. Compare raw, composed, aliases, edges,
   diagnostics, plan text and stops including indent and nested edits. Keep private
   corpus comparisons local. A copied JSON dump is insufficient because it misses
   shadowed layer ownership and source comments.
2. **Publish the engine and CLI.** Ship the pure crate with the tested minimum Rust
   version compatible with `sase-core`, then the CLI. Make `sase-core` depend on the
   release, re-export existing interfaces and run the complete binding suite. Move
   SASE's `sase-core-revision.txt` and compatible wheel requirement before using new
   bindings. Use the project's existing feature retirement process for the old reader.
3. **Change every reader and writer before moving data.** The Python
   [provenance catalog](https://github.com/sase-org/sase/blob/f3c0e1ad8917c8b1e726f41e581044b5e9d9b283/src/sase/snippet/catalog.py)
   feeds the panel and editor helper. The
   [native loader](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_core/src/macro_catalog/entries.rs)
   independently reads YAML for
   [shell candidates](https://github.com/sase-org/sase/blob/f3c0e1ad8917c8b1e726f41e581044b5e9d9b283/src/sase/completion/candidates/catalog_snippets.py)
   and the
   [LSP cache](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_macro_lsp/src/catalog_cache.rs).
   The latter can merge helper and native rows. A stale reader can resurrect a deletion.
   Update both, the
   [prompt watchers](https://github.com/sase-org/sase/blob/f3c0e1ad8917c8b1e726f41e581044b5e9d9b283/src/sase/ace/tui/prompt_catalog.py),
   shell cache token, LSP invalidation, schema, defaults, location picker, save-as,
   `gt`, `gT`, bound saves and delete/restore paths. Simply pointing
   `ace.snippet_config_path` elsewhere changes a write target.
4. **Run a SASE-owned importer.** Default to dry-run. Inventory raw contributions per
   writable layer and skipped read-only sources. Preserve comments where possible and
   report every omitted comment, unsupported YAML construct or collision. Unknowns start
   SASE-only. Stage companion files without overwrite and compare per-project catalogs
   before applying. Use new-format precedence per migrated layer and a read-only legacy
   path only for unmigrated layers. Never merge a deleted entry back from the legacy
   file. On invalid TOML report the error and block writes. Do not silently resurrect
   YAML.
5. **Roll out together.** Upgrade readers on every consuming installation first. Back up
   exact source bytes. Apply the new file, validate the deployed view, then remove
   `ace.snippets`, `ace.snippet_config_path` and the six user macro flags while
   preserving macro bodies. Leave third-party macro metadata as read-only compatibility
   inputs. Record completion per layer, including an empty migrated file. Re-running
   should produce no diff. Rollback restores the old source and matching consumer
   versions as a unit, checking for intervening changes first. Never maintain two
   writable copies.
6. **Enable Capture independently.** First the card and native undo, then editable
   fields and the opt-in Tab list after Mac testing. If app integration stalls, SASE and
   the standalone tool remain useful. If only direct Tab proves disruptive, remove that
   switch and keep the card.

## What would earn a 1.0 release

| Gate           | Evidence I would require                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Engine and CLI | Golden composition and session tests, Unicode and escaped-dollar property tests, fuzzed malformed graphs and bounded fan-out. Test first run, stdin, raw bytes, no-color output, broken pipes, JSON schemas, concurrent writers, stale digests and interrupted saves. Build and run examples from the packaged artifacts in a clean home.                                                                                                                                                                                                                                                  |
| Migration      | All 130 effective entries and 130 aliases agree on the reference installation. Additional fixtures cover plugins, machine and project shadowing, capitalized collisions, read-only overrides, disappearing files, cyclic dependencies, interrupted import, rollback and deleting a winner while the LSP is warm. Verify actual behavior after scoped deployment.                                                                                                                                                                                                                           |
| Mac            | Swift portable tests plus hosted AppKit tests for IME, emoji and combining marks, stale edits, focus, exact undo, two adjacent stops, Escape, completion, record cards, hidden panels, bullets, `--`, `x`, saved templates and helper loss. Snapshot light, dark, high contrast and narrow widths. Require macOS build and tests for the actual commit.                                                                                                                                                                                                                                    |
| Responsiveness | Record before/after `scripts/dev/bench_capture` and `Scripts/capture-perf-report` plus signposts for the new card and apply path. Use release builds on the reference Mac. Existing [Mac p95 budgets](https://github.com/bobs-org/bob-cli/blob/e4fcad51d36e2c4e694cd61ab0b10a84efcc799d/docs/develop/capture-performance.md) include hotkey ≤60 ms, first picker ≤100 ms, local filter ≤16 ms and settled preview ≤150 ms. Aim for ≤16 ms warm insertion. Block budget misses or regressions over 20% per Bob policy. These are acceptance targets. I did not run or time a new Mac build. |

**Documentation.** Lead with a 60-second install → add → expand → undo walkthrough, then
matching terminal and Capture sequences. Include a short syntax card, a table of
differences from VS Code, scope and trust rules, JSON examples, migration and restore, a
troubleshooting page for missing shortcuts and stale deployments, and a contributor
guide. Link SASE's composer and Bob's keyboard help to the integration guides when they
ship. Test the examples and links in CI. Supply a small synthetic starter file, with no
personal defaults.

**Release automation.** Keep one public Cargo workspace, `snipstop-core` and `snipstop`.
Run locked Linux and macOS jobs on pull requests and main with rustfmt, Clippy treating
warnings as errors, tests, doctests, the minimum-supported compiler, package checks and
fixture compatibility. Use [release-plz](https://release-plz.dev/docs/github/quickstart)
for reviewed version and changelog PRs. Gate publishing on the exact tested commit.
Bootstrap each crate once, then use
[crates.io trusted publishing](https://blog.rust-lang.org/2025/07/11/crates-io-development-update-2025-07/).
Publish the library before the CLI. Build versioned Apple Silicon and Intel Mac and
Linux x86-64 binaries, attach checksums and provenance, verify installation and `export`
from the actual archives, then update a Homebrew tap. A failed target leaves the draft
release unpublished. Reruns must verify already-published crate versions and resume
missing steps without replacing assets. Document the supported config and wire versions
independently of package versions.

## Recommended solution

**Build `snipstop` as a small Rust library and CLI with one human-editable catalog.**
Keep SASE responsible for project context, macro binding and its richer authoring
experience. Give Capture the 102 reviewed snippets through a warm, versioned list of
ready-to-insert edits. Let people find them with **Ctrl-G S**, then put only their
favorites on Tab.

The first demonstration should be one edit to a two-field snippet, visible in the CLI,
SASE, the language server and Capture without restarting any of them. Fill it in
Capture, undo it, then disconnect the helper and show that typing, completing, indenting
and submitting still work. If that feels effortless, the extraction has earned its
place.
