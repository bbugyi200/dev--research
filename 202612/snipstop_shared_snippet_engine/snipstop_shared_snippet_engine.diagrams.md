# Diagram proposals: Snipstop: one composable snippet engine for SASE, Bob Mac Capture, and the terminal

Proposals for the swarm linker, not a report. Each diagram restates only what the source
report says.

```yaml
source: research:202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine__final.md
producer: research.75.image
check: "mmdc 12.0.0 with the PDF-mirroring config rendered 3 of 3 Mermaid diagrams"
```

## capture-word-eligibility

```yaml
anchor: |-
  rejects single-letter direct-`Tab` word triggers by default
question: |-
  Why can I find a snippet but not expand it with Tab?
illustrates: |-
  The proposed Capture profile controls which global snippets appear in the finder, while trigger length and surrounding prose determine whether Tab can expand them.
caption: "Capture would let you find single letters such as `h` while reserving direct Tab for eligible words in prose."
review: "744.741×984 px, fit 87.7%, question and visual checks passed after 1 revision"
```

```mermaid
---
title: "Why can I find a snippet but not expand it with Tab?"
accTitle: "Proposed default for global word triggers in Bob Mac Capture"
accDescr: "The finder includes exported words. Single letters are search-only by default. Other words must also pass the prose guard for Tab."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 14
    wrappingWidth: 220
---
flowchart TD
  WORD["`**Global word trigger**<br/>Proposed Capture defaults`"]
  FILTER{{"`**Single line, no**<br/>**required variables?**`"}}
  OUT["`**Excluded from Capture**<br/>cb and cbb span lines`"]
  FIND["`**Searchable**<br/>Ctrl-G S opens the finder`"]
  SHORT{{"`**Single letter?**`"}}
  PICK["`**Finder only**<br/>h unless allowlisted`"]
  PROSE{{"`**Prose guard passes?**`"}}
  BLOCK["`**No expansion here**<br/>@gh starts with @`"]
  TAB["`**Tab can expand**<br/>fe → for example`"]
  WORD -.-> FILTER
  FILTER -.->|No| OUT
  FILTER -.->|Yes| FIND
  FIND -.-> SHORT
  SHORT -.->|Yes| PICK
  SHORT -.->|No| PROSE
  PROSE -.->|No| BLOCK
  PROSE -.->|Yes| TAB
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class WORD,OUT,PICK,BLOCK focus
  class FILTER,SHORT,PROSE decision
  class FIND,TAB outcome
  class WORD,OUT,PICK,BLOCK,FILTER,SHORT,PROSE,FIND,TAB proposed
```

## sase-reader-cutover

```yaml
anchor: |-
  This retires the dual Python/Rust YAML reader split (T3).
question: |-
  Why switch both SASE readers together?
illustrates: |-
  In the proposed transition, the editor and completions would share one reader, and leftover `ace.snippets` keys would trigger a migration warning.
caption: "Moving both readers together would keep deleted snippets from reappearing in shell completions or the language server."
review: "665.734×744 px, fit 98.1%, question and visual checks passed after 1 revision"
```

```mermaid
---
title: "Why switch both SASE readers together?"
accTitle: "Where SASE gets static snippets today and after the proposed switch"
accDescr: "Python and Rust read the old catalog independently. Both paths would use snipstop-core. Leftover keys would trigger a migration warning during the transition."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 12
    wrappingWidth: 180
    subGraphTitleMargin:
      top: 6
      bottom: 16
---
flowchart TB
  subgraph NOW["Today"]
    direction LR
    A["`**sase.yml**<br/>ace.snippets`"]
    PY["`**Python**<br/>Snippet reader`"]
    RS["`**Rust**<br/>Snippet reader`"]
    UI["`**Terminal UI**<br/>and editor helper`"]
    LSP["`**Shell completions**<br/>and language server`"]
    A --> PY
    A --> RS
    PY --> UI
    RS --> LSP
  end
  subgraph NEXT["Proposed transition"]
    direction LR
    B["`**snippets.yml**<br/>Global and SASE`"]
    SHARED["`**snipstop-core**<br/>Shared reader`"]
    UI2["`**Terminal UI**<br/>and editor helper`"]
    LSP2["`**Shell completions**<br/>and language server`"]
    OLD["`**sase.yml**<br/>Old snippet keys`"]
    HINT["`**Migration warning**<br/>No automatic merge`"]
    B -.-> SHARED
    SHARED -.-> UI2
    SHARED -.-> LSP2
    OLD -.->|"If present"| HINT
  end
  NOW ~~~ NEXT
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class A,PY,RS,UI,LSP,UI2,LSP2 muted
  class B,SHARED focus
  class OLD,HINT risk
  class B,SHARED,UI2,LSP2,OLD,HINT proposed
  style NOW fill:none,stroke:#6B7280
  style NEXT fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```

## capture-refresh-fallbacks

```yaml
anchor: |-
  validates UTF-16 bounds against each entry's `NSString.length`, and swaps an immutable snapshot pointer.
question: |-
  Which snippets survive a failed refresh?
illustrates: |-
  Bob Mac Capture would check UTF-16 offsets before replacing its snapshot and distinguish a missing or timed-out command from a configuration syntax error.
caption: "A syntax error would preserve the last valid snapshot, while a missing or timed-out Snipstop would leave the built-in em dash."
review: "659.75×652 px, fit 98.9%, question and visual checks passed after 1 revision"
```

```mermaid
---
title: "Which snippets survive a failed refresh?"
accTitle: "Proposed snapshot refresh outcomes in Bob Mac Capture"
accDescr: "A missing executable or timeout leaves the built-in em dash. A configuration syntax error keeps a previous valid snapshot marked stale. A successful export replaces the snapshot after UTF-16 checks."
config:
  flowchart:
    rankSpacing: 22
    nodeSpacing: 14
    wrappingWidth: 210
---
flowchart TD
  STORE["`**Capture refresh**<br/>Proposed Snipstop export`"]
  Q{{"`**Export result?**`"}}
  FALL["`**Built-in fallback**<br/>Em dash only`"]
  KEEP["`**Last valid snapshot**<br/>Keep and mark stale`"]
  TEST["`**UTF-16 offsets**<br/>Check text bounds`"]
  SWAP["`**New snapshot**<br/>Swap into memory`"]
  STORE -.-> Q
  Q -.->|"Missing tool<br/>or timeout"| FALL
  Q -.->|"JSON returned"| TEST
  Q -.->|"Configuration<br/>syntax error"| KEEP
  TEST -.->|"Within bounds"| SWAP
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class STORE,TEST,SWAP focus
  class Q decision
  class FALL,KEEP risk
  class STORE,Q,TEST,SWAP,FALL,KEEP proposed
```
