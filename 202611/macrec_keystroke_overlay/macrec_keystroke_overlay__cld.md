# Why an external key visualizer was a poor fit

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/keycast_model.lua)
· 2026-11 · Public research edition

An external visualizer solves typography and key labeling, but automation needs more. It
must start without stealing focus, respect the exact region, avoid its own permission
prompts during capture and exit only if this recording started it.

An integrated canvas can share the existing selector’s coordinate system. Compare a
full-display capture with a narrow crop near an edge. A viewer should see the complete
shortcut in both clips without extra windows appearing outside the intended region.

[Research overview](macrec_keystroke_overlay.md) ·
[Design decisions](macrec_keystroke_overlay__final.md) ·
[All topics](../../202612/public_repositories.md)
