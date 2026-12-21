[Bob CLI agent notes](https://github.com/bobs-org/bob-cli/blob/10e312a5a9b5a81de1d9b3b01b69eb61ed6d6f49/src/native/agents/note.rs) · 2026-12 · Public research edition

# Clickable agent evidence in Obsidian: resolve once on the host, store the link in the note

Consolidated report for the Bob task *"Add support to bob-sase plugin for
auto-rendering links to sidecar repos"*. It merges two independent studies
([cdx](agent_evidence_link_resolution__cdx.md), [cld](agent_evidence_link_resolution__cld.md))
with a third round of verification against live notes, the SASE resolver and the
machines that actually read the vault. All examples are synthetic.

## Verdict

**Build it, but re-scoped. Do not build it as a bob-sase render-time feature.**

- **The idea is right.** Evidence is the reviewer's index when deciding to accept,
  request changes or drop a run. Today only 5 of 19 evidence items in the vault are
  clickable, and none of them are SASE references.
- **The layer is wrong.** A reference like `research:202612/comparison.md` is
  project-relative. Turning it into a URL needs the run's project, that project's
  sidecar remotes and SASE's reference grammar. The dispatch host has all three at
  harvest time. The laptop where notes are read has only some of them (see F1).
- **Recommended:** the sase-bob bridge asks SASE to resolve each evidence item when it
  harvests a return, in the run's own project, against a freshly fetched remote tree.
  bob-cli then writes a renderer-owned Markdown link next to the agent's unchanged text.
  The link sits in the note's bytes, so it works in Live Preview, Reading view, with
  plugins off and on every synced machine. A relink command backfills old notes and
  repairs links later. **No plugin change is required for v1.** bob-sase keeps only
  optional desktop extras.
- **Agents stay free.** No new refusals and no new submission format. Bob adds return-time
  warnings and prompt guidance, but does not enforce them. The task note's preference
  stands. I do not overrule it.
- **Robustness is the bigger win.** Link only what was verified. Pin the link to the
  commit where the file was verified, so later moves do not break it. Give every item a
  status, so a bad reference is visible instead of silently dead.

## The case to solve

The motivating note is a **direct** dispatch run whose Evidence list holds one plain
research reference. It has no report pointer. The reader is in Live Preview on a desktop.
A synthetic equivalent:

```markdown
<!-- bob:agent:begin v1 -->
> [!success] ✓ Review
> **Verify:** Compare the two tables.

**Evidence (1)**

- research:202612/comparison.md

**Timeline**
- *2026-12-01 09:30* — review
<!-- bob:agent:end -->
```

A fix that only handles research-mode returns, the Agent Card, recipe fences or Reading
view would miss this case.

## What the evidence looks like today

I re-ran the survey both researchers did, using read-only `bob agents list` and
`bob agents show`. It covers 31 agent notes from 4 projects. 7 notes carry evidence, with
19 items in total. The counts match the cld report.

| Shape | Synthetic example | Items | Clickable today | After v1 |
| --- | --- | ---: | --- | --- |
| https URL | `https://github.com/o/r/commit/<sha>` | 5 | yes (autolink) | yes (unchanged) |
| Whole SASE document ref | `research:…`, `plan:…` | 5 | no | yes, when verified |
| Bare 40-hex commit | `4be1c0de…` | 3 | no | when a known repo has it |
| Indexed file | `file:explicit:<24-hex>` | 1 | no | text, `local only` |
| Project + ref + note | `demo plan:202612/y.md (follow-ups)` | 2 | no | yes |
| GitHub shorthand + path | `org/repo@abc1234 src/x.py` | 2 | no | phase 2 |
| Vault-relative path | `ref/chat/some_note` | 1 | no | phase 2 (wikilink) |

That is 26% clickable today and about 74% after v1. Every remaining item gets an explicit
status instead of looking like a link to nowhere. Note-level mix: 16 manual binds and 15
dispatch runs. Manual binds produce most of the free text.

## New findings from verification

These findings are new or correct one of the two reports. The rest of the design follows
from them.

**F1. The reading laptop cannot resolve most notes locally.** The laptop has `sase`
installed, so bob-sase finds it. But it registers only 2 of the 4 projects that own
agent notes. 15 of the 31 notes belong to projects it does not know. The cdx design
resolves per note on the reading machine, so it would show copy-only for about half the
notes on the very machine where reading happens. It falls short there without any
failure.

**F2. Local clones are stale, so a local existence check gives false negatives.** On the
dispatch host, the owning project's primary research clone was 28 commits behind its
remote. `sase artifact show` reported the motivating report as `missing`. After a fetch,
the remote tree had it. A status of `missing` must therefore come from a freshly fetched
remote tip, never from an arbitrary local clone. The cld status vocabulary defines
`missing` against "clone present", which would have mislabelled this exact item.

**F3. A note's project is not always the reference's project.** At least 3 of the 7 SASE
document refs in the sample live in a project other than the note's own:

- one bare `research:` ref on a manual-bind note points into another project's sidecar;
- two free-text items prefix another project's name.

Resolving in the note's project would have produced a plausible link to the wrong
repository, which 404s. Separately, a `plan:` ref resolved `exact` in two projects. In
one it came from the right sidecar. In the other it came from a home-level plan
store that has no hosted remote. Cross-project fallback must therefore require **exactly
one hit among stores with a hosted remote**, and it must never guess.

**F4. SASE already renders this shape.** Published bead pages render stored references
as `[escaped ref](https://…/blob/HEAD/…)`. They fall back to escaped plain text "rather
than as a broken link"
([`render_references`](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/bead_pages/rendering_identity.py#L108-L126)),
using the same
[`HostedLinkResolver.artifact_url`](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/sdd/hosted_links.py#L130-L149)
both researchers found. The proposal reuses an existing SASE rendering rule. It is not a
new invention.

**F5. Renderer-owned links cannot be forged by agent text.** bob-cli's inert boundary
rewrites `[` and `]` in agent text to `\[` and `\]`
([`inert.rs`](https://github.com/bobs-org/bob-cli/blob/10e312a5a9b5a81de1d9b3b01b69eb61ed6d6f49/src/native/gmail/body/inert.rs#L366-L368)).
An unescaped trailing `[label](url)` on an Evidence bullet can therefore only come from
bob-cli itself. The parser can strip it deterministically and recover the agent's exact
text.

**F6. A phone is not part of documented vault sync.** Git sync covers two Linux machines
and one laptop. The cld report weighted mobile heavily. The real constraints are desktops
without the right SASE projects (F1), plugins-off views and future clients. Storing links
in bytes helps all of these, so cld's conclusion holds on different grounds.

**F7. Bob's own precedent favors bytes over cached side data.** The accepted bob-cli
decision
[`cabinets-absorb-catalogs-at-render-time`](https://github.com/bobs-org/bob-cli/blob/10e312a5a9b5a81de1d9b3b01b69eb61ed6d6f49/sase/memory/decisions/cabinets-absorb-catalogs-at-render-time.md)
keeps the stored Markdown authoritative. It explicitly rejected rendering cached report
JSON in place of the note's bytes, "so staleness hides catalogs". The cdx design paints
links from a cached subprocess reply, which is the rejected pattern.

**F8. Reports move right after they are cited.** Swarm research moves each researcher's
report into a collection directory after the researcher cites it in a return. This
collection did exactly that to both input reports. A `blob/HEAD/<old path>` link stored at
harvest would already be dead. A link pinned to the harvest-time commit still works.

## Where the two researchers disagreed

| Question | cdx | cld | Resolution |
| --- | --- | --- | --- |
| Where does a ref become a URL? | At render time on the reading machine, via a per-note `sase-bob` JSON helper | At harvest on the dispatch host, stored in the note | **Harvest.** F1, F6 and F7 decide it. Render-time resolution fails on the main reading machine and repeats the rejected cached-data pattern. |
| Change the note format? | No; Bob's bytes stay inert | Yes; bob-cli writes `[label](url)` | **Yes, additively.** F4 and F5 make it safe and precedented. Old parsers keep working (see risks). |
| Which plugin owns it? | bob-sase (new note renderer) | bob-ledger-tools decorates; bob-sase only extras | **Neither, for v1.** Plain Markdown needs no plugin. Card and chip status come in phase 2. |
| `HEAD` or pinned links? | Separate "current file" from "delivered snapshot"; never call a branch link immutable | `HEAD` by default | **Pinned when verified, labelled `current` otherwise.** F8 tips the balance. This keeps cdx's honesty rule. |
| `missing` status | Typed miss reasons | `missing` when clone present but path absent | **Only against a fetched remote tip** (F2), after the cross-project check (F3). |
| Free-text items | Whole-item matches only | Span tokenizer | **Link the first recognized span, but append the link instead of splicing it in.** This handles free text with one rule (see the stored form). |
| Agent Card trust rule | Leave the card alone | Amend to "an agent never chooses a link target" | **Leave it for v1; amend in phase 2** when the card lists evidence. cld's wording is the right amendment. |

Both researchers agree on the rest, and this report keeps those points:

- reuse SASE's resolver and never rebuild URLs in JavaScript;
- run a full Rust-backed parse before building a URL, because the URL builder drops
  everything after `#`;
- enforce https and an allowlisted host;
- never decode escaped agent text into markup;
- add no agent restrictions;
- treat `file:` snapshots as local-only for now.

## Critique of the plan as written

**Is it a good idea?** Yes. Review is the bottleneck of the Bob and SASE loop. One click
instead of "copy, open a terminal, run `sase artifact open`" pays off on every review.
The hard part, mapping a reference to a hosted URL, already exists in SASE.

**What I would change:**

1. **Wrong layer.** "Auto-rendering" implies matching `research:` at paint time and
   building a URL in the plugin. That requires a copy of SASE's grammar and a
   project-to-sidecar map on every reader. It drifts, it cannot verify targets, and it
   fails without plugins and on desktops missing the project (F1).
2. **Wrong plugin.** bob-sase is the recipe-fence and language-server plugin. Agent notes
   are written by bob-cli, and their chips and card belong to bob-ledger-tools.
3. **Too narrow.** "Sidecar repos" covers 5 of 19 items. Commits, free text with refs and
   agent pages matter as much.
4. **Robustness is missing from the requirement.** The sample already contains a
   cross-project ref, a commit found in no known checkout, and a report that a stale
   clone calls missing. A plausible link to the wrong place is worse than honest text.

## Options compared

| Option | Works on every synced desktop and plugins-off | Correct project and target | Drift risk | Agent burden | Size |
| --- | --- | --- | --- | --- | --- |
| A. Plugin regex plus static project map | No | Guesses; no verification | High | None | S |
| B. Plugin asks local `sase` per note (cdx) | Only where the project is registered; not plugins-off | Yes, where registered | Low | None | M |
| **C. Resolve at harvest, store link in note (recommended)** | **Yes** | **Yes, verified against the remote** | Low; relink repairs | None | M (three small PRs) |
| D. `obsidian://` URI resolved on click | Desktop with plugin only | Where registered | Low | None | M |
| E. Require agents to submit https URLs | Yes | Agent-computed, often wrong | n/a | **High** | S |
| F. Mirror reports into the vault and wikilink them | Yes | Yes | Copies go stale | None | L |

C is the only option that is correct by construction and works everywhere. B and D
remain possible later as desktop extras. E contradicts the task note and degrades the
data, because canonical references are better identities than URLs: they can be grepped,
re-resolved and audited through `sase artifact`.

**Cheaper stopgap, not recommended:** sase-bob could append the bare URL to the item text
(`research:… https://…`). It would autolink with no bob-cli change. It is ugly, it
changes `evidence_items` semantics, and bob-cli ships daily, so do it properly instead.

## Requirement adjustments (called out explicitly)

> **R1. Re-home the feature.** SASE resolves, sase-bob enriches at harvest, bob-cli
> stores and renders. bob-ledger-tools decorates in phase 2. bob-sase gets only optional
> phase-3 extras. Suggested task title: *Host-resolved links for agent evidence in Bob
> notes.*
>
> **R2. Broaden "sidecar repos" to "every evidence item with a hosted page".** Cover
> research and plan documents, commits (bare or `stitch:`), and agent pages in v1.
> GitHub shorthand and vault paths follow in phase 2.
>
> **R3. Links must live in the note's bytes.** They must work with plugins off, in both
> views and on every synced machine, without local SASE.
>
> **R4. Link only verified targets.** Resolve in the run's own project, read from the
> bridge's request record and not from the display name in the note. Verify against a
> freshly fetched remote tip. Fall back across projects only on a unique hit among
> hosted stores. Never guess.
>
> **R5. Pin verified document links to the commit where they were verified.** Label
> unverifiable fallbacks as `current`. Evidence describes what was delivered, and pins
> survive the moves SASE itself performs (F8).
>
> **R6. Give every item a resolution status, and never change run state because of it.**
> A `review` with a missing ref stays `review`.
>
> **R7. Keep agent submission unrestricted.** Add only warnings and guidance. I am
> **not** overruling the task note. Enforcement would gain little, because host
> resolution plus status already exposes bad refs, and it would cost the free-text
> channel.

## Other ways to make evidence links robust and useful

This answers the task's explicit requirement. Items are ranked by value per unit of
effort. Items 1–3 are v1.

1. **Host resolution with per-item status.** This is the core of the recommendation.
2. **Pinned links plus a relink command.** Pins survive renames and collection moves. A
   relink re-resolves stored refs after a remote change or a deliberate move, and the
   same command backfills existing notes.
3. **Verify against the fetched remote, with a unique cross-project fallback.** This
   removes the stale-clone false negatives (F2) and the wrong-repo links (F3) found in
   real data.
4. **Return-time warnings while the agent is alive.** `sase bead return` runs the same
   resolver and prints warnings such as `research:… not found in this project's research
   sidecar` or `bare SHA not in known repos; prefer stitch:<repo>@<sha>`. It records the
   return anyway. This is the cheapest moment to fix a typo.
5. **Prompt guidance, not rules.** Both return prompts should prefer canonical refs and
   say to prefix another project's document with that project's name. Real agents
   already do this. Drop "file paths" from the bob-return wording, because they never
   resolve off-host.
6. **Pair a research snapshot with its report.** Research returns cite both
   `file:explicit:<id>` and `research:<path>`. The host already binds them, because
   `ResearchReportRecord` carries the artifact ID and the canonical label
   ([source](https://github.com/sase-org/sase/blob/f533b0bd820cf9634feba1e4b20abf68c69b9297/src/sase/agent/host_completion.py#L48-L56)).
   Render the snapshot row as `snapshot of research:…` instead of a second dead ID.
7. **A "Host saw" list.** Harvest already holds the run's commits and artifacts but
   writes only their counts. Resolve them through the same path and render them
   separately from the agent's claims. That matches the card's existing split between
   host-attested facts and what the agent says.
8. **Unresolved counts on the chip and card.** Show `✓ review · 3 · 1 unresolved`. On the
   Agent Card, list evidence with the cld trust-rule amendment: "an agent never chooses a
   link target; only host-resolved URLs on allowlisted hosts become links".
9. **Vault paths become wikilinks, and GitHub shorthand becomes a blob link.** bob-cli can
   verify a vault path itself. SASE resolves `org/repo@sha path` only for repositories it
   knows.
10. **Desktop extras in bob-sase (optional).** Add an "open in local checkout" action via
    `sase artifact open`, and an LSP `documentLink` provider so `@research:` refs inside
    recipe fences become clickable. That second feature covers the reviewer's *own* refs,
    which is a separate wish from agent evidence.
11. **A gateway artifact route (later).** Paired desktops could then view `file:`
    snapshots off-host. Gate access alone must not grant artifact reads.

## Recommended solution

```mermaid
---
title: "Where should an evidence ref become a link?"
accTitle: "Evidence link pipeline, today and proposed"
accDescr: "An agent return reaches the sase-bob bridge on the dispatch host. The proposal resolves each item there with SASE's hosted-link resolver, then bob-cli writes a plain Markdown link into the agent note, which every synced Obsidian view renders. A relink command re-runs resolution for old notes."
config:
  flowchart:
    rankSpacing: 26
    nodeSpacing: 28
    wrappingWidth: 260
---
flowchart TB
  AG["`**Agent return**<br/>refs, SHAs, URLs, free text`"]
  HARV["`**sase-bob harvest**<br/>dispatch host, knows the project key`"]
  RES["`**SASE resolver**<br/>fresh remote tree, pinned URL`"]
  UPD["`**bob agents update**<br/>inert text plus checked link`"]
  NOTE["`**Agent note**<br/>plain Markdown link in its bytes`"]
  VIEW["`**Every synced Obsidian view**<br/>Live Preview, Reading, plugins off`"]
  RL["`**Relink command**<br/>backfill and repair old notes`"]
  AG -->|"returns"| HARV
  HARV -.->|"proposed: resolve each item"| RES
  RES -.->|"proposed: url and status"| HARV
  HARV -->|"items, now with links"| UPD
  UPD -->|"writes"| NOTE
  NOTE ==>|"syncs and renders"| VIEW
  RL -.->|"proposed: re-runs resolution"| HARV
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3
  class AG,HARV,UPD muted
  class RES,RL focus
  class RES proposed
  class RL proposed
  class NOTE,VIEW outcome
```

*Figure 1. Only the dispatch host knows the run's project key and can fetch each
sidecar's remote. It resolves each item once, bob-cli stores the result as ordinary
Markdown, and every view renders it without help. Dashed boxes and edges are proposed.*

### Per-item resolution rule

```mermaid
---
title: "Which evidence items get a link, and to where?"
accTitle: "Per-item evidence resolution rule"
accDescr: "Each evidence item is checked in order: recognized reference, hosted page kind, presence in the run's project at the remote tip, a unique hit in another project, or an unreachable remote. Only verified items get a pinned link; others keep their text with a status."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 10
    wrappingWidth: 170
---
flowchart TD
  Q1{{"`**Known ref or SHA?**`"}}
  Q2{{"`**Hosted kind?**`"}}
  Q3{{"`**At run's tip?**`"}}
  Q4{{"`**Unique elsewhere?**`"}}
  TEXT["`**Text as written**<br/>URLs still autolink`"]
  LOCAL["`**Text, local only**<br/>file, patch refs`"]
  LINK["`**Pinned link**<br/>verified commit`"]
  XLINK["`**Pinned link**<br/>names other project`"]
  UNV["`**Current link**<br/>unverified`"]
  MISS["`**Text, not found**<br/>state unchanged`"]
  Q1 -->|No| TEXT
  Q1 -->|Yes| Q2
  Q2 -->|No| LOCAL
  Q2 -->|Yes| Q3
  Q3 -->|Yes| LINK
  Q3 -->|"can't reach"| UNV
  Q3 -->|No| Q4
  Q4 -->|Yes| XLINK
  Q4 -->|"No / several"| MISS
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  class Q1,Q2,Q3,Q4 decision
  class LINK,XLINK outcome
  class TEXT,LOCAL,UNV,MISS muted
```

*Figure 2. An item becomes a pinned link only when the fetched remote proves the target
exists, first in the run's project and then in exactly one other project. Everything
else keeps the agent's text, with a status that never changes the run's state.*

For commits, "at run's tip" means the commit exists in the run's primary repository or
a linked repository. "Elsewhere" means exactly one other known repository. Commit URLs
are already immutable.

### Contract changes by repository

**SASE: expose the resolver as a read-only batch surface.** The name below is a proposal;
follow SASE's CLI rules.

- Add `sase artifact resolve --project <name> -j -- <item>...`. For each item it returns
  the input index, the recognized span, `ref`, `kind`, the resolving `project`, `url`,
  `pinned` (bool), `status` and `reason`.
- Parse with the Rust-backed reference parser first. Reject invalid fragments before
  building a URL.
- Recognize registered `<kind>:<arg>` refs, an optional leading project token that
  exactly matches an enabled project's display name or alias, and bare 7–40-hex
  commits. Look commits up in the primary and linked repositories through the inventory
  that `stitch:<repo>@<sha>` already uses.
- For document kinds, run one bounded `git fetch` per needed sidecar per batch. Check the
  path at the fetched branch tip, then build `blob/<tip-sha>/<path>` by giving
  `HostedArtifactLinks` an explicit revision. On fetch failure, return the existing
  `blob/HEAD` URL with status `unverified`.
- Apply the cross-project fallback from F3. No checkouts are created, no artifact bodies
  are read and no consumption events are recorded.

**sase-bob: enrich at harvest, never block on it.**

- Before both `bob agents update --evidence-json` call sites
  ([L501](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/bob_client.py#L501),
  [L590](https://github.com/bobs-org/sase-bob/blob/e9a77166536391afdb23470bfd3267fb559cdea2/src/bob_sase/bob_client.py#L590)),
  call the resolver with the run's project key.
  - Dispatch runs take the key from the request record.
  - Manual binds use a unique catalog match. Ambiguity yields text only.
  - Never use the display name stored in the note; cdx showed it is not a key.
- Use a fixed time budget, for example 10 s. On any error or timeout, write plain
  strings exactly as today.
- Add `sase bob evidence relink [--agent STEM | --all] [--dry-run]`. It re-resolves the
  stored agent text and rewrites only link suffixes. State, timeline and counts stay
  unchanged, and it is idempotent. Run it once to backfill the 7 existing notes.

**bob-cli: store renderer-owned links next to inert text.**

- `--evidence-json` items accept a string, as today, or
  `{"text": …, "link": {"url", "label", "status", "kind", "project"}}`. The JSON change
  is additive.
- Check every URL against a policy before writing it:
  - https only, on an allowlisted host (default `github.com`, configurable);
  - no credentials, port, whitespace or control characters, and a length cap;
  - `(` and `)` percent-encoded.
  A URL that fails the policy is stored as text only. An update never fails because of a
  link.
- Render each item as `- <inert text>` plus at most one renderer-owned suffix:
  `· [open ↗](<pinned url>)`, `· [open in <project> ↗](…)`, `· [current ↗](<HEAD url>)`,
  or `· not found`.
- The parser strips the suffix. F5 makes the suffix unforgeable. `bob agents show -f
  json` keeps `evidence_items` byte-identical to today and adds
  `evidence_links[] = {index, url, label, status, kind, project}`.
- Record a decision: *evidence links are host-resolved, and agents never choose link
  targets.*

**Plugins: nothing in v1.** Phase 2 adds the Agent Card evidence list, the chip's
unresolved count and optional kind icons in bob-ledger-tools. Phase 3 adds the optional
bob-sase extras.

### What the stored note looks like

```markdown
**Evidence (4)**

- research:202612/comparison.md · [open ↗](https://github.com/example-org/demo--research/blob/9c1f…/202612/comparison.md)
- demo plan:202612/follow_ups.md (follow-ups) · [open in demo ↗](https://github.com/example-org/demo--plans/blob/41ab…/202612/follow_ups.md)
- file:explicit:0123456789abcdef01234567
- plan:202612/typo.md · not found
```

The agent's text stays first and selectable, so the canonical ref can still be copied,
grepped and re-resolved. Free text needs no splicing. A synthetic report path is shown;
real links carry full commit SHAs.

The suffix form is chosen over cld's `[ref](url)` form for three reasons. One rule covers
whole refs and free text alike. Yanking the reference in Vim mode does not trigger
navigation. The link label states honestly whether the target is pinned or current.

### Status vocabulary

| Status | Meaning | Rendered |
| --- | --- | --- |
| `linked` | Verified at the fetched tip of the run's project; URL pinned to that commit | `· [open ↗]` |
| `linked_other` | Verified as the unique hit in another project | `· [open in <project> ↗]` |
| `unverified` | URL built, remote unreachable at harvest | `· [current ↗]` |
| `missing` | Parsed, but absent at the fetched tip everywhere, or ambiguous | `· not found` |
| `local_only` | Valid ref with no hosted page (`file:`, `patch:`) | text |
| `text` | Not a recognized ref, an https URL kept as written, or a URL that failed policy | text |

### Phasing

| Phase | Ships | Repositories | Size |
| --- | --- | --- | --- |
| **1 (MVP)** | Resolver surface with fetch-verify and pin; harvest enrichment with fail-open; bob-cli link objects, policy, suffix render and round-trip; relink with backfill; decision record | sase, sase-bob, bob-cli | M (three small PRs) |
| **2** | Return-time warnings; prompt guidance; snapshot pairing; Host saw list; chip and card status with the card-rule amendment; vault-path wikilinks; GitHub shorthand | sase, sase-bob, bob-cli, bob-plugins (ledger tools) | M |
| **3 (optional)** | bob-sase open-local and recipe `documentLink`; gateway artifact route for `file:` snapshots | bob-plugins (bob-sase), sase, sase-core | M–L |

### How to check it

1. Open a dispatch note whose evidence includes a `research:` ref on a desktop that does
   **not** register that project. The link opens the report on GitHub.
2. Disable community plugins. The same evidence is still clickable.
3. Move a cited report to a new path in its sidecar. The stored pinned link still opens
   the delivered version. `sase bob evidence relink --agent <stem> --dry-run` reports
   what would change.
4. Cite another project's report from a fixture run. The note shows
   `open in <project> ↗`. Cite a path that exists nowhere, and it shows `· not found`
   with the run still in Review.
5. Make the local sidecar clone stale, then harvest. The item is still `linked`, which
   proves verification uses the fetched remote.
6. Run `bob agents show -a <stem> -f json`. `evidence_items` match today's strings and
   `evidence_links[]` carries the status. Read a new note with the previous bob-cli
   release: no damage, the same count, and items carry the suffix as plain text.
7. Feed a link object with a non-allowlisted host or an `http:` URL. It is stored as
   text.

Add synthetic fixtures for each status, and keep the Agent Card inertness tests green.

### Risks

- **Harvest latency.** Fetches are bounded, batched per sidecar and fail-open.
- **History rewrites.** A force-push to a sidecar can orphan a pin. Relink repairs it, and
  sidecars are append-mostly.
- **Pinned pages show the delivered version.** Later fixes are one branch-switch away on
  GitHub. For evidence, the delivered version is the right default.
- **Private repositories.** Links need a signed-in browser. The note already names the
  project, and nothing new leaks.
- **Version skew.** Machines with an older bob-cli see the suffix as part of the item
  text until they update. The parser does not break.

### Open questions, with recommended defaults

1. **Pinned or `HEAD` links?** Default: pinned when verified, `current` when not (R5).
2. **Suffix or label link?** Default: suffix, as explained above.
3. **Should only-missing evidence downgrade Review to "no evidence"?** Default: no.
   Annotate, never change state.
4. **Which link hosts are allowed?** Default: `github.com` only, configurable.
5. **Should the Agent Card list evidence in v1?** Default: no, in phase 2 with the
   amended trust rule.
6. **Backfill existing notes?** Default: yes. Run one relink pass with `--dry-run`
   first.
7. **Cross-project fallback?** Default: on, but only for a unique hit among hosted stores.
8. **Linkify the reviewer's own refs in notes and recipes?** Default: out of scope here.
   File it as a separate bob-sase task (`documentLink`).
9. **Publication follow-up.** Once v1 ships, this report explains current behavior.
   Follow the public research linking rules then: add an index entry and contextual
   links from the bob-cli and sase-bob docs.

### Recommendation in one paragraph

Resolve evidence on the dispatch host at harvest, not in Obsidian. Expose SASE's existing
hosted-link resolver as a read-only batch command that takes the run's project. Verify
each document against a freshly fetched remote tip, and pin the link to that commit. Fall
back to another project only on a unique hit. Have sase-bob pass the resolved link and
status to bob-cli, failing open to today's text. Have bob-cli append a renderer-owned,
policy-checked Markdown link after the agent's unchanged, inert text. The links then work
in both views, with plugins off and on every synced machine. They survive report moves,
and a relink command repairs or backfills them. Keep agent submission unrestricted, and
add warnings and guidance in phase 2. Leave bob-sase for optional desktop extras.

## Related studies

- [cdx study: opening agent evidence from Obsidian](agent_evidence_link_resolution__cdx.md):
  the render-time design and its security and test matrix.
- [cld study: clickable agent evidence](agent_evidence_link_resolution__cld.md): the
  harvest-time design, the options table and the status vocabulary.

[All topics](../public_repositories.md)
