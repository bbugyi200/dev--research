# Diagram proposals: Bob → SASE delegation: one gesture, one link, one card

Proposals for the swarm linker, not a report. Each diagram restates only what the source
report says.

```yaml
source: research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md
producer: research.6t.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 1 of 1 Mermaid diagrams"
```

## return-publication-gate

```yaml
anchor: |-
  A `done` close is refused with a teaching error until return fields exist and ≥1
question: |-
  What must pass before a done return can be shown as review?
illustrates: |-
  A done close needs return fields and evidence or an explicit no-evidence reason, and review publishes only after host completion succeeds.
caption: Either evidence or an explicit waiver must accompany complete return fields; successful host completion then permits review, with waived evidence amber.
review: "558.972x1030 px, fit 86.7%; question and visual checks passed; source traced; 1 revision across 2 look rounds"
```

```mermaid
---
title: "Proposed: when is a return ready for review?"
accTitle: "Proposed return validation and review publication"
accDescr: "A done return needs complete return fields and either attached evidence or an explicit no-evidence reason. Either valid route then needs successful host completion before review can appear. Missing fields or evidence justification refuse the close; failed host completion shows failed, needs attention. A waived-evidence return stays amber."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 16
    wrappingWidth: 200
---
flowchart TD
  FIELDS{{"`**Return fields complete?**`"}}
  EVID{{"`**Evidence attached?**`"}}
  WAIVER{{"`**Explicit waiver reason?**`"}}
  REFUSE["`**Close refused**<br/>Teaching error`"]
  HOST{{"`**Host completion succeeds?**`"}}
  FAIL["`**Failed**<br/>Needs attention`"]
  REVIEW["`**Ready for review**<br/>Amber if evidence waived`"]
  FIELDS -.->|Yes| EVID
  FIELDS -.->|No| REFUSE
  EVID -.->|No| WAIVER
  EVID -.->|Yes| HOST
  WAIVER -.->|No| REFUSE
  WAIVER -.->|Yes| HOST
  HOST -.->|No| FAIL
  HOST -.->|Yes| REVIEW
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class FIELDS,EVID,WAIVER,HOST decision
  class REVIEW outcome
  class REFUSE,FAIL risk
```
