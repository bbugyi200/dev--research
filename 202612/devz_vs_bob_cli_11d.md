# Do the dev-z and bob-cli-11d epics conflict?

Status check · 2026-12-20 11:34 EST · both epics in progress

## Bottom line

**🟢 No real conflict. One timing window is worth a glance.**

- **The designs agree.** The bob-cli-11d plan builds on what dev-z already landed. It
  adds fields inside dev-z's `bob agents requests` schema 2. It leaves the SASE fence
  as dev-z's opaque `sase_block` field. It changes no SASE memory records.
- **The two epics split the bead's job.** dev-z owns _what a Bob task launches_: the
  `sase` recipe, the `+project` route, and the launch gate. bob-cli-11d owns _what the
  bead says_: the description, attachments, and links.
- **The one hazard is timing in sase-bob.** dev-z.3's landing agent is fixing
  `draft.py`/`claim.py` right now, and bob-cli-11d.5 will rewrite the same functions
  soon. A careless merge could undo a fix. If the landing merges first, there's no
  problem.

## Same bead, different jobs

![Does bob-cli-11d fight dev-z, or build on it?](devz_vs_bob_cli_11d__layering.png)

_Figure 1. bob-cli-11d builds on dev-z's output: it extends the request schema dev-z
introduced and gets its attachment audience from the bead store dev-z's router picked.
(Mermaid CLI 12.0.0; 436 × 1016 px, fit 87.9%.)_

<details>
<summary>Mermaid source</summary>

```mermaid
---
title: "Does bob-cli-11d fight dev-z, or build on it?"
accTitle: "dev-z and bob-cli-11d layering"
accDescr: "dev-z already landed the bob agents requests schema 2 with an opaque sase_block field and the sase-bob reader that routes each request to a bead store. bob-cli-11d adds description fields inside that same schema and sets attachment audience from the routed store, so it consumes dev-z rather than competing with it."
config:
  flowchart:
    rankSpacing: 34
    nodeSpacing: 18
    wrappingWidth: 240
---
flowchart TB
  subgraph DEVZ["dev-z · what the bead launches (landed)"]
    direction LR
    D2["`**dev-z.2 · bob-cli**<br/>requests schema 2<br/>with opaque sase_block`"]
    D3["`**dev-z.3 · sase-bob**<br/>reads sase_block,<br/>picks the bead store`"]
    D2 -->|"feeds"| D3
  end
  subgraph B11["bob-cli-11d · what the bead says (starting)"]
    direction LR
    B2["`**11d.2, 11d.4 · bob-cli**<br/>adds rows, parts,<br/>attachments, relations`"]
    B5["`**11d.5 to 11d.8 · sase-bob**<br/>full task-mirror<br/>description renderer`"]
    B2 -->|"feeds"| B5
  end
  D2 ==>|"extends the same schema 2;<br/>leaves the SASE fence out of rows"| B2
  D3 -->|"routed store visibility<br/>sets attachment audience"| B5
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class D2,D3 outcome
  class B2,B5 focus
  style DEVZ fill:none,stroke:#2E7D4F
  style B11 fill:none,stroke:#3B78C2
```

</details>

## Where they touch the same code

| Repo                                     | dev-z                                                                                           | bob-cli-11d                                                                    | Shared files                                                                    | Risk                 |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- | -------------------- |
| **sase-bob**                             | dev-z.3 landed, but its **landing fixes are in flight now**. dev-z.6 later drops the `#agent_plan`/`#agent_research` fallback. | 11d.5–.8: new renderer, attachment lane, link policy, ledger migration           | `draft.py`, `claim.py`, `models.py`, `bob_client.py`, `sase_api.py`, `reactions.py`, `ledger/schema.py` | 🟠 **watch** |
| **bob-cli**                              | dev-z.2 landed (schema 2 and the fence scanner). dev-z.6 later retires the legacy tags.         | 11d.2/.4: new `requests_rows`/`requests_parts` modules, `--attachment-index`   | `requests_cli.rs`, `requests_tests.rs` (only after dev-z.6 starts)              | 🟡 low               |
| **sase**                                 | dev-z.1 landed. dev-z.6 later deletes the legacy `work_research.py` path.                       | 11d.3: `bead/attachments/` import entrypoints                                  | `sase-core-revision.txt` (a one-line pin)                                       | 🟢 trivial           |
| **sase-core**                            | dev-z.1 landed (Jinja, LSP, block analyzer)                                                     | 11d.1: `note_attachment` media classes and audience decision                   | none                                                                            | 🟢 none              |
| **bob-plugins, bob-mac-capture, chezmoi** | dev-z.4/.5                                                                                      | not touched                                                                    | none                                                                            | 🟢 none              |

## The one window to watch

![Who edits sase-bob draft.py and claim.py, and when?](devz_vs_bob_cli_11d__hotzone.png)

_Figure 2. If dev-z.3.1's landing merges to sase-bob before bob-cli-11d.5 starts, 11d
simply rebases onto the fixes. If 11d.5 starts first, both edit the same functions and
the merge needs care. (Mermaid CLI 12.0.0; 537 × 724 px, fit 100%.)_

<details>
<summary>Mermaid source</summary>

```mermaid
---
title: "Who edits sase-bob draft.py and claim.py, and when?"
accTitle: "sase-bob shared-file sequencing"
accDescr: "The dev-z.3.1 landing agent is fixing sase-bob now. If it merges before bob-cli-11d.5 starts, 11d rebases cleanly onto the fixes. If not, both rewrite the same functions at once and a merge could drop a fix. dev-z.6 later removes legacy fallbacks on top of whatever landed."
config:
  flowchart:
    rankSpacing: 26
    nodeSpacing: 22
    wrappingWidth: 240
---
flowchart TD
  NOW["`**Now: dev-z.3.1 landing**<br/>fixes redo, claim, preview;<br/>E2E running`"]
  NEXT["`**Next: bob-cli-11d.5**<br/>starts when 11d.2 lands;<br/>rewrites bead_description`"]
  Q{{"`**dev-z.3.1 merged first?**`"}}
  SAFE["`**Clean rebase**<br/>11d builds on the fixes`"]
  RISK["`**Overlapping rewrite**<br/>a merge could drop a fix`"]
  LATER["`**Later: dev-z.6**<br/>removes the legacy-tag<br/>fallbacks on top of 11d`"]
  NOW --> Q
  NEXT --> Q
  Q -->|"Yes"| SAFE
  Q -->|"No"| RISK
  SAFE --> LATER
  RISK -.->|"careful merge,<br/>then green E2E"| LATER
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class Q decision
  class SAFE,LATER outcome
  class RISK risk
```

</details>

**Where things stand (11:34 EST).**

- `dev-z.3.1.land` is running the sase-bob E2E suite. Several real-binary tests still
  fail, and the agent is told to fix them before it closes dev-z.3.1. sase-bob `main`
  doesn't have those fixes yet.
- `bob-cli-11d.1` and `.2` are running. `bob-cli-11d.5`, the first sase-bob phase, is
  waiting only on `.2`.

**What could go wrong if the two overlap:**

1. **The renderer swap.** 11d.5 sends `bead_description`, `bead_redo_description`, and
   the claim projection through a new `render_task_mirror`. Those are the same functions
   where dev-z keeps its research/plan delivery instructions, `research_linker`, and the
   `sase_block` digest recheck in `bead_draft`. The swap has to keep all three.
2. **dev-z's open fixes.** dev-z.3.1's landing audit names defects in exactly this code.
   Redo can claim after a block is added, claim delivery ignores the block's linker
   setting, and preview can allow a refused block. A conflict resolution in 11d.5 could
   quietly revert those fixes.
3. **Ledger migration numbers.** dev-z took ledger `v10` (`sase_block_digest`). 11d.8
   plans the next migration for its mirror digest. If dev-z's landing fix also adds one,
   one side has to renumber. A rebase shows this as a textual conflict, so it won't slip
   through.

## Checked and fine

- ✅ sase-bob `main` already accepts requests schema `(1, 2)` (from dev-z.3.1.1), so
  11d's claim that "legacy fields stay byte-identical and the deployed sase-bob keeps
  working" holds.
- ✅ 11d keeps `images[]`, `notes`, and the existing fields byte-identical, so dev-z's
  `block_digest`/`intent_digest` (which mix in the `sase_block` revision) don't change.
- ✅ 11d's `rows[]` excludes the SASE fence, which matches
  `decisions:task-owned-sase-blocks`. Both plans treat the fence as opaque.
- ✅ The sase-core and sase changes sit in separate modules.
- ✅ dev-z.6, the next dev-z phase that touches bob-cli and sase-bob, waits behind two
  XL phases (4a and 4b). It will almost certainly rebase onto finished 11d work rather
  than race it.

## What to do

You don't need to do anything urgently. If you want to close the window, pick one of
these:

- **Make 11d.5 wait for the landing:** `sase bead dep add bob-cli-11d.5 dev-z.3.1`. I
  haven't checked whether a cross-project dependency added late is picked up by a phase
  that is already waiting.
- **Or leave a note for 11d.5:** `sase bead note bob-cli-11d.5 "Rebase onto dev-z.3.1's
  sase-bob landing first; keep mode, research_linker and sase_block intact in
  bead_draft; keep the sase_block E2E tests green."`

Either way, once 11d.5 lands, check that sase-bob's `sase_block` E2E files
(`test_real_sase_blocks.py`, `test_real_sase_authority.py`) still pass.

## Sources

- The epic beads `dev-z`, `dev-z.3`, `dev-z.3.1` (landing-audit note #1), and
  `bob-cli-11d` with all eight of its phases.
- The plans `sase_macro_code_blocks.md` (dev-z) and `bob_bead_task_mirror.md`
  (bob-cli-11d).
- Live repo heads: sase-bob `94d0d9a`, bob-cli `746677ae`, sase `31a0164cc4`, and
  sase-core `a36a9628`, plus `sase agent list` at 11:34 EST.
