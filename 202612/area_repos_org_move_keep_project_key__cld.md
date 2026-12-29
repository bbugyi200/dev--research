# Moving the SASE area repos to `bugyi-life`: transfer the repos, keep the project keys

2026-12-29 · bead `dev-3w` (requirements inherited from `dev-3b`) · researcher `cld`

> **Question:** What is the best way to move every SASE area repo and sidecar from `bbugyi200` to `bugyi-life`? Is it a
> good idea, and should the requirements change?

## Short answer

- **Do it, and you don't need to wait for a SASE fix.** Transfer the 43 repos on GitHub, point every existing clone at
  the new owner, and leave each project's SASE key and checkout directory alone.
- **This corrects the main cost in the 28 December report.** That report (`research:202612/bugyi_life_org_move.md` in
  `bob-cli`) assumed a new owner forces a new project registration, which triggers the open bug `bob-cli-16j`. The key
  is only built from `owner/repo` when a project is *first registered*. An existing registration keeps its key.
- **The benefit is tidiness, not features.** Both accounts are on GitHub's free plan. That is a fair reason to do it
  cheaply, and a poor reason to re-register seven projects on three machines.
- **One thing is still unproven:** a full agent run after a real transfer. A `gtd` pilot should gate the rest.

## Scope, counted today

| Area repo | Visibility | Sidecars | Registered in SASE on |
| --------- | ---------- | -------: | --------------------- |
| `body`    | private    |        5 | athena, apollo        |
| `cash`    | private    |        5 | athena, apollo        |
| `dev`     | public     |        6 | athena, apollo, mac   |
| `fleet`   | private    |        5 | athena, apollo, mac   |
| `gtd`     | private    |        5 | athena, apollo        |
| `job`     | private    |        5 | athena, apollo        |
| `love`    | private    |        5 | athena, apollo        |
| **Total** | **7 repos** | **36**  | **16 registrations**  |

- **43 repos to transfer.** `bugyi-life/life` already exists. It is public and empty, and it is the only repo in the
  organization, so no names clash.
- **327 clones to repoint:** 161 on apollo, 150 on athena and 16 on the Mac. There are also 16 `sdd-store.json` records
  that name the old owner.
- **Little to rebuild on GitHub.** None of the 43 repos has a webhook, deploy key, Pages site or open issue. The only
  Actions workflow is in `fleet`, so check its first run after the move.
- **SSH access works.** All three machines can already read `bugyi-life/life`.

## Why the key can stay

I ran SASE's own resolution code (host `7ede03f5c4`, GitHub plugin 0.2.26) in a throwaway home directory with a fake
`gtd` project and no network.

| Layout                                    | `+gtd` | Scheduled-job ref (`gh:bbugyi200/gtd`) | `gh:bugyi-life/gtd`           | Sidecar owner |
| ----------------------------------------- | ------ | -------------------------------------- | ----------------------------- | ------------- |
| Today                                     | works  | works                                  | not known                     | `bbugyi200`   |
| **Repoint `origin` only**                 | works  | works                                  | not known, would clone        | `bugyi-life`  |
| Repoint, plus a symlink at the new path   | works  | works                                  | **resolves to a second key**  | `bugyi-life`  |
| Repoint, plus move the checkout directory | works  | **not found, would clone**             | works                         | `bugyi-life`  |

The code explains the results:

- `+gtd` matches the project's display name, and path refs match its `WORKSPACE_DIR`. Neither looks at the GitHub owner.
- Sidecar names come from the primary checkout's live `origin`, so they follow the repoint.
- Agent pages, artifact links and epic recovery all compare the stored **key**. If the key doesn't change, none of them
  has anything to reject.
- Scheduled jobs rebuild `gh:owner/repo` from the key, which is why moving the directory breaks them.

## Options

| Option                                | SASE bugs it hits                                     | Interruption                                       | Verdict           |
| ------------------------------------- | ----------------------------------------------------- | -------------------------------------------------- | ----------------- |
| **A. Re-register under a new key** (the `fleet` recipe) | `bob-cli-16j`, plus orphaned numbered workspaces | Every project must be drained and disabled on each host | Reject      |
| **B. Transfer, repoint, keep the key** | None found                                            | None expected; one scheduler restart per host      | **Recommended**   |
| C. Transfer and rely on redirects     | None found                                            | None                                               | Safe pause point, not an end state |
| D. Wait for owner-independent keys    | None                                                  | None now                                           | Reject: you need this done |

Option A has two extra problems here:

- **It would have to drain itself.** This bead lives in `dev`'s own beads repo, so a `+dev` agent would be disabling the
  project it runs in.
- **It needs fresh clones on apollo.** apollo is below your 20 GiB free-space floor, and SASE refused my own research
  clone for that reason.

Option C is what you have in the moments between transfer and repoint. GitHub redirects clone, fetch and push, so an
agent that is mid-run keeps working.

## Critique of the plan

**It is a reasonable idea.** The area repos are mixed in with old forks and coursework on `bbugyi200`. An organization
separates them, matches `bobs-org` and `sase-org`, and gives `life` a home.

**Its weak spots:**

1. **"Every repo has moved" says nothing about SASE identity.** Read literally, it invites the expensive option A.
2. **It assumes `+<area>` works everywhere today.** The Mac has only `dev` and `fleet` of the seven.
3. **It doesn't mention the lasting risk.** If anything creates a repo at an old name, GitHub deletes that redirect
   permanently.
4. **It overlaps live work.** An approved epic is renaming the Mac across `fleet` and chezmoi, and a `dev` epic is
   running on athena.
5. **The `life` repo is public, but the note it is modeled on is private.**

## Requirement changes I recommend

| # | Original                                    | Change                                                                                                    | Why |
| - | ------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --- |
| 1 | `+<area>` works on any of these machines    | **Clarified:** the 16 existing registrations must keep working. Adding the Mac's missing five is a separate, optional step | They don't work on the Mac today, so this is new setup, not migration |
| 2 | Every repo and sidecar has been moved       | **Defined:** the 43 repos above are owned by `bugyi-life`, and no clone names the old owner. Local paths and SASE keys stay | Changing those causes the breakage and improves nothing you see day to day |
| 3 | (same)                                      | **Excluded:** two private backup copies of old `dev` sidecars                                             | They are archives, not sidecars, and new organization members could read them by default |
| 4 | `life` has an excellent README modeled on the note | **Limited:** use the note's structure, not its text. Write neutral area descriptions and leave out sub-areas | The repo is public and the vault summaries are personal |
| 5 | —                                           | **Added:** never create a repo at an old name                                                             | It permanently breaks that redirect |
| 6 | —                                           | **Added:** set the organization's default repo permission to none before inviting anyone                  | It is "read" now, which would expose six private areas |

## Implementation plan

### 1. Prepare

- Record each repo's ID, visibility, default branch and head commit. The ID survives a transfer, so it is the proof
  that nothing was lost.
- Back up the git configs and `sdd-store.json` records on each host.
- Push the `life` README. It is a harmless first write to the new organization.

### 2. Pilot with `gtd`

`gtd` is private, small and idle on both servers.

1. Transfer the sidecars and then the area repo:
   `gh api -X POST repos/bbugyi200/<name>/transfer -f new_owner=bugyi-life`. The call returns before the move finishes,
   so poll `repositories/<id>` until the owner changes.
2. On each host, run `git remote set-url origin` on every clone of the project whose URL exactly matches the old one.
   Cover the primary, numbered workspaces, sidecars inside them, and the hidden clones under `~/.sase/projects`. Fix
   explicit push URLs too.
3. Update the store record through SASE's `read_sdd_store_record` and `write_sdd_store_record`.
4. Restart the SASE scheduler on that host. Long-lived processes cache the owner they read from `origin`, so they may
   report a `remote_mismatch` until then. The TUI can be restarted whenever convenient.

**Continue only if all of these pass:**

- [ ] All six repos have the same ID, visibility and head commit under `bugyi-life`.
- [ ] `+gtd` launches and finishes on athena and apollo, and each run publishes its agent page.
- [ ] `sase artifact link list --source store` and `sase doctor` show no new errors.
- [ ] No sidecar reports `remote_mismatch`, and `sase project list` shows one `gtd`.
- [ ] No clone config on any host still names `bbugyi200/gtd`.

**If the pilot fails,** set the old URLs back. They still work through GitHub's redirects, so the transfer itself does
not need to be undone.

### 3. Move the rest

| Order | Projects                      | Condition                                                    |
| ----- | ----------------------------- | ------------------------------------------------------------ |
| 1     | `body`, `cash`, `job`, `love` | Pilot passed                                                 |
| 2     | `fleet`                       | The epic renaming the Mac has landed                         |
| 3     | `dev`                         | Last, because it holds this work's own plan and bead records |

If the Mac is asleep, finish the servers and repoint it later. Its old URLs keep working in the meantime.

### 4. Tidy up

- Add `bugyi-life` to `github_orgs` in the SASE config.
- Update links in the `dev` README and the `bob-cli` docs. Two `dev` memory notes also name the old owner, and changing
  them needs your approval.
- Leave the `fleet` service documentation links to redirects until those files next change, since reinstalling them
  needs sudo. Vault links can also wait.
- Attach the evidence: a before-and-after table by repo ID, and a launch result for each of the 16 registrations.

### What needs you

- Plan approval.
- The default-permission change. The current `gh` token lacks the `admin:org` scope, so use the organization's settings
  page or approve a token refresh. This doesn't block the move.

## The `life` README

Keep it to one screen:

1. One sentence on what this is: the parent of Bryan's area repos.
2. A table of areas with a neutral description, a repo link and a public or private label. Say that private links return
   404 for visitors.
3. How the pieces connect: an area note in Obsidian, a `+<area>` project in SASE, and a repo with `--<role>` sidecars.
4. Links to `bobs-org` and `sase-org`.
5. A line saying the repo holds no code yet.

Don't register `life` as a SASE project yet. That depends on your separate idea of giving every project a parent.

## Risks that remain

| Risk | Handling |
| ---- | -------- |
| **A new machine gets a different key.** Registering `gh:bugyi-life/<area>` from scratch creates a new key, and SASE would then reject shared links written under the other one | Register with the old ref, `gh:bbugyi200/<area>`, then repoint. The same recipe adds the Mac's missing five |
| Typing `gh:bugyi-life/<area>` in a prompt could create a duplicate project | Use `+<area>`. A small resolver fix in SASE would close this |
| Listing the areas under the new `projects:` setting sets them up automatically on machines that lack them, with the new key | Don't add them until SASE keys stop depending on the owner |
| Old `tailnet` links would need two redirects once `fleet` moves | Not tested. Check one right after the `fleet` transfer |
| The key keeps saying `bbugyi200` in admin output | Cosmetic. SASE treats the key as storage identity, not a label |

**Suggested SASE follow-ups** (I filed none, since four researchers would file duplicates):

- Give projects a key that doesn't depend on the owner.
- Match `gh:` refs against registered origins before cloning.
- Build scheduled-job refs from the project instead of parsing its key.

Work on renamed projects is already under way: a record of former project keys landed in `sase-core` today
(`a08d086c`). It covers artifact links only.

## What I checked, and what I didn't

- **Checked live:** repo lists and settings through the GitHub API, project registrations and clone configs on all three
  machines, SSH access to the organization, and existing redirects such as `bbugyi200/bob-cli` to `bobs-org/bob-cli`.
- **Checked in a sandbox:** how SASE resolves projects and names sidecars in the four layouts above.
- **Checked by reading code only:** agent page publishing, link validation, recovery and the scheduler cache.
- **Not tested:** a real transfer or an agent run after one. Nothing was transferred or changed.
- **Not stated in GitHub's docs:** which token scope a transfer needs, and whether a transfer into your own organization
  skips confirmation. The pilot answers both.
- **Independence:** `dev-3b` had its own research swarm. I saw that it ran but did not read its reports.

## Sources

- GitHub Docs: [transferring a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository),
  [transfer API](https://docs.github.com/en/rest/repos/repos#transfer-a-repository),
  [renaming a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository)
- `sase-github`: `workspace/refs.py`, `workspace/projects.py`, `scripts/gh_setup.py`
- `sase`: `_linked_repo_identity.py`, `_sidecar_auto_sync.py`, `axe/_config_targets.py`,
  `agents_sync/v2_manifest_io.py`, `sdd/_artifact_link_event_store.py`, `project_onboarding/configured.py`
- `sase-core`: `managed_origin.rs`, `artifact_link/identity.rs`
- Beads `bob-cli-15w`, `bob-cli-16j`, `bob-cli-16t`, `bob-cli-19s`, `fleet-4f`, `fleet-4j`
- `plan:202612/tailnet_to_fleet.md` in `bob-cli`, the runbook for option A

## Recommended solution

**Transfer all 43 repos to `bugyi-life`, repoint the 327 existing clones, and keep every SASE key and checkout directory
as it is.**

1. Publish the `life` README and record the before state.
2. Move `gtd` and its five sidecars, then stop and check the pilot list.
3. Move `body`, `cash`, `job` and `love`, then `fleet` once the Mac rename lands, then `dev`.
4. Verify that all 16 registrations launch, that no clone names the old owner, and that nothing exists at an old name.

Don't re-register projects, move checkout directories or add symlinks. If the pilot shows that SASE does need a new key,
stop with only `gtd` moved, put its old URLs back, and wait for `bob-cli-16j`.
