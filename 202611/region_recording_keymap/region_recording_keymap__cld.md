# A recorder that survives the controller

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screen_recording_model.lua)
· 2026-11 · Public research edition

A process launched directly from a reloadable UI may be torn down when the UI reloads. A
detached wrapper can receive a stop request, signal the writer once and wait for the
movie to close. The UI becomes a client of that record.

Exercise a normal stop and the time limit through the same code path. Delay writer
shutdown in a test and verify that the controller never treats a still-open file as
ready for delivery. A forced termination may leave no usable movie.

[Research overview](region_recording_keymap.md) ·
[Design decisions](region_recording_keymap__final.md) ·
[All topics](../../202612/public_repositories.md)
