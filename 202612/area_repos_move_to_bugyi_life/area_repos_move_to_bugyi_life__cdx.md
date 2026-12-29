# Moving SASE areas from bbugyi200 to bugyi-life without losing working project tags

Independent assessment · 29 December 2026 · CDX

**Approve the organization move in principle. Verify private access and
rehearse the cutover before the first transfer.** I found seven GitHub-backed areas,
36 live sidecars and two private historical copies. That gives **45 transfers** under my recommended scope.
The public parent repository already exists and is empty. It needs one initial commit.

The move is worthwhile if the organization will be a durable home for these areas, with
a common access policy and a public map. A README alone could provide the map at far
lower cost. The additional benefit of transferring ownership is a clear boundary
between personal project infrastructure and unrelated software. That benefit depends
on keeping the private audience at least as narrow as it is today. GitHub's default
organization permissions deserve the first decision, ahead of any Git changes.

## What counts as all

The replacement request carries forward every requirement from the original task.
Keep working launches from any machine, move every corresponding repository including
sidecars, give the parent an excellent starting README, minimize interruption and
human work, and provide evidence. The prior root-naming decision distinguishes the
configurable parent note from ordinary area and project notes. It gives the public
parent a purpose without requiring a new SASE execution project.

I compared the read-only Bob area catalog and typed notes with enabled and disabled
SASE projects, aliases, configured routes, per-project sidecar inventory and paginated
authenticated GitHub owner metadata. A connector's empty listing disagreed with a
known repository, so I used the authenticated owner and organization APIs for counts.
These are point-in-time findings. Repeat the join before applying anything. Keep the
named private manifest and all machine-level results out of public repositories.

For reproducibility, take `bob areas list -f json` and select area nodes at every
depth. Compare note stems, aliases and overrides to `sase project list --state all --json` on each machine. For matched project keys, collect `kind=sidecar` rows from
`sase repo list --all --json` and deduplicate by actual repository ID. Compare those
rows to all pages of `GET /user/repos?affiliation=owner` for the source owner and
`GET /orgs/bugyi-life/repos` as an authorized owner. Validate a human-reviewed
exception list for additional matches on either side.

| Group | Primaries | Sidecars or copies | Transfers | How to count |
| --- | ---: | ---: | ---: | --- |
| Private areas | 6 | 30 | 36 | Five private roles per area |
| Public development area | 1 | 6 | 7 | Five public sidecars and one private attachment store |
| Historical copies associated with development | 0 | 2 | 2 | Private, outside live SASE inventory |
| **Recommended total** | **7** | **38** | **45** | **39 private, 6 public** |
| Existing public parent | 0 | 0 | 0 | Already belongs to the destination |

- **Why seven?** Bob lists 20 areas, seven at the top level. Six top-level areas
  have matching repositories. One nested area adds a seventh match. Counting only
  direct children would produce the right number with the wrong membership. A note
  without an existing area repository creates no transfer obligation. Preserve its
  existing parent routing.
- **Why 38?** The common roles are agents, beads, plans, research and
  attachments-private. The public area also has attachments. That accounts for
  7 × 5 + 1 = 36 active roles. The source inventory adds two private pre-purge
  copies. Their descriptions require privacy even though the GitHub archived flag is
  false. Include both as cold storage, with no runtime registration, no public links
  and no content mixed back into live history. A policy that prevents either move
  leaves an explicit outstanding item.
- **What I would exclude.** A separate, earlier question considered project notes
  too. The strongest additional match is the explicit route from a project note to
  the public `actstat` project. It adds one primary, six live sidecars and one legacy
  SDD companion. If the wider interpretation is adopted, the revised total is
  **8 primaries + 45 companions = 53 transfers**, subject to a fresh scope check.
  Include the monitoring configuration for that tool if it moves. The area wording favors 45. A linked tool,
  an unrelated registered project, a disabled former name or an orphaned sidecar
  prefix alone is insufficient evidence to transfer anything.
- **Cross-check.** The 45 candidates had distinct GitHub IDs, admin access, no
  forks, no Pages flags and no name conflicts in the destination listing. One default
  branch differs from `main`. Capture each actual branch and SHA. If the inventory
  stays fixed, the destination ends with 46 repositories including the parent. Verify
  exact ID sets as well as counts.

## Findings that change the implementation

### Identity and availability

The target organization and [life](https://github.com/bugyi-life/life) already
exist. I verified an unborn default branch and no tracked files. Initialize that
repository through a first-commit-capable path. Precreating empty repositories for
the 45 transfers would occupy the required destination names.

Only **16 of the required 21 area registrations** were reported launchable.
Five are missing on one machine. In its noninteractive login context, an authenticated
GitHub identity check failed, an onboarding preview could not determine remote
access, and a private area already registered there returned unknown visibility for
all five checked stores. A separate Git SSH credential might still work. Prove
both API and Git access in the actual runner environment. Do not transfer credentials
between machines. Repair authorization locally if required, with human authentication
only where necessary. Confirm that hosting private checkouts there is intended before
materializing them.

The other two environments passed all six private-area synthetic checks each. This
is a useful baseline with limits. The installed
[area checker](https://github.com/bobs-org/sase-bob/blob/54071b50a43cab1e1731b5af1de4841db5253882/src/bob_sase/commands.py#L1500-L1591)
expects private primary, beads, plans, research and agents stores and checks the
optional `attachments` role. It does **not** cover `attachments-private`. Check that
role independently in all seven families. Use an explicit mixed-visibility test for
the public family. The [routing code](https://github.com/bobs-org/sase-bob/blob/54071b50a43cab1e1731b5af1de4841db5253882/src/bob_sase/scan.py#L263-L305)
also explains a potential regression. Enabling a public `+life` project can give
previously unmatched private requests a new destination through their parent chain.
Leave the parent documentation-only and test an unmatched synthetic request.

### Why updating origin or adding the destination again is insufficient

A current-source `sase project add … --check` recognized the existing development
project. The missing destination preview proposed a different storage key and
`dev_1`. Forcing the original display name produced `name_taken` as well as
`not_found`. The preview establishes a collision risk. Repeat it after adapting the
local record. [Onboarding](https://github.com/sase-org/sase-core/blob/a08d086ce59d6156ff266ea64f5d6b1c1898c970/crates/sase_core/src/project_onboarding/matching.rs#L47-L108)
can match an observed origin even when a key differs. Meanwhile, the
[GitHub provider](https://github.com/sase-org/sase-github/blob/412a3b8fd79b6182bbcfed98f7fc8abb7ca167f7/src/sase_github/workspace/refs.py#L40-L150)
uses the registered workspace for a named project and an owner-derived path for an
explicit owner/repository reference. [Artifact lookup](https://github.com/sase-org/sase-core/blob/a08d086ce59d6156ff266ea64f5d6b1c1898c970/crates/sase_core/src/artifact_ref/repository_resolution.rs#L739-L768)
can infer the owner from the key. A passing short tag leaves those paths untested.

I ran a local experiment with a disposable Git directory, synthetic owners, one
sidecar role and the installed [SASE resolver](https://github.com/sase-org/sase/blob/7ede03f5c44be361848132f30bdfda85891c5cfc/src/sase/_linked_repo_identity.py#L35-L194).
There was no network transfer. All seven assertions passed.

| Condition | Observed sidecar owner |
| --- | --- |
| Read the original primary origin | Original |
| Change only the origin and query in the same process | Original, cached |
| Reset identity caches and query an unpinned role | Destination |
| Explicit owner-qualified repository pin | Original |
| Simulate an old stored record for a default role | Original |
| Explicit unpinned role with the same simulated record | Destination |
| Compare old and new SSH URLs with SASE's identity matcher | Different identities |

This matters during a busy week. [Materialization](https://github.com/sase-org/sase/blob/7ede03f5c44be361848132f30bdfda85891c5cfc/src/sase/_linked_repo_workspaces.py#L412-L532)
can refuse a dirty mismatched clone or stage a replacement for a clean one. A real
checkout during this investigation initially failed the free-space check and later
succeeded unchanged. Budget for staged clones and backups before the window. Prefer
verified in-place remote updates wherever the repository ID is unchanged. A clean
working tree alone says nothing about unpublished branches or stashes.

## How I would execute the move

### 1. Prepare and rehearse while work continues

Use one short-lived migration tool with a read-only discovery mode, an approved
manifest, a single writer and a durable private journal outside the moving families.
There is no need to build a generic area hierarchy service. A manifest row needs the
family and role, immutable GitHub ID, exact source and destination, visibility,
default branch, refs, collaborator and integration baseline, live or historical
classification, dependencies, per-machine record and clone inventory, last observation
and next permitted action. Reconcile the union of registries with both GitHub owners.
Require a reason for each excluded match. Detect newly created sidecars on a final
rescan. Never discover work by blindly transferring everything sharing a prefix.

- **Private audience first.** At inspection the destination was on Free with Read
  as its base permission. Verify members, outstanding invitations and installed
  apps again at execution. [Base access](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/setting-base-permissions-for-an-organization)
  applies to future members too. Include setting the base to None in the approved
  scope, then verify effective access for owners, teams, collaborators and apps.
  If the destination must retain wider access, stop before transferring private
  material. Check protected branches, rules, plan entitlements, issue assignments,
  deploy keys, hooks, Actions policies, package access, secrets by name only and any
  required Git LFS checks. Review [app installation scope](https://docs.github.com/en/apps/using-github-apps/reviewing-and-modifying-installed-github-apps)
  and [OIDC subjects](https://docs.github.com/en/actions/reference/security/oidc)
  that name an owner. Never weaken protections silently.
- **Fleet readiness.** Add the destination alongside current entries in the
  chezmoi-managed `github_orgs` list and verify the merged settings everywhere. I
  found the new owner absent and at least one launcher tied to the old checkout
  location. Inventory service paths, linked repositories, workspace registries,
  hidden publisher clones, mirrors and alternates, sidecar records, explicit push
  URLs, Git rewrite rules, provider settings, config trust, caches and generated
  links. Keep unrelated repositories on the personal account. Check actual login
  and service environments. Capture registry diagnostics by exact key. In one
  test the short name yielded a missing-workspace warning while the exact key
  returned a healthy registry.
- **Rehearsal.** In a disposable copy of representative state, test an interrupted
  transfer, stale origin cache, pinned store, existing alias, dirty and ahead-only
  clones, an unavailable machine and a second run. Verify recovery from the
  private backup, including project records, workspace metadata, local-only refs,
  pending publications and agent state. A fresh clone cannot reconstruct all of it.
  Defer the first real move if the test creates a duplicate registration or requires
  discarding state.

### 2. Separate ownership transfer from SASE identity changes

My preferred end state is one canonical destination record per area on every host,
with unchanged short names, aliases, bead IDs and history. **Do the local work one
family at a time, across all machines as a unit.** This keeps unrelated agents
running. A single fleet-wide rewrite or deleting records and onboarding from scratch
would put live claims and unpublished work at risk.

Prepare a narrow, reversible conversion for an existing registration. Use a
reviewable old-to-new mapping for the project key, ProjectSpec and workspace binding,
registry and absolute paths, host-owned stores, active indices, pending jobs and
recovery state. Rehearse with the installed versions. Preserve immutable event
history, historical provenance, local-only work and the existing legacy alias.
Reject an occupied target, unresolved live work, an unexpected origin or any
unmapped operational dependency. Current `sase workspace migrate` changes the
workspace root policy. The installed project CLI has no general owner-transfer
command. [Recovery repair](https://github.com/sase-org/sase/blob/7ede03f5c44be361848132f30bdfda85891c5cfc/src/sase/bead/recovery_rekey.py#L71-L130)
has a much narrower purpose. After retiring the old key everywhere, preview
`sase bead doctor --fix-recovery-identity` only for a diagnosed mismatch. Have
one authorized writer publish the repair, then verify convergence on every host.

If the full conversion cannot be proven during the busy week, **defer that family**
or use a rehearsed temporary bridge with retained local keys, canonical remote URLs
and new owner lookups routed to the same existing record. The bridge must handle
explicit owner references, future registrations and shared recovery identity. A
simple alias cannot establish that. Avoid mixed keys for one shared store. Reserve
ordinary `sase project add` with `--check` then `--no-setup` for truly missing
registrations once the family's canonical key is established. Never use automatic
creation to heal an unreachable remote.

### 3. Transfer and verify a family

1. Start with a quiet private area with the common five roles and no pending work.
   Repeat with other quiet families. Schedule the infrastructure-dependent family
   and the public development family last, separately. A coordinator running inside
   the family it is draining can block its own completion. Run it from an unaffected
   project, including for the final evidence and cleanup.
2. Pause new admissions in that project across the fleet. A project-scoped hold
   covering pending and future work helps, but it expires, can fail open and leaves
   running work alone. Allow claims and finalizers to finish. Check queued work,
   undispatched processes, auto-sync, Bob harvesting, recovery and hidden writers.
   Pausing Bob intake alone leaves harvest running. Verify quiescence immediately
   before each irreversible step and preserve prior pause states. If a writer
   appears, stop and reconcile. Keep the lock and journal independent of a hold.
   Use a bounded timeout that alerts an operator if the family is still split.
3. Take the final snapshot. Move the sidecars serially with the main repository
   last, leaving the primary origin untouched until the whole family is confirmed.
   This avoids asking owner-derived lookups for sidecars that have yet to arrive.
   Treat the two historical copies as a separate private batch. Use GitHub's
   [native transfer](https://docs.github.com/en/repositories/creating-and-managing-repositories/transferring-a-repository)
   with unchanged names. It preserves Git history, issues and pull requests.
   Recreating repositories from mirrors would require separate metadata migration.
4. Record intent before `POST /repos/{owner}/{repo}/transfer` with only
   `new_owner` set to `bugyi-life`. A [202 response](https://docs.github.com/en/rest/repos/repos#transfer-a-repository)
   starts asynchronous work and can contain the old owner. After each request,
   verify the exact destination full name, same numeric ID, visibility, default
   branch and refs. Check effective access. A redirect or a 404 alone proves
   nothing. [Serialize writes, space them by at least a second and honor retry
   headers](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api).
5. Apply the rehearsed local conversion. Retarget the primaries, all materialized
   sidecars including hidden stores, and any independent fetch or push URLs. Keep
   link targets and shared Git object stores valid. Refresh long-lived identity
   caches and affected services in a controlled order. Check `sase repo list`
   and `sase repo init --check` before allowing automatic writers. An unexpected
   create proposal is a stop signal.
6. Release the project's admission hold under observation. Require real, harmless
   launches and a full background publication or sync cycle before proceeding.
   Record actual interruption and use the pilot to estimate later windows. Do not
   promise a fixed downtime from the API request count.

### Failure and restart rules

| Observation on restart | Action |
| --- | --- |
| Same ID already at the exact destination | Skip the POST and verify remaining invariants |
| Source unchanged, target free, no previous intent | Recheck authorization and submit once |
| Lost response, transfer pending or access ambiguous | Reconcile by ID and both owner listings with bounded backoff. Do not blindly resubmit |
| Wrong ID, visibility drift, missing refs or new writers | Contain access, isolate that family, preserve evidence and stop the next batch |
| GitHub succeeded but local conversion failed | Restore local metadata from the verified snapshot as necessary, preserve new work and repair forward against the current owner |

Before a transfer, unwind local preparation and release holds on abort. After one,
treat reversal as a separate reviewed migration. GitHub can retire old names,
clear some assignees and change feature availability. Keep old namespaces vacant
because reuse destroys redirects. Disable any automation that could recreate an old
repository. Never force-push a backup over work that arrived during recovery.

## Evidence required for acceptance

- **Ownership.** All 45 approved IDs at the destination, with six public and
  39 private, no pending transfers or unexplained source leftovers. Compare refs
  before making intentional README or configuration commits. Check historical
  copies independently. Record permission diffs and integration smoke results.
- **Usability.** All 21 area-by-machine cells pass. Record the unique display
  name, alias resolution, intended key, origin, runner identity check, fresh
  workspace, real `+<area>` no-edit launch, clean finalization and release of its
  claim. Use only synthetic prompts. Exercise the legacy alias and a qualified
  destination lookup without creating a second project. Verify a representative
  older bead and artifact still resolve. Compare against pre-existing warnings.
- **Sidecars.** Check 36 active roles on each of three machines, **108 checks**.
  For each, compare the resolved remote, ID and visibility and prove access with
  the runner credential. Confirm expected write rights without manufacturing
  production data. Exercise the normal publication path per family, including
  a hidden writer, and verify the result from another machine. Use the private
  sentinel checks, separate private-attachment probes and the mixed public test.
  A blocked or sleeping machine remains pending.
- **Continuity.** Verify no duplicate jobs, stranded claims, new collision warnings,
  unexpected project suffixes, stale active URLs or recreated old repositories.
  Recheck after scheduled sync. Update maintained links, templates and current
  documentation, including inbound links to development research and its index.
  Test rendered links anonymously. Leave old commits and historical reports intact.
  Store detailed results, pre/post manifests and rollback data privately. Publish
  only counts, approved public links and a short explanation of any gap.

## A starting README for life

Make the first commit small enough to maintain by hand. Use the configured root
name, a sentence about what belongs here, one real public path to follow, and a
privacy boundary. Publish the following example **after** its links resolve
directly. Until then omit the links or use currently verified public destinations.

```markdown
# Life

Life is the starting point for my areas of work. An area is a responsibility
that continues as individual projects come and go. This page is a map of the
parts I share publicly.

**Start with [Development](https://github.com/bugyi-life/dev).** It is where I
work on software and tooling that do not yet have a dedicated project. Explore
[published research](https://github.com/bugyi-life/dev--research) for the
investigations behind that work.

**How the pieces fit together**

My notes describe what needs attention and why. An area repository gives
[SASE](https://github.com/sase-org/sase) a place to work. For example, I use
`+dev` to direct a task to Development. Separate companion repositories hold
plans, work records and research.

I list only public destinations here. Personal notes and private work stay
outside this directory.
```

Use the actual parent-child relationships if more public areas appear. Check the
rendered page signed out, including the linked destinations. Add no public catalog
of private areas, no vault excerpts and no automatic fallback route.

## Requirement adjustments and recommended solution

1. Define “all” as existing area families plus their historical companions. Count
   the two private copies explicitly. Keep the wider project-note interpretation
   as an explicit eight-repository scope expansion.
2. Strengthen “still works” to full coverage, including the five currently missing
   registrations, the privacy checks and actual launches. Limit human intervention
   to the scope and access decisions or genuinely interactive credentials.
3. Replace an assumed single cutover with measured, resumable per-family windows.
   Keep existing GitHub objects, short tags and user history. Initialize only the
   existing public parent README.

**Recommendation.** Prepare the access fixes and rehearsal now. Once they pass,
transfer one quiet family using GitHub's native API, convert its local registrations
together and require the full evidence before repeating. Finish the busy families
last and publish the verified public map. If safe private access or a lossless
identity conversion remains unproven, leave the affected family working under its
current owner and report it as outstanding.
