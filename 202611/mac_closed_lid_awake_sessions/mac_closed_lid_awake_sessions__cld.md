# Build or adopt a keep-awake tool?

[roost](https://github.com/bbugyi200/roost/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

A general keep-awake app is a good fit for a human starting a one-off local task. For
remote work, assess each candidate against a stricter contract. Can a second client
inspect an existing session? Is there a maximum duration? What enforces a battery floor
after the UI crashes? Can a reboot restore normal defaults?

A menu-bar countdown can make state visible without owning the clock. Separate
privileged enforcement from the presentation, then let both clients consume the same
state. This costs an installer, versioned communication and a recovery job. The benefit
is that client failure no longer determines how long the machine stays awake.

[Research overview](mac_closed_lid_awake_sessions.md) ·
[Design decisions](mac_closed_lid_awake_sessions__final.md) ·
[All topics](../../202612/public_repositories.md)
