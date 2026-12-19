# A SASE block for Bob tasks

**Design recommendation · 2026-12-19 · Independent study by cdx**

Keep the simplest request exactly one line long. Let the person who wants more control write a small SASE prompt directly beneath the task. **The tag requests work. The block describes how. The agent link records what happened.** Each has a different lifetime.

````markdown
- [ ] #task Fix the cache invalidation bug #agent ^cache

- [ ] #task Plan a safer migration #agent ^migrate
  - [ ] Preserve the old keys for one release
  - ```sase
    #plan
    %effort:high
    Include a rollback test for {{ bob.bead_id }}.
    ```

- [ ] #task Compare eviction policies ^eviction
  - ```sase
    +dev
    #research_swarm
    Compare worst-case latency with a cold cache.
    ```
````

These are **proposed** examples. The first asks for direct work with inherited settings. The second requests one planning run with a requirement. The third is a draft. It can stay in the note indefinitely. Adding `#agent` to its task line requests one research job. Removing a project's override means deleting one line. The title and requirements never have to be copied into the prompt.

**Is it worth doing?** Yes, provided the ordinary Do, Plan and Research gestures stay fast. A new tag per workflow has no good way to express arguments, per-task routing or prose. A YAML drawer would add a second prompt language and make familiar completions harder. A detached prompt file is useful for a shared macro, but gives a one-off request two places to edit, move and lose track of. A block can travel with the task, survive a disabled plugin, and use the prompt language people already know. Its serious costs are parsing a new child safely, preserving launch authority and keeping multiple editors in agreement. If only three fixed modes were wanted, I would keep the existing picker and skip the block.

### The decisions I would make

| Choice | Default | Reason to change it |
| --- | --- | --- |
| Ask for help | Keep `#agent` on the task line until claim | Revisit only if a separate explicit request mechanism replaces it everywhere |
| Configure a run | One optional direct-child `sase` bullet | Promote repeated instructions to a named SASE macro |
| Choose a project | Inherit it, or put one `+project` first | Never guess when more than one target matches |
| Get language help | Project-aware, warm `sase lsp` session on the body | Use the same Rust services in-process if measured startup or platform constraints justify it |
| Expand support | Add a workflow when its outputs and completion rule are known | Use the full Composer for everything else |

## What the experiments changed

I used disposable Markdown fixtures, read-only request queries, capture dry runs, a CommonMark renderer and a local stdio language-server client. I did not launch work, edit a live task, or run the proposed UI. The source links pin the revisions inspected. Test results describe the installed binaries.

### An example can look like a real request

Put the following synthetic pair in a test note. Query `bob agents requests -f json` against that isolated vault. Inspect both the returned block IDs and the first request's `snapshot.reqs`.

````markdown
- [ ] #task Check cache #agent ^bar
  - ```sase
    %effort:high
    - [ ] #task decoy #agent ^trap
    ```
  - [ ] Real check
- [ ] #task Second #agent ^two
````

| Fixture on Bob `0.10.0+80.gae07da5` | IDs reported | Real check in first snapshot |
| --- | --- | --- |
| No fence or decoy | bar, two | Yes |
| List bullet as above | bar, **trap**, two | **No** |
| Same bullet with the decoy removed | bar, two | **No** |
| Plain indented fence without a list marker, top-level owner | bar, two | Yes |
| Same plain fence beneath a task indented two more spaces | bar, **trap**, two | Yes |

The extra record was marked eligible. The probe stopped at enumeration. A Python fence in the bullet position also exposed the decoy. A separate `markdown-it-py` 3.0.0 CommonMark check rendered a list fence as its own child and a continuation fence as part of the parent list item. Both are expressible in Markdown. Switching to the latter only hides the problem at shallow depth.

The discrepancy is visible in the code. [Task discovery](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/src/native/note_tasks.rs#L279-L363) scans physical lines. [Task anatomy](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/src/native/task_anatomy.rs#L128-L179) and [direct children](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/src/native/task_children.rs#L261-L280) strip list markers before masking. The [fence helper](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/src/native/markdown.rs#L15-L59) limits indentation to three spaces. The bullet opener can disappear from one scan while its four-space closer disappears from another. The fix belongs below all three. The [CommonMark fence rules](https://spec.commonmark.org/0.31.2/#fenced-code-blocks) apply within the containing list item, and a missing closer can consume the rest of that container. Execution needs a stronger rule than rendering.

Two other probes matter. Changing `%m:x` to `%m:y` changed both Bob digests, but adding two trailing spaces did not. [Intent normalization](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/src/native/agents/requests.rs#L350-L407) also filters refusal-looking bullets. A launch needs its own exact block revision. And a dry run accepted marker-only `@foo+bar %o:agent`, refused literal `@foo+bar #agent`, treated `- #plan` as a drawer shortcut and rejected the multiline fenced draft. None of the proposed shortcuts can be implemented by pasting text into today's panel and hoping it parses.

### A real language server works on just the body

I initialized `sase lsp` over stdio with snippet support, opened non-file URIs with `languageId: "sase_prompt"`, then requested full semantic tokens and completion at the caret. Version 0.46.12 accepted this. For the wrapped case the caret stayed at the end of the inner line.

| Probe | Result |
| --- | --- |
| Bare `%mo` | One semantic token and three candidates including `%model` |
| Same text inside a plain Markdown fence | Zero semantic tokens, still three candidates |
| `🛠️ #research_sw` | One candidate, `#research_swarm`, with UTF-16 edit range [4, 16) |
| `#research_swarm(` | 26 candidates in this installation |
| `{{ roo` and `{{ wait.` | `root`, then `chats` and `artifacts` |
| `{{ bob.` | No candidates |

In two timed fresh processes, initialization plus the first token/completion pair took 4.25 s and 3.37 s. For each I then sent 30 full changes cycling through `%mo`, `#pla`, `{{ roo`, `#research_swarm(` and `%eff`. The 29th sorted latency per 30 warm pairs was 2.5 and 2.9 ms respectively. These are small local round trips, excluding UI, network and a Mac acceptance run. They justify warming and reusing a process. They do not predict end-to-end panel latency.

## What it should feel like

Use the existing [Task Card Delegate](https://github.com/bobs-org/bob-plugins/blob/a1d34a67bc5ad1ff5843030d17c4f24359319ed1/plugins/bob-navigation-hotkeys/src/355-picker-task-card-delegate-stage.js) entry. Keep its Do, Plan and Research choices and add **Edit SASE block**. Do with no options writes only the request tag. Plan and Research insert the corresponding macro and show the result before committing. Selecting a preset over an edited prompt offers a diff and preserves compatible prose. Never silently throw away the rest of the block.

The following sketches show one task at different times. The soft outline robot marks a request. The small angle brackets occupy the existing list marker column. They give the block a recognizable shape even in monochrome.

```text
  □ Compare eviction policies
      〈〉 Research   +dev ↗   ·   Draft                         ▸

  □ Compare eviction policies                        [♙ Agent]
      〈〉 Research   +dev ↗   ·   Public                        ▾
          #research_swarm
          Compare worst-case latency with a cold cache.

  □ Compare eviction policies                  ♙ dx-42  ◌ Queued
      〈〉 Research   +dev ↗                                     ▸
```

Here ♙ stands in for Bob's existing stroke robot. The bracketed word is the rendered `#agent` in its original inline position. No right-alignment spaces, icons or state text are written to the note. Use a one-em outline glyph, a faint theme-accent wash behind **Agent**, and the task's normal text color. Keep the title dominant. Use a muted inherited destination and a small arrow plus accessible “override” text for an explicit target. A closed lock or the word **Public** belongs in the preview whenever known. Unknown is a visible state. A warning replaces the quiet summary with an actionable line such as **Two SASE blocks · Keep one**. Never encode meaning only in color.

- **At rest** show one summary line in Reading view, with keyboard disclosure to the exact source. In Live Preview keep the body editable in place, offer folding, and default short blocks open. Use the existing mark family and line height. No extra panel around every task.
- **At the caret** restore the literal tag, fences and indentation. Reveal source for selections crossing the decorated region. Never replace the active line, interfere with IME composition, change copied bytes or move the caret to repaint. Source mode stays literal. A missing plugin leaves ordinary Markdown. Read the tag as “Agent requested” to assistive technology and expose the resolved destination and reason on focus as well as hover.
- **After claim** the tag disappears. Hand off to the existing [agent link and status chip](https://github.com/bobs-org/bob-plugins/blob/a1d34a67bc5ad1ff5843030d17c4f24359319ed1/docs/agent-chips.md) for Queued, Running, Needs you and Review. Keep the block. A local change can be labeled **Edited since request** when backed by a revision comparison. The editor cannot infer progress from a tag, infer approval from a color, or show Draft on a still-active claim.

### Capture in one interaction

Type `@foo+bar`, choose **SASE block…** from the target actions, and land in the current body with the caret at the end. On a new task offer the same action after its title. The panel can display just the body while editing and keep a single serialized draft for undo, stash, preview and submit. An empty block starts with Do, Plan, Research and Custom suggestions. Picking Research leaves the caret on the next line.

````text
@foo+bar
- ```sase
  +dev
  #research_swarm
  Compare cold and warm starts.
  ```
````

```text
  Compare eviction policies                       Existing task
  Research  ·  +dev override  ·  Public           Replace 3 lines
  ────────────────────────────────────────────────────────────
  +dev
  #research_swarm
  Compare cold and warm starts.│

  [Save draft]   [Save & request]                   Remove block
```

**Save draft** on an untagged task only upserts the block. **Save & request** adds `#agent` in the same guarded write. On a pending tagged task show **Update request** and **Save as draft** (explicitly disarm). After claim, explain whether the request is held or already running. Offer Drop through the existing lifecycle where available. Editing alone never requests another generation. **Remove block** requires an explicit action, and on a pending request defaults to removing the tag too. Continuing as direct work takes a separate explicit choice. A blank editor is an unfinished draft, never a destructive instruction.

The [existing marker-only rule](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/src/native/task_tag_policy.rs#L72-L115) protects bare plus-target behavior. Add a dedicated structured operation for exactly one resolved open task with exactly one block. Keep plain `@foo+bar`, `@foo+bar#notes`, `- #drawer`, and tag-only edits unchanged. For text-only capture allow `%o:agent` on the header with this sole child as a narrow, documented exception. No arbitrary children or additional commands on that edit. Loading an existing target returns its body, request state and expected revision. A pasted replacement with no revision must preview the old and new contents and acquire a matching revision before replacing. An absent target block uses an explicit “expect absent” precondition.

In [capture splitting](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/src/native/capture_language/draft.rs), recognize a bounded fenced span **before** bulk splitting, clipboard, template, route, type, drawer, requirement and Pomodoro processing. Its body can contain blank lines, `%c`, `%t`, `@…`, `---` and checklist examples without Bob interpreting them. Reuse the same spans for parsing, completion, rewrite, dry run and commit. Refuse a mixed bulk edit in the first release. The request operation must bypass Ensure Next and preserve lane, dependencies, links, unrelated bytes and daily ledger.

Return a new grammar capability above today's revision 51 and gate only this feature through [CaptureGrammarGate](https://github.com/bobs-org/bob-mac-capture/blob/7087c52b95a5c186cc0546fc8c342a86fed395c1/Sources/CaptureCore/CaptureGrammarGate.swift). Use the [existing process client](https://github.com/bobs-org/bob-mac-capture/blob/7087c52b95a5c186cc0546fc8c342a86fed395c1/Sources/CaptureCore/BobProcessClient.swift) and one Bob submission. Re-resolve the locator and compare the exact task/block revisions under the write lock. On conflict retain the draft and show **Task changed · Compare** with reload and reapply choices. The client never patches a vault file. This preserves `decisions:mac-capture-is-a-thin-client` and requires a narrow revision to `decisions:capture-tags-existing-tasks`.

## The contract behind the interface

### Bob owns the envelope

Recognize one direct child list item of the nearest real task, opener consisting of a backtick fence and the exact lowercase info string `sase`. Writers use a hyphen and three backticks, or a longer run than any run inside. Align the body and closer with the opening backticks, relative to that list item's actual content column. Match a closer of at least the opening length with only trailing whitespace. Remove just the list prefix from body lines for SASE. Preserve internal indentation, blank lines, trailing spaces and end-of-line style when writing. Keep a per-line offset map. Reject ambiguous indentation with a repair, never guess across a sibling boundary.

Make one container-aware scan per note, including ordinary fences. Emit the opener's owner, source span, body span, delimiter, closed status and line mapping. Use that same opaque range in task discovery, ID lookup, requirements, anatomy, snapshots, tag guards, link/image extraction, tidy and writers. Do not strip list markers on arbitrary body lines to find a closer. A nested task owns its own block. A quoted example, drawer, requirement, note, log, frontmatter or ordinary code fence cannot supply a parent prompt. Teach a repair for a likely misplaced block under a tagged task, including a continuation fence. An isolated example elsewhere stays inert. Reserve obvious malformed direct `sase` openers for diagnostics. A missing closer quarantines only the damaged container. **Never dispatch the parent as direct work on a parse error.**

Add a named `sase-block` role and a stroke mark to the [anatomy registry and shared vectors](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/docs/task-anatomy.md), within authored zone 4 after requirements and before drawers. Preserve authored order. Tidy moves the complete span and never scoops it into Notes. Move and archive preserve it. A move that changes the inferred destination must surface the change before request or reapproval. A split leaves it with the original, and a merge of two configured owners requires a choice. Promotion, restore and recurrent copies must never clone active intent silently. Cover plugin readers before any writer emits the new role. This extends `decisions:task-block-anatomy` and follows `decisions:capture-bullets-mirror-the-task-block`.

Keep task text as data. The current [request record](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/src/native/agents/requests.rs#L97-L151) contains a snapshot of title, requirements, notes and images. Add a sibling object to a new requests contract, including targeted reads after the tag is consumed. A sample structural result is below.

```json
{
  "mode": "agent",
  "sase_block": {
    "state": "present",
    "schema": 1,
    "body": "+dev\n#research_swarm\nCompare cold and warm starts.",
    "revision": "<full digest of the source span>",
    "diagnostics": []
  }
}
```

Define `absent`, `present` and `invalid` explicitly. Return stable codes and source ranges for invalid records. Consider returning just revision and state in broad scans and loading bodies by guarded targeted JSON where practical. Keep batch scans bounded and local. Bump cached request facts. Preserve the complete fence in ordinary block identity, including lines resembling managed markers. Keep a second revision for the executable payload, sensitive to spaces but independent of managed status changes. Include it in settling and before/after comparisons. Preserve existing signed-agent prohibitions and [extend the write guard](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/src/native/agent_tags.rs) to creating, replacing, moving into executable position or deleting instructions on a requested task, even when tag counts stay unchanged. Protect saved drafts against agent-authored prompt insertion too. Allow byte-preserving moves and the bridge's authorized tag consumption.

### The bridge selects a destination and a job

Use one pure analysis result for [preview](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/commands.py#L476-L527), scan, intake, revalidation and launch. Combine Bob structure with SASE's parsed tokens and the resolved project's catalog. Nobody should use a regex over the task title, match a substring in prose or run the whole expansion engine to find the project.

1. Accept one **literal leading** project tag, preferably on its own line. Resolve by enabled identity, display the name, then consume the token. Without it use [the current walk](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/scan.py#L200-L245) from residence through parents. At each note use configured route, then `sase_project`, stem, then aliases. The explicit tag wins over those defaults. If a site needs an immutable destination, configure it as policy separately. Unresolved, ambiguous, computed, duplicate or conflicting workspace selectors hold. Never silently use home. Show the source of the effective route.
2. Determine the job **before exposure checks**. After the optional route, recognize a single leading standalone `#plan` or `#research_swarm` invocation as a preset using the actual grammar and definition identity. All other supported prompts default to direct. Reserve these calls from being smuggled into another position, nested expansion or a second segment. Shadowed or incompatible definitions require review. Escaped or fenced examples stay literal. This is a proposed Bob convention, not a new meaning in ordinary SASE prompts.
3. Check eligibility, mode switches, enforcement, plugin capabilities, writer pin, holds, caps and the original source ancestry. Reuse [exposure checks](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/scan.py#L381-L446) over [the correct stores](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/visibility.py#L46-L53). Direct checks beads, agents and primary. Plan also checks plans. Research checks beads, research and agents. Unknown visibility holds. `dispatch_ok`, private subtree restrictions and `public_ok` still apply to overrides. An extension that adds an output destination must declare it or be refused.
4. Compile a bounded, versioned description of the approved job. Include mode, selected options, canonical destination, template revision, definition identities and required capabilities. Resolve once for preview and again for admission against the pinned versions. No preview may run shell, workflow steps, network fetches for referenced content, writes, Jinja evaluation or agent launches. Use cached visibility with freshness and display **Checking** while the bridge refreshes policy independently. Never log body text in status, errors or metrics.

The important edit is to [intake's mode selection](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/intake.py#L309-L334) **and** [draft/reclaim comparisons](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/draft.py#L1072-L1145). Both currently rely on tag-derived modes. Distinguish the observed trigger `agent` from the resolved job `research`. Otherwise a valid new request can bypass research checks or look changed at claim.

### SASE assembles the launch exactly once

Both the [gate submitter](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/sase_api.py#L1125-L1135) and [approved TaskTriage submitter](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/scripts/_bead_task_triage_admission.py#L75-L85) converge on [task launch](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/bead/task_launch.py#L164-L178). The existing submission takes a project and bead ID. A private Python variable in the bridge cannot carry a block across that process boundary. The common enforcement point is [task work before rendering and scheduling](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/bead/cli_work_task.py#L215-L263), including manual work, retry and dry run.

**Proposed handoff.** Store immutable instructions in a writer-local, access-controlled SASE record keyed by project, request, generation and digest. Persist its expected identity before bead creation, then associate the real bead ID by compare-and-set. Put only a version and opaque digest/reference on the [typed Bob bead](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/task_types.py#L96-L126). Keep the [dispatch ledger](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/docs/dispatch.md#the-ledger) text-free. A provider implemented by the bridge verifies and returns the descriptor to task work. The host owns the authorization check. Missing provider, missing bytes, stale generation, unsupported version or unavailable writer means hold with recovery instructions, even when ordinary triage gets the bead. Never retry as bare direct work. Retain through reconciliation and the redo window, then expire under an explicit local retention rule.

This adds storage and ties recovery to the writer. For a tighter first implementation keep only the revision and fetch the exact body via targeted Bob JSON at launch. That works if the writer is always reachable and retries may hold after edits. I prefer the immutable record for deterministic retries. Neither approach keeps instructions secret once submitted to a provider or archived in an agent record. Preview the actual publication boundary before requesting work. Never put raw block text in a bead description, command-line argument, gate summary or public debug output.

| Job | Composition | Who finishes |
| --- | --- | --- |
| Direct | Preserve [the task renderer](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/bead/work_prompt.py#L74-L111), destination VCS context, bead-bound identity and resolved work macro. Select model once, explicit permitted model over size default. Add only validated options and supplemental instructions. | The ordinary task worker under the existing return policy |
| Plan | Map the preset to the existing large planning bead. Consume the preset so the renderer supplies `#plan` exactly once. Keep planner approval and delegated close. | The planner or its supported child epic and land process |
| Research | Route to [the research planner](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/bead/work_research.py#L101-L193). Supply its required `prompt` from the quoted bead brief, plus the block's supplemental question once. Preserve the generated identities, waits, VCS prefix and selective retry. | One sponsoring bead, one Bob link, verified lead or designated linker publication |

A normal [research swarm](https://github.com/sase-org/sase-research-artifacts/blob/b9aecfc0f998a765005288385bf9bcb768efc0fb/src/sase_research_artifacts/xprompts/research_swarm.md) requires a prompt and can create extra agents. **Bare `#research_swarm` is intentional shorthand here.** Expose the implicit argument as “Task brief · supplied by Bob” in completion. Initially allow a validated `linker` override when supported, otherwise use configured policy. Reject an explicit competing prompt with “Put the question below the macro”. Reject unsupported provider, media, wait, queue or plan options until the planner and exposure/return rules can account for them. Today's builder passes `plan=false`. A named participant or successful exit is insufficient for [verified research delivery](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/enforcement.py#L285-L375). Preserve the expected publisher, canonical registration and return. Never append a swarm to an already scheduled direct worker.

**Template scope.** Offer `{{ bob.bead_id }}` as a read-only string in Bob blocks only. Preview shows “assigned after validation” until a real bead exists. Bind from the authenticated sponsoring issue, including each research member, never from a vault token, agent name or generated task description. Carry the identity across the host launch boundary. Ensure it is available when constructing the research brief **before** expansion and in the later [agent runtime scope](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/axe/run_agent_exec.py#L280-L294). Merge with `wait` instead of replacing [the runtime mapping](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/macro/runtime_context.py). Render each expression at its defined phase once. A redo uses the new bead ID. A missing binding, a shadowing input or an unavailable required value is an error. The [work macro's own local input](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/default_config.yml#L2627-L2648) does not make `bead_id` global.

Keep normal prompt assistance for `root`, `wait`, `agents` and conditional names with availability hints. In version one accept bounded, explicitly allowed reads in prose or typed values. Keep route, mode, identity and topology static. Reject unavailable values at validation or final binding. Do not run arbitrary template statements or functions on a synced note. SASE's [ordinary Jinja environment](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/macro/_jinja.py#L46-L86) uses strict undefined handling. That alone supplies no execution isolation. Bound expansion size, depth and processing time, as even [sandboxed Jinja templates](https://jinja.palletsprojects.com/en/stable/sandbox/) need resource limits.

### Authority and edits

- **Before claim** require a live tag on the task's own line. A block by itself never reserves, creates a bead or launches. A tag alone retains ordinary direct behavior. A tag with a blank, invalid, disallowed or duplicate block produces one fixable refusal before drafting. A tag is necessary for new intake and never sufficient to bypass eligibility. Preserve the observation baseline, settling window, generation deduplication and [crash adoption by external reference](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/draft.py#L1-L42).
- **At claim** Bob consumes the tag and writes the link through [guarded bind](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/docs/agents.md#L309-L342). Keep exact block revision separate from pre-claim intent, which includes the tag. Bind authorization to the effective job, provider definitions, destination, store visibility, generation and published task projection. The existing [gate recheck](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/launch_gate.py#L917-L1011) checks the current task, writer, route, link and bead. Its replay uses the current digest. It does not establish equality with an approved code block. The [approved evaluator input](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/bead/approved_launch.py#L363-L385) also lacks that comparison.
- **Before submission and at final admission** re-read the targeted task, compare stable inputs, verify current permissions and the exact approved descriptor. Require the check on both authority paths. Missing checks must deny admission. On drift hold, invalidate stale authorization and show **Changed · Review again**. Never turn an expired hold into an unguarded launch. If revocation races a submitted reservation, reconcile proof before allowing another generation. Once admitted, execute only the immutable bytes. A subsequent edit affects future work. Show the admitted version separately. A deliberate redo or valid re-tag after terminal completion goes through the existing generation rules.
- **Separate authoring from execution.** Initially allow direct prose, model and effort, explicitly safe text macros, planning and the research adapter. Validate resolved definitions transitively and the effective result before side effects. Keep `$(…)`, arbitrary file expansion, executable workflow steps, `#!`, `%proc`, `%dispatch`, identity changes, auto-approval, finalizer changes, repeats, alternate branches and raw multi-segment launches out of unattended blocks. Reject unknown structural commands with a fix. Preserve literal examples. Use explicit [generated-data provenance](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/macro/cmdsub_source.py#L1-L18) for task text, feedback and interpolation. A macro alias or generated string cannot grant more authority. Offer **Open in Composer** for unsupported workflows with no automatic launch. Add a workflow only once it declares destinations, cardinality, owner, retry and completion evidence.

## One language service, two native editors

Use [`sase lsp` through its launcher](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/integrations/macro_lsp.py) so plugin, model and project catalogs are available. Treat each active body as an ephemeral [virtual document](https://code.visualstudio.com/api/language-extensions/embedded-languages). The server already [admits non-file prompt documents](https://github.com/sase-org/sase-core/blob/76866ad8d7da1313abdffc8fc531428bda97cf1b/crates/sase_macro_lsp/src/server/actions.rs#L922-L933) and [assigns them prompt scope](https://github.com/sase-org/sase-core/blob/76866ad8d7da1313abdffc8fc531428bda97cf1b/crates/sase_macro_lsp/src/server/jinja.rs#L11-L26). Never transmit the whole vault note, enable all Markdown globally, write a temporary prompt file or send the outer fence. Use opaque URIs, full changes, increasing versions and explicit close. Avoid a permanent daemon until measured demand justifies it.

The [initialization code](https://github.com/sase-org/sase-core/blob/76866ad8d7da1313abdffc8fc531428bda97cf1b/crates/sase_macro_lsp/src/server/initialize.rs#L4-L39) takes a workspace root and derives some catalog context from it. A non-file document by itself does not identify the routed project. Start one warm session per active trusted project context with a small idle eviction limit. Use bridge-resolved canonical project identity and trusted workspace configuration, never a path typed into a block. Add an explicit negotiated Bob document context for project identity and availability of `bob`. Refresh or reopen on route, plugin or catalog changes. Do not insert a synthetic `+project` line into the user's document.

| Capability | Delivery |
| --- | --- |
| Semantic colors, diagnostics, hover | Decode the server's advertised token legend. Use theme roles for macro names, directives, project tags, arguments and Jinja. Pair with structural and policy diagnostics from Bob and the bridge. Add missing Jinja spans in core where needed. |
| Completion | Reuse [SASE completion routing](https://github.com/sase-org/sase-core/blob/76866ad8d7da1313abdffc8fc531428bda97cf1b/crates/sase_macro_lsp/src/server/completion.rs) for macros, typed arguments, directives, model aliases, projects, Jinja, skills, snippets and supported references. Show unavailable entries with a reason. Only insert an applicable edit. |
| Jinja | Extend the [shared Rust catalog](https://github.com/sase-org/sase-core/blob/76866ad8d7da1313abdffc8fc531428bda97cf1b/crates/sase_core/src/editor/jinja/catalog.rs) and availability checks for `bob.bead_id`. Use the same context for lint, hover, completion and runtime validation. Test that ordinary prompts never suggest it. |
| Navigation and rich edits | User-initiated definition, supported quick fixes, snippet fields and on-type edits follow capability negotiation. Validate every additional edit. Reject cross-document changes and arbitrary server commands. |
| Composer-only conveniences | Private history, next-word prediction, recent files, stash controls and provider-specific keymaps remain optional. Track parity with [Neovim](https://github.com/sase-org/sase-nvim/blob/1d04cc83ddb1f2061950aeba79e9788a08b85c3a/README.md) and [the composer](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/src/sase/ace/tui/widgets/prompt_completion.py) by tested behavior. |

**Obsidian.** Extend the existing task marks and [CodeMirror decorations](https://docs.obsidian.md/Plugins/Editor/Decorations) for Live Preview. Use a state field for folds that change layout and viewport decoration for token colors. Reuse the [Reading view code-block pattern](https://github.com/bobs-org/bob-plugins/blob/a1d34a67bc5ad1ff5843030d17c4f24359319ed1/plugins/bob-chips/src/080-fence.js) with structural ownership checks. Use a scoped completion source with explicit invocation and ordinary arrow/accept/dismiss behavior. Keep another plugin's completion untouched outside a block. Rendering never launches an agent. [Mobile lacks Node and Electron APIs](https://docs.obsidian.md/plugins/mobile). Degrade to native editing and locally available, vector-tested display, with clear offline status.

**Capture.** Bob provides the selected range, draft structure, allowed operations, preview and commit. SASE supplies prompt-language candidates inside that range. Have Bob's completion contract delegate that range explicitly to the external provider. Swift orchestrates processes and presents edits through the existing completion UI without interpreting SASE or re-parsing Bob syntax. See the [panel's byte and snippet contracts](https://github.com/bobs-org/bob-mac-capture/blob/7087c52b95a5c186cc0546fc8c342a86fed395c1/docs/capture-panel.md). Trigger warm-up in the background on relevant focus. Never block typing, opening, ordinary capture or saving an untagged draft on startup. If assistance fails, keep text and expose retry. Without a current validation result, disable request submission in the UI. Hand edits still meet the authoritative intake checks.

**Edit safety.** Key each response by editor, owner, document revision, route/catalog generation and request position. Convert Bob UTF-8 bytes ↔ original lines ↔ de-indented UTF-16 positions in both directions. Reapply outer indentation on multiline insertion. Reject split code points, overlapping edits, escaped ranges, newly introduced closing fences and stale results. Apply one undoable transaction. Test emoji, combining characters, tabs, CRLF, multiple blocks in one note and rapid task switches. Hold the last valid display, latest response wins. A stale display never authorizes a write.

**Snipstop.** Keep `scopes.sase`. An aggregate check of the configured source catalog found 17 SASE entries and 113 globals, with zero exact key overlaps but five one-character triggers and nine of at most two characters. Exact collisions miss the cost of unintended completion in prose. [Capture's profile](https://github.com/bbugyi200/snipstop/blob/f5b5a957ad1d11529c1be6200250a63dce5d2363/docs/scopes-and-profiles.md) filters multiline and variable-dependent entries. Moving everything to global would neither preserve the intended context nor guarantee availability. Prefer the LSP's existing SASE snippet candidates inside blocks. Present numbered fields with Tab and Shift-Tab. Outside, retain ordinary capture guards. Promote individual universal snippets only after reviewing aliases, references, prefixes and expansion behavior. No bulk migration.

## Shipping and proof

1. **Read safely first.** Land the container scanner, shared vectors, role, cache invalidation and exact revision checks across readers and writers. Prove the decoy fixture returns exactly two IDs and one real requirement at several depths. Include unclosed, extra-long and ordinary fences, duplicate owners, stale restores and managed-looking body text. Round-trip tidy, first requirement, move, archive, split, merge and sync. Keep emission off.
2. **Upgrade the execution boundary.** Ship shared deterministic behavior in `sase_core`, expose wire types and bindings, then advance the [SASE CI pin](https://github.com/sase-org/sase/blob/58138de7af46c9d1713d855caab3ef420296f528/sase-core-revision.txt) before callers. Keep SASE process and plugin orchestration in Python. Follow `decisions:rust-core-required` and `decisions:project-labels-never-keys`. Add the bridge's preview, descriptor, launch checks and capability probes. Validate each supported route, mode, output store and crash boundary using fake providers. Compare normalized direct, plan and research launches with legacy results.
3. **Fail safely across releases.** Today's [Bob client](https://github.com/bobs-org/sase-bob/blob/d65aeda5196efb288052f2d4723c67eeb33e3723/src/bob_sase/bob_client.py#L48-L84) accepts request schema 1. An optional ignored field could turn research into direct execution. Introduce schema 2 with an explicit capability and a closed incompatibility path for old readers when blocks are present. Upgrade readers before enabling writers. Require a compatible dispatcher and task launcher before enabling emission. During mixed deployment pause intake and drain pending authority separately. An old Bob binary can still omit blocks entirely. Do not downgrade a live dispatcher against converted notes.
4. **Ship both editors with measured budgets.** Test keyboard-only, screen reader, forced colors, light/dark, narrow panel, mobile fallback, undo, offline recovery and preview versus commit. Respect `decisions:capture-keystrokes-have-latency-budgets`. Measure [on the reference Mac](https://github.com/bobs-org/bob-cli/blob/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce/docs/develop/capture-performance.md) before and after. Keep p95 open ≤60 ms, menu ≤50 ms, local filtering ≤16 ms, settled preview ≤150 ms, first parse after commit ≤25 ms. Block a budget miss or over 20% regression. Keep language work asynchronous and instrument first useful completion separately. Run plugin fixture/build checks, portable and native builds and exact-revision macOS CI before release.
5. **Migrate deliberately.** First support dual reads. Make the Task Card, tag menu, capture shortcuts and templates emit the new form together. Offer a Bob-owned dry run with per-task diffs. Map `#agent_plan` to `#agent` plus `#plan`, and `#agent_research` to `#agent` plus `#research_swarm`. Leave plain `#agent` alone. Refuse mixed tags or existing blocks for manual review. Skip closed history, active generations, archived examples and protected spans. Preserve baseline suppression and request identity so conversion never re-arms old work. Apply with expected revisions and a reversible change record. Remove legacy suggestions before retiring legacy reads. Keep old names reserved so they cannot silently become task types. A second pass must be empty. Roll back by disabling new requests, draining pending launches, keeping harvest and compatible readers active, and reversing only unchanged, losslessly convertible cases. Preserve custom drafts.

Acceptance must include crashes after reserve, bead creation, claim, grant, submission and before proof. Replay yields at most one debit, bead and binding per generation. Test edits at each boundary, a stale approval, revoked authority, disabled modes, a shadowed macro, an unavailable plugin, hidden fan-out, private-to-public routing, a failed researcher, missing canonical publication and a linker retry. Exercise both launch authorities and a direct manual attempt. Verify that opening previews causes zero executions and that inert task text remains inert even when it resembles a command.

### Proposed Bob glossary entry

> **SASE block** (SASE prompt block). A fenced `sase` list item directly under one Bob task. It holds reusable instructions for that task's next agent request. An unrequested block is a draft. The tag on the task asks Bob to dispatch eligible work. Bob replaces the tag with an agent link when it claims the request. The block stays available for editing. Its leading project tag overrides the note's inferred destination subject to policy. In a launched block, `{{ bob.bead_id }}` identifies the sponsoring SASE task bead. Editing the block never starts another run on its own.

## Recommended solution

**Build the block, keep the one-line request, and ship a small supported set of workflows first.** I would keep the requested list bullet after repairing fence ownership, make Capture and Task Card edit the same source, and reuse the real language server on extracted bodies. The first useful milestone is to save a Research draft, switch its project, see its publication scope, request it once and watch one existing chip reach verified Review.

The deliberate changes to the original idea are to treat `#agent` as a consumable request subject to checks, allow inert drafts, keep scoped snippets, target language parity ahead of editor-specific extras, and admit workflows only when Bob can show and verify their effects. Defer unrestricted execution and automatic bulk conversion. The design earns its complexity when a person can understand a task at a glance and can predict exactly what will run before asking for it.
