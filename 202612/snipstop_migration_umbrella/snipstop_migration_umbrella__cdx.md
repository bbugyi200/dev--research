# Finishing Snipstop in one umbrella epic

Independent planning research · 18 December 2026 · cdx

**Keep three child epics. Separate building each integration from switching it on.**
The risky operation is changing who owns an edit. A developer should be able to save a
snippet in SASE, use it in Capture, correct it in the CLI and delete it once, without a
stale completion bringing it back. Make that sequence the parent's final test.

The [shared design](snipstop_shared_snippet_engine/snipstop_shared_snippet_engine.md)
makes a persuasive case for a single compiler. The corpus is portable, and enough
entries need fields that a plain string expander would feel broken. I would change
the rollout, the editor import, and the definition of parity. Give each host control
of its gestures. Keep the compiler responsible for what the gesture inserts.

**Changes I recommend to the brief**

- Keep the three product boundaries, but coordinate the release and data switch
  in the parent. A consumer can pass CI while a deployed writer still targets the
  retired file.
- Compare 260 existing spellings, then test the new suffix separately. Preserve
  text exactly while deliberately improving selections and exit behavior.
- Keep host-specific editing behaviors where a direct import would destroy them.
  Replace only equivalent Lua entries. Require saved, replayable session events
  in addition to expansion examples.
- Make terminal browsing an explicit decision in Epic 4. Default to completing
  the migration with the existing discovery surfaces.

[Evidence](#independent-checks-that-affect-the-plan) ·
[Phase graph](#the-parent-i-would-give-the-planner) ·
[Cutover](#cutover-failure-and-the-definition-of-done) ·
[Recommendation](#recommended-solution)

## What is settled, what is still moving

I read `dev-p`, its approved `snipstop_v0_1_0` plan and phases 1–2, plus
`sase-1yx`, its `bob_loop_umbrella` plan and the completed `sase-1yx.4`.
The approved choices are **Snipstop, YAML, `scopes.sase`, promotion of five
zero-input macros, Capture Tab mode `all`**. Carry these forward. Epic 1 owns the
standalone library, CLI, schema, migrator, exports, documentation, CI and release
automation. Its follow-up section names SASE, Capture and Neovim. Rebuilding the
engine under the new parent would split responsibility.

At my source checkpoint `dev-p` was in progress. The bootstrap and core had
landed, with [core commit 945becc](https://github.com/bbugyi200/snipstop/blob/945becca985b52badfa32ada4f13bc51b114c0e4/crates/snipstop-core/src/lib.rs) at the tip
I inspected. The CLI there was a scaffold. I did not find a release tag there.
A plan for a publishable repository provides no proof that a crate, a matching CLI,
or working downloadable binaries exist. Recheck all three at execution time.
The following numbers are point-in-time probes for planning. They do **not**
certify a released migrator, production editor or Mac build.

## Independent checks that affect the plan

### A migration can keep every old spelling

I copied the tracked [catalog input](https://github.com/bbugyi200/dotfiles/blob/330123250fc8393ab35eb84a2a7df89c260b9a8d/home/dot_config/sase/sase.yml) into an
isolated temporary home and called `sase_core_rs` 0.46.9's native
`load_editor_snippet_catalog`. I used the 124 authored templates and **the six
already projected macro templates** as input to a scratch Rust example calling
`compose_catalog` in the pinned Snipstop core. I assigned the scopes in the shared
study, treated the parameterized projection as an ephemeral SASE definition and
added the em dash in suffix mode. All comparisons were in memory. No personal
catalog belongs in public fixtures.

| Check | Result | What it should gate |
| --- | ---: | --- |
| Old native catalog | 248 config + 12 macro spellings | 130 originals and 130 initial-capital aliases |
| Candidate effective SASE catalog | 261 spellings, 0 diagnostics | All 260 old composed template strings byte-identical, plus `--` |
| Actual file to author | 107 global + 23 SASE | 130 static entries. The 131st effective trigger is a read-only macro projection |
| Capture candidates | 105 canonical, 209 spellings | Two global multiline fences excluded. One single-letter word and its alias are picker-only, leaving 207 direct candidates before context checks |
| Capture fields | 72 spellings with numbered fields | 36 canonical entries. Another 14 spellings in this probe had only an exit, so a nonempty stop list is a poor test for showing a field counter |

**Control experiment.** In a separate run through the old composer, raw macro content
changed **12** strings. The five simple projections add a final `$0`. The sixth
has inputs. Verify the five exact expansions including cursor placement and the
remaining macro's required/default arguments. Retain the callable macro names
where needed, for example with a thin reference to the new definition if supported
and tested. Audit `#name` callers separately from Tab triggers. Promotion alone
does not authorize silently breaking macro invocations. Remove redundant static
bodies and old projection flags, preserve the typed macro and plugin overlays.

For the real run use the landed `migrate --from-sase` in a scratch destination.
Apply the approved six semantic overrides from the `dev-p` phase 4 acceptance
recipe, including the promoted SASE-specific macro, and opt into `--add-em-dash`.
Confirm the include-zero-input setting. The classifier cannot infer intent from
plain prose. Inventory plugin, project, machine and custom write targets as well
as the base file. Compare winner, shadowed sources, aliases, calls, composed
bytes, variables, preview and cursor trace per entry. Reconcile changes since the
baseline by name and digest. Treat the counts as sample baselines and preserve newer entries.

### Test the text before and after expansion

I planned each of the 209 candidate spellings with `plan_rich_snippet_expansion`
in UTF-16, filled positive-index stops in descending offset order with either
empty text or `sample` and piped each draft to `bob capture-parse -f json`
([Bob at e4fcad51](https://github.com/bobs-org/bob-cli/blob/e4fcad51d36e2c4e694cd61ab0b10a84efcc799d/Cargo.toml), grammar 51). I checked mode, success,
item count (a missing `items` array denotes the single top-level result here),
diagnostics, outstanding needs and child count. No writes or submissions.

| Draft pattern | Cases | Result |
| --- | ---: | --- |
| Body alone, `Draft ` + body, body + ` later` | 1,254 | One task each |
| `Draft`, newline, `- ` + body | 418 | One task with exactly one child each |
| `%n ` + body | 418 | One Pomodoro note each |
| **Total** | **2,090** | **All succeeded with zero diagnostics and zero needs** |

These inputs include the four global promotions and punctuation. Repeat from the
actual JSON export and compare **body, spans, destination and item boundaries**
too. Arbitrary filled text can still carry Bob syntax. A passing template matrix
cannot guarantee every future edit.

All 209 bare trigger spellings provided a useful negative control. 208 were tasks.
**`--` alone is `pomodoro_shift`.** `--3` is also a shift, `-- x` contains both
a shift and a close, and `wait--` is prose. `🧭 @demo` yielded a route byte span
`[5,10)`. Its AppKit range starts at UTF-16 location 3. `[[My demo]]` puts
`demo` inside a link despite the preceding space. A left-boundary check alone
cannot protect it.

### The compatibility API loses information

The [landed session module](https://github.com/bbugyi200/snipstop/blob/945becca985b52badfa32ada4f13bc51b114c0e4/crates/snipstop-core/src/session.rs#L42-L159)
has two planning paths. These are direct results of the scratch Rust probe.

| Input | Result | Required behavior |
| --- | --- | --- |
| `${1:today} by $2` | Flat planner left the braced placeholder in the text, offsets `[14,14]`. Rich planner returned `today by `, first selection `(0,5)`, second `(9,0)` | Use rich plans and propagate lengths through every adapter |
| `$1` | Flat offsets `[0,0]`. Rich plan has a single field at 0 | No second pause at the same exit |
| `$2 / $1` | Rich visit locations `[3,0]`, separate exit 3. The current coalescing test checks **any** field ending at the end, and `expand_rich` stores only stops | Visit 3, 0, then 3. Only coalesce the **last visited** field if eligible |
| `abc$0` | One stop with index 0 | Place the caret, show no `1/1` badge, never manufacture a nested session |

I recorded the out-of-order reproduction on `dev-p`. Recheck at the pinned release.
The [shared fixture at this revision](https://github.com/bbugyi200/snipstop/blob/945becca985b52badfa32ada4f13bc51b114c0e4/fixtures/golden_vectors.json) has eight
expansion and three catalog examples. It has no session replay or joined-emoji
case. Rust unit tests alone cannot validate Swift. Obtain synthetic UTF-16 **event
traces** with initial selection, edits, expected text, selection, active field,
retreat, nesting, exit and cancellation after each event. Pin these alongside a
real export with schema and fixture hashes. Consumers should fail on incompatible
data. The earlier report's illustrative JSON is insufficient as a fixture.

## The parent I would give the planner

Use one parent in the planning project's store. Keep the whole tree there, even
when a worker changes another repository. In `sase-1yx`, `.4` was an `xlarge`
phase, `.4.1` its actual child epic, and `.5` its rollout sibling. Copy that
shape. Each of the three `xlarge` workers must propose **one nested epic** and
land its children through normal delegation. Include an implementation brief,
evidence, obligations and exit criteria in the parent. A link to a future plan
or a request for another independent swarm would leave the parent incomplete.

Use sibling slugs only. [The scheduler](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_core/src/bead/work.rs#L128-L160)
rejects a known open out-of-epic blocker and can treat a missing one as
satisfied. `depends_on: [dev-p]` therefore cannot enforce readiness.
Read `dev-p`'s land note and verify the material inputs in the first phase.
If still in flight, use a monitored continuation, then recheck. If a promised
contract is absent after land, own its minimal repair and rerun inside this
umbrella before distributing it. Never accept a moving branch as the contract.

| Phase slug | Size | Depends on | Accountable result |
| --- | --- | --- | --- |
| `baseline` | medium | — | Pin accepted Epic 1 revision, resolve the exit and trace checks, record candidate catalog diff, synthetic fixture pack, consumers and rollback inventory |
| `distribution` | medium | baseline | Reuse published matching core, CLI and platform builds or complete their authorized release and verify a clean install, checksums, MSRV and wire output |
| `sase` | **xlarge** | baseline, distribution | **Epic 2** builds in-process SASE integration, all authoring and migration paths, paired releases and a rehearsed cutover |
| `capture` | **xlarge** | baseline | **Epic 3** builds the portable snapshot/session and native insertion experience, with hosted Mac proof |
| `editors` | **xlarge** | baseline | **Epic 4** builds and tests the Neovim import, conflict policy, mirror retirement, documentation and terminal decision |
| `catalog-live` | medium | distribution, sase | Approve and install paired readers before activating the reviewed catalog. Verify live SASE and the one writing path |
| `capture-live` | medium | catalog-live, capture | Activate the verified app and CLI pair. Prove insertion and recovery on Mac |
| `editors-live` | medium | catalog-live, editors | Apply editor changes, check real reloads and retire the redundant mirror and instructions |
| `retire` | medium | capture-live, editors-live | Remove transitional data, temporary paths and flags at the agreed boundary. Complete publication and the upgrade/rollback guide |
| `proof` | medium | retire | Run the cross-host edit, restart, delete and rollback journey against the final revisions and record the evidence for land |

**How to run this safely.** Build against the same locked candidate in isolated
scratch homes. Capture and editor work can start with fixture generation
while distribution runs. The SASE phase waits for the released library because
its dependency must resolve outside the checkout. Never commit a workspace path. [Cargo's source and version rules](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html#multiple-locations)
support separate development and publication sources. A tag by itself does not
make a registry dependency resolvable. A missing optional tap should not block
verified archives or the required library.

Only `catalog-live` owns the shared dotfiles data change. `editors` can prepare
its patch and exercise it in a disposable home. `editors-live` owns activation
of the Lua changes. If Capture needs a dotfiles edit, put it in `catalog-live`
or serialize `editors-live` behind `capture-live`. Never race two applies.
Reserve Snipstop fixes for the baseline owner, the SASE LSP smoke fixture for
Epic 2, and shared publication for `retire`. Escalate contract changes to the
parent, regenerate the input pack and repeat affected proofs.

Each child lands with a short **rollout manifest** on the enclosing phase. Record
repository revisions, released versions, schema and fixture hashes, source and
target digests, additive changes, activation command order, opt-ins, checks with
measured results, rollback and a named owner. Keep private material out of notes.
Follow SASE’s `decisions:global-install-is-human-only` and `decisions:guarded-recipes`.
Use the `sase-1yx` split between inert builds and live gates. Revalidate the
manifest at approval time and invalidate it on drift. Route global installation,
publication requiring credentials, and disruptive updates through the appropriate
approval gates. A declined rollout leaves an explicit **built, inactive** result.
Require positive live evidence for every required consumer before claiming success. Resume from the last verified checkpoint.

### Epic 2 · SASE and the catalog

**Suggested child sequence**

1. Freeze synthetic old/new catalogs, plugin overrides, project selection,
   escaped markers, alias conflicts and helper wires. In `sase-core` keep
   SASE context, macro projection and provenance under `decisions:rust-core-required`.
   Delegate graph, expansion,
   lookup, matching modes, validation and mutation to `snipstop-core`. Keep
   project files explicit and trusted. Never discover a project overlay by
   walking an arbitrary working directory. With no opt-in, load the resolved
   user catalog plus `sase` scope. Do not silently flatten existing project
   definitions into global prose.
2. Provide one snapshot contract with revision, source, writable target,
   scope, shadow history, effective template, alias source and filter reasons.
   Overlay read-only macro projections below explicit definitions. Resolve
   aliases after precedence. Preserve `#{project}` from the prompt's warm
   display context. Test transitive calls and explicit shadows. Preserve the
   old PyO3 entry points for existing clients and add rich events or a
   versioned companion. Verify binding registration and validation tools.
3. Migrate **every** reader and writer in the table below. Retire duplicate
   parsing, hand-editing and session code once the adapters pass. Stage the
   authoring cutover on disposable catalogs, with rollback rehearsed first.
4. Pair core, Python and LSP distribution. Prove a clean environment and an
   upgrade with no borrowed virtualenv. Refresh schema, configuration,
   footprint, examples, help and migration diagnostics. Run both repositories'
   guarded checks and the real editor smoke test.

| Boundary to inspect | Specific way a partial migration fails |
| --- | --- |
| [Rust catalog](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_core/src/macro_catalog/entries.rs#L82-L144), `loader_sources.rs`, [Python catalog](https://github.com/sase-org/sase/blob/daba74c645305f9b8f86604a5452f0ddea5f0dab/src/sase/snippet/catalog.py) and editor helper | The old word validator drops suffix triggers. A flattened map loses winning and shadowed sources. Exercise shell completions, list/show/render, editor helper and TUI against one snapshot |
| [LSP cache](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_macro_lsp/src/catalog_cache.rs#L679-L744) and [merge](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_macro_lsp/src/catalog_cache.rs#L933-L949) | In the merge path helper rows win and Rust fills missing keys. Union across revisions can resurrect a deletion. Test both legacy-name policies, empty success, helper failure and old/new skew. Replace the full snapshot, key by context and revision, invalidate misses and deletes |
| [Composer](https://github.com/sase-org/sase/blob/daba74c645305f9b8f86604a5452f0ddea5f0dab/src/sase/ace/tui/widgets/_snippets.py#L114-L156), [session facade](https://github.com/sase-org/sase/blob/daba74c645305f9b8f86604a5452f0ddea5f0dab/src/sase/core/snippet_session_facade.py), [LSP conversion](https://github.com/sase-org/sase-core/blob/8203e7cd424b04031803f9305e06fecda59fe317/crates/sase_macro_lsp/src/lsp_convert.rs#L957-L980) | Word-only lookup misses punctuation. The facade discards lengths. The LSP converter escapes braced defaults. Share the rich serializer with VS Code, preserve literals and single visits, test suffix lookup explicitly, avoid treating ordinary flags as word completions |
| [Prompt snapshot](https://github.com/sase-org/sase/blob/daba74c645305f9b8f86604a5452f0ddea5f0dab/src/sase/ace/tui/prompt_catalog.py#L113-L202), `_state_init_late.py`, `macro/save_index.py` | Pending saves recompose flat maps. Current source tokens, watchers and name indexes miss the new file. Watch the parent directory and creation, rename and deletion, refresh off the UI thread, reject late results and retire pending entries on confirmation or failure |
| `snippet/mutation.py`, `macro/snippet_targets.py`, `snippet_config_yaml.py`, [prompt save](https://github.com/sase-org/sase/blob/daba74c645305f9b8f86604a5452f0ddea5f0dab/src/sase/ace/tui/actions/agent_workflow/_prompt_bar_save_macro_snippets.py), panel write/delete, CLI `add/delete` | A forgotten writer can recreate old keys. Test conflict, dry run, alias edits, rename with inbound calls, read-only projections, delete revealing a legitimate lower layer, and an actionable rejection of ambiguous legacy `--target` or `--all` |

**Authoring should teach where the text goes.** Preserve `gt` (author), `gT`
(browse) and `gX` (save from prompt). Keep the macro half of `gX` intact.
Use a single focusable scope field with the destination path visible in details.
Existing entries retain scope. For new entries suggest Global for portable prose,
SASE for directives, project requirements or prompt-only calls. Recompute after
composition. Preserve an explicit choice and explain a blocked save inline.

```text
greet       Global ▾                     Capture ✓  ·  1 field
Hello, [name]                            Tab moves to the field
```

A global multiline fence should read “Global · Capture skips multiple lines”.
A macro row should read “Macro · read only” and offer navigation to its source.
Use words as well as color. Keep the body, caret and scope on a stale-write error.
Show changed source, Reload and Review diff. No silent force overwrite.

**Pairing matters.** Follow the [source pin and release process](https://github.com/sase-org/sase/blob/daba74c645305f9b8f86604a5452f0ddea5f0dab/docs/contribute/rust-backend.md#the-ci-source-revision-pin).
When working from `+dev`, open `sase` and `gh:sase-org/sase-core` through the
repository skill. Land core first, explicitly verify the pushed commit is
contained by `sase-core-revision.txt`, and build the extension from the selected
checkout (`SASE_CORE_DIR` where supported). Verify the actually imported
binding and wire. The automatic linked-repo pin update in a SASE-hosted turn
cannot be assumed from a different host. `dev-6` documents the stale wheel risk.
Leave the published `sase-core-rs` requirement and lockfile ratchet to release
automation. Test a clean published pair before live use.

### Epic 3 · Bob Mac Capture

**Suggested child sequence**

1. Put resolution, decoding, validation and session replay in portable
   `CaptureCore`. Use a configured executable or known installation paths,
   with no login shell. Run `snipstop export --profile capture --format json --offsets utf16`
   off the main thread at launch, settings Recheck, relevant parent directory
   changes and on re-show if dirty. Bound bytes and time, use one outstanding
   refresh and let the newest generation win. No per-key subprocess or file I/O.
   Keep the Swift target free of Rust linkage and a second template or Bob parser.
2. Validate version, profile, revision, mode, unique trigger keys and canonical
   links, multiline exclusion, field indexes, range endpoints and exit before
   swapping an immutable snapshot. Reject overflow, mid-surrogate offsets and
   malformed selections. Test combining marks and joined emoji. A draft already
   using a plan keeps its anchors on catalog refresh. A card anchored to an old
   selection, draft or revision must revalidate before insertion.
3. Integrate the key router, session and undo in AppKit. Add the picker and
   accessibility labels. Preserve panel height and the draft's eye line.
4. Prove hosted behavior and performance before distribution. Update the
   keyboard guide, Edit menu, leader hint, settings diagnostics and help.

**One editing rule.** Existing higher-priority UI owns its keys. At the
[existing router](https://github.com/bobs-org/bob-mac-capture/blob/5b154396f2b939c34273796d7820bb1c8e5da1f7/Sources/BobMacCapture/CaptureKeyCommandRouter.swift#L989-L1020)
leave marked text, armed type leads, record cards, active completions and reopen
chips intact. At [editor assist](https://github.com/bobs-org/bob-mac-capture/blob/5b154396f2b939c34273796d7820bb1c8e5da1f7/Sources/BobMacCapture/CapturePanelController.swift#L1770-L1785)
try an exact eligible expansion, including a child inside the current field,
then field navigation, then existing bullet indent and normal focus traversal.
Shift-Tab respects record routing, otherwise retreats, consumes at field one,
then outdents only when there is no session. A selected default is a field to
advance, never a new literal trigger. Do not accept fuzzy matches directly.

Use `direct_tab` plus a collapsed caret, left **and** right prose boundaries
and an exact-current-draft semantic span veto. Reuse Bob's byte-to-text range
conversion. Block sigils, link components, paths and current nonprose targets.
While parsing lags, allow unambiguous ordinary prose and decline ambiguous
contexts such as an unfinished link or quoted route. Do not infer `#{project}`
from routes. The picker offers deliberate insertion into prose, with no bypass
of IME or protected range checks. No stale parser result authorizes an edit.

**Special case for the em dash.** Keep the [existing tested Tab gesture](https://github.com/bobs-org/bob-mac-capture/blob/5b154396f2b939c34273796d7820bb1c8e5da1f7/Tests/BobMacCaptureTests/BobMacCaptureTests.swift#L4532-L4576)
for standalone `--` and ordinary suffix use. Only that explicit edit turns it
into `—`. Preserve bare Return's Bob meaning and never rewrite on typing, blur,
preview or submit. Protect counted operators and chains, including the caret
between `--` and `3` in `--3`. Test with and without the binary. On a valid
snapshot honor its mode, allowlist and deliberate removal, including an empty
catalog. Never silently add a disabled entry back. Retain the built-in dash
when the binary is absent. For a transient failed refresh keep the last good
same-source snapshot visibly stale in settings, offer Recheck, and distinguish
a missing first install from invalid configuration. Clear on a deliberate
source change. Keep error chrome out of the draft.

**A quiet insertion experience.** `Ctrl-G S` or Edit → Insert Snippet… opens
a five-row card in the auxiliary slot. Rank exact trigger, prefix, then body.
One row per canonical entry, but typing the capitalized spelling previews and
inserts that variant. A preview renders defaults or empty fields, with no
literal markers. The card owns Return and Tab and never submits the draft.
Escape closes it without moving the selection.

```text
Insert Snippet…                                   gre
› greet     Hello, [name]                      1 field
  greet2    Hello, [name] from [team]         2 fields

↑↓ Choose       ↵ Insert       Esc Cancel
```

Use the existing text view's replacement path with undo coalescing broken on
both sides. Immediate Undo restores the literal trigger and original selection
in one step. Redo, nested insertion and edits must either restore valid anchors
or safely clear them. Apply each edit delta exactly once. Show `⇥ 1/2` only for
positive fields and announce “Field 1 of 2” to accessibility. Consume the final
jump once. Test the depth cap of eight, changing a selected default, a nested
field before an outer exit and a no-field child. Leaving the active range ends
navigation. Escape outside the card hides the panel and preserves the same
draft's session. Discard, stash, submit success or replacing the draft clears
it. A failed submission preserves edits.

**Acceptance.** Respect Bob's `decisions:mac-capture-is-a-thin-client` and
`decisions:capture-keystrokes-have-latency-budgets`. Compare before/after on
the same Mac with `scripts/dev/bench_capture` and `Scripts/capture-perf-report`,
adding expansion signposts. Require warm insertion and local filter p95 ≤16 ms,
menu keystroke ≤50 ms, hotkey ≤60 ms, picker first open ≤100 ms and settled
preview ≤150 ms. A budget miss or >20% regression blocks landing. Keep the
other frozen lanes green. Follow [Capture's build rules](https://github.com/bobs-org/bob-mac-capture/blob/5b154396f2b939c34273796d7820bb1c8e5da1f7/AGENTS.md).
Run `just portable-check`, scratch bundle and test typecheck when available,
`just docs-check`, `Scripts/macos-ci-check` before landing and monitor the
exact pushed SHA's macOS Build and hosted tests. Portable green alone cannot
certify AppKit, undo or layout.

### Epic 4 · Neovim, mirror retirement and the terminal decision

**A concrete change to the shared proposal.** In a clean headless Neovim
0.13.0 process with [LuaSnip 8f449f0](https://github.com/L3MON4D3/LuaSnip/blob/8f449f085441b134cc7c14f7b4cb55b881f6871a/lua/luasnip/loaders/from_vscode.lua#L598-L646),
I gave `lazy_load` a directory containing just one `.code-snippets` file.
It registered zero rows. `load_standalone` loaded the same file, restricted a
scoped row to Markdown and YAML and exposed the unscoped control in `all`.
With libuv enabled an atomic replacement removed the old trigger and loaded the
new one. Explicit reload did not duplicate it. Writing `{}` and reloading
cleared it. This tests the loader only. The configuration tracks LuaSnip v2,
so rerun against the installed version and full completion stack.

**Suggested child sequence**

1. Inventory actual behavior. The [shared Lua function](https://github.com/bbugyi200/dotfiles/blob/330123250fc8393ab35eb84a2a7df89c260b9a8d/home/dot_config/nvim/lua/bb_utils/_snip_utils.lua)
   constructed 61 triggers in my headless run. Against the proposed globals,
   30 overlap, three others match SASE-only names and 28 are local. Comparing
   LuaSnip docstrings with the native templates after normalizing simple braced
   empty fields and one trailing `$0` flagged seven of the 30 for review.
   This is a screening test. It misses dynamic behavior. Both code fences pass
   a text comparison yet support wrapped visual selections.
2. Build a host projection of `snipstop export --format vscode` in a user-only
   cache. Emit the `scope` field for the four actual users of the function,
   `markdown,yaml,codecompanion,bugged`. Never load personal prose into every
   buffer. Omit the reserved local conflicts before registration. Preserve
   visual fences, selection helpers, choice nodes, autosnippets, editor-only
   entries and the existing priority-1001 `--` fenced section. Offer the em
   dash under an explicit alternate or picker. Give intentionally different
   prose distinct names. Retire equivalent copies only after proving parity.
   For SASE-only collisions route prompt buffers through SASE completion,
   and rename or remove conflicting local copies with a documented decision.
3. Register once in [the plugin setup](https://github.com/bbugyi200/dotfiles/blob/330123250fc8393ab35eb84a2a7df89c260b9a8d/home/dot_config/nvim/lua/plugins/luasnip.lua),
   keep the existing Lua loader and [completion order](https://github.com/bbugyi200/dotfiles/blob/330123250fc8393ab35eb84a2a7df89c260b9a8d/home/dot_config/nvim/lua/plugins/cmp.lua#L225-L254).
   After generating and validating the scoped file, register it once.

   ```lua
   require("luasnip.loaders.from_vscode").load_standalone({
     path = export_path,
     lazy = true,
     fs_event_providers = { autocmd = true, libuv = true },
   })
   ```

   Refresh asynchronously on first relevant buffer, revision change and
   FocusGained or explicit reload. Use a debounced directory watch with a
   generation check, serialize concurrent publishers and atomically replace
   only on validated success. Keep a last-good cache with one actionable
   warning on failure. A successful empty export must clear obsolete entries.
   Never shell out on Tab. Do not rely solely on a dotfiles hook or CLI
   post-write hook, since a library writer or hand edit bypasses it.
4. Test repeated fields, escapes, aliases, composed calls, default selections,
   literal dollars, reload without duplicates, unavailable binary, unrelated
   filetypes, visual wrap, Tab and Shift-Tab. [VS Code links repeated
   indexes](https://code.visualstudio.com/docs/editing/userdefinedsnippets#_tabstops).
   Emit just the first editable occurrence and literal later defaults to match
   Snipstop. Check the [SASE Neovim smoke fixture](https://github.com/sase-org/sase-nvim/blob/b0b48f43e63c6be6c2d117d2c8cbe1f815176df9/tests/lsp_snippet_smoke.lua#L156-L200)
   under Epic 2's paired release. It seeds the old config and checks source
   metadata. Verify the prompt client and LuaSnip do not each offer the same
   completion.
5. Prepare the instruction retirement and guide. I found **five** identical
   tracked files under `home/dot_config/sase`, named `AGENTS.md`, `CLAUDE.md`,
   `GEMINI.md`, `OPENCODE.md` and `QWEN.md`. Verify provenance before editing.
   The parent planner should invoke `/sase_memory_write` and carry the
   appropriate explicit decision for each canonical note, quoting the
   now-obsolete mirroring requirement in `corrects` where applicable. Trace
   generated copies to their source and regenerate. Resolve legacy standalone
   copies through the authorized cleanup. Verify none still instruct an agent
   to hand-mirror. If declined, record exactly what remains. Do not treat
   general plan approval as permission to edit generated instructions.

**Terminal decision.** Close the requested evaluation inside Epic 4. My default
is to skip a second interactive browser. Test discovery, preview, graph,
copy and editing from a clean terminal using the shipped CLI, with no TUI
installed. Fix missing essentials there. Build `browse` within this child
only if explicitly selected for an unmet interactive need. A fourth interface
would add key handling and release work without improving the migration proof.

## Cutover, failure and the definition of done

1. **Rehearse in a disposable home.** Test legacy-only, both files, new only,
   missing, valid empty, malformed, project opt-in and alternate XDG paths.
   Verify names and ordering with a repeatable migration diff, no overwrite,
   comments, keep-sorted blocks, YAML-sensitive names, and call-site rewrites.
   Launch two writers from one digest. Exactly one may commit, the other must
   retain its draft and report conflict. A check-then-rename race needs a lock
   around reread, validation and replacement. Test failure after source write
   but before apply, before any destructive change.
2. **Switch readers before retiring data.** Check all participating clients
   can open the new catalog and stop old writers for the transition. Retain a
   rollback copy and source revision. Commit the reviewed plain catalog in
   dotfiles with `settings.chezmoi: true` for this installation. Keep the public
   default false. Verify the actual resolved source and applied target on each
   platform. Keep deployment gates ahead of any dotfiles commit with automatic
   apply effects. Account for the checkout's required post-commit update in
   the approved rollout. Runtime saves use only
   [targeted chezmoi apply](https://www.chezmoi.io/reference/commands/apply/).
   A template, divergent target or unavailable source calls for a clear
   refusal. After partial success say “Source saved · apply failed” and retry
   the apply after verifying the digest. Do not silently create a second copy.
3. **Make authority exclusive.** When enabled, a missing, broken or explicitly
   empty new catalog must never trigger a merge with legacy data. Report old
   keys via `sase doctor` and a one-time hint for one transition release.
   Offer an exact migration preview to legacy-only users before switching them.
   Remove `ace.snippets`, `ace.snippet_config_path`, redundant projections,
   schema entries and writes. If old behavior must remain reachable during
   upgrade, follow SASE's `sase_flags.md` sunset procedure with both states
   tested, new behavior enabled and removal owned by `retire`. Remove temporary
   beta scaffolding on land. A permanent scope preference belongs in config.
   Have the parent wait for the transition release and verify cleanup with an
   upgrade test. Avoid a permanent background process or a second sync protocol.
4. **Recover without losing later edits.** Disable the failed adapter first.
   For a Capture failure preserve drafts and revert its application snapshot.
   For Neovim revert the loader and restore its tested prior definitions.
   For a shared catalog failure freeze writes, compare recorded digests,
   preserve all post-switch edits and reconcile them before restoring a
   paired old reader and old data. Never blindly overwrite a newer source.
   Recheck the restore and repeat the failed gate. Unavailable hardware,
   incompatible packages, failed approvals and incomplete installs remain
   visible blockers to a live claim.
5. **Finish the public material.** Give the canonical integration overview
   reciprocal links from the implementing docs and public research index
   following `public_research_links.md`. Add newly covered public repositories
   to the dev README, check anchors and formatter results, and keep synthetic
   examples in public tests. This dated planning note is separate from the
   canonical feature documentation.

### Parent acceptance script

Use a disposable shared catalog and actual installed clients. Save
`greet → Hello, ${1:team}!` via `gt`. Verify one row, alias preview, selected
default and exit in SASE, LSP, Capture and the intended Neovim buffers. Edit
the greeting with the CLI while a draft is active. The next expansion sees
the revision and the existing draft retains its text and selection. Make a
stale SASE save and confirm no lost update. Move the definition to SASE
scope and confirm Capture and ordinary Markdown lose it. Move it back,
rename it through a caller, then remove both. Restart every client.
Neither spelling, obsolete caller nor cached menu item may reappear.

Exercise one global multiline fence, one transitively project-bound call,
one typed macro and one invalid edit. Record pass/fail by reader and revision,
the Mac timings, one rollback rehearsal, the installed versions and any
explicit exception. Parent land verifies every nested child and rollout,
including the post-transition cleanup. No independent “finish migration”
epic should be needed.

## Recommended solution

Approve **one umbrella with three nested `xlarge` phases**, SASE, Capture and
editors. Freeze a tested rich contract from `dev-p`, let all three integrations
build against it, and switch the shared authoring source exactly once. Preserve
what people already mean by Tab in each editor. Require a live edit and deletion
to survive refresh and restart everywhere before calling the migration complete.
