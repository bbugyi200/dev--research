# Region recording from a single shortcut

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/screen_recording_model.lua)
· 2026-11 · Public research edition

Let the picker own the rectangle, a detached recorder own the movie, and a separate
worker handle delivery.

## Why a screenshot shortcut needs a different lifecycle

A screenshot has one capture instant. A movie has a writer that can outlive the
selector, produce an incomplete container and finish after a second capture has started.
Reuse the selection geometry and visual vocabulary. Keep movie ownership and delivery
state separate.

| Input      | State        | Intended effect                              |
| ---------- | ------------ | -------------------------------------------- |
| ⌃⌥⇧V       | Idle         | Open the region picker.                      |
| Same chord | Selecting    | Cancel without a file.                       |
| Return     | Valid region | Hide the selection guides and begin capture. |
| Same chord | Recording    | Request an orderly stop.                     |
| Discard    | Recording    | Confirm intent and suppress delivery.        |

The built-in macOS capture tool gives a small initial implementation. A dedicated
ScreenCaptureKit helper would add control over audio, windows and frame composition at
the cost of packaging and permission handling. A backend adapter keeps that option open.
The key acceptance test is whether a stopped movie actually decodes.

![When is a recording ready to share?](region_recording_keymap__final_flow.png)

_Stopping capture starts finalization, and a separate delivery failure leaves a valid
local recording available for retry._

[Vector figure](region_recording_keymap__final_flow.svg) ·
[Mermaid source](region_recording_keymap__final_flow.mmd)

## Further reading

- [Design decisions and verification](region_recording_keymap__final.md)
- [A durable state model for restart recovery](region_recording_keymap__cdx.md)
- [A recorder that survives the controller](region_recording_keymap__cld.md)
- [Selecting a capture backend](region_recording_keymap__gem.md)
- [Reuse the picker and change the delivery model](region_recording_keymap__grk.md)
- [Keep the initial workflow small](region_recording_keymap__mus.md)
- [Figure notes](region_recording_keymap.diagrams.md)
- [Keyboard overlay](../macrec_keystroke_overlay/macrec_keystroke_overlay.md)
- [Video inspection workflow](../agent_video_tooling.md)

[All topics](../../202612/public_repositories.md)
