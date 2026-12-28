# Diagram proposals: Show a Bob task's research reports on its bead

Proposals for the swarm linker, not a report. Each diagram restates only what the source
report says.

```yaml
source: research:202612/bob_task_report_links/bob_task_report_links__final.md
producer: dev-2z.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 3 of 3 Mermaid diagrams"
```

## fresh-workspace-read

```yaml
anchor: |-
  Look in the workspace first. If the report isn't there, use the hidden clone
question: |-
  How would a fresh workspace read a report in its own project?
illustrates: |-
  Where a fresh workspace now returns “missing”, the proposed reader would check SASE’s copy of the project and fetch once if the report is absent there too.
caption: With or without the project option, the proposed reader would try SASE’s copy before fetching a missing report.
review: "695.906×563 px, fit 93.8%. Question and visual checks passed after 1 revision. The two starting conditions match, and the two fallback branches are legible."
```

```mermaid
---
title: "How would a fresh workspace read its own project’s report?"
accDescr: "Today the read reports missing without the research checkout. The proposal checks the workspace, then SASE’s project copy on a miss, and fetches once if both miss."
config:
  flowchart:
    rankSpacing: 20
    nodeSpacing: 20
    wrappingWidth: 230
---
flowchart TD
  subgraph PLAN["Proposed reader"]
    W1["`**Workspace**<br/>No research clone`"]
    C{{"`**In SASE’s project copy?**`"}}
    R["`**Read report**<br/>Use SASE’s copy`"]
    F["`**Fetch once**<br/>No local file`"]
    W1 -.->|Report absent| C
    C -.->|Yes| R
    C -.->|No| F
  end
  subgraph TODAY["Today"]
    W0["`**Workspace**<br/>No research clone`"]
    M["`**Read fails**<br/>Returns “missing”`"]
    W0 -->|Report absent| M
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class W0,W1,R,F focus
  class M risk
  class C decision
  class W1,C,R,F proposed
  style TODAY fill:none,stroke:#C0392B
  style PLAN fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```

## confirm-project

```yaml
anchor: |-
  Accept only `linked`, in the expected project.
question: |-
  How would sase-bob tell reports with identical paths apart?
illustrates: |-
  The proposed check would use the saved remote or the repository’s current GitHub name to identify the project before confirming the file there.
caption: Only a confirmed match in the expected project would change the row, so slow or failed checks would leave it alone.
review: "499.23×868 px, fit 100.0%. Question and visual checks passed after 1 revision. Both match routes and both fallback paths are clear, with no crossings."
```

```mermaid
---
title: "How would sase-bob tell identical paths apart?"
accDescr: "Either a direct remote match or the current GitHub name identifies the project. A slow or failed check or any result other than linked in that project keeps today’s row."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 28
    wrappingWidth: 260
---
flowchart TD
  PROJ["`**Match saved Git remote**<br/>Use sase repo list`"]
  NAME["`**Check GitHub**<br/>Compare current name`"]
  CHECK["`**Confirm the file**<br/>One resolve call per bead`"]
  VALID{{"`**Linked in expected project?**`"}}
  ROW["`**Report row**<br/>Name project and path`"]
  KEEP["`**Keep today’s row**<br/>Dispatch proceeds`"]
  PROJ -.->|If renamed| NAME
  PROJ -.->|Direct match| CHECK
  NAME -.->|Name matches| CHECK
  CHECK -.->|Result| VALID
  VALID -.->|Yes| ROW
  VALID -.->|No| KEEP
  CHECK -.->|Slow or failed| KEEP
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class PROJ,NAME,CHECK,KEEP focus
  class VALID decision
  class ROW outcome
  class PROJ,NAME,CHECK,VALID,ROW,KEEP proposed
```

## report-privacy

```yaml
anchor: |-
  a public bead can already show a private report's title.
question: |-
  What would keep a private report’s title and path off public pages?
illustrates: |-
  The public bead would hide titles unless the report repository is public, while SASE would log cross-project reads without publishing a link.
caption: A public bead would count private reports without naming them, and the reader would keep cross-project links out of public view.
review: "705.922×443 px, fit 92.5%. Question and visual checks passed after 1 revision. The two owners are distinct, and the unknown visibility branch clearly leads to a count."
```

```mermaid
---
title: "What would stay private when a report is linked or read?"
accDescr: "On a public bead, private or unknown report visibility gives only a count. A read from another project goes into the audit log without publishing a link."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 22
    wrappingWidth: 212
---
flowchart TB
  subgraph BEAD["Public bead · sase-bob proposal"]
    VIS{{"`**Report repository public?**`"}}
    CNT["`**Count only**<br/>Hide the title`"]
    SHOW["`**May name it**<br/>If eligible`"]
    VIS -.->|No or unknown| CNT
    VIS -.->|Yes| SHOW
  end
  subgraph READ["Reader · SASE proposal"]
    OTHER["`**Report read**<br/>From another project`"]
    LOG["`**Audit only**<br/>Publish no link`"]
    OTHER -.->|Log the read| LOG
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class VIS decision
  class OTHER,SHOW focus
  class CNT,LOG outcome
  class VIS,CNT,SHOW,OTHER,LOG proposed
  style BEAD fill:none,stroke:#3B78C2,stroke-dasharray:5 3
  style READ fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```
