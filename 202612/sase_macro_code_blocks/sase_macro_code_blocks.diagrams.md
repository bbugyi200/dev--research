# Diagram proposals: Task-owned `sase` blocks: one `#agent` switch, one reusable launch recipe

Proposals for the swarm linker, not a report. Each diagram restates only what the source
report says.

```yaml
source: research:202612/sase_macro_code_blocks/sase_macro_code_blocks__final.md
producer: research.7c.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 3 of 3 Mermaid diagrams"
```

## research-privacy

```yaml
anchor: |-
  Derive required stores before creating any bead
question: |-
  Which project and output stores must a research swarm check before creating a bead?
illustrates: |-
  The proposed checks use either the inherited project or a valid override, then include two additional stores when the swarm requests a plan.
caption: "For either project route, requesting a plan adds `plans` and `primary` to the usual checks on `beads`, `agents` and `research`."
review: "699.197×872 px, fit 93.4%, question and visual checks passed. Both valid routes and the hold are clear. 0 revisions"
```

```mermaid
---
title: "Proposed privacy checks for a research swarm"
accTitle: "Which project and stores must a research swarm check?"
accDescr: "An absent override uses the note's project. An invalid explicit target stops intake. For either valid route, research checks beads, agents and research. Requesting a plan also requires plans and primary."
config:
  flowchart:
    rankSpacing: 22
    nodeSpacing: 22
    wrappingWidth: 240
---
flowchart TD
  ROUTE{{"`**Project override?**`"}}
  NOTE["`**Inherit**<br/>Use the note's project`"]
  VALID{{"`**One enabled target?**`"}}
  TARGET["`**Override**<br/>Use the named project`"]
  HOLD["`**Hold request**<br/>No fallback to note`"]
  PLAN{{"`**Swarm requests a plan?**`"}}
  BASIC["`**Research only**<br/>Check beads, agents<br/>and research`"]
  BOTH["`**Research with plan**<br/>Check beads, agents,<br/>research, plans and primary`"]
  ROUTE -.->|"No"| NOTE
  ROUTE -.->|"Yes"| VALID
  VALID -.->|"Yes"| TARGET
  VALID -.->|"No"| HOLD
  NOTE -.-> PLAN
  TARGET -.-> PLAN
  PLAN -.->|"plan=false"| BASIC
  PLAN -.->|"plan=true"| BOTH
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class ROUTE,VALID,PLAN decision
  class NOTE,TARGET,BASIC,BOTH focus
  class HOLD risk
  class ROUTE,VALID,PLAN,NOTE,TARGET,BASIC,BOTH,HOLD proposed
```

## fence-ownership

```yaml
anchor: |-
  Feed the resulting masked interior ranges into
question: |-
  How can Bob recognize a task recipe without mistaking fenced examples for tasks?
illustrates: |-
  The proposed scanner hides example tasks at every depth while distinguishing nested prose, a single direct recipe and malformed blocks that stop dispatch.
caption: "The proposed scanner would ignore fenced examples and recognize only a single closed `sase` block directly under the task as its recipe."
review: "862.767×789 px, fit 75.7%, question and visual checks passed. The current risk and all three proposed outcomes are legible. 1 revision"
```

```mermaid
---
title: "How would Bob handle an indented sase fence?"
accTitle: "Example tasks inside indented code fences"
accDescr: "Today a tab can hide the fence from the scanner and expose an example task. The proposed scanner masks the contents at every depth. Nested examples stay prose. A single closed direct child can supply a recipe, while duplicate or unclosed blocks prevent dispatch."
config:
  flowchart:
    nodeSpacing: 12
    padding: 10
    rankSpacing: 16
    wrappingWidth: 205
    subGraphTitleMargin:
      top: 8
      bottom: 14
---
flowchart TD
  subgraph NEW["Proposed scanner"]
    C["`**Indented fence**<br/>Mask example tasks<br/>at every depth`"]
    Q{{"`**Direct task child?**`"}}
    N["`**Nested example**<br/>Literal text`"]
    V{{"`**One closed block?**`"}}
    S["`**Task recipe**<br/>Needs #agent`"]
    X["`**Refuse dispatch**<br/>Duplicate or unclosed`"]
    C -.->|"check depth"| Q
    Q -.->|"No"| N
    Q -.->|"Yes"| V
    V -.->|"Yes"| S
    V -.->|"No"| X
  end
  subgraph NOW["Today"]
    A["`**Indented fence**<br/>Tab hides opener`"]
    B["`**Example task**<br/>May look real`"]
    A -->|"can expose"| B
  end
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class Q,V decision
  class C,N,S focus
  class A,B,X risk
  class C,Q,N,V,S,X proposed
  style NOW fill:none,stroke:#C0392B
  style NEW fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```

## legacy-tag-transition

```yaml
anchor: |-
  Keep `#agent_plan` and `#agent_research` working as deprecated dual-read fallbacks
question: |-
  When would Bob accept, convert or reject a legacy agent tag?
illustrates: |-
  The proposed transition allows a legacy tag alone, refuses mixed formats, previews both conversions and shows the replacement syntax after retirement.
caption: "Bob would accept a legacy tag alone during the transition, reject mixed formats and show the new syntax after retirement."
review: "845.934×724 px, fit 77.2%, question and visual checks passed. Mixed input, both conversions and retirement are distinct. 2 revisions"
```

```mermaid
---
title: "What happens to a legacy agent tag?"
accTitle: "Proposed transition for #agent_plan and #agent_research"
accDescr: "While the reader supports both formats, an old tag works alone and is refused with a sase block. Migration previews conversions of open tasks before replacing old tags. After retirement, Bob rejects the old tags and shows the new syntax."
config:
  flowchart:
    nodeSpacing: 10
    padding: 10
    rankSpacing: 20
    wrappingWidth: 210
---
flowchart TD
  TAG["`**Proposed transition**<br/>#agent_plan or<br/>#agent_research`"]
  PHASE{{"`**Which stage?**`"}}
  MIX{{"`**sase block too?**`"}}
  OLD["`**Accept tag**<br/>Deprecated`"]
  STOP["`**Refuse**<br/>Mixed formats`"]
  PREVIEW["`**Open tasks**<br/>Dry run first`"]
  PLAN["`**#agent +<br/>sase block**<br/>#plan`"]
  RESEARCH["`**#agent +<br/>sase block**<br/>#research_swarm<br/>Keep linker=true`"]
  RETIRED["`**Reject tag**<br/>Show new<br/>syntax`"]
  TAG -.-> PHASE
  PHASE -.->|"Dual read"| MIX
  PHASE -.->|"Migration"| PREVIEW
  PHASE -.->|"Retired"| RETIRED
  MIX -.->|"No"| OLD
  MIX -.->|"Yes"| STOP
  PREVIEW -.->|"#agent_plan"| PLAN
  PREVIEW -.->|"#agent_research"| RESEARCH
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class PHASE,MIX decision
  class TAG,OLD,PREVIEW,PLAN,RESEARCH focus
  class STOP,RETIRED risk
  class TAG,PHASE,MIX,OLD,STOP,PREVIEW,PLAN,RESEARCH,RETIRED proposed
```
