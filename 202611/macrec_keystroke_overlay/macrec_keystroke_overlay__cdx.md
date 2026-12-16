# The session is the source of truth

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/keycast_model.lua)
· 2026-11 · Public research edition

Enter selection and cancel it. Start a recording that fails before the first frame.
Reload the UI halfway through a working recording. A hotkey toggle gives the wrong
listener state in at least one of those cases.

Drive overlay state from the recording identity, bounds and chosen mode. Make repeated
start notifications harmless and reject callbacks from a previous session. Verify
teardown after stop, failure, discard and reload with a fake clock and listener.

[Research overview](macrec_keystroke_overlay.md) ·
[Design decisions](macrec_keystroke_overlay__final.md) ·
[All topics](../../202612/public_repositories.md)
