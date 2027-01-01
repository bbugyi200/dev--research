# Make the last agent test what the others found

**Verdict.** The [first report](swarm_landing_better_result.md) names the right default, [`#bd/land_task`][builtin]. **Pilot a short wrapper around it in one project.** Ask the owner to use the other attempts to find and repair gaps, then say which check showed a gain. Drop the promise to beat an untouched winner every time.

## 1. Some swarms have no winner to improve

[Bob stores the block][bob] and [sase-bob calls SASE's planner][bridge]. When several agents have nobody waiting for them, SASE [adds a `land` agent as owner][owner] that [waits for those branches and calls the macro tagged `land_task`][land]. A single agent downstream of everyone already owns the task. [Declared swarms][declared] like `#research_swarm` choose their own owner.

The built-in allows picking **or combining** diffs, asks for the best parts of drafts and favors proof over votes. A [live landing](bob_swarm_blocks_how_to__final.md#where-this-came-from) credits one report for a planning bug and another for the capture workflow. What is missing is a duty to challenge the preferred result, including assumptions everyone shares.

[Results][results] can include earlier dependencies in the same launch. An unreadable diff can disappear from the list. A diagnosis, patch and audit might all be needed. Even with competing solutions, all might fail. **Start with requirements.** Keep a viable approach when available and rebuild from verified findings when necessary. Passing the same suite twice establishes a tie on those checks. It cannot prove superiority.

```mermaid
---
title: "How can a rejected patch improve the fix?"
accTitle: "Illustrative check for an empty batch"
accDescr: "Use patch B's edge case against patch A. If A writes to storage on empty input, fix it. Otherwise retain A and consider the test on its merits."
config:
  flowchart:
    rankSpacing: 24
    nodeSpacing: 32
    wrappingWidth: 255
---
flowchart TD
  A["`**Patch A**<br/>Simple fix`"]
  B["`**Patch B**<br/>Risky rewrite, useful test`"]
  C["`**Check the requirement**<br/>Empty batches must skip writes`"]
  Q{{"`**Does A write anyway?**`"}}
  Y["`**Repair A**<br/>Keep the regression test`"]
  N["`**Keep A**<br/>Add only missing coverage`"]
  F["`**Verify the result**<br/>Zero writes and passing checks`"]
  A -->|Take the implementation| C
  B -->|Extract the case| C
  C -->|Try an empty batch| Q
  Q -->|Yes| Y
  Q -->|No| N
  Y --> F
  N --> F
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class A,B,C focus
  class Q decision
  class Y,N,F outcome
```

*In this illustration both patches inform the check, and either outcome leads to verification of the final code.*

## 2. Delivery depends on the task

[SASE gives members][prompt] a task brief and their step. They report to the owner and cannot return, answer or close the task. The owner receives quoted `wait.results`. The proposal says to deliver every kind of result found. Instead, use each as evidence for the requested deliverable.

| Input | Problem and repair |
| --- | --- |
| Diffs | [Forks normally save patches][diffs]. The proposal runs each attempt's new tests against every attempt before applying the patches. The owner gets patch paths. Replaying all pairs requires separate setups and compatible test interfaces. Inspect each patch, port a decisive behavioral case and check the final tree. |
| Commits | One branch can commit while another saves a patch. Check landed changes together on current code. Apply only missing changes and repair conflicts on top. |
| Reports | Restore the built-in's instruction to explain disagreements and cite the stronger evidence. Register one requested report. An artifact can also be [a plan draft][draft]. |
| Plans | Members validate and register drafts without proposing. The owner proposes one plan **before changes**. Move verification, delivery, return and closure into that plan for the finisher. |
| Answers | Explain material disagreements in the answer. Task instructions take priority over the generic return reminder. [Bob's answer command][answer] records the return itself. [Keep the answer out of the bead][privacy], including the close note. |

## 3. Change the instructions before changing models

The December 2026 agent index on one machine shows a median **98** active named sessions per day including workflow rows, **94** using agent rows alone. I counted distinct project and session pairs per day, falling back to agent name. Agent group labels identify **197** epic groups and **84** research groups. I found zero same-stem pairs ending in different model names that month. Custom names escape this search, and the live example came in January.

Through the first report’s January 1 cutoff, I counted **74** nonempty `grill_notes` lists in **72** sessions since December 23, with a median of **9** entries. Self-reported edits show a review habit. They cannot measure gains. Borrow `#grill`'s high-confidence edits and `#prs/compare`'s search for useful parts of rejected work. Leave research leads and epics alone.

For a hard fork, ask members to **end with evidence and a case that could disprove their result**. Put that on the fork because the land macro runs later. For a one-off question, a [final step with `%wait`][owner] immediately after a fork can request the same challenge. That step owns delivery and bypasses the macro.

### Exact pilot macro

Give `land_better.md` the [role tag][tag] and call the built-in by name to retain its handling of each result type. A tie at the highest priority blocks automatic landing.

````markdown
---
description: Use every attempt to check and improve one result.
tags: land_task
input:
  bead_id: word
---

Read the refinements below before acting.

#bd/land_task({{ bead_id }})

These refinements take precedence over that procedure.

- Deliver only what the current bead requires. Read artifact references
  through `sase artifact read`. A registered draft is still a draft.
- If planning is required, assess drafts and propose one plan before
  changing anything. Assign verification, delivery, return and closure
  to the finisher in the plan. End this turn through /sase_final without
  returning or closing.
- Compare every available contribution against the requirements.
  Integrate complementary work. For alternatives, start with the
  strongest viable approach. If none works, build from verified facts.
- Test the strongest objection, unique findings and critical shared
  assumptions against sources or behavior. Fix gaps even if all missed
  them. Keep only changes that meet a need and survive the check.
- For implementation, check landed commits together. Adapt useful
  regression cases. Reproduce failures before edits when feasible
  and check the final tree in each affected repository.
- In the permitted response, credit decisive inputs. Say what improved,
  how you checked and what remains uncertain. State if no gain was
  verified. Use partial when a human must decide.
- Follow the bead's delivery rules. For Bob questions, `sase bob answer`
  records the return. Never return twice or put the answer in the bead
  or close note. Close only when allowed.
````

**Offline checks.** I reproduced the five cases with the default and both proposals. Two-way, research, three-way and literal plan forks added an owner. An explicit final owner bypassed the tag. The wrapper expanded the built-in once. I also checked mixed commits and diffs, separate branches, a large task and member prompts. `#plan #m_opus_codex` left planning instructions with both members. Use `#plan %{%m:opus | %m:#codex}` for two drafts and one proposal. No macro was installed and no swarm ran. Live approvals and quality remain untested.

## 4. Use five forks as a rehearsal

Judging against the new owner's chosen base misses today's macro and penalizes justified ties. Under independent fair choices without ties, **at least four wins in five occur 6/32 times (18.75%)**.

1. Try one case per row above. Freeze the brief, contributions and repository state. Replay both prompts separately with the same owner model and budget. Simulate approvals, publication and returns.
2. Compare both outputs with each other and the strongest individual submission where applicable. Check requirements and delivery first. For judgment calls, hide authorship, randomize order and allow ties.
3. Log verified gains, regressions, time and cost. Fix any delivery failure. Before wider adoption, repeat on fresh representative tasks with a decision rule set in advance and report uncertainty.

## 5. What the papers justify

| Study | Finding and limit |
| --- | --- |
| [When Agents Disagree, table 2](https://arxiv.org/html/2603.20324v1) | Independent judges scored selection 0.611 and synthesis 0.312 against an Opus baseline, ties worth half. This compares panel selection with one synthesizer across 42 tasks. It never tests selective repair. |
| [SWE-Manager, tables 3–4 and figure 4c](https://arxiv.org/pdf/2601.22956v3#page=12) | A fixed implementer solved 110/198 issues with synthesized proposals (55.6%), 92 with selected ones (46.5%) and 96 directly (48.5%). The trained manager pipeline solved nine outside the source models' combined successes **and missed 31 they solved**. This supports revising plans before coding. It gives no guarantee for finished patches. |
| [Scaling Test-Time Compute, figure 4 and table 3](https://arxiv.org/html/2604.16529v1) | Structured summaries beat raw traces in tournaments. The full method used two rounds of 16 runs plus judging. SASE already points to final replies. The extra benefit of a template remains unknown. |
| [Multi-Agent Teams Hold Experts Back, table 4](https://arxiv.org/html/2602.01011v3) | Groups of 2, 4 and 8 fell further behind their experts over four-round discussions as size grew. This cautions against compromise. It sets no limit on independent attempts with one owner. |
| [When Does a Second Model Help?, figure 1](https://arxiv.org/pdf/2610.01471v2#page=7) | A mixed pair of reviewers caught 85/150 planted errors versus 64/150 for two same-model reviews in the first pairing. The gain over two strong cross-model reviews was inconclusive. Reviewer strength confounds diversity. This cannot rank Opus–Codex against Opus–Sonnet as generators. |

[builtin]: https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/default_config.yml#L2716-L2750
[bob]: https://github.com/bobs-org/bob-cli/blob/3d9c40b610c87f572ba3a6997dd4c1180ccecf0a/src/native/note_tasks/sase_blocks.rs#L1-L31
[bridge]: https://github.com/bobs-org/sase-bob/blob/84c89e1d73fbc02f69039ea144d76617975daee8/src/bob_sase/sase_api.py#L5954-L5973
[owner]: https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/docs/reference/work-units/bead-work.md#planning-a-block-with-several-agents
[land]: https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/bead/_task_swarm_land.py#L88-L135
[declared]: https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/docs/reference/work-units/bead-work.md#L127-L139
[results]: https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/docs/reference/macros/templating.md#wait-results
[prompt]: https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/bead/work_task_swarm.py#L87-L131
[diffs]: https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/bead/_task_swarm_references.py#L30-L37
[draft]: https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/axe/run_agent_wait_results.py#L418-L436
[answer]: https://github.com/bobs-org/sase-bob/blob/84c89e1d73fbc02f69039ea144d76617975daee8/src/bob_sase/answer.py#L88-L122
[privacy]: https://github.com/bobs-org/sase-bob/blob/84c89e1d73fbc02f69039ea144d76617975daee8/src/bob_sase/prompt.py#L195-L230
[tag]: https://github.com/sase-org/sase/blob/d88eac3e812535beb0c7cd9fcb6dd53559e1c220/src/sase/macro/tags.py#L120-L150
