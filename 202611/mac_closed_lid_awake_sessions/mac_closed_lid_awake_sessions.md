# Bounded closed-lid sessions

[roost](https://github.com/bbugyi200/roost/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

One process owns a time-limited exception to normal sleep. Closing the app, losing a
connection or restarting the machine must never turn that exception into a permanent
setting.

## Why a timer alone fails

A build can outlive an open laptop. A terminal can disconnect while the build continues.
These are separate questions. Can the operating system continue the work with the lid
shut? Can a remote client reach it? Can a test drive the graphical session while the
display is locked? Roost tackles the first. The other two need their own checks.

| Approach                                          | Useful for                                                       | Where it stops helping                                                     |
| ------------------------------------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Ordinary activity assertions such as `caffeinate` | Idle sleep during a foreground job                               | Closing the lid invokes a different policy.                                |
| Supported closed-display mode                     | Desk use with suitable peripherals                               | It assumes equipment that a battery-only session may lack.                 |
| A persistent sleep override                       | Testing whether closed-lid work is possible                      | A global change can outlive its caller and survive reboot.                 |
| A bounded session                                 | A specific period of unattended computation on a ventilated desk | Requires a privileged owner, independent recovery and physical validation. |

The decisive hardware observation was that clearing the override with the lid already
shut did not reliably repeat the lid-close event. Ending the session therefore needs two
separately observable results. First verify the override cleared. Then determine whether
sleep was requested and confirmed.

## User contract

The CLI and menu bar show the same deadline, remaining battery, stop threshold and
reason for ending. An extension respects the policy cap. Power-source changes preserve
the original deadline. The Mac can stop early on low battery or heat. A disconnected
client cannot veto a stop. Closing the lid still needs a screen-lock check.

A status display should distinguish a lost daemon connection from a verified inactive
session. A successful start message says nothing about future network availability. The
[public safety contract](https://github.com/bbugyi200/roost/blob/main/docs/safety.md)
covers the limits of the undocumented switch and the requirement for supervised tests on
a ventilated desk.

![When should Roost request sleep?](mac_closed_lid_awake_sessions__final_flow.png)

_Roost verifies that normal sleep is enabled before it uses a fresh lid reading to
decide whether to request sleep._

[Vector figure](mac_closed_lid_awake_sessions__final_flow.svg) ·
[Mermaid source](mac_closed_lid_awake_sessions__final_flow.mmd)

## Further reading

- [Design decisions and verification](mac_closed_lid_awake_sessions__final.md)
- [Feasibility before implementation](mac_closed_lid_awake_sessions__cdx.md)
- [Build or adopt a keep-awake tool?](mac_closed_lid_awake_sessions__cld.md)
- [Making remote control legible](mac_closed_lid_awake_sessions__gem.md)
- [Why clearing the flag is only half the operation](mac_closed_lid_awake_sessions__grk.md)
- [A native client and an independent watchdog](mac_closed_lid_awake_sessions__mus.md)
- [Release follow-through](../../202612/roost_v0_1_0_supervised_followthrough.md)

[All topics](../../202612/public_repositories.md)
