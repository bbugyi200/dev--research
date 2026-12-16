# Initialization and a stalled transfer look alike

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_ssh_clip_doctor)
· 2026-11 · Public research edition

In the initial state the bridge may begin synchronizing only after a native copy and
XQuartz activation. In the stalled state a formerly working bridge stops forwarding
changes. The visible symptom in both cases is yesterday's text arriving on paste.

A restart may clear the stalled state while returning the process to the initial one.
Compare a newly started instance before and after activation, then a working instance
after multiple transfers. Avoid tests that implicitly activate the application before
the first observation.

[Research overview](mac_ssh_clipboard_xquartz_pbproxy.md) ·
[Design decisions](mac_ssh_clipboard_xquartz_pbproxy__final.md) ·
[All topics](../../202612/public_repositories.md)
