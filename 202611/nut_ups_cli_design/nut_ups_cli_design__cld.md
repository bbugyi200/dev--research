# Idempotent setup and rollback

[nut](https://github.com/bbugyi200/nut/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

Treat files, ownership, modes, memberships and service enablement as separate resources.
A file whose text matches but whose mode is wrong still needs work. A service that was
stopped before installation must have that fact recorded if rollback is to restore it.

The important test is a round trip. Start from a partially configured fixture, plan and
apply, plan again and expect no changes. Restore the recorded state and compare metadata
as well as contents. Introduce a failure after each resource boundary to check the
recovery story. The outage hook must remain usable throughout.

[Research overview](nut_ups_cli_design.md) ·
[Design decisions](nut_ups_cli_design__final.md) ·
[All topics](../../202612/public_repositories.md)
