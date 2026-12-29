# Diagram proposals: How to move the SASE area repos to `bugyi-life`

Proposals for the swarm linker, not a report. Each diagram restates only what the source
report says.

```yaml
source: research:202612/area_repos_move_to_bugyi_life/area_repos_move_to_bugyi_life__final.md
producer: dev-3w.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 3 of 3 Mermaid diagrams"
```

## gtd-agent-runs

```yaml
anchor: |-
  Before switching any clone, launch one `+gtd` agent to test the redirects.
question: |-
  What must a real agent prove on either side of the gtd switch?
illustrates: |-
  The proposed gtd pilot tests a redirected push before the local switch and a direct push afterward, with agent completion and page publication checked both times.
caption: The pilot checks that each +gtd run finishes and publishes its page, first with a redirected push and then a direct one.
review: "716.5×954 px, fit 91.1%, question and visual checks passed, agent runs and arrowheads clear, 1 revision"
```

```mermaid
---
title: "What does the proposed gtd pilot test twice?"
accTitle: "The two agent runs in the proposed gtd pilot"
accDescr: "After all six transfers are verified, a gtd agent pushes through a redirect and publishes its page. Once the area is idle, the local switch lets the next test use the new owner directly."
config:
  sequence:
    actorMargin: 42
    messageMargin: 23
    mirrorActors: false
---
sequenceDiagram
  autonumber
  participant O as Operator
  participant S as SASE
  participant G as GitHub
  O-->>G: Request six gtd transfers
  Note over O,G: The reply can precede the move.
  O-->>G: Poll by repository ID
  Note over O,G: Check all six IDs, visibility and branch heads.
  O-->>S: Launch +gtd
  S-->>G: Commit and push<br/>via the old URL
  Note over S,G: Expect a redirect<br/>to bugyi-life.
  Note over O,S: Check that the agent finished<br/>and its page appeared.
  O-->>S: Hold new launches
  Note over O,S: Wait for agents and<br/>publishing to finish.
  O-->>S: Switch local clones<br/>and restart scheduler
  O-->>S: Test +gtd again
  S-->>G: Commit and push<br/>directly to bugyi-life
  Note over O,S: Check that the agent finished<br/>and its page appeared.
  O-->>S: Release the hold
```

## workspace-paths

```yaml
anchor: |-
  The last approach also leaves a link at the old path
question: |-
  How will SASE and old records both find the moved workspaces?
illustrates: |-
  SASE would use the primary checkout's new origin to find the workspace folder, while older records would reach that same folder through the old path.
caption: Either route reaches the moved workspaces because the proposed switch leaves a link at the old path.
review: "860×541 px, fit 75.9%, question and visual checks passed, both routes clear and panels ordered left to right, 1 revision"
```

```mermaid
---
title: "How can old records still find moved workspaces?"
accTitle: "Workspace lookups today and after the proposed switch"
accDescr: "SASE chooses the workspace folder from the primary checkout's origin. After the proposed move, old records can still reach the same workspaces through a link at the old path."
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 18
    wrappingWidth: 230
---
flowchart TB
  subgraph NEXT["Proposed local switch"]
    P2["`**Origin**<br/>bugyi-life`"]
    R2["`**Records**<br/>Saved path`"]
    L["`**Link**<br/>Old path`"]
    W2["`**Workspaces**<br/>bugyi-life folder`"]
    P2 -.->|"SASE selects"| W2
    R2 -.->|"point to"| L
    L -.->|"leads to"| W2
  end
  subgraph NOW["Today"]
    P1["`**Origin**<br/>bbugyi200`"]
    R1["`**Records**<br/>Saved path`"]
    W1["`**Workspaces**<br/>bbugyi200 folder`"]
    P1 -->|"SASE selects"| W1
    R1 -->|"point to"| W1
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3
  class P1,P2 focus
  class R1,R2,L muted
  class W1,W2 outcome
  class P2,L,W2 proposed
  style NOW fill:none,stroke:#6B7280
  style NEXT fill:none,stroke:#2E7D4F,stroke-dasharray:5 3
```

## clone-urls

```yaml
anchor: |-
  Leave other projects' external checkouts alone.
question: |-
  Which local clones change, and whose remotes must stay untouched?
illustrates: |-
  The proposed switch applies the exact-match rule to the area's clone URLs and separate push URLs while excluding other projects' external checkouts.
caption: Update exact matches in the area's own clones and leave other projects' external checkouts alone so their pushes still work.
review: "598.984×674 px, fit 100.0%, question and visual checks passed, branches and labels clear, 0 revisions"
```

```mermaid
---
title: "Which clone URLs should the proposed switch change?"
accTitle: "Selecting remotes for one area on one machine"
accDescr: "Leave other projects' external checkouts alone. In the area's own clones, change only exact matches for an old repository name, including separate push URLs."
config:
  flowchart:
    rankSpacing: 26
    nodeSpacing: 25
    wrappingWidth: 265
---
flowchart TD
  EXT{{"`**Another project's<br/>external checkout?**`"}}
  KEEP["`**Leave it alone**<br/>Changing it blocks pushes`"]
  URL["`**Check each URL**<br/>Include separate push URLs`"]
  MATCH{{"`**Exact old repo name?**`"}}
  SKIP["`**Keep URL**<br/>No exact match`"]
  SET["`**Update URL**<br/>Use bugyi-life`"]
  EXT -.->|"Yes"| KEEP
  EXT -.->|"No, area's own clone"| URL
  URL -.-> MATCH
  MATCH -.->|"No"| SKIP
  MATCH -.->|"Yes"| SET
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class EXT,MATCH decision
  class KEEP,URL,SKIP muted
  class SET outcome
  class KEEP,URL,SKIP,SET proposed
```
