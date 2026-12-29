# How to move the SASE area repos to `bugyi-life`

2026-12-29 · bead `dev-3w` (requirements inherited from `dev-3b`) · consolidated from four independent reports plus new
tests

> **Question:** What is the best way to move every SASE area repo and its sidecars from `bbugyi200` to `bugyi-life`? Is
> it a good idea, and should the requirements change?

## Verdict: build it now

- **Transfer the 43 repos on GitHub, and keep SASE's project keys** (`gh_bbugyi200__dev` and so on). A transfer does not
  force a key change, so the open rename bug `bob-cli-16j` does not block this.
- **Split the work in two.** The transfer needs no pause, because GitHub redirects the old names. Pointing local clones
  at the new owner does need a pause: one area at a time, while that area has no agents.
- **Changing `origin` alone is not safe.** SASE picks an area's workspace folder from the primary checkout's `origin`. In
  my test, changing it made every existing numbered workspace disappear from SASE. Moving that folder in the same step
  fixed it.
- **Pilot `gtd` first.** Nobody has yet run an agent against a repo that really moved, so the pilot decides whether the
  rest go ahead.
- **Treat `dev` as one-way.** GitHub can permanently retire the old names of busy public repos, and five of `dev`'s
  sidecars are busy enough.

## Is this a good idea?

Yes, as long as it stays cheap. The 43 repos are a quarter of the 172 on the personal account, mixed in with old forks
and coursework. An organization separates them, matches `bobs-org` and `sase-org`, and gives `life` a home.

It adds no GitHub features, since both accounts are on the free plan. That is why I would not pay for the expensive
version, which gives all seven projects new keys.

**Weak spots in the plan as written:**

1. **"Create all the repos" would do harm.** A repo created at the new name blocks the transfer. Copying instead of
   transferring loses the redirects.
2. **It doesn't mention local clones.** That is where all the risk is.
3. **It assumes `+<area>` works on every machine today.** The Mac has only `dev` and `fleet`.
4. **It would run from inside `dev`.** A `+dev` agent keeps `dev` busy, so it can't do `dev`'s own local switch.

## What moves

| Area      | Visibility | Sidecars | Registered on         |
| --------- | ---------- | -------: | --------------------- |
| `body`    | private    |        5 | both servers          |
| `cash`    | private    |        5 | both servers          |
| `dev`     | **public** |        6 | both servers, the Mac |
| `fleet`   | private    |        5 | both servers, the Mac |
| `gtd`     | private    |        5 | both servers          |
| `job`     | private    |        5 | both servers          |
| `love`    | private    |        5 | both servers          |
| **Total** | **7**      |   **36** | **16 registrations**  |

- **Nothing to rebuild on GitHub.** The seven area repos have no webhooks, deploy keys, Actions secrets, Pages sites or
  forks. None of the 43 repos has an open issue or pull request.
- **`job` uses `master`,** not `main`. Read each default branch instead of assuming it.
- **`bugyi-life/life` exists,** is public and empty, and is the organization's only repo. No names clash.
- **Local side:** about 380 clones name the old owner, including 74 numbered workspaces. One of those had commits or a
  stash that weren't on GitHub. These counts change by the hour.

## Where the reports disagreed

| Question                             | Positions                                                   | Finding                                                                                                              |
| ------------------------------------ | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Does a new owner force a new key?    | `gem`: yes, so fix SASE first. `cld`: no                    | **No.** SASE matched the moved repo to the existing registration and kept its key                                    |
| Should the key change anyway?        | `cdx`, `grk` and `gem`: yes, in time. `cld`: no             | **No.** A new key stops agent pages publishing and gets old artifact links rejected                                  |
| Is changing `origin` enough locally? | `cld`: yes. `grk`: no, the workspace folder must move too   | **`grk` is right.** `cld`'s test didn't cover workspace storage                                                      |
| Is an idle moment needed?            | `cld`: no. The others: yes                                  | **Yes, for the local switch only.** SASE refuses a push when a clone and its primary name different repos            |
| Move `dev`'s two private archives?   | `cdx` and `grk`: yes (45 repos). `cld` and `gem`: no (43)   | **No.** They are backups of deliberately purged history, not sidecars                                                |
| Make `life` private?                 | `grk`: yes. The others: keep it public with a careful README | **Keep it public,** and leave personal detail out                                                                    |

## What I tested

I used SASE's installed code in a throwaway home folder, with a made-up `gtd` project and no network.

**Ways to switch an area's local clones**

| Approach                                                          | Existing workspaces                              | Verdict    |
| ----------------------------------------------------------------- | ------------------------------------------------ | ---------- |
| Change `origin` only                                              | Not found; new ones start in a new folder        | Reject     |
| Change `origin` and link the new folder to the old one            | Found, but fail SASE's identity check            | Reject     |
| Pin the old folder name in the project's own config               | Found only when run from inside the checkout     | Reject     |
| **Change `origin`, move the folder, update its registry and markers** | **Found and valid, uncommitted work intact** | **Use it** |

The last approach also leaves a link at the old path, so older records that mention it still resolve.

**The new `projects:` setting**

SASE epic `sase-260.1` is about to list the server's projects in the shared dotfiles. That interacts with this move:

| `projects:` entry   | Local `origin` | Result                                        |
| ------------------- | -------------- | --------------------------------------------- |
| old owner           | old owner      | Works                                         |
| old owner           | new owner      | **Conflict: `+<area>` refuses to launch**     |
| new owner           | old owner      | **Conflict: `+<area>` refuses to launch**     |
| new owner           | new owner      | Works, and keeps the old key                  |
| new owner           | not registered | Creates a **second key** for the same area    |

I tested the matches; the launch refusal comes from reading the code. The simple answer is to keep the seven areas out of that list until the move is done.

**Checked live, read-only**

- Git over SSH follows a redirect after a real owner change: `bbugyi200/bob-cli` and `bobs-org/bob-cli` return the same
  commit. The cancelled run also found all five sidecars through an old name.
- Clones in the last seven days: `dev--beads` 4,210, `dev--agents` 1,208, `dev--plans` 824, `dev--research` 242,
  `dev--attachments` 148, `dev` 61. GitHub's threshold for retiring a public name is 100 in the week before a transfer.
- All three machines can read the private repos over SSH. The Mac's `gh` login failed in a remote session, which may only
  be a locked keychain.

## Changes to your requirements

| # | Original                             | Change                                                                                                                  |
| - | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| 1 | Create all the repos                 | **Transfer them instead.** `life` is the only new one, and it exists                                                    |
| 2 | Every repo and sidecar has moved     | **Defined as the 43 above.** Folder paths and SASE keys still say `bbugyi200`                                           |
| 3 | `+<area>` works on any machine       | **Kept in full, which adds work:** set up the five areas the Mac lacks. Check that agent pages publish, not just launch |
| 4 | `life` README modeled on the note    | **Same structure, not the same text.** The note has personal detail and the repo is public                              |
| 5 | (new)                                | **Set the organization's default permission to none** before any private repo arrives. It is "read" now                  |
| 6 | (new)                                | **Never create a repo at an old name.** That deletes the redirect for good                                              |

Out of scope: `nut`, `roost`, `snipstop`, `actstat`, `yogi-interview`, dotfiles, four stray `bbugyi200/bob-cli--*` repos,
and areas such as `mind` that have no repo.

## Plan

```mermaid
---
title: "When does each area move, and what must be idle?"
accTitle: "Rollout for moving seven area families to bugyi-life"
accDescr: "Prepare access and records first, then transfer and switch gtd as a pilot. If every check passes, transfer the other 37 repos on GitHub while agents keep running, then switch each area's local clones once that area is idle on that machine, and finally update links. If the pilot fails, stop with the other areas untouched."
config:
  layout: dagre
  flowchart:
    rankSpacing: 26
    nodeSpacing: 26
    wrappingWidth: 330
---
flowchart TD
  P["`**1. Prepare**<br/>access, records, Mac's five areas`"]
  G["`**2. Pilot gtd**<br/>transfer 6 repos, switch clones`"]
  Q{{"`**All pilot checks pass?**`"}}
  X["`**Stop**<br/>other areas stay put`"]
  T["`**3. Transfer the other 37**<br/>agents keep running on redirects`"]
  S["`**4. Switch local clones**<br/>one area at a time, when idle`"]
  M["`**5. Update links**<br/>docs, config, final checks`"]
  P --> G
  G --> Q
  Q -->|"No"| X
  Q ==>|"Yes"| T
  T --> S
  S --> M
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class P,G,T,S,M focus
  class Q decision
  class X risk
```

_Only the pilot and step 4 need an idle area. The other 37 transfers happen while agents keep working._

### 1. Prepare

- Set the organization's default repository permission to none. It needs the `admin:org` scope, which one server's
  existing `gh` login already has.
- Record each repo's ID, visibility, default branch and branch heads. The ID survives a transfer, so it is the proof.
- Register `body`, `cash`, `gtd`, `job` and `love` on the Mac under their **old** names, so every machine shares one key.
  If the Mac is asleep, do this later, still with the old names. If its `gh` login really is invalid, this needs you to
  sign in once.
- Keep the seven areas out of `projects:`. If `sase-260.1.7` has already added them, remove them before the pilot.
- Write the local switch as one script that does a dry run by default and is safe to run twice. Test it in a throwaway
  home folder.

### 2. Pilot `gtd`

Transfer its six repos with `POST /repos/bbugyi200/<name>/transfer` and `new_owner=bugyi-life`. The call returns before
the move finishes, so poll by ID. Before switching any clone, launch one `+gtd` agent to test the redirects. Then do the
local switch from step 4 on every machine that has `gtd`.

**Continue only if all of these hold:**

- [ ] Right after the transfer, all six repos have the same ID, visibility and branch heads under `bugyi-life`.
- [ ] A small `+gtd` agent launches, commits, pushes and finishes, both before and after the switch.
- [ ] Its agent page publishes, and `sase artifact link list --source store` shows no new errors.
- [ ] `sase project list` shows one `gtd` with its old key, and `sase workspace list` shows the old workspaces.
- [ ] Dry runs of `sase workspace cleanup` and SASE's disk cleanup leave the link at the old path alone.

### 3. Transfer the other 37

Go in this order: `body`, `cash`, `job`, `love`, `fleet`, `dev`. Move each area's repos together, one request at a time,
and check IDs before the next area. Change nothing locally. Publish the `life` README once `bugyi-life/dev` resolves.

### 4. Switch local clones

For one area on one machine:

1. Hold new launches with `sase agent hold create --future --pending`, run from that area's checkout. Wait for running
   agents and publishing to finish.
2. Back up the Git configs, `.sase/sdd-store.json`, and the workspace registry and markers.
3. Update every clone whose URL exactly matches an old name: the primary, numbered workspaces, their sidecars, and the
   hidden clones under `~/.sase/projects`. Include separate push URLs.
4. Update `sdd-store.json` through SASE's own read and write functions.
5. Move the workspace folder to the new owner's name, update its registry and markers, and leave a link at the old path.
6. Restart the SASE scheduler, which remembers old remotes. Check one agent, then release the hold.

**Watch for these:**

- **Leave primary checkouts where they are.** Scheduled jobs and `alertctl` depend on the current paths.
- **Leave other projects' external checkouts alone.** SASE derives their expected remote from the name they were opened
  with, so changing it blocks their pushes.
- **The Mac keeps workspaces under `~/Library/Application Support`.** The path has a space, and a Linux-only search
  misses it.
- **Do `dev` last, from a `+sase` or `+bob-cli` agent.** Until then it keeps working through redirects.

### 5. Update links

- Add `bugyi-life` to `github_orgs`, then add the seven areas to `projects:` under the new owner.
- Update `alertctl`'s clone link, the sidecar descriptions, the `dev` README, the research links in public repos, and the
  `public_research_links.md` memory note.
- Vault links redirect, so they can wait for you.

## If something goes wrong

| Problem                              | Response                                                                                        |
| ------------------------------------ | ----------------------------------------------------------------------------------------------- |
| Pilot fails before the switch        | Transfer the six repos back. They are private, so their old names should still be available     |
| Pilot fails after the switch         | Restore the backups. The old URLs still redirect, so the transfer itself can stay               |
| A transfer reply is lost             | Look the repo up by ID before sending anything again                                            |
| A `dev` transfer causes trouble      | Fix forward. Its busy sidecars may not be able to return to their old names                     |
| A repo appears at an old name        | Stop. Find the clone or job that made it before going on                                        |

## Open questions, with defaults

| Question                                             | Default                                                                                               |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Move the two private `dev` archives?                 | No. Leave them private where they are                                                                 |
| Should the `life` README name the private areas?     | Yes, with a neutral line each and no links. Their names already appear in public reports              |
| Make `life` a SASE project?                          | No. That belongs to your separate parent-project idea                                                 |
| Fix SASE so `gh:bugyi-life/<area>` finds the project? | Yes, as its own task. Until then that form creates a duplicate project, so launch with `+<area>`      |
| Wait for `bob-cli-16j` or `fleet-4p`?                | No. Both matter only when a key changes                                                               |
| Allow the memory-note edit in step 5?                | Yes. Ask for it in the plan, because memory edits need approval                                       |
| What if `dev` never goes idle?                       | Close the task once it has transferred and the other six are switched. Track `dev`'s switch separately |

## Done means

- All 43 recorded IDs are owned by `bugyi-life`, with the same visibility and branches: 37 private, 6 public.
- All 21 area and machine pairs launch a small agent that finishes, and its page publishes.
- No in-scope clone names the old owner, apart from any switch listed as outstanding.
- Nothing new exists at an old name.
- `bugyi-life/life` shows its README to a signed-out visitor.

## Draft README for `bugyi-life/life`

It follows the note's shape, links only to public pages, and leaves out sub-areas other than `fleet`.

````markdown
# life

**The root of everything I keep organized.** Each area of my life has its own repo, and this one is their parent.

```text
life
├── body       health and self-care
├── cash       money and paperwork
├── dev        software projects and tooling (public)
│   └── fleet  the machines everything runs on
├── gtd        how I plan and review
├── job        career
├── love       family and relationships
└── mind       reading, learning and ideas (no repo yet)
```

An **area** is a part of life I look after for good. Projects end; areas don't.

## Start here

- **[dev](https://github.com/bugyi-life/dev)** is the public area, where I work on software that has no repo of its own.
- **[Research](https://github.com/bugyi-life/dev--research)** holds the reports behind that work.

The other areas are private, so their repos show a 404 page.

## How it works

1. **Notes hold the plan.** Every task starts in my Obsidian vault, where each area has a note. This repo is modeled on
   the vault's root note.
2. **Agents do the work.** Each area with a repo is a [SASE](https://sase.sh) project. Adding `+dev` to a prompt starts
   an agent there.
3. **Sidecars keep the record.** Repos named `<area>--<role>` hold plans, tasks (`beads`), research, agent history and
   attachments.

## Elsewhere

- [sase-org](https://github.com/sase-org): SASE, the agent framework
- [bobs-org](https://github.com/bobs-org): Bob, the tools behind the vault
- [bbugyi200](https://github.com/bbugyi200): everything else I've built
````

## Limits

- **No transfer or real agent launch was run.** The pilot covers both.
- **Pushing through a redirect** is documented by GitHub, and the cancelled run's dry run was accepted. No real push was
  made.
- **SASE's disk cleanup** was not tested with the link left at the old path.
- **GitHub's docs don't say** which token scope a transfer needs, or whether moving into your own organization needs
  confirmation. The pilot will show both.
- **Not checked:** published packages, and GitHub Apps installed on the personal account, which may need installing on the
  organization.

## Sources

- **Reports:** [`cdx`](area_repos_move_to_bugyi_life__cdx.md), [`cld`](area_repos_move_to_bugyi_life__cld.md),
  [`grk`](area_repos_move_to_bugyi_life__grk.md), [`gem`](area_repos_move_to_bugyi_life__gem.md). From the cancelled run:
  [`cld`](../area_repos_to_bugyi_life__cld.md) and [`cdx`](../area_repository_transfer_safety__cdx.md). Also
  `research:202612/bugyi_life_org_move.md` in `bob-cli`.
- **GitHub docs:**
  [transferring a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository),
  [transfer API](https://docs.github.com/en/rest/repos/repos#transfer-a-repository),
  [organization base permissions](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/setting-base-permissions-for-an-organization).
- **Code:** `sase` at `095228b070` (`workspace_provider/store.py`, `registry.py`, `_utils_origin.py`, `push_guard.py`,
  `project_onboarding/configured.py`, `agent/launch_configured.py`, `agents_sync/v2_manifest_io.py`), `sase-github` at
  `412a3b8fd7` (`workspace/refs.py`), `sase-core` at `a08d086ce5` (`project_onboarding/matching.rs`).
- **Beads:** `bob-cli-15w`, `bob-cli-16j`, `bob-cli-19s`, `fleet-4f`, `fleet-4j`, `fleet-4p`, `sase-260.1.7`.

## Recommended solution

**Transfer all 43 repos with GitHub's transfer API, keep every SASE key and checkout path, and switch local clones area
by area when each one is idle.**

1. Lock down the organization's default permission, record the current state, and set up the Mac's five missing areas.
2. Move and switch `gtd`, then stop and check it.
3. Transfer the other 37 repos while agents keep running, and publish the `life` README.
4. Switch each area's clones with the tested script, moving its workspace folder in the same step. Do `dev` last, from
   another project.
5. Update links and shared config, then show the evidence for 43 repos and 21 launches.

Don't create replacement repos, re-register projects or change their keys. If the pilot fails, stop with only `gtd`
affected.
