# Moving the SASE area repositories to bugyi-life

Independent decision memo · 29 December 2026 · Research only

**Proceed in stages, once access and registration are ready.** A dedicated organization gives the areas a useful home and a clear public entrance. It also creates a new access boundary for sensitive material. Moving everything in one session during a busy week would put both launches and the agents that finish those launches at unnecessary risk. The expensive part is proving that every machine still resolves the same work.

The proposed move from `bbugyi200` to `bugyi-life` covers **7 primary repositories and 36 active sidecars, 43 transfers**. Two additional private historical copies need explicit dispositions. The public [bugyi-life/life repository](https://github.com/bugyi-life/life) already exists and was empty when checked. It needs an initial commit, outside the transfer count.

## What I counted

I intersected a read-only Bob query for typed areas at **all depths** with registered SASE projects, then joined their primary and sidecar roles against a paginated owner inventory by repository identity. I compared project and repository metadata across the target machines. I separately searched for additional source names, including nonstandard suffixes. The project and repo listings, authenticated GitHub REST and GraphQL metadata, dry runs and synthetic tests were read-only with respect to the migration. No transfer, settings change, agent launch or vault edit was attempted. This public report gives aggregate results. Keep the named manifest, credentials, machine results, sensitive history and recovery material private.

| Scope at observation | Primaries | Sidecars | Total | Basis |
| --- | ---: | ---: | ---: | --- |
| Registered top-level areas | 6 | 31 | 37 | Five normal roles each, plus one extra role |
| Registered nested area | 1 | 5 | 6 | A real SASE area under another area |
| Active transfer set | **7** | **36** | **43** | All 43 matched distinct source repository IDs |
| Additional historical candidates | 0 | 2 | 2 | Private copies outside current SASE mappings |

Each active project has `agents`, `attachments-private`, `beads`, `plans` and `research`. The public development project also has `attachments`. Count each GitHub ID once, even if the repo appears in several workspaces or as another project's external checkout. Among the 43, **6 are public and 37 private**. Every one reported admin access for the inspecting account, no fork, no archive, no Pages and zero classic branch protection rules. All reported nonempty, including repositories whose REST size rounds to zero. One default branch is `master`, the other 42 are `main`. None of that rules out rulesets, workflows, external integrations or subsequent drift.

**Scope decisions and changes to the brief**

1. **Include the nested area.** Restricting discovery to immediate children loses a whole six-repository family. Conversely, a current top-level area has no matching registered primary or owned repository by that name. Track it as unmatched. Check for a differently named binding before sign-off. There is no basis here to invent a project and five sidecars for every note.
2. **Use the area scope of the actual request.** The linked earlier question also discussed project notes. A separate software project, job-specific project, linked tool, vault, disabled predecessor or arbitrary repository sharing a prefix does not qualify just by association. Record each close call with its reason. Recheck aliases and explicit mappings across hosts. A linked checkout of a moved repo needs repair even when its host project stays put.
3. **Resolve both historical copies in the same approval.** Their suffixes suggest pre-cleanup snapshots. Names alone cannot establish retention or consent to move sensitive history. Default to keeping them isolated pending classification. If confirmed as part of “every repo,” transfer them privately under their existing distinct names, outside SASE's active role mappings. That yields **45** moves. Do not reactivate, merge, delete or publish them. An unresolved row prevents an unqualified completion claim.
4. **Replace “create all the repos” with “account for every ID.”** Transfer existing repositories once. Recheck the existing hub before writing. A missing destination is the normal precondition for a transfer. A missing source, an unexpected owner or an inaccessible repository calls for investigation.
5. **Require the full launch matrix.** The read-only baseline covered only **16 of 21** desired area registrations. Five need onboarding. A zero-error configured-project check missed the gap because there was no corresponding configured roster. Track all 21 combinations explicitly and keep non-area controls working. No change to the vault or its filename is needed.

## What could interrupt work

### GitHub access comes first

The destination is an existing Free organization. The authenticated CLI could see the organization and its admin membership even though a separate integration did not list it. One noninteractive environment authenticated to GitHub over SSH while the API returned HTTP 401. A separate organization policy probe lacked scope. There is also a real capacity constraint. An on-demand checkout hit the configured free-space floor during this investigation. Resolve these issues before scheduling a window. A working SSH key says little about an API token, and an API administrator can still lack access to an organization policy endpoint.

* Make the organization's effective membership and **base permission** the first privacy decision. I would require `none` before importing private data, with explicit access for the intended principals. The observed default needs attention. Verify existing grants, owners, pending invitations, organization-wide apps, workflow permissions, runners and outside collaborators. Avoid silently changing unrelated organization policy. A private flag by itself cannot establish who can read a repo. See [GitHub base permissions](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/setting-base-permissions-for-an-organization) and [organization settings](https://docs.github.com/en/rest/orgs/orgs#update-an-organization).
* Test the actual shell, service and agent identities on each machine. Check repository read, Git SSH, effective push rights and API discovery separately. Renew or approve credentials only where needed, without copying tokens between hosts. A fine-grained token is scoped to a resource owner. A private repository can return 404 on an authentication failure. Treat that as unknown until corroborated by an authorized inventory. See [token ownership](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) and [REST troubleshooting](https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api).
* Check private feature parity, Actions policy and billing, package bindings, deployment identities, secrets by name or count, webhooks, deploy keys, LFS, issue assignments and collaborators. Organization defaults apply on arrival. Private transfers to Free can lose features. Native transfer preserves Git history and much repository metadata, but Pages URLs, assignments and some packages need specific treatment. If a private workload loses a necessary control, resolve the plan or policy first. See [GitHub transfer requirements and effects](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository) and [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions).

### SASE has several separate identities

| Identity | What I verified | Migration decision |
| --- | --- | --- |
| GitHub repository | The name can redirect. The ID and actual owner can be checked independently. | Require the same ID under the new owner, unchanged name, visibility, default branch and refs. |
| SASE project | The tag expands through the display name or alias to a stored ProjectSpec key. The GitHub key originally embeds the owner. | Retain the existing key, name, aliases and primary path during the move. Keep one registration per area. |
| Numbered workspace | A single GitHub remote normally supplies its owner/name namespace. A marker also names the primary and registry. | Expect a new workspace namespace. Preserve old work, and let SASE materialize clean numbered checkouts after a drain. |
| Sidecar | Local store records contain both `repo` and `remote_url` per role. Some identity resolution also derives from the primary origin or explicit pins. | Update records, pins and actual remotes together. Verify both hidden and visible copies. |

I tested the installed tag validator, expander and GitHub read-only resolver. All seven tags and the existing alternate name selected their original keys on the fully registered research host. This checked routing only. Actual launches and finalization remain untested. Before transfer, `sase project add gh:bugyi-life/dev --check --no-setup --json` reported a missing destination and proposed a new key with display name `dev_1`. Never apply such a preview to an existing area. After retargeting, repeat the preview and require reuse. The onboarding matcher can recognize an observed matching origin.

There is a second path to a duplicate. The GitHub provider's raw `owner/repo` resolver looks up the conventional checkout path. In an isolated probe with a synthetic existing project, a new-owner path selected a fresh key while the old path was retained. Mapping that path to the original record selected the old key. A successful add preview therefore does not establish raw-reference safety. Test both paths before exposing new owner shortcuts. For migrated rows, route raw refs to the unique registered primary whose verified origin matches, or explicitly reject ambiguous matches before allocating a clone. Prefer a small tested provider fix if needed. Keep automated launches on existing tags. Check scheduler-generated refs too, since some are reconstructed from the stored key.

I also exercised the actual workspace resolver with synthetic remote lists, holding the primary path constant.

| Remote input | Explicit workspace key | Selected namespace |
| --- | --- | --- |
| Old SSH URL only | unset | `before/sample` |
| New SSH URL only | unset | `after/sample` |
| Both URLs | unset | basename plus a path hash |
| New SSH URL only | `before/sample` | `before/sample` |

Adding a second remote “for safety” can therefore strand the original registry even before transfer. An explicit per-project pin can work when every reader sees it. I would avoid requiring that agreement across launch contexts or setting one global key. Budget disk for the new checkouts and keep prior ones recoverable. If reuse is essential, demonstrate identical resolution from a different project's working directory, the scheduler, CLI and UI first.

The distinction matters because the Bob bridge compares a routed key with the launch key, recovery records retain project identity, and background artifact writes use hidden host-owned clones. An indiscriminate directory rename risks breaking history and recovery. The supported recovery-identity repair covers epic recovery records only. No general project rekey appeared in the installed migration catalog.

**Evidence for the implementation team.** I checked SASE `3ac0a510de` (`project_tags/tags.py`, `workspace_provider/store.py`, `push_guard.py`, `_linked_repo_identity.py`, `sdd/_store_records.py`, `_sidecar_init.py` and `axe/_config_targets.py`), GitHub provider `412a3b8fd7` (`workspace/refs.py` and `projects.py`), core `fdbdf13ccd` (`project_onboarding/matching.rs`) and the Bob bridge `957d0c521` (`claim.py`). I also checked the shared organization-move attachment and the linked root-naming task for intent. Compare the [ProjectSpec contract](https://sase.sh/reference/work-units/project-spec/), [workspace and push checks](https://sase.sh/reference/agents/workspaces/), [sidecar store](https://sase.sh/reference/work-units/bead-storage/) and [project CLI](https://sase.sh/reference/cli/project/). Recheck the installed versions before execution.

## How I would run it

### 1. Prepare one private manifest and one writer

Use the approved implementation plan to fix the scope, access policy, two historical dispositions, maintenance bounds and allowable verification writes in one review. Run orchestration from a **nonmoving, private context**. The public development project and its own agent records are in scope. So is the nested private operations project, which rules it out as the sole controller. A worker cannot safely change the project that owns its active checkout, hold or finalizer while relying on that same project to recover it. Keep the journal and recovery bundle outside the moving families.

Generate a dry-run manifest from the union of `sase project list --state all --json`, `sase repo list --all --json` and `sase workspace list --all --json` per host, Bob's read-only area graph, actual checkout identities and paginated GitHub metadata for both owners. Include custom roles, legacy layouts, unregistered historical candidates and external references from unrelated projects. Detect additions and removals again immediately before each wave.

* **One row per repository ID** stores old and intended owner/name, role, visibility, default branch, heads/tags and hashes, relevant settings, access expectations, transfer state, last observation and verification result.
* **One row per machine and area** stores the intended tag, aliases, original key and workspace, version, store schema, active claims, pending jobs, local-only refs, cleanliness, free space, consumer paths, expected remote map, exceptions and evidence. Deduplicate shared paths. Include primary, numbered, external, hidden and bare clones, object alternates, mirrors and explicit push URLs.
* Snapshot authorized refs and local state with integrity checks and a rehearsal of restore on a disposable copy. Include unpushed commits, stashes, worktrees, untracked work and non-Git data where relevant. Preserve publication queues and pinned or reserved workspaces. Use appropriate private storage for backups. Back up service settings, uncommitted edits and LFS payloads separately from Git bundles.

Fix API access in the actual noninteractive context, resolve the free-space condition through normal maintenance, then pre-enroll the five missing machine/area pairs **while the original owner still resolves**. Preview with `sase project add gh:OWNER/AREA --check --no-setup --json`, compare expected keys and names across hosts, and use registration without remote setup only for genuinely missing rows. Check `sase init -p AREA --check --json` and reconcile existing sidecars without creating substitutes. Require launch readiness and no outstanding initialization. A request to create a supposedly existing role is a stop signal. If a machine cannot be prepared in time, leave it visibly pending and schedule a bounded retry. Never manufacture a second project identity just for that machine.

Keep a private mapping of stable project key, tag, alias set, current GitHub ID and owner/name for future machines. Test a clean registration in a disposable environment. If the stock bootstrap would create an incompatible new key, require an explicit adoption path before using it. Never copy a live ProjectSpec with another machine's claims.

Rehearse the reconciler on fixtures with different branch names, a mixed-visibility project, a bare attachment store, an external borrower, a bad push URL, an interrupted transfer and a sleeping machine. Its second pass must have no further changes. Stage shared configuration, including adding `bugyi-life` to `github_orgs` while retaining current owners. This helps discovery. It grants no authorization. Check scripts with checkout-path defaults, generated runbook links, tests, public documentation, workflow owner conditions and repository allowlists. Keep local path compatibility while changing network destinations. Use the normal configuration deployment and check the effective settings after reload.

### 2. Move one complete family at a time

Pick the quietest small family with no claims or sensitive special setup. Prove the entire private path on it, then take the other quiet families. Reserve the busiest project and the public project with mixed attachment visibility for individual windows near the end. The canary passes when the whole family works across hosts and completes a normal publication cycle.

1. **Narrow the pause.** Use a project-scoped, time-bounded pending and future admission hold on each affected host. Keep the arming session alive. Wait for running agents, finalizers and pending publication to finish naturally. Check queued jobs with preassigned workspaces, human writers, external borrowers and independent sync processes separately. Do not kill busy agents. Skip a busy family and come back. [SASE holds](https://sase.sh/reference/cli/agent/#sase-agent-hold-run) can expire or fail open. Use a single-writer lease and recheck ownership, locks, refs and claims before each mutation. The provider drain command can discard live work and is inappropriate here.
2. **Transfer sidecars, then the primary.** Freeze creation and initialization for the family. Move each sidecar serially, holding the primary at its old name until every required role exists at the destination. Old references can follow redirects during this short mixed state. Moving the primary first could make convention-based discovery look for missing roles under its new owner. Never rely on redirects to satisfy SASE identity checks.
3. **Check the outcome after every request.** Submit `POST /repos/{owner}/{repo}/transfer` with `new_owner` set to `bugyi-life`, omitting renames. HTTP 202 accepts asynchronous work and can show the old owner. Poll with backoff and a deadline for the intended owner, name and original numeric ID. Confirm destination visibility, default branch, refs and access. Journal each result durably. Serialize mutations, space them by at least a second and respect retry headers. See the [transfer endpoint](https://docs.github.com/en/rest/repos/repos#transfer-a-repository) and [REST best practices](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api).
4. **Reconcile each host under the pause.** Verify the current remote is exactly the expected source or the already verified target. Update Git fetch and all effective push destinations, including separate push URLs. Check URL rewrite settings. Never use a global owner-wide rewrite, which would redirect unrelated repositories as well. Update each role's full name and SSH URL together using SASE's validated atomic store writer under its materialization lock, preserving schema, custom roles and unrelated fields. Compare the normalized record before writing. Apply the same mapping to explicit pins and host-owned clones, including bare attachment stores and hidden document publication clones. Regenerate disposable checkouts through SASE only when proven dispensable. Exclude retired copies from use and document every retained old path. Recheck mirrors, alternates, marker/registry agreement, identity caches and publication queues. Journal each local change with the expected old value, new value and inverse operation. A single file write cannot commit the whole migration.
5. **Validate and resume.** Run offline identity checks before lifting holds. Release only the relevant holds, then test a real tagged launch and allow the normal finalizer to settle. Check for agents that started before the pause and finish after a transfer in the rehearsal. Keep unrelated work available. Track hold duration, dispatch delays, failed launches and publish retries relative to baseline. Stop advancing the wave on a regression.

### 3. Handle partial outcomes deliberately

| Observation on resume | Action |
| --- | --- |
| Destination has the original ID and expected owner | Skip the transfer. Resume local reconciliation or verification. |
| Source still owns the ID, destination proven vacant, no outstanding request | Submit once with a journaled intent. |
| Request timed out, owner in transition or auth inconclusive | Re-read both inventories and the recorded ID with authorized access. Wait with a deadline. Do not blindly replay a POST. |
| Wrong ID, widened access, missing refs or new writes during the pause | Stop the family, contain the access or writer problem, preserve evidence and investigate. Never overwrite an occupant. |
| One host fails after GitHub succeeds | Prefer forward repair. Where safe, restore that host's **coherent** pre-change config and remotes, verify redirects and credentials, then retry. Otherwise isolate the failing route. |

Do not create a repo or fork at the old name. That permanently breaks the redirect. GitHub can also retire old name combinations. A reverse transfer has its own permissions, collision and feature risks and requires a separate decision. Never restore stale Git refs over post-transfer work. Reopening an incomplete family requires a tested consistent route and a follow-up checkpoint. Check the route again if the hold expires. After a successful wave, check again after the next scheduled sync and on the next wake of an intermittently connected machine.

### 4. Prove completion

Use a timestamped before/after comparison with machine-readable evidence and a short exception summary. Keep raw details in an access-controlled location. Publish only aggregate results and safe public links.

| Acceptance test | Passing result |
| --- | --- |
| Ownership | Every approved ID appears once at the destination. The old owner's enumerated inventory has no active in-scope IDs. Both historical rows have recorded dispositions. Redirected reads of old URLs do not count as old ownership. |
| Integrity and privacy | Original branches and tags match the quiet snapshot, with later approved commits explained separately. Verify default branches, LFS where present, workflow behavior, effective collaborator and app access, and private attachment isolation even under a public primary. |
| Launch | **21/21** machine and area combinations run one harmless, bounded `+AREA` prompt each. Record run ID, resolved original key, actual workspace, expected GitHub ID and successful finalization. Exercise aliases, an existing and fresh slot, raw provider paths and scheduled routing. Check a non-area control per machine. |
| Sidecars | Check all **36 × 3 = 108** active role destinations through each machine's resolved metadata and authenticated remote access, including lazy and hidden roles. Verify historical bead, plan, research, agent and attachment reads through supported interfaces. Confirm effective push identity and permissions. |
| Writes and continuity | Observe a normal approved write through the host finalizer and background publication, then read it back from another host. Cover each distinct writer and visibility class. Use a private harmless fixture where needed. Distinguish dry-run negotiation from a real accepted write. No synthetic personal records or public test litter. |
| Convergence | No new duplicate keys, lost claims, stranded outgoing work, changed unrelated remotes or unresolved setup. Repeat after configuration reload and a normal sync cycle. The reconciler's second run proposes zero changes. |

Useful diagnostics include `sase project show +AREA --json`, `sase workspace repair -p AREA -n`, `sase bead doctor` and targeted `sase doctor` checks for GitHub, name collisions, attachment stores, sidecar visibility, primary sidecar dirt and artifact links. Review skipped checks. The visibility diagnostic for private primaries alone cannot catch a mispublished private sidecar of a public primary. Do not apply repairs merely because a warning exists.

## What belongs in life

The linked naming task is about giving the common parent a clearer name and keeping the vault filename configurable. The useful idea to borrow is the **navigation hierarchy**. The parent explains what an area is, offers a few good entry points and sends readers to the work. It need not hold tasks, mirror personal notes, be registered as a SASE area or create another set of sidecars. The naming work can proceed independently.

Here is a candidate for the existing repository's root `README.md` **after the public destinations resolve**. It can land earlier with the current public links and a checked follow-up that canonicalizes them. The example uses the intended final URLs.

```markdown
# Life

A map of the areas I look after and the work I share from them.

An **area** is a responsibility that continues after a project ends.
Development is an area. Fixing a clipboard bug is a project. When the fix
ships, there will still be tools to improve and questions worth writing up.

## Explore

| If you want to… | Start with… |
| --- | --- |
| See where small software projects begin | [Development](https://github.com/bugyi-life/dev) |
| Read the reasoning behind a tool | [Public research by project](https://github.com/bugyi-life/dev--research/blob/main/202612/public_repositories.md) |
| Understand how the work runs | [SASE](https://sase.sh/) |

## How the pieces fit

I track what needs attention in Bob, my private notebook. A SASE project
gives an agent a place to work. For example, I use `+dev` for a development
question that has no dedicated project yet. A change lands in the repository
it improves. A write-up can live alongside it in a companion repository
called a *sidecar*.

That is why you may see both `dev` and `dev--research`. The first explains
the area. The second collects the investigations.

This page lists the parts I share publicly. Personal notes and private work
stay outside the directory.
```

Preserve any intervening work. Check whether the empty remote needs a supported first-commit path before handing it to a normal checkout workflow. Verify the stored commit, rendered default-branch page, mobile reading order, heading hierarchy and every public link as a signed-out visitor. Check links again after transfers. Confirm the public research index remains reachable and that the hub never exposes the operational manifest. Maintain the short list manually as part of future public-area onboarding. GitHub gives a `.github` README precedence over the root README. The organization profile is a separate feature and outside this requirement. See [README display rules](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes) and [organization profiles](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile).

## Recommended solution

**Approve a staged native transfer with a private, restartable reconciliation tool.** Prepare the public hub and close the five registration gaps first. Require privacy and access checks, a verified backup and a quiet canary before expanding to the other six families. Keep existing SASE identities stable, move network ownership, and let new numbered workspaces start clean where the namespace changes. Reserve human attention for genuine credential, access and historical-retention decisions.

A new organization is worthwhile for coherent ownership and navigation if it remains a small, carefully controlled trust boundary. If the goal were only discoverability, the hub alone would deliver that benefit with less risk. Creating mirrors would multiply writers and lose the simplicity of a single repository identity. A simultaneous local rekey would add a second migration to every running system. I would defer either kind of extra work and judge success by the approved ID ledger, **21 successful launches**, verified publication and the public landing page.
