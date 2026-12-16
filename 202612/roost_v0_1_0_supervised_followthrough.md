# Roost v0.1.0 supervised follow-through

[roost](https://github.com/bbugyi200/roost/blob/main/docs/architecture.md) · Public
research edition

An acceptance matrix for distinguishing session expiry, restored sleep policy, actual
sleep and a later wake.

The [release](https://github.com/bbugyi200/roost/releases/tag/v0.1.0) defines the
version under review. This is a historical test design. A pass on an earlier build is
evidence about that build only.

## What the earlier tests established

The feasibility work observed closed-lid availability during a bounded session and a
software sleep after expiry. The open-lid control ended on time and left the machine
awake. Later open-lid checks covered timer expiry, the battery floor, refusal of invalid
requests and loss of the menu-bar client. Those tests leave several hardware cases open.

## Evidence still needed for a release build

| Case                     | Evidence that would count                                                                                   |
| ------------------------ | ----------------------------------------------------------------------------------------------------------- |
| Closed-lid deadline      | Fresh connections during the interval, deadline reason, sleep confirmation and a later wake.                |
| Closed-lid battery floor | An observed threshold crossing, a battery-floor reason and confirmed sleep.                                 |
| Explicit stop            | The client receives its reply and the closed computer sleeps. A person checks lock behavior separately.     |
| Power source changes     | The deadline is identical before, during and after the transition.                                          |
| Recovery                 | A restart preserves a valid lease. An unresponsive owner permits independent cleanup. Test both lid states. |
| External change          | A cleared override ends the owned session without silently rearming it.                                     |
| Reboot                   | The old session cannot restart and the persistent override is clear.                                        |

Record the software version, trigger, session outcome, independent flag read-back and
observed sleep outcome separately. A passed timer with an unknown sleep result is
incomplete. Preserve unknowns when a sample is missing.

Physical testing requires a person present, a ventilated desk, and recovery access.
Start and finish each case with no active session and `SleepDisabled = No`. Stop if
either condition fails. Keep the interactive drill human-operated and recheck its
evidence after a major operating system change. Use
[Roost's test documentation](https://github.com/bbugyi200/roost/blob/main/docs/development.md)
for automated coverage.

[Related research](../202611/mac_closed_lid_awake_sessions/mac_closed_lid_awake_sessions.md)
· [All topics](../202612/public_repositories.md)
