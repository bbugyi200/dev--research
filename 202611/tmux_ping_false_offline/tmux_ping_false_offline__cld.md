# Keep two renderers consistent

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/ping_window.lua)
· 2026-11 · Public research edition

A shell status line and a native menu item may read the same data and still disagree
because of different rounding, stale thresholds or handling of short windows. Define the
inputs and outputs once as shared examples.

Test zero samples, one success, an exact 90-percent window, an even number of latency
readings and a producer restart. Use fixed timestamps so an example cannot cross a
freshness threshold while a test runs.

[Research overview](tmux_ping_false_offline.md) ·
[Design decisions](tmux_ping_false_offline__final.md) ·
[All topics](../../202612/public_repositories.md)
