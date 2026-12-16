# Why a clean shutdown can leave a server off

[nut](https://github.com/bbugyi200/nut/blob/main/docs/outage-timeline.md) · 2026-10 ·
Public research edition

Power restoration is a chain of observable events. A clean halt, an outlet cycle, a
firmware start and a healthy service each require separate evidence.

A server may finish shutting down just as line power returns. If the UPS continues
supplying the outlets, the motherboard never observes the transition that would trigger
automatic power-on. A successful shutdown log is compatible with a machine that stays
off indefinitely.

| Mechanism              | What must still work                                             | Limitation                                            |
| ---------------------- | ---------------------------------------------------------------- | ----------------------------------------------------- |
| Automatic AC recovery  | UPS outlet behavior and firmware policy                          | A continuous supply creates no restoration event.     |
| Wake-on-LAN            | Standby power, a receptive interface and a sender on the network | Full power loss can change interface readiness.       |
| Independent management | A separate control path and power                                | Adds equipment and its own availability requirements. |

Treat independent remote power as a fallback. Start by making automatic recovery
testable without operator intervention.

![Why can a clean shutdown leave the server off?](ups_outage_recovery__final_flow.png)

_Automatic restart needs a real power transition at the outlet and a firmware policy
that responds to it._

[Vector figure](ups_outage_recovery__final_flow.svg) ·
[Mermaid source](ups_outage_recovery__final_flow.mmd)

## Further reading

- [Design decisions and verification](ups_outage_recovery__final.md)
- [Automatic recovery before remote intervention](ups_outage_recovery__cdx.md)
- [Map the failure to the missing transition](ups_outage_recovery__cld.md)
- [Compare independent control paths](ups_outage_recovery__gem.md)
- [The return-during-shutdown case](ups_outage_recovery__grk.md)

[All topics](../../202612/public_repositories.md)
