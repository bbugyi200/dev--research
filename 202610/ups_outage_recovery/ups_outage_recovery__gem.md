# Compare independent control paths

[nut](https://github.com/bbugyi200/nut/blob/main/docs/outage-timeline.md) · 2026-10 ·
Public research edition

A management controller, a network wake packet and firmware power restoration each
depend on different resources. Evaluate whether the network, standby power and a
separate sender are available after the same outage that stopped the computer.

Avoid making the network controller the only means of restoring its own host. An
independent channel is most useful when it can also report the current state, so the
operator can tell whether intervention is appropriate.

[Research overview](ups_outage_recovery.md) ·
[Design decisions](ups_outage_recovery__final.md) ·
[All topics](../../202612/public_repositories.md)
