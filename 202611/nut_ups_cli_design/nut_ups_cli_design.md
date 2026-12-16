# A Rust CLI for Network UPS Tools

[nut](https://github.com/bbugyi200/nut/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

Keep outage response independent of the Rust binary. Use the CLI to explain live state,
reconcile configuration and record recovery evidence.

## What the CLI adds

Network UPS Tools (NUT) already provides a driver, a data server and a monitor. The
awkward part is answering questions that span them. A charge percentage alone cannot
tell an operator whether the shutdown budget fits, whether the service will run, or
whether the computer will start when power returns.

| Question                  | Source of evidence                 | Important limit                                 |
| ------------------------- | ---------------------------------- | ----------------------------------------------- |
| What is happening now?    | `nut status` and battery telemetry | An unavailable value must stay unknown.         |
| Did a transition occur?   | `nut events` and the journal       | History can be incomplete or rotated.           |
| Is protection configured? | `nut doctor` checks against policy | Checks cannot prove the board will boot.        |
| What would change?        | `nut init --dry-run`               | A partial preview cannot authorize an apply.    |
| Has recovery worked?      | A recorded, supervised drill       | The result belongs to a specific configuration. |

The protection path runs from the driver through `upsd` and `upsmon` to `upssched` and a
small rendered hook. The Rust tool may disappear after setup. The monitor and shutdown
path must continue to work. This rules out calling the CLI from a critical notification
or shutdown hook.

## Why a separate project

A wrapper around existing commands is cheaper for a single machine. A standalone library
pays for itself when a second hardware profile or a new operator needs the same
interpretation. Keep board and UPS capabilities in reusable profiles, with deployment
choices supplied separately. A profile can tell the interface which setting to explain.
It cannot attest to its actual value.

![Can nut apply the preview?](nut_ups_cli_design__final_flow.png)

_Only a complete preview that still matches the newly observed state authorizes the
reviewed changes._

[Vector figure](nut_ups_cli_design__final_flow.svg) ·
[Mermaid source](nut_ups_cli_design__final_flow.mmd)

## Further reading

- [Design decisions and verification](nut_ups_cli_design__final.md)
- [Make diagnostic claims falsifiable](nut_ups_cli_design__cdx.md)
- [Idempotent setup and rollback](nut_ups_cli_design__cld.md)
- [What firmware guidance can prove](nut_ups_cli_design__gem.md)
- [Where to draw the Rust boundary](nut_ups_cli_design__grk.md)
- [Portability across replacement machines](nut_ups_cli_design__mus.md)
- [Figure notes](nut_ups_cli_design.diagrams.md)
- [NUT command map](../nut_cli_tools.md)
- [NUT and PowerPanel](../ups_nut_vs_powerpanel.md)
- [Outage recovery](../../202610/ups_outage_recovery/ups_outage_recovery.md)
- [Battery evidence](../../202610/ups_battery_and_restart/ups_battery_and_restart.md)

[All topics](../../202612/public_repositories.md)
