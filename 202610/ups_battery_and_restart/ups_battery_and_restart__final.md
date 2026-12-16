# Battery evidence and automatic restart — design decisions

[nut](https://github.com/bbugyi200/nut/blob/main/docs/drills.md) · 2026-10 · Public
research edition

## A recovery record that survives a hardware change

Separate battery service history from fresh telemetry. Record when a result was observed
and which hardware profile it described. A replacement invalidates assumptions about
available runtime. A board change also invalidates firmware evidence.

A useful status view distinguishes unavailable data, inadequate runtime margin, adequate
estimated margin and an observed recovery. Each stronger claim needs separate evidence.
For example, a device can report adequate time while the monitor is disconnected, or the
system can halt cleanly while firmware leaves it off.

Use fixtures for those combinations. Record physical validation separately and leave
maintenance instructions with the manufacturer. The
[drill model](https://github.com/bbugyi200/nut/blob/main/docs/drills.md) illustrates how
to separate a guided observation from software checks.

![What does each UPS check establish?](ups_battery_and_restart__final_flow.png)

_A working data connection establishes visibility, while restart evidence needs a
separate observation after recovery._

[Vector figure](ups_battery_and_restart__final_flow.svg) ·
[Mermaid source](ups_battery_and_restart__final_flow.mmd)

[Research overview](ups_battery_and_restart.md) ·
[All topics](../../202612/public_repositories.md)
