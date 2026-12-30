# Linking plans and beads to the research behind them

Research for `dev-48`, 2026-12-30. Researcher `cld`.

## Verdict

**Build it, but change the method.** The goal is right. Encouragement alone will not
reach it, because SASE already tried that and measured the result.

Three changes make it work:

1. **Ask at the moment of writing, with the exact line to paste.** Do not add general
   advice to memory.
2. **Use one frontmatter field, `research:`, on every plan.** Legends already have it.
   Add a one-line `why` to each entry.
3. **Show the research on the bead.** When an approved plan names a report, the bead
   shows it through the plan. An agent writes a direct bead link only when there is no
   plan to carry it.

## What happens today

I counted the December 2026 plans in dev, bob-cli and sase, using plan frontmatter,
the synced link rows and the audited read logs.

| Planner | Plans | Linked to a report |
| --- | ---: | ---: |
| Named `.plan`, as research swarm planners are | 124 | 101 (81%) |
| Everyone else | 601 | 3 (0.5%) |
| Everyone else, only where the planner read or named a report | at most 79 | 3 (about 4%) |

The third row is the fairer comparison, since most of those 601 plans had no report to
link. The two groups still differ: a swarm planner is handed exactly one report. The
gap is nevertheless large, and the instructions differ in a clear way:

- **Swarm planners get a precise step.** `#research/plan` step 8 gives the exact entry
  to write, including a `description` of why the report informs the plan.
- **Everyone else is told the opposite.** `/sase_plan` says "SASE derives your plan's
  links from the artifacts you read this turn." That is false. None of the four
  derivation rules uses reads, and 47 of the 48 other planners recorded as reading a
  report have no link. The swarm's lead and linker prompts repeat the sentence.

**General advice has already failed.** The 2026-08 link epic recorded five deliberate
links in 749 runs (0.7%), despite always-loaded instructions. It then ruled "Do not
tell agents to link more" (`plan:202608/artifact_link_durability_and_derivation.md`,
sase). People behave the same way. In a study of GitHub contribution guidelines, 14
projects (19.5%) asked contributors to link artifacts, "yet we rarely observed
occurrences of this happening" ([Elazhary et al., 2019](https://arxiv.org/abs/1908.02320)).

**Beads have the same gap.** Fourteen dev task beads mention a report, and none has a
typed link to one. Three carry it in the older `refs` list, which has no room for a
description. `dev-3m` shows the cost: its report appears only in the return, recorded
when the work was finished. Had the swarm died before its plan was approved, the next agent
would have found no report on the bead.

**The links would have readers.** In December, phase workers and land agents (judged by
agent name) account for 166 agent-to-report read links in these three projects.

## Why not link automatically?

It is tempting, because SASE knows what each agent read. It would be wrong too often.

- **A mention is not a source.** I read a random 16 of the 60 plans that name a report
  without linking it. About 11 were real sources. The other 5 were incidental, such as
  a return command, an example or a list of files to rename.
- **A read is not a source either.** Recorded reasons include "Fact-check roost public
  edition header" and "Check existing Bob design links in the index".
- **SASE already has this rule.** The 2026-08 epic says a `read` is a candidate and
  never a `derives-from`. [W3C PROV](https://www.w3.org/TR/prov-dm/) likewise models
  usage and derivation as separate relations.

Reads and mentions are still good evidence for a **reminder**. One would have appeared
on 76 of the 598 unlinked plans, about one in eight.

## Changes to the requirements

| Requested | Recommended | Reason |
| --- | --- | --- |
| Encourage agents to link | Give the exact line where the plan or bead is written, plus a reminder based on evidence | General advice got 0.7% |
| Link beads directly to research | Show the plan's research on the bead. Link directly only when no plan carries it | Avoids two copies that can disagree |
| Name research in the frontmatter of plans and epics | Yes, in the legend field `research:`, for tales too | One field for all tiers |
| Give a good description | Require `why` on tales and epics, one line, at most 240 characters | Matches the current link limit. The median today is 105 |
| *(not requested)* | Add a RESEARCH section to beads | A link nobody sees will not be used |
| *(not requested)* | Remove the false sentence from all three prompts | It tells planners the job is done |

It stays optional. A plan with no research is normal and gets no warning.

## The design

### In a plan

```yaml
research:
  - ref: research:202612/usage_paced_size_aliases/usage_paced_size_aliases__final.md
    why: Supplies the pacing rule and the requirement changes this plan builds
```

**A good `why` says what this work took from the report, not what the report is.**
"Lead research report" fails. "Sets the takeover rules and the two refusals this epic
builds" passes.

I prefer this to the existing `links:` list for three reasons:

- **It stays in the plan.** `sase plan propose` removes `links:` from the frontmatter.
- **It cannot block a proposal.** A link-store failure rejects a plan that uses
  `links:`, so `#research/plan` needs a long fallback. A row derived from `research:`
  is best effort, and the hourly job can add it later.
- **Most of the path exists.** The derivation rule already accepts any tier. A test
  tale with a plain `research:` string produced the right `derives-from` candidate. The
  plan display also prints a Research row for any plan whose parsed data has one.

What is missing: core ignores the field below legend tier (with a warning), and the
derivation rule skips `{ref, why}` entries. The installed sase only warns on such an
entry, so older machines can still validate these plans.

### The reminder

`sase plan validate` prints this inside an agent session, when the session read a
report or the plan's text names one that `research:` leaves out:

```text
RESEARCH · not named in this plan
  You read 1 report this session. If it shaped the plan, add:

    research:
      - ref: research:202612/held_launch_unproven.md
        why: <what this plan takes from it>

  Leave it out if you only checked a fact.
```

It is a notice, not a diagnostic, because `/sase_plan` tells agents to fix every
reported issue. It never changes the exit code. It skips a swarm's drafts when the plan
already names that swarm's lead report.

### On a bead

`RESEARCH` follows `APPROVED PLANS` and uses the same layout. The wording here is
illustrative:

```text
RESEARCH (1)
  ◆ Let a new agent finish a failed Bob task
    Sets the takeover rules and the two refusals this epic builds.
    from plan:202612/bob_failed_run_takeover.md
    → sase artifact read research:202612/bob_failed_run_takeover/bob_failed_run_takeover__final.md "<why>"
```

| Bead | Where its research comes from |
| --- | --- |
| Task with an approved plan | The plan's `research:`, read when the bead is shown. Nothing extra is stored |
| Epic or phase | The epic plan's `research:`. Today only legends show this |
| Task with no approved plan | A direct `bead:<id> derives-from research:<path>` link |

- A report reached both ways appears once, with the direct link's `why`.
- If the report is not available locally, show its reference instead of a title. Never
  fail the read.
- Add the same data to the JSON output. Leave `related` links under LINKS, since they
  can point at a report the bead *produced*.

### When an agent writes a direct bead link

Only two moments need it, and each gets one exact command:

1. **Filing a task because of a report.** `/sase_new_task` step 7, beside its existing
   line for related beads.
2. **Writing a report for a bead.** The swarm lead's registration step, when `bead_id`
   is set. This covers a run that dies before its plan is approved.

```bash
sase artifact link add bead:<id> derives-from research:<path> "<what the work takes from it>"
```

The row format already accepts this, even before the report is committed. I validated
such a row without writing it. The relation registry should also list `bead` as a
recommended source for `derives-from`.

**Privacy.** Bead pages can be public, and a path or `why` can reveal a private report.
Before writing this link to a public bead, check that the research repository is public,
reusing the visibility check from `dev-44`. If that is uncertain, refuse and say why.

## What changes in each repository

| Repository | Change |
| --- | --- |
| sase-core | Allow `research:` on every tier with `{ref, why}` entries. Keep plain strings valid on legends. Reject a report named in both `research:` and `links:`. Add the recommended source kind |
| sase | Derive the link with the authored `why`. Add the RESEARCH section, reminder, skill text, `--explain` examples and docs |
| sase-research-artifacts | Move `#research/plan` from `links:` to `research:`. Add the lead's bead link. Remove the false sentence twice |
| sase-bob | Update two sentences: the lead also links its report to the bead, and agents check a linked task for plans *and research* |
| bob-cli | Nothing. It has no knowledge of SASE reports, and the Agent Card needs no change |

Keep the wire field `research` as a list of references and add the reasons beside it,
so current readers keep working. Two Python helpers parse the raw field themselves
(`_plan_research.py` and `plan_approval_legend.py`). Both drop `{ref, why}` entries
today, so give them one shared parser.

## Risks

- **Padding.** Agents may list everything they read. The limit of five entries, the
  required `why` and the reminder's last line all push against this. Bryan also sees
  the list when he reviews the plan.
- **Bad references.** An unknown report should be an error that names the fix: use the
  report's `file:` reference or drop the entry. If SASE cannot check, it should warn
  and continue.
- **Too little effect.** After two weeks, repeat the count above. If fewer than half of
  the reminded plans add an entry, read a sample before changing anything. Keep it a
  report, never a gate.

## Open questions

| Question | Default |
| --- | --- |
| Should older plans gain a `research:` field? | No. About a third of the mentions are incidental, so each needs judgment. Existing links stay where they are |
| Must legends add a `why`? | Not for archived ones. Show the new form in examples |
| Should Linked Tasks rows in Bob beads list reports too? | No. The row already lists plans, and the bead is one command away |

## Separate bug found

Swarm reports no longer link to their drafts automatically. The rule looks only for
`__a` and `__b`, but current drafts end in `__cdx`, `__cld`, `__grk`, `__gem` or
`__mus`, and the lead's file may end in `__final`. The dev project has 16 December lead
reports with such drafts and no derived links between reports. This deserves its own
task bead. I have not filed one.

## Limits of this research

- The counts cover December only. The read data can miss reads from other machines, so
  the number of planners who read a report is a minimum.
- "Named `.plan`" stands in for "swarm planner". I did not check every one.
- I judged the 16 sampled mentions alone.
- I ran the validator, the derivation rule and the row check on scratch files. I built
  no prototype of the reminder or the RESEARCH section.

## Recommended solution

Build one epic that makes `research:` the single place a plan names its sources, and
makes beads show it.

1. **Field** (sase-core, then sase; medium). Accept `{ref, why}` on every tier and
   derive the link from it.
2. **Bead view** (sase; medium). Add RESEARCH to task, epic and phase beads, in text
   and JSON, with the visibility check for direct links.
3. **Prompts** (sase; small). Add the reminder. Correct `/sase_plan`, and add one line
   to `/sase_new_task`.
4. **Swarms and Bob** (sase-research-artifacts and sase-bob; small). Switch the planner
   to `research:`, have the lead link its report, and update the Bob text.
5. **Proof** (small). Run a planning swarm on a test bead. Check that the report shows
   before approval, then once and not twice after it. Check an ordinary plan with a
   report it used and one it only fact-checked.

Phases 2 and 3 can run together after phase 1. Phase 4 must wait until the new field is
installed, because older sase versions ignore it.

If only one thing ships, ship phase 3's correction to `/sase_plan` with an example
`links:` entry. That works today without the new field and fixes the instruction that
tells planners there is nothing to do.
