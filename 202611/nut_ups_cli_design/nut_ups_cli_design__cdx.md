# Make diagnostic claims falsifiable

[nut](https://github.com/bbugyi200/nut/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

A diagnostic should state what it actually observed, which requirement it checked and
how an operator can resolve a gap. If the server answers but reports stale data, the
transport succeeded while the reading remains unusable. A flag saying the device is on
battery describes a power state rather than a broken CLI.

Build fixtures for a healthy unit, a disconnected driver, a missing field and an
unreadable configuration. A useful test asserts both the machine-readable classification
and the human explanation. Exercise the unknown path explicitly so a parser change
cannot silently turn missing data into zero.

[Research overview](nut_ups_cli_design.md) ·
[Design decisions](nut_ups_cli_design__final.md) ·
[All topics](../../202612/public_repositories.md)
