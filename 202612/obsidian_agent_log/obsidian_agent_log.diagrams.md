# Diagram proposals: Run several agents on one Obsidian task, one after another

Proposals for the swarm linker. Each diagram restates only what the source report says.

```yaml
source: research:202612/obsidian_agent_log/obsidian_agent_log__final.md
producer: dev-35.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 3 of 3 Mermaid diagrams"
```

## vault-proof

```yaml
anchor: |-
  Bob lists a run only if the log entry and the agent note
question: |-
  How can another machine verify a logged run after the task link is gone?
illustrates: |-
  A machine with no local record checks that the log entry and agent note name each other, then looks for the original machine’s settlement stamp.
caption: "After logging, another machine can accept the tag only when the two records match and the original machine confirms the run has stopped."
review: "721.429×738 px, fit 90.5%. Question and visual checks passed. Matched records, missing proof and the offline wait are distinct. 1 revision."
```

```mermaid
---
title: "Proposed check for a new tag on another machine"
accTitle: "When can a second machine accept a tag after logging?"
accDescr: "With the old link cleared, the vault must show a matching log entry and agent note. The tag waits for the original machine's settlement stamp, even if that machine is offline."
config:
  flowchart:
    rankSpacing: 20
    nodeSpacing: 25
    wrappingWidth: 255
---
flowchart TD
  V["`**Check the vault**<br/>Old agent link cleared`"]
  M{{"`**Log and note cross-link?**`"}}
  U["`**Unverified history**<br/>Log cannot authorize launch`"]
  S{{"`**Owner stamped log_settled_at?**`"}}
  W["`**Tag waits**<br/>Name the owner if offline`"]
  P["`**Tag accepted**<br/>Next run may launch`"]
  V -.->|"check both links"| M
  M -.->|No| U
  M -.->|Yes| S
  S -.->|No| W
  S -.->|Yes| P
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class V,U,W focus
  class M,S decision
  class P outcome
  class V,M,U,S,W,P proposed
```

## saved-recipe

```yaml
anchor: |-
  For older notes, use the task's block if the note isn't marked
question: |-
  Which recipe does Log run keep if the task changed or the agent note predates saved recipes?
illustrates: |-
  Bob compares the task block with the recipe saved at pickup or, for an older note, checks whether the note flags an edit.
caption: "Log run keeps the draft when it differs from the saved recipe or an older note flags an edit."
review: "753.953×720 px, fit 86.6%. Question and visual checks passed. All four outcomes are legible after tightening the labels. 1 revision."
```

```mermaid
---
title: "Which recipe would the proposed Agent Log keep?"
accTitle: "Which recipe goes into the Agent Log, and what stays on the task?"
accDescr: "Log the recipe saved at pickup and remove only a matching block. For older notes with no saved copy, use an unchanged block. If marked changed, record that the recipe was not saved and leave the draft alone."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 12
    wrappingWidth: 260
---
flowchart TD
  S{{"`**Recipe saved at pickup?**`"}}
  A["`**Log saved recipe**<br/>Exact block that ran`"]
  M{{"`**Same block on task?**`"}}
  K["`**Keep draft**<br/>Edits stay`"]
  R["`**Clear block**<br/>Copy in log`"]
  L{{"`**Block flagged as edited?**`"}}
  F["`**Keep block**<br/>Log “recipe not saved”`"]
  T["`**Log task block**<br/>Then clear it`"]
  S -.->|Yes| A
  S -.->|"No, older note"| L
  A -.-> M
  M -.->|No| K
  M -.->|Yes| R
  L -.->|Yes| F
  L -.->|No| T
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class S,M,L decision
  class A,R,T focus
  class K,F outcome
  class S,A,M,K,R,L,F,T proposed
```

## bead-history

```yaml
anchor: |-
  If the old run is not known to be public and the new bead may be,
question: |-
  When can the next bead link to the previous run and quote its result across projects?
illustrates: |-
  A different project changes the lookup, while a privacy risk removes both the link and the quote without blocking launch.
caption: "Either a private new bead or a known public previous run permits linking and quoting the result, even across projects."
review: "619.542×912 px, fit 97.9%. Question and visual checks passed. Both routes to sharing and the launch without history are clear. 1 revision."
```

```mermaid
---
title: "Proposed rules for passing on a run’s result"
accTitle: "When may the new bead inherit the previous result?"
accDescr: "If the new bead may be public and the old run is not known to be public, omit both the link and the quote and launch anyway. Either safe case permits both, even across projects."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 24
    wrappingWidth: 245
---
flowchart TD
  N{{"`**New bead possibly public?**`"}}
  O{{"`**Old run known public?**`"}}
  X["`**Launch without history**<br/>Omit link and quote`"]
  D{{"`**Different project prefixes?**`"}}
  B["`**Skip local lookup**<br/>Old bead belongs elsewhere`"]
  Q["`**Use derives-from**<br/>Quote the result as data`"]
  N -.->|"Yes or unknown"| O
  N -.->|"No, private"| D
  O -.->|"No or unknown"| X
  O -.->|Yes| D
  D -.->|Yes| B
  D -.->|No| Q
  B -.->|"across projects"| Q
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class N,O,D decision
  class B,X focus
  class Q outcome
  class N,O,X,D,B,Q proposed
```
