# How to run a swarm from one Bob task

**Swarm blocks are enabled.** On 1 January 2027, `sase bob doctor` confirmed
swarm support, and the active configuration had dispatch and enforcement on.
The [size check](https://github.com/bobs-org/sase-bob/blob/660d4fdb3deb20c929e87a7a0a4b14beb96a3554/docs/dispatch.md#L360-L383)
asks you to **Launch** or **Drop** at nine or more agents, including any owner
SASE adds. Other approval rules still apply.

## Try two models on the same task

**Draft.** Put one [`sase` fence directly under the task](https://github.com/bobs-org/bob-cli/blob/ac3f16561b5994e6c2c364d1cac5088bcea83377/docs/task-anatomy.md#L93-L99),
indented one tab. A fence inside a note or requirement stays inert. Leave
`#agent` off while editing.

````markdown
- [ ] #task Fix the cache ^cache-fix
	```sase
	%{%m:opus | %m:sonnet}
	```
````

**Preview.** For this example in `work.md`, run
`sase bob preview --task '[[work#^cache-fix]]'`. Substitute your note and block ID.
The [preview](https://github.com/bobs-org/sase-bob/blob/660d4fdb3deb20c929e87a7a0a4b14beb96a3554/docs/commands.md#L746-L764)
shows who waits for whom. A ◆ marks the owner SASE added.

**Launch.** Add `#agent` to the task line before `^cache-fix`. Bob keeps the
recipe when it takes the tag. Follow all three agents on one card.

```mermaid
---
title: "Why does this fork start three agents?"
accTitle: "Two proposals and one shared result"
accDescr: "Opus and Sonnet each propose a fix. The land agent waits for both diffs and returns one result."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 32
---
flowchart TD
  TASK["`**Bob task**<br/>Fix the cache`"]
  A["`**Opus**<br/>Saves a diff`"]
  B["`**Sonnet**<br/>Saves a diff`"]
  L["`**land**<br/>One result`"]
  TASK -->|same brief| A
  TASK -->|same brief| B
  A -->|diff A| L
  B -->|diff B| L
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class TASK muted
  class A,B focus
  class L outcome
```

*`land` waits for both proposed fixes, then chooses or combines them into
one result.*

**[Capture shortcut](https://github.com/bobs-org/bob-cli/blob/ac3f16561b5994e6c2c364d1cac5088bcea83377/docs/capture.md#L1326-L1375).**
To set the original recipe and request a run on an existing task in one edit,
enter `@work+cache-fix %o:agent %sase: %{%m:opus | %m:sonnet}` in Capture.
Replace `work` and `cache-fix` with your route and task ID. Omit `%o:agent`
to save a draft.

## Choose how the work ends

To give the [final agent](https://github.com/sase-org/sase/blob/a5ce623f52a8564130805740543e169461d27577/docs/reference/work-units/bead-work.md#L203-L240)
your own selection rule, replace the fence contents with these lines.

```text
%{%m:opus | %m:sonnet}
---
%wait
Choose the smallest fix that passes the tests.
```

`---` starts a step. Bare `%wait` waits for **every agent in the previous step**.
This step takes the place of `land`, so the total stays at three.

For two draft plans and one approval, put `#plan` before the fork. For a
[research swarm](https://github.com/bobs-org/sase-bob/blob/660d4fdb3deb20c929e87a7a0a4b14beb96a3554/docs/dispatch.md#L294-L323),
use `#research_swarm` on its own. That macro supplies its own team.
