# How release trains and merge queues work

- **Date:** 2026-12-06
- **Author:** research.80.grk
- **Question:** How do release trains and merge queues work, and what are the best practices for building, using, and keeping them working? Which articles are worth reading next?
- **Recommendation:** Treat the two names as *different layers*, then read in this order: GitHub's 2024 engineering post (they retired an internal "train" for a merge queue), Théophile Onfroy's 2026 explainer (batching, bisection, when a queue pays), and ResortPass's daily-train writeup (cadence, soak, flags, hotfix guards). Graydon Hoare's 2014 "not rocket science" note is the origin story and still the shortest way to get the invariant. Skip SAFe "Agile Release Train" material unless you are adopting SAFe; it is a team-of-teams planning model, not a merge or ship mechanism.

## Method

This report is an independent reading survey, not a product bake-off. Primary sources were fetched in full on 2026-12-06: GitHub's merge-queue engineering post and docs, GitLab merge-train docs and the 2020 "all aboard" post, Mozilla's *Pocket Guide: Shipping Firefox*, ResortPass's daily-train post, Runway's mobile-train guide, Graydon Hoare's Bors note (via secondary quotation; the Dreamwidth original did not load here), Martin Fowler on semantic conflicts, Shopify's 2018 Shipit queue post, Mergify's origin history and 2026 queue guide, Théophile Onfroy's two-part 2026 series, cubic's 2026 GitHub setup guide, Thoughtworks Radar (Sep 2023, Assess), Unleash on high-velocity release management, Paul Hammant's trunk-based-development site, and Dhruva Juloori's InfoQ/QCon talk on Uber SubmitQueue. Vendor comparison pages and SEO "merge queue software" roundups were used only to locate primary writing, then discarded.

Bob vault `ref/` was checked for every candidate URL below. Library check: 0 of 31 candidate articles already in your library (0 finished). Two SASE agent-report notes (`How GitHub's native merge queue works`, `Do sase agents have to start creating PRs to use a GitHub merge queue?`) are a *topic-interest* signal that you have already seen a GitHub-native primer; they are not the articles themselves. This list therefore starts *after* that primer.

Taste used as a filter: builder-level engineering writing, CI at scale, and operating stories with numbers and failure modes. Marketing pages, SAFe process catalogs, and academic papers that only restate the same algorithm were dropped. Papers had a higher bar than articles; only Uber's 2019 EuroSys paper is named, and only as an optional follow-on to the InfoQ talk.

## Three names, three jobs

"Release train" and "merge queue" get used as if they were synonyms. They are not. GitLab even named its merge queue a *merge train*, which is the main source of the collision. Three distinct jobs share the vocabulary.

**1. A merge queue (GitHub) / merge train (GitLab)** sits between "this pull request is approved" and "this commit is on `main`." It rebases or merges each change onto the *future* tip of the target branch — current `main` plus everything already ahead in line — reruns the required checks on that combination, and only then fast-forwards `main`. GitHub's docs state the job in one sentence: the queue gives the same protection as "require branches to be up to date before merging," without making every author rebase and wait by hand. GitLab's docs state the failure mode the queue exists to close: two merge requests can each pass a pipeline against the target branch alone, then break the target when both land.

**2. A product release train** is a *shipping cadence*. A version, channel, or environment snapshot leaves on a fixed clock. Features that miss the cut wait for the next train, or they board dark behind a flag. Mozilla still describes Firefox this way: Nightly, Beta, and Release are trains on `firefox-main` → `firefox-beta` → `firefox-release`, with a two-week merge cadence as of the current pocket guide. Mobile teams use the same metaphor because App Store / Play review makes "deploy every merge" expensive. ResortPass uses it for a daily staging pin and a next-day production tick.

**3. An Agile Release Train (ART)** is a SAFe construct: a long-lived team of teams around a value stream, with Program Increments and a Release Train Engineer. It is an org-design pattern. It does not serialize git merges and it does not, by itself, keep `main` green. This report does not recommend ART reading unless you are already in a SAFe adoption.

GitHub itself used "trains" for a fourth, now-retired, meaning: a special pull request that bundled many passenger PRs, was deployed *before* merge, and was shepherded by a human conductor. That is the system they replaced with merge queue. If you only read one piece in this whole survey, read that post, because it is the rare document that uses both words as an operator who lived through the switch.

## The problem a queue exists to close

The failure is older than GitHub's product. Martin Fowler called it a **semantic conflict** in 2011: two changes merge cleanly as text and still change program behavior. His example is the one every queue vendor now draws. Engineer A renames `clcBl` to `calculateBill` and updates every caller. Engineer B, on another branch, adds a new call to the old name. Git reports no conflict. CI was green on each branch against an older `main`. Combined, the program is wrong. A method rename at least fails to compile in a statically typed language. Extracting a side effect into `notifyAccounting` and updating callers is subtler: B's new call still compiles and silently skips accounting.

Theopnv (2026) calls the growing distance between a PR's merge base and current `main` **merge skew**. Require-up-to-date-before-merge closes skew for *one* PR at a time. The moment two authors both update, both go green, and both click merge, the second still races. A merge queue is "require up to date" plus serialization the forge runs for you.

Graydon Hoare, writing about Bors in 2014, quoted Ben Elliston's rule:

> The Not Rocket Science Rule Of Software Engineering: automatically maintain a repository of code that always passes all the tests.

Bors did that by building a *temporary integration revision* that extended the integration branch by the proposed changes, testing *that*, and advancing the integration branch only if the tests passed. Failure discarded the integration revision and left a comment. Main was never the thing you tested after the fact. That is still the whole design.

![Why can two green pull requests still break main?](merge_skew_vs_queue__grk.png)

*Figure 1. Direct merges test each pull request against an old main, so a rename and a new caller can both be green and still break the branch. A merge queue tests B against main-plus-A and ejects B; main never takes the combination. Rendered size 648×417 px; PDF fit 100%. Mermaid CLI 12.0.0.*

```mermaid
---
title: "Why can two green pull requests still break main?"
accTitle: "Merge skew versus a merge queue"
accDescr: "Without a queue, two pull requests that each pass CI against an old main can break main together. A merge queue tests the future combined state and ejects the failing change."
config:
  layout: dagre
  flowchart:
    rankSpacing: 12
    nodeSpacing: 16
    wrappingWidth: 240
---
flowchart TD
  subgraph WITHOUT["Without a queue"]
    direction TB
    PA["`**PR A green**<br/>renames getUser`"]
    PB["`**PR B green**<br/>adds getUser call`"]
    BR["`**main broken**`"]
    PA -->|"merge"| BR
    PB -->|"merge"| BR
  end
  subgraph WITH["With a merge queue"]
    direction TB
    QA["`**Queue tests A**<br/>on current main`"]
    QB["`**Queue tests B**<br/>on main plus A`"]
    GR["`**main stays green**`"]
    QA -->|"A passes, merges"| QB
    QB -->|"B fails, leaves"| GR
  end
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class PA,PB,QA,QB focus
  class BR risk
  class GR outcome
  style WITHOUT fill:none,stroke:#C0392B
  style WITH fill:none,stroke:#2E7D4F
```

Thoughtworks' September 2023 Radar put GitHub merge queue in **Assess** for a related reason: even when a team is stuck with long-lived feature branches and manual review, a queue "simulates trunk-based development" by testing incoming PRs in merge order on a special branch before they land. Paul Hammant's trunk-based-development site is blunter about the scaled case: once commit rate is high, "super-scaled is merge/patch queues of course."

## How a merge queue actually runs

Every serious implementation does the same four steps. Names differ; the graph does not.

1. **Admit.** The change is approved, required PR-level checks have passed, and someone with write access (or auto-merge) enqueues it. GitHub's button becomes "Merge when ready." GitLab's "Merge" / "Set to auto-merge" starts a train or joins the one already running.
2. **Build a speculative commit.** GitHub creates a temporary branch under `gh-readonly-queue/{base_branch}` and fires a `merge_group` event with activity type `checks_requested`. GitLab builds a merge-train ref that already contains every merge request ahead. Bors used a staging / `auto` branch. The SHA of this commit is *not* the pull request's SHA. That is why CI that only listens to `pull_request` or `push` on the author's branch is silent in the queue, and why GitHub's docs warn that missing `merge_group` is the number-one setup failure: required checks never report, the queue times out, the PR is kicked.
3. **Run the required checks on that commit.** This is "queue CI," often a second, more expensive suite than PR CI.
4. **Fast-forward or eject.** If the checks pass, the forge merges with the configured method (merge commit, squash, rebase). If they fail, or the change conflicts with the base, the entry leaves the queue and everything behind it is rebuilt without it. Main is not touched by the failure.

GitHub documents the optimistic-merge trick that makes this fast enough to use. With PRs #101 and #102 queued, the temporary branch for #102 already contains #101. When *that* group goes green, GitHub merges the #102 branch and both land, because #101 is already in its history. GitLab's 2020 post describes the same idea as parallel pipelines "under the assumption that everything is going to pass." If MR B fails, B is removed, C's pipeline is canceled, and a new pipeline starts for A+C without B.

GitHub's knobs that actually matter, from the docs and from cubic's 2026 setup guide:

| Setting | What it buys | What it costs |
| --- | --- | --- |
| Build concurrency (1–100) | How many merge groups run CI at once | Higher clears the line faster and wastes more CI when an entry ahead fails |
| Maximum PRs to merge | Caps how much lands in one deploy | Needed if a merge *is* a deploy |
| Minimum PRs to merge + wait | Batches *merges*, not CI runs | GitHub is explicit: merge limits "do not combine `merge_group` builds" |
| Only merge non-failing PRs | Every entry must pass its own checks | Turning this off is GitHub's flake escape hatch: a group can land if the *last* PR's combined run passed |
| Status check timeout | Bound a stuck provider | Too short ejects healthy slow builds |
| Jump to the front | Hotfix latency | Rebuilds every in-progress group; GitHub warns that heavy use slows the branch |

GitLab's extra operational facts, from current docs: merge trains require merged-results pipelines; default parallelism is 20 pipelines per train (configurable, minimum 1); extra MRs wait; a failed train pipeline cannot be retried in place because the merged result is stale — you re-add the MR and get a new pipeline; **Merge immediately** cancels the rest of the train and restarts it with the hotfix already on the target, which is why GitLab now offers *enforcement* levels that hide that button. GitLab 16.5+ added fast-forward support, which matters because a strict fast-forward world otherwise rebases and re-runs CI every time `main` moves.

Two-step CI is the practical pattern cubic and Mergify both describe: cheap checks (`lint`, unit, types) on `pull_request`; the slow suite only on `merge_group`. Authors see cheap failures fast. The queue pays for E2E once, on the combination that will actually land. The cost is that an E2E failure shows up later, ejects the PR, and rebuilds everyone behind it — so that suite has to be the stable one.

## A short history, because the design is the history

Mergify's September 2025 origin piece is the best single narrative, even though it is a vendor post. The sequence is:

- Early 2000s: Ben Elliston's cron-and-repos system that kept a known-good branch.
- 2013: Graydon Hoare's **Bors** for Rust, against Buildbot + GitHub.
- 2014–15: Barosl Lee's **Homu**, language-agnostic; `homu.io` as a hosted service, later abandoned.
- Parallel in other forges: OpenStack **Zuul** on Gerrit; Kubernetes **Prow/Tide**.
- ~2017: Michael Howell's **Bors-NG**, the open successor; Palantir **Bulldozer**; Uber **SubmitQueue**; Strava **Butler**.
- 2018: Shopify **Shipit** merge queue; Mergify as a product.
- 2019: **Kodiak**; GitLab **Merge Trains** in 12.0.
- 2020: GitHub internal rewrite of their conductor-and-passengers "trains" begins.
- 2023: GitHub merge queue public beta, then GA (July). Bors-NG's public service is deprecated in favor of it.

Shopify's 2018 post is still worth reading for a reason the later SaaS posts skip. Their queue was not only a CI gate. Shipit already knew when `master` was red, when an incident freeze was on, and when the undeployed batch was too large ("backlogged"). The queue refused to merge into a trunk that was unsafe to *deploy*, and it later learned to mark reverted-but-not-yet-deployed commits as unsafe so a rollback did not get redeployed as "the next batch." Over 90% of PRs to their core Rails monolith went through it. The lesson that survives the tooling: a merge queue is more useful when it is coupled to the *deploy* ledger, not only to git.

Uber is the existence proof that the naive serial queue dies at monorepo scale. Juloori's QCon/InfoQ talk (recorded 2025, published on InfoQ 2026-10-01) is the accessible version. Before SubmitQueue, a week of iOS mainline in the 2019 paper was green only 52% of the time. SubmitQueue gives developers the *illusion* of a single queue, then behind the curtain: conflict analysis against the build graph (independent targets land in parallel), a speculation tree of possible futures, and ML models that predict success (~97%) and build time (MAPE 5–7%) so CI is spent on the nodes you will actually need. "Bypass large diffs" lets a small change land once every speculative build that contains it agrees, even if a huge change ahead is still running — commutative landing. After that rollout they report 53% less CI resource, 45% less CPU, 37% faster land times. The 2019 EuroSys paper, *Keeping Master Green at Scale*, is the original writeup; it is a systems paper. Read the talk first.

Theopnv's rule of thumb for everyone who is *not* Uber: use a queue when PR arrival rate approaches the serial ceiling of your CI (his toy model: a 30-minute suite is ~16 PRs per 8-hour day). Below that, rebase-before-merge is enough and a queue is ceremony.

## How to scale a queue without entering a death spiral

A serial queue that retests each PR is correct and slow. Four upgrades show up in every 2025–2026 writeup that is worth reading.

**Batching plus bisection.** Test N PRs as one commit. Green: merge all of them for one CI run. Red: split the batch, find the culprit, eject, re-run the rest. Theopnv's simplified expected-run formula, assuming one culprit:

```
E[runs] ≈ 1 + [1 − (1−p)^N] × (log₂(N) + 1)
```

At p = 5% and N = 8, about 0.29 runs per PR (3.4× cheaper). At p = 50% the saving collapses. Keep `N × p < 1` so a batch usually contains fewer than one bad PR; at 5% failure that is N ≈ 20, at 20% it is N ≈ 5. Adaptive batch size — small when the queue is empty, larger when it is deep and recent p is low — is the mature behavior. Flakes tax this hard: an innocent ejection forces extra runs and erases the saving, which is why flake quarantine belongs in the queue, not in a side spreadsheet.

GitHub's native queue still does not really *bisect*. It forms merge groups and rebuilds on failure. Dedicated queues (Mergify, Trunk, Aviator, Graphite) sell batching-with-bisection as the reason to leave the native queue. Mergify's 2026 "State of Merge Queues" report, on 153k merges across ~160 real-queue teams, says 94% of private merges still go one PR at a time. Treat that number as vendor-shaped, but the direction matches every independent explainer: batching is the unused lever.

**Speculative / parallel checks.** Test B against "A will pass" *while* A is still running, and optionally against "A will fail." Uber spends extra CI (they quote 40–65% of builds terminated early) to buy latency. GitHub's build concurrency is the lightweight version of the same idea.

**Parallel queues by scope.** A CSS change should not wait behind a migration. Mergify, Trunk, and Aviator all partition by directory, team, or build-graph targets (Bazel, Nx, Pants). Cross-scope PRs take the union of lanes. The design rule from Mergify's parallel-queues guide: start with two or three coarse partitions; one popular shared scope (`libs/common`) collapses the whole system back to a single line.

**Priorities and escape hatches, used rarely.** Hotfixes need a front-of-line. GitHub, GitLab, and every SaaS queue offer one. GitHub warns that jumping rebuilds the graph. GitLab warns that "merge immediately" restarts the train. Theopnv's cultural warning is the one that ages well: if skip-the-queue becomes normal, people stop trusting the queue. GitLab's 2026 enforcement levels exist because that is what happened.

**The death spiral.** Above some failure rate, batches never go green, bisections never finish, and the queue grows faster than it lands. Theopnv's prescription is smaller N *and* a lower p: better presubmit, smaller PRs, fewer flakes. CI duration is the other term in the capacity equation. A merge queue does not make a 40-minute suite fast; it makes a 40-minute suite *serialize correctly*. Agent-authored PR volume is the 2026 pressure. Juloori's talk frames "an army of agents concurrently committing" as the same green-mainline problem at higher arrival rate. Qodo's 2026 glossary adds the review-side warning: a queue should merge only what is still the change that was reviewed.

What to measure, from theopnv, GitHub's own DX surveys, and ResortPass's "where is my PR" dashboard:

- PR arrival rate vs serial CI ceiling (the go/no-go for adopting a queue)
- Time-to-land p50 / p95
- Batch failure rate and mean bisection depth
- Ejection rate, and *innocent* ejection rate (flake proxy)
- Queue depth over the day
- How often humans jump or bypass
- Subjective "I know where my change is" — GitHub's surveys called deployment the most painful part of the job until the queue replaced trains; ResortPass's most common Slack question after cutover was "where is my PR"

## How a release train actually runs

A product train fixes *time* and lets *scope* slip. Runway's mobile guide is the cleanest statement of the metaphor: the train leaves at a scheduled time; features are passengers; a miss waits for the next one. Three stages:

1. **Cut / freeze.** Branch or pin what will ship. After the cut, only critical fixes join that version.
2. **Test / soak.** QA, dogfood, staging, or a beta channel. Firefox Beta is three builds a week for two weeks. ResortPass soaks a staging pin for 24 hours.
3. **Release.** Store submit, staged rollout, or production tick. Incomplete work is not a reason to hold the train if it can stay dark.

Mozilla's pocket guide is the canonical large-product version, updated for the two-week cadence (Nightly every 12 hours from `firefox-main`; merge to beta every two weeks; Release every two weeks at the end of beta; a planned dot release a week after go-live). Two practices make a train survivable at that pace:

- **Ride the trains** is the default. Uplift (cherry-pick to beta or release off-cycle) is the exception, judged by Relman on patch size, bake time, QA, and whether a pref-off is safer than a fix. With a two-week train, "can it wait one cycle?" is a real question, and the guide says the answer is usually yes.
- **Prefs / Nimbus** decouple "code is in the binary" from "users see it." Experimental work can be on for Nightly, off for Release. A pref flip can mitigate an incident without a dot release. "Train-hop" is Mozilla's extra hatch: a built-in addon (New Tab, WebCompat) shipped as an XPI off-train.

Runway's mobile-specific advice, which generalizes:

- Pick a cadence from velocity data, then experiment (monthly → two-week is the usual first trial).
- Automate the cut, archive, and store submit. Frequency without automation is how trains become misery.
- Feature flags plus a *date when the flag will flip* restore the visibility that feature-based releases had for PMs and marketing.
- Quality is the constraint on cadence. Studies Runway cites correlate frequent updates with ratings only when the updates are good. A train that ships bugs twice as often is not a better train.

ResortPass (September 2026) is the best *operating* story in this survey, because they document what they designed and what they learned live:

- They killed gitflow's three environment branches. One `main`. Merge deploys nothing; it boards the next train.
- 11:00 weekdays, every service deploys `main` to staging and writes a **pin**. Production (Mon–Thu) ships the most recent pin that has soaked ≥ 24 hours. Friday has no production tick, so Friday's pin soaks the weekend.
- The pin is a ledger, not "whatever is on staging." Manual staging deploys do not write pins, so they cannot accidentally promote.
- Feature flags had to exist *before* the train carried traffic. Without them, one unready PR stops everyone else's code, which is the failure mode gitflow was papering over by holding PRs off `release`.
- Guards they added after incidents: ancestry check so a production hotfix is not undone by the next tick; GitHub PR lookup because squash-merge destroys git ancestry; a holiday calendar; staging failure must not block *yesterday's* good pin; EventBridge instead of GitHub's drifting `schedule:` clock.
- Hotfix is a normal PR plus one command, announced in Slack. Rollback is retagging an image already in the registry (30–60 seconds), not a 40-minute rebuild.
- Golden-path tests after staging can pause the train. Nightly regression is advisory until a test has proven stable enough to join the golden set.
- Rollout order: smallest service, then the two highest-volume repos, then the rest. The dashboard should have shipped with the pilot.

They are explicit that a daily batch with a soak is a choice: most of the value of continuous deployment, less CI spend on "every dependency bump is a production deploy." Two of their services are now trialling a second daily window.

Unleash's September 2026 release-management piece is the counterweight. Rigid trains that force every team to the slowest component are what high-velocity orgs grow *out of*. The replacement is not chaos; it is **deploy ≠ release**: flags, canaries, rings, automatic halt on golden-signal regression, and a retirement policy for release toggles (days to weeks, then delete). DORA metrics, not "we hit the Thursday slot," are the scoreboard. A train still makes sense when a store, a regulator, a shared mobile binary, or a human soak is a real constraint. It is a bad default for a fleet of independently deployable services that already have flags and instant rollback.

## How a queue and a train fit together

They compose. They do not substitute.

![Where do a merge queue and a release train sit?](queue_then_train__grk.png)

*Figure 2. A merge queue is the landing gate on a busy trunk. A release train is an optional later cadence for a pinned snapshot. Feature flags are what let unfinished work ride either path without holding everyone else. Rendered size 457×698 px; PDF fit 100%. Mermaid CLI 12.0.0.*

```mermaid
---
title: "Where do a merge queue and a release train sit?"
accTitle: "Merge queue then release train"
accDescr: "A merge queue lands changes on a green trunk. A release train later ships a pinned snapshot. Feature flags let unfinished work ride the train dark."
config:
  layout: dagre
  flowchart:
    rankSpacing: 14
    nodeSpacing: 18
    wrappingWidth: 240
---
flowchart TD
  PR["`**Approved PR**`"]
  Q{{"`**Busy trunk?**`"}}
  MQ["`**Merge queue**<br/>test future main`"]
  LAND["`**Land on trunk**`"]
  R{{"`**Need a cadence?**`"}}
  TRAIN["`**Release train**<br/>cut, soak, ship`"]
  CD["`**Deploy each merge**`"]
  FLAG["`**Feature flags**<br/>release later`"]
  PR --> Q
  Q -->|Yes| MQ
  Q -->|No| LAND
  MQ --> LAND
  LAND --> R
  R -->|Mobile, browsers, soak| TRAIN
  R -->|On-demand deploys| CD
  TRAIN --> FLAG
  CD --> FLAG
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class PR,MQ,TRAIN focus
  class Q,R decision
  class LAND,CD,FLAG outcome
```

GitHub's internal history is the cautionary tale about *using a train as a merge queue*. Their 2016 "trains" grouped up to 15 PRs, deployed that group before merging, and needed a conductor. Large trains derailed (conflicts, a passenger pulling out, a deploy issue). Wait times hit 8+ hours and then the change was removed. DX surveys rated deployment the most painful part of the job. Merge queue became the single entry point, dynamically grouped candidates, dropped the ChatOps, and cut average wait 33% while doubling monthly PR volume into the big monorepo (500 engineers, 2,500 PRs/month). They now ship groups of 30+ when they need to. The train-as-batch-of-merges was the wrong layer; the queue is the merge layer, and deploy grouping is a *setting on the queue* (max PRs to merge) plus a deploy pipeline.

Theopnv's companion post (July 2026) is the other framing worth keeping: **zero-gap** (nothing lands until it is green — queues, Bors, GitHub) versus **trailing-gap** (land fast, bisect and revert — Google's postsubmit Continuous Build at 50k changes/day). A merge queue is how you scale zero-gap. A release train with a soak is a mild trailing-gap at the *deploy* layer: trunk can be green and still wait a day in staging. ResortPass is exactly that hybrid. Google-scale trailing-gap on *main itself* needs blameless revert, culprit-finding, and production monitoring that most teams do not have. Start zero-gap on merge; add a train only for a constraint the queue cannot absorb (store review, regulated freeze windows, "we want a human night of soak").

## Best practices

### Building

- **Do not write a queue.** Bors, Homu, Kodiak, and Bors-NG exist as history. GitHub and GitLab now ship the primitive. Build-your-own shows up in Mergify's August 2026 post as "a weekend prototype and a multi-year maintenance commitment." SubmitQueue is a platform team. You are not Uber until the native queue's serial CI bill or monorepo wait is a measured problem.
- **Wire CI to the speculative ref before you enable the gate.** GitHub: add `merge_group` (and `types: [checks_requested]`) to every workflow that produces a *required* check, including org-required ones. Third-party CI: trigger on `gh-readonly-queue/{base}`. GitLab: merged-results pipelines must already work. This is the setup bug that makes the queue look broken.
- **Turn on the native queue first**, on the busiest branch, with concurrency of 1–3, "only merge non-failing" on, and a timeout above your slowest healthy build. Raise concurrency after you watch a week of rebuilds.
- **Split CI.** PR: lint, unit, types. Queue: integration / E2E. Do not make a pull-request-title linter a required check unless you skip it on `merge_group` (`if: github.event_name == 'pull_request'`; skipped required jobs report success).
- **If you later leave the native queue**, the reasons that hold up in independent writing are: you need batching with bisection, parallel scopes on a monorepo, stack-aware landing, or flake quarantine. Graphite if you already stack. Trunk if flakes are the pain. Mergify if you want one policy surface. Aviator if you want the cheapest dedicated queue. GitLab users stay on merge trains; the third-party market is GitHub-shaped.
- **A train is a scheduler plus a pin plus flags**, not a set of long-lived environment branches. ResortPass's failure mode was gitflow. Firefox's success mode is channels plus prefs. Build the flag service before the first train carries traffic.

### Using

- **Short-lived branches, small PRs, trunk-based.** Fowler's semantic-conflict cure was "merge in hours, not days" and self-testing code. A queue makes late merge *correct*; it does not make a week-old branch cheap. Hammant: feature branches for review are fine if they are the product of one workstation and die quickly.
- **Flags for anything that cannot be user-visible on the next train.** Otherwise you will hold the train or skip the queue. Fowler's feature-toggle essay still applies: release toggles are the last choice after breaking the work down; they are also what makes a fixed cadence possible.
- **The queue is not code review.** Qodo's 2026 note is right: agents make this sharper. Re-check that the SHA you enqueue is still the SHA that was approved.
- **Jump and bypass are incident tools.** Publish when they are allowed (hotfix, security, train-is-stuck). GitLab's "merge immediately without restarting the train" is an experiment that *skips* verification against the rest of the train — docs call out the incompatibility risk. Use it for docs and skip-CI-safe changes, not for logic.
- **Show the line.** GitHub: Branches page, or the merge-queue link on the PR. GitLab: Merge trains view. ResortPass: a dashboard that takes a PR number and names the staging day and the production day. "Where is my PR" is the support load.

### Keeping them working

- **Treat flakes as a queue outage.** One false red ejects a PR and rebuilds every group on top of it. GitHub's "only merge non-failing" off is a temporary analgesic. Quarantine, retry-in-job, and promoting tests to the golden set only after they are stable (ResortPass) are the actual fix.
- **Watch p, not just duration.** If batch failure rate climbs, shrink N, then go fix the tests and the PR size. A queue whose innocent-ejection rate is high is lying to you about capacity.
- **Hotfix and squash are where trains derail.** ResortPass's squash-merge hole (ancestry check saw a production commit that was not an ancestor of `main` and thought it was safe to overwrite) is the kind of bug you only find live. Start the train on a low-traffic service.
- **Do not couple "today's staging failed" to "yesterday's pin cannot ship."** That was ResortPass's inverted GitHub Actions `needs:` bug. Each tick should promote the pin that already soaked.
- **Clocks drift.** GitHub scheduled workflows are late. If the train *is* the SLA, drive it from a real scheduler.
- **Freeze windows need a calendar**, including the day *before* a holiday, for the same reason you skip Friday production.
- **Agent volume.** If arrival rate jumps 40% in a quarter, the queue stays green and wait time explodes (this is the 2026 Uber anecdote in secondary coverage: 90 PRs/hour at 30 min p95 became 130/hour at 3–4 hours). The response in that writeup was admission control for expensive diffs, a delay queue so authors submit once, and looser conflict analysis so independent work parallelizes. You will feel this as "the queue is slow" when it is actually "the arrival rate beat CI."
- **Delete release flags.** Unleash: a release toggle at 100% for more than a few weeks is debt. Mozilla can keep channel prefs forever; your `enable_new_checkout` cannot.

## Ranked reading list

Read 1–3 in order. They are complementary: GitHub's operating story (trains *versus* queue), a 2026 independent explainer of queue mechanics, and a 2026 independent explainer of a daily product train. 4–8 fill origin, setup, and the two classic product-train domains (browsers, mobile). 9–12 are worth it if you are implementing. Everything after that is optional.

### Start here

1. **[How GitHub uses merge queue to ship hundreds of changes every day](https://blog.github.com/engineering/engineering-principles/how-github-uses-merge-queue-to-ship-hundreds-of-changes-every-day/)** — GitHub Engineering, 6 Mar 2024. The one article that uses both words as a team that ran trains (conductor, passengers, deploy-before-merge, 15-PR derailments, 8-hour waits) and replaced them with a queue. Numbers: 30k+ PRs and 4.5M CI runs before GA; 500 engineers / 2,500 PRs/month in the big monorepo; 33% shorter wait. Pair with the [GA announcement](https://blog.github.com/news-insights/product-news/github-merge-queue-is-generally-available/) (Block quote on post-merge failures "practically eliminated") if you want the product-facing version.

2. **[Merge queues explained: batching, bisection and when to use one](https://theopnv.com/blog/2026/08/merge-queues/)** — Théophile Onfroy, 16 Aug 2026. Best non-vendor 2026 explainer. Not-rocket-science → merge skew → batching math (`N × p < 1`) → parallel scopes → speculative checks → death spiral → what to measure → build vs buy. Credits Mergify / Trunk / Graphite blogs honestly. Read [part 1](https://theopnv.com/blog/2026/07/blocking-vs-chasing-failures/) (*Keep main green: two CI pipeline strategies*) right after it: zero-gap vs trailing-gap, DORA, Google's "true head / green head," when *not* to queue.

3. **[How We Ship: The Daily Release Train](https://www.resortpass.com/engineering/articles/how-we-ship-the-daily-release-train)** — Chris, ResortPass Engineering, 3 Sep 2026. Best recent operating manual for a *product* train. One `main`, daily staging pin, 24-hour soak, flags as a prerequisite, hotfix/rollback, golden tests, the squash-merge and holiday bugs, "start with the people," "the dashboard should have shipped with the pilot." This is what "keeping a train working" looks like in a shop that is not Mozilla.

### Origin and mechanism

4. **[technicalities: "not rocket science" (the story of monotone and bors)](https://graydon2.dreamwidth.org/1597.html)** — Graydon Hoare, 2 Feb 2014 (also [livejournal](https://graydon.livejournal.com/186550.html)). Fifteen minutes. The invariant, the temporary integration revision, why it is tedious to do by hand. Everything since is an optimization of this script.

5. **[Semantic Conflict](https://martinfowler.com/bliki/SemanticConflict.html)** — Martin Fowler, 4 Aug 2011. The rename / extract-side-effect examples. Why better merge tools do not save you. Self-testing code and merge-in-hours as the real mitigations. Short enough to read before the queue docs.

6. **[GitHub merge queue: how it works and how to set it up](https://www.cubic.dev/blog/github-merge-queue)** — Alex Mercer, cubic, 16 Oct 2026. The practical GitHub piece that the official docs almost are. `merge_group` workflow you can copy, settings table, stacked-PR behavior (GA 6 Oct 2026: a stack enters as one merge group), skipped-but-required checks, jump-the-queue rebuilds, auto-merge vs queue. Use this when you turn it on. Keep [GitHub's own docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) open as the spec.

### Product trains

7. **[Pocket Guide: Shipping Firefox](https://firefox-source-docs.mozilla.org/contributing/pocket-guide-shipping-firefox.html)** — Mozilla, current (fetched 2026-12-06; ~15 min). How a real two-week train works: channels, merge day, string freeze, Relman, prefs/Nimbus, uplift rules, train-hop addons, chemspills. This is the adult version of "the train leaves Thursday."

8. **[How to build the perfect mobile release train](https://www.runway.team/blog/how-to-build-the-perfect-mobile-release-train)** — Runway, 22 Oct 2024. Cadence from velocity data, automate the cut, flags plus a launch date so PMs can see the train, quality as the limiter. Pair with their older [feature-based vs release train](https://www.runway.team/blog/mobile-releases-feature-based-or-release-train) if you need the strategy contrast. Vendor, but the advice is the standard mobile one.

### If you are implementing

9. **[How starting merge trains improve efficiency for DevOps](https://about.gitlab.com/blog/all-aboard-merge-trains/)** — Orit Golowinski, GitLab, 30 Jan 2020, plus current **[Merge trains](https://docs.gitlab.com/ci/pipelines/merge_trains/)** docs. Speculative parallel pipelines, what happens when B fails, why "merge immediately" is expensive, concurrency tuning, enforcement. Read this instead of a GitHub-vs-GitLab listicle.

10. **[The Origin Story of Merge Queues](https://mergify.com/blog/the-origin-story-of-merge-queues)** — Julien Danjou, 10 Sep 2025. Bors → Homu → Bors-NG → Bulldozer / Kodiak / Mergify → GitLab trains → GitHub native. Use it as a map. Then stop; the rest of the Mergify site is a product.

11. **[Introducing the Merge Queue](https://shopify.engineering/introducing-the-merge-queue)** — Darren Worrall, 8 Jun 2018. Queue as a *deploy-pipeline* control: freeze when CI is red, when an incident is on, when the undeployed batch is too big; gray out the big green Merge button; reject stale branches; auto-wait for CI; revert detection so a rolled-back commit is not redeployed. 90%+ adoption on the monolith. This is the "queue plus Shipit" design GitHub later rebuilt internally.

12. **[Release Management Best Practices for High-Velocity Teams](https://www.getunleash.io/blog/release-management-best-practices-for-high-velocity-teams)** — Alex Casalboni, Unleash, 26 Sep 2026. When you should *stop* using a rigid train: deploy ≠ release, canaries and rings, halt on golden signals, toggle debt, DORA. Read after ResortPass so you do not cargo-cult a daily train onto a fleet that should just deploy.

### Optional, still good

13. **[Keeping the Mainline Green across Diverse Language Monorepos](https://www.infoq.com/presentations/mergequeue/)** — Dhruva Juloori, QCon SF 2025 / InfoQ 1 Oct 2026. Transcript is enough. Speculation trees, conflict analysis, bypassing large diffs, 53% CI drop. **Do not start with** [Keeping Master Green at Scale](https://www.masoud.io/docs/eurosys19.pdf) (EuroSys 2019); it is the same system as a paper. The talk is the useful one. The paper is a follow-on if you want the original evaluation (iOS mainline green 52% of a week before SubmitQueue).

14. **[GitHub merge queue](https://www.thoughtworks.com/en-au/radar/tools/github-merge-queue)** — Thoughtworks Radar, Sep 2023, Assess. One-page framing: queue as a way to fake trunk-based development when the client still has long-lived PRs. Then go to [trunkbaseddevelopment.com](https://trunkbaseddevelopment.com/) if you want the branching-model backbone (Hammant names merge queues as the scaled form).

15. **[State of Merge Queues 2026](https://mergify.com/reports/state-of-merge-queues-2026)** — Mergify, 27 Jul 2026. One vendor's 153k merges: broken-main rate 0.8% at 2–5 engineers, 12.5% at 40+; private 4.5× open source; AI-assisted PRs associated with *fewer* broken batches (observational); 94% still not batching. Useful as a "when does the curve bend" chart. Discount the product pull.

16. **[Comparing the GitHub merge queue, GitLab merge train, and Graphite Merge Queue](https://www.graphite.com/guides/merge-queue-comparison-github-gitlab-graphite)** — Greg Foster, Graphite. Fine as a three-column cheat sheet (native vs native vs stack-aware). Graphite does not batch on GitHub native; GitLab is the mature native; Graphite wins if you already stack. Do not use it as the only comparison you read.

### Papers (higher bar — one optional)

The EuroSys 2019 SubmitQueue paper is the only paper I would put on a non-specialist's list, and only after item 13. ICSE 2025 *CI at Scale: Lean, Green and Fast* (same group) is a further optimization paper; skip it unless you are building a speculation engine. *Software Engineering at Google*, chapter on Continuous Integration (Rachel Tannenbaum / the "true head vs green head" discussion Onfroy cites), is the right book chapter if you want Google's trailing-gap model; it is a book, not an article.

### What I would not bother with

- SAFe ART explainers (Tempo, LeanWisdom, etc.). Wrong object.
- iTechGuides / "26 best merge queue tools" SEO tables. They confuse GitHub's feature with a priced product and invent scores.
- Mergify/Trunk/Aviator *comparison* landing pages beyond a single read of origin + state report. They converge on the same feature matrix.
- GitHub's merge-queue docs as *reading*. They are a manual. Item 6 is the readable version.

## Library check and capture

Library check: 0 of 31 candidate articles already in your library (0 finished). Two SASE agent-report notes on GitHub's native merge queue are topic-interest only.

If you want these in Bob, the first wave is:

```text
bob ref create https://blog.github.com/engineering/engineering-principles/how-github-uses-merge-queue-to-ship-hundreds-of-changes-every-day/ -L
bob ref create https://theopnv.com/blog/2026/08/merge-queues/ -L
bob ref create https://theopnv.com/blog/2026/07/blocking-vs-chasing-failures/ -L
bob ref create https://www.resortpass.com/engineering/articles/how-we-ship-the-daily-release-train -L
bob ref create https://graydon2.dreamwidth.org/1597.html -L
bob ref create https://martinfowler.com/bliki/SemanticConflict.html -L
bob ref create https://www.cubic.dev/blog/github-merge-queue -L
bob ref create https://firefox-source-docs.mozilla.org/contributing/pocket-guide-shipping-firefox.html -L
```
