# Public repository research

Start with a question below. Each collection links to the individual studies, the
decisions that followed and the public implementation. The month identifies the original
research period.

These are condensed public editions. The study files retain their research suffixes for
lookup, with findings organized by question and updated against the linked code.
Examples use generic inputs. Machine inventories, personal accounts, operational logs
and original screenshots are excluded. The diagrams were redrawn for these editions.
Historical proposals and test plans describe what to evaluate. Consult the linked source
for the implemented behavior.

## [bbugyi200/roost](https://github.com/bbugyi200/roost)

| Research                                                                                                | What it covers                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Bounded closed-lid sessions](../202611/mac_closed_lid_awake_sessions/mac_closed_lid_awake_sessions.md) | One process owns a time-limited exception to normal sleep. Closing the app, losing a connection or restarting the machine must never turn that exception into a permanent setting. |
| [Roost v0.1.0 supervised follow-through](../202612/roost_v0_1_0_supervised_followthrough.md)            | An acceptance matrix for distinguishing session expiry, restored sleep policy, actual sleep and a later wake.                                                                      |

## [bbugyi200/nut](https://github.com/bbugyi200/nut)

| Research                                                                                               | What it covers                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [A Rust CLI for Network UPS Tools](../202611/nut_ups_cli_design/nut_ups_cli_design.md)                 | Keep outage response independent of the Rust binary. Use the CLI to explain live state, reconcile configuration and record recovery evidence.            |
| [A command map for Network UPS Tools](../202611/nut_cli_tools.md)                                      | Read current state from the server and reconstruct past events from logs. Each answers a different question.                                             |
| [NUT or PowerPanel for unattended recovery?](../202611/ups_nut_vs_powerpanel.md)                       | The deciding question is what happens when utility power returns after the operating system halts but before the battery empties.                        |
| [Why a clean shutdown can leave a server off](../202610/ups_outage_recovery/ups_outage_recovery.md)    | Power restoration is a chain of observable events. A clean halt, an outlet cycle, a firmware start and a healthy service each require separate evidence. |
| [Battery evidence and automatic restart](../202610/ups_battery_and_restart/ups_battery_and_restart.md) | A charged battery, usable runtime and a verified restart are three separate observations. The CLI should expose all three.                               |

## [bbugyi200/dotfiles](https://github.com/bbugyi200/dotfiles)

| Research                                                                                                                           | What it covers                                                                                                                                              |
| ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Tracing a lost clipboard write through XQuartz](../202611/mac_ssh_clipboard_xquartz_pbproxy/mac_ssh_clipboard_xquartz_pbproxy.md) | Use the pasteboard as the end-to-end check. A successful X selection write can still leave the Mac showing the previous clipboard contents.                 |
| [Region recording from a single shortcut](../202611/region_recording_keymap/region_recording_keymap.md)                            | Let the picker own the rectangle, a detached recorder own the movie, and a separate worker handle delivery.                                                 |
| [Inspecting video with text and image tools](../202611/agent_video_tooling.md)                                                     | Start with stream metadata and a timestamped contact sheet. Spend decoding and transcription time where the task needs it.                                  |
| [A keystroke overlay scoped to a recording](../202611/macrec_keystroke_overlay/macrec_keystroke_overlay.md)                        | Start and stop key display with the actual recording. Keep the trail inside the crop and apply the same privacy rules to visible labels and saved captions. |
| [Why a working browser can coexist with zero ping replies](../202611/tmux_ping_false_offline/tmux_ping_false_offline.md)           | Zero replies in a window measure one echo path. Independent web evidence can distinguish a usable connection from an apparent outage.                       |
| [Optional screenshot annotation and safe export](../202612/sshot_annotation/sshot_annotation.md)                                   | Leave the fast capture path alone. For annotation, freeze the selected pixels once, edit marks in local coordinates and share only the verified result.     |
| [Screenshot handoff from the reader’s perspective](../202612/screenshot_annotation__mus.md)                                        | The acceptance check is the image a reader retrieves, including any scaled-down preview.                                                                    |
| [Where shared monitoring code belongs](../202612/public_monitoring_interfaces/public_monitoring_interfaces.md)                     | Publish reusable readers, templates and synthetic examples. Keep installation inventory, privileged configuration and delivery destinations local.          |
| [A background usage probe can look like an active session](../202612/usage_probe_scope.md)                                         | When a command-line client appears periodically, first identify whether an observer launched it to collect usage data.                                      |
| [Editor updates and a running language server](../202611/editor_language_server_updates.md)                                        | An editor can keep using the previous language server after a plugin installs a replacement.                                                                |

## [bbugyi200/snipstop](https://github.com/bbugyi200/snipstop)

| Research                                                                                                                            | What it covers                                                                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [One composable snippet engine across editors and the terminal](../202612/snipstop_shared_snippet_engine/snipstop_public_design.md) | Separate authoring scopes from host profiles, pin UTF-16 tabstop offsets and session traces in shared golden vectors, and export single-visit VS Code snippets.   |

## [bobs-org/bob-cli](https://github.com/bobs-org/bob-cli)

| Research | What it covers |
| -------- | -------------- |
| [Host-resolved evidence links](../202612/agent_evidence_link_resolution/agent_evidence_link_resolution.md) | Resolve agent evidence against hosted repositories and store verified, pinned links as renderer-owned suffixes in Bob notes. |
| [Letting Bob pick the machine](capacity_pacing_auto_machine/capacity_pacing_auto_machine__final.md) | Why `%sase:auto` chooses once at capture and saves a real machine name, why room comes before percentage free, and why the queue counts only when every machine is full. |

## [bobs-org/bob-plugins](https://github.com/bobs-org/bob-plugins)

| Research | What it covers |
| -------- | -------------- |
| [Reviewing a plan from its Agent Card](obsidian_plan_review/obsidian_plan_review.md) | Why the card itself widens into a plan reader, shows the plan as inert text, and sends exactly the decisions on screen. |

## [bobs-org/sase-bob](https://github.com/bobs-org/sase-bob)

| Research | What it covers |
| -------- | -------------- |
| [Handing a task to an agent from the task's own line](bob_sase_agent_loop/bob_sase_agent_loop_public_design.md) | Why the tag becomes a link to the agent, the claim comes before the launch, and only a person settles the task. |
| [Host-resolved evidence links](../202612/agent_evidence_link_resolution/agent_evidence_link_resolution.md) | Enrich agent evidence during harvest and repair existing links with a dry-run-first relink command. |
| [Copies of linked tasks](recursive_task_snapshots/recursive_task_snapshots__final.md) | Why a copy follows outgoing links, stops at beads, and keeps further tasks in the same file. |
| [Linked research reports](bob_task_report_links/bob_task_report_links.md) | Why beads name confirmed research reports on existing Linked Tasks rows, omit their own agents' reports, gate private repositories, and fix cross-project audited reads first. |

## [sase-org/sase](https://github.com/sase-org/sase)

| Research | What it covers |
| -------- | -------------- |
| [Bead followers: everyone hears you, one agent answers](bead_followers/bead_followers__final.md) | Why every agent in a task's swarm hears an edit, why only one owner returns the task, and why followers do not wake each other. |

## Earlier filenames

Two keyboard-overlay studies circulated under a second filename. Both names lead to
their respective study.

- [recording_keystroke_overlay\_\_cld.md](../202611/recording_keystroke_overlay__cld.md)
- [screen_recording_keystroke_overlay\_\_gem.md](../202611/screen_recording_keystroke_overlay__gem.md)

## Reading through SASE

From the dev project, open an audited research report by its path. For example, the
Roost overview is available with

```sh
sase artifact read research:202611/mac_closed_lid_awake_sessions/mac_closed_lid_awake_sessions.md "Review closed-lid session design"
```
