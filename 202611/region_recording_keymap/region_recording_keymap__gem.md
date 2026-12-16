# Selecting a capture backend

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screen_recording_model.lua)
· 2026-11 · Public research edition

Compare the native capture utility, a custom ScreenCaptureKit helper, a general encoder
with screen input and automation of a graphical recorder. Judge each on precise crop
support, cancellation, deterministic stopping, dependencies and access to the encoded
result.

A built-in tool wins for a small region recorder with existing selection controls. Keep
a narrower replacement interface around argument construction and stop behavior. Revisit
the decision if independent audio streams or precise exclusion of UI windows becomes
essential.

[Research overview](region_recording_keymap.md) ·
[Design decisions](region_recording_keymap__final.md) ·
[All topics](../../202612/public_repositories.md)
