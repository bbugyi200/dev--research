# Clickable Agent Evidence in Obsidian: Resolve on the Host, Store Real Links, Let Plugins Decorate

Research for the Bob task *"Add support to bob-sase plugin for auto-rendering links to
sidecar repos"* · 2026-12 · researcher `cld` (one of two independent researchers in a
swarm)

## Bottom line

- **Yes, do it.** Evidence is what Bryan reads when deciding to Accept, Request changes,
  or Drop a run. Right now 14 of the 19 evidence items in the vault are dead text. It is
  the highest-value link in the agent loop.
- **Don't build it as a render-time regex in the bob-sase plugin.** A SASE ref like
  `research:202612/x.md` is *project-relative*. Turning it into a URL needs the bead's
  project, the sidecar's remote, and SASE's ref grammar. None of these exist on the Mac
  or phone where Bryan reads the note. SASE already has the resolver
  (`HostedLinkResolver.artifact_url`). I probed it: it turns `research:`, `plan:`,
  `agent:`, and `stitch:` refs into working GitHub URLs without a local sidecar clone.
- **Recommended:** the sase-bob bridge resolves each evidence item on the SASE host, in
  the bead's project, when it harvests the return. It hands bob-cli a URL, kind, and
  status for each item. bob-cli writes an ordinary Markdown link into the agent note.
  That link then works in Live Preview, Reading view, mobile, plugins-off, and GitHub.
  Plugins (mainly **bob-ledger-tools**, which owns the Agent Card and chips) add
  status, icons, and an evidence list on top. bob-sase is left with optional
  desktop-only extras.
- **Keep agents free.** No new refusals. Add return-time *warnings* for refs that don't
  resolve, and nudge both prompt templates toward canonical refs. I do not overrule
  Bryan's "few restrictions" preference.
- **Robustness is the bigger win.** Each item should get a resolution status (linked /
  unverified / missing / local-only / text), and the chip and card should show
  unresolved counts. In the sample, one of three bare commit SHAs was in no local
  checkout I searched (the project, its linked repos, the vault, and the dotfiles).
  Nothing currently tells Bryan that.

## 1. What I examined

- **bob-cli:** `docs/agents.md` (agent-note species, managed region, the inert-text
  boundary, `bob agents update -E`), `src/native/agents/note.rs` (evidence model and
  rendering), and `src/native/gmail/body/inert.rs` (escaping rules).
- **sase-bob:** `returns.py` (the `bob-return` block), `prompt.py` (both return
  instructions), `harvest.py` (where the bridge writes returns and host facts), and
  `sase_api.py` (the bridge's only adapter to sase internals).
- **sase / sase-core:** the `sase bead return` parser, `validate_bead_return_ref` in the
  core wire, `docs/reference/artifact-references.md`, `sdd/hosted_links.py`,
  `sdd/hosted_artifact_links.py`, and the gateway route table.
- **bob-plugins:** `docs/bob-sase.md`, `docs/agent-chips.md` (Agent chips and the Agent
  Card), and the bob-ledger-tools Agent Card model.
- **Live data, read-only:** every agent note via `bob agents list/show` (31 notes, 7 with
  evidence, 19 items), a probe of SASE's hosted-link resolver with sample refs, and
  `git cat-file` lookups for the bare SHAs.
- **Decision records:** the bob-cli and sase rosters. No existing record governs
  evidence links. The nearest precedents are `cabinets-absorb-catalogs-at-render-time`
  (plugins decorate bob-owned bytes without rewriting them), `host-owned-completion`
  (trust host checks, not agent claims), and
  `triage-annotates-does-not-change-exit-codes` (annotate, don't change outcomes).

## 2. How evidence travels today

```mermaid
---
title: "Where should an evidence ref become a link?"
accTitle: "Evidence link flow, today and proposed"
accDescr: "An agent's evidence passes through the sase-bob bridge on the SASE host into bob-cli and the agent note. The proposal adds one resolve step on the host and an evidence list on the Agent Card."
config:
  flowchart:
    rankSpacing: 26
    nodeSpacing: 28
    wrappingWidth: 260
---
flowchart TB
  AG["`**Agent return**<br/>sase bead return or bob-return block`"]
  HARV["`**sase-bob bridge** (SASE host)<br/>knows the bead's project`"]
  RES["`**Hosted link resolver** (sase)<br/>ref to GitHub URL + status`"]
  UPD["`**bob agents update**<br/>bob-cli: inert text, checked URL`"]
  NOTE["`**Agent note** (vault)<br/>plain Markdown link`"]
  OBS["`**Obsidian note view**<br/>Mac, phone, no plugin needed`"]
  CARD["`**Agent Card** (bob-ledger-tools)<br/>evidence list with status`"]
  AG --> HARV
  HARV -->|"today: text only"| UPD
  HARV -.->|"proposed: resolve each item"| RES
  RES -.->|"proposed: url, kind, status"| UPD
  UPD -->|"writes"| NOTE
  NOTE ==>|"renders"| OBS
  NOTE -.->|"proposed: reads"| CARD
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  classDef proposed stroke-dasharray:5 3
  class AG,HARV,UPD muted
  class RES focus
  class RES proposed
  class NOTE,OBS outcome
  class CARD outcome
  class CARD proposed
```

*Figure 1. The SASE host is the only point that knows the project and the sidecar
remotes. It should resolve each item once. bob-cli then stores a plain link that every
device can render, and plugins only add presentation. Dashed boxes and edges are
proposed.*

Today:

1. An agent returns evidence in one of two ways:
   - **Dispatched (bead) runs** use `sase bead return -e REF`: 1–12 refs, each at most
     200 characters, no whitespace. The core check is shape-only and deliberately
     permissive.
   - **`#bob`-bound runs** end with a `bob-return` YAML block: up to 20 free-text items
     of at most 300 characters.

   The two prompts disagree on what evidence is. The bead prompt says "commit SHA,
   SASE ref, or https URL". The bob-return prompt says "commit SHAs, PR or stitch
   URLs, artifact refs, or file paths".
2. The sase-bob bridge runs on the SASE host. It harvests the return and calls
   `bob agents update -E` with the items as plain strings.
3. bob-cli passes every item through its **inert boundary**. Brackets, `#tags`, `::`,
   `<`, and similar characters are escaped, so an agent can never create a wikilink,
   tag, field, or marker. It then writes `- item` lines under `**Evidence (N)**` in the
   Bob-owned region.
4. Obsidian renders the note. A bare `https://` URL passes the inert boundary unchanged
   and gets autolinked by Obsidian, so URL evidence is clickable today. Everything else
   is plain text. In the screenshot, `research:202612/…pairing.md` is the plain text
   Bryan circled.
5. The bob-ledger-tools **Agent Card** shows only an *evidence count* under "Agent
   says". Its documented rule is "Nothing an agent wrote is ever a link or an action".
   `report_artifact` is rendered as "inert plain text, never a link".

## 3. What evidence actually looks like

All 19 evidence items across the 7 agent notes that have any, sorted by shape. Examples
are synthetic but keep the real shape.

| Shape | Example shape | Items | Clickable today | After Phase 1 |
| --- | --- | ---: | --- | --- |
| https URL (GitHub commit/blob) | `https://github.com/o/r/commit/<sha>` | 5 | yes (autolink) | yes |
| SASE document ref | `research:202612/x.md`, `plan:202612/y.md` | 5 | no | **yes** |
| Bare 40-hex commit SHA | `08978cd4…` | 3 | no | 2 yes, 1 **missing** |
| Indexed file ref | `file:explicit:<24-hex>` | 1 | no | local-only (labelled) |
| Free text: project + ref + note | `dev plan:202612/y.md (Follow-up epics)` | 2 | no | **yes** (span tokenizer) |
| Free text: GitHub shorthand + path | `org/repo@bf9585d src/pkg/prompt.py` | 2 | no | Phase 2 |
| Vault-relative note path | `ref/chat/some_note` | 1 | no | Phase 2 (wikilink) |

Only 26% (5/19) of items are clickable today. Phase 1 brings that to about 74%
(14/19), and Phase 2 to about 89% (17/19). The rest get an explicit status instead of
looking like links that silently go nowhere.

The bare-SHA row matters most for robustness:

- One SHA was in the note's project primary repo.
- One was in a *linked* repo (sase-bob, for a bob-cli note).
- One was in none of the local checkouts I searched (project, linked repos, vault,
  dotfiles).

So "bare SHA means the project primary" is wrong two times out of three in this small
sample.

## 4. Findings that shape the design

**F1. SASE document refs are project-relative.** `research:` resolves against the
*current project's* research sidecar. From the `dev` project, `sase artifact show -j`
on a sase-project report (the one in the screenshot) returns `"status": "missing"`.
Resolving the same ref in the right project would succeed. Any resolver must therefore
run with the **bead's project** as context. The agent note does record it
(`project:`), but the plugin would have to re-derive the sidecar configuration from it.

**F2. SASE already has the resolver.** `HostedLinkResolver.artifact_url(ref)` documents
itself as "one hosted-page URL for every artifact ref a Links table renders… so a row
renders the same bytes from any workspace or machine". Bead pages and the Referenced By
tables already use it. A read-only probe from one project returned:

| Ref | URL |
| --- | --- |
| `research:202612/<report>.md` | `https://github.com/<owner>/<project>--research/blob/HEAD/202612/<report>.md` |
| `plan:202612/<plan>.md` | `https://github.com/<owner>/<project>--plans/blob/main/202612/<plan>.md` |
| `agent:<name>` | `https://github.com/<owner>/<project>--agents/blob/main/agents/<global-name>/README.md` |
| `stitch:<sha>` | `https://github.com/<owner>/<project>/commit/<sha>` |
| `bead:<id>` | `None` here (no published bead page in that context) |
| `file:explicit:<id>` | `None` by design (no hosted page) |

Sidecar documents resolve from the *recorded sidecar remote*. No local clone is needed,
and the branch is pinned to `HEAD`, so the URL doesn't depend on any checkout's state.
`agent:` URLs need SASE's owner-qualified global agent name, which a plugin regex can't
reproduce. What's missing is a public, machine-readable surface for this resolver and a
`--project` parameter.

**F3. The inert boundary rules out "just write Markdown links from agent text".** Agent
text can never create link syntax, and that is correct. A link must therefore be
**renderer-owned**. bob-cli builds `[label](url)` itself, with the label escaped and the
URL coming from a trusted resolver and checked against a policy. The Gmail renderer
already uses this pattern for safe sender links. One pre-existing inconsistency is
worth noting: agent-supplied bare https URLs are *already* clickable in the note body
through Obsidian's autolinker. So in the note view, the card's "nothing an agent wrote
is ever a link" rule already doesn't hold. Host-resolved links add no new exposure.

**F4. bob-sase is not the owning plugin.** bob-sase is the sase-recipe-fence plugin
(LSP, completion, recipe cards). Agent chips, the Agent Card, the Agents Dash, and the
gateway client all live in **bob-ledger-tools**. bob-cli owns the note bytes and, by
its own docs, "knows nothing about the tool that launched the agent". bob-sase does own
the only Obsidian→`sase` subprocess channel (desktop `sase lsp` / `sase bob preview`),
which makes it the right home for optional *desktop-local* actions. It is the wrong
home for the core feature.

**F5. Most reading happens where SASE doesn't run.** The vault syncs by git across the
SASE host, a second Linux machine, and the Mac. Bryan's screenshot is from the Mac. The
phone has no subprocesses: bob-sase falls back to local highlighting, and the Agent
Card on mobile makes zero network requests by design. Custom `bob-*` plugin directories
are gitignored, so a plugin-side cache built on a desktop never reaches the phone. A
link is only robust on every device if its **URL is in the note's bytes**.

**F6. The host already knows more than the agent says.** The bridge's
`HostCompletionRecord` carries `commits` and `artifacts` tuples, but harvest writes
only their *counts* (`host_commits`, `host_artifacts`). The commits a run actually
made, and the agent's own published page with its transcript, are free, host-attested
evidence that is currently thrown away.

**F7. No gateway route serves artifacts.** The SASE gateway exposes notifications,
actions, agents, beads, and token-scoped attachments, but no artifact route. `file:`
refs (explicit snapshots in the host's artifact store) have no URL that works off-host
until one exists.

**F8. Two return channels, two vocabularies.** The bead and bob-return channels differ
in caps, whitespace rules, and prompt guidance. Free-text items like
`dev plan:… (Follow-up epics)` come only from the bob-return channel. Any resolver has
to linkify *spans inside free text*, not just whole-item refs.

## 5. Critique of the plan as written

**Is it a good idea?** Yes. Review is the bottleneck in the Bob↔SASE loop, and evidence
is the reviewer's index. Clickable evidence turns "copy the ref, open a terminal, run
`sase artifact open`" into a single tap, including on the phone. The cost is modest
because the hard part, ref→URL resolution, already exists in sase.

**Where the framing goes wrong:**

1. **Wrong layer.** "Auto-rendering" implies a render-time plugin that pattern-matches
   `research:` and builds a URL. That plugin would need a hand-maintained
   project→sidecar→remote table, which drifts as projects and sidecars change. It would
   reimplement SASE's ref grammar, which breaks sase's own boundary rule: if another
   frontend must match the behavior, it belongs in core. It also can't verify that a
   target exists, can't do bare SHAs or agent pages, and can't work in plugins-off,
   GitHub, or mobile views.
2. **Wrong plugin.** The surfaces Bryan looks at (the note region, chip, and card) belong
   to bob-cli and bob-ledger-tools, not bob-sase (F4).
3. **Too narrow.** "Links to sidecar repos" covers 5 of 19 items. Commits, agent pages,
   free text with refs, and vault paths matter just as much (§3).
4. **Robustness is missing from the requirement.** The sample already has a dangling
   SHA and a project-relative ref. A pretty link to a 404 is worse than honest text.
   Every item needs a status.

**What I'd keep from the original idea:** a plugin *does* have a role. It adds
presentation on top of bob-owned bytes, following the cabinet precedent: kind icons,
short labels, status marks, and an evidence list on the Agent Card. bob-sase can add
desktop-local "open in checkout" behavior later.

## 6. Options compared

| Option | Works on Mac / phone / plugins-off | Correct project and existence | Drift risk | Agent restrictions | Effort |
| --- | --- | --- | --- | --- | --- |
| **A. Plugin regex + static map** (bob-sase/ledger, render time) | Mac yes; phone only if the map is in the vault; plugins-off no | No: guesses project, can't verify, no SHAs or agent pages | High: hand-copied sidecar map | None | S |
| **B. Plugin asks desktop `sase` at render time** (cache in plugin data) | Desktop only; phone and plugins-off no | Yes on desktop | Low | None | M |
| **C. Host resolves at harvest, bob-cli stores Markdown links** *(recommended)* | **Yes, everywhere** (plain Markdown) | **Yes**: bead's project, sase's own resolver, status recorded | Low: one resolver, re-resolvable | None (warnings only) | M (3 repos, small each) |
| **D. `obsidian://bob-sase?ref=…` URIs**, resolved at click | Desktop yes; phone partial; plugins-off no | Desktop yes | Low | None | M |
| **E. Require agents to submit https URLs only** | Yes | Agent-computed, often wrong (SHAs, agent pages, unpushed files) | n/a | **High**: loses canonical refs | S |
| **F. Mirror reports into the vault** and wikilink them | Yes | Yes | Copies go stale | None | L (sync pipeline) |

C is the only option that works on every device *and* is correct by construction. A
and D are reasonable **later decorations** on top of C. E goes against Bryan's stated
preference and makes the data worse. Canonical refs are better identities than URLs:
greppable, re-resolvable, and auditable through `sase artifact`.

## 7. Requirement adjustments (explicitly called out)

> **A1. Re-home the feature.** SASE resolves (new read-only resolve surface). sase-bob
> enriches at harvest. bob-cli stores and renders links. bob-ledger-tools decorates
> (Agent Card list, chip status). bob-sase gets only optional desktop extras (Phase 3).
> The task title "bob-sase plugin" should change accordingly.
>
> **A2. Broaden "sidecar repos" to "every evidence item that has a hosted page".** That
> covers sidecar documents, plans, commits (bare SHA or `stitch:`), agent pages, and
> bead pages, plus Phase-2 GitHub shorthand and vault paths.
>
> **A3. Make resolution status a first-class requirement.** Each item is `linked`,
> `unverified`, `missing`, `local_only`, or `text`, and unresolved counts are visible
> without opening the note.
>
> **A4. Keep agent submission unrestricted.** I follow Bryan's preference. No refusals:
> `sase bead return` *warns* while the agent can still fix the ref, and both prompt
> templates prefer canonical refs. The only change I'd make is guidance, not
> enforcement: drop "file paths" from the bob-return template, because local paths
> never resolve on the Mac or phone.
>
> **A5. Add host-attested evidence as its own list.** The commits the host saw, the
> artifact refs it recorded, and the agent's published page. Keep it separate from the
> agent's claims, matching the card's existing Host-attested / Agent says split.
>
> **A6. Amend the Agent Card trust rule.** Change "Nothing an agent wrote is ever a
> link" to "**An agent never chooses a link target**: only host-resolved URLs on
> allowlisted hosts become links; agent text is only ever an inert label." This
> deserves a new bob-cli decision record.
>
> **A7. Non-goals for v1:** in-Obsidian previews of report content, links for `file:`
> refs (they need a gateway route), and linkifying refs Bryan types in his own notes
> (a separate bob-sase feature).

## 8. Other ways to make evidence links more robust and useful (requirement 1)

Ranked by value per unit of effort:

1. **Host resolution with per-item status** (the recommendation in §9). This covers
   most of the value.
2. **Host-attested evidence.** Harvest already holds the run's commits and artifacts
   (F6). Resolve them through the same path and render a separate **Host saw** list. A
   reviewer can then click through to the actual commits even when the agent forgot to
   cite them, and a cited SHA that isn't among the host's commits stands out.
3. **Return-time warnings, while the agent is still alive.** `sase bead return` runs the
   same resolver in the agent's project. It prints `research:… not found in the
   research sidecar` or `bare SHA abc123 not found in this project's repos; prefer
   stitch:<repo>@<sha>`, then records the return anyway. This catches typos and
   wrong-project refs at the one moment they're cheap to fix, without adding a
   restriction (compare `triage-annotates-does-not-change-exit-codes`).
4. **Status in the chip and card.** `✓ review · 3 · 1 unresolved` on the chip. On the
   Agent Card, an evidence list under "Agent says" with a kind mark, the canonical ref
   as label, a link only when host-resolved, and a status word. The card already reads
   the note body once per open for History, so this adds no new I/O and no network.
5. **Kind icons and short labels** as a render-time decoration of the managed region,
   leaving stored bytes untouched (cabinet precedent). Provider specs already carry a
   `ref.icon`.
6. **Vault paths become wikilinks.** When an item is a vault-relative path that bob-cli
   can verify exists, bob-cli emits a renderer-owned `[[path|label]]`. Backlinks and
   graph edges come free, and it works offline on mobile.
7. **GitHub shorthand.** `owner/repo@sha path` becomes a blob URL at that SHA, and
   `owner/repo path` becomes `blob/HEAD/path`. The resolver handles it, restricted to
   repos SASE knows about.
8. **Optional desktop extras in bob-sase (Phase 3).** Modifier-click opens the ref in
   the local checkout through `sase artifact open`, using the plugin's existing `sase`
   discovery. Also an LSP `textDocument/documentLink` provider so `@research:` refs
   inside sase recipe fences are clickable too. The current server advertises hover,
   definition, completion, code actions, and semantic tokens, but no documentLink.
9. **A gateway artifact route (Phase 3).** An authenticated `GET` for one artifact,
   fetched by the Agent Card on paired devices, so `file:explicit:` evidence can be
   viewed off-host.
10. **Commit-pinned permalinks (later, optional).** Store a second URL pinned to the
    sidecar commit for byte-exact review. I recommend against making this the default:
    SASE deliberately uses `HEAD` for sidecar documents, and `file:explicit` snapshots
    already provide immutability.

## 9. Recommended solution

### 9.1 Contract changes by repository

**sase: expose the resolver (read-only, machine-readable).**

- Add a batch command, named per sase's CLI rules (for example,
  `sase artifact resolve --project <name> --json -- <item>...`). For each input item it
  returns at most one primary link:

  ```json
  {"input": "dev plan:202612/y.md (Follow-up epics)",
   "link": {"span": [4, 25], "ref": "plan:202612/y.md", "kind": "plan",
            "project": "dev", "url": "https://github.com/…/202612/y.md",
            "status": "linked"}}
  ```

- Tokenize spans for the following, then resolve the first linkable span:
  - registered `<kind>:<arg>` and `@<kind>:<arg>` refs;
  - bare 7–40-hex commit tokens (searching the project's primary *and* linked repos
    through the same inventory `@stitch:<repo>@<sha>` uses);
  - https URLs (passed through as `kind: url`).
- Resolve through `HostedLinkResolver.artifact_url`.
- Add `hosted_url` to `sase artifact show -j`, for humans and debugging.
- Make `sase bead return` print warnings for `missing` items. It never refuses.

**sase-bob: enrich at harvest; never block on it.**

- Before each `bob agents update -E`, on both the dispatch harvest path and the
  bob-return post-step path, call the resolver with the request's project. Pass item
  objects instead of strings.
- On resolver failure or timeout, fall back to today's plain strings, so harvest is
  never held hostage by link resolution.
- Resolve `HostCompletionRecord.commits` and `.artifacts`, plus `agent:<name>`, into a
  host-evidence list sent through a new dispatch-only, writer-pinned option.
- Ship a one-shot backfill. Only 7 notes have evidence today, so this is cheap.

**bob-cli: accept links, keep agent text inert.**

- `-E` accepts `{"text", "url"?, "kind"?, "status"?}` objects alongside strings.
  Strings keep working (additive JSON).
- URL policy:
  - `https` only;
  - host in a configurable allowlist (default `github.com`);
  - no whitespace, a length cap, and `(` / `)` percent-encoded;
  - on any policy failure, store the item as text with status `text`. The update never
    fails because of a link.
- Render `- [<inert label>](<url>)`. Unresolved items render as `- <inert text>` plus a
  renderer-owned ` · not found` suffix only for `missing`. The parser must round-trip
  both forms.
- Add sparse frontmatter counts `evidence_linked` and `evidence_unresolved`, so chips
  read them from the metadata cache.
- Add a JSON `evidence_links[]` array next to the unchanged `evidence_items[]`.
- Record decision A6.
- Phase 2: verified vault paths become wikilinks.

**bob-ledger-tools: decorate.**

- Agent Card: an Evidence list (A6 rule) and a "Host saw" list in the Host-attested
  box.
- Chip: an unresolved suffix.
- Optional: icons and short labels in the note's managed region.

**bob-sase: Phase 3 only.** Desktop open-local, recipe-fence documentLink, and
(separately, if wanted) vault-wide ref linkification for Bryan's own notes.

### 9.2 What the stored note looks like

```markdown
**Evidence (4)**

- [research:202612/example_report.md](https://github.com/<owner>/<project>--research/blob/HEAD/202612/example_report.md)
- [08978cd447e8…](https://github.com/<owner>/<project>/commit/08978cd447e8…)
- file:explicit:0123456789abcdef01234567
- e786a8d86dc8… · not found
```

The agent's own text stays visible as the (inert) label, so a canonical ref can still
be copied, grepped, and re-resolved. The URL is the only new byte. It renders on every
device with every plugin off.

### 9.3 Status vocabulary

| Status | Meaning | Rendered |
| --- | --- | --- |
| `linked` | URL built and target verified in a local clone | link |
| `unverified` | URL built, but no local clone to check (for example, sidecar not cloned on the host) | link |
| `missing` | Ref parsed, clone present, target absent (typo, wrong project, unpushed SHA) | text + `not found` |
| `local_only` | Valid ref with no hosted page (`file:`, `patch:`) | text |
| `text` | No recognizable ref, or the URL failed policy | text |

Unresolved items never change the run's state. A `review` with a missing ref stays
`review`, and the status is an annotation. Whether a run with *only* missing evidence
should become `review_thin` is an open question for Bryan (§9.6).

### 9.4 Phasing

| Phase | Ships | Repositories | Rough size |
| --- | --- | --- | --- |
| **0 (optional stopgap)** | sase-bob appends the resolved URL to the item text: `research:… — https://…`. Bare URLs already pass the inert boundary and autolink, so this needs **no bob-cli change**. Ugly, but it works on every device on day one. | sase (resolver), sase-bob | S |
| **1 (MVP)** | Resolver surface; harvest enrichment; bob-cli link objects, policy, rendering, round-trip; backfill | sase, sase-bob, bob-cli | M (three small PRs) |
| **2** | Status in chip and card; Host saw list; return-time warnings; GitHub shorthand; vault-path wikilinks; decision record A6 | bob-ledger-tools, sase-bob, sase, bob-cli | M |
| **3 (optional)** | bob-sase desktop open-local; recipe documentLink; gateway artifact viewer for `file:` refs | bob-sase, sase-core, bob-ledger-tools | M–L |

If bob-cli's daily release train makes Phase 1 quick to land, skip Phase 0.

### 9.5 How Bryan checks it

1. On the phone, open an agent note whose evidence includes a `research:` ref and tap
   it. The GitHub page opens.
2. Disable community plugins on the Mac. The same evidence is still clickable.
3. Give a test run a typo'd ref. `sase bead return` prints a warning, the note shows
   `· not found`, and the chip reads `… · 1 unresolved`.
4. `bob agents show -a <stem> -f json` lists `evidence_links[]` with `kind` and
   `status`.
5. Call `bob agents update -E` with a URL object pointing at a non-allowlisted host. It
   is stored as inert text.

### 9.6 Risks and open questions

- **Short 404 window.** Sidecar links point at `HEAD`. A report that hasn't been pushed
  yet 404s briefly. Finalizers push in the same completion, so the window is small.
- **Moved reports.** Moved reports 404 unless a stub is left. The public research rules
  already require stubs, and keeping the canonical ref as the label means a backfill can
  re-resolve.
- **Cross-project citations** (an agent in project A cites B's sidecar) resolve as
  `missing` in v1. Phase 2 could honor a leading project token (`dev plan:…`, already
  seen in real data) or search other enabled projects and accept a unique hit.
- **Private repos** need a GitHub login on the viewing device. That's acceptable for
  Bryan's own vault.

**Open questions for Bryan:**

1. Latest (`HEAD`) links, as recommended, or commit-pinned links?
2. Should "only missing evidence" downgrade `review` to `review_thin`? I recommend no:
   annotate rather than change state.
3. Which hosts belong on the link allowlist beyond `github.com`?
4. Is linkifying refs in Bryan's *own* notes wanted? If so, it is a separate bob-sase
   feature (option B or D) and shouldn't block this one.

### Recommendation in one paragraph

Resolve evidence on the SASE host, not in Obsidian. Expose sase's existing
`HostedLinkResolver.artifact_url` through a read-only batch command that takes the
bead's project. Have the sase-bob bridge resolve every evidence item (and the commits
and agent page the host itself observed) at harvest time. Teach bob-cli to accept a
URL, kind, and status per item and to write renderer-owned Markdown links: inert
labels, https-only allowlisted URLs. The links then work on the Mac, the phone, with
plugins off, and on GitHub. Make a per-item status visible in the chip and Agent Card
(bob-ledger-tools), and warn agents at return time instead of restricting how they
submit evidence. Leave bob-sase with optional desktop-only extras.
