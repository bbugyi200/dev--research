# Diagram proposals: Evaluating Paperclip: Value for Individual Developers and Teams

Proposals for the swarm linker. Each figure draws only on the lead report.

```yaml
source: research:202612/paperclip_value/paperclip_value__final.md
producer: research.73.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 4 of 4 Mermaid diagrams"
```

## shared-agent-accounts

```yaml
anchor: |-
  One shared engineering agent can bill Alice's AI account on Alice's tasks
question: |-
  Whose account does a shared agent use?
illustrates: |-
  Paperclip uses the responsible person’s GitHub identity for managed commands and lets the team choose personal or shared AI billing.
caption: GitHub access fails if the responsible user lacks a grant, even when the team shares an AI account.
review: "712.737×536 px, fit 91.6%, question and visual checks passed, 1 revision"
```

```mermaid
---
title: "Whose account does a shared agent use?"
accTitle: "GitHub identity and AI billing for shared agents"
accDescr: "Managed GitHub commands use the responsible human’s identity and fail if the grant is missing. AI connections can bill a personal account or a team pool. Removing a member revokes their personal connection grants."
config:
  layout: dagre
  flowchart:
    rankSpacing: 22
    nodeSpacing: 14
    wrappingWidth: 200
---
flowchart TD
  AGENT["`**Shared agent**<br/>Human-initiated work`"]
  USER["`**Responsible user**<br/>Gave the instructions`"]
  GIT{{"`**Has GitHub access?**`"}}
  AI{{"`**AI billing mode?**`"}}
  OWN["`**User’s identity**<br/>Even on retries`"]
  FAIL["`**Access fails**<br/>No substitute`"]
  PERSONAL["`**Individual**<br/>User’s account`"]
  POOL["`**Team pool**<br/>Limited scope`"]
  LEFT["`**Personal grants**<br/>Revoked`"]
  AGENT -->|"Managed git and gh"| USER
  AGENT -->|"AI connection"| AI
  USER -->|"Needs a grant"| GIT
  GIT -->|Yes| OWN
  GIT -.->|No| FAIL
  AI -->|"Responsible user"| PERSONAL
  AI -->|Shared| POOL
  PERSONAL -->|"Member removed"| LEFT
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class AGENT,USER,OWN,PERSONAL,POOL,LEFT focus
  class GIT,AI decision
  class FAIL risk
```

## github-approval

```yaml
anchor: |-
  per-action rules (`Allowed`, `Ask first` human approval gate, or `Off`)
question: |-
  When can a GitHub action bypass approval?
illustrates: |-
  The tool gateway can require human approval, while a standard-trust shell command with a brokered token can call GitHub directly.
caption: Protect branches and require human review because the gateway’s “Ask first” rule only covers actions routed through it.
review: "730.672×542 px, fit 89.3%, question and visual checks passed, 1 revision"
```

```mermaid
---
title: "When can a GitHub action bypass approval?"
accTitle: "The limits of Paperclip’s Ask first rule"
accDescr: "The gateway can require a human decision on an action. A standard-trust shell command with a brokered token can call GitHub directly, outside that rule."
config:
  layout: dagre
  flowchart:
    rankSpacing: 24
    nodeSpacing: 18
    wrappingWidth: 225
---
flowchart TD
  PATH{{"`**Which GitHub route?**`"}}
  GATE["`**Bound connection**<br/>Resource filters apply`"]
  SHELL["`**Standard-trust shell**<br/>With a brokered token`"]
  RULE{{"`**Which action rule?**`"}}
  ASK["`**Approval**<br/>Human decides`"]
  ALLOW["`**Permitted**<br/>No prompt`"]
  OFF["`**Disabled**<br/>Blocked`"]
  DIRECT["`**Direct GitHub call**<br/>Outside Ask first`"]
  GUARDS["`**Protect branches**<br/>Require review`"]
  PATH -->|"Gateway tool"| GATE
  PATH -->|"Managed git or gh"| SHELL
  GATE -->|"Checks action"| RULE
  RULE -->|"Ask first"| ASK
  RULE -->|Allowed| ALLOW
  RULE -->|Off| OFF
  SHELL -.->|"Can call directly"| DIRECT
  DIRECT -.->|"Recommended"| GUARDS
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class PATH,RULE decision
  class GATE,ASK,ALLOW,OFF,SHELL,GUARDS focus
  class DIRECT risk
```

## private-task-access

```yaml
anchor: |-
  Company owners and admins do **not** silently inherit read access
question: |-
  What does a private task protect?
illustrates: |-
  Paperclip records emergency reads in the audit log and on the task, but an authorized shared agent can still copy facts to external tools.
caption: A private task limits who can read it, yet an authorized agent can still disclose its contents.
review: "664.188×434 px, fit 98.3%, question and visual checks passed, 1 revision"
```

```mermaid
---
title: "What does a private task protect?"
accTitle: "Private task access and the limits of confidentiality"
accDescr: "Non-members see redacted timing and cost information. An emergency read by an owner or administrator creates both an audit entry and a task warning. Authorized agents can still copy facts elsewhere."
config:
  layout: dagre
  flowchart:
    rankSpacing: 28
    nodeSpacing: 18
    wrappingWidth: 220
---
flowchart TD
  TASK["`**Private task**<br/>Subtasks inherit privacy`"]
  META["`**Redacted view**<br/>Timing and cost`"]
  ADMIN["`**Emergency read**<br/>Requires break-glass`"]
  AGENT["`**Shared agent**<br/>Reads contents`"]
  AUDIT["`**Audit log**<br/>Records the read`"]
  NOTICE["`**Task warning**<br/>Visible to readers`"]
  LEAK["`**Disclosure risk**<br/>Shared memory<br/>or external tools`"]
  TASK -->|"Non-member view"| META
  TASK -->|"Owner or admin<br/>in emergency"| ADMIN
  TASK -->|"Authorized read"| AGENT
  ADMIN -->|"Writes"| AUDIT
  ADMIN -->|"Also shows"| NOTICE
  AGENT -.->|"May share facts"| LEAK
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class TASK,ADMIN,AGENT focus
  class META,AUDIT,NOTICE outcome
  class LEAK risk
```

## budget-stops

```yaml
anchor: |-
  Configure it on tight budgets to stop parallel starts from slipping past remaining headroom
question: |-
  When can Paperclip stop work over cost?
illustrates: |-
  Paperclip can reserve funds before a run, count billed cents toward a cap and block work by default when a receipt lacks reliable pricing.
caption: Flat-rate runs add zero dollars but can face reservation holds, while unpriced usage blocks work by default.
review: "699.989×760 px, fit 93.3%, question and visual checks passed, 1 revision"
```

```mermaid
---
title: "When can Paperclip stop work over cost?"
accTitle: "Budget decisions before a run and after usage is reported"
accDescr: "Reservations can hold launches even for subscriptions. Billed spend counts toward dollar limits. Flat-rate subscription runs add zero dollars. An unpriced receipt blocks work by default."
config:
  layout: dagre
  flowchart:
    rankSpacing: 25
    nodeSpacing: 14
    wrappingWidth: 205
---
flowchart TD
  WHEN{{"`**Which budget check?**`"}}
  HOLD["`**Reservation**<br/>Off by default`"]
  START["`**May block runs**<br/>Even flat-rate ones`"]
  USAGE{{"`**Reliable price?**`"}}
  PRICE{{"`**Billing model?**`"}}
  BILL["`**Dollar budget**<br/>Counts billed cents`"]
  CAP["`**Default limits**<br/>Warn at 80%<br/>Pause at 100%`"]
  FLAT["`**Claude or Codex**<br/>Flat rate adds $0`"]
  QUOTA["`**Provider quota**<br/>Display only`"]
  MISS["`**Default stop**<br/>Unpriced usage`"]
  FIX["`**Fix pricing**<br/>Or allow unpriced<br/>usage`"]
  WHEN -.->|"Optional at launch"| HOLD
  HOLD -.->|"Budget too low"| START
  WHEN -->|"Complete usage receipt"| USAGE
  USAGE -->|Yes| PRICE
  PRICE -->|Metered| BILL
  PRICE -->|Subscription| FLAT
  USAGE -.->|"No"| MISS
  BILL -->|"Triggers"| CAP
  FLAT -->|"No budget trigger"| QUOTA
  MISS -->|"A higher cap<br/>cannot lift it"| FIX
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class WHEN,USAGE,PRICE decision
  class HOLD,BILL,CAP,FLAT,QUOTA,FIX focus
  class START,MISS risk
```
