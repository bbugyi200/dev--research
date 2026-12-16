# Map the failure to the missing transition

[nut](https://github.com/bbugyi200/nut/blob/main/docs/outage-timeline.md) · 2026-10 ·
Public research edition

A powered-off computer, a machine stuck during boot and a running computer with a failed
service can all look unreachable. A remote power command addresses only some of those
cases.

Record the last confirmed stage first. A clean halt followed by continuous outlet power
points to outlet behavior. A real power cycle without a boot points to firmware policy.
A fresh boot followed by service failure belongs in service diagnostics.

[Research overview](ups_outage_recovery.md) ·
[Design decisions](ups_outage_recovery__final.md) ·
[All topics](../../202612/public_repositories.md)
