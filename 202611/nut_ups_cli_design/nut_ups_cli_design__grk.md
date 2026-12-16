# Where to draw the Rust boundary

[nut](https://github.com/bbugyi200/nut/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

Reimplementing USB drivers and shutdown coordination would add another failure mode to a
mature stack. Thin shell aliases are easy to start with, but each consumer then parses
text and invents its own treatment of absent data.

A middle ground is a typed client for the existing server, shared formatting, a small
command tree and a deterministic configuration planner. The CLI benefits from grouped
help and shell completion. Keep those conveniences outside the monitor. A useful
integration test is to verify that generated hooks have no dependency on the binary.

[Research overview](nut_ups_cli_design.md) ·
[Design decisions](nut_ups_cli_design__final.md) ·
[All topics](../../202612/public_repositories.md)
