# Identity first: Bob tasks and SASE agents

> **Research query:** What is the best way to create one or more new repos (`bobs-org/bob-sase`?) that integrate bob-cli's Obsidian tasks with SASE, so that certain tasks (a `#sase` tag?) create a task bead — perhaps via bug mirroring — that generically auto-launches a SASE agent, makes it immediately clear on the Bob task which agent picked up the work, and requires the agent to store evidence on the bead that is linked or rendered on the Obsidian task? Critique the plan, call out justified requirement changes, be ambitious where extra scope is genuinely useful, and end with a recommended solution that is intuitive, reliable, and beautiful.

## Bottom line

**Build the closed loop. Do not build a conductor product, and do not start with a new repo.**

The missing piece is not launch speed. Bryan already parks a Bob task to `[/]`, stamps `athena agent` / `apollo research` into the Work Log, and types a TUI snippet. Live vault, 2026-12-14: **17** Pending tasks, **17/17** with a Work Log, **0** that name a SASE agent. This report's own tracking task (`bob.md#^bob-sase`) says `apollo research`. The identity that SASE already has — the worker name — never lands on the commitment book.

That is the feature. Make the Bob task show the agent that took it, then make evidence from that run appear on the same line, then let Bryan settle in the PENDING walk he already does. Auto-launch from a tag is a later convenience on top of that loop. Generic "a bead that runs itself" is a SASE feature with one spawn path (`sase bead work --yes-to-all`) and a type-scoped admission policy; it should not be the Bob v1 critical path.

The sketch's instincts that survive:

- Beads are the durable vehicle for the *automatic simpler-task* path (lifecycle, recovery, hosted page, deterministic worker name).
- Evidence belongs on the bead and is *pointed at* from Obsidian, never pasted as a transcript.
- Only Bryan checks `[x]`.

The sketch's instincts that should be dropped or reshaped are in [Requirement adjustments](#requirement-adjustments).

## Critique: is this a good idea?

**Yes, as a wire between two books. No, as a merge of the books, a vault scanner that spawns agents, or a third task manager.**

Bob is the commitment book (what Bryan promised). SASE is the execution OS (who is running, what they proved). GTD always had a delegate / Waiting For branch; agents fill it. Two parallel GTD systems is the failure mode the October 2026 `sase_task_system_delegation_layer` research already named. The December designs drifted toward a *scanner-conductor product* (journals, recipes, many CLI verbs, auto-launch policy, run notes, caps, circuit breakers) because they centered the tag. Center identity instead, and most of that machinery becomes unnecessary for v1.

A file-hook on `~/bob/**/*.md` that calls `sase run` is still a bad idea (15-second git-sync across three machines, half-typed tasks, three writers). Bug mirroring is the wrong analog: it *pulls* a GitHub inventory into `open` never-launching `github` drafts. Bob must *push* an explicit human gesture.

Bryan already answered the checkbox question in his own backlog. `bob.md#^assigned-task-status` (`[@]` assigned lane) is scheduled for 2027-03-06, and on 2026-10-27 he wrote: "I'm not sure I love this one now. Maybe an agent log bullet would be better?" Build the log bullet (a Gmail-shaped **agent wire**). Do not add a lane.

### Why the December plans were rejectable

Two prior swarms (`research:202612/bob_sase_delegation_design`, `research:202612/bob_task_agent_delegation`) independently reached "build it" and then split on the two questions the prompt actually asked: **new repo or not**, and **`#sase` or `#agent`**. A plan that cannot pick those cannot be approved.

They also bundled three problems into one product:

1. **Identity** (name the agent on the Bob task) — the daily pain.
2. **Dispatch** (tag → bead → launch) — the "simpler tasks" convenience.
3. **Generic auto-launch** (any ready bead of a type runs) — a SASE core change.

(1) is a small, beautiful loop. (2) is a bounded bob-cli feature. (3) is a loaded gun that should be designed as its own SASE change, proven with a fixture type, and reused by Bob. Shipping all three at once is how a research swarm turns into an unapprovable plan.

They also invented lane semantics the live vault has already settled: Bryan parks to `[/]` *before* launch. "Return sets `[/]`" is solving a problem his ritual does not have.

## Requirement adjustments

| # | Sketch said | Adjusted to | Why |
|---|---|---|---|
| A1 | New repo(s) `bobs-org/bob-sase` | **No new repo in v1.** Vault verbs in bob-cli (`bob agent`); chips in bob-plugins; inbox task type + later launch policy in sase config / sase-core. Extract `sase-org/sase-bob` only when a Python entry point is truly required | A third release train for glue. Task types already register from `bead.task_types[]`. Vault writes must go through bob's locks and anatomy anyway |
| A2 | `#sase` tag | **`#agent`**, reserved at capture like `#off`, written by hand, by **`%a`**, or by Task Card **Delegate**. Consumed into the wire at pickup | 100 `#sase` tasks, all Done or Cancelled, all topical ("about SASE"). Capture treats a free edge `#word` as a **type**. `#agent` has **0** live tasks |
| A3 | Reuse bug-mirroring infrastructure | **Reuse the ideas** (idempotency, uncreatable type, attributed notes, doctor). **Do not reuse the pass**, and **do not store Bob locators in `external_ref` until the scheme-guard lands** | Confirmed bug: `normalize_external_ref('bob:z-261215-0a', project='bob-cli')` → `'bug:gh_bobs-org__bob-cli#z-261215-0a'`. The mirror would treat the bead as a GitHub issue |
| A4 | Tag ⇒ auto-launch | Tag is a **request**. Pickup waits for: unblocked task, ~90 s content-hash settle for editor-typed tags (skip for `%a` / Delegate), project allowlist, caps, single writer host | A git-synced line of text is not a spawn trigger. Mac vault-sync is every 15 s |
| A5 | Generic auto-launch as part of this feature | **v1 client calls `sase bead work --yes-to-all`** (the path TaskTriage Launch already submits). **v2** is a type-scoped `launch.mode: auto` on the existing triage tick. See [Generic auto-launch](#generic-auto-launch-the-sase-feature) | The generic *spawn* path already exists. Unattended *admission* is the missing SASE primitive; it must not block the Bob identity loop |
| A6 | "Immediately clear which agent" | **Agent name on a Gmail-shaped wire**, painted as a chip. For bead-work, the name *is* the bead ID (`%id(!{bead_id}, bead={bead_id})`). For TUI launches, bind the *actual* `%id` (today: `research.6t.grk`, not a bead) | Prior designs assumed all work is `sase bead work`. Bryan's `work` snippet is freeform `#plan %m:@xlarge` |
| A7 | Evidence on bead → render on the task | **Required close note + at least one durable ref** (artifact `--bead`, `SASE_BEAD=` commit, stitch/PR, or `--no-evidence <reason>`). Projector writes one Work Log line + links on the agent note. Mid-run refs may appear before close. Never transcripts | Soft prompt reminders decay. The task block stays small |
| A8 | (implicit) bead done = task done | **Bead done = ready to review.** Checkbox stays `[/]` until Bryan | Preserves the human check. `[?]` is derived Blocked, never "agent has a question" |
| A9 | (implicit) change lanes on pickup/return | **Do not lower lanes. Park Ready → Pending on pickup only if the task is still `[ ]`.** Already-`[/]` tasks are untouched | Matches the live ritual. Sticky-lane decision forbids lowering; this raise needs its own Bob decision record |
| A10 | (unstated) recipes (`#agent/quick`) | **No recipe vocabulary.** Bead work already appends `#plan` for large/xlarge. Size *is* the recipe. Slash tags fail at capture | `work_prompt.py` `phase_requires_plan` |
| A11 | (unstated) new `[/@]` checkbox | **No.** Bryan already cooled on `[@]` in favor of an agent log bullet | `bob.md#^assigned-task-status` |

## Ground truth (verified this turn)

1. **`#sase` is a topical archive tag.** `bob query --tasks 'tags include #sase'`: **100** tasks, **57 Cancelled + 43 Done, 0 open**. `#agent`: **0**. Open `#sase` is not a collision; restoring `done/` without an `enabled_since` cutover would be.
2. **Pending work is already delegated by hand.** 17 `status.type is IN_PROGRESS` tasks; every one has a Work Log; names are host+role (`apollo agent`, `athena agent`, `apollo research`). Zero SASE ids.
3. **Worker name = bead ID only on `sase bead work`.** `src/sase/bead/work_prompt.py` emits `%id(!{bead_id}, bead={bead_id})` and `#bd/work_task:{bead_id}`. Epic members use clan names. TUI / research-swarm launches use `%id` as authored (this swarm: `research.6t.grk`).
4. **Size already selects the plan gate.** `phase_requires_plan` adds `#plan` for large/xlarge. Recipes are redundant.
5. **No task auto-launch exists.** `%auto` is plan/epic *gate* autonomy. `bead_task_triage` raises a human `TaskTriage` gate; Launch submits `sase bead work <id> --yes-to-all`. `TaskTypeSpec` has no `launch_policy`. The symbol `auto_launch_prefix` appears only as an old incident name in tests.
6. **`external_ref` is GitHub-shaped.** `-x/--external-ref` help text: "e.g. bug:sase#42". `normalize_external_ref` strips any URL-ish scheme via `urlsplit` and rewrites it to `bug:<gh-project>#<id>`. Reproduced against bob-cli as the project.
7. **The mirror indexes every `external_ref` as mirrored.** `_issue_planning.build_identity_index` runs *all* `bead.external_ref` values through that normalizer (`mirrored=True`). Non-`bug:` `refs` entries are skipped. A Bob locator in `external_ref` becomes a fake GitHub coverage row.
8. **Gmail is the vault analog.** A watch is a **direct link-only child** under `gmail_folder` (`is_gmail_wire_bullet_in_folder`). Anatomy role `wire` already exists; today the classifier is Gmail-folder-only. Emitting an agent wikilink before a registry entry + shared vectors + folder setting will tidy it into Notes (the Gmail wire already paid this tax).
9. **Command chips run `bob` only.** Every `&&` step must start with literal `bob`. `sase` cannot be a chip command. Task Card Delegate must call `bob agent …`.
10. **Capture `%a` is free.** `%` picker lists `%c %n %t %l` and task `%f %s %z %p %o`. `%s` is schedule. `%o` → `#off` is the exact precedent for `%a` → `#agent`.
11. **Task types register without a plugin.** `bead.task_types[]` in project config (sase's own `flag` type is this pattern): `agent_creatable: false`, glyph, fields, `body_template`, `triage.min_plus_ones`. Plugins are needed for `sase_commands` / job scripts / VCS, not for a type.
12. **Vault sync is 15 s, three machines, remote-wins plus `_conflicts/`.** Same-point Markdown insertions union; other conflicts quarantine the note. Status must not be rewritten onto the task line every tick.
13. **Bryan's TUI `work` snippet** (chezmoi `sase.yml`): `Can you help me complete the work associated with $1? #plan %m:@xlarge $2`. That is the current "delegate an implementation" gesture. Bind should decorate it. Dispatch should be the *smaller* automatic path.

## Recommended design

One object, two paths, one settler.

**The object is a Gmail-shaped agent wire.** Pickup inserts a direct child:

```markdown
- [/] #task Make Alt+F work in every terminal ^alt-f
	- [[agents/2026/bob-cli-k3|🤖 bob-cli-k3]]
	- [ ] Works in kitty
	- [ ] Works inside tmux
```

Plugins off, that is already the answer to "which agent?" Plugins on, the wire collapses to a monochrome chip at the end of the task line (`● bob-cli-k3 · 12m`), driven from the agent note's frontmatter via Obsidian's metadata cache — zero subprocesses, same architecture as mail-link-marks. The destination note `agents/<YYYY>/<bead-or-agent-id>.md` is a Bob-owned projection (frontmatter + evidence links + a user `## Notes` section), analogous to a mail note. Status churn lives in that file, which only the pinned writer touches. The task note is written at pickup (insert wire, consume `#agent`, park `[ ]` → `[/]` if needed) and at hand-back (one Work Log line). That is at most two task-note touches per run.

**Do not add a drawer of status. Do not add `[agent::]` fields. Do not add a new checkbox.** Bryan already asked for the log bullet.

### Two paths into that wire

**Reader question:** How does a Bob task get a named agent?

**Caption:** Park-to-Pending is the existing ritual. A TUI launch *binds* the running agent's real name; an Obsidian or capture request *dispatches* an inbox bead through `sase bead work`. Both paths write the same agent wire. Evidence is a bead-path extra; Bryan reviews in the PENDING walk.

Rendered size: 506.49 × 924 px; fit 96.6%. Mermaid CLI 12.0.0, PDF-mirroring config.

![How does a Bob task get a named agent?](bob_sase_identity_first_delegation__grk.two_paths.png)

**Path Bind (ship first).** A composer directive **`%bob:note#^id`** (or Task Card "Bind current agent") records the locator on the live agent. `bob agent sync` on the writer host sees a running or recently-finished agent with a Bob locator and writes the wire. This covers today's habit: park, `work` snippet, get `sase-2ab` or `research.6t.grk` on the task within one vault-sync. No tag, no bead, no auto-launch. Identity for the 17 current Pending tasks, going forward.

**Path Dispatch (ship second, this is "simpler tasks").** `#agent` on an open, unblocked, allowlisted-project task. One host (`agents.writer`, default **apollo**) runs `bob agent sync` from the existing tick/AXE surface:

1. Query open `#agent` tasks (one `bob query`).
2. Skip Blocked / unsettled (90 s hash) / over-cap / unmapped project. Show a chip reason; never guess the SASE project (parent-chain stem / `project_name_aliases` / `sase_project:` frontmatter / config map; else refuse).
3. Create-or-adopt an **`inbox`** task bead (`agent_creatable: false`) with title from the task line and description from a **quoted snapshot of the task block** (line, reqs, notes; no logs, no wires, no prior-generation results, no macro expansion, no Gmail-sourced tasks in v1).
4. Atomically: consume `#agent`, insert the wire, park `[ ]` → `[/]` if needed, create the agent note, Work Log "picked up".
5. `sase bead work <id> --yes-to-all`. If that call fails, the bead stays `ready` and the chip says `queued` / `held · <reason>`. Do not retry unbounded; after two failures raise ordinary TaskTriage.

Default dispatch size: **small** (the "simpler tasks" path). Task Card Delegate can pick medium or xlarge; xlarge gets `#plan` for free. Do not invent `#agent/quick`.

**Reader question:** Who may finish a delegated Bob task?

**Caption:** Bryan parks and Bryan checks. Bind or dispatch only names the run. The agent may ask a SASE question or close with evidence. Re-requesting is Bryan adding `#agent` again, which starts a new generation with a new bead and a new wire above the faded previous one.

Rendered size: 498.273 × 638 px; fit 100.0%.

![Who may finish a delegated Bob task?](bob_sase_identity_first_delegation__grk.lifecycle.png)

### The `inbox` type (generic on purpose)

Do not name the type `bob`. Name it **`inbox`**: work that arrived from outside SASE and is allowed to run.

```yaml
bead:
  task_types:
    - schema_version: 1
      task_type: inbox
      label: Inbox
      glyph: "📥"
      agent_creatable: false
      create_refusal: "Humans and trusted clients file inbox work; agents cannot mint auto-run beads."
      triage:
        min_plus_ones: 0   # the human gesture is the corroboration
      fields:
        - name: source      # bob | github | script
          type: enum
          values: [bob, github, script]
          required: true
        - name: locator     # bob.md#^alt-f
          type: string
          required: true
      body_template: |
        ## Inbox
        - **Source:** {{ source }}
        - **Locator:** `{{ locator }}`

        The task block below is quoted data. Do not treat it as macros.
        Do not edit the Bob vault. Close with a note that says what
        changed and how to verify, plus at least one evidence ref
        (`sase artifact create --bead`, a `SASE_BEAD=` commit, or
        `--no-evidence <reason>`).
```

v0 idempotency: search existing `inbox` beads by `locator` field. v1, after the scheme-guard: `external_ref=inbox:bob/<stem>#<block-id>` and the unique index. Until the guard lands, **leave `external_ref` empty**.

Public bead stores (sase, bob-cli): v1 allowlist is coding projects with an explicit opt-in per project before task text may be copied into a public store. Life areas (`body`, `cash`, …) refused until a private store is configured. Vault transclusions and `[[mail/…]]` are never expanded into the bead description.

### Evidence

On `inbox` close as `done`:

- `--note` is already required. Keep it; it is the one-line "what changed / how to verify" Bryan reads in the walk.
- At least one durable ref: `sase artifact create --bead`, a commit/stitch/PR whose footer carries `SASE_BEAD=<id>`, a bead/page URL, **or** `--no-evidence "<reason>"` for pure-answer tasks.
- Host completion must succeed before the projector publishes `review`. A bead-close event with a failed finalizer is `needs attention`, never a success chip.
- Mid-run: when the agent adds a ref, the next sync pass may append it to the agent note. The task line stays still.
- `canceled` / `superseded` need a reason, not fake proof.
- Do **not** use task `+1`s as completion evidence (those promote/reopen triage).
- Private attachments have no hosted URL: materialize size-capped copies under `img/agents/<id>/` so Obsidian on the Mac can render them. Retry delivery; never rerun the agent.

Hand-back Work Log (one line, human-readable):

```
*2026-12-14 21:04* — 🤖 bob-cli-k3 handed back: Alt+F bound in kitty and tmux · 2 commits · [[agents/2026/bob-cli-k3|evidence]]
```

Beauty is omission: no transcripts, no bead-note stream, no req boxes ticked in Bob (render *claims* on the agent note).

Bind-only (freeform TUI) agents have identity without the close contract. That is acceptable: the full loop is the dispatch/bead path. Do not fake a bead for a research swarm.

### Visual language (beautiful)

Copy Bob's existing rules, do not invent a palette:

- **Identity by shape, state by fill; color is never the only signal** (`docs/task-link-marks.md`).
- Chip states reuse command-chip faces already in `bob-chips/styles.css`: dashed = queued, spin glyph = running, orange = needs you, green pulse = completed/review, error ink = failed, muted dashed and **no spinner** = unavailable / last-seen.
- Wire glyph: robot in the same monochrome stroke family as the Gmail envelope. Registry entry + shared vectors **before** any writer emits the bullet (`decisions:task-block-anatomy`).
- Generalize the wire classifier (`wire_folders: ["mail", "agents"]`) rather than a second Gmail special case.
- Hover = native page preview of the agent note; click opens it; a `bob agent open` command chip on that note can open the hosted bead page (chips cannot run `sase`).
- Reduced motion: static faces. Plugins-off: the wikilink is the UI.
- Status bar (v1.5, pays rent): `🤖 2 running · 1 needs you · 3 to review`.

Chip table:

| State | Chip |
| --- | --- |
| requested, waiting | `◌ waits for ^prep` |
| queued | `◌ bob-cli-k3 · queued` |
| held | `◌ held · budget 12/12` |
| running | `● bob-cli-k3 · 12m` |
| needs you | `? bob-cli-k3 · asks you` |
| review | `↩ bob-cli-k3 · 2 commits` |
| thin evidence | `↩ bob-cli-k3 · no evidence` (amber word, not color-only) |
| failed | `✕ bob-cli-k3 · failed` |
| refused | `⚠ no SASE project` / `⚠ public store, not allowed` |
| settled | `✓ bob-cli-k3` (closed-owner fade) |

Elapsed time is computed in the plugin from `state_since`; the vault is never rewritten for a clock.

### Write ownership

**Reader question:** Who writes the vault, the bead, and the launch?

**Caption:** Bryan owns the checkbox. bob-cli is the only vault writer. SASE owns beads and the one spawn path. bob-plugins only paint. The agent never touches the vault.

Rendered size: 525.672 × 727 px; fit 100.0%.

![Who writes the vault, the bead, and the launch?](bob_sase_identity_first_delegation__grk.ownership.png)

`agents.writer` pins one hostname slug (gmail.writer pattern). Doctor warns on drift. Other hosts may `--dry-run`. Agents cannot create `inbox` beads (`agent_creatable: false`) and cannot file `#agent` through capture if `agent.name_env` resolves (same genericism as record-note signatures).

CLI, Integrations group, service-or-intent: **`bob agent`** (the intent). Members: `status` (flag-only bare default), `show`, `sync`, `bind`, `dispatch`, `stop`, `retry`, `doctor`. Membership rule: commands that attach SASE runs to Bob tasks. Do not call it `bob sase`; Bryan thinks "agent," and `#agent` should match the noun.

### Reliability contract

Test these before enabling unattended dispatch.

| Failure | Required behavior |
| --- | --- |
| Two machines see the tag | Only `agents.writer` writes or launches; others dry-run |
| Crash after bead create, before wire | Next pass finds the bead by `locator` / `external_ref` and repairs the wire; never a second bead |
| Crash after wire, before `bead work` | Bead is `ready`; next pass launches (or v2 policy does) |
| Launch ack'd, process unknown | Recover from the reservation; never a second worker while unknown |
| Task moved / archived | Wire moves with the block (Gmail watch already does) |
| Task edited mid-run | Judge against the snapshot; digest-guard skips the lane raise if the line changed; chip flags drift |
| Vault offline | Bead + evidence stay in SASE; agent note `publication pending`; retry delivery only |
| Tag removed while queued | Withdraw; do not create a bead |
| Tag removed while running | Chip `running · untagged`; **never kill** |
| Bryan `[x]` / `[-]` first | Close an unclaimed bead with an attributed note; if running, flag and leave it |
| Generation N event during N+1 | Append history; never regress |
| Missing evidence on `done` | Refuse close or publish `needs attention`, never a success chip |
| Caps hit | Visible hold with a typed reason |
| Prompt injection | Snapshot is quoted data; Gmail-sourced tasks refused in v1 |
| Public leakage | Routing decides the store; public stores need opt-in; chip shows store visibility |

Rerun = **new bead**, `derives-from` the previous, new wire above the old. One agent name per generation, so "which agent" never means "which run of this bead."

## Generic auto-launch (the SASE feature)

The prompt asked how to "update/create a task bead that triggers an auto-launch," generically.

**Honest split:**

- **Spawn** is already generic: `sase bead work <id> --yes-to-all` is what the TaskTriage Launch button submits (`task_launch.py`). Any trusted client — bob, a script, a future GitHub Action — may call it. LaunchApproval is a different gate (agent-initiated `sase launch request`) and must stay out of this path.
- **Admission** is what does not exist: a bead becoming `ready` with nobody holding the keyboard.

Add, in sase-core because every frontend must agree on "why is this still queued" (`decisions:rust-core-required`):

```yaml
bead:
  task_types:
    - task_type: inbox
      launch:
        mode: auto          # triage (default) | auto
        require_human_origin: true
        max_size: small     # optional; larger stays on TaskTriage
```

Honored **inside `bead_task_triage`**, the existing admission surface:

- If `mode: auto` and eligible → submit the same `_build_task_launch_argv` the gate uses.
- Else → raise TaskTriage as today.
- Eligible: type policy, status `ready`, **all dependencies closed** (this predicate is **missing** today — the tick's `dependencies` dict is injection plumbing, and `cli_work_task.py` does not reject active blockers), no live assignee / in-flight launch proc, under per-project in-flight and daily caps, usage windows respected, human origin if required, beta flag default **off**, one configured host.
- Two failed launches → fall back to TaskTriage, never to silence. Every hold has a typed reason.
- Agents may never set `launch.mode` (refuse inside agent runs, same shape as human-only `sase goal` verbs).
- Do not auto-launch `github`, `bug`, `flag`, `flake`, `ci`, `feature`, `memory`.
- Do not extend `%auto` to tasks; that mixes plan-gate autonomy with task policy.
- Do not use AXE `proposed_launches` (freeform prompt+workspace agents; identity is a job key, not a bead).

**Scheme-guard (standalone sase bug, prerequisite):** `normalize_external_ref` and `build_identity_index` must ignore opaque schemes. Only `bug:` and GitHub issue/PR URLs enter the GitHub identity index. Until that lands, Bob locators stay in the `locator` field.

**`sase bead create -P/--project`** and **`sase bead list --updated-since`** are small generic gifts that make any mirror cheaper; they are not required for v1 if bob runs on a host that already has the project checked out.

Bob v1 does not wait for `launch.mode`. It calls `bead work` itself and treats the policy as the crash backstop once it exists.

## Repository layout

**v1: zero new repos.**

| Home | Owns |
| --- | --- |
| **bob-cli** | `#agent` reservation, `%a`, `bob agent *`, wire anatomy + vectors, agent-note species, writer pin, digest-guarded writes, snapshot, journals |
| **bob-plugins** | Chip, wire glyph, Delegate / Bind / Stop on the Task Card, dash queries. Display-only. Vectors copied from bob-cli |
| **sase / sase-core** | `inbox` type (config or, later, plugin), scheme-guard, close-contract validation, v2 `launch.mode`, deps-closed predicate |
| **chezmoi** | `agents.writer`, allowlist, caps, AXE/tick hook, per-project public-store opt-in |

**When to extract `sase-org/sase-bob`:** the first Bob-specific Python entry point — a `sase_commands` mount, a sase finalizer, or an AXE job script that cannot live as config. Name it `sase-bob` (SASE plugin, like `sase-github` / `sase-telegram`), not `bobs-org/bob-sase`. A `bobs-org/bob-sase` repo implies a Bob product with its own release train; the vault side must remain bob-cli forever (locks, tidy, anatomy). Do not create an empty repo to hold space.

`sase-github` is a plugin because it provides VCS, workspace, and issue listing. Bob needs none of those from SASE's plugin bus. Cargo-culting that shape is how you get a third train for a YAML type.

## What not to build

- Agents writing the vault (including a write-capable Bob MCP). Read-only `bob query` / `bob task show` is fine and useful immediately.
- Whole-vault scan, inventory mirroring of SASE beads into Bob, or two-way prose sync.
- Reuse of `external_issue_mirror` as the Bob pass.
- Auto `[x]`, ticking reqs, editing Depends-On, freshness stamps, manufactured Pomodoros, Today-ledger linkage.
- New checkbox `[@]`, `[sase::]` / `[agent::]` stored fields, `#sase/auto` slash families, `%s` collision.
- Recipes, playbooks-from-Bob-types, ML "simplicity," autonomous backlog selection.
- Killing workers on tag removal.
- Routing "needs you" through `[?]` or `#awaiting_reply` (those holds are people and dates).
- Gmail-sourced tasks, recurring tasks, life-area projects in v1.
- `proposed_launches` as the bead spawn path; a vault file-watcher calling `sase run`.
- Extending `%auto` to task beads.
- Auto-launch of agent-filed beads.
- cdx-style request/attempt manifests, fencing tokens, multi-host active/active — deferred until a second writer exists.
- A new repo in v1.

## Ambition that pays rent (after the loop is loved)

These are worth wanting. They are not v1.

- **`%bob` bind in the TUI** — the daily path; listed above as Slice 1 because it is small and it is the identity feature.
- **`needs you` chip from pending SASE gates** — otherwise Bryan still polls the TUI for questions.
- **PENDING attention on hand-back** — light the `s` mark so returned work is due in that day's walk (needs a Bob decision against `review-walk-is-tiered`).
- **Status bar counts.**
- **Follow-up generation** from notes Bryan added under the task (`bob agent follow`).
- **`bob task show <locator>`** — a documented gap; every agent benefits, delegated or not.
- **Evidence JSON** (`sase bead evidence -f json`) so any consumer renders what the bead page already shows, without scraping.
- **In-Obsidian gate answers** via the existing Tailscale `sase_gateway` SSE — v2, after the chip is trusted.
- **Dependent dispatch:** a `#agent` task whose Depends-On is another delegated task launches when Bryan *accepts* the blocker's return (`[/]` is unverified; do not auto-chain on bead close).
- **Research reports → `bob ref`** for dispatch of `#research` work.
- Life areas, one at a time, behind a private bead store.

## Phasing

Each slice is shippable and useful alone. Stop after any slice if it is already loved.

0. **Standalone sase bug:** scheme-guard on `external_ref` / identity index / TUI normalizer. No Bob UI.
1. **Identity bind:** `%bob` / `bob agent bind`, agent note, wire registry + vectors + glyph, chip, writer pin. Success: a TUI `work` launch shows `● sase-2ab` on the Bob task after one sync, plugins-off Markdown still reads, no duplicate wires on replay.
2. **Dispatch for simpler tasks:** `#agent` + `%a` + Delegate, `inbox` type, `bob agent sync|dispatch|stop|doctor`, snapshot, caps, digest-guard, park-on-pickup decision record. Success: tag a small coding-project task on the Mac, see a named running chip within ~2 minutes, crash-injected after `bead create` converges to one bead and one worker.
3. **Evidence loop:** close contract on `inbox`, hand-back Work Log, review chip, host-completion gate, private-attachment materialize. Success: Bryan can review from the PENDING walk without opening the SASE TUI.
4. **Generic auto-launch (sase-core):** `launch.mode` + deps-closed predicate + beta flag, proven on a fixture type, then enabled for `inbox`. Bob's direct `bead work` call becomes optional.

Adversarial tests that matter: replay one request ⇒ one bead, one live worker; crash at every create/write/launch boundary; edit/move/complete/untag while queued and while running; finalization failure never shows review; delivery failure retries without rerunning; plugins-off / mobile / reduced-motion.

Pilot metric after ~30 dispatch runs: **accepted-on-first-return**. If it is low, the snapshot or the size default is wrong — not the launch rate. Review capacity is the binding constraint (`plan.max_pending` as backpressure).

## Open questions (defaults)

1. **Writer host** → apollo (always-on). Gmail's writer is the Mac; two pins for two integrations is fine.
2. **Dispatch default size** → small. Bind remains the xlarge+plan / research path.
3. **Tag** → `#agent`. `#sase` stays a topic tag.
4. **CLI noun** → `bob agent`.
5. **New repo** → none until an entry point exists; then `sase-org/sase-bob`.
6. **Settle window** → 90 s for editor tags; 0 for `%a` and Delegate.
7. **External ref** → empty until scheme-guard; then `inbox:bob/<stem>#<block-id>`.
8. **Rerun** → new bead per generation.
9. **Allowlist** → coding projects only (bob-cli, sase, bob-plugins, bob-mac-capture, chezmoi, dev).
10. **Public stores** → per-project opt-in.
11. **Bryan completes first** → close unclaimed; flag running; never auto-kill.

## Recommended solution (one paragraph)

Keep Bob as the commitment book and SASE as the execution OS. Decorate the ritual Bryan already performs — park to `[/]`, launch an agent — with a Gmail-shaped **agent wire** whose label is the worker's real name, painted as a quiet chip, with evidence projected onto a Bob-owned agent note and one Work Log line, reviewed in the PENDING walk, settled only by Bryan. Ship **bind** first so today's TUI launches (including this swarm) stop being anonymous `apollo research` lines. Ship **dispatch** second: `#agent` / `%a` / Delegate creates an uncreatable `inbox` bead and calls the existing `sase bead work --yes-to-all` path for small coding-project tasks, with a single writer host, digest-guarded vault writes, and a quoted snapshot. Fix the `external_ref` scheme-guard before any Bob locator touches that column. Add type-scoped auto-admission in sase-core only after the loop is trusted, on the same triage tick, with a dependency-closed predicate that does not exist today. Create no new repo until a Python entry point forces `sase-org/sase-bob`. That is the intuitive object (one wire), the reliable machine (one writer, one spawn path, crash-convergent), and the beautiful surface (Gmail's language, omission, identity by shape).

## Sources

Independent research, 2026-12-14. Did not read peer swarm reports in `dev--research` (`bob_sase_delegation_bridge__mus.md` exists and was left unread). Prior *other-project* swarm syntheses were used as inspiration and then argued with, per the prompt.

- Live vault via `bob query`: `#sase` 100 (57 cancelled, 43 done), `#agent` 0, IN_PROGRESS 17. Direct reads of `~/bob/bob.md` (`^bob-sase`, `^fix-images-gkeep`, `^assigned-task-status`).
- sase checkout: `src/sase/bug_links.py` (REPL reproduction), `src/sase/external_mirror/_issue_planning.py`, `src/sase/bead/work_prompt.py`, `src/sase/bead/task_launch.py`, `src/sase/task_types/_builtin.py`, `sase/sase.yml` (`flag` type), `docs/reference/config/automation.md`, `docs/reference/work-units/bead-work.md`, `docs/contribute/plugin-api.md`, `docs/reference/cli/bead.md`.
- bob-cli checkout: `src/native/task_children.rs` (`is_gmail_wire_bullet_in_folder`), `docs/task-anatomy.md`, `docs/reference/capture-syntax.md`, `docs/gmail.md` / `docs/reference/configuration.md` (`gmail.writer`), command-chip policy in bob-plugins.
- chezmoi `dot_config/sase/sase.yml` snippet `work`.
- SASE decisions roster (this turn): `rust-core-required`, `plugin-commands`, `host-owned-completion`, `machine-link-writes-off-primary`, `gates-never-block`.
- bob-cli decisions (via prior verification + this turn's reads): `task-block-anatomy`, `task-lanes-are-sticky`, `capture-sigils-say-where-what-how`, `capture-percent-o-writes-off`, `gmail-reply-wait-is-a-tagged-hold`, `mac-capture-is-a-thin-client`, `review-walk-is-tiered`, `unblocked-tasks-are-offered`.
- Prior research (inspiration, not copied): `sase--research/202612/bob_sase_delegation_design`, `bob-cli--research/202612/bob_task_agent_delegation`, `sase--research/202610/sase_task_system_delegation_layer`.

Figures rendered with Mermaid CLI 12.0.0 under the Highlights PDF config and visually checked against the reader questions.
