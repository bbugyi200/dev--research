# A keystroke overlay scoped to a recording — design decisions

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/keycast_model.lua)
· 2026-11 · Public research edition

## Start on confirmation, clean up on every exit

The shortcut can enter selection, cancel it or stop a running capture. Toggling a
listener on every press therefore produces the wrong answer. Bind the listener to a
confirmed session and remove its event tap, timers, application watcher and canvas when
that session ends. Reconcile with the existing session after reload. A failed overlay
should leave the movie usable and should never leave an invisible listener running.

The
[model](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/keycast_model.lua)
normalizes modifiers and special keys, filters control shortcuts and coalesces short
runs. The implementation uses a two-second trail, a 0.45-second grouping window and a
24-character run limit. Test long bursts, repeats, non-ASCII text, small regions and the
first event after a focus change.

## A second copy deserves the same review

The
[runtime](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/keycast.lua)
watches secure input and excluded applications. The delivery worker can convert
displayed labels into a timed subtitle track. The filtering boundary must precede both
outputs. Test this with made-up key sequences and inspect the encoded media as well as
the preview. A missing track is preferable to silently publishing unfiltered events.

[Model tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/hammerspoon/keycast_model_spec.lua)
·
[Runtime tests](https://github.com/bbugyi200/dotfiles/blob/master/tests/hammerspoon/keycast_spec.lua)

![Which keystrokes reach the video?](macrec_keystroke_overlay__final_flow.png)

_An event reaches the overlay only while capture is active, the context allows it and
the selected mode accepts it._

[Vector figure](macrec_keystroke_overlay__final_flow.svg) ·
[Mermaid source](macrec_keystroke_overlay__final_flow.mmd)

[Research overview](macrec_keystroke_overlay.md) ·
[All topics](../../202612/public_repositories.md)
