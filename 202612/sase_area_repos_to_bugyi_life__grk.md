# How should the sase area repos move to bugyi-life?

2026-12-29 · researcher grk · bead `dev-3b`

Personal setup research for the planner. Leave this report out of the public repository index.

> **Question:** What is the best way to move the sase area repos from `bbugyi200/` to `bugyi-life/`, and is doing that now a good idea?

## Verdict

The destination is a good idea. Doing the whole move this week, in one unattended pass, is not.

`bugyi-life` already exists, and `bugyi-life/life` already exists as an empty public repository. Write that repository's README now. Leave the seven area repos and their 36 live sidecars on `bbugyi200` until sase can change a GitHub owner without changing the project's identity. Then pilot `gtd`, then move the idle areas, and move `dev` and `fleet` last.

GitHub's part is small: 43 server-side transfers, no webhooks, deploy keys, Actions secrets, Pages sites, or open issues on the repositories I checked. sase's part is the work. The project key, the sidecar URLs, and the workspace directory are all derived from the owner. A transfer that ignores that either breaks `+<area>` launches on this machine or repeats an old accident where a stale checkout created a new repository at the old name and deleted GitHub's redirect.

## What the task is asking

The Bob task asks for three outcomes:

1. `+<area>` still launches a sase agent on every machine that already has that area.
2. Every area repository and every sidecar has moved.
3. `bugyi-life/life` has a strong README, modeled on the vault root note that `bob-cli-19o` wants to rename from `root` to `life`.

The same note asks for a correct result, little interruption to machines and agents, and little human intervention. Those three constraints pick the order below. They rule out a single unattended transfer while `dev` is busy.

## Scope I would actually move

"All sase area GitHub repos" means the seven Bob areas that already have a sase project under `bbugyi200`. It does not mean all 172 repositories on the user account, and it does not mean every sase project.

| Area | Visibility | Live sidecars | Move? |
| --- | --- | --- | --- |
| `body` | private | agents, beads, plans, research, attachments-private | Yes |
| `cash` | private | same five | Yes |
| `dev` | public | agents, beads, plans, research, attachments, attachments-private | Yes, last |
| `fleet` | private | same five as `body` | Yes, last |
| `gtd` | private | same five as `body` | Yes, first pilot |
| `job` | private | same five as `body` | Yes |
| `love` | private | same five as `body` | Yes |

That is **7 area repositories + 36 sidecars = 43 transfers**.

Leave these where they are:

- `dev--agents-prepurge` and `dev--research-prepurge`. They are private backup copies, two extra repositories, not live sidecars.
- `mind` and the smaller areas (`recur`, `abby`, `family`, `fun`, `kelly`, `vacation`, and the inbox areas). They have no GitHub repository.
- `nut`, `yogi-interview`, `roost`, `snipstop`, `actstat`, and `dotfiles`. They are tools or one-off projects. `nut` has no sidecars. `yogi-interview` has five sidecars and is a private sase project, and it is still not an area. Public tools stay under `bbugyi200`. `bob` and `sase` already live in `bobs-org` and `sase-org`.
- The stale `bbugyi200/bob-cli--*` repositories. They are evidence of a bad move, not candidates for this one.

`fleet` is a child area of `dev` in the vault and its own private repository. Include it. The acceptance test is the seven tags that already exist: `+body`, `+cash`, `+dev`, `+fleet`, `+gtd`, `+job`, `+love`.

## Where those projects live today

I listed projects on each machine on 2026-12-29.

| Machine | Area projects present | Active claims on those areas |
| --- | --- | --- |
| apollo (this machine) | all seven, plus `nut` and `yogi-interview` | `dev` 12, `fleet` 1, the other areas 0 |
| athena | all seven, plus `actstat`, `roost`, and `snipstop` | `dev` 7, the other areas 0 |
| Mac | `dev` and `fleet` only, plus `roost` | 0 |

A full move is 16 re-registrations if every existing checkout is retargeted: 7 on apollo, 7 on athena, and 2 on the Mac. The Mac has sase at `~/.local/bin/sase`. A non-login SSH command does not see it, so a fleet script has to use a login shell. The Mac was awake for this check.

`dev` currently has 19 claims across apollo and athena. This research swarm is one of the apollo claims. Transferring `dev` now interrupts live agents. That violates the task's own interruption rule.

## Critique of the plan as written

The direction is sound. These 43 repositories are life records mixed into an account of 172 repositories that also holds forks, coursework, and public tools. `bobs-org` and `sase-org` already separate those brands. `bugyi-life` is the matching home for the area tree, and the empty `life` repository is the right root. Both the user account and the organization are on the free plan, so the move buys structure rather than branch protection or rulesets. Private repositories on the free plan still cannot use rulesets: the rulesets API returned "Upgrade to GitHub Pro" for `gtd` and `fleet`.

The procedure implied by the task is the weak part.

- **"Create all the repos" is the wrong verb.** The organization was created on 2026-12-28. `bugyi-life/life` was created on 2026-12-29 and is still empty (`size` 0, commits API HTTP 409). The area repositories should be transferred, preserving history, issues, and git remotes that redirect. Creating fresh repositories and pushing mirrors would orphan beads, agent pages, and stars, and it would throw away GitHub's redirects.
- **"Every repo" is too easy to over-read.** A literal reading that includes `nut`, `roost`, `snipstop`, or `yogi-interview` puts public tools or a non-area project into a personal life organization. The earlier question `bob-cli-19s` already counted this and found no separate project-note repository under `bbugyi200` beyond the seven areas. I re-counted from the GitHub API and got the same 7 and 36.
- **One pass cannot be both correct and quiet this week.** `dev` is busy. apollo is also short of the workspace clone floor. During this session free space on `/` moved from about 40 MB under 20 GiB to about 1.1 GiB under 20 GiB (`20,313,620,480` free against a required `21,474,836,480`). `sase repo open` refused new clones for that reason. Any cutover that needs a fresh workspace clone on apollo fails until something else frees that space.
- **Minimal human intervention is right for the GitHub API and wrong for the identity cutover.** Transfers can be scripted. The decision to retarget a project while agents hold its workspaces should stay behind the pilot result. That is one gate, not one confirmation per repository.
- **The parent-project idea should not ride along.** The linked question (`bob.md` `^q-sase-areas`) wants sase to require a parent for every project, ending at `bugyi-life/life`. That is a real design, and a stable project id belongs in it. Shipping the README does not need it. Blocking the README on it delays the only part that is safe this week.

I would not start the 43 transfers until publication identity survives an owner change. Yesterday's answer to `bob-cli-19s` (`research:202612/bugyi_life_org_move.md`) said the same and stopped because `bugyi-life` was empty. The empty `life` repository is the new fact. It changes the README timing. It does not make the transfers safe.

## What actually breaks

GitHub will redirect `git clone`, `git fetch`, `git push`, and web links from `bbugyi200/<name>` to `bugyi-life/<name>`. Creating any repository or fork at the old name deletes those redirects permanently. GitHub may also retire a public `owner/name` after transfer when the repository had 100 or more clones, or 100 or more Actions uses, in the previous week, or if it has ever contained a Marketplace action. A retired name cannot be reused. I did not read clone traffic. `dev` and `dev--research` are the public ones where that matters. Private names are retired only if they contained a Marketplace action. These private area repos have no Pages site and no webhooks, so a private transfer does not lose branch protection they never had.

sase does not treat the redirect as the same project.

- The registered key is the directory `gh_<owner>__<repo>`, for example `gh_bbugyi200__gtd`. An unregistered checkout derives the same shape from `git remote get-url origin` (`src/sase/config/tools.py`, `_derived_project_key`). `+gtd` resolves by `PROJECT_NAME`, so the tag survives an owner change. `#gh:bbugyi200/gtd` resolves only when `WORKSPACE_DIR` is `~/projects/github/bbugyi200/gtd`.
- Published agent pages store that key. `read_owner_manifest` in `src/sase/agents_sync/v2_manifest_io.py` raises "owner manifest project identity does not match" when the stored `V2ProjectIdentity(key, name)` differs from the current project. Bead `bob-cli-16j` tracks this, status `ready`, size large, updated 2026-12-26. The `tailnet` to `fleet` rename already hit it. Re-registering each area as `gh_bugyi-life__<area>` hits it again. `sase bead doctor --fix-recovery-identity` repairs epic recovery only. It does not repair published pages.
- Sidecar URLs are derived from the primary's origin, not from the directory key (`src/sase/_linked_repo_identity.py`). After `git remote set-url` to `bugyi-life/dev`, sase looks for `bugyi-life/dev--agents` and the other sidecars. Those 36 repositories have to move in the same window as the primary. Leaving origin on `bbugyi200` after the transfer is how `bbugyi200/bob-cli--plans` and its siblings got recreated at the old name.
- Numbered workspaces live under `~/.local/state/sase/workspaces/<owner>/<repo>/` because `WorkspaceStore` derives that key from the origin URL (`src/sase/workspace_provider/store.py`). Changing origin points the next launch at a new empty pool. `sase workspace migrate` changes the root policy (adjacent versus the state directory). It is not an owner-change tool.
- Beads recovery on `gtd` already records `"project_id": "gh_bbugyi200__gtd"`. That stays consistent if the directory key stays. It needs `sase bead doctor --fix-recovery-identity` if the key is renamed.

So there is no quiet option that both moves the GitHub owner and leaves every sase path alone:

| Cutover | `+area` | Agent pages | Risk |
| --- | --- | --- | --- |
| Transfer only, remotes unchanged | Keeps working through GitHub redirects | Keeps working, because the key did not change | A later sidecar create at the old owner deletes the redirect. This already happened to `bob-cli`. |
| Transfer, `set-url`, keep the old directory key | Next launch uses a new workspace pool and must clone | Keeps working | apollo cannot clone until free space clears the 20 GiB floor. The key still says `bbugyi200`. |
| Transfer and re-register as `gh_bugyi-life__<area>` | Works after the new project is enabled with the same `PROJECT_NAME` | Breaks until `bob-cli-16j` is fixed | This is the honest end state, and it is the one the fleet rename already showed is unfinished. |

I want the third row, after the publication fix, with remotes updated in the same window so the first row's accident cannot happen.

```mermaid
---
title: "What should happen before an area repo changes owner?"
accTitle: "Order for the bugyi-life move"
accDescr: "Write the life README now. Transfer repositories only after project identity survives an owner change, then pilot gtd, then the idle areas, with dev and fleet last."
config:
  layout: dagre
  flowchart:
    rankSpacing: 28
    nodeSpacing: 24
    wrappingWidth: 240
---
flowchart TD
  README["`**Life README**<br/>Empty repo, write it now`"]
  ID["`**Stable project id**<br/>Owner change keeps the key`"]
  PILOT["`**Pilot gtd**<br/>Idle on every machine`"]
  Q{{"`**Launch and pages work?**`"}}
  STOP["`**Stop**<br/>Fix the cause`"]
  QUIET["`**body, cash, job, love**`"]
  BUSY["`**dev, then fleet**<br/>After claims drain`"]
  README --> ID
  ID --> PILOT
  PILOT --> Q
  Q -->|No| STOP
  STOP -->|check again| Q
  Q ==>|Yes| QUIET
  QUIET --> BUSY
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class README,ID,PILOT,QUIET,BUSY focus
  class Q decision
  class STOP risk
```

_Write the README now. Transfer only after an owner change keeps the project key, and prove that on idle `gtd` before touching the busy repositories._

The figure was checked with Mermaid CLI 12.0.0. Rendered size 538×684 px, fit 100%. The PNG was opened and the labels and the yes/no branch match this order.

## Adjustments to the requirements

These are deliberate changes to the Bob task. The planner should treat them as the requirements to implement.

1. **Kept, with a sharper check.** Success is: on each machine that already has the project, `sase run "+<area> <read-only probe>"` starts an agent, and the same tag still resolves after the cutover. Machines that do not have a project (`body` on the Mac, for example) stay that way. Do not add registrations just to make the fleet symmetric.
2. **Adjusted count.** Move the 7 primaries and 36 live sidecars listed above. Record the two `dev--*prepurge` repositories as intentionally left behind. Leave `nut`, `yogi-interview`, `roost`, `snipstop`, `actstat`, and `dotfiles` on `bbugyi200`.
3. **Kept, and pulled forward.** Write the `bugyi-life/life` README in its own change, before any transfer. The repository is empty, so this does not interrupt an agent.
4. **Added.** Before any private repository is transferred, set the organization's default repository permission to "No permission". It is `"read"` today. GitHub applies that default to transferred repositories. The only member today is `bbugyi200`, so nothing is exposed yet. The next member invited under "read" would be able to read `cash`, `love`, `job`, `fleet`, and the other private areas. Turn on the organization two-factor requirement in that same quiet step if the account already has two-factor authentication.
5. **Added.** Treat old names as reserved. Do not create, fork, or "seed" a repository at `bbugyi200/<old-name>` after the transfer. Update every origin on apollo, athena, and the Mac in the same window as the transfer, including primary checkouts and sidecar clones. A login shell is required on the Mac.
6. **Added.** Drain that project's claims on every machine before its transfer. `gtd`, `body`, `cash`, `job`, and `love` are idle now. `dev` and `fleet` are not. Run `sase bead doctor --fix-recovery-identity` after a key change. Confirm one new agent page publishes before starting the next area.
7. **Added gate.** Land the `bob-cli-16j` fix first, in the form of a project id that survives an owner change, rather than a one-off rewrite that has to be repeated for seven projects. The parent-project design can follow. It is not part of this bead.

I would drop "create all the repos" and "do the entire migration unattended this week" from the implementation plan. I would keep "little human intervention" for the scripted transfer itself.

## Recommended solution

### This week: the README and the organization default

Write `bugyi-life/life` and set the organization default permission to none. Transfer nothing.

The README should follow the shape of the `dev` repository README, aimed at the vault root. The root note's summary is "Every note's parent chain ends here — life in areas, time in periods, kinds in types." Its alias list includes `org`. `bob-cli-19o` is a separate in-progress plan to rename that file to `life` and make the filename configurable. The README should describe the vault note as the root of the note tree and this repository as the root of the area repositories, and it should still read well after that rename.

Include:

- One paragraph on what `bugyi-life/life` is: the parent repository of the life areas, not a place where area work is done.
- A diagram of vault note, sase project tag, and GitHub repository for the seven areas, with `bobs-org/bob-cli` and `sase-org/sase` shown as related projects that stay in their own organizations.
- A table of the seven areas using the vault summaries. Note that `fleet` is a child of `dev` in the vault and its own private repository. Note that `mind` has no repository.
- A short "elsewhere" section: public tools (`nut`, `roost`, `snipstop`, `dotfiles`) stay under `bbugyi200`; framework and vault tooling stay in `sase-org` and `bobs-org`.
- How a person starts work: `sase run "+dev …"` and the other area tags. Say that the tags keep their names through the move.
- A one-line status: the area repositories still live under `bbugyi200` until the identity fix lands. Update that line in the same change as the first real transfer.
- No host inventory, no logs, and no private paths. The repository is public.

Set the organization default member permission to none in the same quiet change. Do not invite anyone.

### Next: make owner changes cheap in sase

Fix `bob-cli-16j` by giving a project a durable id that does not contain the GitHub owner. An owner change should update remotes and the displayed `owner/repo` while `+area`, published pages, artifact links, bead recovery, and the workspace pool keep their ids. That is also the right foundation for "every project has a parent." A page-rewrite script that only understands `tailnet` to `fleet` will be paid for again on this move.

Until that fix exists, do not re-register the areas under `gh_bugyi-life__*`.

### Then: one idle pilot, then the rest

When the identity fix is in, and only then:

1. Pilot `gtd`. It is idle on apollo and athena, and it is absent on the Mac, so the fleet surface is two machines. Its agents sidecar is the smallest of the seven (about 1.3 MB). Transfer `gtd` and its five sidecars together. `set-url` on every existing clone. Do not fresh-clone on apollo while free space is under the 20 GiB floor; retarget the checkouts that already exist. Launch `+gtd` with a read-only probe on apollo and athena. Confirm a new agent page publishes. If it does not, stop.
2. Move `body`, `cash`, `job`, and `love` the same way. They were idle on both Linux machines at check time. Re-check claims first.
3. Move `dev` only after its claims on apollo and athena are zero, and move `fleet` after its apollo claim is zero. Check public-name retirement for `dev` and `dev--research` before transferring them, because a retired name makes the move one-way. Update the public README links and `sase/memory/public_research_links.md` in that same `dev` change. Redirects cover readers until those links change. `fleet` is private; its readers are already the owner.
4. On every machine, prove the acceptance check from requirement 1, and record the 43 new `bugyi-life/<name>` URLs plus the two prepurge repositories still on `bbugyi200`.

Rollback, while the old name is not retired and has not been reused, is a transfer back to `bbugyi200` plus restoring the old remote URLs. Do not delete the old checkouts until `+area` has succeeded on that machine.

### What I would not do

I would not transfer all 43 repositories this week to satisfy the calendar note. I would not build the parent-project requirement into this bead. I would not move public tool repositories into `bugyi-life`. I would not lower the workspace free-space floor to force a clone. I would not create placeholder repositories under `bbugyi200` to "hold" the old names.

## Life README and the vault rename

`bob-cli-19o` asks whether the vault root file should be renamed to `life`, with the name configurable, and it tells the implementer to refuse a plan if they disagree. That bead is in plan mode and is out of scope here. The GitHub repository can still be modeled on the note: the vault root is the parent of the areas, and `bugyi-life/life` is the parent of the area repositories. The README should talk about that relationship. It should not invent a sase parent pointer that the software does not have yet.

## What I checked, and what I did not

Checked:

- GitHub organization `bugyi-life` (created 2026-12-28, free plan, default permission `read`, two-factor requirement off, sole member `bbugyi200`, `members_can_create_repositories` true).
- `bugyi-life/life` (created 2026-12-29, public, size 0, no commits, description already set, admin permission for this account).
- All 172 `bbugyi200` repository names, with visibility and size, and the area and sidecar subset above.
- Hooks, deploy keys, Actions secrets, Pages, rulesets, and autolinks for `dev`, `dev--research`, `gtd`, and `fleet`. Counts were zero, except private rulesets, which the free plan refuses.
- Project lists and claim counts on apollo, athena, and the Mac.
- sase source for the project key, owner-manifest check, sidecar remote derivation, and workspace root. Bead states for `bob-cli-16j` (ready, large), `bob-cli-16t` (ready, medium), and `bob-cli-17k` (closed).
- The prior answer `research:202612/bugyi_life_org_move.md`, registered as `file:explicit:492dac304e875b5534ccca36`.
- GitHub's current transfer document, including redirect deletion and public-name retirement.

Did not do:

- Transfer or retarget any repository.
- Read clone or Actions traffic, so I cannot say whether `dev` or `dev--research` would be retired.
- Inventory GitHub Packages. These are area notes, and a package link is unlikely. The transfer document says packages sometimes detach.
- Read the GitHub provider plugin's create-repo implementation. Disk space refused a new clone of that repository. The sidecar identity code and the `bob-cli--*` leftovers are enough to treat "create at the old owner" as a real failure.
- Edit the vault. Area membership comes from `bob areas` and a Dataview read of the area notes' summaries.

## Sources

- GitHub, [Transferring a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository), read 2026-12-29.
- sase: `src/sase/config/tools.py`, `src/sase/agents_sync/v2_manifest_io.py`, `src/sase/agents_sync/v2_models.py`, `src/sase/_linked_repo_identity.py`, `src/sase/workspace_provider/store.py`, `src/sase/macro/_parsing_vcs_refs.py`.
- Beads `dev-3b`, `bob-cli-19o`, `bob-cli-19s`, `bob-cli-16j`, `bob-cli-16t`, `bob-cli-17k`.
- Prior count and recommendation: `research:202612/bugyi_life_org_move.md`.
- Vault areas from `bob areas` on 2026-12-29. The root summary is the `summary` property of `root.md`.
