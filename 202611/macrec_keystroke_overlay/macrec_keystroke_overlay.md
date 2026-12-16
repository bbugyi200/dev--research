# A keystroke overlay scoped to a recording

[dotfiles](https://github.com/bbugyi200/dotfiles/blob/master/home/dot_hammerspoon/keycast_model.lua)
· 2026-11 · Public research edition

Start and stop key display with the actual recording. Keep the trail inside the crop and
apply the same privacy rules to visible labels and saved captions.

A recording of a terminal can show a surprising result without showing which key caused
it. Pointer highlighting helps with clicks but misses shortcuts. A brief trail makes the
input visible without requiring the viewer to infer it from a changing screen.

## Options compared

| Method                         | Advantage                                    | Cost                                                                    |
| ------------------------------ | -------------------------------------------- | ----------------------------------------------------------------------- |
| Launch a separate visualizer   | Familiar, configurable UI                    | Extra permission, focus, placement and shutdown behavior to coordinate. |
| Draw labels from Hammerspoon   | Uses the recorder’s crop, mode and lifecycle | Requires explicit input filtering and cleanup.                          |
| Add a timed text track         | Searchable and readable frame by frame       | Some players hide captions, and text is another copy of the data.       |
| Burn in labels after recording | Consistent presentation                      | Extra rendering delay and dependence on a complete event history.       |

The recorder already knows when capture begins, which rectangle is visible and when a
session ends. Those facts make an integrated overlay practical. A separate visualizer
can cover the wrong display or remain active after discard. KeyCastr was a poor fit for
the particular automation and placement requirements evaluated here.

Choose the mode deliberately. The model supports `all`, `chords` and `off`. Ordinary
text may be sensitive even outside a password field. Use `off` for sensitive work and
inspect the video and any auxiliary tracks before sharing.

![Which keystrokes reach the video?](macrec_keystroke_overlay__final_flow.png)

_An event reaches the overlay only while capture is active, the context allows it and
the selected mode accepts it._

[Vector figure](macrec_keystroke_overlay__final_flow.svg) ·
[Mermaid source](macrec_keystroke_overlay__final_flow.mmd)

## Further reading

- [Design decisions and verification](macrec_keystroke_overlay__final.md)
- [The session is the source of truth](macrec_keystroke_overlay__cdx.md)
- [Why an external key visualizer was a poor fit](macrec_keystroke_overlay__cld.md)
- [Coordinate pointer and keyboard feedback](macrec_keystroke_overlay__gem.md)
- [What the overlay must forget](macrec_keystroke_overlay__grk.md)
- [A readable overlay for a small crop](macrec_keystroke_overlay__mus.md)
- [Figure notes](macrec_keystroke_overlay.diagrams.md)
- [Recording control and delivery](../region_recording_keymap/region_recording_keymap.md)

[All topics](../../202612/public_repositories.md)
