# Diagram proposals: Let a copied Bob task show what it links to

Proposals for the swarm linker, not a report. Each diagram restates only what the source
report says.

```yaml
source: research:202612/recursive_task_snapshots/recursive_task_snapshots__final.md
producer: dev-31.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 3 of 3 Mermaid diagrams"
```

## snapshot-contents

```yaml
anchor: |-
  Today that file ends after the first task's text.
question: |-
  What stays on the bead, and what changes inside the snapshot?
illustrates: |-
  The proposed layout keeps the bead row unchanged and adds the spacing guide’s bead and the contrast section’s own link inside the file.
caption: The bead keeps one direct row while the proposed snapshot includes the linked task’s references and a numbered section.
review: "731.656×685 px, fit 89.2%. Same row and file, added links clear. Visual checks passed after 1 revision for reading order."
```

```mermaid
---
title: "What changes inside a Bob task snapshot?"
accTitle: "The same bead row opens a more complete snapshot"
accDescr: "Today the layout file ends after the task text. In the proposal the same file contains a reference to the spacing guide and a contrast section that names another bead."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 14
    padding: 10
    wrappingWidth: 235
---
flowchart TD
  subgraph NEW["Proposed"]
    direction TB
    R2["`**Bead row**<br/>Review the card layout`"]
    F2["`**linked-layout.md**<br/>Task text and links`"]
    G["`**Spacing guide**<br/>bead:design-9`"]
    C["`**§1 · Contrast**<br/>In this file`"]
    A["`**State audit**<br/>bead:design-14`"]
    R2 -.->|"names"| F2
    F2 -.->|"mentions"| G
    F2 -.->|"depends on"| C
    C -.->|"superseded by"| A
  end
  subgraph NOW["Today"]
    direction TB
    R1["`**Bead row**<br/>Review the card layout`"]
    F1["`**linked-layout.md**<br/>Ends after task text`"]
    R1 -->|"names"| F1
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class R1,F1,R2,F2 focus
  class G,C,A outcome
  class R2,F2,G,C,A proposed
  style NOW fill:none,stroke:#3B78C2
  style NEW fill:none,stroke:#2E7D4F,stroke-dasharray:5 3
```

## snapshot-fallback

```yaml
anchor: |-
  One refused section could cost the whole file.
question: |-
  What happens to the bead row if a snapshot is too large or the store refuses it?
illustrates: |-
  If trimming leaves the file over 32 KB or the store refuses it, the proposal tries today’s copy once and names only a file that arrives.
caption: Either failure leads to one attempt with today’s copy, and the bead names a file only if one arrives.
review: "475.09×1024 px, fit 87.2%. Both failure paths and the arrival check are clear. Visual checks passed after 1 revision for height."
```

```mermaid
---
title: "Proposed fallback for a Bob task snapshot"
accTitle: "When can the bead row name a file?"
accDescr: "Trim oversized files from the last section first. Either a remaining size problem or a storage refusal triggers one attempt with today's direct copy. Name whichever file arrives or keep today's row."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 16
    wrappingWidth: 260
---
flowchart TD
  CUT["`**If over 32 KB**<br/>Drop last sections first`"]
  FIT{{"`**Within 32 KB now?**`"}}
  STORE{{"`**Store accepts file?**`"}}
  TRY["`**Try today's copy once**<br/>Same secret scan`"]
  SENT{{"`**Did a file arrive?**`"}}
  KEEP["`**Name the file**<br/>Even for title-only tasks`"]
  OLD["`**Keep today's row**<br/>No filename`"]
  CUT -.->|"trim up to all if needed"| FIT
  FIT -.->|"Yes"| STORE
  FIT -.->|"No · still too large"| TRY
  STORE -.->|"No · refused"| TRY
  STORE -.->|"Yes"| SENT
  TRY -.-> SENT
  SENT -.->|"Yes"| KEEP
  SENT -.->|"No"| OLD
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class FIT,STORE,SENT decision
  class CUT,TRY focus
  class KEEP,OLD outcome
  class CUT,FIT,STORE,TRY,SENT,KEEP,OLD proposed
```

## repeat-links

```yaml
anchor: |-
  a link back to the bead's own task (no row).
question: |-
  When does a return link get no row, a pointer to the top, or a section number?
illustrates: |-
  The proposal skips a row for the bead’s own task and points to the top or the existing section for a task already in the file.
caption: A link to the bead’s own task gets no row, while a repeated task in the file gets a pointer.
review: "552.326×650 px, fit 100.0%. All three destinations are distinct. Visual checks passed after 1 revision to clarify the scope."
```

```mermaid
---
title: "Proposed handling of repeat links in a snapshot"
accTitle: "Where should a repeat link point?"
accDescr: "A link back to the bead's own task gets no row. A task already copied in the file gets a pointer to the top or its existing numbered section."
config:
  flowchart:
    rankSpacing: 20
    nodeSpacing: 22
    wrappingWidth: 230
---
flowchart TD
  REPEAT["`**Link back**<br/>To the bead’s task or a copy`"]
  ROOT{{"`**The bead's own task?**`"}}
  SKIP["`**No row**<br/>Skip this entry`"]
  POS{{"`**Where in this file?**`"}}
  TOP["`**Top of this file**<br/>Point to the direct copy`"]
  SEC["`**Reuse the section**<br/>For example, §1`"]
  REPEAT -.-> ROOT
  ROOT -.->|"Yes"| SKIP
  ROOT -.->|"No · already copied"| POS
  POS -.->|"First task"| TOP
  POS -.->|"Numbered section"| SEC
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class REPEAT focus
  class ROOT,POS decision
  class SKIP,TOP,SEC outcome
  class REPEAT,ROOT,SKIP,POS,TOP,SEC proposed
```
