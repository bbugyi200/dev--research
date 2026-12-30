# Say why the research shaped the work, on the bead and in the plan

[sase-org/sase](https://github.com/sase-org/sase/blob/main/src/sase/sdd/plan_research_host.py) · 2026-12 · Research recommendation

> **Question.** What is the best way to have agents link a bead to the research that inspired the work, with a real description, and to record that same inspiration on tale and epic plans? Is the request a good idea, what should change, and what should be built?

## Bottom line

**Build a small, visible citation. Keep the judgment with the agent.**

The machinery is already half here. A legend plan must name its research. A plan that names research grows a `derives-from` link. A link already requires a one-line reason of at most 240 characters. What is missing is the sentence, the place an agent looks, and permission for ordinary plans to participate. Today `research:` on a tale or an epic validates with the warning `research-inert-field` and the words "legend-only field `research` is inert." An agent who follows the request as written is told the field does nothing.

Across the plan sidecars checked on 2026-12-30, the field is almost unused: about 6,100 plans in sase (4,707 tales, 1,408 epics, no legends), about 2,100 in bob-cli (1,428 tales, 653 epics), and 67 in dev (36 tales, 29 epics, 1 legend). One sase plan carries a `research:` line, and it points at an old `sdd/research/` path. The one dev legend cites a `file:explicit:` snapshot. Zero archived plans use the `links:` inlet to author a `derives-from` reason. There is no corpus of inspiration sentences yet. `decisions:corpus-before-mechanism` says the mechanism should follow a corpus that needs it. This request is that corpus asking to be written. Build the place the sentence lives. Do not build a second graph, a vault syntax, or an automatic claim that every read was an inspiration.

The reliable design has four parts:

1. Let a tale or an epic carry optional `research:` entries, each with a `ref` and a one-line `why`. Keep a bare string valid on a legend.
2. When a research-mode bead already has a registered canonical report, the plan that implements that bead must cite that report and say why. Every other plan cites research only when a report actually shaped it.
3. Show those sentences in a **Research** section on the bead, next to **Approved plans**, and on the approval screen. Store the same sentence on a `derives-from` link from the plan, and copy it onto the sponsoring task bead.
4. Leave Bob's vault alone. A Bob relation label has one sentence for the label (`decisions:relation-labels-carry-descriptions`). Each inspiration has its own sentence, and that sentence belongs on the SASE link.

```mermaid
---
title: "When must a plan name the research that shaped it?"
accTitle: "When a plan cites research"
accDescr: "A research-mode bead with a registered report must be cited with a why. Any other plan cites a report only when that report shaped the work, and then the why is required. A plan with no shaping report cites nothing."
config:
  flowchart:
    rankSpacing: 16
    nodeSpacing: 18
    wrappingWidth: 240
---
flowchart TD
  Q1{{"`**Research-mode bead?**`"}}
  Q2{{"`**Report registered?**`"}}
  Q3{{"`**Did a report shape this?**`"}}
  MUST["`**Cite that report**<br/>ref and why, required`"]
  OPT["`**Cite it**<br/>ref and why`"]
  NONE["`**Cite nothing**<br/>propose warns if this turn read research`"]
  Q1 -->|Yes| Q2
  Q1 -->|No| Q3
  Q2 -->|Yes| MUST
  Q2 -->|No| Q3
  Q3 -->|Yes| OPT
  Q3 -->|No| NONE
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  class Q1,Q2,Q3 decision
  class MUST,OPT outcome
  class NONE focus
```

_A registered swarm report is the one required citation. Everywhere else, the agent decides, and a citation without a why is refused._

![When a plan must name the research that shaped it](bead_research_inspiration__grk.png)

Rendered with mermaid-cli 12.0.0 at 673×760 px, fit 96.9%. The SVG sits beside this report.

## Is this a good idea?

Yes. The previous bead, dev-44, existed because an agent read a task, said its linked work had no plan, and answered. The plan had been approved fifteen minutes earlier and was not on the bead. Research has the same failure in a quieter form. The report is registered, the plan may mention it in prose, and the next agent looking at the bead sees neither the report nor why it mattered.

A good description is the product. A bare `research:202612/topic/topic.md` tells the next agent that a file exists. The sentence tells them whether to open it. "The measured publication lag is why this read stays on local data" is a reason to open the report. "see research" is not.

Encouragement by itself will not stick. The plan skill already tells legend authors to declare `research:` and to read the artifact first. Legends are still nearly absent, and the one that exists cites a snapshot another machine cannot open. A paragraph in a skill is how the request is phrased. It is a weak implementation. The implementation that matches the request is a field the validator honors, a sentence the approval screen shows, and a bead section the next agent cannot miss.

The request should stay narrow. Most tales are not research-shaped. Requiring a citation on every plan would manufacture a corpus of filler, which is the failure `decisions:corpus-before-mechanism` already paid for. Audited reads already record that an agent opened a report. Treating every read as inspiration would bury the few reports that changed the design.

## What already exists

| Piece | Where it lives | What it does today |
| --- | --- | --- |
| Legend `research:` | sase-core schema, documented in `docs/reference/work-units/plan-format.md` | Required. One string or a list of 1–5 unique non-plan refs or repo-relative paths. URLs, `plan:` refs, and `..` paths are rejected. |
| Host checks | `src/sase/sdd/plan_research_host.py` | On propose, a legend locator must resolve, must already exist, and (for an agent) must have been read with `sase artifact read`. Tales and epics skip these checks because the function returns when `plan.tier != "legend"`. |
| Derived link | `src/sase/artifact_links/derive/_plan_research.py` | Any plan frontmatter `research:` string becomes `plan derives-from <ref>` with the fixed description `derived from the plan's research: frontmatter field`. An explicit `links:` entry for the same target keeps its own description. The rule does not look at tier. |
| Operation identity | `src/sase/sdd/artifact_link_derivation.py` | The derived operation id includes the description. Rewording the boilerplate mints a new operation for every existing legend link. |
| Plan inlet | `docs/reference/artifact-links.md` | A proposal may carry transient `links:` with `ref`, `relation`, and `description`. Propose persists the row and strips the field. Zero archived plans in the sidecars above use `derives-from` this way. |
| Bead display | `src/sase/bead/cli_detail_render.py` | A legend bead prints a **Research** section of bare refs under its plan. A tale or epic bead prints nothing. `refs` on the bead print under **Refs** with no description. |
| Legend review | `src/sase/ace/tui/modals/plan_approval_legend.py` | The review subheader shows the raw ref and a `+N more` count. `R` opens a preview. There is no sentence. |
| Relation registry | `sase/artifact_relations.json` | `derives-from` is directed. The derived artifact is the source. Recommended sources and targets are `plan` and `research`. A bead is outside that recommendation. The plan-inlet docs say propose enforces recommended endpoint kinds. |
| Bead refs | `docs/reference/work-units/bead-artifacts.md` and `artifact create --bead` | `sase bead ref add` is called a legacy untyped vocabulary. `sase artifact create --bead` writes `related` with the fixed reason `attached via sase artifact create --bead`. |
| Swarm lineage | `src/sase/artifact_links/derive/_research_lineage.py` | A lead report derives from on-disk `__a` and `__b` siblings. That is consolidation, a different fact from "this work was shaped by that report." |
| Linked task reports | sase-bob, already shipped from the linked-reports study | When Bryan's task links a ref note, the bead's linked-task row can name `research:<path>`. That names a report Bryan already pointed at. It does not record why a report shaped this bead's own plan. |
| Bob "inspired by" | bob-cli `docs/task-relations.md` | A task-to-task label. Its sentence describes the label once and is never written into the note. |

A tale and an epic that include `research:` still exit `sase plan validate` with status 0. The only diagnostic is a warning, `research-inert-field`. The derivation rule would still emit a link if such a plan were committed. The warning and the derivation disagree, and the corpus has not yet forced the question because ordinary plans do not set the field.

`sase artifact link suggest` already offers candidates from shared beads, filename lineage, and audited reads. It never writes. That is the right posture for inspiration: show the evidence, let the agent choose, require the sentence.

## Adjustments to the request

These are deliberate changes to the request. Each one is called out so the plan can adopt or reject it on purpose.

| The request | Recommendation | Why |
| --- | --- | --- |
| Encourage agents to link beads to inspiring research | Show a **Research** section on the bead, fed by a stored `derives-from` link whose description is the author's sentence | Encouragement without a place to look repeats the dev-44 miss. The section is how the next agent finds the report. |
| A good link description | Require `why` on every new tale or epic citation. One line, 12 to 240 characters, after whitespace is collapsed. Keep the existing legend boilerplate untouched | The description is the feature. The derived operation id includes the description, so rewording today's fixed sentence would rewrite existing legend links. |
| Also put inspiring research in plan and epic frontmatter | Make `research:` real for tales and epics, optional, and drop the inert warning | The field the request names is the one the validator currently calls inert. |
| Legends already require this | Leave the legend requirement as it is. Accept a bare string or the new `{ref, why}` shape. Warn, and do not fail, when a legend string has no why | One shipped legend must stay valid. New legends can grow a why without a migration. |
| Implied: cite research whenever it might help | Require a citation only when the bead's mode is research and a canonical swarm report is already registered. Otherwise the agent cites a report only when it shaped the plan | About six thousand sase tales have no research. A required field would be filled with noise. |
| Implied: the same "already exists" rule legends use | For a tale or an epic, allow a report created during this planning effort, including this swarm's report. Still require that an agent read it with `sase artifact read` before propose. Keep the legend rule that the file must pre-exist the planning turn | The legend rule forbids the exact report this task wants plans to cite. Applying it to tales would reject the useful case. |
| Implied: any artifact ref is fine | Prefer a `research:` ref. Warn on `file:explicit:` for new tale and epic entries. Keep accepting it on legends | The dev legend's snapshot is local to the machine that created it. A `research:` label is what another checkout can open. The earlier linked-reports study found the same limit. |
| Implied: a new "inspired by" relation, or a Bob vault link | Use `derives-from`. Add `bead` to its recommended source kinds, with `research` remaining a recommended target. Do not change bob-cli or the vault | The registry already means "this artifact came from that one." Bob's label sentence is one sentence per label, stored in the label journal, and it never rides on a single edge. |
| Implied: attach the report with `sase artifact create --bead` or `sase bead ref add` | Keep registration as it is (`-l "research:<path>"`). The planner writes the described citation | `--bead` stores `related` and a boilerplate reason. Bead refs have no description. Both miss the sentence. |
| Implied: copy every audited read onto the bead | Keep `read` as the audit trail. `link suggest` may surface those reads. Only an authored citation becomes `derives-from` | A read is evidence. An inspiration is a claim. Mixing them hides the claim. |

## What an agent should see

On a task bead, after **Approved plans**:

```text
RESEARCH (1)
  Publication lag of approved plan links
    The measured lag is why this bead read stays on local data.
    → sase artifact read -p dev research:202612/example/example.md "<why>"
```

The title is the report's first heading when the file is readable here. The sentence is the stored link description, so it still shows when the file is absent. A missing file says the copy is unavailable here and keeps the sentence and the command. The read never fails because a report is missing. `sase bead read` prints the command. `sase bead show` prints the ref. Another project's report names that project's display name in `-p`, the same way approved plans do (`decisions:project-labels-never-keys`).

On the approval screen, the same sentence sits under the plan's goal, before the phases. A legend review that today prints `∴ Research: research:202612/program.md +2 more` instead prints the first sentence and the count. `R` still opens the preview.

A legend phase bead keeps the **Research** section it already has, and each ref gains its sentence when one was stored. The phase prompt that says "see RESEARCH" stays true.

In the plan file, both of these are valid. The second is what new tales and epics use.

```yaml
# legend, still valid
research: research:202612/program/program.md

# tale or epic
research:
  - ref: research:202612/example/example.md
    why: The measured lag is why this bead read stays on local data.
```

A tale or an epic that uses a bare string fails validation with the field path and the example above. A legend that uses a bare string stays valid. Five entries remains the cap. Duplicate refs are rejected. `plan:` refs, URLs, absolute paths, and `..` stay rejected.

At propose time, when this turn's audited reads include research and the plan cites none, the command prints one warning that lists up to three refs and the frontmatter shape. It still proposes. The warning is a nudge. It is not a guess that those reads were inspirations.

When the bead is in research mode and the swarm registered a canonical report, propose refuses until that ref appears with a why. The planner already has a way to learn the path: the lead registers `research:<YYYYMM>/<name>/<name>.md`, and the swarm records the lead's report path. The refusal names that ref. A research-mode bead with no registered report yet is the ordinary optional case, so a planner who is writing before the report exists is not stuck.

## How the links are stored

Two stored edges, one sentence:

- `plan:<path> derives-from research:<path>`, description = `why` when the entry has one, otherwise the existing boilerplate and only for a legacy bare string.
- `bead:<task> derives-from research:<path>`, same description, written when that plan is an approved plan for the task. The bead edge is what the **Research** section reads. Manual and older links stay in **Links**.

The plan edge can be derived from frontmatter the way `_plan_research.py` already derives it. The bead edge should follow the dev-44 path: a detached worker after approval, plus the hourly sweep, writing through the hidden host-owned clone (`decisions:machine-link-writes-off-primary`). A failure there must not fail approval. Bead reads use the stored row only. They do not walk the plan file to discover research, so a slow or missing plan archive cannot blank a sentence that was already copied.

An agent who did the work without a plan, or who found a report after approval, can still write the bead edge by hand:

```bash
sase artifact link add bead:<id> derives-from research:202612/example/example.md \
  "The measured lag is why this bead read stays on local data."
```

That command is the whole "encourage the bead link" surface. It works once `bead` is a recommended source for `derives-from`. Confirm the Rust check before shipping the command in the skill. The registry JSON recommends `plan` and `research` only, and the plan-inlet documentation says propose enforces those kinds. If `link add` is stricter than the word "recommended," the command fails until the registry and the checker agree.

Updating a why replaces the description on the same pair. It must not leave two edges. Derived operation ids include the description, so a changed why is a new operation plus a tombstone of the old one, or an update the reducer already treats as one edge. Workers need a test that one pair shows one sentence.

Public beads name a research ref only when that research repository is public. A private or unknown report is omitted from the section, from diagnostics, and from any text that could be copied onto another bead. This is the same rule dev-44 uses for plans and the linked-reports study uses for report rows. A private bead may name a private report in its own project.

Do not notify a running agent when a citation appears later. `decisions:live-bead-not-snapshot` already makes the agent re-read the bead before it finishes. A note for every new citation would be the interruption dev-44 refused.

## What not to build

- **A new relation.** `inspired-by` would duplicate `derives-from` and force a registry migration for a corpus that does not exist yet.
- **A Bob vault link from the task to the research file.** Bryan already links ref notes, and sase-bob already names those reports on linked-task rows. A second syntax would split one gesture across two tools. bob-cli stays unaware of SASE, which is what dev-44 concluded as well.
- **Automatic links from the read log.** `read` is the audit. `derives-from` is the claim. `link suggest` can offer the reads.
- **Putting the report body on the bead or in the prompt.** The next agent opens it with `sase artifact read` when the sentence says it matters. Inlining the report makes every later agent pay for it.
- **Requiring research on every tale, epic, or bead.** The counts above are the argument.
- **Rewording the current derived description.** Operation ids include it. New sentences use `why`. Old legend links keep `derived from the plan's research: frontmatter field`.
- **Teaching `sase bead ref add` or `sase artifact create --bead`.** Neither stores a sentence that means "this shaped the work."

## Where the work goes

`decisions:rust-core-required` puts the schema change in sase-core. Python in sase should call the binding. The inert warning's text ("a epic") comes from that schema today.

| Repo | Change |
| --- | --- |
| sase-core | `research` is optional on tale and epic. A string stays legend-only. A tale or epic entry is `{ref, why}`. Drop `research-inert-field` once the field does something. Keep the 1–5 cap and the existing locator bans. |
| sase | Derivation uses `why` when present. Bead edge for an approved plan's task sponsor. **Research** section and JSON field on task beads. Approval screen shows the sentence. Registry: `bead` may source `derives-from` toward `research`. `/sase_plan` tells authors the field and the one required case. Docs: plan format, artifact links, bead inspection. Propose warning for unread-but-present research reads. Propose error for a research-mode bead with a registered report left uncited. Host check: tale and epic refs were read; legend refs still must pre-exist. |
| sase-bob | The research-swarm planner instructions name the registered `research:` label and say the plan cites it with a why. No vault writes. No new dispatch behavior. |
| bob-cli | None. |

Privacy, the detached worker, and the sweep should be copied from the approved plan `plan:202612/bob_bead_approved_plans.md` rather than reinvented. That plan's lessons apply directly: only an approved, archived plan qualifies; the approval path stays fast; a public destination never receives a private ref; bead reads stay local.

## Tests that lock the design

- A tale with `{ref, why}` validates. A tale with a bare string fails and shows the mapping example. An epic list of two entries validates. A sixth entry fails.
- A legend bare string still validates. A legend `{ref, why}` validates. The self-created and unread legend errors still fire.
- A tale may cite a report created in this turn after `sase artifact read`. A legend still may not.
- Derivation emits the author's why. A bare legend string still emits the old boilerplate, and a second derive does not queue a second operation.
- An approved tale's task bead gains one `derives-from` edge. A proposal does not. A private report does not appear on a public bead. A missing file still renders the sentence.
- The bead section hides that edge from **Links**, wraps at a narrow width, and is omitted by `--no-links`.
- `sase plan propose` warns, and still proposes, when this turn read research and the plan cites none. It refuses when research mode has a registered report and the plan omits it.
- The test suite does not start the real worker.

## Open choices, with defaults

| Question | Default |
| --- | --- |
| Section title | **Research**, the heading legend beads already use. **Inspired by** matches Bryan's sentence and Bob's label, and it is a one-line rename if the lead prefers it. |
| How many reports on the bead | All of them, up to the plan cap of five, newest approval first. |
| May a private bead name another project's private report? | Yes, when the visibility check matches linked tasks. A public bead never does. |
| What if the swarm has several researcher files and one lead file? | Cite the lead's canonical report. Researcher files stay the lead's `derives-from` siblings. Cite a researcher file in addition only when its finding shaped a decision the lead report does not carry. |
| Should `file:explicit:` stay legal on new tales? | Warn, and tell the author to register a `research:` label. Do not hard-fail in the first version. |

## Recommended solution

Build it in sase-core and sase, with one instruction change in sase-bob, and stop there.

1. **Schema.** Optional `research:` on tales and epics, each entry a `ref` and a `why`. Legends keep today's strings and may adopt the new shape. Remove the inert warning.
2. **Sentence on the link.** Derive `plan derives-from research` with that why. After approval, derive the same edge onto the sponsoring task bead, off the approval hot path, with the dev-44 privacy and sweep rules. Leave the old legend description byte-for-byte alone.
3. **The screen.** A **Research** section on the task bead, and the same sentence on the approval screen. One report, one sentence, one command to open it.
4. **The one requirement.** A research-mode bead with a registered canonical report cannot be planned until the plan cites that report and says why. Every other citation is optional, and propose names the research this turn actually read when the plan cites nothing.
5. **The hand link.** Once the registry allows it, `sase artifact link add bead:<id> derives-from research:<ref> "<why>"` covers work that has no plan.

That is intuitive because the sentence is the thing on the screen. It is reliable because the required case is the one where a report exists by construction, the optional case cannot be faked by a bare ref, and a missing file cannot erase the sentence. It is beautiful because the bead shows one short block in the same voice as **Approved plans**, and the approval screen shows the reason beside the goal Bryan is about to accept.
