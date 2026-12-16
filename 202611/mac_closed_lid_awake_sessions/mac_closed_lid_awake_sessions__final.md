# Bounded closed-lid sessions — design decisions

[roost](https://github.com/bbugyi200/roost/blob/main/docs/architecture.md) · 2026-11 ·
Public research edition

## Put the deadline where it can be enforced

The early designs differed on helper lifetime, how to communicate with it, and whether
the menu bar should own a session. The deciding test is simple. If the user interface
vanishes one second after arming, which component still knows when to stop?

Roost uses a Swift daemon, a local socket with peer checks, a CLI and a menu-bar client.
The daemon persists a session and enforces a hard maximum, battery floor and thermal
stop. Continuous elapsed time includes sleep. Civil time is useful for the display, but
clock changes must never extend a lease.

| Failure               | Required observation                                                     |
| --------------------- | ------------------------------------------------------------------------ |
| Client exits          | The same deadline remains visible from a second client.                  |
| Daemon restarts       | A valid same-boot record retains its original limits.                    |
| Daemon stalls         | A separate failsafe can finish the session without a responsive UI.      |
| System restarts       | Recovery clears a persistent override before ordinary operation resumes. |
| Flag fails to clear   | The record stays in the ending state and subsequent ticks retry.         |
| Lid state unavailable | Normal sleep policy resumes without forcing sleep.                       |

## Finish once, even after interruption

Record the reason first. Give notifications a bounded chance to arrive. Verify the flag
independently of the writer's return code. Decide sleep eligibility from fresh readings,
record the outcome under the lock, and release the lock before a sleep request. An
already completed record cannot justify a second request.

A missing desk-mode signal and a missing lid signal have different meanings. A confirmed
closed lid can still qualify for automatic sleep when desk mode is unavailable. An
unknown lid never qualifies. See the
[implementation sequence](https://github.com/bbugyi200/roost/blob/main/docs/architecture.md)
and [supervised follow-through](../../202612/roost_v0_1_0_supervised_followthrough.md).

![When should Roost request sleep?](mac_closed_lid_awake_sessions__final_flow.png)

_Roost verifies that normal sleep is enabled before it uses a fresh lid reading to
decide whether to request sleep._

[Vector figure](mac_closed_lid_awake_sessions__final_flow.svg) ·
[Mermaid source](mac_closed_lid_awake_sessions__final_flow.mmd)

[Research overview](mac_closed_lid_awake_sessions.md) ·
[All topics](../../202612/public_repositories.md)
