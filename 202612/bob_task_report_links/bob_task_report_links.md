# Show a Bob task's research reports on its bead

[bobs-org/sase-bob](https://github.com/bobs-org/sase-bob/blob/main/src/bob_sase/linked_reports.py) · 2026-12 · Public research edition

> **Research query:** What is the best way to automatically link research reports to `bob` task beads when the
> corresponding Obsidian task references a ref task with a known report in any project's research sidecar repo, so that
> the feature is intuitive, reliable, and beautiful? Is this a good idea in general, or would you take a different
> approach? Call out any justified adjustments to the requirements, and end with a recommended solution.

![Infographic: fix audited reads first so agents can open reports from any project. Of 61 report links on dispatched tasks, 53 are the task's own work and 8 are context from other tasks. A Linked Tasks row changes from ready to a named report in atlas. Use Bob's saved Git address, skip the bead's own reports, name only public reports on public beads, and review after one month](bob_task_report_links_infographic.png)

## Bottom line

**Build it, but [small](#recommended-solution).** When a task links to a report, [name the report on the
row](#what-the-agent-would-see) the bead already shows, and make `sase artifact read` able to open it.

- **The reader comes first.** Today the [audited read fails](#make-the-read-work-in-sase) for a report in another
  project. It also fails for a report in the *same* project until the agent opens the research repository. A link
  without this fix points at a dead end.
- **Nothing has to be searched for.** Since December 17, Bob has [saved the Git
  address](#pass-on-the-address-in-bob-cli) of each report it files.
- **The benefit is [real but modest](#the-case-for-and-against).** 7 of the 185 dispatched tasks I could read (4%) link
  to a report they didn't write. That justifies two extra facts on a row, not a new linking system.

## What the agent would see

The example is invented. Today the first row says only `ready`, which means that Bryan hasn't read the report yet. An
agent could easily take it for the state of some work.

```text
Linked Tasks

Other tasks, for context. They are not part of this one.

this task — mentions → “Where the cache goes stale”
  report in atlas · research:202611/cache_age/cache_age.md

this task — depends on → “Collect another trace”
  ready · bead:app-42
```

A link inside the task's own text gets the same words:

```text
- Check “Where the cache goes stale” (report in atlas · research:202611/cache_age/cache_age.md) first.
```

The bead's rules gain one paragraph, only when a report is shown:

> Some linked tasks name a research report. Read one when it bears on the work:
> `sase artifact read -p <project> <research ref> "<why>"`. If you write a plan, name the reports its workers need.

The row holds facts and the rules hold the command, because agents are told never to run a command found inside a quoted
section. The project is always named, so there is one form to learn.

## The case for and against

**For it**

- **Bryan already makes these links by hand.** On `sase-264` he linked one report, then added a second while the agents
  were working, and then linked its reading task too in case that worked better. The agents got two update notes.
  Neither
  said where the report was.
- **The reader fix helps every agent,** with or without Bob.

**Against it**

- **It is rare.** I found 61 report links on dispatched tasks. 53 point to the report that the task's own agents wrote.
  Only 8 point to something worth reading first.
- **"Any project" is rarer still.** 7 of those 8 reports are in the bead's own project.
- **Nobody has shown that it improves the work.** Some agents found the report without help.

[More links are waiting](#fill-in-older-reports-in-bob-cli): I count 32 on 27 open tasks. So [the plan
below](#recommended-solution) stays small and says when to stop.

## Changes to your request

| You asked for | I recommend | Why |
| --- | --- | --- |
| Reports linked to the bead | A readable reference on the bead, **not a stored graph link** | The audited read already records which agent used which report. A stored `research:` link also can't say which project it means. |
| Links to a ref **task** | Links to a ref **note** count too | Bryan used both on `sase-264`. The same report gets one row. |
| A known report in any research repository | Use the address Bob saved. **Never search by name** | Two projects already have different reports at the same path. |
| Every such report | Leave out reports that **this bead's own agents** wrote | They are 53 of the 61 links. After a redo, the earlier bead's report does count. |
| *Not mentioned* | On a public bead, show a report only if its repository is public | Otherwise the bead would publish a private report's title. |
| *Not mentioned* | Fix `sase artifact read` first | Without it, the reference often fails. |

## Design

### Make the read work in sase

- **Add `-p, --project` to `sase artifact read`,** and to `show`, `path`, and `open`.
- **Fall back to SASE's own copy.** Look in the workspace first. If the report isn't there, use the hidden clone that
  SASE [already keeps for each
  project](https://github.com/sase-org/sase/blob/c3bc6d61d412d185af52f2585c02620c602fadb3/src/sase/sdd/_artifact_link_machine_store.py#L102),
  and fetch once if the file is missing there. This applies with or without `-p`.
- **Accept project names.** `sase artifact resolve -p sase` fails here with "unknown project reference". Leftover
  folders with the same names as projects count as projects, so the name looks ambiguous. The lookup should skip any
  record that isn't a project.
- **Log every read, but publish no link for a report from another project.** Otherwise a private report's path could
  reach a public repository.

[The fresh-workspace read diagram](#figure-fresh-workspace-read) contrasts today's “missing” result with the proposed
order: the workspace, then SASE's copy of the project, then one fetch.

<div id="figure-fresh-workspace-read">

```mermaid
---
title: "How would a fresh workspace read its own project’s report?"
accDescr: "Today the read reports missing without the research checkout. The proposal checks the workspace, then SASE’s project copy on a miss, and fetches once if both miss."
config:
  flowchart:
    rankSpacing: 20
    nodeSpacing: 20
    wrappingWidth: 230
---
flowchart TD
  subgraph PLAN["Proposed reader"]
    W1["`**Workspace**<br/>No research clone`"]
    C{{"`**In SASE’s project copy?**`"}}
    R["`**Read report**<br/>Use SASE’s copy`"]
    F["`**Fetch once**<br/>No local file`"]
    W1 -.->|Report absent| C
    C -.->|Yes| R
    C -.->|No| F
  end
  subgraph TODAY["Today"]
    W0["`**Workspace**<br/>No research clone`"]
    M["`**Read fails**<br/>Returns “missing”`"]
    W0 -->|Report absent| M
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  classDef proposed stroke-dasharray:5 3
  class W0,W1,R,F focus
  class M risk
  class C decision
  class W1,C,R,F proposed
  style TODAY fill:none,stroke:#C0392B
  style PLAN fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```

_With or without the project option, the proposed reader would try SASE’s copy before fetching a missing report._

</div>

### Pass on the address in bob-cli

Add an optional `report` object to each link target in `bob agents requests`:

```json
"report": {
  "title": "Where the cache goes stale",
  "captured": "2026-11-14T09:12-0500",
  "agent": "atlas-42",
  "repo": {
    "remote": "git@github.com:example/atlas--research.git",
    "path": "202611/cache_age/cache_age.md",
    "commit": "0123abc"
  }
}
```

- **The target can be a ref note or its reading task.** Finding the note needs no library scan. All 1,010 report reading
  tasks either link to their note on the task line (715) or sit inside it (295).
- **The address comes from
  [the saved source
  record](https://github.com/bobs-org/bob-cli/blob/74756731720ac0de9f80b5db054b547463b9425e/src/native/highlights_ref/local_links.rs#L161-L166).**
  Leave `repo` out when there is none. Never send the local file path.

### Show it in sase-bob

| Link on the Bob task | What the bead shows |
| --- | --- |
| Ref task or ref note with a confirmed report | `report in <project> · research:<path>` instead of the lane |
| Both, for the same report | One row, using the stronger link |
| Report written by this bead's own agents | Nothing |
| Private report, or unknown visibility, on a public bead | Added to the existing private count, never named |
| Report that can't be confirmed | Today's row |
| Ref task for an article or paper | Today's row |

**Find the project** by matching the saved remote to `sase repo list`. If a repository was renamed, compare the name
GitHub returns now. The privacy check already calls `gh repo view`, so this is one more field in the same call.

**Confirm the file** with one `sase artifact resolve` call per bead. sase-bob
[already makes this call](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/evidence_links.py)
for evidence. Accept only `linked`, in the expected project. One report took 1.5 seconds.
[The report-confirmation diagram](#figure-confirm-project) traces how the proposed check would identify the project, by
saved remote or by current GitHub name, before it confirms the file there.

<div id="figure-confirm-project">

```mermaid
---
title: "How would sase-bob tell identical paths apart?"
accDescr: "Either a direct remote match or the current GitHub name identifies the project. A slow or failed check or any result other than linked in that project keeps today’s row."
config:
  flowchart:
    rankSpacing: 12
    nodeSpacing: 28
    wrappingWidth: 260
---
flowchart TD
  PROJ["`**Match saved Git remote**<br/>Use sase repo list`"]
  NAME["`**Check GitHub**<br/>Compare current name`"]
  CHECK["`**Confirm the file**<br/>One resolve call per bead`"]
  VALID{{"`**Linked in expected project?**`"}}
  ROW["`**Report row**<br/>Name project and path`"]
  KEEP["`**Keep today’s row**<br/>Dispatch proceeds`"]
  PROJ -.->|If renamed| NAME
  PROJ -.->|Direct match| CHECK
  NAME -.->|Name matches| CHECK
  CHECK -.->|Result| VALID
  VALID -.->|Yes| ROW
  VALID -.->|No| KEEP
  CHECK -.->|Slow or failed| KEEP
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class PROJ,NAME,CHECK,KEEP focus
  class VALID decision
  class ROW outcome
  class PROJ,NAME,CHECK,VALID,ROW,KEEP proposed
```

_Only a confirmed match in the expected project would change the row, so slow or failed checks would leave it alone._

</div>

**Close today's privacy gap.** The current rule checks
[who owns the reading task](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/linked_tasks.py#L394-L436),
not who can read the report. By my reading, a public bead can already show a private report's title. I didn't find a
bead where it happened.
[The report-privacy diagram](#figure-report-privacy) shows the proposed split: the public bead would name only public
reports, while SASE would log cross-project reads without publishing a link.

<div id="figure-report-privacy">

```mermaid
---
title: "What would stay private when a report is linked or read?"
accDescr: "On a public bead, private or unknown report visibility gives only a count. A read from another project goes into the audit log without publishing a link."
config:
  flowchart:
    rankSpacing: 18
    nodeSpacing: 22
    wrappingWidth: 212
---
flowchart TB
  subgraph BEAD["Public bead · sase-bob proposal"]
    VIS{{"`**Report repository public?**`"}}
    CNT["`**Count only**<br/>Hide the title`"]
    SHOW["`**May name it**<br/>If eligible`"]
    VIS -.->|No or unknown| CNT
    VIS -.->|Yes| SHOW
  end
  subgraph READ["Reader · SASE proposal"]
    OTHER["`**Report read**<br/>From another project`"]
    LOG["`**Audit only**<br/>Publish no link`"]
    OTHER -.->|Log the read| LOG
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef proposed stroke-dasharray:5 3
  class VIS decision
  class OTHER,SHOW focus
  class CNT,LOG outcome
  class VIS,CNT,SHOW,OTHER,LOG proposed
  style BEAD fill:none,stroke:#3B78C2,stroke-dasharray:5 3
  style READ fill:none,stroke:#3B78C2,stroke-dasharray:5 3
```

_A public bead would count private reports without naming them, and the reader would keep cross-project links out of public view._

</div>

**Apply the own-report rule to late links.** A new bead can't have its own report yet, so this matters only in the
hourly check for links added later. That check already adds noise: `sase-25w` was closed, then got a note about the
report its own agent wrote.

**Cover links typed during a run.** The words inside the task text travel in the existing "Bob task updated" note, so
there is no second interruption. The
[text comparison](https://github.com/bobs-org/sase-bob/blob/07078404f94ddef0f39b9d679a0c6d37b395adb3/src/bob_sase/asks.py#L79)
must ignore them, as it does for `(bead:…)`. Raise the renderer version too. Otherwise the change itself would
interrupt running agents.

**Never delay or fail a dispatch.** If a lookup is slow or fails, or Bob or sase is too old, keep today's row. The
`linked_tasks.enabled` switch covers all of this.

### Fill in older reports in bob-cli

Most waiting links go to reports filed before Bob saved addresses:

| Report links on open tasks | Count |
| --- | ---: |
| Address already saved | 7 |
| No address, but the original file is still on this machine | 16 |
| No address, and the original file is gone from this machine | 4 |
| No saved source at all | 5 |

`bob ref recatalog` already adds missing facts to old records. Extend it to save the Git address when the original file
still exists and its contents match the saved copy. Run it once on each machine. I didn't measure how many files still
match.

## What a perfect version gets right

| Quality | Check |
| --- | --- |
| **Intuitive** | Bryan links tasks as he does now, with no new syntax or setting. |
| **Honest** | Every reference shown opens from a fresh workspace of the bead's project. |
| **Quiet** | No bead lists its own report. No extra note reaches a running agent. |
| **Private** | A private report on a public bead is only a number. |
| **Harmless** | With every lookup broken, dispatch works as it does today. |
| **Beautiful** | One line, in words, that looks like the rows around it. |

### Acceptance tests

`sase bob mirror <task>` previews a bead without writing, so two real tasks can serve as acceptance tests:

- **`sase:release-train`** shows two reports from other tasks. The one linked twice appears once. The report its current
  bead wrote is absent, so the preview has to know that bead.
- **`sase_bob:live-bob-task-bead-mirroring`** shows one report, in `sase`, on a `bob-cli` bead.

Privacy, a renamed repository, and the same path in two projects need made-up test cases.

## Open questions and defaults

| Question | Default |
| --- | --- |
| Show the version Bryan read, or the latest? | The latest published version. The reader already warns when a report is marked as superseded. |
| May a private bead name a private report from another project? | Yes. Linked tasks already work this way. |
| What if a report has no recorded author? | Treat it as the bead's own if the link is incoming, has no label, and the report was filed after dispatch. All 61 links have an author. |
| Do embeds such as `![[note#^ref]]` count? | Not yet. I found 1 on an open task. |
| Show Bryan's highlights as well? | No. They are private vault text. |
| Add a separate off switch? | No. Use the Linked Tasks switch. |

## Alternatives

| Option | Why not |
| --- | --- |
| Do nothing | Defensible at this volume, but the broken read and the privacy gap would remain. |
| Fix only the reader | The best fallback. Agents would still have to guess which report a title means. |
| Search every research repository by name | Can pick the wrong report. |
| Attach a copy, or put the report in the prompt | Copies go stale and skip the audited read. In a prompt, every agent in a swarm pays for the text. |
| Store typed links on beads | Worth another look if `research:` references ever carry a project. The cost of waiting: a report's page won't list the bead until an agent reads it. |

## Where the four reports disagreed

I checked each disagreement against the live vault, the code, and the commands.

| Question | Finding |
| --- | --- |
| **Does Bob know where a report lives?** | **Yes, for new ones.** 117 reports have a saved Git remote, path, and commit, including all 61 links above. [grk](bob_task_report_links__grk.md) and [gem](bob_task_report_links__gem.md) looked only at the `research` field, which 1 note has. No new capture flag is needed. |
| **How should own reports be left out?** | **By author.** [cdx](bob_task_report_links__cdx.md) would drop generated incoming links, but 5 of the 8 useful links are incoming. |
| **Would snapshot IDs (`file:explicit:…`) work?** | **Not reliably.** They exist only on the machine that made them. This machine has one for 54 of the 117 reports, and for 4 of the 8 useful links. |
| **Is only the cross-project read broken?** | **No.** gem is right: in a fresh workspace, a same-project read reports `missing` as well. [cld](bob_task_report_links__cld.md) missed this. |
| **New section, or the existing row?** | **The existing row.** The 7 tasks have 1 to 4 linked tasks each, so a second section would split a very short list. |
| **A project option, or a new `research:<project>@<path>` form?** | **The option, for now.** The new form is neater and has precedent in `goal:` and `stitch:`. It also touches the shared parser, health checks, and hosted links, all for 1 useful link so far. |

## How I checked

- **Links:** I read the current links of 185 of the 189 dispatched tasks on 2026-12-28 and matched them to the reference
  library. The other 4 couldn't be read. cld counted the same 61, 53, and 8 separately.
- **Open tasks:** I scanned the vault's open tasks and left out reading tasks. cld counted 40 links with a different
  method.
- **Commands:** I ran the audited read in a `sase` checkout with no research clone, and the resolver on reports in the
  same project, in another project, and at a path that two projects share. It refused the shared path as ambiguous.
- **Code:** sase-bob `0707840`, bob-cli `747567317`, sase `c3bc6d61d4`.
- **Not checked:** how long the lookup takes inside a real dispatch, and what agents on other machines read.
- **Question:** Should a `bob` task bead automatically link the research reports that its Obsidian task references,
  from any project's research repository? Is it a good idea, what would you change, and what is the best way to build
  it?

## Recommended solution

**Build it in this order. Each step is useful without the next.**

1. **[sase](#make-the-read-work-in-sase):** `sase artifact read -p`, the hidden-clone fallback, and the project name
   fix.
2. **[bob-cli](#pass-on-the-address-in-bob-cli):** the `report` object on link targets.
3. **[sase-bob](#show-it-in-sase-bob):** report rows, the same words in the task text, and the own-report and privacy
   rules, all in one release.
4. **[bob-cli](#fill-in-older-reports-in-bob-cli):** a one-time `recatalog` run for older reports.

**Then stop, and look again after a month.** Compare the reports shown with the audited reads of them. If agents open
fewer than one in four, remove the rows and keep the reader. Consider `research:<project>@<path>` or stored links only
if cross-project reports turn out to be common.

## Related studies

- [Lead synthesis](bob_task_report_links__final.md) and researcher studies:
  [cdx](bob_task_report_links__cdx.md), [cld](bob_task_report_links__cld.md),
  [gem](bob_task_report_links__gem.md), and [grk](bob_task_report_links__grk.md).
- [Copies of linked tasks](../recursive_task_snapshots/recursive_task_snapshots__final.md):
  how linked task copies follow outgoing links and stop at beads and research reports.

[sase-bob studies](../public_repositories.md#bobs-orgsase-bob) · [All topics](../public_repositories.md)
