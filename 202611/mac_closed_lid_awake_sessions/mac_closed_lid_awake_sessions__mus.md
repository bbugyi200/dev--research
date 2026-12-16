# A native client and an independent watchdog

[roost](https://github.com/bbugyi200/roost/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

One proposal paired a Swift menu-bar client with a privileged helper over XPC. The
useful constraint is exclusive ownership of the global override. A helper that merely
performs writes for a client still relies on that client to remember cleanup.

The adopted socket design also serves a terminal without a graphical process. A
heartbeat lets a separate job tell the difference between a live owner and a stuck one.
Recovery and ordinary expiry need the same lock and idempotent end operation. Exercise
overlapping attempts with fakes and assert one recorded result.

[Research overview](mac_closed_lid_awake_sessions.md) ·
[Design decisions](mac_closed_lid_awake_sessions__final.md) ·
[All topics](../../202612/public_repositories.md)
