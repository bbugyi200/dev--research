# Why a working browser can coexist with zero ping replies — design decisions

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/ping_window.lua)
· 2026-11 · Public research edition

## One window, two readers

Hammerspoon normally produces samples. The
[tmux script](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_tmux_ping)
reads fresh state and can take over echo sampling when the heartbeat lapses. A lock
prevents competing tmux clients from multiplying traffic. Both implementations should
agree on the same serialized window.

The public model samples at ten-second intervals with a default window of thirty. A
healthy fraction requires at least 90 percent successful replies. Slow echo
classification uses the upper median of up to five recent reply times with at least
three observations and a threshold of 500 ms. A fresh, successful web result can keep an
echo outage from immediately becoming an offline label. A pending web check has a
bounded grace period.

| Synthetic input                                  | Expected interpretation                                          |
| ------------------------------------------------ | ---------------------------------------------------------------- |
| Old samples and recent browser activity          | The sampling data itself is stale.                               |
| No echoes and a quick successful web response    | Web reachable, with the failed echo count intact.                |
| Sustained high measured response time            | Slow, with the measured source identified.                       |
| Several misses while a check is pending          | Allow the check to settle before declaring failure.              |
| Repeated misses and a completed failed web check | Offline candidate once the consecutive failure threshold is met. |

Exercise the exact boundary on each side of freshness, median and count thresholds. A
response that redirects to a portal is distinct from the expected web content. See
[shared cases](https://github.com/bbugyi200/dotfiles/blob/master/tests/fixtures/ping_window_cases.tsv)
and the
[Lua tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/hammerspoon/ping_window_spec.lua).

![What can a failed ping tell us?](tmux_ping_false_offline__final_flow.png)

_An independent web result can explain a run of missed echoes without changing the ping
count._

[Vector figure](tmux_ping_false_offline__final_flow.svg) ·
[Mermaid source](tmux_ping_false_offline__final_flow.mmd)

[Research overview](tmux_ping_false_offline.md) ·
[All topics](../../202612/public_repositories.md)
