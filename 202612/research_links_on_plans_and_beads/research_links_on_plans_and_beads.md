# Show the research behind a plan or bead, and say why it matters

> **Research query:** What is the best way to build an intuitive, reliable and beautiful
> feature that gets agents to link beads directly to the research files that inspired the
> work, with a good link description, and to link the research that inspires plans and
> epics in plan frontmatter, as legends already require? Is this plan a good idea in
> general, or would you take a different approach? Clearly call out any justified
> adjustments to the requirements, and end with a recommended solution.

![Infographic titled "What shaped this plan?", labeled as a SASE design proposal for dev-48. Cite a report only when it changes the work. Write it once: in the plan's research field, add a ref and a one-line why. Review it at approval: show the report and its reason on the approval screen. Read it on the bead: the RESEARCH section shows the approved reason without copying it. With no plan yet, link the bead directly with derives-from and a reason. In December 2026, 81 percent of swarm plans given the exact entry cited research, against about 4 percent of other plans with a report; the groups differed in more than their prompts. Give agents the exact entry and keep reminders optional.](research_links_on_plans_and_beads_infographic.png)

## Bottom line

**Build it, as one epic. But don't rely on encouragement.** General advice to add links
[has already been tried here](#evidence-from-past-links), and almost nobody followed it.
Three things will work:

1. **[One field on every plan](#plan-field).** Legends already have `research:`. Allow
   it on tales and epics, and give each entry a one-line `why`.
2. **[One place to look](#research-on-beads).** A **RESEARCH** section on the bead shows
   each report and its `why`. The bead reads it from the approved plan, so nobody writes
   it twice.
3. **The exact entry, at the moment of writing.** Prompts show the lines to paste. The
   sentence that tells planners links are automatic goes away, because it is false.

An agent [links a bead directly](#direct-bead-links) only when no plan carries the
reason yet.

The request itself is adjusted too: see [Changes to your
request](#changes-to-your-request). The [open questions](#open-questions-with-defaults)
each have a default, and the [recommended solution](#recommended-solution) names one
small change to make if you want only that.

## What you would see

In a plan:

```yaml
research:
  - ref: research:202612/bob_failed_run_takeover/bob_failed_run_takeover__final.md
    why: Sets the takeover rules and the two refusals this epic builds
```

On the task, epic and phase beads (a mock; the wording is illustrative):

```text
RESEARCH (1)
  ∴ Letting a new agent finish a failed Bob task
    Sets the takeover rules and the two refusals this epic builds.
    from plan:202612/bob_failed_run_takeover.md
    → sase artifact read research:202612/bob_failed_run_takeover/bob_failed_run_takeover__final.md "<why>"
```

Today that task, `dev-3m`, names the report only in its RETURN evidence, which was
recorded when the work was finished.

**A good `why` says what this work took from the report, not what the report is.**
"Lead research report" fails. "Sets the takeover rules and the two refusals" passes.

## Is this a good idea?

Yes. It is the research half of `dev-44`, which put approved plans on beads after an
agent said a task had no plan when it did. The next agent has the same problem with
reports.

### Evidence from past links

The method needs to change, though:

![Bar chart. Swarm planners given the exact entry linked 101 of 124 plans, 81 percent. Other planners who had a report linked 3 of at most 79, 4 percent. General advice in August produced 5 links in 749 runs, 0.7 percent.](research_links_on_plans_and_beads__exact-entry.png)

_[`cld`](#how-i-checked) counted the top two bars. The bottom one is from
`plan:202608/artifact_link_durability_and_derivation.md` in sase. The groups differ in
more than their prompts, because a swarm planner is always handed one report._

My recount agrees. In `dev`, swarm planners linked 12 of 12 December plans, and other
planners who read or named a report linked 0 of 11. Across `dev`, `sase` and `bob-cli`,
swarm planners wrote 113 of the 115 plan-to-research links dated December.

The other planners were misled. [`/sase_plan`][skill] says "SASE derives your plan's
links from the artifacts you read this turn." [No rule does that][derive], and
[the read log's own code][reads] says a read must never become a link by itself.

That August epic also ruled "Do not tell agents to link more." This design respects the
reason for that rule: it adds nothing to always-loaded instructions.

## Changes to your request

| You asked for | I recommend | Why |
| --- | --- | --- |
| Encourage agents to link | Exact entries in the prompts, plus one reminder based on evidence | General advice got 0.7% |
| Link beads directly to research | Show the plan's research on the bead. Link directly only when no plan carries it | Two copies of a reason can disagree |
| Research in plan and epic frontmatter | Yes, in `research:`, optional on tales and epics | Most plans have no report behind them, and a required field would fill with noise |
| A good description | Require `why` on new tale and epic entries: one line, at most 240 characters | The reason is the useful part |
| *(not asked)* | Add RESEARCH to beads and a research row to the approval screen | A link nobody sees won't be used, and you can catch padding at review |
| *(not asked)* | Remove the false sentence from `/sase_plan` and from the swarm's lead and linker prompts | It tells planners the job is done |

## How it works

```mermaid
---
title: "Where does the reason go, and who sees it?"
accTitle: "Routing one research reason"
accDescr: "If no report changed the work, write nothing. If a plan exists, write the reason in its research field, which feeds the approval screen and then the bead's RESEARCH section. Without a plan, add one direct bead link, which feeds the same RESEARCH section."
config:
  flowchart:
    rankSpacing: 26
    nodeSpacing: 22
    wrappingWidth: 240
---
flowchart TD
  Q1{{"`**Did a report change this work?**`"}}
  Q2{{"`**Is there a plan?**`"}}
  NONE["`**Write nothing**<br/>The read is already logged`"]
  PLAN["`**Plan field**<br/>research: ref + why`"]
  LINK["`**Bead link**<br/>derives-from + why`"]
  GATE["`**Approval screen**<br/>Bryan sees the reason`"]
  BEAD["`**RESEARCH on the bead**<br/>The next agent sees it`"]
  Q1 -->|No| NONE
  Q1 -->|Yes| Q2
  Q2 -->|Yes| PLAN
  Q2 -->|No| LINK
  PLAN -->|before approval| GATE
  PLAN -->|after approval| BEAD
  LINK --> BEAD
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class Q1,Q2 decision
  class PLAN,LINK focus
  class NONE,GATE,BEAD outcome
```

_The author writes the reason once. Both routes also put it in the report's own Links
table, so the report shows what it led to._

### Plan field

This part is built in sase-core, then sase.

- `research:` is optional on tales and epics and still required on legends. It takes 1
  to 5 entries, and the current path rules stay.
- New tale and epic entries need `ref` and `why`. Enforce this only in authoring mode.
  Approval validates in `launch` mode, so changing a legend to an epic at review still
  works. Plain strings stay valid on legends and archived plans.
- Reject a report named in both `research:` and `links:`. [One of the corrected
  claims](#corrected-claims) shows why.
- Keep the parsed `research` list as plain references and add the reasons beside it, so
  current readers keep working.
- The derived link uses `why` as its description. Leave today's fixed text for plain
  strings unchanged, because link IDs are built from it.
- **One shared parser.** [The link rule][derive] and [the approval screen][approval]
  each parse the raw field and silently drop `{ref, why}` entries.
- **Checks when proposing a tale or epic.** An unknown report is an error that names the
  fix. An unread report is a warning. If SASE can't check, it warns and continues. A
  report written during the same effort is fine, though legends keep their stricter rule.
- **Fix the lookup first.** [The current check][host] never tries SASE's hidden research
  clone, although `sase artifact read` does. A planner could read a report and then be
  told that it doesn't exist.

### Research on beads

This part is built in sase.

| Bead | Where its research comes from |
| --- | --- |
| Task with approved plans | Each approved plan's `research:` |
| Epic or phase | The epic plan's `research:`. Today only legends show this |
| Any bead | Its own outgoing `derives-from` links to `research:` |

- Place it right after APPROVED PLANS and use the same layout, in text and in JSON.
- A report reached both ways appears once, with the plan's `why`, because you reviewed
  that one. Hide the matching row from LINKS.
- Use local data only. If the report isn't on this machine, show its reference and the
  `why`. Never fail the read.
- Don't read plan links from the link store. That query had not finished after 25
  seconds in `dev`, the smallest of the three projects.
- Stop using "has research" to mean "is a legend". [The bead header][render] does this
  today and would label ordinary epics `(legend plan)`. The bead pane in the TUI has a
  similar legend-only gate.

### Direct bead links

Two prompts get this exact line:

```bash
sase artifact link add bead:<id> derives-from research:<path> "<what the work takes from it>"
```

1. **`/sase_new_task`**, for a task filed because of a report.
2. **The swarm lead**, right after it registers a report for a bead.

`link add` accepts any path today, even a typo. For a bead-to-research link, it should
confirm that the report exists, looking in the open checkout first because the lead's
report isn't committed yet.

### The reminder

`sase plan validate` prints this inside an agent session when the plan has no
`research:` and the agent read a report or the plan names one:

```text
RESEARCH · none named in this plan
  You read 1 report this session. If it shaped the plan, add:

    research:
      - ref: research:202612/held_launch_unproven.md
        why: <what this plan takes from it>

  Leave it out if you only checked a fact.
```

It is a notice, not a warning, because `/sase_plan` tells agents to fix every reported
issue. It never changes the exit code. It can't be automatic: in `cld`'s sample, 5 of 16
plans that named a report only mentioned it in passing.

### Privacy

Never name a private report in a public store. Reuse `dev-44`'s visibility check. When a
plan would do so, refuse the proposal; if visibility is unknown, warn. For a direct bead
link, refuse in both cases, because retrying is cheap. The research and bead
repositories of `dev`, `sase` and `bob-cli` are all public today, so this protects other
projects.

## Build order

| Phase | Repository | Size | Work |
| --- | --- | --- | --- |
| 1. `lineage` | sase-bob | xsmall | Make both redo checks look only at `bead:` targets |
| 2. `field` | sase-core | medium | `research:` on every tier with `{ref, why}`; reject duplicates; list `bead` as a source for `derives-from` |
| 3. `plans` | sase | medium | Shared parser, link reason, proposal checks, approval row, reminder, `/sase_plan` text, docs |
| 4. `beads` | sase | medium | RESEARCH section, `link add` checks, `/sase_new_task` line |
| 5. `prompts` | sase-research-artifacts, sase-bob | small | Move `#research/plan` from `links:` to `research:`; add the lead's bead link; remove the false sentence twice; tell Bob agents to check a linked task for plans *and research* |
| 6. `proof` | all | small | The checks below |

Phases 1 and 2 can start together. Phases 3 and 4 follow 2, and 4 needs 3's parser.
**Phase 5 waits until phases 1 to 4 are installed on every machine.** An older sase
accepts the new entries with only a warning, then silently drops the link.

In sase-bob, leave `REPORT_RULE` word for word. Late-link handling searches beads for
that exact text. Put new words in `PLAN_RULE` or in a rule of their own.

**bob-cli needs no change.** It knows nothing about SASE links, and the vault stays
untouched.

### Proof

- Run a planning swarm on a test bead. The report shows before approval, and once, not
  twice, after it.
- Propose one ordinary plan that used a report and one that only checked a fact.
- Recover an interrupted Bob redo whose bead already links to research.
- Read a bead on a machine without the report.
- After two weeks, repeat the count. The baseline is [4% of non-swarm plans that had a
  report](#evidence-from-past-links). If it is under 50%, read a sample before changing
  anything. Keep it a report, never a gate.

### What not to build

- **Links made from the read log.** Reading is not relying on.
- **A new `inspired-by` relation.** `derives-from` already means this.
- **A required citation, quota or close check.** Agents would fill it with noise.
- **A finding that lives only in `why`.** `sase artifact read` hides frontmatter, so put
  anything a worker must act on in the plan step itself.

## Decisions behind the design

### Where the four reports disagreed

The reports go by the short names listed in [How I checked](#how-i-checked).

| Question | Decision | What settled it |
| --- | --- | --- |
| Use `links:`, which works today (cdx), or `research:` (the rest)? | `research:` | `sase plan propose` strips `links:` from the frontmatter, and a link-store failure [rejects the whole proposal][archive]. The approval screen already reads `research:`. |
| Bead relation: `related` (cdx) or `derives-from` (the rest)? | `derives-from` | All 14 existing bead-to-research links use `related`. By my reading, about 10 of them point at a report *about* the bead's work, not a source for it. RESEARCH needs a relation that means "source". |
| Copy the reason onto the bead after approval (grk), or read it from the plan (cld, gem)? | Read it from the plan | No second copy and no background worker. The APPROVED PLANS section already opens the same file. |
| Must a swarm's plan cite its report (grk)? | No | The exact entry already gets this done, and a refusal could strand an unattended planner. |
| Should a bead link to a report it commissioned? (cld yes, gem no) | Yes, written by the swarm's lead | Otherwise a bead whose plan is pending, rejected or never written shows no research. The work does build on the report, so the relation is accurate. |

### Corrected claims

Three claims needed correcting:

- **"No archived plan uses `links:`" (grk).** Publishing strips the key, so the files
  look empty. The link index holds 139 such `derives-from` links.
- **"A `derives-from` research link breaks redo on any Bob bead" (gem).** The error is
  real, and I reproduced it. But [the check][redo] runs only when a bead is created or an
  interrupted draft is recovered, so the exposure is narrow. It is a small filter fix and
  should [ship first](#build-order).
- **"Half of all authored reasons get overwritten" (gem).** I measured 50.2% over 2,000
  trials with the real reducer, but only when one plan names the same report in both
  `links:` and `research:`. [Rejecting that pair](#plan-field) closes it.

### Open questions with defaults

| Question | Default |
| --- | --- |
| Call the reason `why` or `description`? | `why`. It asks the right question, and plan `decisions:` already use it |
| Should the swarm lead link its report to the bead? | Yes |
| Is citing an unread report an error on tales and epics? | No, a warning |
| Backfill older plans? | No. Each needs judgment, and their existing links stay |
| Correct `sase_beads.md`, which says RESEARCH appears only on legend beads? | Yes, as a memory decision in the plan. The note would otherwise be false |
| What about a report in another project? | Name it in the plan body with its `-p <project>` read command. A bare reference can't say which project it means, and `gem` found only 2 such reads in 4,958 |
| List reports on Linked Tasks rows too? | No. The bead is one command away |

## How I checked

This is the reader edition of the
[lead report](research_links_on_plans_and_beads__final.md) for `dev-48`, 2026-12-30. It
merges four independent reports
([cdx](research_links_on_plans_and_beads__cdx.md),
[cld](research_links_on_plans_and_beads__cld.md),
[grk](research_links_on_plans_and_beads__grk.md),
[gem](research_links_on_plans_and_beads__gem.md)) with my own checks.

- Read the code at sase `9e4cc619`, sase-core `c8f0ed57`, sase-bob `951e687f` and
  sase-research-artifacts `65935e83`.
- Validated five sample plans. A tale or epic with `{ref, why}` passes today with one
  "inert field" warning.
- Ran sase-bob's two redo helpers against a fake project, and the installed link reducer
  on 2,000 synthetic pairs.
- Recounted links from each project's local index, and plans and reads for `dev` only.
  The wider plan counts are `cld`'s. Read logs can miss other machines.
- Not built: [the RESEARCH section](#research-on-beads) and [the
  reminder](#the-reminder) are designs, not prototypes.

### Found along the way

Swarm reports no longer link to their drafts automatically. [The rule][lineage] looks
for `__a` and `__b`, but drafts now end in `__cdx`, `__cld`, `__grk` or `__gem`. The
`dev` index has no such links at all. This is a separate bug and not part of this work.

## Recommended solution

**Build the [six-phase epic above](#build-order).** Make `research:` with a `why` the
one place a plan names its sources, show it on the bead and the approval screen, and
give agents the exact lines to write.

If you want only one small change, correct [the false
sentence](#evidence-from-past-links) in `/sase_plan` and show an example `links:` entry
there. That works today, without the new field.

[skill]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/macros/skills/sase_plan.md#L12
[derive]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/artifact_links/derive/_plan_research.py
[reads]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/artifact_links/read_candidates.py#L1-L9
[archive]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/main/_plan_propose_archive.py#L135-L193
[redo]: https://github.com/bobs-org/sase-bob/blob/951e687f59084fd9c4c4f30967dc8bcc50bf797d/src/bob_sase/sase_api.py#L1166-L1227
[approval]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/ace/tui/modals/plan_approval_legend.py#L55-L74
[host]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/sdd/plan_research_host.py
[render]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/bead/cli_detail_render.py#L123
[lineage]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/artifact_links/derive/_research_lineage.py#L8
