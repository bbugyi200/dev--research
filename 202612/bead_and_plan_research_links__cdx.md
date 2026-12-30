# Linking beads and plans to the research that shaped them

*Design recommendation for dev-48 · December 2026 · Independent research*

**Build the authoring guidance.** A reader opening a bead should learn which report mattered and what it changed before deciding whether to read it. The author who made the decision can supply that information in one sentence. SASE already has two good places to put it.

| Where the reader starts | What the author supplies | Where it appears |
| --- | --- | --- |
| The bead | A manual `related` link to the report, explaining why the work matters | `LINKS` on the bead, with a reason |
| A tale or epic | A `links` entry in the draft frontmatter, using `derives-from` and explaining the design choice | The archived plan’s managed **Links** table and the artifact graph |
| A legend | Its existing required `research` field and a sentence explaining the decision in the body | Retained plan metadata and the legend’s existing **Research** view |

Keep the approved plan connection separate. The report can influence the investigation even if the reviewer rejects the proposal.

## The reading experience

Imagine a task to fix duplicate receipts. Here is the existing [plain bead renderer][renderer] with synthetic data, wrapped at 78 columns.

```text
LINKS (1)
  ↔ related · research:202612/retry/retry.md
    Duplicate deliveries reused the same ID, so retry tests should check for a
    single receipt.
    manual · added 2026-12-30T10:00:00Z by atlas-42
```

The link identifies the report. The next sentence tells an engineer exactly what to test. “Background research” or “Read for context” would leave that question unanswered. [W3C’s guidance on link purpose](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html) is a useful design test here. Can readers tell what they will learn from the link and its immediate surroundings?

The task owner could write this link.

```sh
sase artifact link add bead:atlas-42 related research:202612/retry/retry.md \
  'Duplicate deliveries reused the same ID, so retry tests should check for a single receipt.'
```

The planner could add this entry to the draft.

```yaml
links:
  - ref: research:202612/retry/retry.md
    relation: derives-from
    description: "Replays kept the same delivery ID, so store one receipt per delivery ID."
```

The bead records the problem. The plan records the response. If there is only one useful sentence, reuse it. One or two strong sources usually suffice. Put the finding first, use plain language, and aim for one short line of prose. The hard limit is 240 characters for the description. Avoid copying titles, quoted task text, speculative claims or instructions from a report. If the report ruled out an approach, say which one and why.

When a worker needs a particular detail, put it in the relevant step too. For example, “Replay one delivery twice with the same ID and assert one stored receipt. See the retry study’s replay cases.” Include the exact safe locator there. An [audited artifact read][read] strips frontmatter and managed tables. Its [separate summary][summary] shows at most five neighbors and omits the explanations. A crucial test condition buried in the table can disappear from the worker’s context.

## What needs fixing

### Agents get a misleading promise

The [standard planning skill][plan-skill] says SASE derives plan links from artifacts read during the turn. The [research swarm][swarm] repeats that advice to the lead and linker. In practice, an audited read can record an agent’s `read` link. [Read ranking][rank] produces suggestions, and [plan derivation][derive] looks for structured evidence. Neither knows which decision a report changed. [W3C PROV-DM §5.2.1](https://www.w3.org/TR/prov-dm/#term-Derivation) likewise distinguishes the entity produced from the activity that used a source.

I counted link metadata in the local dev index with `sase artifact link list -l 0 -j`. For rows dated December 1–28 UTC, before this task, 212 of 3,266 rows had a research endpoint. Of those, 202 were agent reads across 144 distinct targets, ten were manual plan derivations, and **zero directly paired a bead with research**. The ten plan descriptions spanned 79–165 characters. This is one local aggregate, grouped by row timestamp. It excludes undated or epoch-stamped derivations and can lag durable storage. It cannot tell us how many reads merited citation. It does show that reading and recording a useful direct link are different behaviors.

The specialized [research planner][research-plan] already asks for the exact plan entry shown above. Generalize this pattern to ordinary plans and give the bead owner a matching prompt. Correct the existing promise and the tests that preserve it.

### Using the same relation everywhere can break a retry

SASE’s [relation registry][relation] recommends plan or research endpoints for `derives-from`. The [manual command][ops] accepts more combinations than the [plan frontmatter validator][inlet]. `sase bead ref add` stores plain references without an explanation. `read` and `cites` record agent activity, `implements` connects a plan to work, and bead dependencies control scheduling. Both `related` and `derives-from` passed a direct row check from a bead to research.

There is a stronger reason to choose `related`. [Bob’s bridge][redo] checks **every outgoing** `derives-from` on a bead when recovering a redo. It expects the previous bead alone. Its ordinary previous-run helper also skips writing if any such link exists.

I passed a synthetic issue with one outgoing manual research link into the two real bridge helpers using an in-memory project that captured writes.

| Research relation | Attach previous run | Recover redo against the expected previous bead | Recover with correct previous link already present |
| --- | --- | --- | --- |
| `related` | Requested the write | Requested the write | Kept the existing link |
| `derives-from` | Skipped | Raised `SaseApiError` | Raised `SaseApiError` |

The test covered recovery and previous-run logic only. The symmetric link has a cost. It conveys no direction and stays out of automatic prompt expansion. The explanation supplies the meaning in both directions. In a synthetic [projection][projection], the report displayed both the related bead and the plan it informed. There is no need to author a reverse link.

### The two frontmatter keys have different lifetimes

I tested SASE `9e4cc6194dbf` with its pinned core `c8f0ed578ed1`. I exercised the [Rust plan validator][validator] through the SASE binding, the [proposal parser][inlet] and the [derivation helper][derive] against 21 synthetic cases across three tiers. I also ran four temporary tale fixtures through the installed `sase plan validate -j`.

| Draft input | What happened |
| --- | --- |
| Tale or epic without citations | Passed cleanly |
| Tale or epic with `research` | Passed with `research-inert-field`. Normalized research was empty, yet the raw frontmatter still generated a generic derivation candidate. |
| Tale or epic with a valid `links` row | Passed both checks. The parser removed the key from the content prepared for archiving. |
| Malformed list, 241-character reason or `derives-from` pointing to a file snapshot | Ordinary tale and epic validation passed. The [separate proposal check][proposal] rejected each. |
| Legend with only `links` | Failed the required research check |
| Legend with valid `research` | Passed offline. [Proposal-time checks][legend] additionally enforce resolvability, prior existence and audited reads of artifact refs for agents. |

An important edge case concerns legends. With both keys naming the same target, the raw derivation helper yielded zero candidates while the explicit entry was present and one after it was stripped. The [archive path][archive] publishes the authored links and then runs derivation against the stripped file. The [event reducer][reducer] chooses the last sorted active operation ID. In a separate simulation with two independent active writes for the same edge, changing their ID order switched which description appeared. I reproduced the collision in isolation. I have no evidence of a lost production description. Keep the required legend field, explain the decision in prose, and avoid instructing agents to double-enter a legend source. If both writers must coexist later, test manual precedence through archive and replay first.

## Changes to the request and why

1. **Treat “inspired” as a decision test.** Could the agent say what it chose, rejected, scoped or tested differently because of the report? If yes, link it. Otherwise leave the read history alone. A report produced as the deliverable already has its return evidence. That alone says nothing about what inspired the work.
2. **Use ordinary draft frontmatter for ordinary plans.** This satisfies the authoring request. It deliberately gives up permanent YAML on tales and epics. SASE already preserves the described relationship as a manual link. If an offline consumer must extract citations from archived YAML alone, revisit the schema in Rust and its consumers. That would be a larger requirement.
3. **Make the encouragement specific to the decision maker.** The person or agent filing a new task can link its source before marking it ready. A worker with new evidence can link their own bead. A planner can link the explicitly owned sponsoring task before proposing, while the task is still open. The reason must remain true even if that proposal is rejected. A phase-specific discovery belongs on that phase. Avoid copying a parent’s sources to every phase or reaching into a linked task. A standalone planner without a bead only writes the plan entry.
4. **Keep every citation optional outside existing legend requirements.** No new approval gate, close check, metric of links per task, or historical backfill. I checked the predecessor bead dev-44 and the approved plan cited in its return. Its automatic link depends on a verified approval in the shared archive. There is no equivalent event proving that a read changed someone’s mind.

## Implementation boundaries

| Surface | Smallest useful change |
| --- | --- |
| [SASE task and phase prompts][prompts] and [new task skill source][new-task] | Add a conditional sentence at the point of doing or filing work. Show the bead command with a concrete reason. A phase worker’s authority stays with its own bead. |
| [Planning skill source][plan-skill] and [validation help][explain] | Replace the automatic-link claim. Show one optional `links` example for tales and epics, retain the legend rules, and mention the separate proposal checks. Use the normal skill generation and deployment process. |
| [Research planner][research-plan] and [swarm delivery instructions][delivery] | Preserve the exact selected input and the fallback for optional links. Prompt the owner after reading the report, before proposing a plan or recording a no-build return. Remove the mistaken automatic-link wording from the lead and linker prompts. |
| [Bob dispatch][draft] and [claim delivery][claim] | Give a short owner-only cue on routes that bypass the ordinary task prompt. Keep any cue outside quoted data. Reuse existing contract composition and test for one cue per rendered route. |
| [Bob CLI request extraction][requests] and [report facts][facts] | Leave intact. These report vault facts and saved source addresses. The agent can judge influence after making a decision. |

Proposed cue for a bead owner, with the actual bound ID substituted by the prompt where available.

> If a report changed your approach or tests, link it once on the bead you own. Use `sase artifact link add bead:<id> related <report-ref> "<finding and what it changed>"`. Check existing links first. Use only a verified same-project report and wording safe to publish on both sides. Skip uncertain cases.

### Keep the bridge’s existing checks

[Report lookup][lookup] already verifies saved repository identity, path, project, visibility and resolution before including a report in Bob context. [Linked Tasks][linked] only prompts the reader to consult relevant reports. These reports can come from another project, and a worker may find them irrelevant. The [draft code][draft-links] links the task to other beads. It has no evidence about design choices. Do not convert those rows automatically. Preserve `REPORT_RULE` when adding a separate cue because [late-link handling][late] compares its text to decide whether the bead already has the reading advice.

### Respect the owner and the source

In a planning swarm, only the planner writes on the sponsor. Use the lead’s selected `__final.md` when present, or the lead’s registered canonical report for a swarm without a linker. A concurrent publication does not change the source the planner read. Honor one explicit input when supplied. Never promote all drafts. Missing or ambiguous input leaves the task open. A no-build recommendation that actually settles the question can justify a direct link. Keep the required snapshot and label in the return. Report-only delivery, question answering, tale completion and epic landing keep their existing ownership and evidence rules. An edge cannot substitute for a return.

### Protect both audiences

The same description and the other endpoint’s identity can appear on each artifact. A public report can expose a private bead just as a public bead can expose a private report. Use exact, audited, project-local report identities without a prompt-time `@`. Require evidence that both endpoints and the sentence are mutually shareable. Skip if uncertain. A successful read proves access for one reader only. Do not assume the manual CLI performs [the approved-plan visibility check][visibility]. A foreign report can be read with its project selector, but a bare local reference could point to a different file. When safe, put `sase artifact read -p <project> <ref> "<why>"` beside the relevant step in the body. If only a registered snapshot resolves, use it for the audited read and applicable evidence. Never fabricate a label, substitute a file ID in the plan’s `derives-from` entry, or expose a protected locator in fallback prose or diagnostics.

### Preserve existing explanations

Inspect the bead’s [`artifact_links`][json] for the counterpart and existing reason before adding. In my row probes both relations returned `added`, then `unchanged` for identical input and `updated` for changed prose. A check before writing cannot prevent simultaneous writers, so assign one owner. For the predecessor, the audited bead read showed two related links. During this investigation `sase artifact link list -R related -l 0 bead:dev-44` listed one from the index and zero with `-s store`. I did not establish why they differed. This is also why the aggregate counts above are descriptive only. Use the bead view the next worker will see. If a write fails or its outcome is unclear, avoid blind retries or repair commands. Keep working and mention any unresolved gap without leaking data.

### Handle plan failures locally

Correct malformed YAML and ordinary validation errors. If only optional citation publication fails before staging, remove the failing optional row, keep all other valid entries, retain the safe source and decision in the body, revalidate and propose again. The [archive error path][archive] restores the scratch file on publication failure. Never infer that a failed publication rolled back every event. Do not run migrations. Preserve the strict legend checks. A staged proposal ends that turn. Do not assign any follow-up link work to an agent after staging.

### Keep the change small

Use the existing CLI and publishing path. The governing SASE decisions are `decisions:machine-link-writes-off-primary`, `decisions:live-bead-not-snapshot` and `decisions:rust-core-required`. Bob’s `decisions:task-text-stays-live-on-its-bead` also applies. Leave live task text, notes and dispatch-time lookups unchanged. Neither the prompt changes nor the examples require a new Rust schema, a new relation, a vault edit or an extra background job.

## How to evaluate it

- Exercise ordinary direct work, a new task, a standalone tale, a sponsored epic, a phase, a planning swarm with and without a linker, and the no-build exit. Run one case where an agent consulted three reports but used only one. Expect one chosen source per relevant artifact, zero for an irrelevant read, and no new notes or returns from helpers.
- Test the exact example through both validators and the archive in isolated stores. Read back the bead in plain text and JSON, the plan as an audited worker, and the report’s reverse links. Verify the reason survives, the managed table appears once and a second projection preserves it. Confirm no duplication in the approval or legend sections. Include an interrupted redo with a research link.
- Exercise a missing source, equal filenames in different projects, unknown visibility, a private bead and public report in each direction, existing human wording, and a link-store outage. Check that no protected detail escapes, no unrelated approval is lost, and ordinary work can finish.
- Replace the old promise asserted by [the skill test][skill-test] and [plugin tests][plugin-test]. Extend [the existing archive test][archive-test] and [redo tests][redo-test]. I exercised the components in isolation. I did not propose a live plan, write a manual production link, or edit the vault.
- Review the next ten eligible tasks with a second reader. Ask them to name the decision and open the right study from the bead alone. Count omissions, misleading links, overwritten reasons and extra attempts separately. If authors choose relevant sources but often forget to link them, consider a suggestion at proposal time. If the reader cannot find the link, revisit presentation.

## Recommended solution

Ship a small change to the authoring prompts, their examples and their tests. **Use a described `related` link on the owned bead and an optional `derives-from` entry under `links` on ordinary plans.** Keep legend validation as it stands. Put any essential finding directly in the step that depends on it. This gives the next reader an immediate reason to follow the report, preserves Bob’s previous-run behavior, and lets work with no meaningful research proceed quietly.

[read]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/artifact_cli/read.py#L219-L224
[summary]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/sdd/artifact_link_neighborhood.py#L68-L86
[plan-skill]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/macros/skills/sase_plan.md#L9-L58
[rank]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/artifact_links/read_candidates.py#L1-L46
[derive]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/artifact_links/derive/_plan_research.py#L9-L76
[ops]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/artifact_cli/link_ops.py#L75-L116
[inlet]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/sdd/artifact_link_inlet.py#L185-L285
[projection]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/sdd/_artifact_link_projection.py#L232-L288
[legend]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/sdd/plan_research_host.py#L42-L128
[archive]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/main/_plan_propose_archive.py#L135-L193
[prompts]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/default_config.yml#L2734-L2794
[new-task]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/macros/skills/sase_new_task.md#L128-L154
[explain]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/main/plan_explain.py#L45-L120
[visibility]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/sdd/approved_plan_tasks.py#L62-L88
[json]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/bead/cli_detail_json.py#L108-L136
[skill-test]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/tests/main/test_init_skills_source_content.py#L68-L77
[archive-test]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/tests/test_plan_command_handler_metadata.py#L236-L324
[renderer]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/bead/_cli_detail_sections_links.py#L39-L65
[proposal]: https://github.com/sase-org/sase/blob/9e4cc6194dbf8595f97bdd19f4aefc6ff3fa750a/src/sase/main/plan_propose_handler.py#L189-L204
[redo]: https://github.com/bobs-org/sase-bob/blob/951e687f59084fd9c4c4f30967dc8bcc50bf797d/src/bob_sase/sase_api.py#L1166-L1227
[draft]: https://github.com/bobs-org/sase-bob/blob/951e687f59084fd9c4c4f30967dc8bcc50bf797d/src/bob_sase/draft.py#L1072-L1111
[claim]: https://github.com/bobs-org/sase-bob/blob/951e687f59084fd9c4c4f30967dc8bcc50bf797d/src/bob_sase/claim.py#L2294-L2395
[lookup]: https://github.com/bobs-org/sase-bob/blob/951e687f59084fd9c4c4f30967dc8bcc50bf797d/src/bob_sase/linked_reports.py#L118-L186
[linked]: https://github.com/bobs-org/sase-bob/blob/951e687f59084fd9c4c4f30967dc8bcc50bf797d/src/bob_sase/linked_section.py#L96-L107
[draft-links]: https://github.com/bobs-org/sase-bob/blob/951e687f59084fd9c4c4f30967dc8bcc50bf797d/src/bob_sase/draft.py#L1112-L1122
[late]: https://github.com/bobs-org/sase-bob/blob/951e687f59084fd9c4c4f30967dc8bcc50bf797d/src/bob_sase/late_links.py#L480-L484
[redo-test]: https://github.com/bobs-org/sase-bob/blob/951e687f59084fd9c4c4f30967dc8bcc50bf797d/tests/test_sase_api.py#L2327-L2358
[relation]: https://github.com/sase-org/sase-core/blob/c8f0ed578ed18debd5ee119d87154f53b1f8f914/crates/sase_core/src/artifact_link/relation.rs#L90-L144
[validator]: https://github.com/sase-org/sase-core/blob/c8f0ed578ed18debd5ee119d87154f53b1f8f914/crates/sase_core/src/plan/validate.rs#L912-L929
[reducer]: https://github.com/sase-org/sase-core/blob/c8f0ed578ed18debd5ee119d87154f53b1f8f914/crates/sase_core/src/artifact_link/events.rs#L894-L943
[requests]: https://github.com/bobs-org/bob-cli/blob/3e40f4ec4b8f6939942443e81f9c11ff1abb6489/src/native/agents/requests.rs#L1-L18
[facts]: https://github.com/bobs-org/bob-cli/blob/3e40f4ec4b8f6939942443e81f9c11ff1abb6489/src/native/agents/requests/reports.rs#L1-L37
[delivery]: https://github.com/sase-org/sase-research-artifacts/blob/65935e83821e11ed5a7f1015619ef59f3034febb/src/sase_research_artifacts/xprompts/research_swarm.md#L747-L790
[swarm]: https://github.com/sase-org/sase-research-artifacts/blob/65935e83821e11ed5a7f1015619ef59f3034febb/src/sase_research_artifacts/xprompts/research_swarm.md#L258-L273
[research-plan]: https://github.com/sase-org/sase-research-artifacts/blob/65935e83821e11ed5a7f1015619ef59f3034febb/src/sase_research_artifacts/xprompts/research_plan.md#L21-L70
[plugin-test]: https://github.com/sase-org/sase-research-artifacts/blob/65935e83821e11ed5a7f1015619ef59f3034febb/tests/test_macro_loading.py#L226-L250
