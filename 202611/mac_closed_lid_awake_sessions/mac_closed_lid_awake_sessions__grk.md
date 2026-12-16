# Why clearing the flag is only half the operation

[roost](https://github.com/bbugyi200/roost/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

A lid-close transition may have happened hours before a timer expires. Removing the
override restores the policy, yet there may be no new event to trigger sleep. A second
complication is that a sleep request can be refused or delayed.

Treat clearing, requesting and confirming as distinct events. A read-back failure leaves
recovery work outstanding. A positive lid-open reading ends the session without forcing
sleep. A confirmed closed lid triggers the appropriate policy, with a separate record of
whether the system actually slept. A later wake event helps distinguish a normal sleep
cycle from a lost connection.

[Research overview](mac_closed_lid_awake_sessions.md) ·
[Design decisions](mac_closed_lid_awake_sessions__final.md) ·
[All topics](../../202612/public_repositories.md)
