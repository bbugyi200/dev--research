# Diagram proposals: Make a tagged agent wait for the task it "starts after"

Proposals for the swarm linker. Each diagram restates only what the source report says.

```yaml
source: research:202612/relation_agent_waits/relation_agent_waits__final.md
producer: research.dev-2c.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 3 of 3 Mermaid diagrams"
```

## early-bead-closure

```yaml
anchor: |-
  only after the host has settled the run and the bead has closed with a return.
question: |-
  Why can B still be waiting after A’s bead closes?
illustrates: |-
  A’s last agent can still be finishing when the bead closes, and even after the run settles, Review can mean either partial or done work.
caption: "When A is B’s only predecessor and remains unchecked, Review releases B only with a `done` return and no pending change request."
review: "576.386×874 px, fit 100.0%, question and visual checks passed, 1 revision"
```

```mermaid
---
title: "Proposed wait when A’s bead closes early"
accDescr: "A is B’s only predecessor and remains unchecked. If A reaches Review, a partial return still holds B. A done return releases B only without a pending change request."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 22
    wrappingWidth: 230
---
flowchart TD
  CLOSE["`**A’s bead closes**<br/>Last agent still finishing`"]
  HOLD["`**B stays tagged**<br/>No agent launches`"]
  REVIEW{{"`**Outcome in Review?**`"}}
  PART["`**B keeps waiting**<br/>A needs you`"]
  CHANGE{{"`**Change request pending?**`"}}
  REDO["`**B waits**<br/>A needs a redo`"]
  START["`**B launches**<br/>Normal dispatch`"]
  CLOSE -.-> HOLD
  HOLD -.->|"Run settles and<br/>A reaches Review"| REVIEW
  REVIEW -.->|"partial"| PART
  REVIEW -.->|"done"| CHANGE
  CHANGE -.->|"Yes"| REDO
  CHANGE -.->|"No"| START
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class CLOSE,HOLD,REDO focus
  class REVIEW,PART,CHANGE decision
  class START outcome
  class HOLD,REVIEW,PART,CHANGE,REDO,START proposed
```

## wait-label-rollout

```yaml
anchor: |-
  Update every dispatch machine and the plugin first.
question: |-
  What happens if the wait label reaches an older installation?
illustrates: |-
  An older bob-cli ignores the setting and launches B early, while an older sase-bob stops when it receives a version 4 request.
caption: "Enable wait labels last because the version check protects against an older dispatcher only when bob-cli can report waits."
review: "542.188×762 px, fit 100.0%, question and visual checks passed, 1 revision"
```

```mermaid
---
title: "Proposed rollout with wait labels enabled"
accDescr: "B should wait for unfinished task A. Older bob-cli ignores the setting. Updated bob-cli sends version 4, which older sase-bob refuses."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 18
    wrappingWidth: 260
---
flowchart TD
  TAG["`**B starts after A**<br/>B tagged, A unfinished`"]
  BOB{{"`**Can bob-cli report waits?**`"}}
  EARLY["`**B launches early**<br/>Setting ignored`"]
  REQUEST["`**Version 4 request**<br/>Includes wait details`"]
  DISPATCH{{"`**Can sase-bob read v4?**`"}}
  STOP["`**Dispatch stops**<br/>Only version 3 accepted`"]
  HOLD["`**B waits**<br/>Tag stays in place`"]
  TAG -.-> BOB
  BOB -.->|"No"| EARLY
  BOB -.->|"Yes"| REQUEST
  REQUEST -.-> DISPATCH
  DISPATCH -.->|"No"| STOP
  DISPATCH -.->|"Yes"| HOLD
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef proposed stroke-dasharray:5 3
  class BOB,DISPATCH decision
  class EARLY,STOP risk
  class TAG,REQUEST,HOLD focus
  class TAG,BOB,EARLY,REQUEST,DISPATCH,STOP,HOLD proposed
```

## dispatch-recheck

```yaml
anchor: |-
  Reset the tag's arrival time when the wait ends
question: |-
  How does the dispatcher recheck B without losing the tag or counting the wait as a slow start?
illustrates: |-
  The dispatcher keeps the tag between ticks, checks routing, privacy and the recipe before the wait, and resets the arrival time when every predecessor finishes.
caption: "B skips immediate retries and gets a fresh arrival time on release, so waiting for a predecessor cannot trigger a slow-start warning."
review: "402.328×804 px, fit 100.0%, question and visual checks passed, 1 revision"
```

```mermaid
---
title: "Proposed dispatch loop for a waiting task"
accDescr: "B keeps its tag across restarts. Each tick checks routing, privacy and the recipe before testing the wait. Once all predecessors finish, dispatch resets the tag’s arrival time and launches B."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 26
    wrappingWidth: 240
---
flowchart TD
  HOLD["`**B stays tagged**<br/>Wait survives restarts`"]
  CHECK["`**Check B first**<br/>Routing, privacy, recipe`"]
  READY{{"`**All predecessors finished?**`"}}
  RESET["`**Reset tag arrival time**<br/>Avoid slow-start warning`"]
  START["`**Launch B normally**<br/>Read its current text`"]
  HOLD -.->|"Next dispatch tick"| CHECK
  CHECK -.->|"Checks pass"| READY
  READY -.->|"No, skip the<br/>short-lane retry"| HOLD
  READY -.->|"Yes"| RESET
  RESET -.-> START
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class HOLD,CHECK focus
  class READY decision
  class RESET,START outcome
  class HOLD,CHECK,READY,RESET,START proposed
```
