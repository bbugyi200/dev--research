# What changed across the SASE projects, December 20–27, 2026

Weekly summary · 2026-12-20 07:00 to 2026-12-27 07:00 EST · default branches only

## Bottom line

**You can now run an agent from an Obsidian task from start to finish.** Tag a task and
an agent starts within seconds. Edit the task and the agent hears about it. Cancel the
task and the agent stops. The rest of the week was mostly review tools, capture
improvements, and making SASE survive a reboot, which is still unfinished.

**Shipping did not keep up.** 849 commits landed, but bob-cli has not released since
December 16 and sase has not released since October 25. Three repositories have red CI.
The main causes are already written up, and nobody has started the fixes.

## What needs you

| # | Decision | Why |
| - | --- | --- |
| 1 | **Start [bob-cli-14e](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-14e/README.md)** | One Mac-only test blocks every bob-cli release. It has failed since [083ec0079](https://github.com/bobs-org/bob-cli/commit/083ec0079) added it on December 22. The cause is known: macOS treats `Sase_Bob` and `sase_bob` as the same file, so Bob warns twice. 306 commits are waiting. |
| 2 | **Start [bob-cli-126](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-126/README.md)** and cancel its copies, [dev-1m](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-1m/README.md) and [sase-22t](https://github.com/sase-org/sase--beads/blob/main/pages/sase-22t/README.md) | sase-bob, which launches your agents, had no green CI run all week. These three beads report the same outdated tests. Fixing them will not be enough: the latest run had 46 failures and 44 errors. |
| 3 | **Expect a merge request for sase 0.20.0** | An agent is preparing [PR 327](https://github.com/sase-org/sase/pull/327). It still needs sase-core-rs 0.47.3 on PyPI, a green commit, and your approval. |
| 4 | **Decide what to do with agent follow-ups** | Agents filed 349 follow-up tasks this week. 27 are closed and 314 are waiting. Of the 134 tasks you asked for yourself, 115 are closed. |

Two cautions on the first item. GitHub is short of Mac runners: in 51 of this week's 114
failed Mac runs, the unit tests never got a machine. A release may need more than one
try after the fix.
And your Macs are not held back: `just install` there downloads a build of recent code,
not a release.

Dotfiles CI has also been red since December 23. Three `tmux_ping` tests fail; this is
already tracked.

## What changed

### Agents follow your tasks

- **Faster start.** A new `#agent` tag starts work seconds after the vault syncs, not
  minutes ([sase-bob 4f6c76c](https://github.com/bobs-org/sase-bob/commit/4f6c76c),
  [sase 51d4d8e8c5](https://github.com/sase-org/sase/commit/51d4d8e8c5)).
- **Edits reach the agent.** Changing a task updates its bead and sends the agent one
  note ([ad88d43](https://github.com/bobs-org/sase-bob/commit/ad88d43)). An agent can't
  finish while a change is unread
  ([f95441ebd9](https://github.com/sase-org/sase/commit/f95441ebd9)).
- **Canceling stops the work.** Canceling a task or bead stops its agents and saves
  their unfinished work
  ([a7299270ba](https://github.com/sase-org/sase/commit/a7299270ba)).
- **Tasks can wait their turn.** If task B "starts after" task A, B's agent waits until
  A's work lands ([5e184775](https://github.com/bbugyi200/dotfiles/commit/5e184775)).
- **You choose the machine.** Tasks can name either server or the Mac. The Mac launches
  its own tasks without asking, at most two at a time
  ([a6930a60](https://github.com/bbugyi200/dotfiles/commit/a6930a60)).
- **Google Keep can start agents.** Tag a note `##` and `#+project`
  ([bc3e99733](https://github.com/bobs-org/bob-cli/commit/bc3e99733)).
- **The daily limit is gone.** The cap on running agents is now the main brake
  ([a517c05](https://github.com/bobs-org/sase-bob/commit/a517c05)).

### Reviewing work in Obsidian

- **A REVIEW lane** separates tasks waiting on you from tasks an agent is still working
  on ([0a33d1212](https://github.com/bobs-org/bob-cli/commit/0a33d1212)).
- **Plans open in the Agent Card**, where you can read and answer them
  ([8b768fac](https://github.com/bobs-org/bob-plugins/commit/8b768fac)).
- **`a` on the Task Card** hands a task to an agent and shows exactly what will be
  written ([10bf9738](https://github.com/bobs-org/bob-plugins/commit/10bf9738)).
- **Robot icons** on task links show the agent's machine and turn green when it
  finishes ([f89dabd1](https://github.com/bobs-org/bob-plugins/commit/f89dabd1)).
- **Agent tasks appear in today's note** without you linking them
  ([d536b97c1](https://github.com/bobs-org/bob-cli/commit/d536b97c1)).

### Capture, questions, and sync

- **Question tasks** stay open until their answer is filed
  ([f52633638](https://github.com/bobs-org/bob-cli/commit/f52633638)).
- **Sync conflicts lose less.** Notes merge task by task, and a new Obsidian card
  restores anything set aside
  ([0fc71094b](https://github.com/bobs-org/bob-cli/commit/0fc71094b),
  [aa14b614](https://github.com/bobs-org/bob-plugins/commit/aa14b614)).
- **Unfinished TODOs** now trigger a question before a task goes to an agent
  ([2633133b0](https://github.com/bobs-org/bob-cli/commit/2633133b0)).
- **The Mac capture panel** completes SASE recipes as you type, creates and edits
  snippets, and links tasks written in the same draft
  ([f874cef9](https://github.com/bobs-org/bob-mac-capture/commit/f874cef9),
  [3373c733](https://github.com/bobs-org/bob-mac-capture/commit/3373c733),
  [300d4f81](https://github.com/bobs-org/bob-mac-capture/commit/300d4f81)).
- **`>` and Ctrl+Shift+M** can file a task as a note, not just move it to another area
  or project ([2a46f5689](https://github.com/bobs-org/bob-cli/commit/2a46f5689),
  [e177fc86](https://github.com/bobs-org/bob-plugins/commit/e177fc86)).

### SASE itself

- **Agents tab** refreshes on its own and counts monitoring agents separately from
  running ones ([007e664bcf](https://github.com/sase-org/sase/commit/007e664bcf)).
- **Usage charts** show what is left and forecast when it runs out
  ([297536e1b4](https://github.com/sase-org/sase/commit/297536e1b4)).
- **`y` copies exact text** from any gate
  ([43196d396a](https://github.com/sase-org/sase/commit/43196d396a)).
- **Code cleanup.** 88 of sase's 244 commits only split large files into smaller ones.

## Still in progress

| Work | Where it stands |
| --- | --- |
| [Seamless reboots](https://github.com/sase-org/sase--beads/blob/main/pages/sase-252/sase-252.1.md) | 4 of 11 phases closed. The code that brings back waiting agents landed this morning and is on by default, but has not been proven with a real shutdown. Agents that were working do not come back yet, and there is no `sase reboot` command. |
| [Telegram on every machine](https://github.com/sase-org/sase--beads/blob/main/pages/sase-25a/sase-25a.1.md) | 2 of 8 phases closed. The group's routing rules exist, but messages do not use them yet. |
| ["Starts after" waits](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2c/dev-2c.1.md) | All 7 phases closed and switched on. Only the final landing review is left. |
| [Live TODO marks in Mac capture](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15n/README.md) | All phases closed. Only the final landing review is left. |

## Habits and scripts to update

41 commits were marked as breaking, 30 of them in bob-cli. These are the ones you are
most likely to notice:

| Before | Now |
| --- | --- |
| Tag any task `#agent` in a capture | The task needs a home outside the inbox and a block ID |
| `#agent_plan`, `#agent_research` | Refused. Put a `sase` recipe on the task |
| `#sase` on a Keep note | `##` |
| `/` or `//` opens Go To in capture | Control-F on an empty draft, Control-Shift-F on any draft |
| `\` at the start of an item types `#` | It types `%`; `/` types `#` |
| New relation labels need only a name | They also need a description |
| `pending` in Bob's JSON includes tasks waiting on you | Those moved to `review` (`in_review` in `bob freshness`) |
| `bob questions file -t` or `-D` | Both options are gone; answers file under the task's root |

**Before you turn off "starts after" waits**, untag the waiting tasks. Removing the
setting first starts all of their agents at once.

Two things were changed and then changed back, so ignore older notes about them: the
capture panel is opaque again, and Control-F moves the cursor again when the draft has
text.

## Commits by repository

| Repository | Commits | Mostly |
| --- | ---: | --- |
| sase | 244 | Bead updates and cancellation, Agents tab, reboots, file splitting |
| bob-cli | 203 | Capture, REVIEW lane, questions, sync conflicts, Keep |
| bob-plugins | 112 | Agent Card, Task Card, walks, conflict card |
| bob-mac-capture | 86 | Recipe completion, snippets, faster CI |
| sase-bob | 65 | Starting, updating, and canceling agents from tasks |
| dotfiles | 56 | Turning the new features on, server load limits |
| sase-core | 40 | Shared rules for the above; 4 releases |
| fleet (private) | 27 | Operations notes, a disk cleanup tool, and the rename from tailnet |
| sase-telegram | 6 | Copy buttons, group setup; 3 releases |
| sase-research-artifacts, dev, sase-github, roost | 10 | Small updates |

sase-listen, sase-nvim, and nut had no commits.

## How this was counted

- **Scope.** The five enabled SASE projects and the code repositories linked to them, 16
  in all. The generated bead, plan, agent, and attachment repositories are left out. So
  are 46 commits to this research repository, 21 of them automatic.
- **Depth.** I read every commit title, and the messages of about 95 commits behind the
  main changes. I did not review the code or test the features, so the descriptions
  above are what the commits say they do.
- **The bob-cli release blocker.** 63 Mac runs ended with a unit test failure. I read 21
  of those logs, spread across the week, and every one failed on that single test.
- **Task counts** cover tasks created since December 20 in the four active projects, read
  on December 27.
