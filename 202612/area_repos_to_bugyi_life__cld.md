# How should the area repos move to `bugyi-life`?

2026-12-28 · bead `dev-3b` · researcher `cld` · builds on `research:202612/bugyi_life_org_move.md` (bob-cli)

> **Question:** What is the best way to move every SASE area repo and its sidecars from `bbugyi200/` to `bugyi-life/`,
> without interrupting machines or agents? Is the plan a good idea?

## Short answer

- **Yes, do it, and you can do it this week.** Transfer the 43 repos on GitHub and change nothing on your machines at
  first. GitHub redirects the old names, and SASE keeps working through them.
- **Keep SASE's internal project keys as they are** (`gh_bbugyi200__dev` and so on). The earlier report said to wait for
  `bob-cli-16j`. That bug only bites if the key changes, and moving the repo doesn't require changing it.
- **Update the local Git remotes later, one project at a time, when that project has no agents.** Doing it while an
  agent runs makes SASE refuse that agent's pushes.
- **Don't create the repos.** Transfer them. The only new one is `life`, which you already created and which is empty.
- **Don't copy the vault's root note into the `life` README.** That repo is public, and the note has personal detail.

## Is this a good idea?

It is worth doing for tidiness, and only if it stays cheap. An organization groups the areas and gives `life` a home. It
adds no GitHub features, because both accounts are on the free plan. The cost depends on which kind of move you choose:

| Approach                           | Local work                                                                                     | Interruption                        | Known breakage                                                                                            |
| ---------------------------------- | ---------------------------------------------------------------------------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **A. Transfer only**               | None                                                                                           | None expected                       | Typing `gh:bugyi-life/dev` in a prompt makes a duplicate project, and new sidecar types go to `bbugyi200` |
| **B. A, then rewrite remotes**     | 351 clone remotes and 16 sidecar records                                                       | A short idle moment per project     | The duplicate project, until a small fix lands (phase 2)                                                  |
| **C. Give each project a new key** | B, plus 16 new registrations, moved checkouts, and 60 clones that borrow Git objects from them | Every project must be fully drained | Agent pages stop publishing and old artifact links are rejected (`bob-cli-16j`)                           |

**I recommend A now and B soon after. Skip C** until SASE has project IDs that don't contain the owner. C is what the
`tailnet` to `fleet` rename did. That took about 41 hours for one project, and its old records are still stuck.

What you give up: checkout folders and internal keys will still say `bbugyi200`. You will mostly notice this in paths.

## What I tested

I transferred nothing. `fleet` was `tailnet` until 25 December, so its old GitHub name still redirects. I used it to
build a throwaway SASE home that mimics a moved repo, and checked the rest against real data.

| Check                                                                | Result                                                                                  |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Fetch through an old name, private repo and sidecars                 | Works                                                                                   |
| Push through an old name                                             | Dry run accepted ("Everything up-to-date"); no real push made                           |
| Old web, raw-file and API links for `bob-cli`, which changed owner   | All work                                                                                |
| **A:** SASE looks for existing sidecars under the old name           | All five found, so it would not recreate them                                           |
| **A:** SASE looks for a sidecar type that never existed              | Not found, so a new one would go to the old owner                                       |
| **B:** old key, new remote                                           | Project still resolves by name, and all five sidecars switch to the new name            |
| **B:** remote rewritten while an agent is running                    | **Push refused**, because the agent remembers the remote it started with                |
| **A and B:** launch with the new `owner/repo`                        | Doesn't match the existing project; the code would then clone and register a second one |
| **C:** read `dev`'s real published manifests with a `bugyi-life` key | **Refused** for all three machines. The current key reads all three                     |

A and B work because `+dev` looks a project up by name and `owner/repo` looks it up by checkout folder. Neither compares
the key with the repo's current owner.

## Changes I'd make to your requirements

1. **"Create all the repos" becomes "transfer them".** New repos would lose the redirects that make this painless.
2. **"Every repo" means these 43:** 7 area repos (`body`, `cash`, `dev`, `fleet`, `gtd`, `job`, `love`) and 36 sidecars.
   `dev` has 6 sidecars and the others have 5 each.
3. **These stay put:**
   - `dev--agents-prepurge` and `dev--research-prepurge`. They are private archives, not sidecars.
   - `nut`, `roost`, `snipstop`, `actstat` and `yogi-interview`. They are SASE projects, but not areas in your vault.
   - Four stray `bbugyi200/bob-cli--*` repos from September. `bob-cli` uses the ones in `bobs-org`.
4. **"Any of these machines" means where the area is set up today:** all 7 on athena, all 7 on apollo, and `dev` and
   `fleet` on the Mac. `+gtd` doesn't work on the Mac now, and adding areas there is a separate job.
5. **Added: prove publishing, not just launching.** After `fleet` was renamed, agents launched and committed normally
   while their pages silently failed to publish.
6. **Added: the `life` README is written for the public**, not copied from the note.
7. **`life` stays a plain repo.** Making it a SASE project is a separate decision, covered in
   `research:202612/sase_project_family_tree.md` (bob-cli).

## Risks to plan around

- **For `dev`, treat the transfer as one-way.** GitHub may permanently retire a public repo's old name if it had 100 or
  more clones in the week before a transfer. `dev`'s five public sidecars are all over that (`dev--beads` had 4,932);
  `dev` itself had 54. The redirects should still work, but moving back may not be possible. The clone limit doesn't
  apply to private repos.
- **Never create anything at an old name.** That deletes the redirect for good.
- **apollo is short of disk.** It has about 19 GB free, and SASE refuses new clones below 20 GiB (21.5 GB). It refused
  three of mine. This can already block new workspaces, so free some space first.
- **Long-running SASE processes remember the old remote.** Restart the SASE service on each machine right after step B,
  and confirm first that a restart leaves running agents alone.
- **The Mac's `gh` login fails over SSH.** It may only be a locked keychain. Check it at the keyboard, so it isn't
  mistaken for damage from the move.
- **New members could read everything.** The organization's default permission is "Read". Set it to "No permission"
  before inviting anyone. athena's GitHub token can change this; apollo's can't.

## Recommended solution

One plan with one approval, in three phases. **Phase 1 meets your requirements.** Phases 2 and 3 are cleanup that can
wait for quiet moments.

### Phase 1: transfer (now, agents keep running)

1. Free disk space on apollo. Save each repo's ID, visibility and latest commit.
2. **Pilot `gtd`:** transfer its 6 repos with `POST /repos/{owner}/{repo}/transfer`. It is private and has the least
   history. GitHub finishes transfers in the background, so wait until each ID shows the new owner.
3. **Check the pilot.** Launch a small `+gtd` agent on athena and apollo. Confirm that a real push arrives and that its
   agent page publishes. **Stop here if either fails**, and transfer the 6 repos back.
4. Transfer `body`, `cash`, `job` and `love`, then `fleet`, then `dev`. Move each project's repos together. GitHub
   renamed the 6 `fleet` repos in 12 seconds, so its part should take minutes.
5. Publish the `life` README, now that its links work. The GitHub contents API should be able to add the first file to
   an empty repo, which avoids another clone on apollo.
6. **Collect the evidence:** a before-and-after table of all 43 IDs, and one small agent run for each of the 16 machine
   and project pairs.

### Phase 2: rewrite remotes (when each project is idle)

1. First, a small fix in `sase-github`: before cloning, reuse a project whose checkout already points at the requested
   repo. This closes the duplicate-project gap. From the first transfer until it lands, launch with `+dev`, not
   `gh:bugyi-life/dev`.
2. For each project with no running, waiting or queued agents, save the old remotes. Then update the main checkout, its
   sidecar record (`sdd-store.json`), its sidecar clones and its numbered workspaces together. 200 remote changes took 3
   seconds in a test, so the wait for idle is the real cost.
3. Restart the SASE service, then repeat the small agent run.
4. Five areas were idle on both servers tonight. `fleet` had one queued agent. **`dev` goes last**, because it had about
   20 active claims (some from this research) and two epics in progress. Run its step from a `+sase` or `+bob-cli`
   agent, since a `+dev` agent would keep `dev` busy.
5. If the Mac is asleep, leave it. Redirects cover it until it wakes.

### Phase 3: update links (any time)

- Add `bugyi-life` to `github_orgs` in your dotfiles, and update the `alertctl` link there. Its checkout path stays
  valid.
- Update links in the `dev`, dotfiles, `nut` and `roost` READMEs, and in the `public_research_links.md` memory note. The
  memory edit needs your approval in the plan.
- Vault links are yours to change. They redirect, so there is no hurry.

### What would change this advice

- The pilot's push or page publishing fails through a redirect.
- SASE gets owner-free project IDs soon. Then do Phase 2 as part of that work.

## Draft README for `bugyi-life/life`

It follows the root note's shape (areas first, one line each) and leaves out personal sub-areas. Edit freely.

````markdown
# life

**The root of everything I keep organized.** Each area of my life has its own repo, and this one is their parent.

```text
life
├── body       health and self-care
├── cash       money and paperwork
├── dev        software projects and tooling
│   └── fleet  the machines everything runs on
├── gtd        how I plan and review
├── job        career
├── love       family and relationships
└── mind       reading, learning and ideas (no repo yet)
```

## Areas

An **area** is a part of life I look after for good. A project ends; an area doesn't.

| Area                                         | What it covers                                | Access  |
| -------------------------------------------- | --------------------------------------------- | ------- |
| [body](https://github.com/bugyi-life/body)   | Health and self-care                          | Private |
| [cash](https://github.com/bugyi-life/cash)   | Money and paperwork                           | Private |
| [dev](https://github.com/bugyi-life/dev)     | Software projects and tooling. **Start here** | Public  |
| [fleet](https://github.com/bugyi-life/fleet) | Setup and monitoring for my machines          | Private |
| [gtd](https://github.com/bugyi-life/gtd)     | Planning, reviews and habits                  | Private |
| [job](https://github.com/bugyi-life/job)     | Career                                        | Private |
| [love](https://github.com/bugyi-life/love)   | Family and relationships                      | Private |

Private repos show a 404 page unless you have access.

## How it works

1. **Notes hold the plan.** Every task starts in my Obsidian vault, where each area has a note. The vault's root note is
   the model for this repo.
2. **Agents do the work.** Each area is a [SASE](https://sase.sh) project. Adding `+dev` to a prompt starts an agent in
   that area's repo.
3. **Sidecars keep the record.** Repos named `<area>--<role>` hold what the agents produce:

| Sidecar                   | Holds                             |
| ------------------------- | --------------------------------- |
| `--plans`                 | Plans, written before work starts |
| `--beads`                 | Tasks and their history           |
| `--research`              | Reports                           |
| `--agents`                | What each agent was asked and did |
| `--attachments[-private]` | Files attached to tasks           |

## Elsewhere

- [sase-org](https://github.com/sase-org): SASE, the agent framework
- [bobs-org](https://github.com/bobs-org): Bob, the tools behind the vault
- [bbugyi200](https://github.com/bbugyi200): everything else I've built
````

## What I didn't check

- **A real transfer between owners.** I tested redirects on repos that had already moved. The pilot covers this.
- **Whether the organization restricts `gh`.** New organizations limit third-party OAuth apps by default, and GitHub's
  page doesn't say whether its own CLI is exempt. The pilot covers this too.
- **Whether a retired name can be transferred back.** GitHub's docs only say it can't be used for a new repo.
- **A push at the exact moment of a transfer.** It might fail once and need a retry.
- **SASE on the Mac after a move.** I only counted its clones and projects.

## Sources

- GitHub docs:
  [transferring a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository),
  [transfer API](https://docs.github.com/en/rest/repos/repos#transfer-a-repository) and
  [OAuth app restrictions](https://docs.github.com/en/organizations/managing-oauth-access-to-your-organizations-data/about-oauth-app-access-restrictions)
- sase at `3ac0a510de`: `workspace_provider/push_guard.py`, `_linked_repo_identity.py`, `_linked_repo_workspaces.py`,
  `agents_sync/v2_manifest_io.py`, `axe/_config_targets.py`
- sase-github 0.2.26: `workspace/refs.py`, `workspace/projects.py`, `workspace/sdd_sidecar.py`
- Beads `bob-cli-16j`, `bob-cli-16t`, `bob-cli-19o`, `bob-cli-19s` and `bob-cli-19u`; plan
  `plan:202612/tailnet_to_fleet.md` (bob-cli)
- Counts come from the GitHub API and all three machines on 28 December, around 9:30 PM ET
