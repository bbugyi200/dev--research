# Why a clean shutdown can leave a server off — design decisions

[nut](https://github.com/bbugyi200/nut/blob/main/docs/outage-timeline.md) · 2026-10 ·
Public research edition

## Translate the failure into tests

Model a short interruption, a prolonged interruption and utility power returning during
shutdown. In the first case verify cancellation. In the second verify a clean halt
before energy runs out. The third case distinguishes a true outlet cycle from waiting
for the battery to drain.

Timestamp each boundary separately. The last journal record belongs to the previous
boot, the next boot must be new, and a service readiness check belongs after that. Where
outlet state is unavailable, record the observation as missing. A later successful login
cannot identify how the system restarted.

For the CLI this implies separate fields for configured behavior, live power state and
last verified recovery. A failure to boot requires an independent recovery channel, so
physical trials belong to a supervised maintenance window.

![Why can a clean shutdown leave the server off?](ups_outage_recovery__final_flow.png)

_Automatic restart needs a real power transition at the outlet and a firmware policy
that responds to it._

[Vector figure](ups_outage_recovery__final_flow.svg) ·
[Mermaid source](ups_outage_recovery__final_flow.mmd)

[Research overview](ups_outage_recovery.md) ·
[All topics](../../202612/public_repositories.md)
