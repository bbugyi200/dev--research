# A Rust CLI for Network UPS Tools — design decisions

[nut](https://github.com/bbugyi200/nut/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

## Three different claims

A successful protocol query proves communication. A clean diagnostic report establishes
that the observed configuration meets the checks. Only evidence from a supervised
recovery can address the entire power path. Combining those three results into a single
green icon hides precisely the failures that matter during an outage.

The implemented package uses synchronous Rust, a library with injectable system access
and a CLI organized around monitoring, action, setup and proof. A loopback fake server
lets tests reproduce slow, stale, disconnected and incomplete replies. The installed
protection path remains independent of Rust.

## How review survives elevation

1. Observe each resource and construct a deterministic set of changes. Represent an
   unreadable input explicitly.
2. Display the redacted plan. Bind review to the complete plan's hash. An empty complete
   plan means convergence.
3. Recompute before writing. If observations changed, stop and show the difference. A
   previous approval cannot cover newly discovered changes.
4. Back up affected resources and metadata, apply in dependency order, check the
   resulting services and record rollback information.
5. Run the planner again against the result. Any further action needs explanation.

## Regression cases

Exercise a missing driver, a server still reporting `WAIT`, stale telemetry, interrupted
writes and a plan generated before a configuration change. Include a low-battery event
during a pending timer and a utility return after shutdown has already committed. Tests
should distinguish loss of telemetry from loss of line power. Keep live hardware
operations out of automated tests.

[Init and rollback](https://github.com/bbugyi200/nut/blob/main/docs/init.md) ·
[Check registry](https://github.com/bbugyi200/nut/blob/main/docs/doctor-checks.md) ·
[Safety contract](https://github.com/bbugyi200/nut/blob/main/docs/safety.md)

![Can nut apply the preview?](nut_ups_cli_design__final_flow.png)

_Only a complete preview that still matches the newly observed state authorizes the
reviewed changes._

[Vector figure](nut_ups_cli_design__final_flow.svg) ·
[Mermaid source](nut_ups_cli_design__final_flow.mmd)

[Research overview](nut_ups_cli_design.md) ·
[All topics](../../202612/public_repositories.md)
