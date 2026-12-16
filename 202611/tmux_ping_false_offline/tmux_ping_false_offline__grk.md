# Confirm web reachability without blocking the UI

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/ping_window.lua)
· 2026-11 · Public research edition

Run a bounded check asynchronously when the echo signal deteriorates. Require the
expected response, distinguish portal content and attach a timestamp. Reuse a fresh
result across renderers and avoid launching a new request on every redraw.

The pending state matters during a transition. A missing answer for a second is
different from a completed failed request. Give the check a deadline so a hung probe
cannot indefinitely mask a real outage.

[Research overview](tmux_ping_false_offline.md) ·
[Design decisions](tmux_ping_false_offline__final.md) ·
[All topics](../../202612/public_repositories.md)
