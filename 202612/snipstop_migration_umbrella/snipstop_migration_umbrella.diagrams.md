# Diagram proposals: Completing the Snipstop Migration in One Umbrella Epic

Proposals for the swarm linker. Each diagram restates only what the source report says.

```yaml
source: research:202612/snipstop_migration_umbrella/snipstop_migration_umbrella__final.md
producer: research.79.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 3 of 3 Mermaid diagrams"
```

## seed-reconciliation

```yaml
anchor: |-
  if post-seed edits occurred in `sase.yml`, reconcile them into `snippets.yml` before staging retirement.
question: |-
  How does the proposed SASE rollout preserve edits made after seeding?
illustrates: |-
  The SASE rollout needs both the tested build and the seed manifest, whose baseline digest reveals edits to reconcile before the second approval.
caption: Once the seed and build are ready, either matching digests or reconciled edits allow the second approval request.
review: "507.625×852 px, fit 100.0%. Question and visual checks passed. Both prerequisites and both digest outcomes are clear. No crossed arrows. 0 revisions."
```

```mermaid
---
title: "What if SASE snippets change after seeding?"
accTitle: "Proposed check before the second rollout approval"
accDescr: "Gate 1 records the digest of the old SASE entries. Once both seeding and the SASE build are complete, compare those entries with the baseline and reconcile any edits before requesting approval."
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 26
    wrappingWidth: 255
---
flowchart TD
  SEED["`**Gate 1 · Seed manifest**<br/>Save the ace.snippets digest`"]
  BUILD["`**SASE build**<br/>Verify 261 spellings`"]
  CHECK["`**Proposed rollout**<br/>Compare current and saved<br/>ace.snippets digests`"]
  CHANGE{{"`**Digests differ?**`"}}
  EDIT["`**Reconcile edits**<br/>Update snippets.yml`"]
  GATE["`**Gate 2 · Request approval**<br/>Upgrade SASE and retire<br/>old entries`"]
  SEED -.->|"baseline ready"| CHECK
  BUILD -.->|"build ready"| CHECK
  CHECK -.-> CHANGE
  CHANGE -.->|"Yes"| EDIT
  CHANGE -.->|"No"| GATE
  EDIT -.->|"edits included"| GATE
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class SEED,BUILD,CHECK focus
  class CHANGE decision
  class EDIT,GATE outcome
  class SEED,BUILD,CHECK,CHANGE,EDIT,GATE proposed
```

## completion-deletion

```yaml
anchor: |-
  Replace full LSP snapshots atomically keyed by `(context, revision)`
question: |-
  How would both completion paths keep deleted snippets from returning?
illustrates: |-
  The language server replaces its entire snapshot instead of merging revisions, while Neovim reloads a regenerated export even when the last entry disappears.
caption: The language server replaces its snapshot and LuaSnip reloads even an empty export so deleted triggers stay out of both completion lists.
review: "594.406×697 px, fit 100.0%. Question and visual checks passed. Both deletion paths reach the reload check. Arrows clear both group headings. 1 revision."
```

```mermaid
---
title: "How would Snipstop keep deletions out of completions?"
accTitle: "Proposed deletion checks for two completion paths"
accDescr: "After removing a snippet, the language server replaces its snapshot for the context and revision. Neovim regenerates its export, writing an empty object if needed. Both must pass the reload test."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 16
    wrappingWidth: 244
---
flowchart TB
  DELETE["`**Proposed deletion test**<br/>Remove a snippet with snipstop rm`"]
  subgraph LSP["SASE language server"]
    SNAP["`**New snapshot**<br/>By context and revision`"]
    REPLACE["`**Atomic replacement**<br/>Never merge old rows`"]
    SNAP -.->|"on revision change"| REPLACE
  end
  subgraph NVIM["Neovim"]
    EXPORT["`**Regenerate export**<br/>Write {} if empty`"]
    LOAD["`**LuaSnip**<br/>Reload the replaced file`"]
    EXPORT -.->|"on atomic replacement"| LOAD
  end
  VERIFY["`**Both readers**<br/>No deleted trigger returns<br/>after reload`"]
  DELETE -.->|"catalog changes"| LSP
  DELETE -.->|"save or refocus"| NVIM
  LSP -.-> VERIFY
  NVIM -.-> VERIFY
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3
  class DELETE muted
  class SNAP,REPLACE,EXPORT,LOAD focus
  class VERIFY outcome
  class DELETE,SNAP,REPLACE,EXPORT,LOAD,VERIFY proposed
  style LSP fill:none,stroke:#3B78C2,stroke-dasharray:5 3
  style NVIM fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```

## capture-tab

```yaml
anchor: |-
  then exact prose-guarded trigger or `--` suffix expansion
question: |-
  When would Tab expand a snippet in Mac Capture?
illustrates: |-
  Capture gives existing input controls priority, then checks whether a match is safe in prose before advancing an active field or falling back to editor navigation.
caption: After existing controls get priority, a safe trigger or double-hyphen suffix can expand inside a field before Tab advances it.
review: "634.335×872 px, fit 100.0%. Question and visual checks passed. Priority, expansion and fallback branches are readable. All decision labels fit. 1 revision."
```

```mermaid
---
title: "When would Tab expand a snippet in Mac Capture?"
accTitle: "Proposed Mac Capture Tab priority"
accDescr: "Existing input handlers have priority. A safe exact trigger or dash suffix can expand even inside a field. Otherwise Tab advances an active field before falling back to bullet indentation or focus navigation."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 12
    wrappingWidth: 268
---
flowchart TD
  FIRST{{"`**Higher-priority input?**`"}}
  HANDLER["`**Existing handler**<br/>Such as active completion`"]
  GUARD["`**Proposed prose checks**<br/>Caret only, both boundaries,<br/>no protected overlap`"]
  MATCH{{"`**Safe exact match?**`"}}
  EXPAND["`**Expand snippet**<br/>May nest in a field`"]
  FIELD{{"`**Active field?**`"}}
  NEXT["`**Advance**<br/>Next field or exit`"]
  EDITOR["`**Editor navigation**<br/>Indent or move focus`"]
  FIRST -.->|"No"| GUARD
  FIRST -.->|"Yes"| HANDLER
  GUARD -.-> MATCH
  MATCH -.->|"Yes"| EXPAND
  MATCH -.->|"No"| FIELD
  FIELD -.->|"Yes"| NEXT
  FIELD -.->|"No"| EDITOR
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class GUARD,HANDLER,NEXT,EDITOR focus
  class FIRST,MATCH,FIELD decision
  class EXPAND outcome
  class FIRST,HANDLER,GUARD,MATCH,EXPAND,FIELD,NEXT,EDITOR proposed
```
