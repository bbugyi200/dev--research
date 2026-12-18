# Finish the snipstop migration with one umbrella and two child epics

**Research question.** What remaining epics complete the snipstop migration, and how should one umbrella plan nest them so the work is intuitive to use, reliable to roll out, and pleasant in the editor?

**Recommendation.** Propose one `+dev` umbrella epic that finishes the migration. Give it two `xlarge` phases, and no others. Each of those phases plans and lands one child epic: first the SASE engine cutover, then Bob Mac Capture. Put the catalog switch, the Neovim mirror, the public research links, and the Mac install on smaller phases of the same umbrella. Leave `dev-p` (v0.1.0) where it is. It is already running, and nesting it again would start a second copy of the same repository.

This is a good use of the `sase-1yx` shape. The migration has a build track that must stay inert, and a live track that changes what Tab does. It is a bad idea to promote every follow-up from the v0.1.0 plan into its own child epic. Neovim and the optional terminal browser are not `xlarge`, and a standalone browser is not part of finishing the migration.

![What has to finish before Tab uses the shared catalog?](snipstop_migration_epics__grk.order.png)

*Figure 1. An arrow means the source phase must finish before the target starts. The thick path is the one that changes SASE Tab. Dashed boxes are phases this umbrella still has to create. v0.1.0 is the running predecessor. (Mermaid CLI 12.0.0, PDF-mirroring config; 523.7 × 846 px, fit 100%.)*

```mermaid
---
title: "What has to finish before Tab uses the shared catalog?"
accTitle: "Snipstop migration phase order"
accDescr: "The in-progress v0.1.0 epic feeds a contract check. The engine child then unlocks the SASE catalog gate and, in parallel, the Capture child. Capture goes live only after both. Public links and Neovim are small side phases."
config:
  flowchart:
    rankSpacing: 20
    nodeSpacing: 14
    wrappingWidth: 168
---
flowchart TB
  PRE["`**v0.1.0**<br/>already running`"]
  CONTRACT["`**Contract**<br/>small check`"]
  LINKS["`**Public links**<br/>small side phase`"]
  ENGINE["`**Engine child**<br/>xlarge epic`"]
  CATALOG["`**Catalog gate**<br/>SASE Tab switches`"]
  NVIM["`**Neovim**<br/>small, after catalog`"]
  CAP["`**Capture child**<br/>xlarge epic`"]
  CLIVE["`**Capture live**<br/>Mac Tab switches`"]

  PRE ==>|"tag or SHA"| CONTRACT
  CONTRACT -->|"docs exist"| LINKS
  CONTRACT -->|"schema frozen"| ENGINE
  ENGINE ==>|"reader proved"| CATALOG
  ENGINE -->|"vectors stable"| CAP
  CATALOG -->|"file moved"| NVIM
  CATALOG -->|"catalog present"| CLIVE
  CAP -->|"code landed"| CLIVE

  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3

  class ENGINE focus
  class ENGINE proposed
  class CAP focus
  class CAP proposed
  class CATALOG outcome
  class CATALOG proposed
  class CLIVE outcome
  class CLIVE proposed
  class PRE muted
  class CONTRACT muted
  class CONTRACT proposed
  class LINKS muted
  class LINKS proposed
  class NVIM muted
  class NVIM proposed
```

---

## Verdict

Build the umbrella now, in `+dev`, with `child_plans` defaulting to auto-approve. The two child epics are the only pieces too large to plan inside the umbrella itself.

| Phase | Size | What it is | Depends on |
| --- | --- | --- | --- |
| `contract` | `small` | Wait until `dev-p` closes, then record the landed wire contract | — |
| `links` | `small` | Public research links for the design report | `contract` |
| `engine` | `xlarge` | Child epic: SASE and `sase-core` call `snipstop-core`, behavior unchanged | `contract` |
| `catalog` | `medium` | Gate that moves the live catalog and switches SASE Tab | `engine` |
| `neovim` | `small` | Point LuaSnip at the VS Code export and retire the hand mirror | `catalog` |
| `capture` | `xlarge` | Child epic: Bob Mac Capture expands the shared catalog | `engine` |
| `capture-live` | `small` | Gate that installs the binary and turns Capture Tab on | `capture`, `catalog` |

`links` runs beside `engine`. `capture` runs beside `catalog` and `neovim`. Capture's live switch waits for both the Capture child and the catalog gate, because a Mac install with no catalog file should keep today's em dash and nothing else.

Seven phases puts the umbrella's land agent on the big-epic lander. That is a real consequence of the rollout gates. Do not add phases to reach the threshold, and do not delete a gate to avoid it.

---

## Where the work stands

Verified 2026-12-18 against the checkouts opened for this report.

**`dev-p` is in progress and must stay the predecessor.** Its bead is "Ship bbugyi200/snipstop v0.1.0 shared snippet engine and CLI". Phase `dev-p.1` has closed. The repository `bbugyi200/snipstop` at `945becca985b` contains the extracted engine and `fixtures/golden_vectors.json` (`schema_version` 1, 8 expansion cases, 3 catalog cases). The CLI crate is still a help stub (`crates/snipstop/src/main.rs` parses clap and prints help). Config loading, the atomic YAML editor, `export`, `migrate`, Diátaxis docs, CI, and release automation are the open remainder of `dev-p` (`dev-p.3` through `dev-p.5` at the time of this read). The umbrella's first phase waits for that remainder. It does not reimplement it.

**The engine copy in `sase-core` is still the old one.** At `8203e7cd424b`, `snippet_catalog.rs` (1,099 lines), `snippet_session.rs` (1,242), and `snippet_variables.rs` (216) are still in tree, and `rust-version` is `1.89`. About 22 Rust files under `crates/` mention that engine, including `macro_catalog/loader_sources.rs` (`load_user_snippets`) and the macro LSP's catalog cache. `sase` at `daba74c64530` still has its own reader and writer: `src/sase/snippet/` plus `snippet_config_yaml.py` and `snippet_targets.py` are 3,187 lines. `sase-core-revision.txt` pins `1185cadcd98db09adf8b8440192869423dfce309`. Both readers have to move in one child epic. A Python-only switch leaves the Rust loader and the LSP serving deleted entries. `decisions:rust-core-required` also forbids a second implementation and a backend dispatcher.

**The live catalog is still in chezmoi.** `home/dot_config/sase/sase.yml` at chezmoi `330123250fc8` holds 124 `ace.snippets` entries. The Neovim mirror is `home/dot_config/nvim/lua/bb_utils/_snip_utils.lua` (440 lines). `home/dot_config/sase/AGENTS.md` still orders agents to hand-copy every `sase.yml` snippet into that Lua file. The v0.1.0 plan already records the accepted partition (global entries, `scopes.sase`, multiline fences excluded from the Capture profile, parameterized macros left on the SASE overlay). This report does not repeat trigger names. Public beads, plans, gates, and commits should carry counts and hashes, not catalog bodies.

**Capture's snippet feature is the em dash and nothing else.** `bob-mac-capture` at `5b154396f2b9` keeps `CaptureSnippetResolver.swift` (71 lines) in the AppKit target. Its catalog is one suffix: `--` becomes `—`. `Package.swift` still builds `CaptureCore` on Linux (`just portable-check`). `CaptureKeyCommandRouter.swift` is 2,154 lines. Tab already has a job: type-expansion, then the em dash, then bullet indent. Shift-Tab outdents. Ctrl-G is a one-key leader whose footer documents `U` for line case. Any snippet session has to join that chain. `docs/keyboard.md` is the contract the Capture child updates.

**Golden vectors are not yet a session script.** `golden_vectors.json` checks planned text, stop offsets, exit coalescing, placeholder defaults, UTF-16 emoji offsets, and catalog diagnostics. The Rust tests also drive `expand_rich`, `apply_edit`, `advance`, and `retreat`, but those steps are not in the JSON file. A Swift session cannot share them until the fixture grows a session section. That growth belongs to the Capture child, in the snipstop repo, before Swift code is written. It should not reopen `dev-p` if `dev-p` has already closed.

**There is already a `snipstop` SASE project.** Nesting still belongs in `+dev`. A child epic proposed from a phase becomes `<phase-id>.1` in the parent's store. `depends_on` names only sibling phases. An umbrella in `+dev` can open `snipstop`, `sase`, `sase-core`, `chezmoi`, and `bob-mac-capture` through `sase repo`. It cannot parent a `sase-*` or `bob-*` epic. `dev-p` already established that `+dev` is the clan that builds this repository. Splitting the follow-ups across project trackers would make the nesting the user asked for impossible.

---

## Why this shape

`sase-1yx` (`plan:202612/bob_loop_umbrella.md`) is the right pattern for a specific reason. Each `xlarge` phase plans a child epic and lands it inert. A later small phase is the only place behavior turns on, and it reads a rollout manifest the child left behind. Snipstop needs that split because the dangerous moment is not "Rust code compiled". The dangerous moment is "Tab in the editor Bryan uses all day reads a different file".

The v0.1.0 plan's follow-up list is the right work and the wrong packaging:

1. Rewire `sase-core`, `sase`, and the chezmoi catalog.
2. Integrate Bob Mac Capture.
3. Retire the Neovim mirror, add public research links, and maybe build `snipstop browse`.

Item 1 is two different risks glued together. The code rewire can land while `ace.snippets` is still the file on disk, if the new engine is the thing that reads it. The file move is the live switch and belongs in a gate. Item 3 is three small jobs. Public links can land as soon as v0.1.0's docs exist. Neovim should follow the catalog move so two agents do not edit chezmoi at once. A ratatui browser is a new product surface beside `snipstop list`, SASE's `gT` panel, and Capture's insert card.

`xlarge` means the worker will author an epic plan because the work cannot be planned honestly in one sitting (`sase_sizes.md`). The engine rewire qualifies: two languages, the LSP test matrix, a revision pin, and a parity proof. Capture qualifies: a UTF-16 session machine, a 2,154-line key router, a footer, a card, Linux portable tests, and a Mac latency gate. Neovim, research links, and the catalog move do not qualify. Making them `xlarge` so that every follow-up is a child epic would invent planning work.

### What I would refuse

- A second v0.1.0 epic, or a child that "finishes" `dev-p`.
- Four peer epics with no parent. The catalog move, the SASE pin, and the Capture fallback have an order, and a parent is the only bead mechanism that can hold that order.
- Starting the Capture child before the engine child has passed parity. Capture does not import the Rust crate, but it clones the session machine in Swift. Engine bugs should be fixed in snipstop, then reflected in the golden file, while there is still one implementation.
- A SASE feature flag that switches engines. `decisions:rust-core-required` rejects a dispatcher and a Python fallback. `sase_flags.md` is for a temporary branch of one behavior, and removing a flag deletes the off branch. An engine flag would preserve the off branch on purpose. File presence is the switch, described below.
- Blocking the migration on crates.io trusted publishing or a Homebrew token. Those are human follow-ups already named by the v0.1.0 plan. `sase-core` can pin `snipstop-core` by git revision at the contract SHA. The Mac binary is installed only in `capture-live`, through a gate, because `decisions:global-install-is-human-only` covers replacing a global tool and the same courtesy should apply to the editor's expander.
- Putting live trigger text, vault paths, or host inventory into the umbrella plan, its beads, its gates, or snipstop's tree. The acceptance check stays a count and a hash.

---

## Frozen product calls

These come from the approved `dev-p` decisions and from `decisions:rust-core-required`. The umbrella restates them so a child planner does not reopen them.

- Repository, crates, and binary: `bbugyi200/snipstop`, `snipstop-core`, `snipstop`. YAML 1.2 at the XDG `snippets.yml` path. SASE-only triggers live in `scopes.sase`.
- Zero-input prose macros are promoted by `migrate`. Parameterized macros stay on SASE's read-only overlay.
- Capture's default tab mode is `all`, behind the prose guard. Multiline fences stay global and are filtered out of `--profile capture`. `--` to `—` is `match: suffix` in the catalog, and the hardcoded em dash remains the zero-install fallback.
- Capture keeps a pure-Swift session over a warm UTF-16 JSON snapshot. No Rust target in `Package.swift`. Escape hides the panel and keeps the session with the draft. `#{project}` is not inferred from a route in this migration.
- One snippet engine. SASE calls it in process through `snipstop-core`. Python does not grow a new YAML editor. The existing `snippet_config_yaml.py` writer is deleted in the engine child once `snipstop-core` exposes the atomic editor the v0.1.0 plan puts there.
- MSRV stays `1.89` so `sase-core` can depend on the crate directly.

The mental model the child plans should protect is small enough to say in one breath. One file. Global snippets, plus named scopes. A host may refuse a snippet it cannot express (Capture refuses multiline and unresolved variables). A host may not keep a private copy of a snippet it can express.

---

## Rules every phase inherits

1. **Stay `+dev`.** Open other repositories only with `sase repo`: `snipstop`, `sase`, `sase-core`, `chezmoi`, `gh:bobs-org/bob-mac-capture`. Do not launch a worker in those projects' bead stores.
2. **`dev-p` is read-only from here.** The contract phase may wait on it and read it. No phase notes, retitles, or reopens that bead.
3. **Re-verify the contract before planning a child.** `dev-p`'s open phases were moving on the day this was written. Each `xlarge` planner reads the contract note and the landed snipstop SHA before it writes a plan. If `export` or `migrate` disagrees with this brief, the plan follows the landed code and records the difference.
4. **Land inert.** The engine child leaves machines reading `ace.snippets` through the new engine. The Capture child leaves the em dash in place when the binary or the snapshot is missing. Chezmoi enablement, global installs, and deleting `ace.snippets` happen only in `catalog` or `capture-live`.
5. **Public text stays structural.** Gates and bead notes print counts, SHAs, and digest prefixes. They do not print snippet bodies.
6. **No SASE memory edits inside a child epic.** Retiring the Lua mirror mandate is the `neovim` phase, and that phase uses `/sase_memory_write` because `home/dot_config/sase/AGENTS.md` is agent instruction text. If the skill requires a question, the phase's gate is that question.
7. **Checks are each repo's own.** `just check` in snipstop, `sase`, and `sase-core` goes through `sase tool run` (`decisions:guarded-recipes`). Capture's Linux proof is `just portable-check`. The Mac signpost run is `capture-live`, not a Linux worker pretending to be AppKit.
8. **No-commit phases say so.** `contract`, both `xlarge` phases, and `capture-live` may leave the `+dev` tree clean. `links`, `catalog`, and `neovim` commit the repos they actually change.

### Rollout manifest

Each `xlarge` phase ends with this note on its own bead. The following gate phase takes the note as its input and does not rediscover the install.

```text
ROLLOUT MANIFEST · <engine|capture>
snipstop:  <sha>
sase-core: <sha>          # engine only
sase:      <sha>          # engine only
capture:   <sha>          # capture only
pin:       git rev or version the consumer build uses
hash:      catalog digest algorithm and prefix, no bodies
install:   ordered steps, and which ones are gated
enable:    the file or default that changes Tab
live test: commands, expected counts, pass rule
rollback:  chezmoi revert first, previous install second
```

---

## Phase briefs

### 1. `contract` · small · `expect_commit: false`

Wait with `/sase_monitor` until `dev-p` is closed. Then, on snipstop `main`, confirm all of the following and write them on this bead. If any item is missing, the phase stops with a failed note that names the gap. It does not patch snipstop.

- `snipstop migrate --from-sase` and `snipstop export` exist, including `--profile capture --format json --offsets utf16` and `--format vscode`.
- `schema_version` is still 1. The 8 expansion cases and 3 catalog cases still match, or the note lists the new case names.
- The atomic editor lives in `snipstop-core`, not only in the CLI binary.
- `just check` is green at the recorded SHA.
- A release tag if one exists. A git SHA is enough to unblock `engine`. Publishing to crates.io is recorded as done or still waiting, and waiting does not fail the phase.

### 2. `links` · small · depends on `contract`

Run the `public_research_links.md` checklist for the design report already in this research repo (`202612/snipstop_shared_snippet_engine/`). Link the collection overview from the research index, the snipstop README, and the dev README. Do not link this planning report. It is process history. The phase touches documentation only.

### 3. `engine` · xlarge · depends on `contract`

**What the user gets when the child lands, before the gate.** SASE still expands today's `ace.snippets`. New code is on the pin. Nothing in chezmoi has moved. `sase doctor` can say that the shared file is not in place yet, as a notice.

**Fence.** `sase-core`, `sase`, and a git-rev dependency on snipstop. No chezmoi edit. No Capture edit. Tracker: the child epic's parent is this phase.

**The child plan has to cover these seams.** The child planner breaks them into phases a single agent can land. The umbrella does not pre-author that plan.

1. Depend on `snipstop-core` at the contract SHA, MSRV `1.89`.
2. Add one legacy importer. When `snippets.yml` is absent, build the in-memory catalog from `ace.snippets` and from the zero-input prose macros `migrate` would have promoted, by calling the same classification the CLI uses. When `snippets.yml` is present, do not merge `ace.snippets` into it. Merging is how deleted entries come back.
3. Point writes at whichever file is currently authoritative. Before the gate, the TUI's `gt` / `gT` / `gX` path and `sase snippet` still write the legacy file. After the file exists, they write only `snippets.yml`, through `snipstop-core`'s atomic editor. Delete `snippet_config_yaml.py` in this child. A second comment-preserving writer will drift.
4. Replace `load_user_snippets`, the macro LSP cache, and Python `sase.snippet.catalog` with that one reader. Delete `snippet_catalog.rs`, `snippet_session.rs`, and `snippet_variables.rs` from `sase-core` once callers use snipstop's `plan_snippet_expansion` and session API. Keep the parameterized-macro overlay in SASE.
5. Prove parity in the agent checkout: a digest of rendered expansions for the live catalog matches the pre-change digest. Store the algorithm and the prefix on the bead. Synthetic fixtures cover scopes, `#[a__b]` as a literal trigger, transitive `required_vars`, and coalesced exits.
6. Move `sase-core-revision.txt` past the `sase-core` commit. Leave the global `sase` install to the catalog gate.

**Exit.** `just check` is green in `sase-core` and `sase`. The old snippet modules are gone. A fixture with only `ace.snippets` expands. A fixture with both files ignores `ace.snippets`. The rollout manifest is on this phase bead.

### 4. `catalog` · medium · depends on `engine`

This is the SASE live switch. One gate, one chezmoi change, this order:

1. Read the engine manifest. Refuse to continue if the pin SHAs are not the ones about to be installed.
2. Install the new `sase` and `sase-core` through the gate. `ace.snippets` is still the file. Recompute the catalog digest. It must match the manifest prefix. If it does not, stop and roll back the install. Do not edit chezmoi.
3. Apply one chezmoi change: add `snippets.yml` produced by `migrate`, remove `ace.snippets` and the promoted macro `snippet:` entries, leave parameterized macros in place. `settings.chezmoi` follows the v0.1.0 default for the personal file (enabled in dotfiles, default off for everyone else).
4. Recompute the digest. It must match again. `sase doctor` is clean. `check --profile capture` reports only the expected multiline exclusions, as a count.

**Rollback.** Revert the chezmoi change first, so `ace.snippets` is back and `snippets.yml` is gone. The importer then serves the old file. Revert the `sase` install only if the digest failed before the file move.

The importer stays after this gate so that rollback works. The land agent files a follow-up to delete it on the next minor, after this gate has stayed live. That follow-up is not a third child epic.

### 5. `neovim` · small · depends on `catalog`

In chezmoi, load `snipstop export --format vscode` through LuaSnip's VS Code loader. Remove mirrored static entries from `_snip_utils.lua`. Keep a Lua snippet only when it has no catalog trigger, and name that keeper in the phase note as a count plus a reason, not as a body. Remove the hand-copy mandate from `home/dot_config/sase/AGENTS.md` through `/sase_memory_write`. This phase starts only after `catalog` has committed, so the two chezmoi edits cannot collide. A LuaSnip failure rolls back this phase's chezmoi commit and leaves the SASE catalog where the gate put it.

### 6. `capture` · xlarge · depends on `engine`

**What the user gets when the child lands, before the gate.** Capture on a machine with no `snipstop` binary is today's editor: Tab still turns `--` into `—`, then indents, and Shift-Tab still outdents. No dialog.

**Fence.** `bob-mac-capture`, plus a fixture-only change in snipstop if the golden file has no session section. No chezmoi edit. No `sase` edit.

**Experience bar.** The child plan designs to this. The Linux tests can prove the session. The Mac gate proves the feel.

- Tab joins the existing chain. A prose-safe trigger expands. Otherwise `--` still becomes `—`. Otherwise the bullet indents. A snippet session must not swallow indent for ordinary lines.
- Shift-Tab retreats a stop during a session and outdents when there is no session.
- One expansion is one undo group. Stop navigation does not push extra undo entries.
- The footer shows a quiet `⇥ 1/N` while a session is active, using the same footer language as the Ctrl-G hint. It is not a modal and it is not a second status bar.
- Ctrl-G then `S` opens an Insert Snippet card: search, trigger, one-line preview, Return to insert and arm stops. `U` stays line-case. Escape closes the card if it is open, otherwise it hides the panel and keeps the session with the draft, which is the settled Escape call.
- Refresh runs off the keystroke path. A failed refresh keeps the last good snapshot. A missing binary or a missing file uses the built-in em dash only.
- Single-letter word triggers stay off direct Tab, matching the accepted Capture guard. The card can still insert them.
- Copy in the card and the footer uses trigger names and "Insert Snippet…". It does not narrate the sync.

**Build order inside the child.**

1. If `golden_vectors.json` has no session script, add one that replays the cases `golden_vectors.rs` already runs in Rust (`expand_rich`, placeholder lengths, `apply_edit`, `advance`, `retreat`, UTF-16 bounds). Land that in snipstop and record the SHA. Swift tests load the same file.
2. Move the pure resolver into `CaptureCore`. Add the snapshot store and the session type there. `just portable-check` stays green on Linux, with no AppKit import in that target.
3. Wire the key chain, the undo group, the footer pill, and the Ctrl-G S card in the AppKit target. Update `docs/keyboard.md` so the Tab row describes the new chain and the indent behavior that remains.
4. Do not spawn `snipstop` on a keystroke. The snapshot is the only Capture-facing interface.

**Exit.** Portable tests match the golden file, including a missing-binary case that returns the em dash edit and nothing else. The rollout manifest names the binary the gate should install and the signpost names `capture-live` will read.

### 7. `capture-live` · small · `expect_commit: false` · depends on `capture` and `catalog`

One gate. Install the `snipstop` binary, confirm `snippets.yml` is the file the catalog gate wrote, refresh the snapshot, and run the Capture signpost check the manifest names. Pass rule: a warm Tab expansion stays inside the budget the design report already set (warm expansion at or under 16 ms, keystroke-lane p95 at or under 50 ms and within 20% of the pre-change sample). Then rename the binary aside and confirm Tab still expands `--` with no dialog. Restore the binary. Rollback is the reverse rename plus the previous app build. The catalog file stays, because SASE is already using it.

---

## Adjustments to the requirements

These are deliberate changes to the follow-up list in `plan:202612/snipstop_v0_1_0.md` and to the four-phase roadmap in the design report. Each one is load-bearing.

1. **Do not nest `dev-p`.** The umbrella completes the migration by waiting for v0.1.0 and then doing the work v0.1.0 excluded. A child that also creates the snipstop repository will race the open phases.
2. **Split "rewire SASE and chezmoi" into an inert code epic plus a catalog gate.** The code can ship while the old file remains the source of truth. The gate is the only phase that deletes `ace.snippets`.
3. **Keep the legacy importer through one successful gate.** Delete it on the next minor via a land-agent follow-up. Deleting it in the same commit as the file move makes a chezmoi revert expand nothing.
4. **Demote Neovim and the research links to small umbrella phases.** They are real work. They are not child epics.
5. **Drop `snipstop browse` from the migration.** Revisit it only if, after `capture-live`, `snipstop list`, SASE `gT`, and the Insert Snippet card are not enough. That revisit is a new task, not a phase of this umbrella.
6. **Pin `snipstop-core` by git revision.** Crates.io and Homebrew remain optional publish steps. They do not gate `engine` or `catalog`.
7. **Extend golden vectors with session steps inside the Capture child** when the contract SHA's JSON file has none. Do not block `contract` on that gap. The expansion cases are already enough for v0.1.0.
8. **Capture's code may proceed in parallel with the catalog gate, and its live switch may not.** The figure is the rule. A Mac build that lands early still has to fail soft until `capture-live`.

I would not add a `child_plans = review` default. The umbrella's briefs are the review. Child plans should auto-approve under standard autonomy, which is how `sase-1yx` was approved to run. Offer `review` as the decision's other branch so a reviewer can park every child plan without rewriting the phases. Default it to `auto`.

---

## Rejected shapes

**Three independent epics, one per repository.** This matches how the code is owned and makes a mess of the order. The catalog gate has to know the engine SHA. Capture's live gate has to know both. Sibling phases of one epic are the dependency tool SASE actually has. Cross-project bead dependencies are the wrong tool: a work-plan build rejects a dependency on an open bead in another project.

**One giant `xlarge` with no children.** The engine rewire and the Capture app are each already an epic. Stuffing both into one plan recreates the problem `xlarge` exists to avoid, and it forces the Mac UI to wait behind every SASE phase even when the figure says it can overlap the catalog gate.

**Parallel engine and Capture children.** Faster on the calendar, worse if snipstop's session API moves while Swift is copying it. The engine child is the first production caller of that API. Let it move the API once, then freeze the golden file.

**A long-lived `beta` flag around the new reader.** The flag's off branch would be the old engine, which this migration exists to delete. File presence gives the same rollback without a second parser.

---

## Recommended solution

Author one epic plan in `+dev`. Title it as finishing the snipstop migration. Goal: SASE, Neovim, and Bob Mac Capture expand one `snippets.yml`, and Tab does not change until the gate for that host.

Set `child_plans` with default `auto` and a `review` branch. Phases, in order, with the dependencies in the table above:

1. `contract` (`small`, `expect_commit: false`) records the closed `dev-p` SHA and refuses to proceed without `export`, `migrate`, and the in-crate YAML editor.
2. `links` (`small`) publishes research links for the existing design report.
3. `engine` (`xlarge`) plans the child that makes `snipstop-core` the only SASE snippet engine, with the legacy importer as the inert path.
4. `catalog` (`medium`) is the gate that installs that engine, checks the digest, then moves the chezmoi catalog.
5. `neovim` (`small`) switches LuaSnip to the VS Code export after that commit.
6. `capture` (`xlarge`) plans the child that adds the pure-Swift session, the footer pill, and Ctrl-G S, leaving the em dash fallback in place.
7. `capture-live` (`small`, `expect_commit: false`) installs the binary and runs the latency check, and only after both the Capture child and the catalog gate.

The land agent closes the umbrella when those seven phases are closed, files the importer-removal follow-up, and does not file a browser epic.

That is the whole migration after v0.1.0. Two child epics do the work that needs its own plan. The gates are where Tab changes, and each gate can be reverted without reopening the child.

---

## Sources

- `plan:202612/snipstop_v0_1_0.md` and bead `dev-p`, including the follow-up epic list and the accepted decision block.
- `plan:202612/bob_loop_umbrella.md` and bead `sase-1yx`, for the inert-child plus live-gate shape. Phase dependencies, child ids, and `#plan` on `large` / `xlarge` are from `docs/reference/work-units/plan-format.md` and `docs/reference/work-units/bead-work.md` in `sase`.
- `sase_sizes.md`, `sase_flags.md`, `decisions:rust-core-required`, `decisions:global-install-is-human-only`, and `public_research_links.md`.
- Design report `research:202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine.md` (the consolidated product design). This report does not reopen its settled calls. It repackages the work that design left after v0.1.0.
- snipstop `945becca985b`, `sase-core` `8203e7cd424b`, `sase` `daba74c64530`, `bob-mac-capture` `5b154396f2b9`, chezmoi `330123250fc8`.
