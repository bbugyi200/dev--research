# Keep clipboard delivery independent of X11

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_ssh_clip_doctor)
· 2026-11 · Public research edition

A clipboard proxy has to manage ownership changes and asynchronous data conversion in
both directions. A pending conversion can leave later updates waiting. A successful
remote process exit therefore says little about whether the native application received
the data.

For a terminal-originated copy, OSC 52 can eliminate the X ownership handoff. Check the
terminal policy, multiplexer behavior and payload size limits independently. Retain an
explicit failure when there is no suitable terminal rather than reporting a write to
nowhere.

[Research overview](mac_ssh_clipboard_xquartz_pbproxy.md) ·
[Design decisions](mac_ssh_clipboard_xquartz_pbproxy__final.md) ·
[All topics](../../202612/public_repositories.md)
