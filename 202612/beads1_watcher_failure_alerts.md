# If the beads-1 hand-off fails, will you hear about it? You will now.

> **Research question:** A watcher is set to start the approved v2 beads → dev rename once
> the beads-1 epic closes. No agent for this work appears in the **Agents** tab of
> `sase tui` any more. If the hand-off fails, how would I find out? Is the watcher a
> native SASE feature or something an agent built on the fly?
>
> *Researched Tue Dec 15, 2026, around 1 PM EST, by agent 1n1.f1.f0.f0.*

## Answer

| | |
|---|---|
| **Would you have found out?** | **No.** Until 1:10 PM today, the watcher wrote failures only to its own log file. Nothing appeared in `sase tui`, and nothing reached your phone. |
| **Is it native SASE?** | **No.** Agent 1n1.f1 built it today from a systemd unit and a 385-line bash script. It *uses* native SASE commands, but SASE itself doesn't know the watcher exists. |
| **How will you find out now?** | Through the **Notifications** tab, with a toast, a bell, and Telegram, like any other SASE alert. I added alerts for every failure the watcher can detect. The first one, **👀 "beads-1 watcher armed"**, reached your inbox at 1:10 PM. That notification is the watcher's visible handle now. |

**If there's no new notification, it's still waiting.** beads-1 is still open, with
phases 1.2, 1.3, and the land step queued. Nothing is due from the watcher until the epic
closes.

## What you'll see, and when

Every alert comes from the sender **`beads-1 watcher`** and links its log file.

| Icon | When it fires | What it means for you |
|---|---|---|
| 👀 | Once, when it was armed (sent 1:10 PM) | It's running and knows what to watch for. |
| ✅ | beads-1 closed and the rename agent launched | The rename agent now has its own row in the **Agents** tab. The watcher has removed itself. |
| 🚨 | beads-1 closed, but **both** launch routes failed | The rename didn't start. The watcher keeps retrying every 30 minutes. |
| 🚨 | It couldn't read beads-1 for 2 hours | It could miss the epic closing, for example because the GitHub pull is failing. It keeps retrying. |
| 🚨 | An approved beads-1 gate kept refusing, even after 6 automatic retries | beads-1 is stuck at that gate. The stall doctor below steps in after 6 hours. |
| 🩺 / 🚨 | beads-1 showed no progress for 6 hours | 🩺: a stall-doctor agent was launched. 🚨: that launch failed. |
| ⏹️ | Someone created the kill-switch file | The watcher stopped on purpose, so nothing will start the rename. |
| 🚨 / ⚠️ | The watcher crashed or was killed | 🚨 is sent as it dies. ⚠️ is sent on its next start, after a kill that left no chance to alert, such as out-of-memory. systemd restarts it within 5 minutes. |

A failure alert repeats at most **once a day** for each kind. It won't flood you, and
dismissing one doesn't silence it for good.

## How the hand-off works, and where it can fail

![If the hand-off fails, how will I hear about it?](beads1_watcher_failure_alerts__handoff.png)

*Figure 1. Every failure the watcher can detect now ends in a red alert. Before, each of
these paths ended in a log line only. Route 1 can be refused if agent 1n1.f1 was dismissed
in the TUI. Agent 1n1.f1.f0 confirmed that refusal live earlier today, so Route 2 starts a
fresh agent instead. (Mermaid CLI 12.0.0; 724 × 1122 px, fit 79.6%.)*

<details>
<summary>Mermaid source</summary>

```mermaid
---
title: "If the hand-off fails, how will I hear about it?"
accTitle: "beads-1 watcher hand-off and alerts"
accDescr: "Every 5 minutes the watcher checks beads-1. If it cannot read the epic for 2 hours, it alerts. When the epic closes it tries an in-session follow-up, then a fresh agent. Success adds an agent row and a notification; failure of both routes sends an alert and retries every 30 minutes. A crash also sends an alert."
config:
  flowchart:
    rankSpacing: 26
    nodeSpacing: 18
    wrappingWidth: 260
---
flowchart TD
  WATCH["`**Watcher**<br/>systemd service, checks every 5 min`"]
  Q1{{"`**Can it read beads-1?**`"}}
  Q2{{"`**Has beads-1 closed?**`"}}
  R1["`**Route 1**<br/>follow-up in session 1n1.f1`"]
  R2["`**Route 2**<br/>fresh +dev agent via sase run`"]
  OK["`**Rename agent row**<br/>Agents tab, plus success notification`"]
  BLIND["`**Alert: lost sight**<br/>after 2h of failed reads`"]
  FAIL["`**Alert: hand-off failed**<br/>retries every 30 min`"]
  CRASH["`**Alert: watcher crashed**<br/>on exit or next start`"]
  WATCH --> Q1
  Q1 -->|"No, for 2h"| BLIND
  Q1 -->|Yes| Q2
  Q2 -->|"No: check again"| WATCH
  Q2 ==>|Yes| R1
  R1 -->|launched| OK
  R1 -->|"refused, e.g. 1n1.f1 dismissed"| R2
  R2 -->|launched| OK
  R2 -->|"also fails"| FAIL
  FAIL -.->|"retry"| R1
  WATCH -.->|"dies unexpectedly"| CRASH
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class Q1,Q2 decision
  class OK outcome
  class BLIND,FAIL,CRASH risk
```

</details>

## Native SASE, or built on the fly?

**Built on the fly, from native parts.** SASE has no "when this epic closes, start this
agent" feature that also stays out of the epic's own checks. So agent 1n1.f1 wrote one.

![Which parts are native SASE, and which were built today?](beads1_watcher_failure_alerts__native_vs_custom.png)

*Figure 2. Only the top box is custom. Everything it touches, and both places you see it,
are standard SASE. The watcher itself has no row anywhere, which is why it now reports
through notifications. Route 1 launches with `sase monitor start` instead of `sase run`.
(Mermaid CLI 12.0.0; 673 × 1066 px, fit 83.8%.)*

<details>
<summary>Mermaid source</summary>

```mermaid
---
title: "Which parts are native SASE, and which were built today?"
accTitle: "Custom watcher built from native SASE parts"
accDescr: "A systemd unit and bash script written by agents today call three native SASE commands. Two of them surface in the TUI: agent launches in the Agents tab and notifications in the Notifications tab. The watcher itself has no row anywhere."
config:
  flowchart:
    rankSpacing: 28
    nodeSpacing: 14
    wrappingWidth: 220
---
flowchart TB
  subgraph CUSTOM["Built today by agents, not a SASE feature"]
    direction LR
    UNIT["`**systemd unit**<br/>keeps it running`"]
    SCRIPT["`**watch.sh**<br/>bash loop, no TUI row`"]
    UNIT -->|runs| SCRIPT
  end
  subgraph NATIVE["Native SASE commands it calls"]
    direction LR
    BEAD["`**sase bead read**<br/>epic status`"]
    LAUNCH["`**sase run**<br/>launch an agent`"]
    NOTIFY["`**sase notify**<br/>post an alert`"]
  end
  subgraph TUI["Where you see it in sase tui"]
    direction LR
    AGENTS["`**Agents tab**<br/>the rename agent`"]
    INBOX["`**Notifications tab**<br/>watcher alerts`"]
  end
  SCRIPT -->|polls| BEAD
  SCRIPT -->|"on close"| LAUNCH
  SCRIPT -->|"on news"| NOTIFY
  LAUNCH -->|"adds a row"| AGENTS
  NOTIFY -->|"adds a row"| INBOX
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef muted fill:#F3F4F6,stroke:#6B7280,stroke-width:1.5px,color:#1F2937
  class UNIT,SCRIPT focus
  class BEAD,LAUNCH,NOTIFY outcome
  class AGENTS,INBOX muted
  style CUSTOM fill:none,stroke:#3B78C2
  style NATIVE fill:none,stroke:#2E7D4F
  style TUI fill:none,stroke:#6B7280
```

</details>

**Why not use the native option?** SASE can make an agent wait for a bead. The
`%w(bead=…)` directive is how `beads-1.land` waits for its phases, and a waiting agent
shows in the **Agents** tab as `WAITING`. But beads-1's phase preflights checked that "no
other +dev agent is running *or waiting*". A rename agent waiting on beads-1 would have
blocked beads-1 itself: a deadlock. So the watcher was deliberately kept off the Agents
tab. (The later beads-1.1 purge gate counts only *running* agents, so that rule may since
have relaxed. The watcher doesn't depend on it.)

## What changed today

| Failure | At 12:34 PM (1n1.f1) | At 12:50 PM (1n1.f1.f0) | Now (1:10 PM) |
|---|---|---|---|
| Route 1 refused (1n1.f1 dismissed) | Silent; counted as success | Falls back to Route 2 | Same, plus a ✅ or 🚨 alert |
| No launch route works | One route only; retried silently | Silent; retries forever | 🚨 alert, then retries |
| Can't read beads-1 (stale or failing pull) | Silent; could miss the close forever | Same | 🚨 after 2h, ✅ when it recovers |
| A command hangs (ssh, git, sase) | Watcher freezes silently | Same | Every read has a timeout |
| Watcher crashes or is killed | Silent restart | Same | 🚨 or ⚠️ alert |
| Gate retries exhausted / kill switch used | Silent | Same | 🚨 / ⏹️ alert |

**How I verified it.** I ran the new script in a sandbox with stand-in `sase`, `git`, and
`systemctl` commands, so nothing real was triggered. All eight scenarios produced the
right alert: armed, no repeat on restart, SIGKILL then restart, 3h blind, recovery, both
routes failing, a fallback success that removes the watcher, the kill switch, and a
crash. Then I installed it. A backup of the previous version is beside it as
`watch.sh.bak-1n1f1f0f0`. The live 👀 alert confirms the path works from systemd, not
only from an agent's shell. The service is active, enabled at boot, and lingering is on.

## What it still can't tell you

- **If `sase notify` itself breaks**, alerts land only in
  `~/sase-watch/beads1-v2-handoff/watch.log`.
- **If athena is off**, nothing runs. The watcher resumes at boot, and alerts ⚠️ if it
  didn't shut down cleanly.
- **Resuming an approved gate has no timeout.** That's deliberate: killing a gate halfway
  through could leave a half-finished purge or push.
- **After the hand-off, the watcher's job ends.** If the rename agent fails later, it
  shows as an ordinary failed agent in the **Agents** tab, with SASE's usual notification.
