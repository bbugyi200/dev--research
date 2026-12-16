# The return-during-shutdown case

[nut](https://github.com/bbugyi200/nut/blob/main/docs/outage-timeline.md) · 2026-10 ·
Public research edition

A long outage can be easier to interpret than a near miss. With an exhausted battery,
the load loses power. With a short return just after the halt decision, the UPS may keep
supplying the outlets uninterrupted.

Downstream software should document the point at which cancellation is no longer
possible. Include the early-return case in the recovery matrix and distinguish an
intentional outlet cycle from an uncontrolled battery exhaustion.

[Research overview](ups_outage_recovery.md) ·
[Design decisions](ups_outage_recovery__final.md) ·
[All topics](../../202612/public_repositories.md)
