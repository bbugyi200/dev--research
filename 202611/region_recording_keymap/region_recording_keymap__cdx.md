# A durable state model for restart recovery

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screen_recording_model.lua)
· 2026-11 · Public research edition

Separate selecting, starting, recording, stopping, finalizing and delivering. Selection
can safely disappear on UI reload. An active writer cannot. Persist enough identity to
distinguish a live recording from an orphaned file or a reused process identifier.

On recovery, reattach the controls to a verified live session. If the writer has already
finished, validate its output before any retry. A retry must never initiate another
capture or resurrect an explicit discard.

[Research overview](region_recording_keymap.md) ·
[Design decisions](region_recording_keymap__final.md) ·
[All topics](../../202612/public_repositories.md)
