# Battery evidence and automatic restart

[nut](https://github.com/bbugyi200/nut/blob/main/docs/drills.md) · 2026-10 · Public
research edition

A charged battery, usable runtime and a verified restart are three separate
observations. The CLI should expose all three.

The original investigation concerned a CyberPower CP1500PFCLCD. A model family can span
multiple revisions. A generic profile can identify relevant capabilities, but
replacement compatibility belongs with the manufacturer's documentation for the exact
unit. Keep serial numbers and maintenance history out of shared examples.

A charge gauge describes estimated state of charge. A weak battery can appear charged
and still provide too little runtime under load. The useful comparison for software is
the estimated runtime at a representative load against the complete shutdown budget,
including the reserved margin.

![What does each UPS check establish?](ups_battery_and_restart__final_flow.png)

_A working data connection establishes visibility, while restart evidence needs a
separate observation after recovery._

[Vector figure](ups_battery_and_restart__final_flow.svg) ·
[Mermaid source](ups_battery_and_restart__final_flow.mmd)

## Further reading

- [Design decisions and verification](ups_battery_and_restart__final.md)
- [Match capabilities before writing policy](ups_battery_and_restart__cdx.md)
- [Separate maintenance from runtime proof](ups_battery_and_restart__cld.md)
- [Explain the apparent instant shutdown](ups_battery_and_restart__gem.md)
- [Order the recovery evidence](ups_battery_and_restart__grk.md)

[All topics](../../202612/public_repositories.md)
