# Diagram proposals: Release Trains and Merge Queues: Mechanics, Operations, and a Ranked Reading Guide

Proposals for the swarm linker, not a report. Each diagram restates only what the source
report says.

```yaml
source: research:202612/release_trains_merge_queues_reading_guide/release_trains_merge_queues_reading_guide__final.md
producer: research.80.image
check: "mmdc 12.0.0 with the PDF-mirroring config and Puppeteer --no-sandbox rendered 1 of 1 Mermaid diagrams"
```

## semantic-conflict

```yaml
anchor: |-
  Two changes can each be green and still break mainline together
question: |-
  Why can two green branches break mainline?
illustrates: |-
  Two changes can each be green and still break mainline together when one renames a function and another adds a new call to the old name.
caption: "Combining both branches can break mainline: separate green checks miss a new caller that uses a renamed function's old name."
review: "485.703x694 px, fit 100%; question and visual checks passed; every node and edge traced to the semantic-conflict paragraph; 0 revisions"
```

```mermaid
---
title: "Why can two green branches break mainline?"
accTitle: "Two passing branches, one semantic conflict"
accDescr: "One branch renames a function and updates existing callers. Another adds a call to the old name. Both pass alone, but their clean Git merge leaves a broken caller."
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 24
    wrappingWidth: 230
---
flowchart TD
  RENAME["`**Rename function**<br/>Update existing callers`"]
  CALLER["`**Add new caller**<br/>Use the old name`"]
  CHECKA["`**Branch tests pass**<br/>Rename tested alone`"]
  CHECKB["`**Branch tests pass**<br/>New caller tested alone`"]
  MERGE["`**Clean Git merge**<br/>Both changes combined`"]
  BROKEN["`**Broken mainline**<br/>New caller uses old name`"]
  RENAME -->|passes in isolation| CHECKA
  CALLER -->|passes in isolation| CHECKB
  CHECKA -->|includes rename| MERGE
  CHECKB -->|includes new caller| MERGE
  MERGE -->|leaves a semantic conflict| BROKEN
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class RENAME,CALLER,MERGE focus
  class CHECKA,CHECKB outcome
  class BROKEN risk
```
