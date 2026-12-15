# Claude's "Weekly reset" expires tonight: click it, because it won't apply itself

> **Research question:** A Claude plan shows an unused **Weekly reset** in
> Settings › Usage, marked *"Expires Dec 15, 11:59 PM EST"*, with a **Reset for free**
> button. Do I have to click the button, or will the reset apply automatically when it
> expires?
>
> *Researched Tue Dec 15, 2026, about 1 PM EST, from a Settings › Usage screenshot taken at
> 12:54 PM EST.*

## Answer

**You have to click it.** A limit reset doesn't run on a timer. It is a one-time coupon
that you redeem by hand. "Expires" is the last moment you can use it, not the moment it
takes effect. If 11:59 PM EST tonight passes without a click, the reset disappears and
nothing happens to your usage.

| | |
|---|---|
| **Will it apply on its own?** | **No.** Anthropic's help center says an unused reset *"expires on the day and time listed on the offer."* |
| **Should you use it?** | **Yes.** It's free, and your regular reset still comes Saturday at 7:00 PM. |
| **When?** | **As late as you can tonight**, around 11 PM EST or just before you stop for the day. If you reach 100% before then, click it straight away. |
| **Where?** | claude.ai on the web, Claude Desktop, or Claude Mobile: **Settings › Usage › Limit resets › Reset for free**, then confirm. The button isn't available inside Claude Code in a terminal or IDE. |

## What the screenshot shows

![The Limit resets section of Settings › Usage, showing three Fable resets and one Weekly reset](claude_weekly_reset_expiry__limit_resets.png)

*Figure 1. The screenshot shows two different kinds of reset. The three **Fable resets**
only give back weekly usage spent on Fable models, and they last until Mar 9, 2027, so
there's no rush. The **Weekly reset** (red box) is the one that runs out tonight.*

The same page shows weekly usage at **67% on day 3 of 7**, with the regular reset on
**Saturday at 7:00 PM**.

## What happens at 11:59 PM

![What happens to the weekly reset at 11:59 PM tonight?](claude_weekly_reset_expiry__lifecycle.png)

*Figure 2. The reset is used only if you click it. If you don't, it expires and your usage
doesn't change. Either way, the regular Saturday reset happens at its usual time. (Mermaid
CLI 12.0.0; 611 × 518 px, fit 100%.)*

<details>
<summary>Mermaid source</summary>

```mermaid
---
title: "What happens to the weekly reset at 11:59 PM tonight?"
accTitle: "Weekly reset lifecycle"
accDescr: "An available weekly reset is used only if you click Reset for free and confirm. If 11:59 PM EST passes first, it expires and nothing is applied. The regular Saturday 7 PM reset happens either way."
config:
  flowchart:
    rankSpacing: 40
    nodeSpacing: 22
    wrappingWidth: 260
---
flowchart TD
  AVAIL["`**Weekly reset: available**<br/>Settings › Usage › Limit resets`"]
  USED["`**Used**<br/>Weekly limit refilled right away`"]
  GONE["`**Expired**<br/>Disappears; nothing is applied`"]
  REG["`**Regular weekly reset**<br/>Saturday 7:00 PM, unchanged`"]
  AVAIL ==>|"You click Reset for free,<br/>then confirm"| USED
  AVAIL -.->|"No click by<br/>11:59 PM EST"| GONE
  USED -->|"then, as always"| REG
  GONE -->|"then, as always"| REG
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  classDef risk fill:#FDECEC,stroke:#C0392B,stroke-width:1.5px,color:#5F1414
  class AVAIL focus
  class USED outcome
  class GONE risk
  class REG focus
```

</details>

## Why clicking later is better

A weekly reset sets your usage back to 0% at the moment you click. It erases whatever
you've used up to that point, so the later you click, the more it gives back. The deadline
is tonight, so "later" means late this evening.

![Three projections of this week's usage: do nothing, click now, click around 11 PM](claude_weekly_reset_expiry__usage_projection.png)

*Figure 3. These projections assume you keep up your average pace so far (67% in 2.7 days,
about 24% a day):*

- *If you do nothing, you hit 100% on Wednesday night and stay capped for about 70 hours.*
- *If you click now, you get 67 points back but run out a few hours before Saturday's reset.*
- *If you click around 11 PM, you get about 77 points back and finish the week near 94%.*

*Your real daily usage will vary, but the order of the three outcomes stays the same as
long as you don't hit 100% before you click. (Source:
[`claude_weekly_reset_expiry__usage_projection.svg`](claude_weekly_reset_expiry__usage_projection.svg).)*

**Plan for tonight:**

| Your situation | What to do |
|---|---|
| You're about to hit 100% before tonight | Click right away. Waiting gains nothing once you're capped. |
| You'll still be online around 11 PM EST | Click around 11 PM. Leave a few minutes before 11:59, because you can't click after the deadline. |
| You'll stop earlier | Make clicking the last thing you do today. |

## Evidence

From Anthropic's help center article,
[*What is a limit reset?*](https://support.claude.com/en/articles/17007452-what-is-a-limit-reset):

- **It's opt-in.** Limit resets *"are given occasionally to eligible plans. When you use
  one, it restores your usage based on the type of reset."*
- **It ends if you don't use it.** *"An unused reset expires on the day and time listed
  on the offer."*
- **How to use it.** Go to **Settings › Usage** on the web, Desktop, or Mobile, click
  **Reset for free** in **Limit resets**, then confirm by clicking **Reset for free**
  again. *"The 'Reset for free' button isn't currently available in Claude Code in your
  terminal or IDE."*
- **What a weekly reset does.** *"Your weekly usage limit goes back to full right away."*
- **Your schedule doesn't change.** *"Your weekly limits still reset on their usual day
  and time."*
- **You can't undo it.** *"Once you use it, you can't undo it."*

Independent write-ups agree. [madrobot.blog](https://madrobot.blog/2026/09/23/claude-resets-free-usage-limit-reset-how-to-use/)
says an unused reset *"simply disappeared on that date,"* and
[usagemeter.app](https://usagemeter.app/en/claude-limit-reset-time) says *"the weekly
reset day does not move."* One
[third-party post](https://smartscope.blog/en/blog/claude-usage-limit-reset-weekly-schedule-codex-2026/)
claims a reset moves your next weekly reset to about 7 days later. That contradicts the
help center, which is the source this report follows.

## Caveats

- The help center doesn't say whether a **Weekly** reset also refills the 5-hour session
  limit. It lists that as a separate reset type, so don't count on it.
- The projection uses a single number, 67% at 12:54 PM, and assumes you keep using Claude
  at the same rate. It shows why later is better, not exactly when you'll hit 100%.
- All times are EST, as shown in the screenshot. The deadline of 11:59 PM EST is
  04:59 UTC on Dec 16.

## Sources

- Anthropic Help Center: [What is a limit reset?](https://support.claude.com/en/articles/17007452-what-is-a-limit-reset)
- madrobot.blog: [Claude now has a "Reset for free" button](https://madrobot.blog/2026/09/23/claude-resets-free-usage-limit-reset-how-to-use/) (updated 2026-12-09)
- usagemeter.app: [Claude limit reset time: session, weekly, free reset](https://usagemeter.app/en/claude-limit-reset-time)
- SmartScope: [Claude usage limit reset and the weekly schedule](https://smartscope.blog/en/blog/claude-usage-limit-reset-weekly-schedule-codex-2026/) (the conflicting claim)
- The user's Settings › Usage screenshot, Dec 15, 2026, 12:54 PM EST, cropped to the
  Limit resets section in Figure 1
