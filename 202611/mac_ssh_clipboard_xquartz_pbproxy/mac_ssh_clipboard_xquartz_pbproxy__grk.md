# Design a probe that can distinguish routes

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/bin/executable_ssh_clip_doctor)
· 2026-11 · Public research edition

Use an observation-only first pass. Then use one fresh synthetic marker per route. With
a known disposable clipboard, compare a direct peer transfer, an X selection write and a
terminal copy against the same native endpoint.

Keep a bounded timeout and name the last successful step. Report a skipped probe when
prerequisites are unavailable. Treat restoring previous text as a best effort because
rich clipboard formats and intervening user copies complicate restoration.

[Research overview](mac_ssh_clipboard_xquartz_pbproxy.md) ·
[Design decisions](mac_ssh_clipboard_xquartz_pbproxy__final.md) ·
[All topics](../../202612/public_repositories.md)
