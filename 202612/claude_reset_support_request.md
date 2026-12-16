# Asking Anthropic to restore an expired Weekly reset

**Ask for a one-time exception.** [Anthropic’s reset guide](https://support.claude.com/en/articles/17007452-what-is-a-limit-reset)
says an unused offer expires at the displayed deadline. It doesn’t say whether support
can reissue it.

## Message to send

1. Sign in to [Claude](https://claude.ai/). Click your name or initials at the lower
   left, then **Help › Get help › Send us a message**.
2. Click **Accept**, choose the issue and answer any prompts. Paste the message below
   and attach the [cropped screenshot](claude_reset_support_request__evidence.png).

> Hi, could you make a one-time exception and reissue the Weekly reset that expired
> on Dec 15, 2026?
>
> I saw “Expires Dec 15, 11:59 PM EST” and thought my allowance would refill
> automatically then. I kept working and missed the deadline to claim it. My
> screenshot from 9:54 PM EST that evening shows the reset still available with
> 93% of my weekly allowance used.
>
> A replacement would help even after my regular reset on Saturday, Dec 19 at
> 7 PM EST. If you can’t reissue it, would you consider a one-time usage credit
> instead?
>
> Thanks for taking a look!

Fin, Anthropic’s AI support bot, answers first. **If Fin only quotes the rule**,
reply in the same thread.

> I understand why it expired. Could you ask the Product Support team to review
> my request for a one-time exception?

## What the evidence shows

![Claude weekly usage was 67% at 12:54 PM and 93% at 9:54 PM on Dec 15. The offer expired at 11:59 PM. The monitor read 93% at 12:32 PM on Dec 16. The regular reset was scheduled for Dec 19 at 7 PM EST.](claude_reset_support_request__timeline.png)

*Figure 1. The offer expired 91 hours and 1 minute before the scheduled refill. The
SASE usage monitor showed 7% left across all models on Dec 16. There’s no reading
for the exact moment of expiry. [Timeline SVG](claude_reset_support_request__timeline.svg)*

![Two excerpts from Settings › Usage at 9:54 PM EST on Dec 15, 2026. Red markers highlight the Weekly reset deadline and 93% weekly usage.](claude_reset_support_request__evidence.png)

*Figure 2. The offer was still available about two hours before expiry. The two excerpts
retain the original red markers for the deadline (1) and weekly usage (2).*

If support asks for the current status, send a fresh crop of
[Settings › Usage](https://claude.ai/settings/usage) showing only weekly usage and
limit resets.

## Following up

![If Fin asks for details, reply in the same thread. If Fin only quotes the rule, ask for Product Support review. If the case is forwarded, check Claude or email.](claude_reset_support_request__support_route.png)

*Figure 3. [Anthropic’s support guide](https://support.claude.com/en/articles/9015913-how-to-get-support)
recommends keeping one conversation per issue. You can reply in Claude or by email. [Flowchart SVG](claude_reset_support_request__support_route.svg)*

Fin can refer the request to Product Support for review. Access depends on the
account, and a reply could come after Saturday.

**If the offer returns**, go to **Settings › Usage › Limit resets**. Choose **Reset for free**
on the **Weekly reset** row and confirm before the new deadline. Your regular weekly
reset stays on schedule.

<details>
<summary>Mermaid source (CLI 12.0.0)</summary>

```mermaid
---
title: "How should I respond to Claude support?"
config:
  flowchart:
    rankSpacing: 32
    nodeSpacing: 18
    wrappingWidth: 220
---
flowchart TD
  accTitle: Next steps after Fin replies about the expired Weekly reset
  accDescr: If Fin needs details, reply in the same conversation. If Fin only explains the rule, ask for Product Support review. If Fin has forwarded the case, watch for a reply in Claude or by email.
  FIN{{"`**What did Fin do?**`"}}
  INFO["`**Provide details**<br/>in the same thread`"]
  ASK["`**Ask for review**<br/>by Product Support`"]
  WAIT["`**Watch for a reply**<br/>in Claude or by email`"]
  FIN -->|"Asked for details"| INFO
  FIN -->|"Only quoted the rule"| ASK
  FIN -->|"Forwarded the case"| WAIT
  classDef focus fill:#E8F1FB,stroke:#3B78C2,stroke-width:1.5px,color:#0F2E52
  classDef decision fill:#FFF7E6,stroke:#C77C02,stroke-width:1.5px,color:#4A3000
  classDef outcome fill:#E7F5EC,stroke:#2E7D4F,stroke-width:1.5px,color:#123D24
  class FIN decision
  class INFO,WAIT focus
  class ASK outcome
```

</details>

*Checked Dec 16, 2026. See also [the Dec 15 guide to claiming a Weekly reset](claude_weekly_reset_expiry.md).*
