# Automatic recovery before remote intervention

[nut](https://github.com/bbugyi200/nut/blob/main/docs/outage-timeline.md) · 2026-10 ·
Public research edition

A human in the loop adds detection and reaction time to every unattended outage. Prefer
recovery that depends on the UPS and firmware alone. Treat a remote wake request as an
additional option for the cases it actually covers.

Use a test table with columns for line state, outlet state, computer state and network
availability. If an option depends on software running on the halted computer, eliminate
it from that row.

[Research overview](ups_outage_recovery.md) ·
[Design decisions](ups_outage_recovery__final.md) ·
[All topics](../../202612/public_repositories.md)
