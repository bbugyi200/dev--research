# Can a Bob task run any SASE macro?

[sase-bob](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/src/bob_sase/sase_block.py#L310) · 2026-12 · Public research edition

**Feasible. I’d size full support for the SASE prompt composer as xlarge.**
Arbitrary agent teams in one project on one machine are a **large** first release.
Full support also has to handle skipped agents, cross-project writes and remote
failures.

Two **medium** changes can ship first. Reject recipes that silently change
meaning, then offer a preview. SASE can already expand a swarm into several
prompts. The hard part is tracking one task through all those agents and retries.

## What works today?

Of 48 test inputs, the [composer preview](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/ace/tui/launch_count.py#L132)
planned multiple agents for **14**. Only **two** of those passed both Bob’s recipe
checks and the task compiler. Both used `#research_swarm`. The sample includes
variants of the same feature.

![Bob matches the initial counts for ordinary workers and research swarms. It refuses splits, repeats, variants and multiple projects. Two other swarms, a guard and a process compile as one worker.](bob_macro_agnostic_recipes__coverage.png)

*Matching counts are only a first check. The last four examples all passed as
single workers. [Scalable chart](bob_macro_agnostic_recipes__coverage.svg)*

- **Lost work.** The [declaration check](https://github.com/sase-org/sase-core/blob/5e4d03fbe0e10f5d045181a85ef1ea13951f0623/crates/sase_core/src/editor/sase_block/analyze.rs#L611)
  looks for a `swarm` tag. An untagged test macro planned three agents. Expanding it
  inside Bob’s single worker kept [only the first step](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/macro/_processor_render.py#L159).
  [`#sase/reads(topic=agents)`](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/sase/macros/reads.md#L45) planned four in its
  project. Bob’s injected `%id` collided with the first agent’s ID during extraction.
- **Guards and processes.** Extraction kept `%if::` and `%proc` as metadata and
  stripped them from the text. The [bead launcher](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/agent/launch_cwd_bead_work.py#L184)
  builds ordinary agent slots, bypassing the [coordinator](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/agent/direct_typed_launch.py#L171)
  that evaluates guards and starts processes. That risks an unguarded worker or a
  missing process. Static [`%if(should_run=false)`](https://github.com/sase-org/sase-core/blob/5e4d03fbe0e10f5d045181a85ef1ea13951f0623/crates/sase_core/src/agent_launch/fanout.rs#L63)
  did remove the segment.

## What should change?

Keep `bob-cli` simple. It [stores the recipe](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/src/native/note_tasks/sase_blocks.rs#L149)
in a task’s `sase` block as written. Today the [compiler](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/bead/work_sase_block.py#L116)
recognizes one worker or one declared swarm. [`task_dispatch`](https://github.com/sase-org/sase-core/blob/5e4d03fbe0e10f5d045181a85ef1ea13951f0623/crates/sase_core/src/macro_catalog/task_dispatch.rs#L124)
only supports research delivery. Keep it for special handling such as supplying
the research prompt. Even if every swarm declared it, handwritten teams would still fail.

```mermaid
---
title: "How could Bob reuse the composer’s planner?"
accTitle: "Today’s launch paths and the shared planning proposal"
accDescr: "Today a Bob block compiles separately for one worker or a research swarm. In the proposal either input uses the composer’s planner. Bob then checks ownership, destinations and cost before launch."
config:
  layout: dagre
  flowchart:
    rankSpacing: 22
    nodeSpacing: 14
    wrappingWidth: 192
---
flowchart TB
  subgraph NEXT["Proposed"]
    direction TB
    C2["`**Composer**`"] --> P2["`**SASE planner**<br/>Expand the prompt`"]
    B2["`**Bob block**`"] -.-> P2
    P2 -->|"Composer"| L2["`**SASE launch**`"]
    P2 -.->|"Bob"| O["`**Bob checks**<br/>Owner, writes, cost`"]
    O -.->|"Approved"| L2
  end
  subgraph NOW["Today"]
    direction TB
    C1["`**Composer**`"] --> P1["`**SASE planner**<br/>Expand the prompt`"]
    B1["`**Bob block**`"] --> K["`**Block compiler**<br/>One worker or a<br/>research swarm`"]
    P1 -->|"Agents or<br/>processes"| L1["`**SASE launch**`"]
    K -->|"Agents only"| L1
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class C1,P1,B1,C2,P2,B2,L1,L2 focus
  class K risk
  class O outcome
  class O proposed
  style NOW fill:none,stroke:#6B7280
  style NEXT fill:none,stroke:#2E7D4F
```

*Sharing the planner lets Bob support new swarms without adding a special case
for each one. Bob still checks the plan before sharing data or starting work.*

Have `sase` and `sase-core` [preview the recipe](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/agent/launch_slots.py#L128)
in the selected project with its macros, local definitions and inputs. Ask for
missing required values. At launch, resolve names and waits and recheck the
approved plan. Generalize `sase-bob`’s [research-specific tracking](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/src/bob_sase/harvest.py#L2217)
so it can follow any team through completion.

## Who answers, and when?

A **bead** is SASE’s work record for a task. In the six-agent research plan below,
[all six launch records](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/bead/work_env.py#L126) identify the bead for cancellation.
Only the lead gets the assignment. The [answer instructions](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/src/bob_sase/draft.py#L919)
go further and name who delivers the result.

```mermaid
---
title: "Who owns the bead? Who answers?"
accTitle: "Research question with images and audio"
accDescr: "Two researchers feed the lead, who owns the task bead. The image and audio agents wait for the lead. The linker waits for all three to publish the report and answer the question."
config:
  flowchart:
    rankSpacing: 32
    nodeSpacing: 38
    wrappingWidth: 220
---
flowchart TD
  A["`**Researcher A**`"] --> F["`**Lead**<br/>Owns the bead`"]
  B["`**Researcher B**`"] --> F
  F --> I["`**Image agent**`"]
  F --> P["`**Linker**<br/>Publishes and answers`"]
  F --> U["`**Audio agent**`"]
  I --> P
  U --> P
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  class A,B,I,U muted
  class F outcome
  class P focus
```

*With image and audio enabled, the linker waits for all three incoming results,
publishes the report and answers the question.*

With `plan=true`, the planner owns the bead. It answers or hands that duty to the
agent finishing its approved plan. Order alone is unreliable. After two model
variants, a reviewer using [bare `%wait`](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/docs/reference/macros/multi-agent-prompts.md#L18)
waits for just the last variant.

**Keep one assignee and authorize one agent at a time to return the result.**
Honor an explicit assignment and reject conflicts. Default to the sole worker.
For a team, suggest an agent that waits for all required work. If the choice is
unclear, ask the author. Add an agent to combine results only on request and
include it in the preview and budget.

## Other hard questions

| Question | Recommended answer |
| --- | --- |
| When is a run successful? | Wait for required agents and commits. Verify the return and any [required answer or report](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/docs/dispatch.md#L1311). Show optional failures separately. A person still [files the answer](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/docs/questions.md#L131). |
| What survives a retry? | Save the approved plan privately with [run IDs](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/src/bob_sase/harvest.py#L3410), names, waits and destinations. Recheck access and launch records. Start only missing work. Resolve uncertain starts before retrying. A redo replans. |
| What can a macro see or publish? | Give each role only the [quoted task data](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/bead/work_sase_swarm.py#L169) it needs. Infer [destinations](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/macro/_sase_block_models.py#L251) across steps, including linked repos and services. For private tasks, [verify all are private](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/src/bob_sase/visibility.py#L155). Pause if an undeclared macro’s writes can’t be bounded. |
| Who commits? | Keep [workspaces and linked checkouts](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/docs/reference/agents/workspaces.md#L36) separate. Allow one writer per repo and branch at first. The host finalizes each agent’s changes. Pass commits or artifacts across waits. |
| Which machine runs it? | Keep the [claiming machine](https://github.com/bobs-org/bob-cli/blob/d345828deb2eb1ca3f3336043023af1f72ab575f/src/native/agents/ownership.rs#L210) as sole Bob writer. Run there first. Later, let remote workers return results to it. Bob [refuses `%dispatch`](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/src/bob_sase/sase_block.py#L510) even when compilation succeeds. |
| How much can start unattended? | Even one [`#!sync` slot](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/macros/sync.yml#L18) can repeat an agent step. Add configurable per-task budgets for agents and processes alongside [request limits](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/docs/dispatch.md#L112). Ask when over budget, counts are uncertain or [commands need approval](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/src/bob_sase/launch_gate.py#L323). |
| What if nobody can answer? | Use [SASE’s guard rules](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/docs/reference/macros/directive-syntax.md#L423) to distinguish skips from errors. Record process exit status separately. If no agent can answer a question, leave it open and explain why. |

## What can ship separately?

| Step | Deliverable | Size |
| --- | --- | --- |
| **0. Prevent misruns** | Reject unsupported expansions, script guards and processes at intake and compilation. Preserve existing research recipes. | Medium |
| **1. Preview** | Show agents, inputs, waits, known destinations and limits. Flag missing inputs and uncertain counts. | Medium |
| **2. One project, one machine** | Enable swarms, splits, repeats, variants, frontmatter and custom names with ownership, tracking, budgets, team cancellation, retries and commit checks. | Large |
| **3. Conditional work** | Track guard outcomes, processes and standalone workflows, including skipped or agentless runs. | Large |
| **4. Multiple destinations** | Coordinate cross-project writes, remote execution, lost acknowledgments and cancellation. | Large |

**Preview can ship before tracking** because it [reserves nothing](https://github.com/sase-org/sase/blob/35f95fcafb71ae138062d1b5dc1114d41ad7d265/src/sase/agent/launch_slots.py#L16).
Keep new team launches off until step 2.
Test by interrupting a launch after the first worker starts. After recovery,
expect one run per worker and one answer. Defer steps 3 and 4 until needed.

**For now,** place [`#bob(<task>)`](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/docs/macro.md#L41)
in one worker’s composer prompt. Verify the claim, since a [failed bind](https://github.com/bobs-org/sase-bob/blob/392f904d1fabcc05802df010cd3b45201eeb8617/docs/macro.md#L216)
can leave that worker running without a task link.

## Evidence

I compared read-only planning, `sase-bob` intake with plan and research capabilities
enabled, and dry-run compilation. Separate probes checked expansion, assignments
and directive extraction. I launched no agents or processes. Code links pin the revisions reviewed.
Sizes and policies are recommendations.

[Block guide](sase_blocks_user_guide.md) · [Earlier design study](sase_macro_code_blocks/sase_macro_code_blocks__final.md) · [All topics](public_repositories.md)

## Change History

| Date | Author | Change |
| --- | --- | --- |
| 2026-12-26 | Claude (Opus 5.6) | First draft, based on the code, docs and planning tests listed above |
| 2026-12-26 | Codex (gpt-6.3-astra) | Revised the difficulty ratings and split independent fixes and preview from tracked team launches, conditional work and remote execution. |
| 2026-12-26 | Codex (gpt-6.3-astra) | Reran the planning probes, checked Bob intake and rebuilt the coverage chart in SVG and PNG. Distinguished script guards from static conditions and qualified runtime risks. |
| 2026-12-26 | Codex (gpt-6.3-astra) | Redrew the planning and ownership diagrams. Corrected the lead, linker and planner roles and made the extra reviewer optional. |
| 2026-12-26 | Codex (gpt-6.3-astra) | Revised completion, retry, privacy and budget rules. Added workspace, linked repo, commit, machine and agentless workflow decisions. |
| 2026-12-26 | Codex (gpt-6.3-astra) | Qualified the manual workaround, replaced the source list with pinned links beside claims and removed local inventory and tracking details. |
