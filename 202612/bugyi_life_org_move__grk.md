# Move the life-area repos to bugyi-life

*2026-12-29 · research for dev-3w · grk*

## Verdict

Do the move. Use GitHub's repository transfer, not a mirror and not a new set of repos. Move only the Bob life areas that are already SASE projects, plus every live sidecar of those areas, plus the two private dev pre-purge archives. Leave public tools, credential repos, and the leftover `bbugyi200/bob-cli--*` snapshots where they are.

Split the work in two. Transfer on GitHub first, while every local `origin` URL still says `bbugyi200`. That keeps `+<area>` working through GitHub's redirect, including during a busy week. Retarget SASE's on-disk identity (`gh_bbugyi200__<area>` and `~/.local/state/sase/workspaces/bbugyi200/<area>/`) only after the agents using those areas have drained, and do that retarget on each machine. There is no SASE command that does the retarget today. `sase migrate` is a different tool and must not be used for this.

`bugyi-life/life` already exists, is public, and is empty. Give it a README that mirrors the vault root's *role* (the parent of the areas, named life rather than root). Do not paste the vault note into that public repo.

## What the task asks

The kept task is dev-3w. It adds no new requirements. It inherits dev-3b:

1. `+<area>` still launches a SASE agent on every machine.
2. Every area repo and every sidecar repo moves.
3. `bugyi-life/life` gets a strong README, modeled on the vault root note that was renamed from `root.md` to `life.md` (bead bob-cli-19o, already done).

The org already matches that intent. `bugyi-life` exists, Bryan is an admin, and the free plan allows private repositories (allowance 10000, currently none). The org description is "My sase life repo... The parent of my sase area repos." `bugyi-life/life` was pushed at 2026-12-29T01:00:43Z, visibility public, size 0, default branch `main`, no README, wiki on, Pages off. Its description is "The parent (aka root) of all of my sase area repos."

The vault root `life.md` is `note_kind: root`, with aliases `org` and `root`, and the summary "Every note's parent chain ends here — life in areas, time in periods, kinds in types." Top-level areas under it are body, cash, dev, gtd, job, love, and mind. fleet is a child of dev. That tree is the definition of "sase area" I used. A SASE project that is not in the tree is not an area.

## Is this a good idea?

Yes. The personal account currently mixes two kinds of repository: private life areas, and public software (roost, nut, dotfiles, snipstop, and others). `bobs-org` and `sase-org` already show the pattern that a product gets an org and the personal account stops being the owner. Life areas are the same kind of grouping, and the vault rename to `life` is the same cut, one level up.

I would not do it by creating fresh repositories and pushing a mirror. Transfer keeps issues, pull requests, wiki, stars, watchers, git history, and a redirect from the old URL. A mirror leaves the old repo in place, so requirement 2 is not met, and it does not give you the redirect unless you delete the old name afterward. Deleting and recreating also drops issues and breaks every clone that was not rewritten.

I would also not turn the `bbugyi200` user into an organization. GitHub deprecated that conversion on 2026-01-12 in favor of moving selected repos, and doing it here would sweep public tools and the login into the org. The destination org already exists.

The part that is a bad idea is treating "move the GitHub repos" as the whole task. On this fleet, `+dev` keeps working after a transfer *because the stored remote URL does not change*. It stops being safe the moment any machine points `origin` at `bugyi-life/dev` without also moving the project directory. That is the failure mode to design against. The other bad idea is moving every repository under `bbugyi200` because the title says ALL. The title is scoped by "sase area," and the org description says the same thing.

Doing the GitHub half this week is reasonable. Doing the identity retarget while dev, fleet, and love have live claims is not. At measurement time on apollo those claim counts were dev 8, fleet 10, and love 1. Re-measure before either phase. The three machines that must agree afterward are athena, apollo, and the Mac. The Mac is often asleep, so the retarget has to tolerate it catching up later rather than blocking the GitHub transfer on it.

## Inventory

172 repositories are under `bbugyi200`. Most of them are old coursework, forks, or public tools. The move set is the seven area roots that are SASE projects today, their live sidecars, and two private archives.

| Area | Visibility | GitHub size (KB) | Live sidecars |
| --- | --- | --- | --- |
| body | private | 1556 | agents, attachments-private, beads, plans, research |
| cash | private | 1553 | agents, attachments-private, beads, plans, research |
| dev | public | 1598 | agents, attachments, attachments-private, beads, plans, research |
| fleet | private | 3783 | agents, attachments-private, beads, plans, research |
| gtd | private | 384 | agents, attachments-private, beads, plans, research |
| job | private | 1623 | agents, attachments-private, beads, plans, research |
| love | private | 1562 | agents, attachments-private, beads, plans, research |

That is 7 roots and 36 live sidecars. Add the two private archives `dev--agents-prepurge` and `dev--research-prepurge`. They are not live sidecars. They still hold pre-purge history and should move so that history does not stay on the personal account. Do not register them as projects. Total: 45 repositories.

Checked-out remotes on apollo for dev's agents, beads, plans, and research sidecars are `git@github.com:bbugyi200/dev--<role>.git`. The local `attachments` and `attachments-private` directories under that project's sidecar checkout have no `.git`. The GitHub repos exist (public `dev--attachments`, private `dev--attachments-private`). Transfer the GitHub repos anyway, then repair or reclone those two checkouts. Do not treat a missing local `.git` as "this sidecar does not exist."

fleet's sidecar descriptions still say `bbugyi200/tailnet`. The root repo was already renamed to fleet, and the old `tailnet` project is disabled with no workspace. There is no `bbugyi200/tailnet` root left to transfer. Update the descriptions after the move. Do not create a tailnet repo.

No repository Actions secrets were set on body, cash, dev, fleet, gtd, job, love, `dev--research`, or `dev--agents`. fleet is the only area root in that sample with a workflow: `.github/workflows/checks.yml`, state active. I did not read that file. The implementer should grep every moved repo for the literal `bbugyi200/` after the transfer, starting with that workflow.

## Adjustments to the requirements

These are deliberate changes to the written requirements. The inherited text says "ALL" and "every sidecar." I would narrow both, and I would change how the README is written.

1. **Move areas, not the whole user account.** Out of scope: nut, roost, snipstop, dotfiles, actstat, CV, and the rest of the public tool and script repos, including their sidecars. Also out of scope: credential stores and old coursework. nut is a registered SASE project, and it is still a public tool rather than a life area. yogi-interview is a private SASE project with the usual five sidecars, and it is not a Bob area. Leave it unless Bryan explicitly adds it. Adding it is one root plus five sidecars, same procedure.
2. **Do not create repos for areas that do not have one.** mind, recur, and the love and gtd children (abby, kelly, inbox, and the rest) are vault areas without a GitHub project. The task does not ask for new projects. An empty repo per area would be a second project, with its own sidecars and a new `+` tag to keep alive.
3. **Do not move the stale `bbugyi200/bob-cli--*` repos into bugyi-life.** They are not life areas. See the precedent section. Cleaning them up is a separate decision.
4. **Transfer the two dev pre-purge archives, and do not wire them up as sidecars.** Requirement 2's "every sidecar" is about the live set. The archives are in the move set only so private history leaves the personal account.
5. **Do not copy `life.md` into a public README.** The vault note is the private root of health, money, family, and job-search areas. `bugyi-life/life` is public today. A faithful paste publishes that map. Make `bugyi-life/life` private first, then write the README from the note's structure. If it must stay public, the README should explain the root role and name `dev` only, and it should not describe the private areas.
6. **Split "moved" into a GitHub half and a SASE-identity half.** Requirement 1 is satisfied by the GitHub half alone, for as long as local remotes still say `bbugyi200` and nobody creates a new repo at an old name. Requirement 2's GitHub half is the transfer. The identity half is real work, and it is what can interrupt agents. Do not block the transfer on it, and do not claim the task is done when only the transfer has landed.
7. **Forbid recreating any abandoned `bbugyi200/<name>`.** A new repo at the old name deletes the redirect. That includes "helpful" tombstone READMEs created as new repos.

## How to move the GitHub repos

Use the transfer API, `POST /repos/bbugyi200/<name>/transfer` with `new_owner=bugyi-life`. This `gh` does not have `gh repo transfer`. The logged-in user is an owner of the source repos and an admin of the destination, which is the permission GitHub requires.

What GitHub documents as moving with the repo: issues, pull requests, wiki, stars, watchers, webhooks, services, secrets, and deploy keys. Git history and LFS objects move. `git clone`, `git fetch`, and `git push` against the old URL redirect to the new one. Git does not rewrite the stored `origin` URL when it follows that redirect. That is why phase 1 does not disturb `+<area>`.

What does not come along cleanly:

- GitHub Container Registry images stay in the old namespace until someone migrates them. I did not get a clean package listing. Recheck before calling the move done. None of the area roots look like image publishers. nut, roost, and dotfiles have workflows and are out of scope.
- Environment secrets and organization secrets do not move. Repository secrets do. The sampled area repos have no repository secrets.
- GitHub Pages is not redirected. None of the sampled area roots have Pages enabled.
- A free organization can drop paid-only features on private repos. These area repos have no branch rulesets that I could confirm, and they do not need paid features for `+<area>`. Recheck rulesets with a clean API call during the canary.
- The redirect dies if a repository is created again at the old name.

Preserve visibility on every transfer. Assert private stays private and public stays public, before and after, in the same script. One public `love` or `job` repo is the unacceptable failure. Order does not matter for GitHub. A primary and its sidecars are independent repos.

Canary on `gtd`. It is private, small, and had no claims at measurement time. Transfer `gtd` and its five sidecars. Then, from apollo, with the local `origin` still set to `bbugyi200`:

- `git ls-remote git@github.com:bbugyi200/gtd.git` returns the same heads as `git@github.com:bugyi-life/gtd.git`.
- A `git fetch` in the existing checkout succeeds over SSH. This fleet uses SSH, and the docs do not spell out SSH separately, so the canary has to prove it.
- `sase project list` still shows one `gtd` project, key `gh_bbugyi200__gtd`, tag `+gtd`.
- Visibility of all six repos is still private.

If the canary passes, transfer the other 39 names. Leave local remotes alone. dev and fleet go last only in the sense that a failed canary must not touch them. The transfer itself does not need their agents to stop.

After the batch: no `bbugyi200/<moved-name>` repo remains as a real repo (the API follows the redirect and reports `bugyi-life/<name>`). Descriptions that still say `bbugyi200/tailnet` get edited to the new owner. Nothing is archived-by-copy.

## The SASE identity problem

This is the part a GitHub-only plan misses.

A SASE project's storage key is `gh_<owner>__<repo>`, the directory `~/.sase/projects/<key>/`. The user-facing name is `PROJECT_NAME` in that spec (`dev`, `fleet`), and `+<area>` resolves the name, an alias, or the key. The decision `project-labels-never-keys` says the directory key is identity, not the label people see. Keys, names, and aliases are unique across projects. You cannot register `gh_bugyi-life__dev` while `gh_bbugyi200__dev` still holds the name `dev`.

Separately, the workspace store derives a key from the primary checkout's git remote. For a GitHub remote that key is `<owner>/<repo>`, and the clones live under `~/.local/state/sase/workspaces/<owner>/<repo>/`. On apollo that directory is `workspaces/bbugyi200/`. The primary checkout path in the dev spec is under `projects/github/bbugyi200/dev/`. The owner is therefore in three places: the project directory name, the workspace directory, and the conventional clone path. The spec's `PROJECT_NAME` is not one of them.

`sase project` has add, create, alias, enable, and disable. It has no retarget or rename. `sase migrate` is the offline kit for an unrelated canonical-store cutover. Using it here would be a mistake.

What happens if someone "just updates the remote":

- The next resolution that trusts `git remote -v` looks for `bugyi-life/dev` workspaces and for a `gh_bugyi-life__dev` project.
- The live spec is still `gh_bbugyi200__dev`.
- A new registration collides on the display name `dev`.
- A new machine, cloned from the new URL and registered fresh, gets `gh_bugyi-life__dev`. An old machine that has not retargeted still has `gh_bbugyi200__dev`. Beads and sidecars are in git, so some state converges, and the local identity does not. That split is worse than staying on the redirect.

The tailnet-to-fleet rename is a mild version of the same split: the new key is `gh_bbugyi200__fleet` with alias `tailnet`, and `gh_bbugyi200__tailnet` is a disabled project whose workspace is gone. Acceptable once, for one rename, because the old name was released. Repeating it for seven areas would orphan workspace checkouts and local project state on every machine.

So phase 2 needs a real retarget, written once and run on each machine. It should, for one area at a time, while that area has zero claims:

1. Record the current key, spec path, `WORKSPACE_DIR`, sidecar remotes, and workspace root.
2. Rename `~/.sase/projects/gh_bbugyi200__<area>` to `gh_bugyi-life__<area>`, and rename the `<key>.sase` file inside it. Keep `PROJECT_NAME` and any aliases. Rewrite `WORKSPACE_DIR` only if the checkout directory itself moves.
3. Point `origin` of the primary and of every sidecar checkout at `git@github.com:bugyi-life/<name>.git`.
4. Move `~/.local/state/sase/workspaces/bbugyi200/<area>/` to `workspaces/bugyi-life/<area>/` so existing numbered clones stay the project's clones.
5. Leave the primary checkout directory in place unless a later, separate cleanup wants `projects/github/bugyi-life/<area>/`. Moving that tree is what collides with open editors and running agents. The path is local configuration, not something GitHub cares about. The Mac user's home directory is not the same as apollo's, so the tool must read `WORKSPACE_DIR` rather than assume `/home/bryan`.
6. Confirm `sase project list` shows one project for that name, the new key, the same tag, and a clean `sase project show`. Confirm `git ls-remote` on the new URL from that checkout.

Do not hand-edit the spec while agents are running. The dev spec's `RUNNING` block is live state. Drain the area, then retarget it. fleet and dev are last because they are where the claims were. gtd, body, cash, and job are the easy ones if they are still idle.

I would not leave the old keys in place forever as a shortcut. It works today only because every machine still stores the old URL. The first honest `git remote set-url`, or the first new laptop, forks the identity. The retarget is the thing that makes the move finished.

Published links to `bbugyi200/dev--research` keep working through the redirect. They should be rewritten after phase 2, in the same change that updates `public_research_links` memory, so a later accidental reuse of the old name cannot break them. That rewrite is follow-up, not a gate on the transfer. This report is operational and names private repositories. It should not be added to the public-repository research index or linked from public READMEs.

## What bob-cli already taught

`bbugyi200/bob-cli` redirects. The API returns `bobs-org/bob-cli` for the old URL, same size, same push time. The primary was transferred. Good.

The sidecars were not. `bbugyi200/bob-cli--beads` and `bbugyi200/bob-cli--agents` still exist, last pushed 2026-09-02, a few megabytes. `bobs-org/bob-cli--beads` and `bobs-org/bob-cli--agents` are the live ones, pushed today, orders of magnitude larger. The live checkouts point at `bobs-org`. On disk, `gh_bobs-org__bob-cli` exists next to older `bob-cli`, `bob-cli--plans`, and `bob-cli--research` directories.

That is the pattern to avoid. A copied sidecar does not redirect, the old repo keeps a stale public snapshot, and local identity accumulates residue. Area sidecars get a transfer, one repo, one redirect, no second copy.

## The life README

Model it on the note's job, not on its private prose.

The note is the root. Areas hang off it. The name `life` replaced `root` so the root is not mistaken for an area, and the filename is configurable in Bob. The GitHub repo is that same idea: the parent repository of the area repositories, not itself an area, and not something you launch with `+life` unless a project is intentionally registered later. Do not register `+life` as part of this task. Nothing in the requirements asks `+life` to launch an agent, and an empty project would add a key, sidecars, and a tag that then have to be maintained.

After the repo is private, the README should say:

- This is the root repository of the `bugyi-life` organization, matching the vault root `life`.
- Area repositories are the SASE projects. Launch them with `+body`, `+cash`, `+dev`, `+fleet`, `+gtd`, `+job`, and `+love`.
- A sidecar is `<area>--<role>` for agents, attachments, attachments-private, beads, plans, or research. Sidecars are not areas and not launch tags.
- Public software stays on the personal account. Name the examples that people already see (roost, nut, dotfiles) so the boundary is obvious.
- The old `bbugyi200/<area>` URLs redirect. Do not create a new repository at an old name.

That is enough to be a good start. A generated area catalog that copies vault summaries does not belong here even after the repo is private, because the README would rot the next time an area summary changes. Point at the vault for the catalog. The README owns the GitHub map.

## Recommended solution

1. **Freeze the old names.** No new `bbugyi200` repo whose name is in the move set. No tombstone repos.
2. **Canary.** Transfer private `gtd` and its five sidecars. Prove SSH fetch through the old URL, unchanged `+gtd` identity, and unchanged visibility.
3. **Transfer the other 39.** Seven roots, the remaining live sidecars, and both dev pre-purge archives. Assert visibility on each. Repair the two dev attachment checkouts that have no `.git`. Update fleet sidecar descriptions. Do not touch local `origin` URLs and do not drain agents for this step.
4. **Make `bugyi-life/life` private and add the README** described above. Do not register it as a SASE project.
5. **Write a retarget tool** that renames one project's key, sidecar remotes, and workspace directory, then run it per idle area per machine. Drain dev, fleet, and love first. The Mac may lag. Do not run a second registration to "adopt" the new URL.
6. **Verify on each machine,** after its retarget: `sase project list` shows a single project per area on `gh_bugyi-life__<area>`, `+<area>` resolves, `git ls-remote` on the new SSH URL succeeds, and a fresh `sase repo open` of one sidecar uses `bugyi-life`.
7. **Follow-ups, not blockers:** rewrite published `bbugyi200/dev--research` links, grep workflows for the old owner, and decide later whether the stale `bbugyi200/bob-cli--*` repos should be archived.

Done means the 45 GitHub repos are owned by `bugyi-life` with redirects intact, each machine that has been retargeted has one project key per area under the new owner, and `bugyi-life/life` is private with the README. A machine that has not retargeted yet still works, because its old URL redirects. It is not finished until it retargets.

## What I did not verify

I did not perform a transfer. I did not test an SSH redirect against a real moved repo. I did not read fleet's workflow file, and the ruleset and package queries did not return a clean count. I did not inspect athena or the Mac. Claim counts are a point-in-time reading on apollo and will have changed. I did not find a SASE retarget command by reading `sase project` and `sase migrate` help and by searching the project-admin sources. A hidden command remains possible and would be worth one more search before writing a new tool.

## Sources

- Beads dev-3w and dev-3b, and the closed bead bob-cli-19o. `life.md` frontmatter via `bob props show`. Area tree via `bob areas list`.
- `sase project list` and the dev and bob-cli project specs. Sidecar `origin` URLs on apollo. Glossary terms for Sase Project, Project Tag, Sase Repo, and Sase Workspace. Decision `project-labels-never-keys`. Workspace key derivation in the sase workspace store (`_derive_project_key`).
- `gh` repo list for `bbugyi200` (172 repos) and `bugyi-life` (only `life`). Org membership role admin. Repo metadata for `bugyi-life/life`, the area roots, and the bob-cli primary versus its sidecars.
- GitHub docs, "Transferring a repository," and the 2026-01-12 changelog deprecating user-to-organization conversion. Tailnet memory for the three machine names only.
