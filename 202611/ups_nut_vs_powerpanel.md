# NUT or PowerPanel for unattended recovery?

[nut](https://github.com/bbugyi200/nut/blob/main/docs/architecture.md) · Public research
edition

The deciding question is what happens when utility power returns after the operating
system halts but before the battery empties.

PowerPanel offered a relatively small setup and a unified command for the original
monitoring use case. Network UPS Tools requires more components, but exposes separate
device, monitor and scheduler interfaces. The research favored NUT because it could
describe and test the shutdown and outlet sequence with the supported hardware.

| Stage                           | Evidence to seek                                                           |
| ------------------------------- | -------------------------------------------------------------------------- |
| A short interruption            | Pending shutdown timers cancel on return to line power.                    |
| A sustained interruption        | The shutdown decision leaves enough time for the operating system to halt. |
| Utility returns during shutdown | The UPS can still produce the required power interruption at the outlets.  |
| Power is restored               | Firmware starts the computer and the expected services return.             |

Power software cannot add an outlet-cycle capability to unsupported hardware. Check the
particular driver, model and firmware before generalizing the result. A clean
operating-system halt alone can satisfy a data-protection goal. Unattended recovery adds
a second acceptance test.

[Outage timeline](https://github.com/bbugyi200/nut/blob/main/docs/outage-timeline.md) ·
[Background on automatic restart](../202610/ups_outage_recovery/ups_outage_recovery.md)

[Related research](nut_ups_cli_design/nut_ups_cli_design.md) ·
[All topics](../202612/public_repositories.md)
