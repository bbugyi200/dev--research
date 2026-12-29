# Diagram proposals: Letting a new agent finish a failed Bob task

These proposals restate the source report for the swarm linker to place or omit.

```yaml
source: research:202612/bob_failed_run_takeover/bob_failed_run_takeover__final.md
producer: dev-3m.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 3 of 3 Mermaid diagrams"
```

## returning-agent

```yaml
anchor: |-
  If the first worker failed, judge the card by the agent that returned
question: |-
  Whose run should a rescued Bob card follow?
illustrates: |-
  The proposed card follows the new assignee while work is active, then uses the bead return to identify the run that must settle before Review.
caption: "After the bead closes, Review would still wait for the returning agent’s run to settle and the existing checks to pass."
review: "615.594×828 px, fit 100.0%. Reader question and visual checks passed after 0 revisions."
```

```mermaid
---
title: "Whose run should a rescued Bob card follow?"
accTitle: "Proposed checks for a resumed Bob task"
accDescr: "A new assignee's run must name the bead. A second failure warrants a fresh alert. After an agent returns the work, Review must wait for that agent's run to settle and existing checks to pass."
config:
  flowchart:
    rankSpacing: 22
    nodeSpacing: 22
    wrappingWidth: 245
---
flowchart TD
  NEW["`**New assignee**<br/>Run names the bead`"]
  ACTIVE["`**Running**<br/>Track assignee and run`"]
  ALERT["`**Failed again**<br/>Send another alert`"]
  RET["`**Bead return**<br/>Read recorded_by and run`"]
  Q{{"`**Has that run settled?**`"}}
  WAIT["`**Keep Running**<br/>Even if the bead closed`"]
  REVIEW["`**Review**<br/>Credit the returning agent`"]
  NEW -.->|"Proposed resume"| ACTIVE
  ACTIVE -.->|"Replacement fails"| ALERT
  ACTIVE -.->|"Agent returns work"| RET
  RET -.-> Q
  Q -.->|"No"| WAIT
  Q -.->|"Yes, existing checks pass"| REVIEW
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class NEW,ACTIVE,RET,Q,WAIT focus
  class ALERT risk
  class REVIEW outcome
  class NEW,ACTIVE,RET,Q,WAIT,ALERT,REVIEW proposed
```

## simultaneous-launches

```yaml
anchor: |-
  bead store's write lock so that only one of two launches wins.
question: |-
  How would SASE keep two simultaneous launches from taking over the same bead?
illustrates: |-
  Even if both launches pass the first check, SASE would recheck each under the bead store’s write lock so only one can claim the bead.
caption: "Under the proposed rule, the first claim wins the bead and SASE refuses the other launch before it starts."
review: "746×607 px, fit 87.5%. Reader question and visual checks passed after 1 revision."
```

```mermaid
---
title: "How would SASE stop a double claim?"
accTitle: "Proposed takeover when two launches race for the same bead"
accDescr: "If both requests pass the initial check, SASE rechecks each under the bead store's write lock. This example shows A claiming first and B being refused."
config:
  sequence:
    actorMargin: 44
    width: 114
    messageMargin: 27
    diagramMarginX: 16
    diagramMarginY: 14
---
sequenceDiagram
  autonumber
  participant A as Launch A
  participant B as Launch B
  participant S as SASE
  participant L as Bead store
  par Same open bead
    A-->>S: Request takeover
  and
    B-->>S: Request takeover
  end
  Note over A,L: Suppose both pass the initial check.
  S-->>L: Recheck A under lock<br/>and claim for A
  S-->>L: Recheck B under lock<br/>A owns the bead
  Note over A,L: Only A starts. SASE refuses B.
```

## coder-plan-lookup

```yaml
anchor: |-
  is one sentence of text, so the new agent isn't tied to anything.
question: |-
  How would a typed #coder request find the plan’s bead if the planner’s session cannot resume?
illustrates: |-
  The proposed `#coder` route would use the plan approval lookup to join the planner’s session or attach the plan’s bead, and suggest `sase bead work` for epics.
caption: "If the planner’s session cannot resume, the proposed `#coder` route would tie the new agent to the task plan’s bead."
review: "688.495×580 px, fit 94.8%. Reader question and visual checks passed after 1 revision."
```

```mermaid
---
title: "How would #coder find the plan’s bead?"
accTitle: "Current and proposed routing for a typed coder request"
accDescr: "Today the macro supplies text alone. The proposal reuses plan approval lookup for task plans, joining the planner's session when possible and otherwise binding the launch to the plan's bead. Epic plans use the existing epic command."
config:
  layout: dagre
  flowchart:
    padding: 8
    rankSpacing: 14
    nodeSpacing: 12
    wrappingWidth: 260
---
flowchart TD
  subgraph NEXT["Proposed"]
    direction TB
    P["`**#coder**<br/>Plan prompt`"]
    L["`**Reuse lookup**<br/>sase plan approve`"]
    E["`**Suggest**<br/>sase bead work`"]
    Q{{"`**Can SASE join?**`"}}
    J["`**Join**<br/>Planner’s session`"]
    B["`**Attach**<br/>The plan’s bead`"]
    P -.->|"Task plan"| L
    P -.->|"Epic plan"| E
    L -.-> Q
    Q -.->|"Yes"| J
    Q -.->|"No"| B
  end
  subgraph NOW["Today"]
    direction TB
    T["`**#coder**<br/>Plan prompt`"]
    U["`**New agent**<br/>No bead`"]
    T -->|"Text only"| U
  end
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class T,U muted
  class P,L,Q focus
  class J,B,E outcome
  class P,L,Q,J,B,E proposed
  style NOW fill:none,stroke:#6B7280
  style NEXT fill:none,stroke:#3B78C2
```
